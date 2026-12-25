---
title: OpenWebRX+ Remote for iOS operating guide
description: Connect to a receiver, select HD Radio programs, read aircraft and mesh messages, and record audio on iPhone or iPad.
section: Software
order: 19
---

OpenWebRX Remote runs on iOS or iPadOS 27.1 or later. For a TestFlight invitation, send me the email address you use with TestFlight. [Request an invitation](mailto:jeffrey@jeffreyrandow.org?subject=OpenWebRX%20Remote%20TestFlight)

## Connect to a receiver

Find a public server on [Receiverbook](https://www.receiverbook.de/?type=openwebrx&band=) and copy its address.

1. Tap **Connect** or open **Settings** with the gear. Under **Receiver**, enter the server address. Use the full HTTPS address if the operator provides one. The app needs an address you supply.
2. Enter a **Magic key** only if the operator requires one for profile changes. Add a name and tap **Save receiver** to keep the station in your list.
3. Tap **Connect**. To change the address, disconnect first. My planned server at `home.jeffreyrandow.org:8076` is **offline for now**.

Choose a profile that covers the band you want. The app can switch profiles when you tune outside the current band. A profile change can affect other listeners sharing the same SDR.

## Tune and listen

Tap the frequency to enter a value or use **−** and **+** with the selected step. Tap a signal on the waterfall to tune it. Zoom to inspect a crowded band or pan to see another portion of the profile. A receiver bookmark can tune a channel and start the corresponding decoder.

Use **Presets** for NOAA Weather Radio and FRS/GMRS channels. Edit your own Quick Tune list or import and export `quicktune.txt`. The **DSP** panel offers receiver noise reduction and local bandpass and notch filters. Use **Auto** squelch to set the threshold relative to signal strength.

## HD Radio and digital voice

Select a broadcast FM profile. On the waterfall, look for two solid strips flanking the main FM signal. These digital sidebands are a clue that the station broadcasts HD Radio. Tune to the center of the station and choose **HDR**. Allow 10 to 30 seconds for synchronization. If the station offers extra programs such as HD2 or HD3, choose one from the HD Radio selector. A weak signal can prevent a lock. The receiver needs NRSC-5 support.

For digital voice, select a supported mode and open **Digital** to see the call log. Depending on the server, you can choose DMR, System Fusion (YSF), P25, D-STAR, NXDN or M17.

## Read messages

Open **Packets** and select **ACARS**, then tap **131.550** for a common US aircraft channel. For APRS, choose **APRS** and tap **144.390**. For either mesh network, choose **Meshtastic** or **MeshCore** and the matching channel. Mesh decoding mutes the audio. Watch the message list for activity. Tap the active channel again to stop.

For a different frequency, tune first and use **Decode** below the frequency. For MeshCore hashtags, open **Settings → MeshCore channels** and add the exact name. [All five decoders, channel presets and examples](/docs/openwebrx-remote/#decode-messages)

## Record and share

Choose WAV or M4A in **Settings → Recording**. Tap **Record** on the radio screen and tap again to stop. The app starts a new file when audio changes between mono and stereo. Play or share recordings in the app or Files. For text traffic, export the message log as CSV before closing the app.

## Troubleshooting

If a decoder is unavailable, check whether the server supports it. If you see no messages, check the selected band, local channel and signal strength. For HD Radio, confirm the station broadcasts a digital signal and allow time for synchronization. [Email support](mailto:jeffrey@jeffreyrandow.org?subject=OpenWebRX%20Remote%20iOS%20Support)
