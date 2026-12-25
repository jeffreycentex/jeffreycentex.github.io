---
title: "OpenWebRX+ Remote on the Desktop and iOS"
description: "Listen to HD Radio, read ACARS and APRS reports, and follow Meshtastic and MeshCore traffic from an OpenWebRX+ receiver."
pubDate: 2026-12-24
category: Projects
tags: [OpenWebRX+, SDR, iOS, HD Radio, ACARS, Meshtastic, MeshCore]
---

One of the fun things about a wideband SDR is that you can listen to an FM station, switch over to the airband and see what the aircraft are sending, then go look for a little mesh traffic. I wanted to be able to do that from my desktop and from my phone.

The digital modes are working in **OpenWebRX+ Remote**. The desktop release is out for Windows, macOS and Linux, and the iPhone and iPad app is available through TestFlight. What you can hear or decode depends on the receiver, the band it covers and what the operator has enabled.

## HD Radio

Tune to an FM station that broadcasts in HD and choose **HDR**. Give it a little time to lock. Once it does, you can pick a program like HD2 and see the song title, artist and artwork when the station sends them. The receiver needs NRSC-5 support.

![HD Radio with station and program information on the desktop client](/img/projects/openwebrx-v02-hd-radio.webp)

## Aircraft and APRS messages

Open **Messages** on the desktop or **Packets** on iOS. Pick **ACARS**, then select **131.550 MHz**. That starts the decoder and tunes the receiver in one step. If you’re in range of some traffic, you’ll see messages coming in. For APRS, try **144.390 MHz** in the US. Select a report with coordinates to see the position on a map.

![ACARS channel selection and sample messages on an iPhone using the demo receiver](/img/projects/openwebrx-ios-iphone-large-04-aircraft.webp)

## Meshtastic and MeshCore

The first thing you might notice when you pick either mesh decoder is the silence. That’s normal. The app is working with the raw signal, so watch the message list.

Try **Meshtastic** on **906.875 MHz** for US LongFast or **MeshCore** on **910.525 MHz** if that’s what the local network uses. MeshCore gives you announcements and Public messages, and you can add hashtag channels. I’ll get into the details of MeshCore in a separate series.

## Give it a try

I’m setting up an OpenWebRX+ receiver at `home.jeffreyrandow.org:8076`. **It’s still offline.** For now, use a receiver you already have access to. My KiwiSDR is on a different port at [home.jeffreyrandow.org:8075](http://home.jeffreyrandow.org:8075).

To try the iOS app, send me the email address you use with TestFlight so I can add you to the group. [Request a TestFlight invitation](mailto:jeffrey@jeffreyrandow.org?subject=OpenWebRX%20Remote%20TestFlight)

[Desktop downloads](https://github.com/jeffreycentex/openwebrx-client-dekstop/releases/tag/v0.2.0-dev) · [Decoder and frequency guide](/docs/openwebrx-remote/#decode-messages) · [iOS operating guide](/docs/openwebrx-remote-ios/)

73 de N5SNT.
