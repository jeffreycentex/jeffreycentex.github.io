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
  - src: /img/projects/kiwi-ios-current-duo-inner-1-listen.webp
    alt: KiwiRemote split layout with waterfall, tuning controls, and presets on the unfolded iPhone Duo
    caption: Split layout on the iPhone Duo inner display.
  - src: /img/projects/kiwi-ios-current-iphone-2-finder.webp
    alt: Receiver Finder on iPhone showing search, filters, and the public receiver list
    caption: Find public receivers in a list or switch to Map.
  - src: /img/projects/kiwi-ios-current-iphone-1-listen.webp
    alt: KiwiRemote connected to a receiver on iPhone with tuning and audio controls
    caption: Compact Listen screen on iPhone.
  - src: /img/projects/kiwi-ios-current-duo-outer-1-listen.webp
    alt: KiwiRemote on the iPhone Duo cover display
    caption: Listen screen on the iPhone Duo cover display.
  - src: /img/projects/kiwi-ios-current-ipad-1-listen.webp
    alt: KiwiRemote waterfall and Quick Tune presets on iPad
    caption: Split layout on iPad.
  - src: /img/projects/kiwi-ios-current-iphone-3-dsp.webp
    alt: Receiver and local audio filter settings on iPhone
    caption: DSP controls for the receiver and local playback.
  - src: /img/projects/kiwi-ios-current-iphone-4-quicktune.webp
    alt: KiwiRemote Quick Tune editor showing named presets with frequencies and modes
    caption: Quick Tune preset editor in the current source build.
  - src: /img/projects/kiwi-ios-current-iphone-5-recordings.webp
    alt: KiwiRemote recordings list showing WAV and M4A files with playback and share controls
    caption: Play or share saved recordings.
---

KiwiSDR Remote for iOS is a native SwiftUI companion to the [desktop client](/projects/kiwisdr-remote/). Connect directly to a KiwiSDR receiver you already use, or find a public station through the Receiver Finder map or list and save it to your favorites.

> **KiwiSDR proxy connection warning**
>
> You may have trouble connecting to KiwiSDR receivers on the proxy network. In a December 18 forum post, the proxy operator said they were blocking more than 300 apps on the public KiwiSDR network and that using a blocked app can lead to a 24-hour IP block. I hope we can resolve this soon. I designed this client to be a “good citizen” when it connects to a KiwiSDR host, and I plan to pull my own KiwiSDR from the proxy network soon because of this policy. [More information on the KiwiSDR forum](https://forum.kiwisdr.com/index.php?p=/discussion/3947/christmas-is-cancelled#latest)

## What you can do

- Tune and listen in USB, LSB, AM, AMN, AMW, and FMN. Tap the waterfall to tune, zoom in to inspect signals, and use the noise reduction and audio filters.
- Save Quick Tune presets and import or export the desktop client’s preset file. The current source adds CW reception and expands the editor to 21 slots with optional mode recall.
- Record audio as WAV or M4A. Recordings are available in Files.
- Keep listening in the background, with Lock Screen controls and Live Activity status.
- Use a split layout with the waterfall on the iPhone Duo inner display and iPad. The app uses a single column on iPhone and the Duo cover display.

The app requires iOS or iPadOS 27.1 or later. The App Store also lists compatibility with Apple silicon Macs running macOS 27.2 or later.

## Get the app

KiwiSDR Remote for iOS is available free as **KiwiRemote**. [Download from the App Store](https://apps.apple.com/app/kiwiremote/id6841290322)

## Privacy Policy

KiwiSDR Remote does not collect, track, sell, or share personal data. It uses no analytics, advertising trackers, or crash reporting services. Settings, favorites, presets, and recordings are stored on your device. Receiver passwords are stored in the iOS Keychain and sent only to the receiver you choose to connect to.

The app connects directly to the KiwiSDR receiver you enter or select. Receiver Finder downloads and caches the public receiver directory from `rx.linkfanel.net`. If you tap **Near me**, the app uses approximate location on your device to sort receivers and does not send that location to the developer or receiver directory. If you search for a place by name, Apple MapKit resolves your search to coordinates.

[Repository privacy policy](https://github.com/jeffreycentex/kiwisdr-remote-ios/blob/main/PRIVACY.md)

## Support

Use [GitHub Issues](https://github.com/jeffreycentex/kiwisdr-remote-ios/issues) for support, bug reports, and feature requests. Include the app version, your device and OS version, and steps to reproduce the problem. Issues are public. Remove passwords, private receiver addresses, and other personal details before posting.
