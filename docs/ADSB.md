# 1090 MHz Mode S / ADS-B Decoder

HermitSDR includes a receive-only **1090 MHz Mode S / ADS-B** Extended Squitter decoder (`Decode ▸ Aviation & Maritime ▸ ADS-B (1090 MHz)`).

> **Sources & Provenance:**
> - **How it was written:** The decoder (`ADSBProtocol.swift`, `ADSBModem.swift`, `ADSBEngine.swift`, `ADSBView.swift`, the wideband raw-IQ tap, the map layer, offline decode and the tests) was written with AI coding assistants under the direction of the contributor, rezolytics: Google Antigravity / Gemini for the first version, and Cursor for the fixes after the first review. It was written from general knowledge of the public Mode S / Extended Squitter specifications (**ICAO Annex 10 Volume IV** and **RTCA DO-260B / EUROCAE ED-102A**).
> - **No third-party decoder source:** The contributor states that no third-party ADS-B decoder source (`dump1090`, `readsb`, `pyModeS`, `rtl_adsb` and the like) and no GPL `librtlsdr` / `rtl_tcp` source was read, copied or put into prompts. A separate `rtl_tcp` program, built outside this repository, ran the USB dongle during his live test.
> - **Later fixes:** The changes made on this branch after his last commit (the test messages, the position gates, the hover help and smaller items) were made by the integrator's AI agent from the review notes, under the same rule: no third-party decoder source was opened.
> - **Test messages:** The known-answer messages in `Tests/DSPTests/ADSBDecoderTests.swift` are constructed in that file from field values chosen there, with the expected results worked out by hand from the field layout in a comment above each one. They are not taken from a book, a decoder or a recording. The contributor's first version reused four worked examples that also appear in Junzi Sun, *The 1090 Megahertz Riddle: A Guide to Decoding Mode S and ADS-B Signals*, 2nd edition, TU Delft OPEN Publishing, 2021, DOI [10.34641/mg.11](https://doi.org/10.34641/mg.11), <https://mode-s.org/1090mhz/>. That book is licensed CC BY-NC-SA 4.0 (attribution, non-commercial, share-alike), not CC BY 4.0, so those four messages were replaced before merge. The 64-character table in `ADSBProtocol.swift` is the 6-bit character set of the identification message, with `#` standing for unused codes.

> **Verification status:** Pre-review build was **live-verified on hardware (2026-11-27)** at `rtl_tcp://127.0.0.1:1234` on a Realtek RTL2838UHIDIR (`SN: 00000001`, Rafael Micro R820T tuner) — connecting at `1,536,000 Hz` for smooth receive audio and switching the dongle to `2,000,000 Hz` (`2000000.052982 Hz` reported by `rtl_tcp`) when tuned to `1,090,000,000 Hz` with `Decode ADS-B` active, yielding live 1090 MHz decodes. Post-review fixes (`e25b8772` and later commits), SDRplay single-tuner `3.072 MS/s` raw IQ tap, and offline `.hiq` ADS-B decoding are verified on synthetic fixtures and unit tests only.

---

## Architecture & Sample-Rate Tap

1090 ES frames use 2 Mbps Manchester-encoded Pulse Position Modulation (1 µs bit cell with a 0.5 µs pulse), preceded by an 8 µs four-pulse preamble (`0.0, 1.0, 3.5, 4.5 µs`). Reliable demodulation requires at least a **2.0 MS/s** complex envelope around **1090.000 MHz**.

