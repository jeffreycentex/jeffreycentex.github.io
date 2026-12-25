---
title: OpenWebRX+ Remote for iOS
tagline: Listen to HD Radio, follow digital voice calls and read aircraft, APRS and mesh messages on iPhone and iPad.
docs: openwebrx-remote-ios
docsLabel: Operating guide
order: 16
platforms: [iOS, iPadOS]
tags: [SwiftUI, OpenWebRX+, HD Radio, ACARS, MeshCore, Meshtastic]
license: MIT
screenshots:
  - src: /img/projects/openwebrx-ios-iphone-duo-inner-01-listen.webp
    alt: Split radio and waterfall display on the unfolded iPhone Duo
    caption: The iPhone Duo inner display with a weather channel selected.
  - src: /img/projects/openwebrx-ios-iphone-large-02-hd-radio.webp
    alt: HD Radio program selector and artwork on iPhone
    caption: Switch HD Radio programs and see artwork when the station sends it.
  - src: /img/projects/openwebrx-ios-iphone-large-04-aircraft.webp
    alt: ACARS selected on 131.550 MHz with aircraft messages
    caption: ACARS messages in the Packets panel.
  - src: /img/projects/openwebrx-ios-iphone-large-05-mesh.webp
    alt: Meshtastic channel and decoded mesh messages
    caption: Meshtastic on the US LongFast preset.
  - src: /img/projects/openwebrx-ios-iphone-large-03-digital-voice.webp
    alt: Digital voice activity and call history on iPhone
    caption: Digital voice activity and call history.
  - src: /img/projects/openwebrx-ios-ipad-13-01-listen.webp
    alt: OpenWebRX+ Remote tuning controls and waterfall on iPad
    caption: The split layout on iPad.
---

I built this SwiftUI companion to my [desktop client](/projects/openwebrx-remote/) for listening to an OpenWebRX+ receiver away from the desk. Use it on an iPhone, iPad or iPhone Duo. The screenshots show a demo receiver with sample messages and callsigns.

## Try it on TestFlight

OpenWebRX Remote is available through TestFlight. Include the email address you use with TestFlight so I can invite you. [Request an invitation](mailto:jeffrey@jeffreyrandow.org?subject=OpenWebRX%20Remote%20TestFlight)

My own receiver will be at `home.jeffreyrandow.org:8076`. **It’s still offline.** In the meantime, you can find a public receiver on [Receiverbook](https://www.receiverbook.de/?type=openwebrx&band=).

## What you can do

- Tap a signal on the waterfall, select a bookmark or Quick Tune preset, or enter a frequency directly. The app can switch receiver profiles when you tune to a different band.
- Look for two solid strips on the waterfall, one on either side of the main FM signal. Those are the digital sidebands of an HD Radio station. Choose **HDR** to listen. Some stations offer extra programs such as HD2 or HD3. The app displays station logos and song artwork when available.
- Follow digital voice calls in DMR, System Fusion (YSF), P25, D-STAR, NXDN or M17. Read ACARS, VDL2, APRS, Meshtastic and MeshCore traffic. The receiver determines which decoders you can use. [Decoder and frequency guide](/docs/openwebrx-remote/#decode-messages)
- Record WAV or M4A audio, play it back or share it from Files. Keep listening in the background with Now Playing controls.

## Changelog

The initial iOS build adds saved receivers, automatic reconnect, Quick Tune import and export, 11 themes and separate digital voice and message logs with CSV export. It supports split views on iPad and the iPhone Duo inner display, with a single column on smaller screens.

## Privacy Policy

I don’t collect, sell or share personal data through the app. The app uses no accounts, ads, tracking or analytics. Settings, saved receivers, presets and recordings stay on your device and may be included in device backups. Receiver keys are stored in Keychain. Messages and logs stay in memory until you close the app unless you export them.

The receiver sees your IP address, tuning requests and any key required for profile changes. Each operator has their own privacy practices. Use HTTPS when the operator supports it. Opening a message position in Maps passes that position to Apple Maps. I use the email you provide for TestFlight to send your invitation. [Contact me about privacy](mailto:jeffrey@jeffreyrandow.org?subject=OpenWebRX%20Remote%20iOS%20Privacy)

## Support

Send me your device, app version, receiver type and the steps that led to the problem. Leave out your magic key and other credentials. [Email support](mailto:jeffrey@jeffreyrandow.org?subject=OpenWebRX%20Remote%20iOS%20Support)
