---
title: "Plex CGNAT Remote Access: When Port Forwarding Is Blocked and How to Recover"
description: "Stuck at CGNAT blocking Plex port forwarding? Learn how to confirm the block, test remote access, and recover your setup safely."
seo_title: "Plex CGNAT Remote Access: Fix Blocked Port Forwarding"
seo_description: "Stuck at CGNAT blocking Plex port forwarding? Learn how to confirm the block, test remote access, and recover your setup safely."
keywords:
  - "plex cgnat remote access"
date: 2026-12-07T11:06:40+08:00
publishDate: 2026-12-07T11:06:40+08:00
draft: false
categories:
  - "Remote Access Troubleshooting"
category_slug: "remote-access-troubleshooting"
---

You are trying to set up Plex remote access, but your router cannot expose the Plex port because your ISP uses CGNAT.

## Confirm the CGNAT block

First, compare your router's WAN IP with the public IP seen by external services. On the Plex server, open a browser and visit a site that shows your public IP. Then check your router's status page for its WAN address. If the WAN address falls in the 100.64.0.0/10 range, or differs from the public IP, CGNAT is active. This means port forwarding on your router will never work for inbound Plex traffic.

## Test whether remote access is truly blocked

Disable Plex Relay temporarily in Plex settings, then try to access your server from a mobile network outside your home. If it fails while the router forward is correctly configured, the block is confirmed. Re-enable Relay afterward to avoid losing indirect access.

## Recover without port forwarding

Since CGNAT blocks port forwarding, you need an outbound tunnel or a relay. Enable Plex Relay as a fallback, but expect lower quality and bandwidth limits. For better performance, use a VPN with port forwarding or a reverse tunnel service that supports TCP. Configure the tunnel to point to your Plex server's local IP and port 32400, then set Plex's manual public port to match the tunnel's assigned port. This restores remote access without relying on inbound router rules.

## Rollback note

If a tunnel or VPN change breaks local access, revert to your previous network settings and re-enable Relay. Keep a note of your original router configuration before making changes.

![Phone playing a video beside a laptop during a Plex remote access test](/images/plex-service-test.webp "Plex remote access playback test")

For personalized help with your **plex cgnat remote access** situation, [ask for help](/#consult).
