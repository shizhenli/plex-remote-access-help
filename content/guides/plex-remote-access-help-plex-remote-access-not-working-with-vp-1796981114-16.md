---
title: "VPN Split Tunneling Fix: Plex Remote Access Green but Playback Fails"
description: "Plex remote access shows green but playback fails when a VPN is active. Learn how to check VPN routing, enable split tunneling, and verify remote playback."
seo_title: "Plex Remote Access Green but Playback Fails with VPN: Split Tunneling Fix"
seo_description: "Plex remote access shows green but playback fails when a VPN is active. Learn how to check VPN routing, enable split tunneling, and verify remote playback."
keywords:
  - "plex remote access not working with vpn"
date: 2026-12-18T11:06:45+08:00
publishDate: 2026-12-18T11:06:45+08:00
draft: false
categories:
  - "Remote Access Troubleshooting"
category_slug: "remote-access-troubleshooting"
---

You are outside your home network, Plex Remote Access shows green, but the remote client cannot play anything, and you use a VPN on the server or client.

## Confirm the VPN is the cause

On the Plex server, open a terminal and run `curl ifconfig.me`. If the returned IP differs from the public IP shown in Plex Remote Access settings, the VPN is routing Plex traffic. That mismatch is why **plex remote access not working with vpn** often shows a green status but fails playback: the green check only confirms Plex can reach the internet, not that clients can reach the server.

## Check split tunneling

In your VPN client, enable split tunneling and exclude the Plex server process (or the local subnet used by Plex). Restart Plex Media Server. Then re-run `curl ifconfig.me`; it should now match your router's public IP. If it still differs, the VPN is intercepting all traffic and must be reconfigured or temporarily disabled for testing.

## Verification test

From the remote client, play a short video. If it starts within 10 seconds, the fix worked. If it still fails, note whether the client is also on a VPN; if so, apply the same split-tunnel exclusion there.

## Rollback and recovery

If playback breaks after changing VPN settings, revert the split-tunnel rule and restart both the VPN and Plex. For persistent routing conflicts, [Ask for help](/#consult) with your VPN logs and Plex Remote Access screenshot.

![Phone playing a video beside a laptop during a Plex remote access test](/images/plex-service-test.webp "Plex remote access playback test")

Do not disable the VPN permanently; use split tunneling so Plex bypasses it while other traffic stays protected.
