---
title: "Plex Port Forwarding Not Working Due to CGNAT: Confirm and Recover"
description: "Plex port forwarding not working because your ISP uses CGNAT? Learn how to confirm CGNAT, test your WAN IP, and recover remote access with practical steps."
seo_title: "Plex Port Forwarding Not Working Because of CGNAT: Confirm and Recover"
seo_description: "Plex port forwarding not working because your ISP uses CGNAT? Learn how to confirm CGNAT, test your WAN IP, and recover remote access with practical steps."
keywords:
  - "plex port forwarding not working"
date: 2026-12-03T11:06:46+08:00
publishDate: 2026-12-03T11:06:46+08:00
draft: false
categories:
  - "Remote Access Troubleshooting"
category_slug: "remote-access-troubleshooting"
---

You're trying to set up Plex remote access, but your router can't expose the Plex port because your ISP uses CGNAT, leaving you stuck before you can complete a controlled diagnosis.

## Confirm CGNAT Is the Cause

First, compare your router's WAN IP with the public IP Plex sees. On your router's status page, find the WAN or Internet IP. Then, from a device on the same network, visit a site like whatismyip.com or ask Plex support to check. If the WAN IP is in a private range (10.x.x.x, 172.16-31.x.x, 192.168.x.x) or in the shared 100.64.0.0/10 range, CGNAT is likely. If the WAN IP differs from the public IP, that also indicates CGNAT or double NAT. This is why **plex port forwarding not working** often points to CGNAT rather than a router misconfiguration.

## Verify with a Direct Test

Temporarily set a manual port forward in your router for the Plex port (e.g., 32400) to your server's LAN IP. Then, from outside your network (using cellular data), try to reach your public IP:32400 in a browser. If it times out or refuses connection, CGNAT is blocking the inbound port. If it works, CGNAT is not the issue.

## Recovery and Workarounds

If CGNAT is confirmed, contact your ISP and request a public IPv4 address or ask about CGNAT opt-out. If unavailable, use Plex Relay (enable Relay in Plex settings) as a fallback, though it may limit bandwidth. Alternatively, set up a VPN with port forwarding or use a reverse tunnel service. Document your original router settings before changes so you can roll back if needed.

For personalized guidance on your setup,

![Phone playing a video beside a laptop during a Plex remote access test](/images/plex-service-test.webp "Plex remote access playback test")

[Ask for help](/#consult).
