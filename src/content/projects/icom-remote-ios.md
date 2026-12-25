---
title: ICOM Remote for iOS
tagline: Control an Icom IC-7300MK2 or IC-705 from an iPhone or iPad, with remote voice, WAV recording, and a layout optimized for iPhone Duo.
repo: https://github.com/jeffreycentex/icom-remote-ios-next
docs: icom-remote-ios
docsLabel: Operating guide
order: 25
platforms: [iOS, iPadOS]
tags: [Swift, SwiftUI, RS-BA1, Icom]
license: GPL-3.0-or-later
screenshots:
  - src: /img/projects/icom-ios-new-iphone-duo-unfolded-01-dashboard-dark.webp
    alt: Icom Remote dashboard on the unfolded iPhone Duo
    caption: Unfolded iPhone Duo dashboard in Dark Mode.
  - src: /img/projects/icom-ios-new-iphone-duo-01-dashboard-dark.webp
    alt: Radio controls on the iPhone Duo cover display
    caption: Compact iPhone Duo dashboard.
  - src: /img/projects/icom-ios-new-ipad-13-02-dashboard-light.webp
    alt: Icom Remote dashboard on a 13-inch iPad
    caption: 13-inch iPad dashboard in Light Mode.
  - src: /img/projects/icom-ios-new-iphone-6.9-01-dashboard-dark.webp
    alt: Icom Remote dashboard on a 6.9-inch iPhone
    caption: 6.9-inch iPhone dashboard in Dark Mode.
  - src: /img/projects/icom-ios-new-iphone-6.9-05-vfo-split-repeater.webp
    alt: VFO, split, duplex and repeater settings for Icom Remote
    caption: VFO, split, duplex and repeater controls.
  - src: /img/projects/icom-ios-new-iphone-6.9-06-recording.webp
    alt: Recording and export controls for Icom Remote
    caption: Play, share or delete WAV recordings and choose an export folder.
  - src: /img/projects/icom-ios-new-iphone-6.9-04-settings-quicktunes-audio.webp
    alt: Icom settings with Quick Tune import and export and modulation paths
    caption: Quick Tune file exchange, modulation paths and microphone gain.
---

I built ICOM Remote for iOS so I could join Air Force MARS nets from my iPhone when I was away from the house or office. The app connects directly to the IC-7300MK2 or IC-705 over the radio's RS-BA1 network interface.

## What you can do

- Listen and talk through your remote radio. Voice push-to-talk requires you to arm it first, and a prominent **STOP** button is always within reach on the radio screen.
- Adjust frequency, mode, filters, RF gain and transmit power, or jump to a saved frequency with Quick Tune.
- Record receive audio as WAV files.
- Use a two-column layout on the iPhone Duo inner display, with a compact layout on the outer display.

I've tested the app on an **iPhone Duo** and **iPad mini**. The current build focuses on voice, recording and radio control. It doesn't include fldigi decoding or FLAMP file handling.

## What’s new

The main screen now puts recording, mute, receive volume and output selection together. Tap the frequency for the keypad. The radio reports the selected filter’s width below the frequency. Choose from 11 themes and adjust the receive buffer for your connection.

The app saves the recording when a link drops and reconnects with voice PTT disarmed. Playing a saved recording mutes the receiver and locks PTT. The latest changes also improve key-up confirmation and recovery after a failed tune. [Changelog](https://github.com/jeffreycentex/icom-remote-ios-next/blob/main/CHANGELOG.md)

## Try it on TestFlight

ICOM Remote is available through TestFlight. Interested in testing? [Email me to request an invite](mailto:jeffrey@jeffreyrandow.org?subject=ICOM%20Remote%20TestFlight). Include the email address you use with TestFlight so I can add you to the group.

## Privacy Policy

ICOM Remote for iOS does not collect personal information or usage data. The app does not send data to the developer or to any third party. It does not use analytics, advertising trackers, or automated crash reporting.

The app communicates directly with the radio you configure to exchange control commands and audio. It uses the microphone when you transmit voice. Recordings stay on your device. The app also copies new recordings to an export folder if you select one. If you choose a cloud-synced folder, syncing is handled by your device and the storage provider you chose.

If you email me for a TestFlight invite, I use the address you provide to send the invitation through Apple TestFlight.

## Support

Support is handled through [GitHub Issues](https://github.com/jeffreycentex/icom-remote-ios-next/issues). Use it to report bugs, ask for help, or request features. When reporting a problem, include your app version, device model, iOS or iPadOS version, and radio model. Issues are public, so remove credentials, station addresses, and other private details before posting.
