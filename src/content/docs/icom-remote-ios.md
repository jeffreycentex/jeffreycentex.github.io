---
title: ICOM Remote for iOS operating guide
description: Connect to an IC-7300MK2 or IC-705, tune the radio, configure transmit audio, and record sessions from iPhone or iPad.
section: Software
order: 27
repo: https://github.com/jeffreycentex/icom-remote-ios-next
---

ICOM Remote for iOS connects directly to an IC-7300MK2 or IC-705 over the radio’s network connection. You can tune, listen, transmit voice, and record receive audio. On the iPhone Duo inner display, the app puts tuning and transmit controls beside the meters and Quick Tune presets.

## Connect to your radio

1. Enable **Network Control** on the radio and create a network username and password. Make sure your iPhone or iPad can reach the radio over your local network or VPN. For radio-side setup, see the [desktop guide’s network setup section](/docs/icom-remote/#set-up-the-radio).
2. In the app, tap the gear. Under **Radio & Network**, select the **Profile** matching your radio. Add a nickname if you want to distinguish it from other saved radios.
3. Enter the **Host or IP address**, **Username**, and **Password** from the radio’s network settings. Use the radio’s address as seen from your network or VPN.
4. Tap **Save** or **Save as New** if you want to keep the profile. Then tap **Connect** in Settings or on the main screen. Allow **Local Network** access when prompted. Confirm you get a frequency readout and receive audio before arming voice.
5. To switch stations later, use the radio selector at the top of the main screen or choose one in **Saved Radios**.

Start on the same local network to verify setup. For remote access, use a VPN rather than exposing the radio’s control ports to the public internet.

## Tune and monitor

- Tap the frequency to open the keypad. Use **−** and **+** for step tuning. The display shows kHz to 10 Hz precision, with the radio’s filter width below it.
- Use **VFO A/B** to choose the active VFO. **A = B** equalizes the two VFOs and **A ↔ B** swaps them.
- **USB**, **LSB**, **AM**, and **FM** select the operating mode. **DATA** switches the radio into or out of its data variant. **FIL1–FIL3** select the radio’s configured IF filter presets. Their widths depend on your radio’s settings and mode.
- Use **Quick Tune** to recall a preset. Long-press a preset to edit it or save the current frequency and mode. The preset editor lets you choose whether to recall mode, DATA, and filter along with the frequency.
- **Signal** shows receive strength. **Output** and **SWR** help you monitor transmit power and antenna match. **TX Power** sets the requested output, while **RF Gain** controls receiver sensitivity. Speaker volume adjusts playback on your device.

The app supports **CW** on both radios and **WFM** on the IC-705. Voice PTT stays locked in those modes. Turn **Keep Screen Awake** off in Settings if you want the screen to lock during background listening.

In **Settings → Quick Tunes**, use **Export Quick Tunes…** to back up your presets as JSON or **Import Quick Tunes…** to load them. **Theme** changes the appearance. The session log is in Settings.

## Choose receive and transmit settings

**Receive Buffer** trades delay for smoother audio. Choose **Low** (100 ms) for a good local link, **Normal** (250 ms) for everyday listening or **High** (500 ms) when audio breaks up on a VPN or cellular connection.

| Control | What it does |
|---|---|
| ATT | Reduces strong signals at the radio’s input. Try it if strong signals are overloading the receiver. |
| P.AMP | Raises receiver sensitivity for weak signals. Use the lighter setting first when the profile offers two levels. |
| NB / NR / ANF | Noise blanker tackles impulse noise, noise reduction softens background noise, and auto notch removes steady tones. Auto notch can remove tones you intended to hear. |
| COMP | Turns the radio’s speech compressor on or off in supported voice modes. |
| IC-705 Power Source | Tells the app whether the radio is on battery or external power so it can display the corresponding power scale. |
| TX Mic Gain / TX Mic Level | Adjusts the device microphone’s transmit gain and shows the peak level. If **CLIP** appears while speaking normally, lower TX Mic Gain. |

The audio route picker controls where receive audio plays. AirPlay is receive-only. For voice transmit, use an input the app can access and grant microphone permission when prompted.

### Modulation paths

**DATA MOD** selects the radio’s transmit audio source with DATA mode on. **DATA OFF MOD** selects the source with DATA mode off. These settings choose where the audio comes from when the radio transmits.

- For **voice from the iPhone**, turn on **Manage DATA OFF MOD**. The app selects the network input, **LAN** on the IC-7300MK2 or **WLAN** on the IC-705. Check **DATA OFF MOD Source** before transmitting.
- For **data from a computer plugged into the radio**, leave **Manage DATA MOD** off and select **USB** for DATA MOD on the radio. Put the radio in DATA mode when using the local program.
- For **local microphone use**, choose **MIC** or **MIC/USB**, as appropriate for your radio. **MIC/USB** allows the radio’s microphone and local USB audio input. Choose the corresponding restore source if you want that input ready after disconnect.

**DATA MOD Restore** and **DATA OFF MOD Restore** let you choose what the app puts back for managed paths. See the desktop guide for examples of local, remote, and mixed audio setups. [Transmit audio routing](/docs/icom-remote/#switching-between-lan-and-local-usb-audio)

## Use push-to-talk

For remote voice, select a voice mode with **DATA** off, check the transmit audio source, and turn on **Arm voice**. Press and hold **Hold to Talk**, then release it to return to receive. Use the red **STOP** button to end transmitting and disarm immediately.

The app also disarms on events such as screen lock, backgrounding, audio route changes, disconnect, and the three-minute continuous transmit cutoff. If you see **PTT Locked**, check the connection, voice arming, and modulation path before trying again.

## Record and export

Tap **Record** below the tuning controls while connected. Tap it again to stop. A dropped connection stops and saves the WAV file. Changing the receive volume or muting playback leaves the recording level alone.

Open **Recordings** in the header to play, share or delete files. Playback mutes live audio and locks PTT. The app keeps recordings in its Documents folder, accessible through Files. Use **Choose Folder…** to copy future recordings to an additional destination such as iCloud Drive.

## Troubleshoot

- **Can’t connect**. Check Network Control, the radio profile and credentials, and whether the device can reach the radio on your LAN or VPN. The radio typically uses UDP ports 50001–50003 for control, CI-V, and audio.
- **Can receive but can’t transmit voice**. Check that DATA is off, **Arm voice** is on, the microphone is available, and **DATA OFF MOD Source** shows LAN or WLAN.
- **The local mic is silent after disconnect**. Check the radio’s **DATA OFF MOD** setting and the app’s restore selection. For the microphone at the radio, use MIC or MIC/USB.
- **Need help**. Include the app version, device, radio model, and steps to reproduce. Leave credentials and private station details out of public reports. [GitHub Issues](https://github.com/jeffreycentex/icom-remote-ios-next/issues)
