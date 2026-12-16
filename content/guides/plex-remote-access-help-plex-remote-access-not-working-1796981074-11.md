---
title: "Plex Remote Access Shows Green but Playback Fails: Diagnose the Indirect Connection"
description: "Plex remote access shows green but playback fails? Diagnose the indirect connection, test with a real client, and restore reliable remote playback."
seo_title: "Plex Remote Access Not Working: Green Status but Playback Fails"
seo_description: "Plex remote access shows green but playback fails? Diagnose the indirect connection, test with a real client, and restore reliable remote playback."
keywords:
  - "plex remote access not working"
date: 2026-12-16T11:06:44+08:00
publishDate: 2026-12-16T11:06:44+08:00
draft: false
categories:
  - "Remote Access Troubleshooting"
category_slug: "remote-access-troubleshooting"
---

Your Plex server shows remote access as green, but when you try to play something from outside your home network, the remote client stalls or errors out.

![Phone playing a video beside a laptop during a Plex remote access test](/images/plex-service-test.webp "Plex remote access playback test")

## Check the Connection Type

On the remote client, open the Plex app and start playback. Then, on the server, go to Settings > Remote Access. Look at the status line. If it says "Indirect" or "Relay," the green light is misleading: the server is reachable only through Plex Relay, which often cannot sustain playback. A direct green status should show your public IP and port. If you see a relay, the remote access is not truly working.

## Test with a Known Client

Use a phone on cellular data (not Wi-Fi) to browse your library. Attempt to play a small file. If it fails while the server dashboard shows a relay connection, the issue is the relay path. Note the exact error or spinner behavior.

## Verify Port Forwarding and Firewall

Confirm your router forwards the external port shown in Remote Access to the server's LAN IP and Plex port (default 32400). Check that the server firewall allows inbound TCP on that port. If you recently changed routers or added a VPN, re-check these rules. A green status can persist from a cached check even when the port is blocked.

## Rollback and Recovery

If you changed port settings, revert to the previous port and restart the Plex Media Server service. Then re-test. If playback still fails, disable relay temporarily to force a direct connection test; re-enable it if needed.

## Verification

After fixing the port or firewall, restart the server, refresh Remote Access, and play the same file from cellular data. Success means the client plays without relay and the dashboard shows a direct connection. If **plex remote access not working** persists, [Ask for help](/#consult).
