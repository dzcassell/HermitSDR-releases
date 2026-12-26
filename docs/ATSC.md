# ATSC 1.0 TV (8-VSB) Station Inspector

HermitSDR includes a receive-only inspector for **ATSC 1.0** digital television, the over-the-air system used in North America (`Decode ▸ VHF, Space & Utility ▸ ATSC 1.0 TV (8-VSB)`). It tunes one 6 MHz TV channel, recovers the station's MPEG-2 transport stream and shows what the station carries: its virtual channels (4.1, 4.2 …), the programs and their video and audio streams, and how well the signal is being received.

> **Receive only.** HermitSDR never transmits on a television channel. It does not decode the picture or the sound itself: to watch, it hands the transport stream to a video player on this Mac.

---

## Sources & Provenance

Contributed by rezolytics (#601). The contributor states it was written from the public standards, with no third-party decoder source read or copied:

- **Transmission:** ATSC A/53 (8-VSB: 10.762 Msym/s, pilot 309.44 kHz above the lower channel edge, 832-symbol segments, 313-segment fields, 12-way trellis code, convolutional interleaver, `RS(207,187)`, randomizer).
- **Tables:** ISO/IEC 13818-1 (MPEG-2 transport stream: PAT, PMT) and ATSC A/65 PSIP (MGT, TVCT / CVCT virtual channels, STT system time).

---

## What It Needs

- **A receiver that supplies at least `6 MS/s` of raw IQ** and tunes the TV bands (54–88 MHz, 174–216 MHz, 470–608 MHz), directly or through a transverter profile.
  - **Airspy R2** at `10 MS/s`: the receiver it was written and tried on.
  - **Airspy Mini** at `6 MS/s`: accepted, untested. A 6 MHz channel only just fits.
  - **SDRplay** (`3.072 MS/s` of raw IQ here) and **RTL-SDR / `rtl_tcp`** (`3.2 MS/s`): not enough bandwidth. The window says so and the controls stay disabled.
  - **Airspy HF+ / Discovery** and the HF radios: no wideband raw IQ; unavailable.
- **A station you can receive.** ATSC 1.0 needs a clean signal; an indoor antenna may show pilot lock and no channels.
- **Processor time:** roughly one core while Decode ATSC is on.

Turning **Decode ATSC** on or off restarts the receiver stream at the new rate (an Airspy R2 moves between `2.5 MS/s` and `10 MS/s`), so audio and the display pause briefly. ADS-B and UAT share the same raw IQ copy; switching those does not restart an Airspy.

---

## Using the Window

1. Open `Decode ▸ VHF, Space & Utility ▸ ATSC 1.0 TV (8-VSB)`.
2. Choose an **RF channel** (2–36) in the picker. This is the channel the station transmits on, which is often not the number it shows on a television: a station known as "4" may transmit on RF channel 20.
3. Press **Tune**. The receiver is centred on that channel. Tune does not turn the decoder on.
4. Turn on **Decode ATSC**. The dot beside the title goes yellow (looking), orange (pilot or segment sync found) and green (field sync found, data flowing).

Decoding carries on when the window is closed. It stops when Decode ATSC is turned off, when the radio disconnects, or when the receiver can no longer supply the bandwidth.

- **Channels** tab: one row per virtual channel with its number, the station's short name, program number, modulation, service type and the elementary streams its program map lists.
- **Streams** tab: the transport stream ID, each program with its PCR PID and streams, and a running packet count for every PID seen.
- **Diagnostics** tab: RF level, pilot offset and SNR, pilot / segment / field sync, equalizer error, Reed–Solomon results, packets marked in error (TEI), continuity errors, table CRC failures, and raw IQ blocks dropped because decoding fell behind.
- **Export CSV** saves the virtual channels and their streams; **Export JSON** saves those and the diagnostics.
- **Clear** empties the tables and counters and restarts acquisition.

The status line under the header repeats the essentials: RF channel, IQ rate, pilot offset and SNR, field syncs, TEI rate and drops.

---

## Watching in VLC

**Watch** on a channel row sends that one program; **Stream UDP** in the header sends the whole station.

- The stream goes to `udp://127.0.0.1:1234`, which is this Mac only. Nothing is sent to the network.
- If [VLC](https://www.videolan.org/vlc/) is installed, HermitSDR opens it on that address. Picture and sound are VLC's work.
- If VLC is not installed, the stream is left running and the window shows the address. Open `udp://@127.0.0.1:1234` in any player that accepts MPEG-TS over UDP.
- Pressing **Watch** on another row switches the program without restarting the stream. **Stop** on the row, or **Stop UDP** in the header, ends it. So does turning Decode ATSC off.

Reception errors show as blocking or dropouts in the player; the TEI figure in the status line says how many packets could not be repaired.

---

## Files It Writes

- **Record .ts…** asks where to save, then writes the station's whole transport stream (all programs, 188-byte packets) until **Stop .ts**, or until Decode ATSC is turned off or the radio disconnects. The stream is 19.39 Mbit/s: about **145 MB a minute, 8.7 GB an hour**. The size written so far is shown beside the file name. There is no size limit; if a write fails (a full disk, a volume that went away) the recording stops, the file is closed with what was written, and the window says why.
- **Export CSV / JSON** write one file each where you choose.

Nothing is written unless one of these is pressed. A `.ts` file plays in VLC and most video players.

Station names come from the broadcast. Control characters and invisible formatting characters are removed before a name is shown or exported, and a name that a spreadsheet would treat as a formula is written to CSV with a leading apostrophe.

---

## Limits

- ATSC 1.0 only. ATSC 3.0 ("NextGen TV") is a different system and is not decoded.
- No picture or sound inside HermitSDR, no programme guide (EIT / ETT are counted, not shown), no captions.
- One RF channel at a time, RF channels 2–36.
- The names of stream types and service types ("AC-3 Audio", "Digital TV") are shown in English in every language, as they are in the exports.
- Not offered in Decode a Recording.

---

## Verification Status

Tests on generated signals cover the channel plan, the randomizer, `RS(207,187)`, the interleaver, the trellis code, the whole error-correction chain, the table parser (including a rejected bad CRC), a generated `10 MS/s` 8-VSB signal decoded end to end, and the single-program filter used by **Watch**.

The contributor, rezolytics, received two Boston stations off the air with an Airspy R2 at `10 MS/s` (RF channel 19 at 503 MHz and RF channel 20 at 509 MHz, virtual channels 27.1–27.4 and 4.1–4.5) and played them in VLC.

Not verified: the maintainers have not tried it on a radio or looked at the window on screen. The Airspy Mini at `6 MS/s` is untested. The changes made at integration (recording errors and size, the VLC lookup, the receiver checks, the translations) were checked by reading and by the unit tests only.
