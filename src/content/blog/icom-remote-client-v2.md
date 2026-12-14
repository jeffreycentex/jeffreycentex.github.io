---
title: "Icom Remote Client Next 2.0"
description: "Version 2.0 of the desktop client adds themes, more front-panel controls, FM repeater presets, and a choice of modulation sources after disconnect."
pubDate: 2026-12-13
category: Projects
tags: [Icom, Amateur Radio, RS-BA1]
---

Version 2.0 of my Icom Remote desktop client is out for Windows, macOS and Linux. I use it for Air Force MARS nets, and one of the things I do regularly is switch between operating remotely and using a computer plugged into the radio. This release makes that handoff easier and puts more of the radio’s front panel on the screen.

![Icom Remote Client Next 2.0 showing the Radio tab in the Dark theme](/img/projects/icom-v2-dark.webp)

The first thing you’ll see is that the app follows your system’s light or dark appearance. If you want a different look, the theme selector is in the bottom left and remembers your choice. The dark theme now covers checked and disabled controls too.

There’s more on the Radio tab. You can select VFO A or B, copy or swap their settings, and adjust the attenuator, preamp or speech compressor. The tuning buttons are larger, and output and SWR now sit just below the signal meter.

I also added **Edit presets…**. A preset can set the mode along with the frequency. For FM repeaters, it can also bring along the offset and CTCSS or DCS settings. That saves a few steps when you just want to get on a repeater you use regularly.

The change I’ll use most is **After disconnect**. By default, the app restores the radio’s original DATA MOD and DATA OFF MOD sources. You can now choose what each source should be set to when you leave. For example, I can leave the radio on USB so the computer at the station is ready to pick up where I left off.

Voice transmit still uses the armed Space bar. The on-screen PTT button and Hamlib PTT are for data. The built-in digital reception, FLAMP file reception and dual receive audio outputs are still there.

[Download version 2.0](https://github.com/jeffreycentex/icom-remote-client-next/releases/tag/v2.0) or see the [project page](/projects/icom-remote/) for more screenshots and the install guide. [Full changelog](https://github.com/jeffreycentex/icom-remote-client-next/blob/v2.0/CHANGELOG.md)

73 de N5SNT.
