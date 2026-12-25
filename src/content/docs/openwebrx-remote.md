---
title: OpenWebRX+ Remote install guide
description: Install the desktop client, connect to an OpenWebRX+ server, and set up tuning, audio, recording, and automation.
section: Software
order: 18
repo: https://github.com/jeffreycentex/openwebrx-client-dekstop
---

## Install the app

Download the archive for your platform from the `v0.2.0-dev` release. Packaged builds are available for Windows x64, macOS on Apple silicon, and Linux x64. Extract the archive before launching the app. On Debian or Ubuntu, install PortAudio if it is missing. [Release downloads](https://github.com/jeffreycentex/openwebrx-client-dekstop/releases/tag/v0.2.0-dev)

```sh
sudo apt-get install libportaudio2
```

### Run from source

Use Python 3.10 or later. Clone the repository and create an environment:

```sh
git clone https://github.com/jeffreycentex/openwebrx-client-dekstop.git
cd openwebrx-client-dekstop
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python run_owrxremote.py
```

On Windows, use `py -m venv .venv` to create the environment and run `.venv\Scripts\python.exe -m pip install -r requirements.txt` and `.venv\Scripts\python.exe run_owrxremote.py` from PowerShell.

## Connect and tune

My planned receiver at `home.jeffreyrandow.org:8076` is **offline for now**. Use a working OpenWebRX+ server with the bands and decoders you want. A profile change can affect other listeners on the same SDR.

1. On **Listen**, enter the OpenWebRX+ server address, such as `https://sdr.example.net` or `sdr.example.net:8073` if the operator supplies that port. Use the server URL the operator provides, including HTTPS when available.
2. Leave **Key** blank unless the server operator gives you an OpenWebRX+ magic key for protected controls.
3. Click **Connect**, then choose the **Profile** covering the band you want. Profiles describe the frequency ranges and receiver inputs the server offers.
4. Tune by clicking the waterfall, entering a frequency in MHz, or using **−** and **+**. **Step** controls the size of each tuning change. Use **Bandwidth** to set the passband and **Squelch** to mute weak signals or noise. **Auto** adjusts the squelch threshold relative to the signal meter.

Use **Presets** to recall or edit a frequency. NOAA Weather Radio and FRS/GMRS presets are included. A preset still needs a server profile that covers its frequency.

## HD Radio and digital voice

For HD Radio, choose a broadcast FM profile, tune the station’s frequency and select **HDR**. The server needs NRSC-5 support. Allow 10 to 30 seconds for a strong signal to lock. Select **HD1**, **HD2** or another available program. The station may send a logo, song art, title and artist. Changing stations returns to HD1.

For digital voice, tune the channel and select a mode from **Digital**. The server determines which modes appear. Check **DV Log** for calls and available details such as DMR talkgroups and timeslots.

## Decode messages

1. Open **Messages** on desktop or **Packets** on [iPhone or iPad](/docs/openwebrx-remote-ios/). The iOS panel is headed **Messages**.
2. Select a decoder, then select its frequency button. For example, choose **ACARS** and then **131.550 MHz**. The client tunes the receiver and starts that decoder. Selecting the same active channel again stops decoding.
3. Wait for traffic. Select a message to read its full text. When a position is available, use **Show on map** on desktop or the map button on iOS. Export the log as CSV to keep a copy.

These are starting points from the apps’ US presets. Pick a frequency used in the area **around the receiver**.

| Decoder | Frequency in MHz | What to look for |
|---|---|---|
| ACARS | 131.550, 130.025, 129.125, 130.425, 130.450 | Aircraft text, flight identifiers and reports |
| VDL2 | 136.650, 136.975, 136.700, 136.800 | Digital aircraft messages |
| APRS | 144.390 | Callsigns, paths, positions and weather reports |
| Meshtastic | 906.875 | Messages on the US LongFast preset |
| MeshCore | 910.525 | Announcements, Public and selected hashtag channels |

For a frequency outside the preset list, tune it first and select the decoder under **Decode** on the radio screen. On desktop, a labeled waterfall bookmark can also start the matching decoder. Selecting another operating mode turns decoding off. Desktop squelch pauses during decoding and returns afterwards.

### Meshtastic and MeshCore

Both mesh decoders use the raw signal. **Silence is normal.** Watch the message list. Check that the receiver covers the local frequency and that the network uses the expected radio settings.

For MeshCore, start with **Public**. To follow a hashtag channel, choose **MeshCore → Channels…** in desktop Messages, or **Settings → MeshCore channels** on iOS. Add the exact channel name, including its capitalization. On desktop, enter one name per line. The channel list controls which messages you read on the selected frequency.

If a decoder is unavailable, check the server’s advertised modes and its profile coverage. A quiet channel can also mean there is simply no traffic yet.

## Audio, filters, and recording

On **Audio**, choose a device under **Play to**. Enable **Also play to** to send the same audio to a second device, such as a virtual cable for fldigi or WSJT-X. Each output has its own gain. [Virtual audio cable setup](/docs/virtual-audio/)

Under **Record to file**, choose a folder and format, then click **Record**. WAV uses the receiver audio’s sample rate and starts a new part when the rate changes. M4A/MP4 requires PyAV.

On **DSP**, use server noise reduction to soften background noise. The local bandpass keeps audio around a selected center and width, and the manual notch suppresses a narrow tone.

## Automation

The **Automation** tab offers Hamlib NET rigctld on `127.0.0.1:4532` (model 2) and the local HTTP API at `http://127.0.0.1:7373/api/v1`. Keep both bound to loopback for local tools. In a source checkout, run `python run_owrxremote.py --headless` to start without the GUI and `python run_owrxremote.py ctl status` from a second terminal to check the running instance.

## Troubleshoot

- **Can’t connect.** Check the URL and confirm the receiver opens in a browser. Ask its operator about access requirements if it is restricted.
- **A preset is outside the current band.** Choose a profile that covers the frequency if one is available.
- **Connected but silent.** Check the playback device, gain, and squelch. Try a known active channel.
- **Need help.** Include the OS, app version, and steps to reproduce. [GitHub Issues](https://github.com/jeffreycentex/openwebrx-client-dekstop/issues)
