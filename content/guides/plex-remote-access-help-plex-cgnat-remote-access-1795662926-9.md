---
title: "Plex CGNAT Remote Access: When the Router Can't Expose Your Plex Port"
description: "Stuck at the CGNAT blocks port forwarding step? Learn how to confirm CGNAT, interpret router results, and recover Plex remote access with a focused diagnosis."
seo_title: "Plex CGNAT Remote Access: Fix Port Forwarding Blocked by ISP"
seo_description: "Stuck at the CGNAT blocks port forwarding step? Learn how to confirm CGNAT, interpret router results, and recover Plex remote access with a focused diagnosis."
keywords:
  - "plex cgnat remote access"
date: 2026-12-01T09:06:48+08:00
publishDate: 2026-12-01T09:06:48+08:00
draft: false
categories:
  - "Remote Access Troubleshooting"
category_slug: "remote-access-troubleshooting"
---

You're trying to set up Plex remote access, but your router won't let you forward the Plex port because your ISP uses CGNAT. This article helps you confirm that CGNAT is the blocker and decide your next move.

## Confirm CGNAT Is the Cause

First, compare your router's WAN IP with the public IP seen by the internet. On your router's status page, find the WAN IPv4 address. Then, from a device on the same network, visit a site that shows your public IP. If the router's WAN IP falls in the 100.64.0.0/10 range (100.64.x.x to 100.127.x.x) or differs from the public IP, CGNAT is likely active. That means port forwarding on your router cannot expose the Plex port to the outside world.

Next, check your Plex server's remote access settings. If Plex shows "Not available outside your network" and the manual port forward fails because the router has no public IP, you've confirmed the block. This is the classic **plex cgnat remote access** scenario: the router simply cannot open a port that the ISP hasn't assigned to you.

## Verification Test

After confirming CGNAT, test whether an external connection can reach your Plex port. Use an online port checker against your public IP and the Plex port (32400 by default). If the result is "closed" or "filtered," CGNAT is blocking it. If it's "open," recheck your router's port forward rule and Plex settings.

## Rollback and Recovery

If you changed router settings while testing, revert them to avoid conflicts. Then contact your ISP and ask for a public IPv4 address or a CGNAT opt-out. If that's not possible, consider a relay or VPN solution. For personalized guidance,

![Phone playing a video beside a laptop during a Plex remote access test](/images/plex-service-test.webp "Plex remote access playback test")

[Ask for help](/#consult).
