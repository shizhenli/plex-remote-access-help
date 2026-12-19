---
title: "CGNAT Blocks Plex Port Forwarding: Confirm the ISP Limit and Recover"
description: "Confirm whether CGNAT is blocking your Plex port forward, read the WAN address correctly, and restore remote access with a verified fallback path."
seo_title: "CGNAT Blocks Plex Port Forwarding: Confirm It, Then Recover Access"
seo_description: "Confirm whether CGNAT is blocking your Plex port forward, read the WAN address correctly, and restore remote access with a verified fallback path."
keywords:
  - "plex remote access port forwarding"
date: "2026-11-17T09:18:00+08:00"
publishDate: "2026-11-17T09:18:00+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Remote Access Troubleshooting"
category_slug: "remote-access-troubleshooting"
---

Plex remote access shows a red status or flips to "Indirect" even though the router forward looks correct, and the usual cause is carrier-grade NAT: your router's WAN address sits inside a private range the ISP controls, so no inbound **plex remote access port forwarding** rule can reach your server. This guide shows how to confirm that limit with evidence, then recover remote access through a path that does not depend on an inbound port.

## Quick triage: which signal points at CGNAT

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Router WAN address is 100.64.x.x–100.127.x.x | CGNAT (RFC 6598 shared address space) | Compare router WAN IP with the public IP a browser reports |
| Router WAN address is 10.x, 172.16–31.x, or 192.168.x | Double NAT or ISP private addressing | Trace the WAN chain: modem, ISP router, your router |
| Plex shows "Indirect" and streams at low bitrate | Relay fallback, inbound port unreachable | Confirm the manual port is open from outside your LAN |
| Port forward rule exists but external port test fails | Upstream NAT or ISP filtering | Test the port from a cellular connection, not your LAN |
| Remote access worked, then stopped after an ISP change | New CGNAT assignment or dynamic public IP | Re-check WAN address and Plex's published port |

## Confirm the CGNAT limit before touching settings

Start at the router. Log in to its admin page (commonly `http://192.168.1.1` or `http://192.168.0.1`) and open the status or WAN page. Note the WAN IPv4 address exactly. Then compare it with the address the outside world sees.

```bash
# From any device on your LAN, ask an external service for your public IP
curl -4 https://ifconfig.me
curl -4 https://api.ipify.org

# On the Plex host, list the addresses the OS actually holds
ip -4 addr show | grep inet
# Windows equivalent
ipconfig | findstr /i "IPv4"
```

If the router WAN address differs from the public address returned by `curl`, something between you and the internet is translating addresses. When the WAN address falls in `100.64.0.0/10`, that translator is the ISP's carrier-grade NAT and no port forward on your router can be reached from outside.

Two more checks settle it:

- **External port test.** From a phone on cellular data (Wi-Fi off), try to reach `http://<public-ip>:<plex-port>` or use an online port checker. A closed result from cellular while the same port is open from LAN confirms upstream blocking.
- **Plex logs.** On Linux, Plex Media Server logs live in `/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Logs/`; on Windows, `%LOCALAPPDATA%\Plex Media Server\Logs`; on macOS, `~/Library/Application Support/Plex Media Server/Logs`. Search for the mapping attempt:

```bash
# Linux example: look for NAT/UPnP mapping results
grep -iE "nat|upnp|mapped|public address" "Plex Media Server.log" | tail -40
```

Lines reporting a mapped public address that does not match your router WAN address, or repeated mapping failures, are consistent with CGNAT. If you want a structured walkthrough of the address comparison, the [diagnose the path guide](/guides/plex-remote-access-help/) covers the same checks in more depth.

## Recover remote access without an inbound port

Once CGNAT is confirmed, stop editing port forward rules; they cannot help. Choose a recovery path that works through outbound connections.

1. **Keep relay enabled as a baseline.** In Plex Web, open Settings > Remote Access and leave "Enable Relay" on. Relay is slower and bitrate-limited, but it keeps remote playback alive. If playback stalls, see [relay buffering diagnosis](/guides/plex-remote-access-help-plex-remote-streaming-buffering-1794660173-2/).
2. **Ask the ISP for a public IPv4 address.** Some providers offer a static or dynamic public IP on request, sometimes for a fee. Confirm in writing that the address is not shared, then re-test the port from cellular.
3. **Use a VPN or tunnel that terminates outside the CGNAT.** A site-to-site VPN to a host with a public address, or an outbound tunnel from the Plex host, gives remote clients a reachable endpoint. Point the Plex custom connection settings at that endpoint.
4. **Consider a different server stack.** If the goal is remote media access rather than Plex specifically, [Jellyfin remote access without port forwarding](/guides/plex-remote-access-help-jellyfin-remote-access-without-port-fo-1794660185-4/) describes alternatives that do not require an inbound port.

If you already tried router changes and the status stayed red, the [CGNAT port forwarding recovery walkthrough](/guides/plex-remote-access-help-plex-port-forwarding-not-working-1794652215-3/) covers the same confirmation sequence with router-specific notes.

## Verify the fix and keep a rollback

A fix is only verified when a client on cellular data, with Wi-Fi disabled, plays a video from your library at the expected quality and the Plex dashboard shows the stream as remote rather than indirect (or shows the tunnel endpoint you configured). Test with a short clip first, then a full-length title.

Before changing anything, record the current state so you can revert:

```bash
# Back up the Plex Preferences.xml before editing connection settings
cp "/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml" \
   ~/Preferences.xml.bak.$(date +%F)
```

On Windows, copy `%LOCALAPPDATA%\Plex Media Server\Preferences.xml` to a dated backup folder. If a change breaks local access, stop Plex, restore the backup file, and restart the service. Keep the router's original port forward rule documented as well, in case the ISP later assigns a public address and you want to re-enable direct access.

![Phone playing a video beside a laptop during a Plex remote access test](/images/plex-service-test.webp "Plex remote access playback test")

## FAQ

### How do I know for certain that CGNAT is the problem and not my router?

Compare the router's WAN IPv4 address with the public address returned by an external service. If they differ, or the WAN address is in `100.64.0.0/10`, the translation happens upstream of your router. An external port test from cellular data that fails while the LAN test succeeds confirms it.

### Can I port forward through CGNAT with UPnP or DMZ settings?

No. UPnP and DMZ only affect your own router's NAT table. When the ISP performs NAT in front of you, no setting on your router can create an inbound path. You need a public address from the ISP or an outbound tunnel.

### Will Plex relay always work when CGNAT blocks my port?

Relay usually connects, but it is bandwidth-limited and depends on Plex's relay infrastructure being reachable. It is a fallback, not a substitute for direct access. If relay playback buffers constantly, the tunnel or public-IP options are the durable fix.

### Does switching to IPv6 avoid the CGNAT problem?

Sometimes. If your ISP provides a routable IPv6 address and your router passes it through, Plex can use it for remote access. Check that the Plex host has a global IPv6 address and that the router firewall allows the Plex port on IPv6 before relying on it.

## When the environment is more complex

Multiple routers, a modem in bridge mode, VLANs, or an ISP that will not confirm its addressing policy make the address comparison harder to read. The [diagnostic kit](/diagnostic-kit/) collects the checks above into a repeatable sequence for those setups. If you would rather walk through your specific topology with someone, you can [request a consultation](/#consult) and bring the router WAN address, the public IP result, and the Plex log excerpt.
