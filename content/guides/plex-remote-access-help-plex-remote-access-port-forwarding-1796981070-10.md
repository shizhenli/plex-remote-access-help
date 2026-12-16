---
title: "CGNAT Blocks Plex Port Forwarding: Confirm the Cause and Restore Remote Access"
description: "Your router can't forward the Plex port because your ISP uses CGNAT. Follow these steps to confirm the block, test alternatives, and recover remote access safely."
seo_title: "CGNAT Blocks Plex Port Forwarding: Confirm and Fix Remote Access"
seo_description: "Your router can't forward the Plex port because your ISP uses CGNAT. Follow these steps to confirm the block, test alternatives, and recover remote access safely."
keywords:
  - "plex remote access port forwarding"
date: 2026-12-16T09:07:14+08:00
publishDate: 2026-12-16T09:07:14+08:00
draft: false
categories:
  - "Remote Access Troubleshooting"
category_slug: "remote-access-troubleshooting"
---

You are trying to set up **plex remote access port forwarding**, but your router cannot expose the Plex port because your ISP uses CGNAT.

## Confirm the CGNAT block

First, verify that CGNAT is the actual cause. On the Plex server, open a terminal or command prompt and run `tracert` (Windows) or `traceroute` (macOS/Linux) to a public address such as `8.8.8.8`. If the first few hops show private addresses like `10.x.x.x`, `172.16.x.x`–`172.31.x.x`, or `192.168.x.x`, that is normal for your own router. The key sign is a hop with a public-looking address that still belongs to the ISP's shared pool—often in the `100.64.0.0/10` range. Next, compare the WAN IP shown in your router's status page with the public IP returned by a site like `whatismyip.com`. If they differ, your router is behind carrier-grade NAT and cannot forward ports.

## Test and recover

A simple verification test: from a device outside your home network, try to reach your Plex server using its public IP and the port you configured. If the connection times out or is refused, CGNAT is blocking it. Do not keep changing router settings—they cannot override the ISP's NAT.

![Phone playing a video beside a laptop during a Plex remote access test](/images/plex-service-test.webp "Plex remote access playback test")

Rollback note: if you previously changed port forwarding rules, restore them to their original state to avoid conflicts. Then contact your ISP and ask for a public IPv4 address or a CGNAT opt-out. If that is not available, consider a VPN with port forwarding or a relay service. After any change, restart Plex and retest from outside. If you need a guided diagnosis, [Ask for help](/#consult).
