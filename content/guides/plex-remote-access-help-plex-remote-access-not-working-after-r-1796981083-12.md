---
title: "Plex Remote Access Not Working After Router Change: Fix Green Status but No Playback"
description: "After a router change, Plex remote access shows green but playback fails. Follow these focused checks to diagnose port forwarding, firewall, and client issues."
seo_title: "Plex Remote Access After Router Change: Green Light, No Playback Fix"
seo_description: "After a router change, Plex remote access shows green but playback fails. Follow these focused checks to diagnose port forwarding, firewall, and client issues."
keywords:
  - "plex remote access not working after router change"
date: 2026-12-17T09:07:10+08:00
publishDate: 2026-12-17T09:07:10+08:00
draft: false
categories:
  - "Remote Access Troubleshooting"
category_slug: "remote-access-troubleshooting"
---

You replaced your router, and now Plex remote access shows green but remote clients cannot play anything. This is a common issue after a router change, and the fix usually lies in the new router's port forwarding or firewall settings.

## Check Port Forwarding on the New Router

Log into your new router's admin panel and locate the port forwarding section. Plex uses TCP port 32400 by default. Ensure there is a rule forwarding external port 32400 to your Plex server's local IP address on port 32400. If the rule is missing, add it. After saving, restart the Plex Media Server service. Then, in Plex settings under Remote Access, click Retry. If the status turns green, proceed to the next check. If it stays red, your router may be blocking the port or your ISP uses CGNAT.

## Verify the Plex Server's Local IP

Your server's IP may have changed after the router swap. In Plex settings, note the local IP shown under Remote Access. Confirm it matches the IP in your port forwarding rule. If not, update the rule to the correct IP. Also, set a DHCP reservation for your server in the router to prevent future changes.

## Test from Outside Your Network

Disable Wi-Fi on your phone and use cellular data. Open the Plex app and try to play a video. If it plays, remote access is fully functional. If it still fails, check the new router's firewall or security settings for any blocks on port 32400. Some routers have a "port forwarding" toggle that must be enabled.

## Rollback and Recovery

If you cannot resolve the issue, revert to your previous router's configuration if possible, or contact your ISP for CGNAT confirmation. For personalized assistance with **plex remote access not working after router change**, [Ask for help](/#consult).

![Phone playing a video beside a laptop during a Plex remote access test](/images/plex-service-test.webp "Plex remote access playback test")

After making changes, always retest playback from an external network to confirm the fix.
