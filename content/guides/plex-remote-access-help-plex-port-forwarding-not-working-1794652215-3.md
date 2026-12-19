---
title: "Plex Port Forwarding Not Working? Confirm CGNAT and Recover Remote Access"
description: "Confirm whether CGNAT is blocking your Plex port forward, then recover remote access with a safe router change, verification test, and rollback path."
seo_title: "Plex Port Forwarding Not Working: CGNAT Check and Recovery Steps"
seo_description: "Confirm whether CGNAT is blocking your Plex port forward, then recover remote access with a safe router change, verification test, and rollback path."
keywords:
  - "plex port forwarding not working"
date: "2026-11-14T19:38:03+08:00"
publishDate: "2026-11-14T19:38:03+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Remote Access Troubleshooting"
category_slug: "remote-access-troubleshooting"
---

Plex remote access shows a red status and the port you forwarded never accepts a connection, even though the router rule looks correct. If **plex port forwarding not working** is what you are seeing, the most common root cause is carrier-grade NAT (CGNAT): your router's WAN address is a private address shared by the ISP, so no inbound forward you create can reach the internet. The steps below confirm that condition before you change anything, then give you a repair path and a way back.

## Quick triage: match the signal to the cause

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Router WAN IP is 100.64.x.x–100.127.x.x, 10.x.x.x, or 172.16–31.x.x | CGNAT or double NAT | Compare WAN IP with the public IP shown by an external check |
| Plex shows red "Not available outside your network" but LAN playback is fine | Inbound port blocked or forward not applied | Confirm the forward's protocol, port, and target IP in the router UI |
| Remote access turns green briefly, then drops to red | Port conflict, DHCP lease change, or relay fallback | Check whether the server's LAN IP changed after a reboot |
| Remote playback works but buffers constantly | Relay in use, not direct connection | Inspect the Plex dashboard for "Indirect" connections |
| Port check tool reports "closed" while the router rule exists | ISP filtering or CGNAT | Test the same port from outside your network, not from a LAN device |

## Confirm the address you actually have

Start by establishing whether your router holds a public address. On the server or any LAN machine, run:

```bash
# Linux / macOS
curl -s https://ifconfig.me
ip route get 1.1.1.1

# Windows PowerShell
(Invoke-WebRequest -UseBasicParsing https://ifconfig.me).Content
ipconfig
```

Compare the external address with the WAN address in your router's status page (usually under Status, WAN, or Internet). If the router reports 100.64.0.0/10, 10.0.0.0/8, or 192.168.x.x while the external check returns a different public address, you are behind CGNAT or a second NAT layer. A 100.64.x.x WAN address is the clearest single indicator.

If the two addresses match, CGNAT is not your problem and you should look at the forward itself. If they differ, no port forward on your router will ever work, and you need a different transport. The [CGNAT port forwarding guide](/guides/plex-remote-access-help-plex-remote-access-port-forwarding-1794660215-10/) walks through the ISP conversation and the alternatives in more detail.

## Reproduce the failure from outside the LAN

Testing from a machine on the same network proves nothing, because hairpin NAT can mask a broken forward. Use a phone on cellular data, with Wi-Fi disabled, and open `http://<your-public-ip>:<port>/web` or run a port check against the public address. If the connection times out, the packet is not reaching your router or the router is not forwarding it.

On the server, confirm Plex is listening on the port you forwarded. The setting lives in Plex Web under Settings > Network > "Manually specify public port." Then check the listener:

```bash
# Linux
sudo ss -tulpn | grep -i plex

# macOS
lsof -nP -iTCP -sTCP:LISTEN | grep -i plex

# Windows PowerShell
Get-NetTCPConnection -State Listen | Where-Object OwningProcess -eq (Get-Process PlexMediaServer).Id
```

If nothing is listening on the chosen port, the forward points at a closed door. Review the server logs at `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Logs/Plex Media Server.log` on Linux, `~/Library/Application Support/Plex Media Server/Logs/` on macOS, or `%LOCALAPPDATA%\Plex Media Server\Logs\` on Windows. Search for `NAT`, `port`, and `remote access` to see what Plex attempted.

## Repair steps that stay reversible

1. Reserve the server's LAN IP in the router's DHCP table so the forward target cannot drift.
2. Create one forward: TCP, the chosen public port, the reserved LAN IP, and the same internal port. Avoid ranges and avoid UDP unless you have a specific reason.
3. If your router sits behind an ISP modem in router mode, either bridge the modem or forward the port twice. Double NAT is the second most common cause after CGNAT.
4. Restart the Plex service, not just the app, so the listener rebinds.
5. Re-test from cellular data.

Before changing anything, export the router configuration to a file and note the current forward table. If the change makes things worse, restore that export or delete the new rule and re-enter the previous values. Keep the export until remote access has been stable for a few days.

**Verification pass condition:** from a cellular connection, Plex Web loads at the public address and port, the dashboard shows the remote session as "Direct" rather than "Indirect," and the status stays green for at least ten minutes of playback. If the session shows "Indirect," you are on the relay, and the [relay troubleshooting guide](/guides/plex-remote-access-help-plex-relay-not-working-1794660204-8/) explains why that path buffers.

## When CGNAT is confirmed

You have three realistic options. Ask the ISP for a public or static IP, which some providers offer as a paid add-on. Use a VPN or tunnel that gives you an inbound endpoint. Or accept relay and tune it, understanding the bandwidth ceiling described in the [relay bandwidth limit guide](/guides/plex-remote-access-help-plex-relay-bandwidth-limit-1794660169-1/). If you are weighing a different media server, the [Jellyfin without port forwarding guide](/guides/plex-remote-access-help-jellyfin-remote-access-without-port-fo-1794660185-4/) covers the same constraint.

![Phone playing a video beside a laptop during a Plex remote access test](/images/plex-service-test.webp "Plex remote access playback test")

For environments with multiple routers, VLANs, or an ISP modem you cannot bridge, the [diagnostic kit](/diagnostic-kit/) collects the address, listener, and log evidence in one pass. If you would rather have the path mapped with you, [book a consultation](/#consult).

## FAQ

### Why does Plex say remote access is unavailable when my port forward looks correct?

Because the forward only matters if a public address reaches your router. Check the WAN address against an external IP check first; a 100.64.x.x address means CGNAT and the rule is irrelevant.

### Can I fix CGNAT with a different port or a DMZ setting?

No. CGNAT is applied upstream of your router, so no port choice or DMZ entry changes it. You need a public IP from the ISP or a tunnel that terminates outside their NAT.

### Why does remote access go green and then red after a while?

Usually the server's LAN IP changed after a DHCP lease renewal, so the forward now points at the wrong device. Reserve the address, then restart the Plex service and re-test from cellular data.

### Is testing from another device on my Wi-Fi enough?

No. Hairpin NAT can make a broken forward appear to work from inside the LAN. Always test from cellular data with Wi-Fi off, and confirm the dashboard shows a direct connection.