- **RTL-SDR (`rtl_tcp://`):** While `Decode ADS-B` is active, `RTLTCPLink` requests a `2_000_000 Hz` device sample rate and forwards raw converted I/Q blocks to `ADSBEngine` before DC removal and CIC decimation down to the host waterfall/audio rate. **Reduced network rate does not lower that.** With ADS-B on, a 48 kHz host rate stays at 2.0 MS/s on the dongle instead of dropping to 240 kS/s. Disconnecting clears the tap, so the next connection is not left at 2.0 MS/s.
- **SDRplay (single-tuner):** While `Decode ADS-B` is active on a single-tuner session, `SDRplayLink` runs the hardware ADC/front-end at `3_072_000 Hz`, taps raw I/Q blocks into `ADSBEngine`, and decimates in host DSP down to the selected panadapter/audio rate. `ADSBDetector` resamples ≥ 2.0 MS/s envelopes down to its 2.0 MS/s slicer timeline.
- **Airspy R2 / Mini:** `AirspyLink` always runs `AirspyOneIQConverter` at `2.5` or `10.0 MS/s` (R2) and `3.0` or `6.0 MS/s` (Mini) — already `≥ 2.0 MS/s` — so toggling `Decode ADS-B` taps the raw converted I/Q directly into `ADSBEngine` with no sample-rate switch or stream restart. (Airspy HF+ / Discovery maxes out at `768 kS/s` and reports `supportsWidebandRawIQ == false`.) Airspy ADS-B tap behavior is currently verified on synthetic Mode S fixtures only.
- **Panadapter and audio invariance:** Changing the ADS-B toggle leaves your host waterfall/audio sample rate unchanged, and no real-time audio/DSP thread ever waits on `ADSBEngine` (`0.5 s` bounded chunk queue with drop counter).

---

## Decoded Frames & Fields

- **CRC-24:** Generator polynomial `0xFFF409` plus single-bit error correction on 112-bit DF17 / DF18 frames via syndrome lookup.
- **DF11 (All-Call Reply):** 24-bit ICAO address discovery and capability bits.
- **DF17 / DF18 (Extended Squitter):**
  - **TC 1–4:** Aircraft callsign and emitter category.
  - **TC 5–8:** Surface position (CPR even/odd), ground speed, and track.
  - **TC 9–18:** Airborne position with Compact Position Reporting (CPR) and barometric altitude (Q-bit 25 ft increments or Gillham Mode C decoding).
  - **TC 19:** Subtypes 1–2 are ground speed and track. Subtypes 3–4 are airspeed and heading; they are not stored as a ground speed or a track. Vertical rate is in fpm.
  - **TC 20–22:** Airborne position with GNSS height. The 12-bit field uses the same Q-bit 25 ft encoding as barometric altitude.
  - **DF5 / DF21 squawk:** 13 bits, MSB first, `C1 A1 C2 A2 C4 A4 X B1 D1 B2 D2 B4 D4`. `0x0AAA` is 7700.
  - **Emitter category:** `(3,3)` is Parachutist. `(3,4)` is Ultralight.
- **CPR:** The first position comes only from an even frame and an odd frame within 10 s (global, airborne). A later single frame may resolve locally against that aircraft's own last fix, but only while that fix is less than 300 s old. After that the decoder waits for a new even/odd pair. One frame plus the station grid is not a position. Surface global CPR is not implemented, so a surface track does not get a first fix from CPR. A southern surface reference folds latitude by 90° only when the folded value is closer to the reference. A fix more than 500 km from the station grid, or one that implies more than 1,200 kt since the previous fix (with 2 s of allowance on the interval), is dropped. When a position from a pair contradicts the stored fix it is held back, and if the next pair agrees with it the stored fix is replaced and the trail restarts there, so one bad fix cannot lock out the right ones.
- **Frame times:** Each frame is timed from its place in the sample stream, not from the moment the decoder got round to it, so frames decoded in one batch keep their real spacing.
- **DF4 / DF5 / DF20 / DF21** are accepted only when that ICAO was heard on an unrepaired DF11 or DF17 in the last 60 seconds. A single-bit repair does not create a new aircraft.

---

## UI, Map, Offline Decode & Export

