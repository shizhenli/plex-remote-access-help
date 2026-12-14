---
title: "Jellyfin Remote Streaming Buffering When Playback Routes Through Relay"
description: "Troubleshoot Jellyfin remote streaming buffering when playback routes through relay. Check relay status, bandwidth limits, and run a verification test."
seo_title: "Fix Jellyfin Remote Streaming Buffering on Relay Playback"
seo_description: "Troubleshoot Jellyfin remote streaming buffering when playback routes through relay. Check relay status, bandwidth limits, and run a verification test."
keywords:
  - "jellyfin remote streaming buffering"
date: 2026-12-14T09:07:14+08:00
publishDate: 2026-12-14T09:07:14+08:00
draft: false
categories:
  - "Remote Access Troubleshooting"
category_slug: "remote-access-troubleshooting"
---

You are outside your home network and Jellyfin playback keeps buffering because it is routing through relay instead of a direct connection.

![Phone playing a video beside a laptop during a Plex remote access test](/images/plex-service-test.webp "Plex remote access playback test")

## Confirm Relay Is the Active Path
Open the Jellyfin dashboard while the remote stream is playing. Look for the active session and check whether the connection type shows relay. If it does, note the reported bitrate and whether it exceeds your configured remote streaming limit. A relay session that consistently sits at or near the limit is the likely cause of repeated buffering.

## Check Relay Bandwidth and Limits
In Jellyfin server settings, review the remote streaming bitrate limit and the relay bandwidth cap. If the cap is lower than the media bitrate, the server will throttle and buffer. Set the remote limit to a value your upload can sustain, then restart the server so the change takes effect. Also confirm no other remote users are consuming relay bandwidth at the same time.

## Run a Verification Test
Start a short remote playback of a low-bitrate file. Watch the dashboard for thirty seconds. If the session still shows relay and buffers, the relay path is saturated or misconfigured. If it switches to direct play or transcodes without buffering, the relay limit was the issue. This also helps isolate **jellyfin remote streaming buffering** from general network problems.

## Rollback and Recovery
If lowering the bitrate does not help, revert to the previous limit to avoid degrading other users. Then disable relay temporarily to force a direct connection test. If direct play works, the relay is the bottleneck and needs a higher cap or a different remote access method. If you need guided diagnosis, [Ask for help](/#consult).
