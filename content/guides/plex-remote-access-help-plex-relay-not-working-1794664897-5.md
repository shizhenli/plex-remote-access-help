---
title: "Plex Relay Not Working: Fix Relay Playback Buffering"
description: "Troubleshoot Plex relay playback buffering with focused checks, result interpretation, and a verification test to restore smooth remote streaming."
seo_title: "Plex Relay Not Working: Stop Relay Playback Buffering"
seo_description: "Troubleshoot Plex relay playback buffering with focused checks, result interpretation, and a verification test to restore smooth remote streaming."
keywords:
  - "plex relay not working"
date: 2026-11-21T15:42:45+08:00
publishDate: 2026-11-21T15:42:45+08:00
draft: false
categories:
  - "Remote Access Troubleshooting"
category_slug: "remote-access-troubleshooting"
---

You are outside your home network, Plex falls back to relay, and playback buffers every few seconds. This is a relay bandwidth or routing problem, not a general remote access failure. Work through the checks below in order and stop as soon as the verification test passes.

## Check relay bandwidth and server upload

In Plex Web, open Settings > Remote Access. Confirm relay is enabled and note the relay quality limit. Then run a speed test from the server machine and record the upload result. Interpretation: if upload is below roughly 2 Mbps, relay cannot sustain even low-bitrate playback and will buffer. If upload is healthy but relay still buffers, the relay path itself is congested.

## Check the client stream settings

On the remote device, open the playback settings for the affected item. Set quality to a fixed low value such as 720p 2 Mbps and disable automatic quality adjustment. Interpretation: if buffering stops at a fixed low bitrate, the relay tunnel is bandwidth-limited; if it persists, move to the next check.

## Check for competing relay sessions

In Plex Dashboard, inspect active streams. Count how many remote streams are using relay simultaneously. Interpretation: relay shares one tunnel, so two or more relay streams can exhaust it. Pause all but one and retest.

## Verification test

Play a five-minute clip remotely with the fixed low quality setting. Success means playback runs without repeated buffering for the full clip. If it still buffers, relay is not working for your current network path and you need direct remote access instead.

## Rollback and recovery

If changes make things worse, re-enable automatic quality and restore the previous relay setting. Then request a focused review through

![Phone playing a video beside a laptop during a Plex remote access test](/images/plex-service-test.webp "Plex remote access playback test")

[Ask for help](/#consult) before changing router or firewall rules. This keeps your **plex relay not working** issue from spreading into a broader remote access outage.
