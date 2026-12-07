---
title: "Plex Relay Buffering: Stop the Constant Stutter on Remote Playback"
description: "Plex relay buffering during remote playback? Follow these focused checks to diagnose and restore smooth streaming without relay stutter."
seo_title: "Plex Relay Not Working: Fix Buffering During Remote Playback"
seo_description: "Plex relay buffering during remote playback? Follow these focused checks to diagnose and restore smooth streaming without relay stutter."
keywords:
  - "plex relay not working"
date: 2026-12-07T09:07:08+08:00
publishDate: 2026-12-07T09:07:08+08:00
draft: false
categories:
  - "Remote Access Troubleshooting"
category_slug: "remote-access-troubleshooting"
---

You're trying to watch your Plex library remotely, but playback keeps buffering because it's routing through the relay—and you're stuck before running a controlled diagnosis.

![Phone playing a video beside a laptop during a Plex remote access test](/images/plex-service-test.webp "Plex remote access playback test")

## Confirm Relay Is Actually Being Used

On the Plex server, open Settings > Remote Access. Look at the status line. If it says "Not available outside your network" but playback still works remotely, relay is active. Next, check the Now Playing dashboard on the server while streaming. If the stream shows "Relay" instead of "Direct" or "Indirect," relay is confirmed. A relay stream that buffers repeatedly usually means the relay bandwidth is too low for the file's bitrate.

## Test Relay Bandwidth Directly

Stop the current stream. Pick a small file (under 1 GB) and play it remotely. If it buffers, relay is the bottleneck. Then try a file with a lower bitrate—under 2 Mbps. If that plays smoothly, the issue is file bitrate exceeding relay capacity. If even low-bitrate files buffer, the problem may be the relay server itself or your server's upload speed.

## Check Server Upload and Relay Settings

Run a speed test on the server's internet connection. Relay typically caps at 1–2 Mbps for free users, so your upload must exceed that. In Settings > Remote Access, ensure "Enable Relay" is checked. If upload is below 2 Mbps, relay will always struggle—consider port forwarding instead.

## Verification Test

After adjusting, play the original file remotely again. Watch the Now Playing dashboard: if it still shows "Relay" and buffers, the fix didn't take. If it switches to "Direct" or "Indirect," relay is bypassed and buffering should stop.

## Rollback Note

If changes worsen playback, revert to your previous remote access settings and restart the Plex server. For persistent **plex relay not working** issues, [ask for help](/#consult) to review your configuration.
