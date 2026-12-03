---
title: "Plex Port Forwarding Not Working: When CGNAT Blocks the Port"
description: "Plex port forwarding not working because your ISP uses CGNAT? Learn how to confirm CGNAT, test the port, and recover remote access."
seo_title: "Plex Port Forwarding Not Working? CGNAT Blocks the Port — Fix"
seo_description: "Plex port forwarding not working because your ISP uses CGNAT? Learn how to confirm CGNAT, test the port, and recover remote access."
keywords:
  - "plex port forwarding not working"
date: 2026-11-21T15:43:13+08:00
publishDate: 2026-11-21T15:43:13+08:00
draft: false
categories:
  - "Remote Access Troubleshooting"
category_slug: "remote-access-troubleshooting"
---

You set up a port forward for Plex, but remote access still fails, and you suspect your ISP's CGNAT is blocking the port.

## Confirm CGNAT Before Changing Anything

On the Plex server, open a terminal and run `curl -4 ifconfig.me` to get your public IP. Then log into your router and find its WAN or internet IP. If the router's WAN address is in the 100.64.0.0/10 range (100.64.x.x through 100.127.x.x), that is carrier-grade NAT. Also compare the two addresses: if they differ, your router does not hold a public IP, so no port forward can expose Plex.

## Interpret the Result

A 100.64.x.x WAN address means CGNAT is active and your **plex port forwarding not working** is expected, not a router fault. If the WAN address matches the public IP and is outside that range, CGNAT is not the cause and you should recheck the forward rule and firewall.

## Verification Test

From a network outside your home, use an online port checker against your public IP and the Plex port (default 32400). A closed or filtered result confirms the port is not reachable. Inside the home, test `http://server-ip:32400/web` to prove Plex itself is listening.

## Recovery Options

If CGNAT is confirmed, ask your ISP for a public or static IP, or use a relay or tunnel service that does not require inbound port forwarding. Document your original router settings before editing so you can roll back. If you change the WAN configuration and lose connectivity, restore the previous WAN mode and reboot the router.

When the diagnosis is unclear, [ask for help](/#consult) with your WAN IP range and port-check result.

![Phone playing a video beside a laptop during a Plex remote access test](/images/plex-service-test.webp "Plex remote access playback test")
