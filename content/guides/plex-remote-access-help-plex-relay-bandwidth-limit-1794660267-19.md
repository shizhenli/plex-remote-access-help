---
title: "Plex Relay Bandwidth Limit: Why Remote Playback Keeps Buffering and How to Fix It"
description: "Remote Plex playback keeps buffering through relay? Learn how to check the relay bandwidth limit, interpret results, and verify a fix without guesswork."
seo_title: "Plex Relay Bandwidth Limit: Stop Remote Buffering"
seo_description: "Remote Plex playback keeps buffering through relay? Learn how to check the relay bandwidth limit, interpret results, and verify a fix without guesswork."
keywords:
  - "plex relay bandwidth limit"
date: 2026-11-21T15:42:21+08:00
publishDate: 2026-11-21T15:42:21+08:00
draft: false
categories:
  - "Remote Access Troubleshooting"
category_slug: "remote-access-troubleshooting"
---

**plex relay bandwidth limit**. ## Understand the relay bottleneck

You are outside your home network, playback switches to relay, and it buffers every few seconds, so you need a controlled way to confirm whether the relay bandwidth limit is the cause.

## Check the relay limit

On the Plex server, open Settings > Remote Access and note whether Relay is enabled. Then open Settings > Network and find the relay upload limit. The default is 1 Mbps, which is enough for low-bitrate audio but not for typical video. If the limit is set to 1 Mbps, that is your likely bottleneck. Raise it to a value your home upload can sustain, such as 3–4 Mbps for 720p, and save. Do not set it above your measured upload speed.

## Interpret the result

If the limit was 1 Mbps and you raised it, retry the same remote video. If buffering stops, the relay limit was the cause. If buffering continues at the same rate, the relay path itself is congested or your upload is saturated, and you should test direct play instead.

## Verification test

From the remote device, play a 2–3 minute clip at the same quality. Watch for the first 60 seconds. Successful verification means no buffering and the stream reports a bitrate below your new limit. If it still buffers, note the reported bitrate and compare it to the limit.

## Rollback and recovery

If raising the limit causes other remote users to stutter, lower it back to the previous value and ask remote users to reduce playback quality. Keep a note of the original setting so you can restore it. For a guided review of your relay configuration, [ask for help](/#consult).

![Phone playing a video beside a laptop during a Plex remote access test](/images/plex-service-test.webp "Plex remote access playback test")
