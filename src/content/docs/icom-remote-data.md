---
title: Icom Remote DSP
description: Configure radio DSP and computer receive filters in Icom Remote Client Next.
section: Software
order: 25
repo: https://github.com/jeffreycentex/icom-remote-client-next
---

Use the DSP tab in [Icom Remote Client Next](/projects/icom-remote/) to adjust receiver noise controls and filter audio on your computer. See the [install guide](/docs/icom-remote/) for setup.

## Filter the audio (DSP tab)

The **DSP** tab separates the radio's receive processing from computer audio filters.

**IC-7300MK2 radio controls** give independent Noise Reduction and Noise Blanker switches and levels, plus Off/Auto/Manual notch. A manual notch has a relative passband position and Wide, Mid or Narrow width. These controls show readback from the radio, and are enabled for the IC-7300MK2.

**Computer receive filters** are a SciPy bandpass and an independent manual audio notch. Set the center and full width in audio Hz, then click **Apply audio filters**.

- Selecting **Custom** on the Radio tab selects FIL1 and turns on the computer bandpass.
- Selecting FIL1 to FIL3 turns that bandpass off.
- The notch can stay on independently.
- Filters affect playback, virtual audio outputs and recordings, but are limited by the radio's IF filter.

## Related

- [Icom Remote install guide](/docs/icom-remote/)
- [Remote Data Decoding and FLAMP](/docs/kiwisdr-remote-data/)
- [Virtual audio cables](/docs/virtual-audio/)