- **ADS-B (1090 MHz) window:** Displays tuned frequency status (with a one-click `Tune 1090 MHz` helper if off frequency), live frame/preamble/CRC/drop statistics, an **Aircraft** table (`ICAO`, `Callsign`, `Alt (ft)`, `Spd (kt)`, `Hdg`, `V/S`, `Dist / Brg`, `Lat / Lon`, `Msgs`, `SNR`, `Age`), and a **Messages** tab showing raw hex frames and parsed summaries. Exports aircraft tables as **CSV** and **JSON**. `Network Output…` serves the accepted frames to a map program (see **Network output** below).
- **Stations Heard map:** Adds a toggleable **ADS-B** layer (`teal` oriented aircraft symbols with short flight trails and altitude labels).
- **Decode a Recording:** Select `.adsb` (`ADS-B (1090 MHz)`) on IQ recordings captured at ≥ 1.9 MS/s sample rate.

---

## Network output (Beast / AVR / SBS) for map programs

`Network Output…` in the ADS-B window switches on a TCP server that map programs connect to: tar1090 / readsb, Virtual Radar Server and others that read a Beast, AVR or SBS (BaseStation) feed. It is **off by default**, and while it is off no port is open. The same popover has **client mode**, also off by default, for a program that waits for a receiver to connect to it (see **Client mode** below).

| Setting | Default | What it does |
|---|---|---|
| Serve frames to map programs | Off | Opens the server. Remembered across launches. |
| Format | Beast | **Beast**: binary, with a timestamp and a signal level on each frame. **AVR**: one text line per frame, `*` + the frame in hex + `;`, no timestamp or level. **SBS**: the BaseStation text format, one comma-separated line per message with what HermitSDR decoded from it (see **SBS lines** below). One format at a time. |
| Port | 30005 | TCP port listened on, 1024–65535. Map programs usually expect Beast on 30005, AVR on 30002 and SBS on 30003. Choosing another format moves the port to that format's usual number if it was still on the old format's usual number; a port you typed yourself is left alone. |
| Allow LAN | Off | Off: the server listens on `127.0.0.1` only. On: it listens on every interface and accepts callers from loopback, private (`10/8`, `172.16/12`, `192.168/16`, IPv6 unique local) and link-local addresses; any other caller is closed at once and counted as refused. |

Typical set-up on the same Mac: readsb with `--net-connector 127.0.0.1,30005,beast_in`; Virtual Radar Server with a network receiver at `127.0.0.1`, port `30005`, format "AVR or Beast Raw Feed", or with the SBS format a receiver of type "BaseStation" at port `30003`.

| Client mode setting | Default | What it does |
|---|---|---|
| Connect to a program that listens for Beast frames | Off | HermitSDR connects out to the address and port below and sends every accepted frame there. Always Beast, whatever the server's format. Works with the server switch on or off. |
| Address | empty | The IP address of the computer the other program runs on: `127.0.0.1` (or `localhost`) for this Mac, or an address on your own network. Press Return to apply. |
| Port | 30004 | The TCP port the other program listens on for Beast input, 1024–65535. |

**What is sent.** Every frame the decoder accepted, in the order heard: DF11, DF17 and DF18 whose 24-bit check is zero, and DF4 / DF5 / DF20 / DF21 replies whose check matches an address heard in the last 60 seconds. A DF17 / DF18 frame accepted after a single-bit repair is sent in its repaired form (the map program cannot tell it was repaired). A frame that failed its check is never sent: the output re-runs the check on each frame's bytes before encoding it. Frames from `Decode a Recording` are not sent; only the live decoder feeds the server. The aircraft table, the positions and the map are not sent either: the map program decodes the frames itself.

**Beast frame layout.** `0x1A`, a type byte (`'2'` = 56-bit Mode S, `'3'` = 112-bit Mode S), a 6-byte big-endian timestamp, a 1-byte signal level, then the 7 or 14 message bytes. Every `0x1A` in the timestamp, the level or the message is sent twice. Mode A/C (`'1'`) and status (`'4'`) frames are not produced.

**Timestamp: not a real 12 MHz clock.** The six bytes count in 1/12,000,000 s units from zero at the first frame after the server starts. The count is worked out from the frame's place in the sample stream: frames in a continuous run of samples keep their true spacing to about one sample (0.5 µs at 2 MS/s), but the stream is anchored to this Mac's clock when a block of samples arrives, and after a gap in the samples it is anchored again. It never runs backwards. It is not locked to GPS or to the receiver's own oscillator count, so **it is not suitable for multilateration (MLAT)**, and HermitSDR does not take part in MLAT.

