---
title: KiwiSDR Remote for iOS operating guide
description: Connect to a KiwiSDR, find public receivers, tune with the waterfall, adjust filters, and record audio on iPhone or iPad.
section: Software
order: 17
repo: https://github.com/jeffreycentex/kiwisdr-remote-ios
---

KiwiSDR Remote is a receive-only app for iOS and iPadOS 27.1 or later. It is listed as **KiwiRemote**. [Download from the App Store](https://apps.apple.com/us/app/kiwiremote/id6841290322)

## Connect to a receiver

1. Open **Settings** using the gear. Enter the receiver address there. **Callsign / Name** is optional.
2. Enter the hostname or IP address followed by the port, such as my New Braunfels receiver at `home.jeffreyrandow.org:8075`. If the owner gives you an HTTPS address, enter it as provided, including `https://`.
3. Enter the **receiver password** only if the owner requires it. The **time-limit exemption password** is a separate credential the owner can provide. Leave either field blank when it doesn't apply.
4. Tap **Connect**. If Apple asks for **Local Network** access for a LAN receiver, allow it. You can change that permission in **Settings → Privacy & Security → Local Network**.

**Compression (saves data)** uses ADPCM for the audio stream. Leave it on to reduce bandwidth, especially on cellular. Changes apply on the next connection. The app stores the passwords in Keychain.

## Find public receivers

On a compact screen, tap the receiver name and choose **Find a receiver…**. On a wider screen, tap the magnifying glass. Browse the list or map, then choose a station. Use the star to save a favorite for later. You can sort by distance from **Near me**, a place name, a Maidenhead grid square, or coordinates. **Near me** uses your location with permission. Filters can show free channels, set a minimum SNR, or limit results to stations that cover your current frequency.

Under **Filters**, turn on **Hide proxy stations** to leave proxy receivers out of the map and list. My former proxy address is temporarily offline.

## Tune and listen

Tap the frequency to open the keypad. Enter `7.074` and tap **MHz**, or enter `7074` and tap **kHz**. Both tune the same signal. Use **Width** to adjust the passband for the current mode. Use **−** and **+** for smaller changes, and use the step menu to set how far each tap moves. The S-meter shows signal strength in S-units and dBm. **OVL** indicates the receiver’s converter is overloaded.

| Mode | When to try it |
|---|---|
| USB / LSB | Single-sideband voice or digital signals. Match the transmitting station’s sideband. |
| AM / AMN / AMW | AM broadcast or other AM signals. The narrow filter helps reject nearby signals, while the wide filter can sound better on a clear channel. |
| CW | Morse code. Narrow the passband to isolate the tone. |
| FMN | Narrowband FM signals within the receiver’s tuning range. |

**Quick Tune** presets recall saved frequencies. Open **Presets** and tap **Edit** to manage them or exchange a `quicktune.txt` file with the desktop client. In the current source build, Quick Tune supports 21 slots and optional mode recall. You can also long-press an individual preset or import and export from **Settings**.

The audio route picker lets you choose the speaker, wired headphones, or Bluetooth. Audio can continue when the screen locks. Lock Screen play and pause reconnect and disconnect, and next and previous step through Quick Tune. On supported iPhones, the Live Activity shows session information such as signal strength and recording time.

## Use the waterfall

The waterfall shows signal strength across frequencies as new lines scroll in. It starts visible in the split layout on the iPhone Duo inner display and larger iPad windows. On a compact screen, tap **Show** in the Waterfall panel.

- **Tap** a signal to tune to it. Pinch or use **−** and **+** to zoom. Drag sideways to pan. Tap a preset label to tune. On a split screen, drag the handle to resize the waterfall or double-tap it to restore automatic sizing. Use the full-screen button for a larger view.
- **Show whole band** resets the view around the tuned band.
- **Speed** changes how quickly the display updates. The app caps the update rate on cellular, and you can disable the waterfall on cellular from its menu.
- **Levels** changes the colors used to show signal strength. Automatic levels adapt to the noise floor. With manual levels, raise or lower the displayed range to make weak signals easier to see.

## Adjust DSP

Open the **DSP** tab. **Automatic gain (AGC)** adjusts gain as signal strength changes. Threshold sets where gain control starts and decay sets how quickly gain recovers. Switch AGC off to set gain manually. KiwiSDR 2 receivers that report an attenuator also offer RF attenuation for strong signals.

| Setting | What it does |
|---|---|
| Noise blanker | Suppresses brief impulse noise at the receiver. Gate sets the blanking duration and Threshold controls when it triggers. |
| Noise reduction | Reduces background noise at the receiver. Turn it off if it distorts the signal you want to hear. |
| Auto notch | Suppresses steady tones at the receiver. Leave it off when those tones are part of the signal you want to hear. |
| Bandpass | Keeps audio around a chosen center frequency. Use the width to narrow or widen what you hear. |
| Manual notch | Removes a narrow slice of audio around an unwanted tone. |

The last two are local playback filters. The recording takes receiver audio before those local filters.

**Squelch** mutes playback below the selected threshold. It leaves recordings unaffected. The mute button and playback volume also leave recordings alone. Use **Settings → About** to view or share the session log.

## Record and manage a session

Choose **WAV** for uncompressed audio or **M4A** for a smaller file, then tap **Record**. Open **Recordings** to play, share, or delete a file. In Files on iPhone, recordings are under **On My iPhone → KiwiSDR → Recordings**.

A recording can continue through an automatic reconnect, with a gap in the file. Tapping **Disconnect**, reaching the session limit, or hitting a fatal connection error stops recording. The app can show a countdown for applicable public sessions. Receiver owners may also enforce their own limits.

## Troubleshoot

- **Can’t connect**. Check the address, port, and Local Network permission. Ask the receiver owner about passwords, channel availability, or the correct TLS URL.
- **Connected but silent**. Check volume, the selected audio output, and whether you can hear another frequency. Turn off the local filters temporarily to rule out a filter setting.
- **Audio works but the waterfall is blank**. Check that the waterfall is shown and allowed on your current network. Audio and the waterfall use separate streams.
- **Need help**. Include the app version, device, and steps to reproduce. Leave receiver credentials out of public reports. [GitHub Issues](https://github.com/jeffreycentex/kiwisdr-remote-ios/issues)
