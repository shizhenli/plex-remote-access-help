---
title: "Plex CGNAT Remote Access: When the Router Cannot Expose the Plex Port"
description: "Stuck at the CGNAT port forwarding step? Learn how to confirm CGNAT blocks your Plex port, test the result, and recover if you change ISP settings."
seo_title: "Plex CGNAT Remote Access: Router Cannot Expose Port – Fix"
seo_description: "Stuck at the CGNAT port forwarding step? Learn how to confirm CGNAT blocks your Plex port, test the result, and recover if you change ISP settings."
keywords:
  - "plex cgnat remote access"
date: 2026-12-15T11:06:42+08:00
publishDate: 2026-12-15T11:06:42+08:00
draft: false
categories:
  - "Remote Access Troubleshooting"
category_slug: "remote-access-troubleshooting"
---

You are trying to set up Plex remote access, but your router cannot expose the Plex port because your ISP uses CGNAT, and you are stuck at the port forwarding step before completing a controlled diagnosis.

![Phone playing a video beside a laptop during a Plex remote access test](/images/plex-service-test.webp "Plex remote access playback test")

## Confirm CGNAT Is the Cause

First, compare your router's WAN IP with the public IP Plex sees. On your router's status page, find the WAN or internet IP. Then, from a device on the same network, open a browser and search for "what is my IP." If the two addresses differ, especially if the WAN IP falls in the 100.64.0.0/10 range, CGNAT is active. That means port forwarding on your router will never work because you do not have a dedicated public IP.

## Check the Plex Port Setting

In Plex, go to Settings > Remote Access. Note the manually specified public port (often 32400). Try to create a port forwarding rule for that port on your router. If the router rejects the rule or the rule has no effect, CGNAT is blocking it. The expected result is that the port remains closed externally even after saving the rule.

## Verification Test

Use an online port checker from outside your network. Enter your public IP and the Plex port. If the result shows "closed" or "filtered," CGNAT is confirmed as the blocker. Do not rely on Plex's green indicator alone; the external check is definitive.

## Recovery and Rollback

If you contacted your ISP and they enabled a public IP or bridge mode, recheck the WAN IP. If it now matches the public IP, reapply the port forward and retest. If the change causes connectivity issues, reboot the router and revert to the previous WAN settings. For persistent **plex cgnat remote access** problems, document your findings and [Ask for help](/#consult) before making further changes.
