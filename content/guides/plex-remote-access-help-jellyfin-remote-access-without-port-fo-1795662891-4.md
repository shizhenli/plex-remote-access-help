---
title: "Jellyfin Remote Access Without Port Forwarding When CGNAT Blocks the Router Port"
description: "When CGNAT blocks port forwarding on your router, Jellyfin remote access without port forwarding needs a different path. Confirm the block, test a relay, and recover safely."
seo_title: "Jellyfin Remote Access Without Port Forwarding: CGNAT Port Block Fix"
seo_description: "When CGNAT blocks port forwarding on your router, Jellyfin remote access without port forwarding needs a different path. Confirm the block, test a relay, and recover safely."
keywords:
  - "jellyfin remote access without port forwarding"
date: 2026-11-29T11:05:55+08:00
publishDate: 2026-11-29T11:05:55+08:00
draft: false
categories:
  - "Remote Access Troubleshooting"
category_slug: "remote-access-troubleshooting"
---

You are trying to reach your Jellyfin server from outside your home network, but the router will not expose the port because your ISP uses CGNAT.

## Confirm the CGNAT block before changing anything

Open your router's status page and note the WAN IP. Then visit a public IP checker from a device on the same network. If the router WAN address falls in 100.64.0.0/10 or differs from the public address, the ISP is translating your connection and port forwarding cannot work. A matching public address means the problem is elsewhere, so stop here and recheck the router rule.

## Use a relay instead of a forwarded port

Since the router cannot publish the port, route Jellyfin through an outbound tunnel or a hosted relay that the server initiates. This is the practical route for **jellyfin remote access without port forwarding**: the server connects out, and remote clients connect to the relay address. Keep the local port unchanged so your LAN clients still work.

## Verification test

From a mobile network, not your home Wi-Fi, open the relay address in a browser. A login page means the path works. A timeout means the tunnel is down or the relay is misconfigured; check the tunnel service status before touching Jellyfin settings.

## Rollback and recovery

If the relay fails, disable the tunnel and restore the previous local-only configuration so home playback keeps working. Remove any test port rules you added, then confirm LAN access before retrying.

If the WAN address still looks public after these checks, the block may be intermittent or upstream.

![Phone playing a video beside a laptop during a Plex remote access test](/images/plex-service-test.webp "Plex remote access playback test")

[Ask for help](/#consult) with your WAN and public IP results for a controlled diagnosis.
