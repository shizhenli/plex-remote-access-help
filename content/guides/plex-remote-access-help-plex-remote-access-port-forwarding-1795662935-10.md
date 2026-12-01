---
title: "CGNAT Blocks Plex Port Forwarding: Confirm and Recover"
description: "Is CGNAT blocking your Plex port forwarding? Learn how to confirm CGNAT, test remote access, and recover your Plex remote setup."
seo_title: "CGNAT Blocks Plex Port Forwarding: Fix Remote Access"
seo_description: "Is CGNAT blocking your Plex port forwarding? Learn how to confirm CGNAT, test remote access, and recover your Plex remote setup."
keywords:
  - "plex remote access port forwarding"
date: 2026-12-01T11:06:40+08:00
publishDate: 2026-12-01T11:06:40+08:00
draft: false
categories:
  - "Remote Access Troubleshooting"
category_slug: "remote-access-troubleshooting"
---

You're trying to set up Plex remote access, but your router can't forward the Plex port because your ISP uses CGNAT.

## Confirm CGNAT Is the Cause

First, verify the router's WAN IP. Log in to your router and find the WAN or Internet IP address. Next, visit a site like whatismyip.com from a device on the same network. Compare the two IPs. If they differ, especially if the WAN IP is in the 100.64.0.0/10 range, CGNAT is active. That means port forwarding on your router won't work because you don't have a public IP.

## Check Plex Port Forwarding

In Plex, go to Settings > Remote Access. Note the manually specified public port (often 32400). Then check your router's port forwarding rules. If you've set a rule but the WAN IP is private, the rule is ineffective. This is the core issue: **plex remote access port forwarding** fails under CGNAT because the ISP's NAT overrides your router's mapping.

## Verification Test

After confirming CGNAT, test remote access from outside your network. Use a mobile device on cellular data (disable Wi-Fi) and try to open your Plex server via the Plex app. If it fails to connect, CGNAT is confirmed as the blocker. Alternatively, use an online port checker tool with your public IP and the Plex port; it will show closed.

## Recovery Options

Since CGNAT blocks port forwarding, you need a workaround. Contact your ISP and request a public IP address; some provide it for a fee. If unavailable, use a VPN with port forwarding (like a personal VPN service) or a relay service such as Plex Relay (enabled in Plex settings, but limited bandwidth). After making changes, retest remote access. If you need further assistance,

![Phone playing a video beside a laptop during a Plex remote access test](/images/plex-service-test.webp "Plex remote access playback test")

[Ask for help](/#consult).

Rollback note: If you disable CGNAT workarounds, revert router changes to avoid conflicts.
