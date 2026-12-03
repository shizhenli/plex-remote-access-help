---
title: "Plex Remote Access After Router Change: Green Status but Playback Still Fails"
description: "Router changed and Plex remote access shows green but playback fails? Follow these focused checks to confirm the cause and restore playback without breaking your setup."
seo_title: "Plex Remote Access Not Working After Router Change: Fix Green Light, No Playback"
seo_description: "Router changed and Plex remote access shows green but playback fails? Follow these focused checks to confirm the cause and restore playback without breaking your setup."
keywords:
  - "plex remote access not working after router change"
date: 2026-11-21T15:42:45+08:00
publishDate: 2026-11-21T15:42:45+08:00
draft: false
categories:
  - "Remote Access Troubleshooting"
category_slug: "remote-access-troubleshooting"
---

You replaced your router, Plex still reports remote access as available, but your remote client cannot play anything.

## Confirm what the green status actually means

Plex's green indicator only shows that the server can reach Plex's relay and that a port mapping was detected. It does not guarantee the remote client can reach your server. On the new router, log in and check the port forwarding rule for Plex (default TCP 32400). Confirm the rule points to your server's current LAN IP, not the old one. If the IP changed after the router swap, the rule is stale. Update it, then restart Plex Media Server.

## Test from outside your network

Disable Wi-Fi on a phone using cellular data, open the Plex app, and try to play a small file. If it fails, go back to the server's remote access page and toggle remote access off and on. Watch whether the status stays green. If it turns red, the port is not actually reachable. If it stays green but playback still fails, the router may be blocking the return path or the client is falling back to relay incorrectly. This is the classic **plex remote access not working after router change** pattern: the status is optimistic, but the path is broken.

## Verification and rollback

After fixing the port rule, repeat the cellular test. Playback should start within a few seconds. If it does not, revert the port forwarding change to its previous state and restart the router, then Plex. Do not leave a half-applied rule in place.

If the checks above do not restore playback, [ask for help](/#consult) with your router model and the exact test result.

![Phone playing a video beside a laptop during a Plex remote access test](/images/plex-service-test.webp "Plex remote access playback test")
