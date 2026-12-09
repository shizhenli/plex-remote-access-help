---
title: "CGNAT Blocks Port Forwarding: How to Confirm and Recover Plex Remote Access"
description: "Stuck at the CGNAT blocks port forwarding step? Learn how to confirm CGNAT, interpret router results, and recover Plex remote access when your ISP prevents port forwarding."
seo_title: "CGNAT Blocks Plex Port Forwarding: Confirm and Recover Remote Access"
seo_description: "Stuck at the CGNAT blocks port forwarding step? Learn how to confirm CGNAT, interpret router results, and recover Plex remote access when your ISP prevents port forwarding."
keywords:
  - "plex remote access port forwarding"
date: 2026-12-09T09:07:00+08:00
publishDate: 2026-12-09T09:07:00+08:00
draft: false
categories:
  - "Remote Access Troubleshooting"
category_slug: "remote-access-troubleshooting"
---

You're trying to set up **plex remote access port forwarding**, but your router can't expose the Plex port because your ISP uses CGNAT.

## Confirm the CGNAT Block

First, compare your router's WAN IP with the public IP Plex sees. In Plex, go to Settings > Remote Access and note the public IP shown. Then log into your router and find the WAN or Internet IP. If the WAN IP is in the 100.64.0.0/10 range, or it differs from the public IP, CGNAT is likely blocking you. A private WAN IP (like 192.168.x.x) also indicates you're behind another NAT layer.

Next, check your router's port forwarding page. Try to add a rule for the Plex port (default 32400). If the router refuses, or the rule saves but the port remains closed, CGNAT is the cause. You can also run a port check tool from outside your network; a closed result confirms the block.

## Verification Test

After confirming CGNAT, test whether remote access works at all. Disable remote access in Plex, then re-enable it. If it stays red or shows "Not available outside your network," and your router's WAN IP matches the CGNAT range, the block is confirmed. Do not keep changing port forwarding rules—they won't work.

## Recovery and Rollback

If you added any port forwarding rules, remove them to avoid conflicts. Then contact your ISP and ask for a public IPv4 address or to be taken off CGNAT. If that's not possible, consider a VPN with port forwarding or a relay service. As a rollback, you can always revert to Plex's default remote access settings and rely on Plex Relay (limited quality). For personalized guidance, [ask for help](/#consult).

![Phone playing a video beside a laptop during a Plex remote access test](/images/plex-service-test.webp "Plex remote access playback test")

Remember: CGNAT blocks port forwarding, so focus on getting a public IP rather than tweaking router settings.
