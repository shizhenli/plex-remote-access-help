---
title: "Plex Remote Streaming Buffering: Fix Relay Playback That Keeps Buffering"
description: "Remote Plex playback keeps buffering because it is routing through Relay. Check your remote access status, test direct connection, and recover if needed."
seo_title: "Plex Remote Streaming Buffering: Fix Relay Playback That Keeps Buffering"
seo_description: "Remote Plex playback keeps buffering because it is routing through Relay. Check your remote access status, test direct connection, and recover if needed."
keywords:
  - "plex remote streaming buffering"
date: 2026-11-21T15:42:21+08:00
publishDate: 2026-11-21T15:42:21+08:00
draft: false
categories:
  - "Remote Access Troubleshooting"
category_slug: "remote-access-troubleshooting"
---

You are outside your home network and Plex playback keeps buffering because the stream is going through Relay instead of a direct connection. This article focuses on that specific relay-buffering step so you can complete a controlled diagnosis.

## Confirm Whether Playback Is Actually Using Relay

Open Plex Web on the remote device, start the problematic video, and open the Now Playing dashboard on the server. Look at the stream details. If it shows Relay, note the reported bandwidth. Relay is intentionally limited, so repeated buffering at this stage is expected behavior, not a separate fault. If it shows Direct or Indirect, stop here; this is a different issue.

## Check the Remote Access Status and Port

On the server, go to Settings > Remote Access. Confirm it is enabled and note whether it shows Fully accessible or Not available outside your network. If it is not fully accessible, the server cannot accept direct remote connections and will fall back to Relay. Check that the manually specified port, if any, matches your router forwarding rule, and that the server's local IP has not changed. A mismatch here explains the relay fallback.

## Verification Test

After correcting the port or address, click Retry on the Remote Access page and wait for the status to update. Then repeat the remote playback test and check Now Playing again. Success means the stream no longer shows Relay and buffering stops at normal bitrates. If it still shows Relay, the fallback is confirmed and needs a direct-connection fix rather than a player setting change.

## Rollback and Recovery

If your changes make remote access worse, revert the port and forwarding rule to the previous values and re-enable Relay as a temporary fallback so playback remains possible. Keep notes of the original settings before retesting.

If relay playback still buffers after these checks, treat it as unresolved **plex remote streaming buffering** and get a second set of eyes on the configuration.

![Phone playing a video beside a laptop during a Plex remote access test](/images/plex-service-test.webp "Plex remote access playback test")

[Ask for help](/#consult) with your Remote Access status and Now Playing details.
