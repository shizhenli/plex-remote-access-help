---
title: "Plex Relay Not Working: Stop Buffering on Remote Playback"
description: "Fix Plex relay buffering during remote playback with focused checks on relay status, bandwidth, and server settings. Verify with a test and recover if needed."
seo_title: "Plex Relay Buffering Fix: Diagnose and Restore Smooth Remote Playback"
seo_description: "Fix Plex relay buffering during remote playback with focused checks on relay status, bandwidth, and server settings. Verify with a test and recover if needed."
keywords:
  - "plex relay not working"
date: 2026-12-15T09:07:10+08:00
publishDate: 2026-12-15T09:07:10+08:00
draft: false
categories:
  - "Remote Access Troubleshooting"
category_slug: "remote-access-troubleshooting"
---

You are outside your home network, Plex routes playback through relay, and it buffers repeatedly before you can finish a proper diagnosis. This article walks you through a controlled check to confirm whether the relay is the bottleneck and how to restore smooth playback.

![Phone playing a video beside a laptop during a Plex remote access test](/images/plex-service-test.webp "Plex remote access playback test")

## Check Relay Status and Bandwidth

Open Plex Web, go to Settings > Remote Access, and note the relay status. If it shows "Relay" or "Indirect," the connection is not direct. Next, check the reported upload speed. A relay stream is capped at 1 Mbps for free users and 2 Mbps for Plex Pass; if your media bitrate exceeds that, buffering is expected. Lower the remote streaming quality in the client to 1 Mbps and retry. If buffering stops, the issue is bandwidth, not a broken relay.

## Confirm Server-Side Relay Settings

In Settings > Network, ensure "Enable Relay" is checked. Then inspect your router's port forwarding for TCP 32400; if it is closed, Plex falls back to relay. Test the port with an online checker. If closed, fix the forward and retest. If the port is open but relay still engages, the server may be behind CGNAT, which prevents direct connections. In that case, relay is your only path, and you must reduce bitrate or contact your ISP for a public IP.

## Verification Test

Play a 5-minute clip remotely at the lowered quality. If it plays without buffering, relay is working within its limits. If it still buffers, note whether the relay icon appears; if it does, the relay itself is functional but constrained.

## Rollback and Recovery

If changes worsen access, revert the quality setting and re-enable relay. For persistent issues, [Ask for help](/#consult) to review your setup. A final check: restart the Plex Media Server service and retest; if **plex relay not working** persists, capture logs for further analysis.
