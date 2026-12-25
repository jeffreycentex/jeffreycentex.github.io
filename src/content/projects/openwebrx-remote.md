---
title: OpenWebRX+ Remote
tagline: A desktop client for OpenWebRX+ receivers with waterfall tuning, HD Radio, digital voice, ACARS, APRS, Meshtastic and MeshCore.
repo: https://github.com/jeffreycentex/openwebrx-client-dekstop
docs: openwebrx-remote
order: 14
platforms: [Windows, macOS, Linux]
tags: [Python, PySide6, OpenWebRX+, SDR, HD Radio, APRS, Hamlib]
license: GPL-3.0-or-later
screenshots:
  - src: /img/projects/openwebrx-v02-main-window.webp
    alt: OpenWebRX+ Remote Listen tab with ACARS selected on 131.550 MHz
    caption: ACARS on the airband profile, with the waterfall and decoder controls on Listen.
  - src: /img/projects/openwebrx-v02-messages-tab.webp
    alt: Messages tab showing VDL2 aircraft messages and a selected message in full
    caption: Pick a decoder and a channel in Messages. Select a row to read the full text.
  - src: /img/projects/openwebrx-v02-hd-radio.webp
    alt: HD Radio station and program information with artwork
    caption: HD Radio with program information and artwork supplied by the station.
  - src: /img/projects/openwebrx-v02-presets-tab.webp
    alt: Presets tab with NOAA weather and FRS and GMRS channels
    caption: Quick Tune presets, with import, export, and an in-app editor.
  - src: /img/projects/openwebrx-v02-audio-tab.webp
    alt: Audio tab with two outputs, gain controls, and WAV recording
    caption: Send audio to two devices and record it to a file.
  - src: /img/projects/openwebrx-v02-dsp-tab.webp
    alt: DSP tab with server noise reduction, bandpass, and manual notch controls
    caption: Server noise reduction and local playback filters.
  - src: /img/projects/openwebrx-v02-automation-tab.webp
    alt: Automation tab with Hamlib rigctld and local HTTP API settings
    caption: Configure Hamlib rig control and the local HTTP API.
---

OpenWebRX+ Remote is a receive-only desktop client for the OpenWebRX+ server. It uses the receiver’s SDR profiles to tune the bands available on that server, from VLF and HF to VHF and UHF. Its layout follows the same conventions as my KiwiSDR and Icom desktop clients. [OpenWebRX+ server project](https://github.com/luarvique/openwebrx)

My own OpenWebRX+ receiver will be at `home.jeffreyrandow.org:8076`. **It’s still offline.** Use a compatible receiver you can already reach. [iPhone and iPad companion](/projects/openwebrx-remote-ios/)

## Features

- **Tune from the waterfall.** Click a signal to tune, scroll to zoom, or drag to pan. The app can switch profiles as you move across bands.
- **Listen to analog, CW, and HD Radio.** Includes AM, SAM, SSB, CW, and FM modes. With server-side NRSC-5 support, HDR shows station and program metadata and lets you select an HD subchannel.
- **Digital modes now work.** Choose ACARS or VDL2 for aircraft messages, APRS for position and weather reports, or Meshtastic and MeshCore for mesh traffic. The receiver must offer the decoder. [How to choose a decoder and frequency](/docs/openwebrx-remote/#decode-messages)
- **Follow digital voice.** Supported servers offer DMR, YSF, D-Star and M17. The DV Log shows activity, including DMR timeslots. Export voice and message logs as CSV.
- **Save up to 30 presets.** The Presets tab starts with NOAA Weather Radio and FRS/GMRS channels. Edit, import, or export your own presets.
- **Route and record audio.** Listen on speakers while feeding a decoder through a virtual cable. Record WAV or, with PyAV installed, M4A/MP4. [Virtual audio cable guide](/docs/virtual-audio/)
- **Integrate with other tools.** The Automation tab offers Hamlib NET rigctld and an HTTP/JSON API. The command-line client can also run headless.

## What’s new in 0.2.0-dev

The **Messages** tab replaces Packet and keeps up to 500 entries. Read a full message, open a reported position on the map or export the log. MeshCore supports announcements, Public and user-selected hashtag channels. Click a named waterfall marker to start its mode or decoder. The client can switch profiles when a channel is outside the current band or too close to its edge.

HD Radio now shows song art or a station logo when available. Changing stations returns to HD1. The desktop window opens taller to make room for the additional controls.

## Download and setup

The `v0.2.0-dev` release has builds for Windows x64, Apple silicon Macs, and Linux x64. [Release downloads](https://github.com/jeffreycentex/openwebrx-client-dekstop/releases/tag/v0.2.0-dev) · [Install guide](/docs/openwebrx-remote/) · [Changelog](https://github.com/jeffreycentex/openwebrx-client-dekstop/blob/main/CHANGELOG.md)

## Support

Use GitHub Issues for setup questions, bug reports, and feature requests. Include your app version, OS, server version if known, and steps to reproduce. Leave credentials and private server addresses out of reports. [GitHub Issues](https://github.com/jeffreycentex/openwebrx-client-dekstop/issues)
