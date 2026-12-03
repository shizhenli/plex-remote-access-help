---
title: "Plex Relay Playback Buffers: Diagnose the Bandwidth Limit Before Changing Settings"
description: "Remote Plex playback keeps buffering through relay. Check the relay bandwidth limit, interpret the result, and run a verification test before changing settings."
seo_title: "Plex Relay Bandwidth Limit: Stop Remote Playback Buffering"
seo_description: "Remote Plex playback keeps buffering through relay. Check the relay bandwidth limit, interpret the result, and run a verification test before changing settings."
keywords:
  - "plex relay bandwidth limit"
date: 2026-11-21T15:43:13+08:00
publishDate: 2026-11-21T15:43:13+08:00
draft: false
categories:
  - "Remote Access Troubleshooting"
category_slug: "remote-access-troubleshooting"
---

Your Plex server is accessed outside the home network, and at the relay playback buffers step, playback keeps stalling before you can complete a controlled diagnosis.

## Confirm the Stream Is Actually Using Relay

On the Plex server, open Settings, then Remote Access. Note whether it says Fully accessible or Not available outside your network. On the remote client, open the playback info overlay and check whether the connection shows Indirect. If it shows Indirect, the stream is going through Plex Relay. That matters because relay is a fallback path, and its throughput is capped by the **plex relay bandwidth limit**. A low cap can cause repeated buffering even when your home upload speed is fine.

## Check the Relay Bandwidth Limit Value

In the server's Remote Access settings, find the relay bandwidth limit option. Read the current value. If it is set to 1 Mbps or 2 Mbps, that is your likely bottleneck. Interpret it this way: if the remote client's playback info shows a bitrate higher than the relay limit, buffering is expected. If the value is 1 Mbps and the video needs 4 Mbps, relay cannot keep up. Do not change it yet; record the number.

## Run a Verification Test

Play a low-bitrate file remotely, ideally under 1 Mbps, while still on relay. If it plays smoothly, the relay path works and the limit is the constraint. If it still buffers, the problem is not the limit alone. Stop playback and note the result before adjusting anything.

## Rollback and Recovery

If you raise the relay limit, note the original value first. If remote playback worsens or your upload saturates, restore the original setting. For persistent relay buffering, [ask for help](/#consult) before making further changes.

![Phone playing a video beside a laptop during a Plex remote access test](/images/plex-service-test.webp "Plex remote access playback test")
