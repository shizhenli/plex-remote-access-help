---
title: "Plex Relay Buffering During Remote Playback: Diagnose and Fix"
description: "Remote Plex playback stuck on relay and buffering? Follow these checks to confirm relay use, test direct connection, and restore smooth playback."
seo_title: "Plex Remote Streaming Buffering via Relay: Step-by-Step Fix"
seo_description: "Remote Plex playback stuck on relay and buffering? Follow these checks to confirm relay use, test direct connection, and restore smooth playback."
keywords:
  - "plex remote streaming buffering"
date: 2026-11-29T09:05:52+08:00
lastmod: 2026-11-29T21:23:41+08:00
publishDate: 2026-11-29T09:05:52+08:00
draft: false
categories:
  - "Remote Access Troubleshooting"
category_slug: "remote-access-troubleshooting"
---

**plex remote streaming buffering**. You're outside your home network, Plex is routing playback through relay, and the stream buffers every few seconds instead of playing smoothly.

## Confirm Relay Is Actually in Use

Open the Plex client's playback info (or the server dashboard) during playback. Look for "Relay" or "Indirect" in the connection status. If it says "Direct" or shows a local/remote IP, relay isn't the cause and you should stop here. If it says Relay, continue.

## Check the Relay Bandwidth Cap

Plex Relay is capped at a **2 Mbps maximum** for streams (for Plex Pass and Remote Watch Pass). Do not look for a server-side Relay setting that raises it above 2 Mbps. If the stream must use Relay, lower the client's remote streaming quality to 2 Mbps or lower and retest. For higher quality, set up direct remote access.

## Test a Direct Connection

The Relay toggle belongs to the Plex Media Server's Network settings, not the client, and turning Relay off does not create a direct connection. To test a direct path, fix Remote Access/port forwarding first and confirm the client's playback info says Direct; if it still says Relay/Indirect, the direct path is not established. While Relay is active, lower the client's remote quality to 2 Mbps or below for a usable comparison. If playback is smooth only at low quality, Relay capacity is the limit; if it buffers at low quality too, check server upload and the file bitrate.

## Verification Test

Play a short clip at a bitrate under the relay cap (for example, 720p at 1.5 Mbps). If it plays smoothly through relay, relay itself works and the fix is to enable direct remote access or transcode lower. If it still buffers, run a speed test from the server's network and compare upload speed to the file bitrate.

## Rollback and Recovery

If changes make remote access worse, revert the Remote Access or client-quality change to its previous value and restart the Plex server. For persistent relay buffering that survives these checks, include the playback-info connection type, tested bitrate, server upload speed, and Plex server version in your request.

![Phone playing a video beside a laptop during a Plex remote access test](/images/plex-service-test.webp "Plex remote access playback test")

[Ask for help](/#consult) with your playback info screenshot and relay cap value.
