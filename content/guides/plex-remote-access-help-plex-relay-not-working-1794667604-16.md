---
title: "Plex Relay Buffering on Remote Playback: A Step-by-Step Fix"
description: "Troubleshoot Plex relay buffering during remote playback. Check relay status, bandwidth limits, and server load to restore smooth streaming."
seo_title: "Plex Relay Not Working: Stop Remote Playback Buffering"
seo_description: "Troubleshoot Plex relay buffering during remote playback. Check relay status, bandwidth limits, and server load to restore smooth streaming."
keywords:
  - "plex relay not working"
date: 2026-11-25T10:05:49+08:00
publishDate: 2026-11-25T10:05:49+08:00
draft: false
categories:
  - "Remote Access Troubleshooting"
category_slug: "remote-access-troubleshooting"
---

You're trying to watch your Plex library remotely, but playback keeps buffering because it's routing through Plex Relay instead of a direct connection.

## Confirm Relay Status and the Fixed Cap

Open Plex Web, go to Settings > Remote Access, and confirm whether "Relay" is enabled. If it is on, Plex falls back to Relay when direct access fails. Do not try to raise the Relay bandwidth limit: Plex Relay is capped at **2 Mbps maximum** for streams, and the server setting cannot be raised above that cap. If playback buffers, lower the remote stream quality in the client to 2 Mbps or lower. For higher quality, fix direct remote access instead of looking for a larger Relay allowance.

## Verify Server Upload Speed

Run a speed test on the server machine. Relay traffic passes through Plex's servers, so your upload speed caps playback. If upload is below 5 Mbps, lower the remote stream quality in the client app (e.g., 2 Mbps 720p) to reduce buffering.

## Check Server CPU and Transcoding

During remote playback, open Plex Dashboard and look at the Now Playing section. If the stream shows "Transcode," the server may be overloaded. Stop other streams or disable transcoding by setting the client to "Direct Play" if the file format allows. High CPU usage during relay playback often causes repeated buffering.

## Verification Test

After making changes, play a remote video for two minutes. If buffering stops, Relay is working within its 2 Mbps limit and the lower client bitrate was enough. If it persists, check the direct path instead of changing the Relay cap: open Plex Settings > Remote Access, confirm the public port is reachable, and test from a different external network. If direct access also buffers, the issue is your upload speed or network, not Relay.

## Rollback Note

If the lower client quality or direct-access change makes playback worse, restore the previous client quality and Remote Access settings. Keep a note of the original values before changing them; do not restore any Relay value above 2 Mbps.

If these steps don't resolve your **plex relay not working** issue,

![Phone playing a video beside a laptop during a Plex remote access test](/images/plex-service-test.webp "Plex remote access playback test")

[Ask for help](/#consult) for a guided diagnosis.
