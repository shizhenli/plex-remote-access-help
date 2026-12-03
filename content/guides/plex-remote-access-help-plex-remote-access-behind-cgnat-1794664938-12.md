---
title: "Plex Remote Access Behind CGNAT: When the Router Can't Expose the Port"
description: "Stuck at the CGNAT blocks port forwarding step? Learn how to confirm CGNAT, interpret router results, and recover Plex remote access with a simple verification test."
seo_title: "Plex Remote Access Behind CGNAT: Router Can't Expose Port"
seo_description: "Stuck at the CGNAT blocks port forwarding step? Learn how to confirm CGNAT, interpret router results, and recover Plex remote access with a simple verification test."
keywords:
  - "plex remote access behind cgnat"
date: 2026-11-21T15:43:13+08:00
publishDate: 2026-11-21T15:43:13+08:00
draft: false
categories:
  - "Remote Access Troubleshooting"
category_slug: "remote-access-troubleshooting"
---

You're trying to set up Plex remote access, but your router can't expose the Plex port because your ISP uses CGNAT.

## Confirm the CGNAT block

First, compare the WAN IP shown in your router's status page with the public IP you see on a site like whatismyipaddress.com. If they differ, or if the router WAN IP falls in the 100.64.0.0/10 range, CGNAT is almost certainly the cause. A match means CGNAT is unlikely, and you should recheck your port forwarding rule instead.

Next, verify the port itself. In Plex, go to Settings > Remote Access and note the manually specified port. Then, from outside your network, use an online port checker against your public IP and that port. A closed result confirms the router cannot expose it. An open result means the issue lies elsewhere, such as Plex settings or firewall rules.

## Understand what this means

With CGNAT, your ISP shares one public IP among many customers, so incoming connections never reach your router. No amount of port forwarding will fix this. This is the core of **plex remote access behind cgnat** problems.

## Verification test

After any change, test from a mobile device on cellular data, not home Wi-Fi. Open the Plex app and attempt to play a library item. If it loads, remote access is working. If it fails, the CGNAT block persists.

## Recovery and next steps

If you modified router settings during diagnosis, restore them to their previous state to avoid breaking local access. Then contact your ISP and ask for a public IPv4 address or CGNAT exemption. If they refuse, consider a relay or tunnel solution. For guided help, [ask for help](/#consult).

![Phone playing a video beside a laptop during a Plex remote access test](/images/plex-service-test.webp "Plex remote access playback test")
