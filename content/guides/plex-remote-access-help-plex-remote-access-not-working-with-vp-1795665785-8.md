---
title: "Plex Remote Access Shows Green but Playback Fails When a VPN Is Active"
description: "When Plex remote access shows green but playback fails with a VPN active, diagnose split tunneling, port forwarding, and DNS to restore streaming."
seo_title: "Fix Plex Remote Access Green Status but Playback Fails with VPN"
seo_description: "When Plex remote access shows green but playback fails with a VPN active, diagnose split tunneling, port forwarding, and DNS to restore streaming."
keywords:
  - "plex remote access not working with vpn"
date: 2026-12-12T09:09:21+08:00
publishDate: 2026-12-12T09:09:21+08:00
draft: false
categories:
  - "Remote Access Troubleshooting"
category_slug: "remote-access-troubleshooting"
---

You're outside your home network, Plex shows remote access as green, but the remote client cannot play anything.

## Confirm the VPN is the variable

On the Plex server, note whether the VPN is running. Stop the VPN service completely, restart Plex Media Server, and wait two minutes. If remote playback works with the VPN off, the VPN is interfering with inbound connections. This is the most common reason for **plex remote access not working with vpn**. Turn the VPN back on before continuing.

## Check split tunneling and port forwarding

Most VPN clients route all traffic, which hides your public IP and bypasses your router's port forward. In the VPN app, enable split tunneling and exclude Plex Media Server and the Plex web helper. Then in your router, confirm the forward still points to the server's current LAN IP on TCP 32400. If the VPN assigns a new virtual adapter, Plex may bind to it; in Plex Settings > Network, set the preferred network interface to your physical Ethernet or Wi-Fi adapter, not the VPN adapter. Save and restart Plex.

## Verify with an external test

From a cellular connection, open https://app.plex.tv and play a short clip. If it plays, the fix holds. If it still fails, temporarily disable the VPN's kill switch and retest; a kill switch can block the return traffic even when the status is green.

## Rollback if playback breaks again

If changes make local playback fail, revert the preferred interface to Any and restart Plex. Re-enable the VPN's default routing, then reapply one change at a time.

![Phone playing a video beside a laptop during a Plex remote access test](/images/plex-service-test.webp "Plex remote access playback test")

If the green status persists but playback still fails after these checks, [ask for help](/#consult).
