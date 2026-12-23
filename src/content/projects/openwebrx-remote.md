---
title: OpenWebRX+ Remote
tagline: A desktop client for OpenWebRX+ receivers with waterfall tuning, HD Radio, digital voice and APRS logs, and dual audio outputs.
repo: https://github.com/jeffreycentex/openwebrx-client-dekstop
docs: openwebrx-remote
order: 14
platforms: [Windows, macOS, Linux]
tags: [Python, PySide6, OpenWebRX+, SDR, HD Radio, APRS, Hamlib]
license: GPL-3.0-or-later
screenshots:
  - src: /img/projects/openwebrx-main-window.webp
    alt: OpenWebRX+ Remote tuned to an FM broadcast station with an HD Radio subchannel and waterfall
    caption: Listen with the Catppuccin Mocha theme, an HD Radio subchannel selected, and the live waterfall.
  - src: /img/projects/openwebrx-presets-tab.webp
    alt: Presets tab with NOAA weather and FRS and GMRS channels
    caption: Quick Tune presets, with import, export, and an in-app editor.
  - src: /img/projects/openwebrx-audio-tab.webp
    alt: Audio tab with two outputs, gain controls, and WAV recording
    caption: Send audio to two devices and record it to a file.
  - src: /img/projects/openwebrx-dsp-tab.webp
    alt: DSP tab with server noise reduction, bandpass, and manual notch controls
    caption: Server noise reduction and local playback filters.
  - src: /img/projects/openwebrx-automation-tab.webp
    alt: Automation tab with Hamlib rigctld and local HTTP API settings
    caption: Configure Hamlib rig control and the local HTTP API.
---

OpenWebRX+ Remote is a receive-only desktop client for the OpenWebRX+ server. It uses the receiver’s SDR profiles to tune the bands available on that server, from HF shortwave to VHF and UHF. Its layout follows the same conventions as my KiwiSDR and Icom desktop clients. [OpenWebRX+ server project](https://github.com/luarvique/openwebrx)

## Features

- **Tune from the waterfall.** Click a signal to tune, scroll to zoom, or drag to pan. The app can switch profiles as you move across bands.
- **Listen to analog, CW, and HD Radio.** Includes AM, SAM, SSB, CW, and FM modes. With server-side NRSC-5 support, HDR shows station and program metadata and lets you select an HD subchannel.
- **Log digital voice and APRS.** When the server offers them, the client displays decoded DMR, YSF, D-Star, and M17 activity, plus Packet/APRS data. Export the DV or Packet log as CSV.
- **Save up to 30 presets.** The Presets tab starts with NOAA Weather Radio and FRS/GMRS channels. Edit, import, or export your own presets.
- **Route and record audio.** Listen on speakers while feeding a decoder through a virtual cable. Record WAV or, with PyAV installed, M4A/MP4. [Virtual audio cable guide](/docs/virtual-audio/)
- **Integrate with other tools.** The Automation tab offers Hamlib NET rigctld and an HTTP/JSON API. The command-line client can also run headless.

## Download and setup

The initial `v0.1.0-dev` release has builds for Windows x64, Apple silicon Macs, and Linux x64. [Release downloads](https://github.com/jeffreycentex/openwebrx-client-dekstop/releases/tag/v0.1.0-dev) · [Install guide](/docs/openwebrx-remote/) · [Changelog](https://github.com/jeffreycentex/openwebrx-client-dekstop/blob/main/CHANGELOG.md)

## Support

Use GitHub Issues for setup questions, bug reports, and feature requests. Include your app version, OS, server version if known, and steps to reproduce. Leave credentials and private server addresses out of reports. [GitHub Issues](https://github.com/jeffreycentex/openwebrx-client-dekstop/issues)
