---
title: "Plex Remote Access Green After Router Change: Why Playback Still Fails"
description: "After a router change, Plex remote access shows green but playback fails. Learn how to diagnose port forwarding, firewall, and DNS issues to restore remote streaming."
seo_title: "Plex Remote Access Not Working After Router Change: Green Status, No Playback"
seo_description: "After a router change, Plex remote access shows green but playback fails. Learn how to diagnose port forwarding, firewall, and DNS issues to restore remote streaming."
keywords:
  - "plex remote access not working after router change"
date: 2026-12-10T09:04:26+08:00
publishDate: 2026-12-10T09:04:26+08:00
draft: false
categories:
  - "Remote Access Troubleshooting"
category_slug: "remote-access-troubleshooting"
---

You replaced your router, and now Plex remote access shows green but remote clients cannot play anything. This is a common **plex remote access not working after router change** symptom, and it usually points to a port forwarding or firewall mismatch.

![Phone playing a video beside a laptop during a Plex remote access test](/images/plex-service-test.webp "Plex remote access playback test")

## Confirm the Green Status Is Real

Open Plex Web, go to Settings > Remote Access. If it shows green, note the public port Plex reports (e.g., 32400). Then, from a device outside your network, try to open http://[your-public-IP]:[port]/web in a browser. If it loads, the port is open; if it times out, the green status is misleading. Also check your router's UPnP or port forwarding table to see if the rule exists and points to your server's current LAN IP.

## Check Port Forwarding and Firewall

On the new router, ensure a TCP port forward rule sends the external port to your Plex server's LAN IP on port 32400. If your server's IP changed after the router swap, update the rule. Next, verify the server's firewall allows inbound TCP 32400. On Windows, check Windows Defender Firewall > Advanced Settings > Inbound Rules for Plex. On Linux, run sudo ufw status and allow 32400/tcp if needed.

## Verification Test

From a remote device, play a short video. If it plays, remote access is restored. If it still fails, use canyouseeme.org to test the public port. A closed result means the router or ISP is blocking it.

## Rollback and Recovery

If changes break local access, reboot the router and server, then re-enable UPnP temporarily to restore automatic rules. Document the working port forward before making further changes. For personalized help, [ask for help](/#consult).