**Signal level: relative, not calibrated.** The byte is the mean amplitude of the frame's pulses as a linear fraction of the full scale of the samples HermitSDR received, 255 = full scale (an rtl_tcp dongle's 8-bit samples are scaled so that codes 0 and 255 are full scale; the same has not been confirmed for SDRplay and Airspy). It is not dBm. Map programs commonly show it as "RSSI" in dBFS.

**Slow or stalled programs.** Each connected program has its own backlog of at most 2,048 frames. A program that does not read fast enough misses the frames that do not fit, and they are counted as **missed** in the window; it is not disconnected, and it never holds up the decoder, the aircraft table or the other programs. At most 8 programs can be connected; a ninth is refused. Whatever a program sends is read and discarded.

**Counters.** With the output on, the ADS-B window's status line shows the format and port, the number of programs connected, frames **sent** (to at least one program) and frames **missed** (counted once for each program that missed one).

**SBS lines.** With the SBS format each accepted message becomes one line of 22 comma-separated fields ending in CR LF, in the layout BaseStation served on port 30003:

`MSG,<type>,<session>,<aircraft>,<hex>,<flight>,<date>,<time>,<date>,<time>,<callsign>,<altitude>,<ground speed>,<track>,<latitude>,<longitude>,<vertical rate>,<squawk>,<alert>,<emergency>,<SPI>,<on ground>`

| Line | From | Fields filled after the first ten |
|---|---|---|
| `MSG,1` | DF17 / DF18 identification | Callsign |
| `MSG,2` | DF17 / DF18 surface position | Altitude `0`, ground speed, track, latitude and longitude when resolved, on ground `-1` |
| `MSG,3` | DF17 / DF18 airborne position | Pressure altitude, latitude and longitude when resolved, alert, emergency and SPI from the message's surveillance status, on ground `0` |
| `MSG,4` | DF17 / DF18 velocity | Ground speed, track, vertical rate |
| `MSG,5` | DF4 / DF20 altitude reply | Altitude; alert, SPI and on ground from the reply's flight status |
| `MSG,6` | DF5 / DF21 identity reply | Squawk; alert, SPI and on ground from the flight status; emergency `-1` for 7500, 7600 and 7700 |
| `MSG,8` | DF11 all-call reply | On ground from the capability field (`-1` on the ground, `0` airborne, empty when the reply does not say) |

A flag is `-1` for true, `0` for false and empty when the message does not carry it. Ground speed and track have one decimal, latitude and longitude five. An example: `MSG,3,1,4219421,40621D,4219421,2026/12/25,14:53:51.594,2026/12/25,14:53:51.594,,38000,,,52.25720,3.91937,,,0,0,0,0`.

What to know about these lines:

- **Each line holds only what its own message carried**, plus the position. Latitude and longitude come from the same solver as the aircraft table: the first position needs an even and an odd message within 10 seconds, later ones resolve against that aircraft's last fix. A position message that gave no fix is still sent, with its altitude and empty latitude and longitude. The SBS output keeps its own copy of this state from the moment the server starts, so it can lag the aircraft table by one message pair after you switch it on.
- **Record numbers.** BaseStation's session, aircraft and flight numbers were record numbers in its own database, which HermitSDR does not have. The session is always `1`; the aircraft and flight numbers are the aircraft's 24-bit address written in decimal, so they are stable for an aircraft and different between aircraft.
- **Times are UTC**, and the "generated" and "logged" pairs are both the frame's time (see the timestamp note below: it follows this Mac's clock).
- **Not produced:** `MSG,7` (DF16 air-to-air, which HermitSDR does not decode); the `SEL`, `ID`, `AIR`, `STA` and `CLK` lines, which reported BaseStation's own user interface and database events; an altitude on `MSG,6` (an identity reply carries none, and nothing is filled in from an earlier message); an altitude on `MSG,3` when the message carried a GNSS height instead of a pressure altitude.
- The format description does not state the line ending or the time zone. CR LF and UTC are this build's choices. If a program you use needs something else, please report it.

