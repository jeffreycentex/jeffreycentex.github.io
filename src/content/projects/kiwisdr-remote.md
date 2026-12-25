---
title: KiwiSDR Remote Client
tagline: An open-source, receive-only client for KiwiSDR receivers. Listen on two devices at once, record, decode MFSK and Contestia, receive FLAMP files, and drive fldigi, WSJT-X or JS8Call.
repo: https://github.com/jeffreycentex/kiwisdr-remote-client/tree/main
docs: kiwisdr-remote
order: 10
platforms: [Windows, macOS, Linux]
tags: [Python, Qt, KiwiSDR, hamlib, Digital modes, FLAMP]
license: GPL-3.0-or-later
screenshots:
  - src: /img/projects/kiwi-v202-main-window.webp
    alt: KiwiSDR Remote Listen tab showing receiver connection, Quick Tune presets and the waterfall
    caption: Listen. Connect to a receiver, use Quick Tune presets, and tune directly from the waterfall.
  - src: /img/projects/kiwi-v202-audio-tab.webp
    alt: Audio tab showing speakers and BlackHole 2ch enabled, separate gains and recording controls
    caption: Audio. Play to two devices at once with separate gains, and record to WAV or M4A.
  - src: /img/projects/kiwi-v202-data-tab.webp
    alt: Data tab showing MFSK32 decoding, the audio sweetspot, squelch, decoder quality and decoded text
    caption: Data. Built-in MFSK and Contestia decoding with sweetspot, squelch and a quality meter.
  - src: /img/projects/kiwi-v202-flamp-tab.webp
    alt: FLAMP tab showing a file ready to save and a second transfer waiting for missing blocks
    caption: FLAMP. Files assembled from received blocks, with missing blocks tracked across repeats.
  - src: /img/projects/kiwi-v202-dsp-tab.webp
    alt: DSP tab showing Noise Blanker, Audio Bandpass, Manual Notch, Auto Notch and Noise Reduction
    caption: DSP. Noise blanker, audio bandpass, manual notch, auto notch and noise reduction.
  - src: /img/projects/kiwi-v202-automation-tab.webp
    alt: Automation tab showing Hamlib rigctld and the local API
    caption: Automation. Hamlib rigctld and the HTTP/JSON API.
---

