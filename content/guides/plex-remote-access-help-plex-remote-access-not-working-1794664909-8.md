---
title: "Plex Remote Access Shows Green but Playback Fails: Diagnose the Relay Fallback"
description: "Plex says remote access is available but remote playback fails. Follow these focused checks to confirm relay fallback, test direct play, and restore playback."
seo_title: "Plex Remote Access Not Working: Green Status but No Playback"
seo_description: "Plex says remote access is available but remote playback fails. Follow these focused checks to confirm relay fallback, test direct play, and restore playback."
keywords:
  - "plex remote access not working"
date: 2026-11-21T15:42:45+08:00
publishDate: 2026-11-21T15:42:45+08:00
draft: false
categories:
  - "Remote Access Troubleshooting"
category_slug: "remote-access-troubleshooting"
---

## Troubleshooting

Your Plex server reports remote access is green, yet a remote client cannot start playback, and you want a controlled diagnosis before changing anything. The most common cause is that Plex is silently falling back to Relay, which shows green but limits bandwidth and can fail for larger files. First, open Plex Web on the server, go to Settings > Remote Access, and note whether it says Fully accessible outside your network or only shows a green indicator with a relay note. Click Show Advanced and check the public port and whether the status refreshes without error. Next, on the remote client, open the server's details and look for a relay icon or a connection quality warning; if present, direct play is not being used. Run this verification test: play a small 720p file on the remote client, then a large 1080p file. If the small file plays and the large one stalls, relay bandwidth is the bottleneck. As a rollback, disable Relay under Settings > Network > Enable Relay, save, and retest; if playback breaks entirely, re-enable it to restore the previous state. Also confirm the server's local IP and port are reachable from outside using a port checker, and that no double NAT exists. If the green status persists but playback still fails, this **plex remote access not working** pattern usually means the advertised port is not actually open. Document your changes, then

![Phone playing a video beside a laptop during a Plex remote access test](/images/plex-service-test.webp "Plex remote access playback test")

[Ask for help](/#consult) with the port-check result and client error.

Repeat the same check after a restart and confirm the result twice.