**Client mode.** Some programs do not connect to a receiver; they open a port and wait for receivers to connect to them (readsb with a Beast input port, `--net-bi-port 30004`, is the usual case). Turn on **Connect to a program that listens for Beast frames**, type the address and port, and HermitSDR connects and sends the same accepted frames as the server does, in Beast format. Rules:

- **Only this Mac or your own network.** The address must be typed as an IP address that is loopback (`127.x`, `::1`, or the word `localhost`), private (`10/8`, `172.16/12`, `192.168/16`, IPv6 unique local) or link-local. A host name is not accepted, because a name can lead to any address; a public address is refused. Refused addresses are never connected to, and the status line says why. This is what keeps client mode from being used as a feed to an outside tracking service.
- **One destination.** One address and port at a time.
- **Reconnects by itself.** When nothing is listening there yet, or the connection is lost, HermitSDR tries again after 2 seconds, then 4, 8, 16 and every 30 seconds, and the status line shows the reason for the last failure. Frames heard while there is no connection are not kept and not counted.
- **Slow listener.** The same bounded backlog as the server (2,048 frames); frames that do not fit are counted as missed. The listener is not disconnected and the decoder never waits.
- Whatever the other program sends back is read and discarded.
- The status line in the popover shows the address and port, and frames sent and missed.

**Not included.** No AVR lines with timestamps (`@…;`), no SBS client mode, no second client-mode destination, no MLAT, and **no feed to any outside service** (FlightAware, ADS-B Exchange, adsb.fi and the like): client mode accepts only loopback and private addresses. Whether opt-in feeds to community services fit this project is an owner decision recorded on issue 733; nothing in this build uploads.

**Sources.** The SBS line layout comes from the public description "SBS-1 BaseStation Tutorial 4.2: Socket Data and BST files" (<http://woodair.net/sbs/article/barebones42_socket_data.htm>: the 22 fields, the eight `MSG` types and the Mode S formats they come from, which fields each type fills, the example lines, and `-1` / `0` / empty flags); the meaning of the flight status, surveillance status and capability fields used for the flags is from *The 1090 Megahertz Riddle* (<https://mode-s.org/1090mhz/>). The Beast input port number comes from readsb's own option list (`--net-bi-port`, `--net-connector … beast_in`). The Beast and AVR frame layouts come from public descriptions only: the Mode-S Beast "Data Output Formats" page of the maker's wiki (<https://wiki.jetvision.de/wiki/Mode-S_Beast:Data_Output_Formats>: escape byte, types, field order, `0x1A` doubling, the AVR `*…;` form) and the protocol note <https://github.com/firestuff/adsb-tools/blob/master/protocols/beast.md> (big-endian timestamp, 12 MHz count, port 30005, level as a fraction of 255). No dump1090, readsb or other decoder or feeder source was read. Two points are conventions rather than specification and are assumptions here: the level byte as linear amplitude of full scale, and a single line feed after each AVR line.

**Verification.** Package tests check the exact bytes (including `0x1A` doubling in the timestamp, the level and the message), a client over loopback, a stalled client, the refusal of failed frames and the caller rule; for SBS, the published example lines from field 11 on, whole lines for textbook messages through the decoder, and the lines over loopback; for client mode, the address rule, a refused address, the Beast bytes arriving at a listening socket, reconnection after the listener closes, retrying while nothing listens, and a stalled listener. **Not yet checked with a real map program (tar1090 / readsb, Virtual Radar Server), on the LAN, or on the air.**

---

## Receive only

HermitSDR never transmits on 1090 MHz. The preamble detector, the pulse-position slicer, the CRC-24 and single-bit repair, and the CPR position solver are Swift in this repository. No third-party ADS-B library is linked (see **Sources & Provenance** above).
