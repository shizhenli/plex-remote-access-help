---
title: "Plex Port Forwarding Not Working When CGNAT Blocks the Port"
description: "Fix Plex port forwarding when CGNAT prevents the router from exposing the Plex port. Confirm CGNAT, test alternatives, and recover remote access."
seo_title: "Plex Port Forwarding Not Working When CGNAT Blocks the Port"
seo_description: "Fix Plex port forwarding when CGNAT prevents the router from exposing the Plex port. Confirm CGNAT, test alternatives, and recover remote access."
keywords:
  - "plex port forwarding not working"
date: 2026-12-11T09:07:12+08:00
publishDate: 2026-12-11T09:07:12+08:00
draft: false
categories:
  - "Remote Access Troubleshooting"
category_slug: "remote-access-troubleshooting"
---

You're trying to set up Plex remote access, but your router can't forward the Plex port because your ISP uses CGNAT.

## Confirm CGNAT is the blocker

First, verify the problem is CGNAT and not a simple router mistake. Log in to your router and find its WAN or internet IP address. Then visit a site that shows your public IP. If the router's WAN address is in a private range (10.x.x.x, 172.16.x.x–172.31.x.x, or 192.168.x.x) or differs from the public IP, CGNAT is likely active. Also check the Plex remote access page: if it shows a port but never becomes reachable, and your router's port-forward rule points to the server's LAN IP, CGNAT is the cause. A router rule cannot expose a port that the ISP never routes to you.

## Test whether the port is reachable

From outside your home network, use an online port checker against your public IP and the Plex port (default 32400). If it reports closed or filtered while the router rule is correct, the ISP is not passing the port. This confirms **plex port forwarding not working** due to CGNAT, not a Plex misconfiguration.

## Workarounds and recovery

Ask your ISP for a public or static IP; if they offer one, enable it and re-test the port. Otherwise, use Plex Relay (enabled by default) for remote access, accepting lower quality, or set up a VPN that gives your server a routable address. If you change router settings during testing, note the original values so you can roll back. To recover, disable any temporary port-forward rule and restart the Plex server, then confirm local playback still works before retrying remote access.

![Phone playing a video beside a laptop during a Plex remote access test](/images/plex-service-test.webp "Plex remote access playback test")

If you need a guided diagnosis, [ask for help](/#consult).
