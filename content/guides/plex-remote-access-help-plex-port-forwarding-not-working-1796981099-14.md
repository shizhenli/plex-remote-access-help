---
title: "Plex Port Forwarding Not Working Due to CGNAT: A Step-by-Step Recovery"
description: "Plex port forwarding not working because your ISP uses CGNAT? Learn how to confirm CGNAT, test your public IP, and recover remote access with a practical workaround."
seo_title: "Plex Port Forwarding Not Working: CGNAT Fix & Recovery"
seo_description: "Plex port forwarding not working because your ISP uses CGNAT? Learn how to confirm CGNAT, test your public IP, and recover remote access with a practical workaround."
keywords:
  - "plex port forwarding not working"
date: 2026-12-18T09:07:11+08:00
publishDate: 2026-12-18T09:07:11+08:00
draft: false
categories:
  - "Remote Access Troubleshooting"
category_slug: "remote-access-troubleshooting"
---

You're trying to set up Plex remote access, but the router won't forward the Plex port because your ISP uses CGNAT.

## Confirm CGNAT Is the Cause

First, verify the block. On the Plex server, open a browser and visit a site that shows your public IP. Then log in to your router and find its WAN IP address. If the WAN IP is in a private range (10.x.x.x, 172.16.x.x–172.31.x.x, or 192.168.x.x) or in the shared 100.64.x.x–100.127.x.x range, and it differs from the public IP you saw, CGNAT is almost certainly active. A matching public IP means CGNAT is not the issue and you should check the port forward rule itself.

## Test the Port Externally

With the port forward rule in place, use an online port checker against your public IP and the Plex port (default 32400). If the result is "closed" or "filtered" while the router shows the rule as enabled, that confirms the ISP is blocking inbound connections. This is the expected outcome when **plex port forwarding not working** is caused by CGNAT.

## Recover Remote Access

You cannot open a port through CGNAT. Instead, use Plex Relay as a temporary fallback: in Plex Settings > Remote Access, enable Relay. This routes traffic through Plex's servers, though bandwidth is limited. For a permanent fix, contact your ISP and request a public IPv4 address or ask about their static IP option. Alternatively, set up a VPN with port forwarding or a reverse tunnel service.

## Rollback Note

If you changed router settings while testing, restore the previous port forward rule or remove the test rule to avoid conflicts. Disable Relay once a public IP or tunnel is working.

![Phone playing a video beside a laptop during a Plex remote access test](/images/plex-service-test.webp "Plex remote access playback test")

If you need help interpreting your results, [Ask for help](/#consult).
