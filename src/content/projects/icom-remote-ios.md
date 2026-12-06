---
title: ICOM Remote for iOS
tagline: Control an Icom IC-7300MK2 or IC-705 from an iPhone or iPad, with remote voice, WAV recording, and a layout optimized for iPhone Duo.
repo: https://github.com/jeffreycentex/icom-remote-ios-next
order: 25
platforms: [iOS, iPadOS]
tags: [Swift, SwiftUI, RS-BA1, Icom]
license: GPL-3.0-or-later
screenshots:
  - src: /img/projects/icom-ios-duo-inner.webp
    alt: Dark two-column radio controls on the iPhone Duo inner display
    caption: "iPhone Duo inner display. Tuning and push-to-talk on the left, meters and Quick Tune presets on the right."
  - src: /img/projects/icom-ios-iphone-duo-outer.webp
    alt: Compact radio controls and push-to-talk on the iPhone Duo outer display
    caption: "iPhone Duo outer display. A compact layout keeps push-to-talk at the bottom."
  - src: /img/projects/icom-ios-ipad-pro-13-portrait.webp
    alt: Portrait tablet layout with meters, Quick Tune presets and push-to-talk
    caption: "13-inch iPad Pro portrait layout preview."
  - src: /img/projects/icom-ios-iphone-18-pro-portrait.webp
    alt: Portrait phone layout with tuning, meters and a push-to-talk bar
    caption: "iPhone 18 Pro portrait layout preview."
  - src: /img/projects/icom-ios-iphone-18-pro-max-portrait.webp
    alt: Portrait phone layout with tuning, meters and Quick Tune
    caption: "iPhone 18 Pro Max portrait layout preview."
---

I built ICOM Remote for iOS so I could join Air Force MARS nets from my iPhone when I was away from the house or office. The app connects directly to the IC-7300MK2 or IC-705 over the radio's RS-BA1 network interface.

## What you can do

- Listen and talk through your remote radio. Voice push-to-talk requires you to arm it first, and a prominent **STOP** button is always within reach on the radio screen.
- Adjust frequency, mode, filters, RF gain and transmit power, or jump to a saved frequency with Quick Tune.
- Record receive audio as WAV files.
- Use a two-column layout on the iPhone Duo inner display, with a compact layout on the outer display.

I've tested the app on an **iPhone Duo** and **iPad mini**. The current build focuses on voice, recording and radio control. It doesn't include fldigi decoding or FLAMP file handling.

## Try it on TestFlight

Interested in testing? [Email me to request an invite](mailto:jeffrey@jeffreyrandow.org?subject=ICOM%20Remote%20TestFlight). Include the email address you use with TestFlight so I can add you to the group.
