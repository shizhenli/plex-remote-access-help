---
title: "Router Replacement Broke Plex Playback? Diagnose the Green Light"
description: "Plex shows remote access is green after a router change, but remote clients can't play. Follow these focused checks to diagnose port forwarding, firewall, and DNS issues and restore playback."
seo_title: "Plex Remote Access Not Working After Router Change: Green Light but No Playback"
seo_description: "Plex shows remote access is green after a router change, but remote clients can't play. Follow these focused checks to diagnose port forwarding, firewall, and DNS issues and restore playback."
keywords:
  - "plex remote access not working after router change"
date: 2026-12-02T11:06:31+08:00
publishDate: 2026-12-02T11:06:31+08:00
draft: false
categories:
  - "Remote Access Troubleshooting"
category_slug: "remote-access-troubleshooting"
---

You replaced your router, Plex still shows remote access as available, but remote clients cannot play anything. This is a common **plex remote access not working after router change** symptom: the status light is green, yet playback fails because the new router is not passing the right traffic or the server's address changed.

## Confirm the server's current LAN IP and Plex port

On the Plex server, open Settings > Network and note the LAN IP and the manually specified public port (if any). Then check your new router's DHCP client list. If the server's IP is different from what Plex reports, reserve that IP in the router or set a static IP on the server. A mismatch here often leaves the green status but breaks playback.

## Verify port forwarding on the new router

In the router's port forwarding settings, confirm a rule exists for TCP traffic to the Plex server's current IP on the exact port Plex uses. If the rule points to an old IP, edit it. Also check that the router's firewall or any parental controls are not blocking that port. After saving, reboot the router once.

## Test from outside your network

Disable Wi-Fi on a phone using cellular data, then open the Plex app and play a short video. If it plays, the fix is confirmed. If it still fails, go back to Plex Settings > Remote Access and toggle it off and on to refresh the mapping.

## Rollback note

If playback still fails after these steps, restore the previous router's port forwarding rule exactly as it was and retest. Keep a note of the working configuration before making further changes.

If you need a guided review,

![Phone playing a video beside a laptop during a Plex remote access test](/images/plex-service-test.webp "Plex remote access playback test")

[Ask for help](/#consult).
