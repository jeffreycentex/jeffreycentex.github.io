---
title: OpenWebRX+ Remote install guide
description: Install the desktop client, connect to an OpenWebRX+ server, and set up tuning, audio, recording, and automation.
section: Software
order: 18
repo: https://github.com/jeffreycentex/openwebrx-client-dekstop
---

## Install the app

Download the archive for your platform from the `v0.1.0-dev` release. Packaged builds are available for Windows x64, macOS on Apple silicon, and Linux x64. Extract the archive before launching the app. On Debian or Ubuntu, install PortAudio if it is missing. [Release downloads](https://github.com/jeffreycentex/openwebrx-client-dekstop/releases/tag/v0.1.0-dev)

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

1. On **Listen**, enter the OpenWebRX+ server address, such as `https://sdr.example.net` or `sdr.example.net:8073` if the operator supplies that port. Use the server URL the operator provides, including HTTPS when available.
2. Leave **Key** blank unless the server operator gives you an OpenWebRX+ magic key for protected controls.
3. Click **Connect**, then choose the **Profile** covering the band you want. Profiles describe the frequency ranges and receiver inputs the server offers.
4. Tune by clicking the waterfall, entering a frequency in MHz, or using **−** and **+**. **Step** controls the size of each tuning change. Use **Bandwidth** to set the passband and **Squelch** to mute weak signals or noise. **Auto** adjusts the squelch threshold relative to the signal meter.

Use **Presets** to recall or edit a frequency. NOAA Weather Radio and FRS/GMRS presets are included. A preset still needs a server profile that covers its frequency.

## HD Radio, digital voice, and APRS

- Choose **HDR** for an HD Radio broadcast when the server supports NRSC-5. The subchannel selector switches between services such as HD1 and HD2 when available.
- Use the **Digital** mode row for DMR, YSF, D-Star, or M17 when the server advertises them. View decoded activity in **DV Log**.
- Enable **APRS** to request the server’s Packet/APRS decoder and review results in **Packet**. Both logs support CSV export.

If a mode is missing, check the server profile and the decoders enabled by its operator.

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
