---
title: Webfront
tagline: A self-hosted personal homepage for bookmarks, calendars, notes, and homelab status, with offline access and sync across devices.
repo: https://github.com/jeffreycentex/webfront
order: 10
platforms: [Web, PWA]
tags: [React, TypeScript, Node.js, SQLite, IndexedDB]
screenshots:
  - src: /img/projects/webfront-dashboard.webp
    alt: Webfront dashboard with sample bookmarks, sticky notes, and tasks
    caption: The homepage brings bookmarks, notes, and tasks together.
  - src: /img/projects/webfront-bookmarks.webp
    alt: Webfront Bookmarks page with sample links and a filter field
    caption: The Bookmarks page includes filtering, category controls, and import.
  - src: /img/projects/webfront-wiki.webp
    alt: Webfront wiki showing Markdown source on the left and the rendered page on the right
    caption: The wiki can display the Markdown editor and the rendered page side by side.
---

Webfront is a single-user dashboard you can use as your browser homepage or install as an app on your computer or phone. It keeps a full copy of your data in the browser using IndexedDB, so you can keep working offline. Changes sync with your Webfront server when it’s reachable again.

## Bookmarks and daily planning

Group bookmarks into compact category columns for things like work, reference material, and homelab tools. Filter the list when you need a particular link, or use the bookmarklet to save the page you’re on to a bookmark category or a wiki checklist for later.

The dashboard also gives you a place to jot down a sticky note, check off a task, or add something to a shopping list. The Today panel brings your read-only calendar feeds together so you can see what’s coming up alongside your notes and to-dos.

## Other features
- **Personal wiki.** Write in Markdown and connect notes with wiki links and backlinks.
- **Homelab monitoring.** See which services are up from the homepage. Optional Pushover notifications report outages and recoveries.
- **Personal logs.** Track expenses and mileage, with CSV exports. The Finance screen can be locked with a passkey or password.
- **Weather.** Add an optional five-day forecast and U.S. severe weather alerts.

## Run it yourself

Webfront is a good fit for Proxmox. Run the server in a lightweight container and use it as your personal browser homepage or dashboard. It’s designed to work with Tailscale so you can reach your own instance from a phone or tablet on your tailnet, including when you’re away from home. You can add it to your home screen and keep using the offline copy when the server is out of reach.

Webfront uses React and Vite in the browser and a Node.js server with Hono and SQLite. The [repository README](https://github.com/jeffreycentex/webfront#readme) covers local development with Node.js 22 or newer, Proxmox deployment, and setup with or without Tailscale.

## Make it your own

You can use your preferred coding agent to adapt the source and add features around your own routines. For example, I added radio net tracking to my personal install so I could log check-ins and time on the air from the same dashboard.
