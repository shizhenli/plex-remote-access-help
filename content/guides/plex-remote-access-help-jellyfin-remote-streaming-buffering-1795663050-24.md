---
title: "Relay Playback Buffers Repeatedly: Diagnose the Relay Path Before Changing Settings"
description: "Remote playback keeps buffering through relay. Follow these focused checks to confirm the relay path, test direct play, and recover without breaking your setup."
seo_title: "Jellyfin Remote Streaming Buffering Through Relay: Fix It"
seo_description: "Remote playback keeps buffering through relay. Follow these focused checks to confirm the relay path, test direct play, and recover without breaking your setup."
keywords:
  - "jellyfin remote streaming buffering"
date: 2026-12-06T11:06:40+08:00
publishDate: 2026-12-06T11:06:40+08:00
draft: false
categories:
  - "Remote Access Troubleshooting"
category_slug: "remote-access-troubleshooting"
---

You are outside your home network, playback is routing through relay, and it buffers every few seconds before you can finish a controlled diagnosis.

## Confirm the relay path

Open the server dashboard while the stream is running. Look at the session details and note whether the connection shows as relay or indirect. If it does, the server is not reachable directly from the client. That is the condition causing the repeated buffering.

## Check the three relay culprits

First, verify remote access is enabled and the public port is reachable. A green status alone does not prove the port is open. Second, check the upload speed of your home connection. Relay traffic is capped and shared, so a low upload ceiling will buffer even on a fast download link. Third, inspect the client's network. A restrictive mobile carrier or public Wi-Fi may block direct connections, forcing relay.

Interpretation: if the dashboard shows relay and your upload is below the stream bitrate, the buffering is expected. If upload is sufficient but relay persists, the port or client network is the blocker.

## Run a verification test

Lower the remote stream quality to 2 Mbps in the client, then play a short clip. If it plays without buffering, the relay path is the limit, not the media. Next, test from a different external network. If direct play appears there, the original client network was forcing relay.

## Rollback and recovery

If a change makes remote access worse, revert the last port or firewall edit and restart the server service. Do not stack multiple fixes at once. For persistent **jellyfin remote streaming buffering** through relay, document the session details and

![Phone playing a video beside a laptop during a Plex remote access test](/images/plex-service-test.webp "Plex remote access playback test")

[Ask for help](/#consult) before altering router rules again.
