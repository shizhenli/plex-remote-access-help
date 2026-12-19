---
title: "Plex Remote Access Green Light After Router Change but No Playback"
description: "Trace why Plex shows a green remote access light after a router swap but remote playback fails, then repair port forwarding and verify the path safely."
seo_title: "Plex Remote Access After Router Change: Green Light, No Playback"
seo_description: "Trace why Plex shows a green remote access light after a router swap but remote playback fails, then repair port forwarding and verify the path safely."
keywords:
  - "plex remote access not working after router change"
date: "2026-11-14T19:38:03+08:00"
publishDate: "2026-11-14T19:38:03+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Remote Access Troubleshooting"
category_slug: "remote-access-troubleshooting"
---

If **plex remote access not working after router change** is your symptom — green Remote Access check, mapped port, public address — but remote clients still stall, drop to Relay, or fail to start playback, the most common root cause is a stale port forward. The new router either never received the manual rule, or it handed the Plex host a different LAN IP, so Plex's own status check succeeds locally while inbound traffic from the internet lands nowhere. This guide walks the path in order so you change one thing at a time.

## Quick triage: match the symptom to the first check

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Green Remote Access, remote client shows "Indirect" or Relay | Port forward missing or pointing at the old LAN IP | Router port forwarding table vs. current host IP |
| Green light, playback starts then buffers constantly | Relay fallback or low uplink, not a direct connection | Plex Dashboard now-playing detail and connection type |
| Remote Access flips red minutes after a green check | Router UPnP/NAT-PMP mapping expiring or being overwritten | Router UPnP log and Plex `Plex Media Server.log` |
| Green light, remote client cannot connect at all | Double NAT (ISP router plus your router) or CGNAT | WAN IP on router vs. public IP from an external check |
| Works on LAN, fails only outside the house | Firewall on the Plex host blocking the listening port | Host firewall rules and `netstat`/`ss` listener check |

## Confirm what the new router actually did

Start by writing down three addresses: the Plex host's current LAN IP, the router's WAN IP, and your public IP as seen from outside. They must line up for a direct connection to work.

On the Plex host, find the LAN address:

```bash
# Linux
ip -4 addr show | grep -w inet
# macOS
ipconfig getifaddr en0
# Windows (PowerShell)
ipconfig | Select-String "IPv4"
```

Then compare the router's WAN address (Status or Internet page) with an external check:

```bash
curl -s https://ifconfig.me
```

If the router WAN address is in `100.64.0.0/10`, `10.0.0.0/8`, `172.16.0.0/12`, or `192.168.0.0/16` while the external check returns a different public address, you are behind CGNAT or double NAT. Port forwarding cannot work in that state, no matter what the router UI allows. Confirm the ISP limit before spending time on rules — see [Plex Port Forwarding Not Working Because of CGNAT: Confirm and Recover](/guides/plex-remote-access-help-plex-port-forwarding-not-working-1794652215-3/) and, if the ISP will not budge, [CGNAT Blocks Port Forwarding: Confirm the ISP Limit and Recover Plex Remote Access](/guides/plex-remote-access-help-plex-remote-access-port-forwarding-1794660215-10/).

If the addresses match, the problem is almost always the forward itself or the host firewall.

## Reproduce the failure from outside the LAN

Do not test from a phone on the same Wi-Fi — that proves nothing about remote access. Use a cellular connection with Wi-Fi off, or a laptop on a hotspot.

1. In Plex Web on the server, open **Settings > Remote Access**. Note the public port shown (default 32400) and whether the check is green.
2. On the remote device, open the server and start a short video. In the server's **Dashboard > Now Playing**, click the session and read the connection detail: `Local`, `Remote`, or `Indirect`.
3. `Indirect` means Relay. That confirms the direct path is broken even though the green light says otherwise.
4. From the remote network, test the port directly:

```bash
# Replace with your public IP and mapped port
tcping <public-ip> 32400
# or
nc -vz <public-ip> 32400
```

A refused or timed-out connection from outside, while the same port answers on the LAN, points at the router rule or the host firewall.

5. On the server, confirm Plex is listening and read the log for mapping errors:

```bash
# Linux
ss -tlnp | grep 32400
# Windows
netstat -ano | findstr 32400
```

Log locations:

- Linux: `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Logs/Plex Media Server.log`
- Windows: `%LOCALAPPDATA%\Plex Media Server\Logs\Plex Media Server.log`
- macOS: `~/Library/Application Support/Plex Media Server/Logs/Plex Media Server.log`

Search for `NAT`, `mapping`, `port`, and `Relay` lines. Repeated mapping failures or a Relay activation right after startup usually mean the router is not honoring the request.

## Repair the forward, then verify

Make one change at a time and re-test from cellular after each.

1. **Reserve the host IP.** In the new router, add a DHCP reservation for the Plex machine's MAC address so the forward cannot drift again.
2. **Create the port forward.** Forward an external port (32400 or a non-standard one) to the reserved LAN IP on TCP 32400. Save and apply.
3. **Disable UPnP for this rule.** Manual forwards are more stable than automatic mappings, which some routers overwrite on reboot.
4. **Match Plex's setting.** In **Settings > Remote Access**, set the manual public port to the external port you chose, then click **Retry**.
5. **Open the host firewall.** Allow inbound TCP 32400 on the Plex machine's firewall (Windows Defender Firewall, `ufw`, or `firewalld`).

If the router change also came with a Plex update, the symptoms can look identical; the update-specific path is covered in [Plex Remote Access Not Working After Update: Green Status but Playback Fails](/guides/plex-remote-access-help-plex-remote-access-not-working-after-u-1794652212-2/).

**Verification pass condition:** from a cellular connection, the remote client's session detail reads `Remote` (not `Indirect`), `tcping` to the public IP and port succeeds, and a two-minute video plays without buffering. Only then is the fix complete.

## Backup and rollback

Before editing router rules, export the router configuration if the firmware supports it, and screenshot the port forwarding and DHCP reservation pages. Note the previous external port and LAN IP. If a change makes things worse, restore the exported config or revert the single rule you edited, then re-run the cellular test. On the Plex side, the Remote Access page keeps the prior manual port; set it back and click **Retry**. Keep the old router's config file until remote playback has been stable for a few days.

![Phone playing a video beside a laptop during a Plex remote access test](/images/plex-service-test.webp "Plex remote access playback test")

## FAQ

### Why does Plex show a green Remote Access light when remote playback fails?

The green check only confirms Plex can reach its own mapped port from the server's perspective and that the public address resolves. It does not prove an inbound connection from the internet reaches the host. A stale forward, host firewall block, or Relay fallback can all leave the light green while real remote clients fail.

### Do I need to redo port forwarding after every router change?

Yes, unless the new router imported the old configuration. Forwarding rules and DHCP reservations live on the router, so a replacement device starts empty. Recreate the rule, reserve the host IP, and re-test from cellular.

### How do I tell Relay from a direct connection?

In the server's Dashboard, open the active session. `Remote` means a direct connection; `Indirect` means Relay. Relay works but is bandwidth-limited and buffers more, which is why a green light with constant buffering usually means the direct path is broken.

### Can I fix this without touching the router?

Only if you accept Relay, which is slower and less reliable for large files. For a proper direct connection you need a working forward or an alternative path. If your network is complex — multiple routers, VLANs, or CGNAT — the [diagnostic kit](/diagnostic-kit/) walks the full path, and you can [book a consultation](/#consult) if you want a second pair of eyes.

For a broader path-first method, start with [Plex Remote Access Not Working: Diagnose the Path Before Changing Settings](/guides/plex-remote-access-help/).
