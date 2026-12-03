---
title: "Relay Playback Buffers Repeatedly: Diagnose Jellyfin Remote Streaming"
description: "Remote playback routes through relay and buffers repeatedly. Follow these checks to confirm the cause and restore smooth playback."
seo_title: "Jellyfin Remote Streaming Buffering: Fix Relay Playback"
seo_description: "Remote playback routes through relay and buffers repeatedly. Follow these checks to confirm the cause and restore smooth playback."
keywords:
  - "jellyfin remote streaming buffering"
date: 2026-11-21T15:42:21+08:00
publishDate: 2026-11-21T15:42:21+08:00
draft: false
categories:
  - "Remote Access Troubleshooting"
category_slug: "remote-access-troubleshooting"
---

You are outside your home network, and your Jellyfin playback keeps buffering because it is routing through a relay instead of a direct connection.

## Confirm the Relay Path
Open the Jellyfin dashboard while the remote stream is active. Look at the active session details. If the connection shows as relayed or indirect, the server and client are not communicating directly. Note the reported bitrate; if it exceeds the relay's bandwidth cap, buffering is expected. A relay typically limits throughput, so high-bitrate files will stall repeatedly.

## Check Server Upload and Client Download
On the server, run a speed test and record the upload speed. On the client device, run a download test. If either is below the media bitrate plus overhead, the relay cannot keep up. Also check the server's remote access settings: if the public port is unreachable, Jellyfin falls back to relay. Verify the port is open and the server's local firewall allows it.

## Verification Test
Play a short, low-bitrate clip remotely. If it plays without buffering, the relay path is the bottleneck. Then play the original high-bitrate file again; if it buffers, the issue is confirmed as insufficient relay bandwidth. This is a common cause of **jellyfin remote streaming buffering**.

## Rollback and Recovery
If you changed port forwarding or firewall rules during diagnosis, revert them to the previous working state before testing again. Restart the Jellyfin service after any change. If direct connection still fails, disable relay on the client to force a direct attempt, but only if you have confirmed the port is reachable.

If these steps do not restore direct playback, [ask for help](/#consult) with your session details and speed test results.

![Phone playing a video beside a laptop during a Plex remote access test](/images/plex-service-test.webp "Plex remote access playback test")
