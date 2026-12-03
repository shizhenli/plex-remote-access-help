---
title: "Plex Remote Access Port Forwarding Blocked by CGNAT: Confirm and Recover"
description: "Plex remote access port forwarding fails when your ISP uses CGNAT. Learn how to confirm the block, test your workaround, and recover if needed."
seo_title: "Plex Remote Access Port Forwarding Blocked by CGNAT: Fix"
seo_description: "Plex remote access port forwarding fails when your ISP uses CGNAT. Learn how to confirm the block, test your workaround, and recover if needed."
keywords:
  - "plex remote access port forwarding"
date: 2026-11-21T15:42:45+08:00
publishDate: 2026-11-21T15:42:45+08:00
draft: false
categories:
  - "Remote Access Troubleshooting"
category_slug: "remote-access-troubleshooting"
---

You're setting up Plex remote access, but your router can't forward the Plex port because your ISP uses CGNAT.

## Confirm CGNAT is the cause

First, compare your router's WAN IP with the public IP Plex sees. On your router's status page, find the WAN or internet IP. Then, from a device on your network, visit a site like whatismyip.com. If the router's WAN IP is in a private range (10.x.x.x, 172.16.x.x–172.31.x.x, or 192.168.x.x) or differs from the public IP, CGNAT is likely blocking your **plex remote access port forwarding**. Also check your ISP account page for a "CGNAT" or "shared IP" note. If both IPs match, CGNAT is not the issue and you should revisit your router's port forward rule.

## Test your workaround

Since CGNAT prevents inbound port forwarding, use Plex Relay as a temporary path. In Plex Web, go to Settings > Remote Access and ensure "Enable Relay" is on. Then, from a cellular connection (not your home Wi-Fi), open the Plex app and play a video. If it plays, Relay is working; expect lower quality and possible bandwidth limits. If it fails, note the error and check that your server is online.

## Recover if needed

If Relay doesn't work, turn it off to restore your previous state. Then contact your ISP and ask for a public IPv4 address or a CGNAT opt-out; some providers offer this for a fee or on request. Alternatively, consider a VPN with port forwarding or a reverse proxy tunnel. Document your original router settings before making changes so you can roll back.

For personalized help with your exact setup, [ask for help](/#consult).

![Phone playing a video beside a laptop during a Plex remote access test](/images/plex-service-test.webp "Plex remote access playback test")
