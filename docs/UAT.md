# 978 MHz UAT Receive (ADS-B, TIS-B, and FIS-B)

HermitSDR includes a receive-only **978 MHz Universal Access Transceiver (UAT)** decoder (`Decode ▸ Aviation & Maritime ▸ UAT (978 MHz)`).

> **Receive only.** HermitSDR never transmits on 978 MHz and sends nothing to external aggregators or weather services.

---

## Sources & Provenance

Implemented cleanly from public ICAO / RTCA / FAA specifications (no GPL decoder source referenced):

- **Physical layer & Reed–Solomon FEC:** ICAO Annex 10 Volume III §12.4 and RTCA DO-282B (`1,041,666.67 bps` CPFSK, `±312.5 kHz` nominal deviation, `h = 0.6`; 36-bit ADS-B sync word `0xEACDDA4E2` and 36-bit bitwise-complement Ground Uplink sync word `0x153225B1D`; `GF(256)` primitive polynomial `0x187`, `firstRoot = 120` with systematic `RS(30,18)`, `RS(48,34)`, and 6×92 column-interleaved `RS(92,72)`).
- **Airborne / TIS-B / ADS-R Message Data Block (MDB):** RTCA DO-282B header (`mdbType`, 3-bit address qualifier, 24-bit address), 13-byte State Vector (23-bit latitude, 24-bit longitude, 12-bit baro/GNSS altitude, NIC, air/ground state, airborne/ground velocity & track, vertical rate), and 12-byte Mode Status (Base-40 emitter category, 8-character callsign or Mode 3/A squawk, emergency status).
- **Ground Uplink & FIS-B:** RTCA DO-282B 8-byte ground station header + Information Frame framing (`frameType == 0` FIS-B APDU) and RTCA DO-267A / FAA GDL-90 Public ICD 6-bit DLAC text encoding (`Product ID 413` for METAR, SPECI, TAF, PIREP, WINDS, AIRMET, SIGMET, and NOTAM, plus APDU product summaries for graphical weather such as NEXRAD, AIRMET, SIGMET, SUA, G-AIRMET, CWA, and TFR).

---

## Receivers & Shared Wideband Tap

UAT signals occupy ~1.3 MHz bandwidth at `978.000 MHz` (`1.0417 Mbps` CPFSK), so decoding requires a raw complex IQ stream of **`>= 2.0 MS/s`**:

- **`rtl_tcp`**: runs raw `2.0 MS/s` while keeping HermitSDR's host chain at its normal panadapter/audio rate.
- **SDRplay (single tuner)**: uses the `3.072 MS/s` raw stream (unavailable while dual-tuner Sub RX or diversity is active).
- **Airspy R2 / Mini**: uses raw native `2.5 / 10.0 MS/s` (R2) or `3.0 / 6.0 MS/s` (Mini) while keeping the decimated host rate unchanged.

`RadioState` shares a single `WidebandRawIQSource` tap across both 1090 MHz ADS-B and 978 MHz UAT when active.

---

## User Interface & Map Integration

- **UAT (978 MHz) window:**
  - `Tune 978 MHz` quick-tune button and off-frequency banner.
  - **Aircraft** tab: source badge (`UAT`, `TIS-B`, `ADS-R`, `SURF`, `BCN`), 24-bit address, callsign / squawk, altitude, V/S, speed, track, NIC, lat/lon, range/bearing from station grid, message count, SNR, and UTC.
  - **FIS-B Weather** tab: searchable list of decoded DLAC text reports (METAR, TAF, PIREP, WINDS, NOTAM, etc.) and graphical product summaries stamped with product ID, ground site ID, and product time.
  - **Messages** tab: Reed–Solomon verified frames with repaired symbol count and raw payload hex.
  - **Export CSV / JSON** for filtered aircraft.
- **Stations Heard map:** UAT targets plot on the ADS-B / Aircraft layer with distinct `UAT` (blue) and `TIS-B` (orange) pins and tracks. Own-ship UAT, TIS-B, ADS-R, and 1090 MHz ADS-B IDs are namespaced separately so tracks never collide.
- **Decode a Recording:** Select `.uat` (`UAT (978 MHz)`) on `>= 1.9 MS/s` IQ recordings centered near `978 MHz`.

---

## Verification Status

Synthetic CPFSK loopback tests verify `RS(30,18)`, `RS(48,34)`, `6×92 RS(92,72)`, State Vector + Mode Status Base-40 parsing, TIS-B track isolation, DLAC METAR/TAF decoding, offline `.hiq` decoding, `AirspyLink` wideband tap routing (`2.5 MS/s` while keeping a `192 kHz` host rate), and multi-rate detection (`2.0`, `2.5`, `3.072`, and `10.0 MS/s` with CFO and fractional arrival offsets). Live hardware streaming on an attached Airspy R2 (`SN:637862DC2E8597D7`) at `978.000 MHz` ran at `2.5 MS/s` (`11.67 M` samples in `4.67 s`, `0` drops) and `10.0 MS/s` (`46.60 M` samples in `4.66 s`, `0` drops); off-air UAT/FIS-B decoding on a live broadcast remains to be verified where 978 MHz L-band coverage is present (neither 978 MHz UAT nor 1090 MHz ADS-B bursts were above noise on the indoor bench antenna during testing).