> **Version 2.0.2 is available** for Windows, macOS and Linux. The main branch is the source for current development and documentation. [Download v2.0.2](https://github.com/jeffreycentex/kiwisdr-remote-client/releases/tag/v2.0.2) · [Changelog](https://github.com/jeffreycentex/kiwisdr-remote-client/blob/main/CHANGELOG.md)

KiwiSDR Remote Client connects to a [KiwiSDR](http://kiwisdr.com) on your local network or over the internet, using the receiver protocol from the KiwiSDR team's [kiwiclient](https://github.com/jks-prv/kiwiclient). Listen through speakers, route audio to fldigi or WSJT-X through a virtual cable, or do both at once. You can also control tuning and mode through Hamlib rigctl. [Virtual audio cable guide](/docs/virtual-audio/) It is **receive-only**, so there is no transmit path and no PTT to worry about.

To find a receiver, try the [KiwiSDR worldwide map](http://map.kiwisdr.com/), the [receiver list](http://rx.kiwisdr.com/), or [my New Braunfels receiver at home.jeffreyrandow.org:8075](http://home.jeffreyrandow.org:8075).

## Features

- **Waterfall on Listen.** Click to tune, scroll to zoom, and drag to pan. In USB or LSB, Shift+click places a signal at the Data decoder’s sweetspot. A green band shows where the decoder is listening.

- **Tune** USB, LSB, AM, AMN, AMW and FMN with adjustable bandwidth and receiver-specific frequency limits.
- **Listen on two devices at once,** with separate gain and clock correction for each. For example, send audio to speakers and to a virtual cable together. Stopping or losing one output leaves the other running.
- **Decode digital text from receiver audio** directly in the app using the bundled fldigi-derived MFSK16, MFSK32, MFSK64 and Contestia 4-250 modems, with live squelch, a quality meter and **RSID Auto**.
- **Decode a saved recording** with the same squelch and auto-detection, even without a receiver connected.
- **Receive FLAMP files,** with CRC checking, missing-block tracking across repeated transmissions, BASE64/128/256 and LZMA support, and automatic or manual saving.
- **Record** native-rate mono WAV, or AAC in M4A/MP4 when PyAV is installed. Existing recordings are never intentionally replaced.
- **Filter:** KiwiSDR noise blanker, auto notch and noise reduction, plus a local bandpass and manual notch.
- **Quick Tune** supports up to 20 presets with an optional mode. Edit, import, or export them from the **Presets** menu.
- **Hamlib rigctl** on `127.0.0.1:4532` and an **HTTP/JSON API** on `127.0.0.1:7373`, used by tools such as [FLDigi Net Scheduler](/projects/fldigi-net-scheduler/).
- **Headless mode** with a `ctl` command line to connect, tune and record without loading Qt.
- **Compact desktop UI:** a 680 × 680 window with Listen, Audio, DSP, Automation, Data, FLAMP and Log tabs. The app follows system light or dark appearance and offers selectable themes.

The bundled decoder engine uses the GPL fldigi modem implementation and needs no fldigi installation or virtual audio cable.

## Limitations

- KiwiSDR’s built-in extensions and antenna switchers are unsupported.
- The client connects to KiwiSDR receivers. OpenWebRX and WebSDR servers are unsupported.

## Built to be safe

- TLS certificates are verified, and redirects can't downgrade to plaintext or forward a password to another host.
- Control services bind to loopback by default. The HTTP API requires a token for non-loopback binding, and rigctld has no authentication, so use an encrypted tunnel for remote access.
- Receiver passwords are never saved or logged.
- Connections retry automatically, and long reconnect gaps are filled with silence in WAV recordings.
- Storage overload stops recording with an error instead of silently dropping audio.
- FLAMP reception is bounded to 32 transfers, 32 MiB per file and 64 MiB of retained data, and saved files never overwrite existing ones.

## How it fits together

1. The client connects to a KiwiSDR and receives audio.
2. Audio goes to speakers, a [virtual cable](/docs/virtual-audio/), or both.
3. The built-in Data and FLAMP tabs decode MFSK, Contestia and files directly. Or an external decoder reads the cable and tunes the receiver through rigctld.
4. Recordings and the API let you automate nets and monitoring.

## Changelog

**2.0.2** adds a preset editor, import and export, and room for 20 presets. **Theme** and **File → Exit** now live in the menu bar. The Listen tab has larger tuning controls, a full-width signal meter, a text-labeled connection indicator, and clearer contrast across themes.

**2.0.1** improves compatibility with KiwiSDR proxy connections. **2.0** added the interactive waterfall and brought the digital decoder and FLAMP reception into the main release. [Full changelog](https://github.com/jeffreycentex/kiwisdr-remote-client/blob/main/CHANGELOG.md)

## Platforms and validation

Windows, macOS and Linux, with Python 3.10 or newer for source installs. CI runs the test suite on all three platforms. It has been validated on macOS with real Qt and PyAV, a standalone app build, and live tuning and WAV recording against a public KiwiSDR.


## Installation and guides

Start with the [install and update guide](/docs/kiwisdr-remote/). For the built-in decoder and file reception, see [Remote Data Decoding and FLAMP](/docs/kiwisdr-remote-data/). For routing audio to an external decoder, see the [virtual audio cable guide](/docs/virtual-audio/).

## Privacy Policy

The app connects to your selected remote KiwiSDR and makes no other outbound connections to third-party services. It sends no telemetry or recordings to the developer. Recordings are saved to the folder you select.

## Support Policy

Use [GitHub Issues](https://github.com/jeffreycentex/kiwisdr-remote-client/issues) for help, bug reports, and feature requests. Include the app version, OS, and steps to reproduce the problem. Remove passwords and private receiver addresses before posting.
