---
title: "Plex Remote Streaming Buffering: Fix Relay Playback Stalls"
description: "Stop Plex remote streaming buffering when playback routes through relay. Follow these checks to confirm the cause and restore smooth playback."
seo_title: "Plex Remote Streaming Buffering: Fix Relay Playback Stalls"
seo_description: "Stop Plex remote streaming buffering when playback routes through relay. Follow these checks to confirm the cause and restore smooth playback."
keywords:
  - "plex remote streaming buffering"
date: 2026-11-24T12:08:01+08:00
publishDate: 2026-11-24T12:08:01+08:00
draft: false
categories:
  - "Remote Access Troubleshooting"
category_slug: "remote-access-troubleshooting"
---

You are outside your home network, and Plex has switched to relay playback, but the video keeps buffering every few seconds.

## Confirm Relay Is the Active Path

Open the Plex client's playback info or dashboard while the stream is running. Look for "Relay" in the connection details. If it says "Indirect" or shows a relay server, that confirms the stream is not using a direct connection. A direct connection should show your server's public IP and port.

## Check the Relay Bandwidth Limit

In Plex Media Server, go to Settings > Network and find the relay setting. Note the relay bandwidth limit. Plex Relay has a hard **2 Mbps maximum** for streams (for Plex Pass and Remote Watch Pass), so you cannot raise it to 3 Mbps or higher. The server setting can only lower the cap. If it is below 2 Mbps, set it to 2 Mbps; if it is already at 2 Mbps, reduce the client's remote quality below 2 Mbps and retest. For higher quality, enable a direct remote connection instead of relying on Relay.

## Test a Lower Bitrate

If the relay limit is already at 2 Mbps and buffering continues, lower the remote streaming quality in the client to 2 Mbps or 1.5 Mbps. Play for two minutes. If it plays smoothly, your upload speed or the relay capacity available to your account is the bottleneck. This is a **plex remote streaming buffering** issue tied to bandwidth, not a server fault.

## Verification Test

After any change, stop the stream, wait ten seconds, and start it again. Watch the playback info for thirty seconds. A stable relay stream should show no repeated buffering icon and steady progress. If it still buffers, note the exact relay limit and client quality setting you used.

## Rollback and Recovery

If raising the relay limit causes other remote users to slow down, return it to the previous value. Then set the client to a lower quality as a temporary workaround. For a controlled diagnosis of your specific network,

![Phone playing a video beside a laptop during a Plex remote access test](/images/plex-service-test.webp "Plex remote access playback test")

[Ask for help](/#consult).
