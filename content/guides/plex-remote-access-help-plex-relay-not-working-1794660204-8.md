---
title: "Plex Relay Not Working: Remote Playback Stalls at 1 Mbps"
description: "Trace why Plex Relay playback stalls or drops: confirm relay is actually in use, read the logs, fix the real cause, and verify with a rollback plan."
seo_title: "Plex Relay Not Working: Diagnose Stalls and Buffering"
seo_description: "Trace why Plex Relay playback stalls or drops: confirm relay is actually in use, read the logs, fix the real cause, and verify with a rollback plan."
keywords:
  - "plex relay not working"
date: "2026-11-16T12:20:30+08:00"
publishDate: "2026-11-16T12:20:30+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Remote Access Troubleshooting"
category_slug: "remote-access-troubleshooting"
---

Remote playback that starts, stutters every few seconds, or drops to a low-resolution stream while the Plex dashboard shows "Indirect" is the classic sign that **plex relay not working** as you expect. In most cases the relay itself is fine; the server fell back to it because direct remote access failed, and the relay's bandwidth cap is now throttling the stream. The job is to confirm the relay is in the path, then decide whether to restore direct access or tune playback to fit the cap.

## Quick triage: match the symptom to the first check

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Dashboard shows "Indirect" for a remote session | Direct connection failed, relay fallback active | Settings > Remote Access status and the public port |
| Playback buffers every few seconds at low bitrate | Relay bandwidth cap (1 Mbps by default) | Plex dashboard stream details and client quality setting |
| Remote access shows green but remote playback fails | Port forward or NAT loopback broken, not the relay | Router port forward rule and external port test |
| Relay works on one client, fails on another | Client-side quality cap or ISP throttling | Client video quality setting and a second network test |
| Relay stops entirely after a server update | Changed remote access settings or firewall rule | Server logs for relay connection errors |

## Confirm the relay is actually in the path

Before changing anything, prove which connection type the session is using. Open the Plex web dashboard at `http://<server-ip>:32400/web`, then go to **Activity > Dashboard** and expand the active remote stream. Look at the connection line: "Direct" means the relay is not involved, and your problem lies elsewhere. "Indirect" means traffic is going through Plex Relay.

On the server, check the remote access page at **Settings > Remote Access**. A green "Fully accessible outside your network" with a public port listed means direct access should work. If it says "Not available outside your network" or the port is blank, the server has already fallen back to relay.

You can also confirm the relay host is reachable from the server. Plex relay endpoints resolve under `relay.plex.tv`:

```bash
# Confirm the server can reach Plex relay endpoints
getent hosts relay.plex.tv
curl -sS -o /dev/null -w "%{http_code}\n" https://relay.plex.tv

# On Linux, check the server log for relay and remote access lines
tail -f "/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Logs/Plex Media Server.log" \
  | grep -Ei "relay|remote access|NAT|mapped"
```

On Windows the log lives at `%LOCALAPPDATA%\Plex Media Server\Logs\Plex Media Server.log`; on macOS it is `~/Library/Logs/Plex Media Server/Plex Media Server.log`. Look for lines mentioning relay connection attempts and any "failed to connect" or "mapped port" entries. A repeated relay connection with no direct mapping confirms the fallback path.

## Find the real cause behind the relay fallback

The relay is a fallback, not a feature you switch on. If it is carrying your stream, direct access is broken. Work through the causes in order:

1. **Port forwarding or CGNAT.** If your ISP uses carrier-grade NAT, no port forward will ever work and the relay is your only path. Confirm this before touching router settings; see [CGNAT blocks port forwarding: confirm the ISP limit and recover Plex remote access](/guides/plex-remote-access-help-plex-remote-access-port-forwarding-1794660215-10/).
2. **Router change or firmware update.** A new router or reset often drops the forward rule or the static IP reservation. The guide on [Plex remote access not working after a router change](/guides/plex-remote-access-help-plex-remote-access-not-working-after-r-1794652208-1/) walks through re-establishing the rule.
3. **Server update.** Updates can reset the manual public port or the "Manually specify public port" checkbox. Check the guide on [Plex remote access not working after an update](/guides/plex-remote-access-help-plex-remote-access-not-working-after-u-1794652212-2/) if the timing matches.
4. **Relay bandwidth cap.** If direct access is genuinely impossible, the relay's default 1 Mbps cap is what causes the buffering. The [Plex relay bandwidth limit guide](/guides/plex-remote-access-help-plex-relay-bandwidth-limit-1794660169-1/) explains how to raise it and what the trade-offs are.

If you cannot tell which layer is failing, the [remote access path diagnostic](/guides/plex-remote-access-help/) gives a structured order for testing server, router, and client in sequence.

## Safe repair steps and verification

Make one change at a time and record it. Before editing router rules or Plex settings, export a backup:

```bash
# Back up the Plex preferences and database before changes
cp "/var/lib/plexmediaserver/Library/Application Support/Plex Media Server/Preferences.xml" \
   ~/plex-Preferences.xml.bak
```

On Windows, copy `%LOCALAPPDATA%\Plex Media Server\Preferences.xml` to a safe folder. For router changes, note the current port forward rule (external port, internal IP, internal port, protocol) so you can restore it exactly.

Repair sequence:

1. Set a static IP or DHCP reservation for the Plex server so the forward rule stays valid.
2. Recreate the port forward: external port 32400 (or your chosen port) to the server's internal IP on TCP 32400.
3. In Plex, go to **Settings > Remote Access**, enable "Manually specify public port" if your router uses a different external port, and click **Retry**.
4. If direct access still fails and CGNAT is confirmed, accept relay as the path and raise the relay bandwidth cap in **Settings > Network > Relay** (or the equivalent server setting), then lower the client's remote quality to match.

**Verification pass condition:** From a device on a different network (mobile data is the simplest test), start a video and confirm the dashboard shows "Direct" rather than "Indirect," and that playback runs for at least five minutes without buffering. If you intentionally remain on relay, confirm the stream bitrate stays under the cap you set and playback does not stall.

**Rollback:** If a change makes things worse, restore `Preferences.xml` from your backup, restart the Plex service, and re-enter the original router forward rule. Restart the server with `sudo systemctl restart plexmediaserver` on Linux or via the Plex tray icon on Windows and macOS.

![Phone playing a video beside a laptop during a Plex remote access test](/images/plex-service-test.webp "Plex remote access playback test")

## FAQ

### Why does Plex show "Indirect" even though remote access is green?

Green means the server believes the port is reachable, but the client may still fail to connect directly due to NAT loopback, firewall rules, or a client-side network restriction. The relay then carries the session. Check the dashboard connection line and test from a truly external network.

### Can I disable Plex Relay entirely?

Yes. In **Settings > Network**, uncheck "Enable Relay." Do this only if you have confirmed direct access works, because disabling relay removes the fallback and remote playback will fail outright when direct access breaks.

### Why does relay playback cap at low quality?

The relay enforces a bandwidth limit, 1 Mbps by default, which forces the server to transcode down. Raising the relay cap or lowering the client's remote quality setting reduces buffering. See the relay bandwidth limit guide for the exact setting.

### Does a relay failure mean my server is offline?

Not necessarily. The relay only matters for remote clients. Local playback and direct remote access can work while the relay path is down. Confirm the server is reachable locally first, then test the remote path separately.

If your setup involves multiple routers, VLANs, or a managed firewall and the checks above do not isolate the fault, the [diagnostic kit](/diagnostic-kit/) covers layered network testing. For hands-on help with a stubborn configuration, you can [request a consultation](/#consult).
