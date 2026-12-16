---
title: KiwiSDR Remote for iOS
tagline: Find public KiwiSDR receivers on a map, tune in, watch the waterfall, and record audio from your iPhone or iPad.
repo: https://github.com/jeffreycentex/kiwisdr-remote-ios
docs: kiwisdr-remote-ios
docsLabel: Operating guide
order: 35
platforms: [iOS, iPadOS, Apple silicon Mac]
tags: [Swift, SwiftUI, KiwiSDR, SDR]
license: MIT
screenshots:
  - src: /img/projects/kiwi-ios-duo-inner-1-listen.webp
    alt: KiwiSDR receiver controls and waterfall side by side on the iPhone Duo inner display
    caption: Split layout on the iPhone Duo inner display.
  - src: /img/projects/kiwi-ios-iphone-2-finder.webp
    alt: Receiver Finder map showing public KiwiSDR stations
    caption: Find public receivers on a map or in a list.
  - src: /img/projects/kiwi-ios-iphone-1-listen.webp
    alt: KiwiSDR Listen screen on an iPhone
    caption: Single-column Listen screen on iPhone.
  - src: /img/projects/kiwi-ios-duo-outer-1-listen.webp
    alt: KiwiSDR Listen screen on the iPhone Duo cover display
    caption: Compact Listen screen on the iPhone Duo cover display.
  - src: /img/projects/kiwi-ios-ipad-1-listen.webp
    alt: KiwiSDR receiver controls and waterfall on an iPad
    caption: Split layout on iPad.
  - src: /img/projects/kiwi-ios-iphone-3-dsp.webp
    alt: KiwiSDR signal processing and audio filter controls
    caption: Receiver and audio DSP controls.
  - src: /img/projects/kiwi-ios-iphone-4-quicktune.webp
    alt: Quick Tune preset editor on iPhone
    caption: Edit Quick Tune presets and exchange preset files with the desktop client.
  - src: /img/projects/kiwi-ios-iphone-5-recordings.webp
    alt: KiwiSDR Remote recordings list on iPhone
    caption: Browse audio recordings in the app.
---

KiwiSDR Remote for iOS is a native SwiftUI companion to the [desktop client](/projects/kiwisdr-remote/). Connect directly to a KiwiSDR receiver you already use, or find a public station through the Receiver Finder map or list and save it to your favorites.

## What you can do

- Tune and listen in USB, LSB, AM, AMN, AMW, and FMN. Tap the waterfall to tune, zoom in to inspect signals, and use the noise reduction and audio filters.
- Save up to 15 Quick Tune presets and import or export the desktop client’s preset file.
- Record audio as WAV or M4A. Recordings are available in Files.
- Keep listening in the background, with Lock Screen controls and Live Activity status.
- Use a split layout with the waterfall on the iPhone Duo inner display and iPad. The app uses a single column on iPhone and the Duo cover display.

The app requires iOS or iPadOS 27.1 or later and also runs on Apple silicon Macs as a Designed for iPad app.

## TestFlight testers wanted

Want to try the app? [Email me to request a TestFlight invite](mailto:jeffrey@jeffreyrandow.org?subject=KiwiSDR%20Remote%20TestFlight). Include the email address you use with TestFlight so I can add you to the group.

## Privacy Policy

KiwiSDR Remote does not collect, track, sell, or share personal data. It uses no analytics, advertising trackers, or crash reporting services. Settings, favorites, presets, and recordings are stored on your device. Receiver passwords are stored in the iOS Keychain and sent only to the receiver you choose to connect to.

The app connects directly to the KiwiSDR receiver you enter or select. Receiver Finder downloads and caches the public receiver directory from `rx.linkfanel.net`. If you tap **Near me**, the app uses approximate location on your device to sort receivers and does not send that location to the developer or receiver directory. If you search for a place by name, Apple MapKit resolves your search to coordinates.

If you email me for a TestFlight invite, I use the address you provide to send the invitation through Apple TestFlight. [Repository privacy policy](https://github.com/jeffreycentex/kiwisdr-remote-ios/blob/main/PRIVACY.md)

## Support

Use [GitHub Issues](https://github.com/jeffreycentex/kiwisdr-remote-ios/issues) for support, bug reports, and feature requests. Include the app version, your device and OS version, and steps to reproduce the problem. Issues are public. Remove passwords, private receiver addresses, and other personal details before posting.
