# Changelog

All notable changes to HermitSDR (named SquareDeck before 7.10 —
historical entries below keep the old name). From `2026.0727_001` onward
versions are `YYYY.MMDD_XXX` — release date plus a build number that starts
at `001` each day and increments. Earlier releases used `X.YZ` (`Y` =
feature, `Z` = bugfix, `X` = major milestone; `2.00` was transmit). Every
batch of improvements ships as a new version.

## [2026.1201_001] — 2026-12-01

Five new receive-only decoders, all contributed by rezolytics: pagers
(POCSAG and FLEX), VDL Mode 2 aircraft data link, weather-balloon
radiosondes, 978 MHz UAT aircraft and weather, and 433 / 915 MHz ISM
sensors. They need a radio that tunes VHF or UHF, such as an Airspy,
RTL-SDR or SDRplay. Paging, VDL Mode 2 and the Graw DFM radiosonde were
decoded from live signals; the Vaisala RS41 radiosonde, UAT and the ISM
sensor formats have so far been checked only against generated signals
and recordings. Most of the text in the new windows is translated into
Japanese, German and Spanish. Nothing changes what is transmitted.

### Added

- **POCSAG and FLEX paging** (#566, [docs](docs/POCSAG.md)): Decode › Text & Messaging › Paging reads the pager channel at the centre of the span. POCSAG at 512, 1200 and 2400 bit/s and FLEX at 1600, 3200 and 6400 bit/s (2- and 4-level, every phase) are looked for at the same time. FLEX pages show the capcode (short and long addresses) with text, numeric, binary and tone messages; long messages are joined across frames and group calls are followed. POCSAG pages show the address and text, digits or, for a message that is neither, its codewords in hex. Decoded from off-air recordings made with an Airspy R2 on 152.600, 157.740, 929.6125, 929.9375 and 930.675 MHz. Pages stay in the window: they are not saved, published or uploaded. Needs a radio that tunes above 148 MHz. Receive only.
- **VDL Mode 2** (#563, [docs](docs/VDL2.md)): Decode › Text & Messaging › VDL Mode 2. D8PSK receive from ICAO Annex 10 on the tuned carrier: a channel filter, per-burst carrier and symbol-timing recovery from the unique word, the (25,20) header code, the scrambler, RS(255,249) with the octet interleaver, HDLC zero-bit removal and the AVLC frame check. Each checked frame is listed with its sender and receiver addresses, level, carrier offset and what it carries, in words; select a row to see every field and the octets. ACARS over AVLC goes to Aircraft Messages as a third link, VDL2, with the aircraft's 24-bit address and the ground station: multi-block messages are joined, retransmitted frames are dropped, and each message is published on MQTT as `decode/vdl2_acars`. XID frames are named (GSIF, handoff, link establishment, …) and their public and VDL parameters are decoded: airports, positions, timers, frame sizes, AVLC options, frequencies, ground stations, ATN router addresses. ISO 8208 packets are decoded from the public texts: packet type and channel, call addresses and facilities, the ATN mobile SNDCF call data, and uncompressed ES-IS, CLNP and transport headers; compressed ATN data is named as such and not decoded. The window also counts bursts heard and frames dropped for a failed check. Heard live on an Airspy R2 on 136.975 MHz in Boston on 30 November 2026: 74 checked frames from 120 bursts in two minutes. The first version decoded nothing off the air: it did not correct the carrier offset of each burst (up to 620 Hz here), and its bit order, scrambler, header length and length rule matched only its own test signal. A recorded burst is now a test fixture. In the same recording 24 ACARS messages reach the log and 2 retransmissions are dropped. Live on the same radio and channel, three five-minute listens gave 22, 31 and 36 messages: two joined from two blocks (one of 1,894 characters), the last seven blocks of a longer one (logged as partial, its start was missed) and 17 retransmissions dropped; one of the two-block messages is a test fixture. A label H1 message repeats its four-character origin marker (`#DFB`, `#T8B`) at the start of every block, heard in the middle of a number; a joined message, on any link, now keeps the marker once. No ISO 8208 packet has been heard (aircraft here use ACARS over AVLC), so the ATN decoding is tested with packets built from the specifications.
- **Radiosondes** (#565, [docs](docs/Radiosonde.md)): Decode › Radiosondes finds weather-balloon sondes in whatever part of 400–406 MHz the sampled span covers and reads up to six at once. Vaisala RS41 (4800 bit/s GFSK): frame number, serial, battery, model and frequency from the rolling configuration, satellite time, position and velocity; every block is checked by its CRC-16 and a block that fails is left out. Graw DFM-06 / 09 / 17 (2500 Bd Manchester, (8,4) Hamming code, both polarities, each tone through its own filter so that a signal level with the noise is still read): position, altitude, speed, direction, climb rate, satellites, the sonde clock and, as the DFM-17 sends it, the serial number; a DFM frame has no check sum, so a fix is listed only when it agrees with the one before it. The window lists each sonde with its last position, altitude, climb rate and drift, marks one that is falling, and exports CSV; sondes with a position are drawn with their track on Stations Heard; the session shows in Decoder Activity, and Decode a Recording reads sondes from an IQ recording of the band. Temperature, humidity and pressure are not decoded, RS41 frames are not repaired with their Reed–Solomon parity, an enciphered RS41-SGM is listed without a position, and the LMS6 is not supported (no description of its frame was found that does not come from a GPL decoder). A DFM-17 was decoded off the air on 2026-11-30 with an Airspy R2, and its position, altitude, climb rate, speed, direction, clock, satellite count and serial number agree with SondeHub's record of the same sonde from other stations; the RS41 has been checked on generated signals and a public recording only, and no other DFM model has been heard. Receive only.
- **978 MHz UAT receive decoder (ADS-B, TIS-B, and FIS-B)** (#564). Decodes 1.0417 Mbps CPFSK frames (`RS(30,18)` Basic ADS-B, `RS(48,34)` Long ADS-B, and 6×92 column-interleaved `RS(92,72)` Ground Uplink) over the shared `>= 2.0 MS/s` `WidebandRawIQSource` tap (Airspy R2 / Mini, `rtl_tcp`, single-tuner SDRplay) without changing host panadapter/audio rates. Parses DO-282B State Vector + Base-40 Mode Status (keeping TIS-B/ADS-R tracks distinct from own-ship UAT and 1090 MHz ADS-B) and Ground Uplink FIS-B APDUs (including 6-bit DLAC text METAR / SPECI / TAF / PIREP / WINDS / NOTAM reports and graphical product summaries). Adds `Decode ▸ Text & Messaging ▸ UAT (978 MHz)`, UAT/TIS-B Stations Heard map markers/trails, and `.uat` offline recording decode. Receive only. See [docs/UAT.md](docs/UAT.md). No 978 MHz signal was in range during testing, so this decoder has not yet read a real broadcast. Decode a Recording needs a file of 2.0 MS/s or more centred on 978 MHz.
- **ISM 433.92 and 915 MHz OOK/FSK sensor receive** (#568). Receive-only OOK envelope and 2-FSK burst demodulator fed from the sampled IQ span (`>= 48 kHz`), with an energy-gated whole-span multi-channel skimmer (up to 9 overlapping `160 kHz` slices + `15 ms` circular pre-roll ring buffer for spans `> 420 kHz`) and decoders for **AcuRite 592TXR**, **AcuRite 5-in-1 / Iris (`0x31` & `0x38`)**, **Oregon Scientific v2.1** (`THGR122N` / `WGR800` / `PCR800`), **La Crosse `TX141TH-Bv2`**, **Fine Offset `WH31` / `WH1080` / `WH65` (`0x24`)** (`433.92 MHz` OOK and `915 MHz` 2-FSK), **Itron ERT SCM & SCM+ (`0x16A3`)** utility meters (`902–928 MHz`), and public CRC-8 (`0x07`) **TPMS** broadcasts. Adds `Decode ▸ ISM Sensors` with quick-tune presets (`433.92`, `915.00`, `912.60`, `315.00 MHz`), active slice readout, a latest-reading-only Sensors view, an encoding-hint **Burst Log** (`OOK · PWM`, `OOK · Manchester`, `OOK · PPM`, `OOK · Pulsed`, `2-FSK · NRZ`) for unknown OOK/2-FSK transmissions, CSV export (including `encoding`), and **Decode a Recording** support (`.ism`). No vehicle history, no map plotting, no MQTT forwarding, no decryption, and no transmit; live wideband Airspy R2 streaming (`1.536 MS/s`, 9 slices across `433.92 MHz` and `912–918 MHz`, `0` dropped USB transfers across `> 150M` samples) verified clean burst detection and off-air Unknown `OOK · PPM` (~`670 bps` at `433.938 MHz`) / `915 MHz` Burst Log capture, while supported sensor protocols are verified on synthetic IQ and `.hiq` fixtures only (no known supported sensor broadcast heard during short live captures). See [docs/ISM.md](docs/ISM.md). No vendor specification is cited for these sensor formats, and no supported sensor has yet been decoded off the air: the decoders are checked against generated signals only. Utility-meter and tyre-pressure bursts are logged without their contents, and the decoder status line names the protocol and counts only.

### Fixed

- The header settings smoke stubs the UAT station-grid push the same way it already stubs the ADS-B helper, so that check compiles again (#564).
- Aircraft Messages: a label H1 message joined from several blocks keeps its four-character origin marker once (#563). The empty window now also points to VDL Mode 2.

## [2026.1130_003] — 2026-11-30

Four receive fixes lead this release: audio that went dead after a corrupt
block of samples, loud clicks on weak AM stereo stations, random characters
in the PSK browser after an over, and an ANAN that could stay "in use"
after Disconnect. Also new: a DX Spot History window, more ways to reach
recent controls from Stream Deck, MIDI and the Control API, sheets and
popovers that scroll, and more translated windows with correct plurals.
The AM stereo change has not yet been judged by ear. Nothing changes what
is transmitted.

### Added

- **DX Spot History window** (#573). Log ▸ DX & Activations ▸ DX Spot History lists every DX cluster spot received since the app was started, not only the 300 newest that the DX Cluster window keeps for 15 minutes. Search by call (anywhere in the call or as a prefix, and optionally the spotter too), filter by time, band and mode, sort by any column, and double-click a row to tune VFO A to it. Export CSV… saves every matching spot with the time in UTC and the frequency in kHz; text from the network that a spreadsheet would run as a formula is written with a leading apostrophe. The history is kept in memory for the session only (up to 50,000 spots, oldest dropped, nothing written to disk) and Clear History… empties it. Not yet looked at on screen. See [docs/DXSpotHistory.md](docs/DXSpotHistory.md).
- MIDI controller: an endless-encoder row has a divisor, **÷ 1** to **÷ 16**,
  so a high-resolution wheel that sends several messages per click moves one
  step per click. Wheel acceleration is measured on the steps that result.
  ÷ 1, the default, is the behaviour you had. Not tried on a controller (#540).
- MIDI controller: an unassigned row can be marked **Ignore**. The control
  then does nothing and Learn passes over it, so a jog wheel's touch sensor
  is no longer captured in place of the wheel (#540).
- Kenwood CAT: each of the three transports (TCP, the serial port for apps,
  a serial device) has a **Report frequency changes unasked** switch for an
  amplifier, band decoder or logger that never sends `AI`. With it on the
  client is sent `FA` / `FB` when a VFO moves, at most four times a second.
  A client that sends `AI` itself, `AI0` included, keeps its own choice. Off
  by default; who may connect and what a client may set are unchanged (#540).
- The three receive DSP controls added in 2026.1130_002 can be read and set from outside the main window (#573). Control API revision 8: `setDSPOptions` with any of `nbLagUs` (0…500), `anfSpeed` (`slow` `normal` `fast`) and `agcOffGainDb` (0…80), and state keys of the same names. Ask The Crab: `rx.nbLagUs`, `rx.autoNotchSpeed` and `rx.agcOffGainDb`. The Crab entries were compiled, not tried in the app.
- "VFO B up / down ten steps" is now a Stream Deck key, a MIDI action and a tuning-device button action as well as a key-map action, and the Control API has `stepVFOB` (`steps` −1000…1000) (#573). Every one of them moves VFO B the way the key does: the dial lock, tuning limits and VFO link apply, and VFO B does not move while the transmitter is keyed.

### Changed

- **Japanese, German and Spanish: more of the windows** (#557). Now
  translated: the TX Meters legends and its two coaching lines; the App
  Audio route tiles and status in TX Controls; the map tooltips of the
  Heard map and AIS; the RF Vision and OmniSkimmer status lines; DX cluster
  spot tooltips; the Received Images details; the Cabrillo header fields;
  the spectrum measurement names; the FT8 filter chips; the seek-button
  help; and about fifty status sentences that carry a file name, a count or
  a callsign. Front-panel legends (ALC, COMP, SWR, RF Pwr) stay as they
  are. None of this has been checked on screen yet, and German and Spanish
  wording in the narrow meter rows and route tiles may be truncated.
- **Counts read correctly in every language** (#557). "1 client", "3
  clients" and their Japanese, German and Spanish forms now come from the
  language's own plural rules, in about fifty places (KISS and TCI client
  counts, Received Images, Duwalami, the Band DVR, the schedules, Heard By).
  English shows the same text as before, except that a count of 1,000 or
  more in a tooltip or status line is now written "1,234".
- **Sheets and popovers that scroll when they are taller than the screen
  (#549).** Twenty-three sheets (among them the pad editor, the net and
  scheduled-recording editors, the radio network configuration sheets, the
  Cabrillo export, the logbook's World, Awards, Statistics and Confirmations
  sheets and the transmit latency comparisons) and the Bookmarks popover keep
  their size while they fit and scroll once the screen is too short for them.
  The Duwalami key manager scrolls inside its fixed panel. Not seen on screen.
- **Sixteen more windows scroll sideways (#549)** when a row of controls is
  wider than the window, instead of being cut off on both sides: Bookmark
  Scanner, Search Scan, TH-D75 Packet, Uniden SDS100, iPhone Location,
  Waterfall Display, Receive Presets, Shared Program, Input Mixer, MAGNET,
  PA Linearity, Hi-Fi SSB Profile Laboratory, Multimeter, Space Weather, OC
  Outputs and Serial Lines. Six of them were rendered before and after and
  are unchanged, pixel for pixel, at their normal widths.
- TX Meters: the colour of the coaching lines no longer depends on their
  wording. Meter values, thresholds and what is transmitted are unchanged
  (#557).

### Fixed

- **Receive audio no longer goes dead after a corrupt block of samples**
  (#573). One block of I/Q containing a not-a-number or infinite sample left
  AM, synchronous AM (every C-QUAM and sideband choice), FM, narrow FM and
  broadcast FM silent, with the S-meter stuck at the bottom in SAM, until
  the next mode change or retune; in SSB, CW and DSB the bad block itself
  reached the speaker and the decoders. Such a block is now heard as a
  short dropout and reception carries on. Ordinary signals are processed
  exactly as before.
- **C-QUAM AM stereo: no more loud clicks on the L and R picks of a weak
  station** (#573). On a station only 5 to 10 dB above the noise the Left
  and Right picks produced occasional clicks 10 to 30 times the carrier
  (5 to 12 times the loudest peak of the Mono pick). The decoded difference
  channel is now held to what a C-QUAM station can transmit, which brings
  those peaks to within a third of Mono's. Stations with a good signal decode
  the same as before, and the STEREO lamp behaves the same. Measured, not
  yet judged by ear.
- **PSK signal browser: no random characters after an over** (#573). A
  line used to gain two or three random characters in the second after a
  station stopped sending. Characters decoded while the signal has plainly
  gone are now thrown away, and the last real characters of the over are
  kept. On a station that fades, text decoded in the fade can appear a
  moment late, when the signal comes back, rather than at once. PSK31,
  PSK63 and PSK125; tested on generated signals, not yet seen on the air.
  The single PSK decoder window is unchanged.
- **ANAN / Protocol 2: Disconnect or a stream stop pressed while the radio
  had just gone silent could be undone.** The stream watchdog queued its
  restart behind the stop, so the restart ran afterwards and told the radio
  to run again about 200 ms later; the radio then stayed "in use". The
  restart now happens inside the watchdog's own turn, before any stop that
  arrives meanwhile. The packets sent are unchanged (#573).

## [2026.1130_002] — 2026-11-30

A second release today, working down the issue list: more of the Japanese,
German and Spanish interface including the transmit settings, three new
receive DSP controls, more DX cluster and peak-label options, recurring
events in the Contest Calendar, and twenty-one more windows that scroll
when their content does not fit. The new DSP controls default to the
behaviour you already have and have not yet been judged by ear. Nothing
changes what is transmitted.

### Added

- Ask The Crab can read and set the three broadcast-FM speaker choices:
  stereo at the speakers, 15 kHz audio, and 75 / 50 µs de-emphasis
  (`rx.wfmStereoSpeakers`, `rx.wfmFullBandwidth`, `rx.wfmDeemphasis`) (#453).
- External transceiver follow, Icom CI-V: older rigs that send the frequency
  in four bytes instead of five (the IC-735) are now followed, and are tuned
  with four-byte frames once the rig has shown that it uses them. Not tried
  on a rig (#453).
- **Contest call history: one file serves CQ WW SSB and CQ WW CW** (#448). A contest without a call-history file of its own now uses the file loaded for a contest that receives the same exchange, so the zone file you loaded for CQ WW SSB pre-fills CQ WW CW as well (and the other way round). The Call history menu shows it as "shared from …"; load a file in that contest to give it its own. Field Day, with a different exchange, never borrows a zone file.
- **MQTT publishing: Super Skimmer monitors and the ALE Skimmer are published** (#448). FT8 decodes from the Super Skimmer's other-band monitors go to `decode/ft8` marked `extra.source` = `super_skimmer` with the monitor's band, and the ALE Skimmer's address groups go to `decode/ale` marked `extra.source` = `ale_skimmer`. Live reception only, under the same rate cap as the other decodes. Tested against the built-in broker simulator's payload checks only; not run in the app against a broker.
- **Contest Calendar reads recurring events** (#444, [docs](docs/ContestCalendar.md)): an iCalendar event with a repeat rule used to be skipped. Daily, weekly, monthly and yearly rules are now expanded (interval, count or end date, weekdays including "last Saturday of October", days of the month, excluded dates), from two days back to 400 days ahead, one entry per occurrence. An event given in a named time zone keeps its local time across a clock change. Rules with parts the reader does not handle are still skipped and counted, never approximated.
- **Band plan spot ticks tune on click** (#444): a tick whose label was dropped for crowding (JS8 and FT4 beside FT8 at wide spans, for example) now tunes when clicked, like a labelled one, and VoiceOver offers it as a button.
- **More DX cluster filters** (#539): the DX Clusters window (Log menu) has a second filter row. Choose one kind of mode (CW, Phone or Digital), spotters on one continent, spots from the last 5, 15, 30 or 60 minutes, and type DX-call prefixes to show only or to hide (for example `JA, VK9`). Like the band and "Humans only" filters they apply to the list, the waterfall labels and the ticker, start switched off, and are not kept between launches. The mode comes from the spot's comment; a spot without a mode word counts as digital on an FT8 or FT4 channel, as CW in the CW part of the band and as phone elsewhere. With a continent chosen, spotters the country file cannot place are hidden.
- **Peak label spacing and sensitivity** (#539): the Peaks menu in the status bar gains **Spacing** (Tight, Normal, Wide) and **Above the noise by** (6, 10, 15, 20 or 30 dB). Normal and 10 dB are the values the labels always used, so nothing changes until you pick another.
- **Keys that move VFO B by ten steps** (#539): two new actions in the keyboard shortcuts window, "VFO B up 10 steps" and "VFO B down 10 steps", move VFO B by ten of the current tuning steps while you stay on VFO A, for setting a split offset. They have no key until you assign one, obey the dial lock and VFO link like every other VFO B change, and do nothing while the transmitter is keyed.
- **Noise blanker lag time.** A new "NB lag" slider (DSP popover, under
  NB level) keeps blanking for up to 500 µs after each impulse, to
  cover the ringing a click leaves behind in the radio's filters. At 0, the
  default, the blanker behaves exactly as before. Works with NB and NB2 and
  adds no delay (#538).
- **Auto-notch speed.** The auto-notch can now be set to Slow, Normal or
  Fast. Normal is the behaviour it always had; Fast catches a new carrier in
  about 10 ms instead of 25 and follows one that drifts, Slow is gentler on
  voices (#538).
- **Gain for AGC Off.** With AGC Off the receiver used a fixed gain of
  49.5 dB. An "Off gain" slider (0 to 80 dB) now sets it, for matching the
  level a digital-mode program wants. The default is unchanged (#538).

### Changed

- **Japanese, German and Spanish** (#557): about 1,100 more strings are translated in each language. The transmit settings now show their choices in the chosen language: audio source, keyer mode, equalizer kind and band type, voice effect, roger beep and rack units, in the console's TX settings, TX Controls and the TX Audio Chain window, whose tile names, readouts and stage panels are translated too. The help that appears when the pointer rests on one choice of a segmented control or an open menu is translated in about fifty places, among them AGC speed, receive mode, antenna, waterfall view, peak decay, logbook confirmation and MIDI encoding. So are the section headings of Settings and the tool windows, the choice names on the Airspy, RTL-TCP, SDRplay, band plan and Clips rows, and about 390 longer notes, hints and status sentences that windows showed in English. Only labels, help and spoken names change; no setting, range, default or anything that is transmitted does. The new wording was produced by machine against the ham-radio glossary and has not been checked on screen or read by an operator who speaks the language. Still in English: status and error lines built outside the windows, text built from live data, the TX Meters legends and coaching line, and the items listed in `docs/Localization.md`.
- **TX Audio Chain roger beep tile** (#557): the tile shows the beep by the name the menu uses ("Wolf Whistle") instead of its internal identifier ("wolfWhistle").
- Twenty-one more windows scroll when their content does not fit, among
  them AIS Vessels, Stations Heard, QSO Log, Contest Logger, SignalFind,
  Media Deck, Net Scheduler, the schedule and station lists, Sub Receiver,
  Independent Receiver, Native Transmit, Features and the Operator Manual.
  Each can now be narrowed to its stated minimum size at any text size or
  language and shows scroll bars instead of cutting controls off. Auto-Clips
  and the Club Field Day Scoreboard scroll when they are taller than the
  screen. Nothing moves while the content fits (#549).
- Build tooling: `tools/version.sh` gives the same answer under zsh, bash
  and sh (#453).

### Fixed

- Control API: the state a command produced now follows its acknowledgement
  as soon as the server is free. When a command landed while a routine state
  update was still being sent, the fresh state used to wait for the next
  ten-per-second update, so a client that asked for the state straight after
  a command could be handed the old one (#453).
- **Spectrum to logger follows a transverter change at once** (#448). Switching or editing the transverter used to be noticed by a once-a-second check, so up to a second of frames could go to the logger labelled with the old frequencies. The change is now announced like a retune: the source pauses for 0.15 s and resumes with the new scale.
- **Band plan strip with an inverting transverter** (#444, [docs](docs/BandPlanOverlay.md)): the strip used to disappear. It is now drawn mirrored, matching the high-to-low frequency axis. Not yet seen on screen with a real transverter profile.
- The auto-notch and the noise blanker recover by themselves if a block of
  corrupt (non-numeric) samples reaches them; before, either could stay
  stuck until the next transmit/receive change (#538).
- **Three corrected translations** (#557): the German console button "Meters…" read "Messer …" and is now "Instrumente …"; the Japanese label "Name" read 船名 (ship's name) in every window that has a Name field and is now 名前; the Spanish straight-key keyer mode read "Recto" and is now "Vertical".

## [2026.1130_001] — 2026-11-30

AM stereo now works on weak stations, more of the Japanese, German and
Spanish interface is translated, and the Cloud Router window starts with the
HermitSDR pilot router filled in. Three smaller fixes come from the bug-sweep
list. Nothing changes what is transmitted.

### Changed

- **Cloud Router address** (#181): the Router field under `Station ▸ Cloud Router` starts with the HermitSDR pilot router, `router-p1.hermitsdr.com`, when no address has been saved. A saved address is kept, and a field you cleared stays empty. Nothing is contacted until sharing is on or you press Connect, and each still needs its credential.
- **Labels that stayed in English in Japanese, German and Spanish** (#557, [docs](docs/Localization.md)): the Feedback window's category choices and its details prompt, the first-run bandwidth choices and the header's Full / VPN help, the receive filter's sideband and phase names, and the Receiver Transcription command and window are now translated. So are the labels, panel titles and spoken VoiceOver names of the console's shared sliders, rows, pop-up menus and segmented controls, including the receive filter sliders, AGC speed, averaging and the workspace tabs, plus the Settings and transmit chain help added since the first translation. About 350 strings were added in each language. They are machine-produced against the same ham-radio glossary and have not yet been read by an operator who speaks the language. Help for individual choices inside some segmented controls and menus, and several labels in the transmit settings panels, are still in English.

### Fixed

- **AM stereo on weak stations** (#401, thanks to quantnmr): C-QUAM now lights the STEREO lamp and separates Left and Right on carriers below −100 dBFS. The carrier normalizer used to stop at that level, which is a real weak station, so the two channels collapsed into each other. The Left and Right picks also no longer burst when there is no carrier to decode: on band noise alone, while the carrier loop is still pulling in after a retune, and when a station fades out and returns, they play the plain envelope at the Mono pick's level and the lamp stays dark. Stereo now starts about a third of a second after a retune. Checked with generated signals down to −140 dBFS; not yet heard on a real AM stereo station.
- Playing back a recorded clip, a Signal Notebook clip or Wave Editor audio
  while the audio output is being unplugged or reconfigured now ends with a
  "could not play" message instead of risking a crash. The playback engine
  is stopped cleanly and the next Play starts fresh (#401).
- Received Images reads and decodes the selected picture once, and again
  only when its file changes, instead of on every redraw of the window.
  Typing a callsign or scrolling a large library no longer rereads the PNG
  each time (#401).
- Ask The Crab no longer queues every partial copy of a long answer while
  the app is busy drawing. Only the newest text waits to be shown, so memory
  stays flat during long replies and the finished answer is always complete
  (#401).

## [2026.1129_003] — 2026-11-29

HermitSDR adds Japanese, German and Spanish interface translations, including
hover help and privacy prompts. The release also makes hover help available
as an accessibility hint in VoiceOver.

### Added

- **Japanese, German and Spanish interface** (#557, [docs](docs/Localization.md)): menus, window titles, buttons, switches, status lines, alerts, the macOS privacy prompts and the hover help are translated, about 7,500 strings in each language. Choose the language under **System Settings → General → Language & Region → Applications**. The translations are machine-produced against a ham-radio glossary and have not yet been read by an operator who speaks the language; front-panel names, mode names and Q-codes stay as they are. Text supplied by decoders, radios and services, some assembled status lines, the spoken status and the operator guides are still English. The main menus and minimum-size Feedback window were checked in Demo Mode in all three languages.

### Changed

- **Hover help is available to VoiceOver.** In windows that draw the app's own help bubble, the text was shown on pointer hover only; it is now also the control's accessibility hint. German Demo Mode checks covered frequency entry, mode selection, filter adjustment and the S-meter.

### Fixed

- Stabilized the KiwiSDR session-reason tests by letting the client process a server message and close the session. A separate test covers an abrupt disconnect.

## [2026.1129_002] — 2026-11-29

Ask The Crab can identify the language on the receiver, and the new Receiver
Transcription window turns a short capture into text in the original language.
This release also includes rezolytics’ NAVTEX and Airspy improvements,
interactive TX Audio Chain tiles, and fixes for scrolling and archived CHU
recordings.

### Added

- **Receiver Transcription** (`Decode ▸ Text & Messaging`): capture 15 seconds of main receiver audio and transcribe it in the original language. Ask The Crab can open the window on request. OpenAI and Gemini use their saved keys. With Claude selected, language identification runs on the Mac, and macOS 26 or later can transcribe languages supported by Apple’s on-device speech models. Soniox and ElevenLabs Scribe are optional speech-only providers with separate Keychain keys.
- **Airspy R2 native 10 MHz receive** and **Airspy R2 / Mini ADS-B** (rezolytics, #555): full-width spectrum, vectorized conversion and a pre-decimation 1090 MHz raw IQ feed. R2 10 MHz receive was checked on hardware. The Airspy ADS-B feed has been checked with synthetic frames.
- **TX Audio Chain and window scrolling** (#548, #549): every chain tile opens its editor, with inline controls and an always-visible position strip. App-wide scroll-bar visibility and shared scroll containers help keep controls reachable in small windows.

### Fixed

- Ask The Crab can identify the spoken language on the main receiver when using the OpenAI API. A direct request such as “What language am I hearing here?” sends one short receiver sample to OpenAI using the saved key. OpenAI chat models that reject function tools with default reasoning now retry with reasoning disabled for Chat Completions.
- **NAVTEX / SITOR bit order** (rezolytics, #553): read CCIR 476 characters in the published transmission order, and resolve tied ARQ alignments against the end of the burst.
- **Airspy R2 / Mini spectrum orientation** (rezolytics, #554): correct inverted frequencies and sideband sense caused by high-side LO injection. Confirmed on a physical R2. The Mini shares the corrected conversion and still needs a hardware check.
- **CHU recordings from before 2000** (#509): read the four-digit archived year from second 31. Checked against the ITU reference frame and synthesized audio.

## [2026.1129_001] — 2026-11-29

A pilot client for the HermitSDR Cloud Router: share a station, or listen to
one, without port forwarding. It is off by default, receive only, and has
been tested on one Mac against local router builds with a generated
receiver; not yet between two Macs on separate networks or with a radio.
Also a fix for the Hermit Remote server and Control API failing to start on
macOS 27. Nothing changes what is transmitted.

### Added

- **Cloud Router client, pilot** (`Station ▸ Cloud Router…`, #181, [docs](docs/CloudRouter.md)): register this station with a HermitSDR Cloud Router and share it without port forwarding, dynamic DNS or a public address. While a radio is connected the Mac reports to the router over an outbound connection; an admitted remote HermitSDR is relayed to the Hermit Remote server on this Mac. From another network, the same window connects to a shared station and listens with its own waterfall, DSP and decoders. The router forwards encrypted bytes only: the shack's pairing code and pinned certificate still authenticate every session, and the path is receive only. One station and one session per pilot router, relayed TCP only, admitted by a station credential on the shack Mac and a separate operator credential on the remote Mac (never the router administrator's sign-in). Off by default. Tested against an in-process router and a local build of the router service; not yet between two Macs on separate networks or with a radio.

### Fixed

- **Hermit Remote server and Control API could not start on a Mac without an existing TLS identity (macOS 27)**: storing the private key failed with a missing-entitlement error, the server reported "Could not create or load the Remote Access TLS identity", and each attempt left a certificate without a key in the login keychain. The key is now imported into the login keychain when the first method is refused, and the identity is found from its exact certificate rather than by label. Found while testing the Cloud Router client; verified by starting the server in a Debug build and completing a paired session.
- **Hermit Remote server kept running when Bonjour advertising is refused**: with Local Network permission denied or unanswered the whole listener failed. It now listens without the advertisement, so manual-address and Cloud Router connections still work.

## [2026.1128_001] — 2026-11-28

Hover help on every control, a fix for the freeze when connecting with a
Multi-Output audio device, and three contributions from rezolytics finished
with review fixes: the audio output start, an ADS-B decoder and a KiwiSDR
network receiver. The Multi-Output check was run on the contributor's Mac
Studio (refused in 0.41 s, audio on the default output in 0.78 s, no stuck
audio threads). The hover help was checked on screen in one place. The ADS-B
position fixes, the KiwiSDR fixes and the beacon lock are tested on generated
signals and loopback servers only. Nothing changes what is transmitted.

### Added

- **1090 MHz Mode S / ADS-B receive decoder** (`Decode ▸ Text & Messaging ▸ ADS-B (1090 MHz)`, [docs](docs/ADSB.md), PR #542 by rezolytics, part of #472): decodes aircraft address, callsign, altitude, speed, track, vertical rate, squawk and position from an rtl_tcp dongle (2.0 MS/s) or a single-tuner SDRplay (3.072 MS/s), without changing the panadapter or audio rate. Aircraft table and message list with CSV and JSON export, an ADS-B layer with trails on Stations Heard, and ADS-B in Decode a Recording for IQ files of 1.9 MS/s or more. A position is plotted only after an even and an odd message within 10 s; a single message is resolved against that aircraft's own fix only while the fix is under 300 s old. Receive only. The contributor heard live aircraft once with an RTL2838 / R820T dongle on the first version; everything changed since, the SDRplay path and recording decode are tested on generated signals only. Check plotted positions against a known source before relying on them.
- **KiwiSDR / Web-888 network receiver** (#472, [docs](docs/KiwiSDR.md), PR #544 by rezolytics): type `kiwi://host:port` in Connect for a receive-only channel of about 12 kHz, resampled to 48 kHz. A password is typed once as `kiwi://:password@host:port` and kept in the Keychain; the saved address never contains it. A KiwiSDR is treated as a shared public receiver: tuning is sent at most eight times a second, the scanners, Recording Schedule and Receive Watch refuse to run on it, and a session nobody is using ends after 60 minutes (Settings ▸ Hardware ▸ KiwiSDR, 10 minutes to 8 hours). A kick, a time limit, a lost connection or audio HermitSDR cannot use disconnects with the reason shown. The contributor connected to one public receiver once; everything since is tested against a loopback server only.
- **Hover help everywhere** (owner request): every view file was audited and about 1,900 tips were added or rewritten, so each button, switch, slider, field and menu explains what it does, with its units, range and side effects. Fixed-choice menus and segmented controls explain each option when the pointer rests on it in the open menu, for example Shared processing / Follow mode, noise blanker, AGC speed, noise reduction, receive mode keys, SAM sideband, filter board, TX source, voice profile, compressor topology and keyer mode. Transmit tips state exactly when RF is sent and when a control does not arm or key.
- **Reference Beacon Lock** (Radio menu, #483, [docs](docs/ReferenceBeaconLock.md)): follow a drifting converter. A beacon of known frequency attached to a transverter profile is measured from the span the radio is already sampling and the receiver is shifted by its offset, continuously. Lock state, correction, drift rate, a 24-hour chart with CSV export; holds on loss and glides back on relock; a change larger than the jump limit waits for you to confirm it. QO-100 preset with the three beacons (frequencies taken from the AMSAT-DL band plan), the narrowband band plan on the strip and a receive-only 9750 MHz LNB profile. Receive only: it never changes a profile's stored offset, the transmit frequency or the TX policy, and it is off while a transmit-enabled profile is armed or the transmitter is keyed. Off by default. The panadapter scale is not yet shifted by the correction, and only the main receiver is corrected. Tested on generated signals only.

### Fixed

- **Connecting with a Multi-Output or stalled audio device no longer freezes the app** (#512, PR #524 by rezolytics). The audio output now starts off the main thread; a device that does not respond within 8 seconds is abandoned for a plain one, with a notice, and is remembered between launches so the next launch goes straight to the fallback (pick another output and then that one again to retry it). A Multi-Output device (Audio MIDI Setup's stacked kind) is recognised before starting and is not used as the receive output. The fallback is the Mac's default output if that is a plain device, then the built-in speakers. The SUB receiver's output and independent receiver windows report the same. The contributor's listening test on a Mac Studio passed, and his rerun confirmed the Multi-Output check on that machine; the five-times device switch and quit-and-relaunch cases were reported as passing but not captured in diagnostics. An ordinary 16-channel aggregate that starts but is silent is still open; each start now records the device and mixer formats in the audio diagnostics.
- GMDSS DSC: End-of-Sequence symbols 117 (RQ, acknowledgement required) and 122 (BQ, acknowledgement) were swapped in the protocol constants, detail labels and documentation (#545).
- rtl_tcp receive stutter: the live sample queue for rtl_tcp now holds 48 batches (about one 256 KiB read from the dongle) instead of 8, so a burst from the network is no longer dropped. Other radios keep 8. Found by rezolytics against a real RTL2838 dongle.
- Hover tips now appear in windows that had none: a window without a bubble host showed no hover tip at all (MAGNET Emergency, Band Geology, Band DVR, FM DX Catalog, Search Scan, Space Weather and others). A hover tip falls back to the standard tooltip there.
- A control with its own hover tip inside a row or tile that also has one now shows its own tip (the BYPASS latch in TX Audio Chain, CESSB in the Comp row, the EQ faders and others showed the row's tip or nothing).
- HFDL skimmer: the channel filter is now sized for the span. At 384 kHz and wider it was too short, losing about 4 dB of sensitivity at 384 kHz, 10 dB at 1.536 MHz and 13 dB at 3.072 MHz and letting nearby signals fold onto each channel. Tested on generated signals only.
- HFDL: a System Table broadcast heard off air is shown but no longer replaces the bundled station table, until its layout has been checked against real captures ([docs](docs/HFDL.md)).
- Replay Decode Trials: HFDL Skimmer is offered only for non-inverted IQ recordings, like ALE Skimmer, and no longer fails with an ALE error.
- Duwalami: when the MODEM73 decoder falls behind and audio is dropped, it restarts cleanly at the gap and Decoder Activity notes how much audio was lost.
- SDRplay: the helper switches antenna power (Bias-T) off itself before it exits on disconnect or when the app quits (not yet checked on the hardware).
- FTDX10: the radio no longer drops out of the Connect list while it is connected. Discovery no longer tries to look up a saved Airspy, SDRplay or FTDX10 address on the network.
- Logbook: `PROP_MODE=SAT`, `SAT_NAME` and `SAT_MODE` are exported, uploaded and broadcast as a set, and only for a satellite contact; a contact that names a satellite without `PROP_MODE` counts under Satellite grids (#399).
- AIS: switching Decode on while neither channel is inside the sampled span shows the tune hint instead of a stale status.
- ACARS: an unrelated uplink no longer joins a pending multi-block uplink with the same registration and label; a downlink is marked incomplete only when a block is known to be missing.

### Documentation

- Duwalami: the guide and the message detail panel say that Verified means the text was signed by a key you marked verified, and that the time, recipient and mode are not signed, so a recorded message can be replayed and still show Verified.

## [2026.1127_003] — 2026-11-27

A second batch the same day: two aircraft and ship decoders, the iPad
companion's audio and Pencil support, more of the interface survey, and fixes
from a sweep of code that had never been reviewed. As before, everything was
tested on generated signals, simulators or loopback; none of it has been used
on the air, on an iPad, or seen on screen. Nothing changes what is
transmitted.

### Added

- **Aircraft Messages** (Decode ▸ Text & Messaging, #476, [docs](docs/ACARS.md)): one log for ACARS heard on VHF and ACARS carried by HFDL, each row tagged with its link. Search, filters by registration, flight, label and link, per-channel counts, an aircraft list with first and last heard, and CSV / JSON export. It keeps the newest 2,000 messages and 500 aircraft.
- **VHF ACARS on every channel at once** (#476): decode every listed channel inside the sampled span without retuning, at any sample rate from 24 kHz to 12.5 MHz. The channel list is editable and has regional presets; the default is 131.550, 130.025, 129.125, 131.725 and 131.825 MHz. Messages show the flight, message number, acknowledgement and a plain name for the label. A message sent in several blocks is put together and shown once; repeats are dropped; a message with a block missing is marked partial. Decode a Recording gains "ACARS, all channels" for IQ recordings, and MQTT publishes each message on `decode/acars` and `decode/hfdl_acars`. ACARS (VHF) is offered only while the connected radio tunes 129–137 MHz. Multi-channel ACARS has decoded synthetic signals only.
- **AIS ship tracking** (Decode › AIS Vessels, #475, [docs](docs/AIS.md)): on a radio that tunes 162 MHz, decode AIS 1 (161.975 MHz) and AIS 2 (162.025 MHz) at once from the sampled span, wherever the dial sits. Sortable tables of vessels, base stations, aids to navigation and SAR aircraft show MMSI, name, call sign, type, flag, position, course, speed, destination, time since last heard, message count, and distance and bearing from the station grid, with search and CSV export. "Not available" values are shown blank and never plotted. Stations Heard gains an AIS layer with a short track behind each moving vessel. NMEA Output sends each message as `!AIVDM` sentences to a chart program over UDP or from a TCP server, on this Mac only unless Allow LAN is on, and then only to a private network address; off by default. Decode a Recording offers "AIS (both channels)", and MQTT publishes on `decode/ais`. Receive only; nothing is uploaded. Tested on generated signals only: 91 % of messages at 13 dB Eb/N0.
- **iPad companion: receive audio** (#469, [docs](docs/iPadCompanion.md)). Listen plays the receiver on the iPad with its own volume and mute and keeps playing with the screen locked or another app in front. The lock screen shows the dial and mode; play and pause work, and next / previous tune one step.
- **iPad companion: its own view** (#469). The iPad pans and zooms its own spectrum (pinch, two-finger drag, magnifier buttons) without moving the Mac's panadapter. The waterfall is drawn with Metal. Apple Pencil: hover shows the frequency under the tip, a tap tunes there, a drag tunes (a tenth of the rate in fine mode), a double tap on the barrel switches fine tuning, a squeeze opens a small receive palette. Hardware keyboard shortcuts for tuning, listening and zoom. Not yet run on an iPad.
- Control API revision 7: a client may ask for its own spectrum window (`centerHz`, `spanHz` in `subscribe.spectrum`); read-only state keys `sampledCenterHz` and `sampledSpanHz` (#469).
- **Bookmark schedules** (#495, [docs](docs/BookmarksAndBands.md)): a bookmark can carry days of the week and a UTC start and stop. A scheduled memory is drawn faded with a dashed border while it is off the air, and Bookmark Scanner can skip memories that are off the air (per list, off by default).
- Bookmark names on the panadapter are stacked in up to four rows so they never overlap, coloured by Bookmark Scanner list; Bookmarks → Panadapter labels chooses which lists are shown (#495).
- **Frequency ranges** (#495): named, coloured ranges drawn as thin bars along the top of the spectrum; click a bar to shade the range. Bookmarks → Ranges… adds, edits, imports and exports them as CSV, and Go to tunes to a range.
- **Band grid** (#495): the button beside the Bookmarks star shows the band keys in groups (Ham Bands, Ham Bands VHF/UHF, Broadcast Bands), each with its default mode in small type.
- **Copy Link** (#495): Bookmarks → Copy Link copies a `hermitsdr://tune?…` link with the frequency, mode, filter and zoom. Opening one tunes a receiver that is already running. It never connects, opens a file or transmits, and it is refused while the transmitter is armed or active.
- **Schedule timeline** (#495): Bookmarks → Timeline… shows the next 24 hours for the shortwave stations on the dial, scheduled bookmarks and nets.
- **Density spectrum** (View › Spectrum, #495, [docs](docs/DisplayOptions.md)): a colour cloud of where the trace has been, with the average trace on top, so a signal that is only there some of the time shows as a faint smudge. Density Memory sets how long the cloud remembers (2 to 60 seconds). Off by default.
- Waterfall **Time Span** (last 30 seconds, 2 minutes or 10 minutes), **Peak Hold Decay**, **Trace Width**, **Scale Text Size** and **View › Reset Display to Defaults** (#495).
- Waterfall **Impulse Blanking** (#495): wide noise bursts no longer paint stripes across the waterfall. Display only.
- **FM Tuning Meter** (#495): in FM and NFM, a −5…+5 kHz meter on the panadapter shows how far the carrier is from the dial. **Health Warnings on the Panadapter**: ADC overload, sequence errors in the last five seconds and high SWR as short text, shown only while something is wrong.
- **Tuning Conventions** (View menu, #495, all off by default): Wide Modifier Steps (Shift ×0.1, Option ×10, Shift-Option ×100, Control-Option ×1000); Command-drag tuning by pointer height; Flick to Coast. A **Zoom Anchor Marker** on the frequency ruler, and a **Markers Through the Waterfall** toggle.
- RF notches now also work in the SUB receiver and in every running independent receiver window (#444).
- RF notches narrower than 100 Hz (10, 25 and 50 Hz in the Width menu) get a filter stage of their own instead of being widened to about 130 Hz. A 10 Hz notch is 17 Hz wide at −3 dB. A narrow notch needs about 0.2 s (0.5 s at Very deep) to take a carrier out after you tune (#444). The passband mini-waterfall marks the RF notches in force.
- Bookmark Scanner: "Hold on voice only" for a scan list: with the Voice squelch selected, the scanner stops for speech and passes carriers, noise and data. Off by default (#444). Gated Recordings tag each transmission with the memory it was heard on.
- Recording Schedule: new capture type "Signal strength log (CSV)". Signal History: "Keep between launches", off by default (#444).
- Band plan strip: the pointer readout adds "Contest now: …" when the imported Contest Calendar lists a running contest for that band and kind of segment (#444).
- AM co-channel canceller: "CCC" shows in the control bar and console while it is switched on (#453). Shortcuts / AppleScript: `tune to` says where the dial landed when a recording being played limited it.
- WFM display range: entering WFM from an HF range sets Ref / Floor to −10 / −85 dB so a strong broadcaster does not white out the waterfall, and leaving WFM restores the earlier range; Auto floor may rise to −20 dBFS in WFM. The FM DX Catalog shows and exports levels in dBm as well as dBFS where the receiver reports its gain (#396, contributed by rezolytics). Not yet checked on an RSPdx or RSPduo at VHF.

### Changed

- Web Console: muting the shack speaker does not silence remote listeners, and never did; the page and its guide said the opposite and are corrected. The Control API guide is corrected the same way.
- FM DX Catalog CSV export: two new columns, `best_level_dbm` and `last_level_dbm`, after `tag`.
- The app registers the `hermitsdr://` link scheme (receive tune links only).

### Fixed

- Ask The Crab: a tool call with an absurd or non-finite number no longer crashes the app (this was reachable from viewer co-host chat). Pressing Stop during a later round of a turn keeps the record of the tools that had already run.
- TCI and Kenwood CAT: a client sending combining characters without a terminator can no longer grow the input buffer without limit or stall the interface. TCI: changing the port or the LAN setting restarts a listener that had failed to start. Kenwood CAT: connections waiting to close after a refused pairing code are bounded.
- QSO upload: when the receipt store is full, a service reply is filed on the contact that was sent, not on another one.
- Contest calendar: a contest with back-to-back sessions is announced once per session instead of every 30 seconds.
- Offline decode: JT65 and Q65 no longer crash on a recording dated before 1970; JT9 and WSPR no longer read past the end of a very short capture.
- JS8 Conversations: messages are no longer split as "stale" while the time machine is rewound.
- Meshtastic: a reading or last-heard time dated in the future no longer freezes a node's battery, weather and stale state.
- Needed DX: a non-finite signal report no longer crashes the ranking.
- SDRplay: a helper that crashes right after starting is given up on after six tries instead of being relaunched for ever; an invalid API version no longer crashes discovery; Cancel during the API download stays cancelled.
- Station devices: an absurd amplifier temperature reading inhibits transmit with a readable reason instead of crashing.
- Logbook: a call-history file full of unknown directives finishes importing; a callsign lookup no longer stalls after the clock is set back. Satellite planner: TLE files that start with a byte-order mark import. Signal Notebook: an oversized entry file is skipped instead of being read when the window opens.
- Leaving WFM after a relaunch returns the display to the HF range instead of keeping the WFM one.
## [2026.1127_002] — 2026-11-27

Receive-side features from the issue list, a first iPad companion, and fixes
from a review of the week's new radio and decoder code. Everything here was
tested on generated signals, simulators or loopback. None of the new features
has been used on the air or with the real device at the far end; where a
screen was checked, it was an isolated Dev copy in Demo Mode. Nothing in this
release changes what is transmitted.

### Added

- **Search Scan** (Radio › Search Scan…, #473, [docs](docs/SearchScan.md)): step the sampled span through one or more frequency ranges and judge every channel in it from the spectrum at once. 118–137 MHz at 25 kHz on a 1536 kHz span is 16 looks, under ten seconds. It stops on activity above the local noise floor with hysteresis, hang and maximum dwell, or logs without stopping. Presets for airband (25 and 8.33 kHz), marine VHF, 11 m, 10 m and 6 m FM, 2 m, 70 cm, PMR446 and FRS/GMRS are offered where the radio tunes. Skip, temporary and permanent lock-outs with an editor. The hit log has UTC, level, duration and count, CSV export, save as bookmark, add to a Bookmark Scanner list, and markers on the waterfall. Each hit can be recorded through Gated Recordings. It refuses to start while the transmitter is armed, and manual tuning stops it. Not available with a transverter or on the TH-D75, FTDX10 and IC-7410.
- **Seek** in the tuning-step menu (#495): with it on, ◀ ▶ jump to the next signal above or below the receive filter instead of moving one step. Off by default.
- **Net Scheduler** (Log › Net Scheduler, #481, [docs](docs/NetScheduler.md)): keep a list of recurring nets: once, daily, weekly on chosen days, or monthly on the first to fourth or last weekday, every 1–52 days, weeks or months. Enter the start in UTC or a named time zone; a net in a named zone keeps its wall-clock time across daylight-saving changes. The list shows when each net meets next and the editor previews the next five meetings. A silent reminder offers Tune Now, Snooze and Dismiss; a macOS notification is optional and off by default. While a net is meeting its frequency is labelled on the panadapter. A net can ask Recording Schedule to record each meeting. Lists import and export as JSON; a file with a mistake changes nothing. Tuning to a net sets the receive frequency, mode, filter and optional receive preset only. Command palette, Shortcuts, AppleScript and Control API entries are included.
- **Panadapter measurements** (#474, [docs](docs/PanadapterMeasurements.md)): Measure now places up to eight markers, A to H: Normal, Delta against any other marker, Peak track, and Noise in dBm/Hz. A measurement panel gives channel power, adjacent-channel power in dBc, occupied bandwidth (99 % by default), −3, −6 or −26 dB bandwidth, signal-to-noise against the measured floor, and a peak table. Measurements use their own trace built from the power of every FFT frame: Live, Average of 2 to 100, Max hold or Min hold. The panel states the detector, the averaging and whether levels are calibrated dBm or uncalibrated dBFS. Store up to four reference traces, show them over the spectrum and export them as CSV. Independent receiver windows have the same tool in dBFS; the Bandscope has markers only.
- **rtl_tcp network receiver** (#472, first part, [docs](docs/RtlTcp.md)): receive from an rtl_tcp-compatible server on the network by typing `rtl_tcp://host:port` in Connect › Direct IP connection. Receive only. 48–1536 kHz sample rates, tuner gain (automatic or by step), RTL2832 AGC, frequency correction, direct sampling for HF, swap I/Q, DC removal and a reduced network rate, under Settings › Hardware and remembered per server. If the Mac cannot keep up, samples are dropped in whole blocks and counted. The bias tee is off at every connection, asks for confirmation each time, is never saved and is switched off on disconnect. Tested against a loopback server only: not yet tried with a real rtl_tcp server or dongle.
- **iPad companion, first slice** (#469, [docs](docs/iPadCompanion.md)): the Hermit Location companion app is now universal. On an iPad it opens a receive console that finds HermitSDR on the local network (or takes a typed address), pairs with the Control API's certificate fingerprint and pairing code, and shows frequency, mode, band, S-meter, a panadapter and a waterfall. Drag or tap the spectrum to tune; step, band, mode, filter, shack volume and mute are on screen. It reconnects after the Mac sleeps or the network drops. It has no transmit controls and no audio yet. It is installed from Xcode on your own device and has not yet been run on an iPad. On an iPhone the app is the location sender as before.
- Type a filter after the frequency: `7074/2.7k` tunes and sets the width, `/7k` sets the width, `/300,2.7k` sets both edges and `/` restores the mode default ([docs](docs/TuningShorthand.md), #495). A bare number above 3000 is read as kHz.
- Shift-click the panadapter to land on the nearest broadcast channel: 9 or 10 kHz on medium wave, 9 kHz on long wave, 5 kHz in the shortwave broadcast bands, 1 kHz elsewhere (#495).
- Show the catalogued shortwave or medium-wave station at the VFO line, with arrows to the previous and next station. Off by default, in the tune-step menu (#495).
- DX cluster waterfall labels mark calls worked on this band (✓) or only on another band (◦), and can be coloured by spot age (#495).
- Optionally turn the frequency readout red while the ADC overloads (#495).
- RF notches can be controlled remotely: Control API `setRFNotches`, `addRFNotch`, `removeRFNotch`, `clearRFNotches` and state keys `rfNotchesEnabled`, `rfNotchCount`, `rfNotchesInPassband`, `rfNotchList`; a Stream Deck / MIDI on-off key and "Clear session RF notches" (#444).
- Voice squelch can be set through the Control API (`setVoiceSquelch`; state keys `voiceSquelchThreshold`, `voiceSquelchTailSeconds`) and toggled from a Stream Deck key or MIDI pad (#444). Speak full status says whether it is open or closed.
- Band plan strip: Stream Deck / MIDI toggle (#444).
- PSK signal browser: PSK125 signals are browsed as well as PSK31 and PSK63 (#448).
- Control API revision 6: the notch and voice squelch messages above, `tuneToNet` with read-only state `nextNet`, `nextNetStart`, `nextNetHz`, `nextNetMode`, `netOnAir`, and a Bonjour TXT record (protocol version range, revision, instance name) on the existing `_hermitsdr-ctl._tcp` advertisement.

### Changed

- TX Audio Chain: click anywhere in a stage tile to open its editor (User EQ, Gate, Compressor, De-esser, FX, Limiter), not only the small sliders icon. The latch on each tile now reads BYPASS and keeps its own click.
- Drag a receive filter edge in AM, SAM, DSB, FM or NFM to move both edges about the centre. Option-drag moves one edge, as a plain drag did before, and Shift-drag slides the passband in any mode (#495).
- Reference-data downloads each have a size cap applied while downloading and a total time limit, including the NOAA Kp and solar-flux fetches, the KC2G MUF list, the space-weather products, PSK Reporter retrieval and the LoTW confirmation report (#401).

### Fixed

- HFDL: live decoding no longer runs on the receive audio thread, which stalled audio and spiked the CPU; noise and start-up transients no longer report `SPDU CRC fail` (#410, contributed by rezolytics).
- HFDL: Offline Decode could lose a burst at the very start of a file. When the live decoder falls behind and audio is dropped, it restarts cleanly at the gap and Decoder Activity notes how much audio was lost. A damaged recording (NaN, infinite or absurdly loud samples) can no longer crash the decoder.
- SDRplay RSPduo: turning on SUB or Diversity while listening on one tuner could crash the app.
- SDRplay RSPduo: listening on the Tuner 2 port in Single-Tuner mode follows the main VFO instead of VFO B (not yet checked on the hardware).
- SDRplay: the helper's sample buffer no longer bogs down once it has filled at high sample rates.
- Duwalami: a multipart message may announce at most 64 parts; previews and timeouts are bounded, and a message dropped for space no longer leaves its card on screen. A part that announces a different total from the first one seen is shown on its own, never joined into another message.
- Duwalami: importing a keystore that marks a key revoked revokes a copy you already hold. Broadcast keys are stored only under a valid station ID, up to 256 unverified keys per keyring.
- Duwalami: a signature that lost its last characters in reception no longer flips from valid to "Signature damaged". A station key backup can be restored when its Keychain item is missing, provided it is the same key. A long run of blank lines from a text decoder can no longer crash the envelope scanner.
- Docs: restored the exact Unlicense wording in the MODEM73 licence notice.

## [2026.1127_001] — 2026-11-27

### Added

- **HFDL (High Frequency Data Link) receive decoder (#410)** (`Decode ▸ Text & Messaging ▸ HFDL (Aircraft)`, [docs](docs/HFDL.md)): clean-room ICAO AMCP/5-WP/72 Appendix C & D physical, link, and subnetwork decoder across all eight waveforms (`300 / 600 / 1200 / 1800` bps × `1.8 s / 4.2 s`), dual `A`/`M1` differential sync (`±250 Hz` CFO tolerant), `T/2` adaptive NLMS equalizer with probe tracking, 120-symbol descrambler, soft `K=7` Viterbi FEC, ITU-T X.25 FCS-16, SPDUs (active-frequency masks with bit-0-highest mapping & UTC TDMA frame), UL/DL MPDUs, multi-BDU segment reassembly, live System Table (`FF D0`), aircraft positions/performance (`FF D1`/`D2`/`D5`), and enveloped ACARS (`FF FF`). Includes the multi-channel `HFDLSkimmerCore` / `HFDLSkimmerEngine` IQ passband skimmer (`Sendable`, zero new `@unchecked Sendable`), Stations Heard map layers (active/idle ground stations and 2-hour aircraft tracks), and `Decode a Recording` support for both single-channel (`.hfdl`) and whole-span IQ (`.hfdlSkim`). Verified against 14 real off-air SigIDWiki bursts (300/600/1200 bps) and published ICAO hex dumps; receive-only.
- Reset voice processing to recommended settings and remember separate SSB, DSB, AM, and FM/NFM settings in Follow mode. Shared processing retains existing setups.
- Open User EQ, Gate, Compressor, De-esser, FX, or Limiter controls from TX Audio Chain. The editor shows the stage input spectrum, overlays the EQ response, and offers speech presets for adjustable stages.

### Changed

- Pool PR and `main` CI (`ci.yml`) across available self-hosted Apple-silicon macOS runners (`damon-m5-studio` and Waimea) unless pinned with `HERMITSDR_MACOS_RUNNER`, while keeping release and extended workflows Studio-first by default.

### Fixed

- Make the browser-audio test wait for the new host session after reconnect, and verify that restoring a radio profile refreshes voice processing for the restored mode.

## [2026.1126_001] — 2026-11-26

### Added

- Native macOS USB support for the **Icom IC-7410** (`IC7410Protocol`, `IC7410Discovery`, `IC7410Serial`, `IC7410AudioCapture`, `IC7410AudioOutput`, `IC7410Link`, and [docs](docs/IC7410.md)): passive internal USB hub pairing between the CP2102 CI-V serial port (`0x80` at `19200` baud, `DTR`/`RTS` cleared on open, bounded open timeout and per-path in-flight guard against `AppleUSBSLCOM` stalls) and the Burr-Brown PCM2901 48 kHz USB Audio CODEC, single-open connect adoption of live frequency/mode/antenna, 255-tap Hilbert audio passband conversion with `RXChain` baseband passthrough, bidirectional CAT sync (`USB`, `DATA-U`, `LSB`, `DATA-L`, `CW`, `AM`, `FM`, `ANT1`/`ANT2`, CI-V S-meter), and USB-audio TX (voice/digital SSB/AM/FM, TUNE, Two-Tone, CI-V PTT `1C 00`, RF power drive `14 0A` with unkey restore, Po/SWR metering `15 11`/`15 12`, `FlexSWRGuard`, and a 180 s continuous TX cap; hardware CW keying pending).
- Yaesu FTDX10 radios appear in Connect after USB discovery verifies their CAT identity. HermitSDR detects the working CAT rate and uses the USB receive audio for a waterfall that follows the active dial, mode, and CW pitch.
- Added a Yaesu FTDX10 USB CAT driver in Station Devices. It finds the Enhanced CAT port, follows the active VFO and mode, and shows both VFOs, split status, and the radio's S-meter reading.
- Added the HermitSDR crab behind DJ decks to the right side of the Input Mixer header.
- **Duwalami signed messaging (`Decode › Text & Messaging › Duwalami`)**: receive and locally verify Ed25519-signed amateur digital messages over **MODEM73** (OFDM, ROBUST, and MFSK via vendored MODEM73 v2.5.0 PHY headers, Unlicense / 0BSD) and **Olivia** (`Digital Modes`). Includes chat-bubble conversation view with verification badges, SNR, UTC timestamps, expandable frame/signature details, multipart `{P:id.i.n}` reassembly, `{M:}`/`{K:}`/`{PK:}` handling, and a Key Manager supporting isolated named keyrings, multiple ham or authorized non-ham station IDs per keyring, Keychain-backed private keys, and Duwalami `keystore.json` / `<ID>.key` import and export. Strictly receive-only (no compose/transmit path; encrypted payloads are never opened).
- Measure frequency spacing and relative FFT bin level with two RF-anchored markers on the main panadapter (#474).
- Clear the panadapter's peak-hold trace without clearing waterfall history or moving the dial (#500).
- Show visible span and FFT bin spacing next to the panadapter display controls (#501).
- Choose UTC, system local time, or elapsed age for the 2D waterfall time markers (#502).
- Right-click a VFO A digit to zero all the digits to its right (#504).

### Changed

- Renamed YouTube Streaming to Live Streaming in the Station menu, window and feature catalog to reflect its YouTube, Twitch, Kick, Facebook Live and custom RTMP(S) destinations.
- Find radios in separate Network and USB / Serial sections with independent Rescan controls. The chooser lists detected radios and scans attached devices on startup.
- Group Decode and Log commands in native submenus. Decoder tool windows can be moved independently, and Contest Logger and Contest Calendar have distinct names.
- Skip Core Audio input enumeration on USB scans with no Kenwood TH-D75 serial interface.

### Fixed

- Recheck assembled Duwalami messages against the current keyring and prevent accidental replacement of existing station private keys.
- Keep the current Mac audio output when connecting to a radio for the first time, avoiding a previously selected aggregate output stored in the profile migration seed (#512).
- Wait for the final simulated RSPduo dual-tuner IQ packet and its callbacks before checking the resampled frames (#499).
- Check adaptive noise-reducer reset output with a tight Float tolerance to avoid spurious exact-equality failures (#503).
- Keep the simulated SDRplay Bias-T restart check scoped to the new helper session.
- Keep SwiftPM build-lock waits outside the timed Release benchmark smoke and use unique temporary reports (#508).
- Keep FTDX10 receiver tuning covered by the linked-VFO smoke test.

## [2026.1125_001] — 2026-11-25

### Added

- Drag the grip below the frequency ruler to resize the main spectrum and waterfall. Double-click the grip to reset the split (#494).
- Drag the dB scale to shift the reference or Option-drag to resize the range. The wheel also adjusts range over the dB scale. Drag the frequency ruler to zoom about the grabbed frequency (#494).
- Choose split, spectrum-only or waterfall-only on the main plot. The spectrum pointer reads frequency and bin level, filter handles show both cutoffs and width, and off-screen VFO chips pan the sampled display (#494).
- Fit the display range once or set squelch from measured receive noise. Require Option for scroll tuning under View › Spectrum and press `?` for the current key bindings (#494).
- Open `.hiq` recordings from Finder with confirmation before replacing a live connection. The recording readout shows free disk space, estimated recording time and low-space warnings (#494).
- Show hardware-driven receive audio and DSP changes when their controls are hidden, show the allocation at VFO A, and optionally publish receive audio and mute controls to macOS Now Playing (#494).
- Receive-only support for the **SDRplay RSPduo** (`hwVer=3`, `0x1DF7:0x3020`): Single-Tuner Zero-IF (`3.072 MHz` ADC) with Tuner 1 `50 Ω` / `Hi-Z` (< 60 MHz) & Tuner 2 `50 Ω` selection (live `rspDuoAmPortSelect` on Tuner 1, clean re-select between Tuner 1 and Tuner 2), broadcast notches (`rfNotch`, `dabNotch`, `tuner1AmNotch`), `24 MHz` external reference output, Tuner 2 Bias-T, and **Dual-Tuner** (`6.0 MHz` Low-IF `1.62 MHz` with matched `96/125` rational resampling via helper protocol v3 `.dualIQ` frames) driving independent VFO B **SUB** or coherent **Diversity RX (`A + w·B` and Find-null)** ([docs](docs/SDRplay.md)).
- Receive-only API 3.15 support and §5 per-band LNA tables for **SDRplay RSP1**, **RSP1A**, **RSP1B**, **RSP2**, and **RSPdx-R2** (physical hardware validation pending; RSPdx support unchanged).
- Wide **3072 kHz** and **6144 kHz** sample rates across `HPSDRSampleRate`, `SpectrumAnalyzer` (strided FFT feeding above 1.536 MHz), IQ recording/import/bookmarks/receive-watch ceilings, **SDRplay Single-Tuner** (`6.144 MHz` Zero-IF ADC mode; RSPduo Dual-Tuner automatically caps back at `1536 kHz` with toast notification), **Airspy R2** (`3072` / `6144 kHz`), and **Airspy Mini** (`3072 kHz`).
- First-class **2 m (`144–148 MHz`, default `146.520 MHz FM`)** and **70 cm (`420–450 MHz`, default `446.000 MHz FM`)** band support across console band chips (with compact two-row wrapping when crowded and centimetre-safe labels), toolbar and app Band menus, band memory & 4-register `BandStackSeeds`, Band Plan overlay strip & US/IARU R1–R3 tables (`FT8`, `WSPR`, `APRS`, SSB/FM calling spot ticks), DX cluster band classification & mode guessing, Spoken Status, Viewer Chat (`!band 2m`, `!band 70cm`), Stream Deck band keys, OC outputs, Needed DX, Receive Path conventions, Control API / Web Console, and the AI assistant.
- **FM discriminator noise-quieting squelch** (`SquelchKind.fmNoise` "Noise", `0–100` threshold on `> 5.5 kHz` normalized discriminator hiss) as the default FM/NFM primary `SQL` control, integrated with CTCSS TSQL, `RXAudioGuide`, and `ReceivePathDiagnosis`.
- Use SDRplay's reported receiver gain for the S-meter and level squelch. Airspy manual gain estimates inform the S-meter display.

### Changed

- Model-aware `Settings ▸ SDRplay` controls, USB empty-serial fallback (`locationID`), and unit test coverage across protocol v3 framing, all seven RSP §5 LNA tables, Dual-Tuner SUB/Diversity resampling, and profile resolution.
- Route GitHub Actions PR, release and extended macOS checks to the M5 Studio by default. Waimea remains available through the repository runner override.

- Refresh the Thanksgiving riverbank with a warmer sky, layered foothills, and pointer-driven water ripples and parallax.
- Style the console needle meter with a dark Phosphor Rail face, colored LED afterglow, and separate estimated noise-floor and SNR dials.

### Fixed

- Keep the segmented S-meter below VFO A visible alongside the console Meter Bay.
- Open Inspect Signal and Signal Notebook in a shared movable, resizable utility window.
- Discard SDRplay IQ from the previous stream during rate changes. Stop both RSPduo tuners and report a reconnect message if a live paired update fails.
- Suspend the ALE Skimmer at unsupported sample rates so a 6.144 MHz stream cannot reach the previous decoder clock.
- Extend smoke coverage for the shared filter update, one-shot display fit, MIDI receive volume, and Bias-T consent routing.
- Run FM/NFM receive audio at unity gain with soft peak limiting (preserving explicit test fixed gain) instead of the `+80 dB` HF AGC so pauses and repeater tails no longer pump residual sub-audio CTCSS tones or hiss, upgrade `FMSubaudioFilter` to a `Double`-precision 6th-order Butterworth high-pass + pre-armed TSQL notch, and gate `CTCSSDetector` against in-band voice power via a 4th-order `275 Hz` LPF.

### Security

- Enforce session-only SDRplay Bias-T semantics: stripped when persisting/restoring `UserDefaults` and `RadioOperatingCatalog`, cleared automatically on disconnect, helper reopen, and when leaving RSPduo Dual-Tuner mode back to Tuner 1.

## [2026.1124_001] — 2026-11-24

### Added

- Native macOS `IOUSBHost` receive-only support for **Airspy HF+ / HF+ Discovery** (`0x03EB:0x800C`, HF and VHF up to 260 MHz, 48–768 kS/s; live-validated on firmware `R3.0.2-BB`) and **Airspy R2 / Mini** (`0x1D50:0x60A1`, 24 MHz – 1.7 GHz, 48–1536 kS/s, physical R2/Mini hardware validation pending) with no external helper or third-party driver libraries. Includes automatic USB discovery, per-radio settings persistence, HF AGC/preamp/attenuator/Zero-IF DSP shift, R2/Mini linearity/sensitivity/manual gain + confirmed bias-T controls, and clean-room `Fs/4` real-to-IQ conversion ([docs](docs/Airspy.md)).

### Fixed

- Nest `kUSBVendorID` inside `kIOPropertyMatchKey` in `USBRegistryProbe` so `IOServiceMatching("IOUSBHostDevice")` enumerates attached USB SDR devices on macOS rather than returning an empty iterator.

- Airspy antenna power requires fresh confirmation each connection. Firmware tables are checked before use. Each USB completion resolves the DMA buffer and pipe from its own stream generation and cannot tear down a replacement session.
- Manual Airspy R2 and Mini connections use the matching receive profile. Published setup instructions include the hardware validation limits and bundled Airspy source attribution.

## [2026.1123_001] — 2026-11-23

A shorter console, a radio and station picker, new receive-side diagnostics and
signal inspection, and conventional VHF AM ACARS. The ACARS decoder was
verified on recorded off-air audio and synthetic IQ. The waterfall display
worked on a real iPad in Sidecar landscape. Portrait showed unused space and
a Pencil offset while macOS still reported landscape geometry.

### Added

- Receive conventional VHF AM ACARS in Digital Modes or decode a recording offline. HermitSDR lists checksum-validated text blocks with aircraft registration, label, mode and block ID.

- Ask the Crab can diagnose silent or misrouted receive audio locally and show the relevant Mute, Volume, Squelch, DSP, Output, or Connect control.

- Inspect Signal selects a time and frequency range directly on the waterfall, shows any overlapping RF Vision measurements, and can explain them with Apple Intelligence. Save notes and IQ to the local Signal Notebook, open an offline decoder, or audition two receive filters on the same clip.

- Gemini and OpenRouter backends for Ask the Crab, with separate Keychain credentials, setup links, model selection, and session usage reporting.

### Changed

- Settings moves to the far left. The radio dropdown groups pinned and discovered radios, open receivers and available slots, and named stations that can be launched or brought forward.

- Console clocks sit side by side at the right edge of the header next to TX status, with bright blue seven-segment dates beneath their respective times and fainter unlit segments.
- The local clock setup gear sits below the seconds display. A glowing cyan Settings button opens the app settings.
- The compact console gives the waterfall more height. Zoom, Auto range, Floor and Ref share a single row at the waterfall’s lower edge.
- A configurable Meter Bay uses spare tuning-strip width for an analog S-meter and PA health by default. Meter choices are saved with Console Layout Presets.
- Settings opens in a larger, two-column window with General, Station, Hardware, CAT, Remote, AI & APIs, Logging, and Automation tabs.
- AI & APIs groups Ask the Crab providers, Control API and Local MCP. The Crab's gear links to the tab. Provider setup links and the public AI guide are available alongside a local, per-session model and token usage summary.

- Updated the shared-program and header smoke fixtures to exercise station-window dependencies and radio-switch safety.

## [2026.1122_001] — 2026-11-22

A command palette and text size, more ways to run Ask The Crab, a tablet
layout for the Web Console, AirPlay speakers and a waterfall-only second
screen, NBEMS traffic, DXpedition frames in FT8, a Time Signal decoder that
works on fading signals, streaming that shows what it is doing, and the field
RDF workflow. Much of this release was built without the hardware or service
it talks to and says so line by line: AirPlay speakers, external displays, an
iPad, a real YouTube broadcast, the OpenAI and Claude services, a real
DXpedition, real NBEMS traffic and an off-air time station are all operator
acceptance checks. Nothing in this release changes the transmit path.

### Added
- **Command palette (⌘K).** View › Command Palette… opens a floating search panel from any window. Type a few letters to open any tool window in the Features catalog, switch the receive mode or the text size, or type a frequency with an optional mode (`27.385 lsb`, `14074`, `7200 khz usb`) to tune. Recent choices come first. It opens and tunes only: nothing in it arms, keys or changes a transmitter setting. See `docs/CommandPalette.md`.
- **Text size.** Settings › Text size and View › Appearance › Text size: Standard (the designed layout, unchanged), Large (× 1.12, nothing below 10 pt) or Extra Large (× 1.25, nothing below 11 pt), applied to every window at once. Fixed label and value columns, the console's receiver and transmitter banks and the Settings pane widen to match. Windows do not resize themselves; the main console, Settings, TX Controls, RDF Session, DX Cluster, Digital Modes and Features were checked by eye at all three sizes, the other tool windows were not.
- **60 m channel chooser.** The console's 60 key, and the 60 m rows of the classic Band menu, now offer the United States channels instead of landing on one dial: upper-sideband dials 5330.5, 5346.5, 5371.5 and 5403.5 kHz (channels centred on 5332, 5348, 5373 and 5405 kHz, 100 W ERP) and 5357.0 kHz inside the 5351.5–5366.5 kHz segment (9.15 W ERP), per the FCC rules in force since 13 February 2026. Each row states its limit. "Last used on 60 m" keeps the band memory and band stack. Choosing a channel tunes and sets USB; it does not arm, key or change transmit power, and HermitSDR does not enforce the ERP limits.
- **Ask The Crab backends: OpenAI and Ollama, beside Apple's on-device model and Claude.** Choose the backend under the gear in the crab window; each one states in a sentence what leaves the Mac and to whom. OpenAI: paste an API key, choose a model name, and optionally point at any server that speaks the same Chat Completions API. Ollama: no key; use a model on this Mac or on another machine on your network, pick it from the server's own list, and get a plain message when the server cannot be reached or the model cannot use tools. Claude: the model is now a visible choice (Opus 5.5 by default; Fable 5.2, Sonnet 5.5, Haiku 5.5, or any model ID you type), and "tune back" works on it. Every network backend has a Test connection button. API keys stay in the macOS Keychain and are never shown again after saving. Ollama accepts only this Mac and local-network addresses. All backends use the same tools, permissions and action receipts; viewer chat follows the selected backend and stays reporting-only with no web search. Ollama was run against a local server; the OpenAI and Claude paths were tested with canned responses only, and the default OpenAI model name is unconfirmed against a real account.
- **Web Console on a tablet (#468).** A touch layout for iPad, tablets and phones, chosen automatically on a touch screen or with the new layout button: a tuning ring you spin with a finger (it coasts on a flick and stops when touched), step, band and mode pads, and a large frequency readout and S-meter, in portrait and landscape. On the panadapter and waterfall, drag sideways to tune, tap a signal to land on it, pinch to zoom (up to ×16, on that device only) and pan with two fingers; swiping up or down scrolls and never tunes. Apple Pencil: hover shows a frequency and level cursor without tuning, a tap tunes to the nearest 10 Hz, and on the panadapter the pencil drags a filter edge or sweeps a new passband. Add to Home Screen gets a proper icon and the screen stays awake while listening where the browser allows it (secure pages only; on a plain LAN address set Auto-Lock to Never). No new Control API commands, no change to pairing or permissions, and still no transmit control in the browser. Not yet tried on a real iPad, Safari or Pencil.
- **Receiver audio on AirPlay speakers (#465).** Station ▸ Audio & Streaming ▸ Network Speakers can send the main receiver and the sub-receiver each to an AirPlay speaker of its own, with its own level and mute, while the shack output and the Mac's sound output stay as they are. Switch a feed on, choose the speaker with its AirPlay button, press Start. Off by default. AirPlay is several seconds late (about two on the Mac, measured, plus AirPlay 2's own buffering): for listening in another room, not for working a contact. Receiver audio only: the CW sidetone, the transmit monitor and everything bound for the transmitter are never sent, and a feed is silent while the radio transmits. Not yet tried on a real AirPlay speaker. Choose the speaker before pressing Start: macOS plays a feed with no AirPlay speaker on the Mac itself, late. Sleep stops a feed, and sending never resumes on its own. See `docs/AirPlayAudio.md`.
- **Waterfall Display (#455).** Radio ▸ Waterfall Display… fills a chosen external display with the main waterfall and nothing else: borderless, no controls, no pointer or keyboard input. It works with any extended display, including a field monitor on HDMI, an Apple TV used as a separate AirPlay display, or an iPad through Sidecar. It follows the console's zoom, pan, dB range and palette, with an optional frequency scale. The display is remembered by what it reports to macOS; an optional setting, off by default, opens the surface when that display is connected. The surface never covers the main or built-in display, closes when its display is unplugged, and shows an idle screen when nothing is being received. It reuses the receiver's waterfall rows; no second connection, FFT or audio route. Copy Display Report lists what each connected screen reports. No Feelworld or Apple TV identifiers are built in, because neither has been measured. Tested on simulated displays only.
- **NBEMS Messages (Decode ▸ NBEMS Messages, #426).** HermitSDR now picks emergency-net traffic out of the text the Digital Modes, Contestia and RTTY decoders print. flmsg forms are checked against the checksum sent with them and listed with UTC, frequency, mode, form type and PASS / FAIL. ICS-213, ARRL Radiogram and plain-text messages are laid out field by field; the other flmsg forms show their tagged fields. flamp file transfers are put together block by block; blocks that fail their check are discarded and filled from a repeat broadcast, and a block map shows what is still missing. Verified traffic is saved to `~/Documents/HermitSDR NBEMS`; failed or incomplete copies are kept in a `Failed` subfolder, shown exactly as received, and never laid out as a form. Received names and contents are treated as untrusted: files are only ever created (never overwritten, opened or run) and every size is capped. Receive only. Tested with constructed messages and the examples in the fldigi suite's manuals; not yet tried on the air or against the real flmsg / flamp programs. The flmsg checksum's coverage is not documented, so the checker accepts any of six candidate rules until a real message pins it. MT63 is not decoded, and flamp's base-128 / base-256 encodings are not read.
- **FT8 reads DXpedition (Fox) frames (#411, receive half).** When an expedition answers two callers in one transmission (`K1ABC RR73; W9XYZ <KH1/KH7Z> -12`), the FT8 list now shows it as two rows marked FOX; previously these frames were silently dropped. If one half names your callsign, that row turns red and says whether the Fox is confirming your contact or sending you a report. A station sending several FT8 signals at once is marked FOX on its other messages too, and a new Fox chip shows only Fox transmissions. HermitSDR does not work a Fox as a Hound and does not decode SuperFox (its format is not published). A two-caller frame identifies the Fox only by a short hash, so those frames are not sent to PSKReporter or the heard-log export. Tested on generated signals; not yet confirmed on a real DXpedition. See `docs/FT8FoxDecode.md`.
- Ask The Crab can read the Time Signal window ("what time does WWV say", "is my Mac clock right") and the PSK signal browser ("who is on PSK"). Both only report.
- PSK signal browser: three read-only Control API state keys (`pskBrowser`, `pskBrowserSignals`, `pskBrowserCalls`, API revision 5); identified stations appear in live captions; Decode a Recording has a PSK Signal Browser entry; the Operator Manual describes it.
- Stationary SSB stop measurements (10/15/20 seconds): bounded host-timed 5 Hz samples, operator-confirmed/energy-gated activity, active median/linear-power mean/P90/spread and coverage/movement/setup checks. Qualified stop summaries enter receiver-specific map overlays; raw samples and cancelled/insufficient stops remain in journals, CSV and GeoJSON. Optional private local processed-audio WAV excerpts are independent of RF statistics.
- RDF field view with pinned manual capture/tag/antenna controls, explicit target tuning and a TH-D75 27.385 MHz LSB setup preset. Fresh/no-fix/stale GPS status, reported satellite/HDOP diagnostics, a current antenna marker, follow/center controls and saved/gap feedback support mobile surveys.
- Separately qualified IF channel/background spectral contrast within the D75's usable RF window, retained in journal/CSV/GeoJSON. Per-receiver/unit color-scale locks and strongest-recorded-sample selection do not infer an emitter location. Default new-session GPS age limit is 3 seconds, retained as provenance; legacy sessions keep their prior limit.

### Changed
- **Time Signal now decodes WWV / WWVH on a fading signal.** It used to need a minute in which all 60 seconds read perfectly, which short wave rarely gives (operator test, 2026-11-22: a strong 15 MHz signal, no decode). It now combines the last fifteen minutes second by second, so a second that was unreadable in one minute is taken from the minutes where it read cleanly. Expect a first time after about five minutes and a confirmed one a few minutes later; a clean signal still confirms in two. WWVB works the same way. A time is confirmed only when the minute before gave the time one minute earlier, and an unconfirmed time is never compared with the Mac's clock. The window says how many minutes each time was read from and shows a colour legend under the seconds strip. Tested on generated signals only; not yet confirmed on the air.
- **Streaming: keyframes every 2 seconds, whatever the frame rate (#449).** A window delivering 10 frames a second used to get a keyframe every 6 seconds, past YouTube's 4-second limit. A still window, which used to send no video at all, now repeats its last frame five times a second.
- **Streaming: you can see when the upload falls behind.** Each destination shows kbit/s sent, how much is waiting (in seconds of stream) and what was dropped. Video is dropped once about 1.5 seconds is waiting (it was about 7), the log says when that starts and stops, and the picture resumes on a keyframe requested for the purpose. A stalled connection is reconnected after 10 seconds instead of about a minute; a stopped capture or encoder is reported, not reconnected.
- **Streaming: audio never stops.** With the radio disconnected the stream carries silence, and audio no longer comes back behind the picture.
- **Stream-key mode says SENDING, not LIVE**, until a service confirms it. With a Google sign-in saved from account mode, HermitSDR asks YouTube (read-only, switchable) whether the key belongs to your channel and whether it is receiving, and shows KEY NOT FOUND, NO DATA or LIVE with YouTube's Stream Health. Not yet seen on a real YouTube stream: every streaming check ran on loopback, generated frames and constructed API responses.
- TH-D75: after the first connection to a USB endpoint, connecting restores the frequency and mode last used in HermitSDR and tunes the handheld to it, instead of adopting the handheld's knob frequency every time. Receive-only.

### Fixed
- **Ask The Crab now says why a tune fell short.** Asked to tune somewhere the dial cannot go (outside a recording or the Demo band, against the dial lock, beyond the radio or the transverter profile), the crab answered only with where the dial ended up: "Tuned to 14.1539 MHz" for "tune to 6900 kHz" in Demo. The reply now states the frequency asked for, where the dial stopped, the reason and what would let it succeed, and the model cannot narrate over it. Covers tune, nudge, tune back, band, spot, bookmark and monitor requests. The crab's band-plan note for 60 m follows the 2026 rules.
- Transverters: clicking a DX cluster spot, a SignalFind row, a Needed DX or Worked World row, a band-plan spot, a MAGNET channel, a beacon slot or a QRSS / time-signal preset now tunes to that RF through the selected transverter. A frequency outside the transverter's range is refused with a message, and the mode and dial stay put. DX cluster labels on the waterfall sit where the station is, and the frequency dial shows 10 GHz and 100 GHz digits when a transverter needs them (10,368 MHz no longer reads "0368").
- Double-clicking a dial digit to type a frequency no longer nudges the radio when the first click was refused or clamped.
- The S-meter no longer reads high on a very quiet passband (up to 3 dB near −120 dBFS); squelch uses the same corrected level.
- Kenwood CAT and TCI: a client that disappears without closing its connection is dropped after about two minutes instead of holding a slot.
- 3D waterfall: the slow camera drift no longer jumps when the Mac's clock is corrected. Koi, sparkles, the 3D sky and the S-meter shimmer no longer skip once an hour.
- Streaming: connection attempts with no route or an unresolved name fail at once instead of after 20 seconds; a custom ingest URL's query string is sent exactly as typed; stopping an account-mode stream no longer waits up to a minute per YouTube call.
- A clean-looking Time Signal minute with one wrong bit is no longer shown as an unconfirmed wrong time once an earlier minute disagrees with it.
- RDF: GPS freshness is measured from when the fix arrived, not by comparing GPS time with the Mac's clock (a Mac two seconds fast read every fix as stale). A reconnected TH-D75 has GPS sharing switched back on while a session records. The TH-D75 capture restart allowance renews after ten seconds of good input instead of lasting the whole session. SSB stop coverage uses real elapsed time. The strength colour scale no longer stretches a difference under 0.1 dB across the whole range.
- TH-D75 receive mode/filter settings now persist per USB endpoint instead of reapplying first-use FM defaults on every reconnect. The endpoint is not represented as a unique physical-radio serial.
- TH-D75 missing or exact-zero-only USB input no longer looks like valid reception: a bounded watchdog restarts the same input at most twice, then reports an actionable failure. Weak nonzero receiver noise remains valid. The previously observed updater-launch failure still needs live reproduction/acceptance.
- RDF setup selection follows the latest setup independently for every receiver; exploratory IF/RSSI points are distinguished from excluded data. Operator antenna/setup labels split comparison groups.
- GPS parsing rejects estimated/manual/simulated positions, preserves recent GGA rejection across RMC, and expires old satellite/HDOP diagnostics without inventing accuracy in meters.

## [2026.1120_001] — 2026-11-20

USB receivers, GPS and tagged multi-receiver RDF surveys. TH-D75 weather
reception and SDS100 USB control have been exercised on hardware. GPS satellite
fixes, road surveys, RF calibration and packet transmission remain operator
acceptance checks. The iPhone companion requires separate developer installation;
no App Store or TestFlight distribution is provided by this release.

### Added
- The connection panel now includes a visible Uniden SDS100 controls/RDF entry, with passive USB detection and a direct path to its independent scanner window.
- Uniden SDS100 USB receive-control instrument: verified discovery/identity, live scanner status and RSSI/channel/digital metadata, tune/hold and speaker volume/squelch controls, plus an independent RDF snapshot provider alongside the primary receiver. Explicit own/co-located antenna positions, raw RSSI sentinel rejection and separately qualified units preserve map/export accuracy; scanner audio stays on its own speaker. No host USB IQ/audio or software DMR/P25 decoder is implied.
- RDF survey plumbing: default on-demand “Sample here” capture for GPS or manual positions, reusable local speaker tags, per-observation signal references and future voice-analysis provenance fields. Batch snapshots accept up to eight receiver feeds with independent locations and preserve receiver/layer identities; extra physical-radio connection adapters remain future work. Native/offline sample-centered strength overlays, receiver/signal/tag/setup filters and portable GeoJSON export preserve units, quality and calibration boundaries.
- TH-D75 native packet/APRS console: exclusive USB KISS session, AX.25 UI/APRS status composer, 1200/9600 bps radio setup guidance, operator session confirmation, coordinator-gated one-packet ARM/Send, readable received AX.25/APRS with uncompressed station positions, and explicit local JSON/CSV export of retained packets. No automatic retries or beacons; queued transmission and delivery remain unconfirmed. Separate from IF reception and the receive-only TCP KISS server. Hardware transmit validation is pending.

- **Kenwood TH-D75 USB receiver.** Direct USB discovery, verified
  serial tuning, 12 kHz IF capture and image-rejected I/Q for the ordinary
  waterfall, FM/SSB/AM/CW demodulators and recording paths. 15 kHz RF window,
  fixed 48 kHz clock, 20 Hz fine tuning, receive-only command boundary, input
  loss diagnostics and session backlight/receiver-state restoration. USB IF
  levels are labelled dBFS; antenna-power calibration remains unqualified.
- **TH-D75 GPS in RDF.** Explicit per-session NMEA GPS opt-in on the shared USB
  port, checksummed RMC/GGA parsing, invalid/stale fix rejection, local journal,
  map and CSV integration. GPS output/mask restored on stop. Unknown NMEA
  accuracy and IF gain are flagged; actual satellite fixes and road operation
  still require field validation. See `docs/KenwoodD75.md`.


- **RDF session recorder.** Radio → RDF Session records channel
  power, noise estimates, receiver configuration and manual or iPhone positions
  into a bounded local journal. Explicit manual capture, quality flags, setup
  groups, crash-tail recovery, offline measurement map, optional Apple Maps
  tiles, saved-session playback and CSV export. No transmitter identity,
  localization or navigation is inferred. See `docs/RDFSession.md`.

- **iPhone location link.** Radio → iPhone Location starts an
  explicit, session-only TLS pairing listener. The new Hermit Location iOS
  companion discovers the paired Mac locally and shares timestamped GPS fixes,
  reported accuracy, speed and course, with background location during an active
  session and bounded reconnect/send handling. The location link keeps fixes
  in memory and uses no cloud service.
  Invalid, cached, duplicate and stale fixes cannot appear as usable positions.
  RDF Session now consumes these fixes when explicitly recording; navigation
  is not implemented. Physical iPhone pairing, permissions and locked-screen
  continuity still require device acceptance; see `docs/iPhoneLocation.md`.


## [2026.1117_001] — 2026-11-17

Five receive-side additions: an AM co-channel canceller, following an
external transceiver over CAT (panadapter mode), Shortcuts / Siri actions
and an AppleScript dictionary, a receive-only KISS TNC over TCP with 300 Bd
HF packet, and broadcast-FM stereo to the speakers with 15 kHz audio. Also a
batch of follow-ups to the last two releases and fixes from the November
sweeps. No transmit behaviour changed. Every new feature is off until it is
switched on, and has so far been tested on generated signals, simulators or
loopback only; each entry says what is still unchecked.

### Added

- **Broadcast FM in stereo, and with the full 15 kHz.** In WFM the DSP
  popover has a new **Speakers** row with two choices: **Mono / Stereo** and
  **10 kHz / 15 kHz**. Stereo sends the decoded left and right channels to
  this Mac's audio output; 15 kHz plays at a 48 kHz rate so the whole
  programme bandwidth passes instead of about 10 kHz. Both are off until you
  choose them, and with both off the audio is exactly what it was (the same
  generated signal gives sample-for-sample the same output before and after
  this change). Recording, streams, remote listeners, the radio's own audio
  output and the sub-receiver stay mono, as before; the recorder is
  single-channel. Checked on generated FM-stereo signals only: channel
  separation 58 dB or better at 1 and 1.6 kHz and 52 dB at 10 and 15 kHz,
  response flat within 0.02 dB from 100 Hz to 15 kHz, for both 75 µs and
  50 µs. **Nobody has listened to it yet**, and the hand-over between
  speaker routes when a choice changes has not been exercised on a real
  audio device. [Guide](docs/BroadcastFM.md) (#397)
- **Sub-receiver WFM de-emphasis.** A sub-receiver in WFM now uses the
  75 µs / 50 µs choice from the DSP popover instead of always 75 µs. (#397)

- **KISS TNC for packet programs (receive only).** Settings › Station › KISS
  TNC lets APRS and packet software read the packets HermitSDR decodes, the
  way it would from a sound-card TNC: over TCP, in KISS framing, on port
  8001 for 1200 Bd packet and port 8002 for 300 Bd HF packet. Either speed
  or both can run, each with its own demodulator, and the Digital Modes
  window does not need to be open. Programs on this Mac connect to
  127.0.0.1; a separate switch lets other machines on your network connect,
  with no password, to read the same frames. A small monitor under each
  switch lists the connected programs and how many frames were decoded and
  sent. HermitSDR does not transmit packet: anything a program sends to
  these ports is counted as "ignored: transmit not available" and thrown
  away, so an APRS map fills in but beacons, messages and Winlink or BBS
  connections do not go out. Off by default. Tested with generated packet
  audio and test clients on this Mac only — not yet with YAAC, Xastir, Pat
  or a signal off the air; the set-up steps for those three programs in
  `docs/KISS.md` come from their documentation and have not been tried
  (#417).

- **Station Devices → External transceiver: HermitSDR as the panadapter for
  a conventional rig.** Add your transceiver as a station device and its
  dial and the SDR's dial stay together. Choose who leads: the rig (turn its
  knob and the SDR follows), the SDR (click the waterfall or a spot and the
  rig's VFO is set), or both. Four ways to connect: hamlib `rigctld` over
  TCP (run it on a port other than 4532, which HermitSDR's own server
  uses), Icom CI-V, Kenwood / Elecraft CAT and Yaesu CAT on a serial port.
  While the rig reports transmit the SDR's audio is muted and comes back on
  receive. If the link drops, the SDR stays where it was and a grey
  **RIG STALE** badge appears on the frequency scale. For a rig with an IF
  output there is an IF-tap arrangement: enter the IF frequency, an offset
  per mode and whether the IF is inverted, and the panadapter scale is
  relabelled in RF. HermitSDR never keys the rig — it can only read it and,
  when the SDR leads, set its frequency and mode. Wiring for RX-out, a T/R
  switch and an IF tap is in `docs/StationDevices.md`. Off until you add
  and enable a rig. Not yet tried on a real rig or a real rigctld — tested
  against scripted simulators only. Not in this version: with an IF tap the
  main dial and the logbook still show the IF frequency; split is shown in
  the device panel but not as a marker on the waterfall; the Yaesu driver
  cannot tell when the rig transmits (#414).

- **Shortcuts, Siri, Spotlight and AppleScript.** HermitSDR now offers
  actions in the Shortcuts app and an AppleScript dictionary. You can tune,
  set the mode and filter, mute, recall a bookmark or a receive preset, start
  and stop audio and IQ recordings, switch a decoder on or off and save a
  waterfall picture; and you can read the frequency, mode, S-meter, the last
  decodes, the last logged contact, the next satellite pass and the space
  weather for use in later steps. Ten common ones work from Spotlight and
  Siri without building a shortcut ("What frequency is HermitSDR on"). In
  AppleScript: `tell application "HermitSDR" to get frequency of receiver 1`.
  Requests take the same route as the Control API, so the dial lock and the
  limits of the radio or recording hold, and a refusal tells you why.
  Automation cannot transmit — there is no PTT, TUNE, CW or CQ action.
  Settings › Station › Automation can also run a script of yours named
  `qso_logged` each time a contact is logged (off by default). Tested against
  a stand-in radio only: no Shortcut, Siri phrase or `osascript` command has
  been run against the app yet. See `docs/Automation.md` (#415).

- **AM co-channel canceller.** When two AM broadcast stations share a
  channel, **DSP → Co-channel canceller** (AM and SAM, main receiver) removes
  one of them so you can hear the other. It locks to the strongest carrier
  within 100 Hz of the dial, or to one you pick: set an offset, or click a
  carrier in the list it shows. A LOCK lamp, a depth reading in dB and a line
  of text say what it is doing; with no carrier to lock to it passes the
  audio through untouched and says so. The result is brought back to the
  original level, so switching it on and off compares clarity rather than
  loudness. **Width** limits how much of the removed station's audio is
  taken out. It works on live signals, the time machine and recording
  playback. It starts off at every launch and changes nothing while off.
  On generated signals at receive levels (two stations 3 Hz apart, one
  20 dB stronger) the weaker station's audio came out 47 dB better against
  the stronger one's, and a single station dropped by 53 dB. The weaker
  station dips briefly twice per beat between the carriers, and a carrier
  within 1 Hz of the removed one is not rebuilt. **Nobody has listened to
  it on real stations yet**, and real sky-wave fading has not been tried.
  The zoomed carrier strip from the request is not included; the carrier
  list stands in for it. See `docs/AMCochannelCanceller.md`.

### Changed

- **Recording audio no longer writes to disk on the receive thread.** The
  WAV recorder (Record audio, airchecks, voice-activated recording, window
  recordings) now hands audio to a background writer. A slow or sleeping
  disk can no longer stall receive audio. If the disk falls about 22 seconds
  behind, the recording stops with the message "The disk could not keep up
  with the recording." and the file keeps what was written. Files are
  byte-for-byte the same as before.
- **Callsign and grid in Settings ▸ Station, and the QTH grid in SignalFind,
  take effect on Return or when you leave the field** — not on every
  character. With APRS-IS or a spot feed on, typing a callsign used to log
  in again for each letter.
- **Reference downloads have a size limit.** The LoTW user list, shortwave
  schedule, country file, Clublog most-wanted list, FCC AM station list,
  park and summit spots, SignalFind feeds and the assistant's web lookups
  now stop a download that grows far past the real file's size, instead of
  holding all of it in memory.

- **PSK signal browser keeps its list through small dial moves.** A 1 Hz
  step, a RIT change or any dial move smaller than the passband used to
  clear every line. The browser now moves each tracked signal along the
  audio axis by the same amount and keeps its text, callsign and
  demodulator; only a signal the move takes out of the receive filter is
  dropped. A mode change, or a move as large as the passband, still clears
  the list. Tested on generated signals only (#448).
- **MQTT publishing: RTTY, CW skimmer and RDS are now published, and a
  decode flood can no longer drop a logged QSO.** The three reserved topics
  are fed: `decode/rtty` (one message per printed line), `decode/cw_skimmer`
  (each skimmer row as its text changes, at most every ten seconds per row)
  and `decode/rds` (a broadcast-FM station's name and text when they
  change). Logged QSOs have a rate allowance of their own instead of sharing
  the decodes' cap. MQTT publishing is listed in the Features window, and
  while it is on Copy System Information includes one MQTT status line
  (broker address, TLS or not, counters — never the user name or password).
  Still tested against the built-in broker simulator only (#448).
- **Contest call history: dismiss a review mark; quoted fields; Windows
  characters.** Right-click a marked contact in the recent list and choose
  Dismiss review mark once you have checked it (it returns if the
  difference changes; Call history › Show dismissed review marks restores
  them all). A field in double quotes may now contain the separator
  (`"Smith, John"`). A file that is not UTF-8 is read as Windows-1252, so
  names such as Šimon and curly quotes come through instead of control
  codes (#448).
- **Spectrum to logger says what "sending" means.** The status row now
  reads "sending (no acknowledgement in this protocol) to host:port …": the
  N1MM spectrum datagram is one-way UDP, so HermitSDR cannot know whether
  the logger receives it, and a machine that is switched off looks the same
  as success. No liveness check was invented; the row, its hover tip and
  the documentation now say so (#448).
- **Time Signal is in the Operator Manual.** The digital-modes chapter now
  explains the Time Signal window: the stations and their frequencies,
  which mode each needs, what "confirmed" means, and that the clock is
  compared and never set (#448).
- **Control API: the SAM sideband choice.** `setSAMSideband` selects Both,
  Upper, Lower or Stereo and the new state key `samSideband` reports it
  (`apiRevision` 4). The audio sent to the client stays mono (#448).
- **Band plan strip in the View menu and the Control API.** View › Band
  Plan Strip switches the strip on and off without opening the Display
  popover; a Control API client can read it (`bandPlanStrip`) and set it
  (`setBandPlanStrip`) (#444).
- **Voice squelch shows whether it is open.** The VSQ badge in the control
  bar and the console has a dot: green while the squelch is passing speech,
  a dim ring while it is waiting. A Control API client can read the same
  state (`voiceSquelchEnabled`, `voiceSquelchOpen`) (#444).
- **Signal History: pointer readout.** Moving the pointer over the chart
  shows a hairline and the time, level, S-units, noise floor, SNR and SUB
  level under it (#444).
- **Gated recording: the cue's dial and mode are exact.** A cue row now
  carries the dial and mode in force when the squelch opened, even if you
  retuned a moment before; they used to be read once a second (#444).

### Fixed

- **TCI: switching it off now closes its clients.** Turning TCI off (or
  changing its port) could leave a connected program attached to a server
  that no longer answered, because the server was released before its stop
  ran. Found while building the KISS server; fixed with a test that failed
  before the change.

- **OBS: a wrong password is no longer retried forever.** The status reads
  "OBS refused the password — not retrying" until you save the right one.
- **Icecast and Twitch chat reconnect after a refused connection.** A server
  that was restarting, or a name that did not resolve, left both waiting
  until the feature was switched off and on. They now retry on their usual
  schedule.
- **Icecast-compatible servers that answer "ICY 200 OK"** instead of
  "HTTP/1.x 200 OK" are recognised as accepting the stream.
- **A custom streaming URL's query string is hidden in the stream log.** The
  log shows the parameter names only; what is sent to the server is
  unchanged.
- **A failed clip render no longer leaves a broken MP4** in the clips folder.
- **Geology:** a minute shown green in the shelf gutter now always replays,
  including the first, partial minute of a DVR segment.
- **Worked World:** the list no longer goes blank on a later page when
  filters or expiring spots shorten it.
- **Cabrillo export:** a slow preview no longer appears after you changed the
  selection it was made for.
- **Settings ▸ Control API:** a port outside 1024–65535 is replaced in the
  field by the port actually in use.
- **OBS window:** the password tip no longer says "Blank + Save clears it"
  (Save is disabled when blank; Clear removes a saved password).
- **NetSDR clock calibration:** a disconnect during the measurement puts the
  dial back where it was instead of leaving it on the reference.
- **Clublog most-wanted:** a damaged cache file no longer blocks the weekly
  refresh for seven days.
- **Waterfall:** decode sparks, the palette cross-fade and the degauss ring no
  longer stall or replay for a few seconds when the Mac's clock is stepped
  backwards.

- **A sample-rate change no longer adds false sequence errors (ANAN,
  Protocol 2).** Restarting the stream counted one sequence error for each
  running receiver, because a late packet from before the restart was
  compared with the first packet after it. Real loss is still counted. This
  explains only a few counts per restart: the rises of about 1,800 at a
  rate change and about 70 at an independent-receiver Stop / Start seen on
  2026-11-15 are not explained and need the radio (#444).

## [2026.1116_001] — 2026-11-16

Six receive-side additions from the competitor survey: a PSK signal browser,
a time-signal decoder, the panadapter sent to N1MM Logger+, MQTT publishing,
contest call-history files and stereo sidebands in synchronous AM. Also 1 Hz
tuning steps that take effect and a Zero last three digits action. No
transmit behaviour changed. Each new feature has so far been tested on
generated signals or simulators only; each entry says what is still unchecked.

### Added

- **Contest → Call history.** Load an N1MM-format call-history file for a
  contest and the logger fills the empty exchange fields with what that
  station sent before — class and section in Field Day, the zone in CQ WW —
  as soon as you enter the call. Pre-filled values are shown in italic amber
  with a dashed border until you type over them or press Enter to confirm;
  nothing you typed is ever replaced. If what you log differs from the file,
  the contact is marked for review in the recent list. Only what you logged
  goes into the log and the Cabrillo file. Files stay on your Mac and
  nothing is downloaded; **Build from my log…** makes a history file from
  your own earlier contacts. See `docs/Contest.md`.
- **Time Signal** (Decode menu): decodes the standard time stations —
  WWV / WWVH, CHU, DCF77, WWVB, MSF and JJY — into the UTC date and time
  with DUT1 and the leap-second and daylight-time flags. Frequency buttons
  tune each station and mark the one to try first. A noisy or faded minute
  shows nothing rather than a wrong time, and a time counts as confirmed
  only when two minutes in a row agree. The window also shows how this
  Mac's clock compares with the decoded second ("Mac clock is +0.12 s
  (±0.03)") after allowing for the receiver's delay and, with your grid
  set, the distance to the transmitter. The offset is shown only: the Mac's
  clock is never changed and nothing else in the app uses the figure.
  Works on recordings through Decode a Recording. So far tested only on
  generated signals, not on the air; see `docs/TimeSignal.md`.
- **PSK signal browser** (Decode › Digital Modes, PSK / QPSK, the new
  **Browser** switch): every PSK31 and PSK63 signal inside the receive
  filter is decoded at once, one line each, with its audio offset, dial
  frequency, mode, signal-to-noise ratio, quality, IMD, age, callsign and
  newest text — callsigns coloured, CQ in green. Click a line to put the
  single PSK decoder on that signal; the VFO does not move. Up to 24
  signals at a time (about 2 % of one processor core at 24). A callsign
  counts only when the station sent it after `DE` and repeated it.
  Identified callsigns are labelled on the main waterfall (click a label to
  decode there; the panel has a switch for the labels), appear in Needed DX
  as "Heard here", are pinned on the Stations Heard map under a new **PSK**
  layer when the station sent its locator, and — only if PSK Reporter
  uploads are already switched on — are reported there with mode PSK31 or
  PSK63, one report per callsign per upload as before. Receive only; off
  until you switch it on. Tested on synthetic signals, not yet on the air:
  see `docs/PSKBrowser.md`.
- Right-click any of the last three frequency digits and choose **Zero last
  three digits** to clear the Hz portion of the displayed VFO. The same action
  is available in keyboard shortcuts and the tuning-device, MIDI, and Stream
  Deck mapping pickers.
- **MQTT publishing** (Settings › Station › MQTT publishing, off by default):
  HermitSDR can send what it decodes and measures to your own MQTT broker as
  small JSON messages, for Home Assistant, Node-RED, Grafana or a script.
  Topics, each with its own switch: `status` (connected radio, dial, mode,
  band and whether the transmitter is in use; retained, and replaced by
  "offline" when HermitSDR goes away), `decode/<mode>` (FT8, FT4, JS8, WSPR,
  JT65, JT9, Q65, DSC, NAVTEX, SELCAL, DTMF, SAME, APRS, ALE), `spot/needed`
  (Needed DX alerts), `qso/logged` (each logged contact as its ADIF fields;
  off until you ask for it), `telemetry` (S-meter, noise floor, PA
  temperature and current, forward power, SWR), `spaceweather` and `alert`
  (band openings, receive-watch detections). TLS, user name and password
  (the password is kept in the Keychain), QoS 0 or 1, a rate cap, and
  optional Home Assistant discovery for the telemetry sensors. It is
  publish-only: HermitSDR never subscribes and ignores anything a broker
  sends, so nothing on the broker can tune, arm or key the radio. If the
  broker is slow or away, messages wait in a 512-message queue that drops
  the oldest; the receiver never waits for it. Not yet published: CW
  skimmer, RTTY and RDS decodes, and the radio's supply voltage. This first
  version has been tested against a broker simulator only, not yet against
  Mosquitto or Home Assistant — reports welcome. See `docs/MQTT.md`.
- The website has a homepage **Knowledge Base** button and searchable Support
  articles, starting with a guide to setting up and troubleshooting the
  Ulanzi D100H.
  The homepage lists up to four recent articles with their publication or
  update date.
- **Spectrum to logger** (Settings ▸ Station ▸ Logger broadcasts): HermitSDR
  can send its panadapter to N1MM Logger+'s Spectrum Display window, so the
  logger draws the band with its own spots and a click there tunes the radio
  through the CAT server N1MM already uses. Choose the panadapter window,
  the whole receiver span or a fixed band segment, 1 to 10 updates a second
  and up to 2048 points; SUB can go out as a second source for N1MM's
  Radio 2. Off by default, and nothing is sent until you switch it on. The
  status line says when nothing is listening at the destination. The format
  follows N1MM's manual and has **not yet been tried against N1MM Logger+
  itself** — see `docs/LoggerBroadcasts.md` for the setup steps and for what
  is still unverified. (#422)
- **Stereo sidebands in SAM.** The SAM RF sideband control in the filter
  popover has a fourth choice, **Stereo**: the lower sideband plays in the
  left ear and the upper sideband in the right, so interference on one side
  of the carrier sits in one ear. **Swap left and right** reverses them and
  **Width** runs from 100 % (fully apart) down to 0 % (the same audio as
  Both), which helps on speakers. An ordinary AM programme is exactly as loud
  as on Both. It applies to the main receiver on this Mac's speakers and
  headphones, on channels up to 11 kHz wide: recordings, streams, decoders,
  the radio's own audio output and SUB keep the normal Both mix. It plays as
  Both while noise reduction or an Audio Unit insert is on, on wider
  channels, and whenever the carrier is lost. The AM stereo (C-QUAM) channel
  choice is switched off while Stereo is selected. Tested on synthetic
  signals only; nobody has listened to it on air yet
  (`docs/SAMSideband.md`).

### Fixed

- **Streaming log no longer says the stream key is good** when a service
  accepts the publish. A service can accept a publish for a key it does not
  recognise and then show nothing on its dashboard, so the Go Live log and
  the ingest test now say the ingest answered and tell you to compare the
  last four characters of the key with the one selected on the service.
- A 1 Hz tune step now moves the VFO from the panadapter wheel and arrow
  keys, dial digits, step buttons, and hardware tuning controllers. Linked
  VFOs use the same step precision while preserving their frequency relation.

## [2026.1115_001] — 2026-11-15

Eight receive-side additions from the competitor survey: a band plan strip
and RF-anchored notches on the panadapter, a voice squelch, recordings that
keep only the transmissions, a signal-strength history chart, automatic
attenuation that recovers, a contests window and a "heard by" map layer.
No transmit behaviour changed.

### Added

- **Signal History** (Radio menu): a chart of how strong the tuned signal has
  been, from the last minute to the last 48 hours. It plots the S-meter level
  in dBm, the noise floor inside the filter and the SNR, with SUB as a second
  trace when it is on. Frequency, band, mode, antenna and filter changes are
  marked on the chart automatically, and you can stamp your own note
  ("switched to loop"). Drag to select an interval, Shift-drag for a second
  one, and the panel compares their medians and spread — an antenna A/B test
  with numbers. Readings taken while transmitting or overloaded are shaded
  and left out of the statistics. "Log to CSV" writes the readings to a file
  under Documents as they arrive (every sample, 1 s, 10 s or 1 min rows) and
  forces it to disk every 5 seconds, so a crash loses at most that; the chart
  exports as CSV or PNG. Recording starts when the window first opens and
  uses a fixed 1.7 MB of memory however long it runs; logging is off until
  you switch it on. Receive only. See `docs/SignalHistory.md`.
- **Contests window (Log › Contests).** Shows the contests on the air now and
  those starting in the next four weeks, in UTC, with each operating period,
  modes, bands, exchange and a rules link. HermitSDR ships no contest list
  and contacts no contest calendar by default: import an iCalendar (.ics) or
  JSON file you downloaded, and the window shows its source and age. A list
  more than 35 days old is marked unverified and never shown as current.
  "Open in Contest Logger" selects the matching rule set for ARRL Field Day
  and CQ WW DX (SSB / CW). Optional, all off by default: a bell on each
  contest for an in-app reminder before each period starts, an "On now" chip
  in the header, and a feed address you enter yourself (one request per
  Refresh, at most weekly otherwise, to the host shown; nothing about your
  station is sent). Ask The Crab can answer "what contests are on this
  weekend" from the imported list and says how old it is. See
  `docs/ContestCalendar.md`.
- **Heard by: see where your own signal is being received.** A new opt-in
  layer on the Stations Heard map draws every station that reported your
  callsign in the last 15 minutes to 6 hours, coloured by band, with a
  great-circle path from your grid; hover a pin for band, mode, signal
  report, distance, bearing and age. The chart button beside the "Heard by"
  checkbox opens a panel with reporters per band over the last hour, the
  farthest report and best signal report per band, a polar plot of reports
  by direction (handy for judging an antenna), the report list and CSV
  export. Reports come from PSK Reporter (its own switch, "Ask PSK
  Reporter") and from RBN / DX-cluster spots of your callsign on nodes you
  already have connected, which need no extra request. Both switches are off
  by default. When on, one request goes to retrieve.pskreporter.info no more
  often than every five minutes (the interval PSK Reporter publishes; longer
  after an error, and the panel shows how old the data is); it carries your
  public callsign and nothing else. WSPRnet is not queried. Nothing here
  transmits. See `docs/HeardBy.md`.
- **Record only when open** (Radio → Gated Recordings…): audio recordings can
  follow the receiver's squelch instead of running continuously, so eight
  hours on a net frequency, an aero channel or a repeater become a few
  minutes of transmissions. Each one keeps half a second from before the
  squelch opened (the first syllable is not lost) and two seconds after it
  closed; a squelch that reopens inside those two seconds continues the same
  transmission. Choose one compacted WAV with a cue list beside it
  (`.cues.json`: UTC start, length, frequency, mode and peak level per
  transmission) or one WAV per transmission named by UTC, frequency and mode
  (`20261115-031502Z_7150kHz_LSB.wav`). Key-ups shorter than the minimum
  length (1 s, adjustable) are dropped and leave no file. The window lists
  every gated session with its transmissions: play, delete, export the
  selection. An optional limit (number of transmissions, total megabytes)
  deletes the oldest files of the running session first; it is off unless you
  set it. Off by default: with the option off the audio recorder writes
  exactly what it did before. It applies to the next audio recording you
  start from the header button, the File menu, the crab or the Recording
  Schedule, and it needs the squelch on (level squelch, or CTCSS tone squelch
  in FM). Gated files hold the main receiver's audio; the sub-receiver mix,
  sidetone and media decks are not in them. See `docs/Recording.md`.
- **Band plan strip on the panadapter.** A thin coloured strip above the
  frequency scale shows what each part of the band is for: CW, data and
  narrow modes, phone, beacons, satellite and broadcast. Dashed lines mark
  the band edges, and the spectrum outside the amateur band gets a faint
  wash while an edge is on screen. Move the pointer over the panadapter to
  read the segment's name, limits, maximum bandwidth and, in the US plan,
  the licence classes. Small ticks mark the FT8, FT4, WSPR, JS8, SSTV and
  QRP frequencies; click a label to tune there. Plans included: US licence
  classes, IARU Region 1, 2 and 3 (160 m to 10 m) and the long, medium and
  short wave broadcast bands. "Auto" follows the region in Settings › TX
  operating policy. "My class" dims the US segments your licence class may
  not use. Your own segments and spot frequencies go in a `BandPlan.json`
  file; a saved change appears within two seconds and a mistake is reported
  with its line number. On by default; switch it off or change the plan in
  the Display popover. Display only: it does not change what the
  transmitter may do. See `docs/BandPlanOverlay.md`.
- VoiceOver reads the band-plan segment under the VFO, and "Speak full
  status" adds "in the CW segment" (or data, phone, beacon, satellite, a
  broadcast band) while the strip is on.
- **RF notches that stay on their frequency.** Right-click a carrier on the
  panadapter or waterfall and a notch is placed on that RF frequency, shown
  as a shaded bar. Tune, change mode, use RIT or change the CW pitch and the
  notch stays on the carrier; while the carrier is outside the passband the
  notch costs nothing. Right-click the bar for depth (Normal 30 dB, Deep
  50 dB, Very deep 70 dB), width (up to 6 kHz), **Remember for this radio**
  (green bar, saved with that radio's settings and back on the next
  connect), Delete and Delete All in View; drag the bar's handle to move it
  and its edge grips to change the width. The DSP popover has the global
  switch and a count. Up to 32 notches apply inside one passband. FT8, CW,
  RTTY and the other decoders are fed from ahead of these notches in the
  sideband, CW and DATA modes, so a notch never costs a decode ("Decoders
  hear RF notches" in the DSP popover changes that). The main receiver
  only; SUB and the independent receiver windows are not notched. See
  `docs/RFNotches.md`.
- **Voice squelch for sideband and AM.** The DSP popover's Squelch is now
  Off / Level / Voice. Voice keeps the receiver silent until somebody
  talks, whatever the signal level: band noise, static crashes and steady
  carriers do not open it, speech does within about a quarter of a second,
  and a tail time (default 1 s) holds it open between words. It works in
  USB, LSB, AM and SAM, opens and closes without a click, and never touches
  what the decoders hear. Off by default; Level is the squelch you already
  had, unchanged. Hand-keyed CW in the passband opens it and FT8 does not.
  See `docs/VoiceSquelch.md`.

### Changed

- Ask The Crab's band-plan answer for the dial frequency now comes from the
  same lookup as the strip: one line with every licence class that may
  operate there (it used to leave Extra out of some lines), plus the IARU
  plan's segment when an IARU plan is selected and your TX policy's verdict
  when enforcement is on. A band's exact top edge (for example 7300.0 kHz)
  now counts as in the band, as it does for the TX policy ranges.
- Right-clicking the panadapter or waterfall now places an RF notch (above)
  rather than the old audio-pitch notch, and right-clicking a notch opens
  its menu rather than removing it. The old notches are still placed from
  the audio mini-waterfall and still removed by a right-click on their
  purple marker.
- **Auto beside the RF gain slider now comes back.** It used to drop the
  gain 3 dB per overload and leave it there, overwriting your setting and
  the band memory. It now keeps your RF gain as the ceiling and adds
  attenuation on top: 3 dB steps while the ADC OVF lamp stays lit, a hold,
  and after 30 s without overload a return in 3 dB steps every 10 s. A
  signal that hovers at the threshold cannot make it pump: each step back
  that runs into the overload again doubles the next wait, up to 10
  minutes. Moving the slider takes over at once. The attenuation a band
  needed is remembered per band. It holds still while you transmit. Still
  off by default; with it off nothing changes. See
  `docs/AutoAttenuation.md`.
- An **AUTO ATT +N dB** chip appears right of the ADC OVF lamp while Auto
  is on: dim when nothing is added, amber with the amount, red with MAX
  when the radio has no attenuation left. Receive Health names it too.
- The S-meter, squelch threshold, overload mute and the panadapter's dBm
  reference follow each automatic step, so a steady signal reads the same
  before and after.
- Auto runs on its own 50 ms timer and on the overload flag itself, no
  longer on the once-a-second statistics tick, so the first step lands
  within about 150 ms and it keeps working with every window closed.

### Fixed

- Independent receiver windows now say when **Diversity RX** is pausing them
  ("Paused while Diversity RX is on") instead of sitting at "Waiting for IQ".
  Diversity borrows the radio's spare receivers, so a started window keeps
  its slot and resumes when diversity is switched off. Found during the live
  validation of two independent windows on an ANAN-7000DLE (#383: separate
  outputs, a sample-rate change, disconnect and reconnect, retune of one
  window while the other recorded).
- Contests window: the controls stay at the top and the empty-state message
  is centred.

## [2026.1114_001] — 2026-11-14

A neural CW decoder for the receiver and the skimmer, a MUF reading for your
own location, and a seq-err counter you can reset. No transmit behaviour
changed.

### Added

- MUF chip beside Kp and SFI in the header and the console status strip: the
  maximum usable frequency (MUF(3000), MHz) over your station grid, from the
  ionosonde soundings of the past hour. Hover for the highest band below it,
  foF2 and each ionosonde used with its distance and sounding time. It keys
  off the Grid in Settings › Station; "Show MUF for my grid" there switches
  it off. The public ionosonde list is downloaded from prop.kc2g.com every
  15 minutes and blended on your Mac: the grid is not sent. Where no
  ionosonde within 3000 km has reported in the past hour the chip shows a
  dash and names the nearest one, not a number from a different sky. The
  crab's band-conditions answer includes the reading. See `docs/MUF.md`.
- **Click the "seq err" counter to reset it.** The status-bar count returns
  to zero and stays visible as "0 seq err", so a change you make next has a
  fresh reference point. The link keeps its own running total for the
  receive-health and usage figures.
- **The seq-err tooltip says what was lost.** It now reports how many IQ
  packets never arrived, how many arrived late or twice, and how long the
  stream was silent before the most recent break (Protocol 1 and 2).
- **It also warns when the stream needs gigabit.** Above about 80 Mbit/s on
  the wire the tooltip gives the figure. An ANAN at 1536 k with the Super
  Skimmer monitors is about 88 Mbit/s; adding SUB asks for more than a
  100 Mbit/s hop can carry, and the count then climbs by several hundred a
  second (measured 2026-11-14: the stream pinned at 99.3 Mbit/s).

### Changed

- **The CW decoder is now a neural network (hermitCW)**, and it is the only
  one: the envelope decoder it replaces is removed. Same CW toggle, same
  window (Decode › CW Decoder), CW mode only, receive only.
  - The station no longer has to be zero-beat. The decoder starts at the
    receive pitch and follows the keyed signal nearest to it, within
    ±150 Hz, recovering the start of the transmission when it moves. The
    window shows the sending speed and, while following, the pitch found.
  - It copies hand-sent, fading and weak code. On 100 synthetic test clips
    it makes 1.3 % character errors with the receiver on the station and
    1.5 – 2.1 % with the receiver 60 to 120 Hz off. Clean machine-sent code
    copies without error from 8 to 55 WPM (0.2 % at 5, 10 % at 60); the
    network was trained on 5 – 35 WPM.
  - Decoder Activity no longer shows an SNR figure for CW.
- **OmniSkimmer copies every CW signal with the same network.** Each row
  finds the keyed tone inside its 375 Hz channel, waits until there is one
  (a channel of noise or of two RTTY tones stays empty), and decodes from
  there. On the same clips, placed as the skimmer would see them, rows on
  stations the tracker would acquire make 0.6 – 1.9 % character errors; the
  envelope decoder made 67 – 77 % on those hand-timed clips. A row costs
  about 0.4 % of one core (debug build), where the envelope decoder cost
  next to nothing; 64 rows are the limit.
- Characters the network is unsure of (probability under 0.4) are left out.
  That is what noise in a narrow filter produces: 14 a minute through a
  150 Hz filter before, none after, for 0.1 point more errors on the test
  clips.

The network (three convolution layers and three GRU layers, 1.3 million
weights, 5.2 MB) was trained in a separate PyTorch project and runs here in
plain Swift on the CPU. The weights and that Swift are original
HermitSDR work and carry the same terms as the rest of the application.
The error rates were measured on synthetic clips and generated signals.
Scott has since listened to the decoder on real signals and reports the
copy is very good (2026-11-12). On 2026-11-14 it was run on the air on 40 m
and against a three-minute off-air recording of the band beside the decoder
it replaces: both copy the strong stations; the network also copied weak
ones the envelope decoder turned into noise (a W1AW bulletin, a POTA CQ, a
station in fading), wrote less on voice signals in the phone segment, and
took about a sixth longer to process the recording. `docs/HermitCW.md` has the design, the
measurements, the limits, the licence and how to regenerate the weights
(`tools/hermitcw-export.py`, `tools/hermitcw-reference.py`).

### Fixed

- CW decoder: text from a signal you had already left could still be printed
  after switching CW off or retuning while the decoder was busy. Results now
  belong to the stream they were decoded from and stale ones are discarded.
- Decode a Recording, CW: a file that ended right after a character lost that
  character. The decoder now flushes at the end of the file.
- CW decoder: if its network could not be loaded, switching CW off and on
  showed "Listening" for a decoder that could never run. Each new session
  now says why it is unavailable.

## [2026.1111_001] — 2026-11-11

A second full bug sweep and optimization pass, aimed at the parts the
2026.1109 sweeps did not reach: every window in `Views/`, the Metal
renderers and scene shaders, OBS / YouTube / Discord / Social, MIDI, Stream
Deck and Media Deck, plus a deeper pass over app state, the network services
and receive DSP. No transmit behaviour changed.

### Fixed

- Decoders at real receive levels. SELCAL, DTMF and the EAS attention-tone
  detector needed tones louder than about −67 dBFS, which test signals reach
  and an HF signal ahead of the AGC never does; they now decode down to the
  noise. PSK31/63/125 no longer shows lock while printing nothing on very
  quiet audio, and QPSK finds a signal that is off the dial at receive
  level. The ALE monitor no longer misses weak calls in its first minute,
  the ALE skimmer decodes weak soundings, Hell no longer paints the first
  characters of a weak transmission too faint to read, and the CW skimmer
  keeps its sensitivity on quiet bands and with the attenuator in.
- Sub Receiver: the window no longer crashes when SUB is in, or follows a
  main receiver in, WFM.
- Files that could crash the app at every launch or window open no longer
  do: a MIDI mapping file with an impossible channel number, a Stream Deck
  layout with an out-of-range page, band-memory or tune amount, and a Media
  Deck file with an impossible grid size (grid sides are held to 1–32).
- A malformed message from the program on the OBS WebSocket port, or a Zoom
  link with a damaged host name pasted into Meeting Share, could crash
  HermitSDR.
- Receive audio survives an output device (aggregate, Bluetooth) that is
  momentarily unusable during a device change: the speaker engine retries
  instead of the app quitting.
- A MIDI knob assigned to AF volume no longer snaps the volume back to the
  knob's position after you change the volume on screen or from another
  controller; turn the knob through the current setting to pick it up again.
- Replay and Demo Mode: band buttons and spot clicks no longer overwrite the
  band memory of the band the recording sits in; switching VPN Mode or Full
  Experience during a replay no longer shrinks the frequency scale and
  click-to-tune span; opening a recording below 384 kHz with WFM selected
  falls back to FM; a scheduled preset recording is refused while a file is
  replaying; and starting Demo Mode for the first time no longer disconnects
  a radio you connected while the demo band was being generated.
- Quitting during a crab band sweep, or quitting or disconnecting during an
  FM DX scan, no longer saves the sweep's or scan's temporary dial, mode,
  rate and mute as your settings.
- Transverters: a scheduled, broadcast or radiofax tune that the transverter
  profile refuses no longer changes the mode, and Set Frequency starts from
  the frequency the dial shows.
- Recalling a broadcast-FM bookmark on a radio that cannot run WFM is refused
  with the reason, and a bookmark's filter width is held to its mode's range.
- A panadapter ceiling below −115 dB is restored as saved.
- RF Vision no longer keeps out-of-date signal regions after a SUB or
  diversity switch, a stream gap or a memory-budget change ends a rewind.
- Satellite Pass Planner: reopening the window no longer stops Doppler
  tracking in the middle of a pass.
- Received Images: reopening the window no longer shows an empty callsign
  field that erases the saved callsign when you press Set.
- Social: a Mastodon token or Bluesky app password you pasted and used is
  saved when the window closes, not only on Return or Test.
- Stream Deck Setup: the page-name field follows the page after removing a
  page or importing a layout, so renaming no longer hits the wrong page.
- Logger broadcasts: a WSJT-X feed on a multicast group that could not join
  the group at launch (no network yet) now says so and retries, instead of
  looking connected and never hearing Reply or Halt Tx; and a burst of
  inbound datagrams can no longer queue without limit and stall the
  interface.
- DX cluster and APRS-IS reconnect on their own after the server refuses a
  connection (for example while it restarts) or its name does not resolve.
- TCI: connections that never complete the WebSocket handshake are closed
  after 10 seconds, so they can no longer hold all eight client slots.
- Kenwood CAT: when the listener fails, its clients are reported
  disconnected and the client count returns to zero.
- Streaming: a destination whose connection dropped in the instant its first
  video arrived could show as live with nothing being sent; it now retries.
- OBS: a band or mode scene rule is applied again after you switch scenes by
  hand in OBS and then tune back.
- Discord `/signal` and `/status` report the same calibrated S-meter reading
  as the console (they showed the uncalibrated level).
- The co-host answers viewer questions again after the crab's provider is
  switched mid-answer.
- The spectrum trace no longer flares white, or stays white, and the header
  S-meter bar no longer goes dead, when the Mac's clock is set back while
  HermitSDR is running (for example by a time sync).
- Haunted Hollow and Riverbank at First Frost: clouds, mist and the river's
  fine ripples no longer jump to a different shape (the ripples did so every
  40 seconds, the clouds a few times an hour). Some drift speeds changed
  slightly to make that possible.
- Carrier Sleuth removes its working files before it reports an analysis
  cancelled, failed or complete, and working folders left behind by a crash
  or force-quit are removed the next time an analysis starts.
- A repeated JS8 message is no longer listed twice after an older,
  incomplete message expired; a JS8 conversation opens at its newest message.
- The NCDXF beacon history and the FM DX catalog are saved while they are
  being collected, not only on a clean stop or quit; a DSC message received
  just before quitting is kept.
- Times shown in UTC where the window says UTC: Decode a Recording results,
  the Digital Modes spot list, LoTW QSO rows, and the Space Weather daily Ap
  and 27-day bars west of Greenwich.
- Logs that stopped following once full keep scrolling to the newest line:
  the FT8 decode list (with a filter on), Viewer Chat, the YouTube Live and
  Discord diagnostics, and the Ask The Crab transcript while a reply streams.
- Smaller display fixes: the classic control bar's zoom label shows ×1.9
  rather than ×1; the Auto-clips "armed — N s buffered" line counts up; TX
  Meters peak markers fall at their intended rate; the TX passband caption
  shows the real occupied width in DSB, FM and NFM; the Wave Editor and QRSS
  Grabber show their content when reopened; the beacon history's "ago"
  column keeps moving; Station Devices ports read 4533, not 4,533; a
  successful ADIF export is green, not red; the CW decoder window no longer
  offers an Enable button that does nothing outside CW mode; the Trophy Case
  lists the UFO, sasquatch and flying-toaster achievements; LUMEN (lab)
  playback keeps its pacing after Stop then Play.
- VoiceOver: the FT8 transmit audio-offset slider and the bookmark delete
  buttons are named correctly.

### Performance

- Receive DSP costs about 19 % less per block at every sample rate (USB at
  384 kHz: 30 → 25 µs per 5 ms block; at 1536 kHz: 115 → 93 µs), with
  bit-identical audio and waterfall on a real 40 m recording.
- The network thread hands IQ packets to the DSP queue 4× faster at 384 kHz
  and 11× faster at 1536 kHz, and IQ recording interleaves samples about 3×
  faster.
- Choosing a living-scene palette (Aquarium, Night Garden, Deep Space,
  Haunted Hollow, Riverbank, Midnight Noel) no longer stalls the display
  while the scene loads; it is built in the background and appears a moment
  later. A 3D or Niagara waterfall under a living-scene palette no longer
  blurs the whole picture every frame for an effect it does not show.
- Windows that redrew far more often than they changed: the Multimeter on a
  steady reading, the FT8 map button, the time-machine button and JS8
  Conversations on every decoder update, the Control API settings pane and
  web console ten times a second with TX disarmed, the Wave Editor thirty
  times a second while paused, and the arcade overlay at 60 frames per
  second for one lightning-watch chip.
- Lists searched once per update instead of three or four times, including
  while you tune with the window open: MW Stations, Shortwave Schedule, the
  DSC panel and JS8 search. The bookmark list is filtered only while its
  popover is open.
- SignalFind parses spot times directly instead of building two date
  formatters per spot, removing a hitch on every 30-second refresh.
- The ALE heard log is written in the background once per burst, not in
  full on every decoded word.
- The OBS and Viewer Chat windows no longer query the Keychain several times
  a second while open.
- Waterfall Studio no longer re-decodes the capture on every mouse move of a
  crop or annotation drag; Carrier Sleuth's dB sliders no longer queue a
  full-resolution render per tick; the Feld Hell preview is drawn from one
  rasterization instead of one per pixel.
- Downloaded update archives are deleted after installing instead of
  accumulating in Application Support.

## [2026.1110_001] — 2026-11-10

The receive-side, interface and performance findings left open by the
2026.1109_002 bug sweep (#401), each fix pinned by a regression test where
the code is in the test package. No transmit behaviour changed.

### Fixed

- The S-meter can no longer crash the app. A corrupt recording or a
  misbehaving source that delivered a not-a-number or infinite sample made
  every S-meter readout trap; the reading is now always a real number
  within −120…+60 dBFS, on the main, SUB and independent receivers.
- QSO uploads: the upload outbox no longer fills up for good. After 10,000
  lifetime uploads every new contact was refused with "Upload queue full";
  the oldest finished receipts (accepted, already present, cancelled) now
  make room. Waiting and failed uploads are never dropped.
- QRZ confirmations: a QRZ logbook with more than 50,000 records is now
  downloaded to its end. If a download has to stop early it says
  "incomplete", keeps the last-sync date where it was, and the next
  Download continues where the applied part ended.
- Contest: the Cabrillo export opened from the Contest window now contains
  exactly the contacts the score counts. It used whole UTC days, so
  contacts logged the same day before the start or after the end were
  exported but not scored.
- DXpedition calendar: notes containing a Unicode line or paragraph
  separator (common in pasted text) no longer produce an .ics file the app
  cannot read back, and one malformed event in the afu.tools feed is
  skipped and counted instead of failing the whole refresh.
- Logger broadcasts: with a multicast WSJT-X address HermitSDR no longer
  reads back its own datagrams, so the "in" count and the receipt line
  show other programs only. A feed that could not open at launch is
  retried after 2, 5, 15, 30 and 60 s instead of staying failed.
- WSPR, JT9, JT65 and Q65: a slot that was still being decoded when you
  stopped, restarted or retuned the decoder (or moved the replay
  position, or changed the Q65 sub-mode) is now thrown away instead of
  showing up as a spot in the new session. Retuning JT65 or Q65 in the
  middle of a slot no longer shifts the rest of that slot seconds early;
  the part already gone is treated as silence, so the remainder decodes
  with the right DT or not at all.
- RSID: two mode identifiers sent at the same time on different audio
  frequencies (more than about 176 Hz apart) are now both reported. The
  second one used to be ignored while the first was being confirmed.
- Flex: a very long reply from the radio, such as the full meter list, no
  longer drops the connection. Control lines up to 1 MB are accepted;
  before, anything over 8,192 bytes ended the session.
- NetSDR: at the 2 MHz span, a network dropout of about 4 to 5 seconds no
  longer ends in "No NetSDR I/Q data has arrived". The stream picks up
  again when the packets return instead of being discarded as late.
- Hermit Remote: a shack radio whose sample rate cannot be relayed is now
  refused with a message naming the rate, instead of the client reporting
  "malformed WELCOME". No supported radio produces such a rate today.
- TCI: if the TCI listener fails, its clients are now closed and counted
  out properly, and the server stops polling for them. Commands and
  replies are also delivered strictly in the order they were sent.
- OBS overlay: a browser or program that asks for a page, snapshot or
  audio segment and then stops reading is disconnected after 30 seconds,
  so it can no longer hold one of the 16 connection slots indefinitely.
  Live streams are not affected: a paused audio player stays connected
  and skips ahead to current audio when it resumes.
- IQ recording: when a recording stops because the disk is full, the
  reported length now matches what was saved. It used to count one
  buffer (up to 65,536 samples) that never reached the file.
- SDRplay: the "is the SDRplay API installed" check can no longer hang
  on a system tool that never finishes; it gives up after 5 seconds.
- Disconnecting clears the broadcast-FM display. The last station's RDS
  name, RadioText and the stereo lamp used to stay on screen with no radio
  connected.
- The Decoders…, local-clock settings and VFO B popovers opened from the
  black tuning strip now follow the chosen palette instead of the strip's
  fixed dark look — readable text and normal button faces in the Light
  palette.

### Performance

- The Stations Heard map redraws only when a heard grid, path or APRS
  station changes, not on every character a CW, RTTY or other decoder
  prints.
- The console's VOX rows no longer redraw at the S-meter and transmit-meter
  rates. Display only: VOX behaviour and its settings are unchanged.
- The FM DX catalog window sorts the catalog once per change instead of
  several times a second during a scan.
- The local-clock settings popover no longer rebuilds its 400-entry
  time-zone list every second while it is open.
- Contest logging: Super Check Partial suggestions are computed once per
  keystroke instead of twice, and the search through a large MASTER.SCP is
  faster. The suggestions are the same.
- MW Stations search is lighter on each keystroke: call signs are prepared
  once when the station list loads. Results and their order are the same.
- The APRS-IS feed updates its packet count and rate together, halving the
  redraws each packet caused in Settings and on the Stations Heard map.
- NetSDR: the receive path no longer allocates memory for every data packet
  when resampling to the chain rate (about 15,600 allocations a second at
  the widest span). Received samples are bit-for-bit the same.
- Q65: the receive front end no longer shuffles its filter history for
  every audio sample. Same decodes, bit for bit, at about two thirds of
  the front-end CPU cost.
- Riverbank at First Frost and Haunted Hollow: the scene artwork is now
  prepared in the background instead of inside the first frame, removing
  most of the stutter when the theme first appears. The trees, animals and
  lanterns appear a moment after the sky and water.

## [2026.1109_002] — 2026-11-09

A bug sweep and performance pass over the whole application after the
2026.1109_001 batch: nine parallel reviews (new receive features, mesh and
SignalFind, audio and noise reduction, radio protocols, rendering and
recording, engine and state, network servers, digital decoders, views), each
fix pinned by a regression test where the code is in the test package. No
transmit behaviour changed; transmit-path findings are filed for review.

### Fixed

- **ML (RNNoise) noise reduction now works at receive level.** The reducers
  run ahead of the AGC, where receive audio is 60–110 dB below full scale
  (measured on a 40 m Hermes-Lite 2 recording: band noise −103 dBFS, SSB
  speech −73 to −80 dBFS), and RNNoise's features are absolute: it removed
  no noise there and could attenuate a weak voice. The audio is now
  level-shifted by an exact power of two around the network; on the same
  recording the pauses drop 29–57 dB with under 1 dB of loud-speech loss.
- DeepFilter: moving the strength or post-filter control no longer dips the
  audio, and a fragment of pre-transmission audio is no longer replayed at
  unkey. (Known limitation, unchanged in this release: DeepFilter's
  silent-frame gate skips signals below roughly S8. Lifting it showed the
  model cutting band-limited SSB speech by 11–16 dB, so that change waits
  on a listening test.)
- Auto-notch catches a carrier in about 0.1 s after it is switched on or
  after unkeying, instead of up to a second on weak signals.
- A misbehaving Audio Unit insert that emits a non-finite sample can no
  longer leave receive audio dead until the next transmission.
- **FM DX Scan** can be started again after a scan has stopped (it needed a
  relaunch), the catalog's "fresh" highlight ages out during a running
  scan, and the table stays responsive with a large imported station table.
- **SDRplay RSPdx:** the app no longer quits if the SDRplay helper exits
  while a command is being sent to it; one helper crash counts once, so the
  full relaunch budget and back-off are used. A dial above 54 MHz (FM
  broadcast, VHF) is restored after relaunch and reconnect instead of
  snapping to 54.000 or 61.440 MHz.
- **FlexRadio:** a single dropped network packet no longer clears the
  time-machine history or resets FT8 timing; a sample-rate change during an
  over or a tuner cycle no longer leaves the receiver silent until
  reconnect; and per-radio settings no longer become read-only for every
  radio after a Flex session (affected installs recover on the next launch).
- Rewinding with the RF time machine and then retuning, changing rate or
  reconnecting no longer leaves FT8, JS8, WSPR, JT9, JT65 or Q65 decoding
  against the old rewind.
- JS8: a 15-second slot is no longer thrown away when its last audio block
  arrives a fraction of a second after the slot boundary.
- **Station Devices / Meshtastic:** nodes without a valid clock keep
  updating battery, voltage and sensors, and a position packet no longer
  makes old telemetry look fresh.
- **SignalFind:** the Quick Log sheet no longer resets while spots arrive or
  the VFO moves; watch-list spots that arrived while the table was paused
  are reported to the mesh on resume.
- DX Cluster: spots from nodes that end lines with bell characters keep
  their time and grid.
- QSL sync: eQSL, QRZ and LoTW downloads with Latin-1 accented characters
  import; a contact cancelled just as its upload starts is no longer sent.
- Kenwood / PowerSDR CAT: a burst of commands arriving together is answered
  in full instead of with a single `?;`. The CAT and TCI servers pause a
  client that floods commands and close one that never reads its replies,
  instead of growing memory.
- Diversity "Find null" enables as soon as Diversity RX is on and stops when
  the transmitter keys; radiofax timed capture follows its switch and plan
  edits at once; the Performance plan table, Digital Mode Check and Band DVR
  timeline update with the change that caused them.
- Cancelling a NetSDR clock measurement puts the dial back and cancels on the
  first press. Clicking the bandscope above 30 MHz tunes there.
- A Crab band sweep stops when the radio disconnects or a replay starts and
  can no longer leave a radio's saved settings on a sweep stop. The detected
  CTCSS tone clears on disconnect. A saved co-host setting no longer touches
  the Keychain at launch.
- JS8 messages and received pictures from the last seconds before quitting
  are saved. Logger broadcasts report an accurate dropped-datagram count.
- Display: the Receiver panel zoom shows fractional zoom (×1.9 no longer
  reads ×1); volume percentages round instead of truncating; the WFM filter
  width reads "200 k" instead of a clipped value; the Frequency colors
  popover is readable in the Light palette.
- **Crashes fixed:** the frequency display with a transverter profile that
  maps the dial below 0 Hz; CAL PROFILE when a row or the draft goes away
  under a field being edited; a malformed APRS item report or NMEA sentence
  (off the air or from APRS-IS); opening an I/Q WAV whose name carries a
  date in non-ASCII digits; an auto-clip render over a row with no finite
  bins; malformed numbers in cty.dat, the SOTA feed, the NOAA flare list,
  JS8Call API replies, a QRZ reply, a CHIRP CSV and a Crab recording
  request.

### Changed

- Lower CPU on the receive path: Protocol 1 / Hermes-Lite 2 packet decode
  (1.40 → 0.18 µs per datagram), the noise blanker and lightning-watch
  detector (about 45 % less at 1536 kHz), the SDRplay helper and client IQ
  framing, NetSDR per-packet allocations, and OmniSkimmer GPU staging.
- Lower CPU on the network side: Hermit Remote IQ, TCI audio, Control API /
  web console audio (encoded once per frame, not once per listener) and
  RTMP chunking. Wire formats are byte-identical.
- Save Buffer no longer stalls the receive thread at 768/1536 kHz; Band
  Geology history loads and saves more than ten times faster.
- Less main-thread work: SignalFind and DX Cluster publish once per batch,
  idle one-second ticks no longer republish unchanged state, the per-radio
  settings catalog is written only when it changed, and the waterfall
  marquee resolves its font once instead of every frame.

## [2026.1109_001] — 2026-11-09

### Added

- **FM DX Catalog and band scan** (Radio menu; the list button beside the
  WFM chips). A persisted catalog of every broadcast-FM station whose RDS
  has been decoded, keyed by channel and PI — PS and the PS variants seen,
  RBDS call sign, PTY, RadioText with history, TP/TA, first / last seen,
  times seen, last / best channel level, BLER, free tag — most recent
  first, 5,000 entries (oldest-last-seen evicted), JSON under Application
  Support, CSV export, double-click to listen in WFM. **FM DX Scan** mutes
  the speakers, switches the RSPdx to 1536 kHz WFM and parks its centre on
  successive spans, running seven 200 kHz channels (thirteen on the 100 kHz
  raster) through a parallel channelizer — frequency shift, 95 kHz
  low-pass to the 384 kHz IF, discriminator, one RDS decoder and a
  channel-power meter each — per 1.5 s dwell (1–5 s), so the Americas
  band is swept in 15 hops ≈ 25 s; hops tune through the normal path as
  the deliberate `fmDXScan` source, the scan stops on manual tune, mode or
  rate change, disconnect, TX arm or Stop, and restores frequency, mode,
  sample rate and mute. Locals are told from DX by persistence (present in
  ≥ 80 % of the last 20 complete passes, after five) and optionally by
  distance: a home from a US ZIP code (bundled public-domain Census ZCTA
  centroid table, `docs/licenses/ZCTA-Gazetteer.md`) or a grid, against an
  operator-imported FM station CSV (header CSV or the FCC FM Query pipe
  layout; never downloaded), with a hide-within-N-miles filter. A station
  new to the catalog or back after six hours is highlighted, toasted and
  offered to the mesh as the new **FM DX** Meshtastic alert kind.
  Synthetic-fixture tests cover the seven-channel decode within one dwell
  (power within 0.01 dB), the worker's settle and rate guards, catalog
  merge / sort / eviction / persistence / CSV, the local heuristic, ZIP
  centroids and great-circle distance, station-table parsing and the hop
  sequencer (`FMDXScannerTests`). `docs/FMDXScanner.md`. First live run
  (Boston, RSPdx): 26 stations in 3 passes within 90 s, ≈ 25 s per pass;
  because a 1.5 s hop rarely hears all four PS segments, the catalog now
  keeps each station's PS / RadioText segments and completes them across
  hops and passes (partial names shown as `WB·R····`), and an optional
  **Adaptive** dwell leaves a hop early once every carrier has a complete
  name or no RDS after 0.6 s.
- Satellite Pass Planner: **Import TLE…** predicts passes natively (#319,
  first two scope items). A clean-room near-Earth SGP4 propagator (WGS72
  constants, Vallado, Crawford, Hujsak and Kelso 2006) reads a local
  two-line element file with checksum verification, rotates TEME states
  through IAU 1982 sidereal time into the Earth-fixed frame and produces
  topocentric azimuth, elevation, range and modeled range rate for a WGS84
  observer taken from the station grid center (or coordinates entered in the
  sheet). Passes are found by 10 s elevation sampling with bisection-refined
  rise and set and a golden-section peak, within the importer's bounds (16
  satellites, 70–150 min periods, eccentricity ≤ 0.2, 1–72 h, 256 passes,
  1 MiB). The result is stored exactly like an imported plan, so the sky
  plot, Doppler preview and transponder catalog work unchanged, and the
  element provenance reads file name plus import date. Deep-space objects
  are refused with a reason; the Skyfield converter remains the alternative.
  Verified against the nine near-Earth cases of the published SGP4
  verification set (`Tests/DSPTests/Fixtures/SGP4`).
- **Commands from the mesh and mesh nodes as station devices** (#156,
  phase 2). With the new **Mesh commands** toggle on (off by default, its
  own one-time confirmation, never restored on without it), a text that
  starts with `!` from a node on the operator's allowlist (node ids; empty
  = nobody) is parsed by the viewer-chat command gate and carried out
  through the receive-only executor viewer chat already uses — tuning via
  the Control API's `.remoteClient` source, so dial lock, history and CAT
  semantics match: `!freq 7.074 lsb`, `!mode`, `!band 20m`, `!zoom`, plus
  read-only `!smeter`, `!status`, `!decodes` and `!help`. Every transmit
  word (`!ptt`, `!tx`, `!tune` without a frequency, `!arm`, `!drive`,
  `!power`, …) is refused with a reply and has no action by construction;
  tuning is refused while the transmitter is armed or keyed; broadcast
  texts are ignored unless **Accept broadcast commands** is on; strangers
  and the node's own echoes are ignored silently. Each command gets a short
  reply to the sender node on the inbound channel through the phase-1 link,
  sharing its token bucket and session cap but counted apart (received /
  executed / refused / ignored, replies sent / dropped), and the window logs
  time, node, text and outcome. Allowlist edits take effect for the next
  text. Nodes heard by the monitor also appear as display-only devices
  under Station Devices — battery, voltage, temperature, humidity,
  pressure, hourly rain, SNR, hops and last-heard, every reading with its
  age and a STALE chip after an hour — with no interlock, inhibit or
  control coupling. Settings persist per station profile. Loopback fixture
  node emitting FromRadio texts and telemetry, gate, counter, persistence
  and transmit-probe tests. See [docs/Meshtastic.md](docs/Meshtastic.md).
- **Alerts to the mesh** (#156, phase 1): the Meshtastic window can hand
  short alert texts to the connected node, which transmits them on its LoRa
  channel so an operator in the field reads them on a phone. Wired events:
  the lightning-static warning, crab watch fires, Receive Watch recipe
  detections, SignalFind spots whose callsign, park/summit reference or
  program is on an operator watch list, and Needed DX alerts. One line each
  with a UTC HH:MM stamp, ≤ 200 bytes cut on a UTF-8 boundary, to every node
  or one chosen node, channel index, optional ACK request. Everything is off
  by default behind a master toggle with a one-time confirmation; alerts go
  only while a monitor session is open (never queued across reconnects), one
  message per 30 s with a burst of three, a 200-per-session cap with a
  visible notice, and sent / dropped counters plus the last line in the
  window. Settings persist per station profile; the master toggle is never
  restored on without the confirmation. Receive side only — nothing here
  touches the HF transmitter, and inbound mesh texts are never treated as
  commands (phase 2 stays in #156). Loopback fixture node, golden-byte,
  truncation, rate-limit, session-cap and watch-list tests. See
  [docs/Meshtastic.md](docs/Meshtastic.md).
- Satellite Pass Planner: **live Doppler receive tracking** (#319, third
  scope item). Select a pass, confirm the nominal downlink (seeded from the
  local transponder catalog) and press **Track**: VFO A follows the predicted
  downlink about once a second — `nominal × (1 − ṙ/c)` plus the operator's
  nudge — propagating the imported elements with the native SGP4 model
  (plans imported as JSON interpolate their stored looks). Retunes are
  skipped inside a 20 Hz hysteresis, the dial is mapped through the active
  transverter profile with range refusals before anything moves, and Track
  may start two minutes before AOS (**Waiting for AOS**). Tracking stops by
  itself at LOS, on disconnect, on ARM, when the dial is tuned outside the
  passband (smaller moves become the kept nudge), when the elements pass the
  14-day stale threshold or on Stop, and it is never persisted. Receive
  only: no PTT, TX frequency, split or transverter TX offset is touched. New
  `TuningSource.satelliteTracking` names the path through the dial-lock
  gate. ([docs](docs/SatellitePassPlanner.md#live-doppler-tracking))
- Live wideband broadcast FM (#121): a **WFM** receive mode with a 200 kHz
  channel (100–300 kHz) on a 384 kHz IF, a ±75 kHz discriminator whose
  composite multiplex feeds a 19 kHz pilot PLL, 38 kHz L−R stereo decode
  with mono blend on a weak pilot, 75 / 50 µs de-emphasis (default by the
  Mac's region, switchable in the DSP popover) and L+R mono into the
  speaker path; the decoded left / right pair is published for a later
  two-channel output (the receive chain is mono today). The offline RDS
  decoder now runs live on the multiplex: station name, PI (RBDS call
  sign), programme type by the RDS or RBDS table, RadioText, TP/TA,
  music/speech and the station clock appear as chips beside the decoder
  row while WFM is selected and clear on every retune. WFM is only offered
  when the connected radio tunes above 64 MHz (or a receive transverter
  profile reaches the band) and streams at 384 kHz or more; a CAT or
  bookmark request elsewhere is refused with the reason, and the sound-card
  decoders are gated off with a receive-health explanation. Synthetic
  multiplex fixtures pin separation, SNR, pilot lock time, mono blend,
  de-emphasis against the analog curve and live PS / RadioText decode;
  `docs/BroadcastFM.md` is the operator guide. Hardware validation on an
  RSPdx is still owed.
- Add a fourth receive noise-reduction mode, **DeepFilter** (#299, the top
  public request for "premium" neural NR): the pretrained DeepFilterNet3
  network (Schröter et al., MIT / Apache-2.0 code and weights — nothing from
  WDSP) exported to three streaming Core ML models and driven by a native
  Swift feature pipeline (960/480 Vorbis STFT, 32 ERB bands, five-tap deep
  filter, upstream local-SNR staging) over the same ×4 bridge RNNoise uses.
  Selectable next to Spectral / RNNoise / Adaptive on main and SUB, in the
  `N` key cycle, presets and crab flags; a strength slider caps the
  attenuation and an optional perceptual post-filter is off by default. A
  bounded worker owns the models, so the DSP thread never waits on
  inference, overload degrades to a plain delay and a missing model passes
  audio through with a status line. Adds ≈31 ms of delay (RNNoise ≈11 ms).
  Every DSP stage is pinned against the upstream Python package and the
  Core ML models against PyTorch (< 5e-6); the offline A/B numbers in
  `docs/DeepFilterNet.md` are synthetic-fixture metrics, not listening
  acceptance, which is still owed.
- **HermitSDR Camera** (#147): the virtual camera is now a real macOS Camera
  Extension embedded in the app (`Contents/Library/SystemExtensions`), so
  OBS, Zoom, Meet, FaceTime and QuickTime can select "HermitSDR Camera" and
  see a HermitSDR window — the waterfall, a decoder or the whole console —
  at 1280 × 720 or 1920 × 1080, 30 fps. Activation happens only on the
  operator's **Activate** click (one-time approval in System Settings ▸
  General ▸ Login Items & Extensions; never at launch); the window shows
  needs-approval / active / restart-required / failed-with-reason, opens
  System Settings for you, and counts frames sent and dropped while
  publishing. Clients see a dark "No signal" card whenever nothing is being
  published. The extension accepts frames only from the HermitSDR app it
  shipped in (same bundle identifier, HermitSDR's team signature); the Dev
  build carries its own `com.hermitsdr.app.debug.camera` so it never
  collides with the installed app. Video only. The release pipeline builds,
  signs, notarizes and verifies the extension with the app
  (`tools/verify-camera-extension.sh`); the app can install it once releases
  are signed with the System Extension provisioning profile
  (`HERMITSDR_CAMERA_PROFILE`), and says so in the window until then.
  [Operator guide](docs/VirtualCamera.md).
### Removed

- Remove the CRT Glass waterfall effect (barrel distortion, scanlines,
  aperture mask and grain); saved preferences that had it on are ignored.

### Changed

- Internal refactor, no behaviour change (#60): the transmit-drive register
  decision, the open-collector outputs (band value, key-down latch, TUNE
  pulse) and the aircheck WAV logger left `RadioEngine` for three small
  compiler-checked `Sendable` services (`TXDriveResolver`,
  `OpenCollectorOutputs`, `AircheckLogger`), each with a fixture that pins
  the engine's previous call sequence against a recording link. The engine
  keeps every call site and the single link write, so MOX / drive / OC
  ordering on the wire is identical; `RadioEngine.swift` goes from 2,822 to
  2,719 lines and its ratchet in `DocsConsistencyTests` drops to 2,750.
  `docs/ConcurrencyOwnership.md`, `docs/StateOwnership.md`.
- The Thanksgiving dynamic underlay is a new scene, **Riverbank at First
  Frost**, replacing the flat Harvest Vortex mandala. A slow river through
  sugar maples at peak colour under a moon that rises, crosses and sets twice
  an hour; a true planar reflection of sky, moon, trees, fire and roosting
  birds, bent by the current and broken by rings where leaves land; five
  parallax planes with atmospheric perspective; mist in two layers, breath
  fog and a first frost on the near bank; leaves that fall, land and drift
  downstream; a campfire whose light moves on the canopy, the water and every
  silhouette; and wildlife with behaviour on the scene clock — a deer family
  (jointed, hooves planted) that drinks, watches the passing lantern canoe and
  bolts at the beaver's tail slap, a heron that crosses the moon, and six
  turkeys that fly up one by one at dusk to roost. Built with the Haunted
  Hollow's techniques (Core Graphics drawings baked into a distance-field
  atlas on selection, released on deselection); settings, persistence and
  Midnight Noel are unchanged, with the layer switches remapped (atmosphere →
  mist/frost, centerpiece → reflection and moon, ornaments → wildlife,
  particles → leaves and sparks, surprises → canoe and heron flights).
  `docs/HolidayUnderlays.md`, `docs/RiverbankArtwork.md`.

### Fixed

- Auxiliary-window close-out for the Aether UI sweep (#160): every one of the
  99 windows reachable from the menu bar was opened in an isolated Demo
  build, shrunk to its minimum, set to 820 points and read through
  accessibility, in Aether Dark and Light. Fixed what that found: the RTTY
  decoder, Carrier Sleuth, QRSS Grabber, Radiofax Schedules, Needed DX,
  Stations Heard and ALE Monitor control rows wrapped labels into vertical
  text or overflowed the window at their minimum widths (they now reflow
  onto a second line, like the SignalFind header); SignalFind's "Hide WKD
  B/M" wrapped at 960 points; the Deep Space, Night Garden, Haunted Hollow,
  Riverbank and Midnight Noel settings windows could be shrunk until every
  control was hidden (scroll area now keeps a 300-point floor); the ALE
  Monitor's minimum height let the window hide the top of its content;
  Virtual Camera's window minimum (470) was narrower than its view (520) and
  clipped the first line; Console Layout Presets showed a blank panel on a
  fresh install (now says no layouts are saved yet); the About window's
  e-mail link had no accessible name. Keyboard pass: Escape dismisses sheets
  and the Set Frequency dialog without muting the receiver, Tab reaches the
  EQ faders and arrow keys step them. `docs/AetherConsole.md` "Close-out
  2026-11-09" records every window and size checked.

## [2026.1108_004] — 2026-11-08

### Added

- Add the **SignalFind** window (`Log ▸ SignalFind`), a native SwiftUI CW, SSB
  and Digital spot aggregator combining POTA, SOTA, WWFF, Spothole supplemental
  outdoor programs and live DX Cluster / RBN feeds with per-tab source and band
  filters, pause/resume queue, worked-before and award-reference badges from
  the QSO Log, click-to-tune in frequency and mode, an optional MapKit spot
  map with a great-circle path arc from the station QTH, NCDXF beacon schedule
  strip, upcoming activation alerts, recent tunes and quick-log contact entry.
  Feeds are off until enabled; enabling the built-in cluster connections sends
  the station callsign to NC7J and RBN to log in, and the window says so. An
  existing `~/.signalfind` profile is offered as an explicit import, never
  applied silently. Feed bodies are capped at 8 MiB and malformed rows are
  skipped without dropping valid spots. Quick Log keeps digital contact modes
  (FT8, FT4, RTTY, PSK, JS8) separate from the receiver's tuning mode in ADIF.

### Fixed

- Keep the **SignalFind** header readable at the default window width: the
  panel chips and actions move to a second row when one row cannot hold every
  control, instead of wrapping labels into vertical text.
- Add dual vertical scales and a series legend to **Space Weather ▸ Kp & A**,
  and align threshold annotations on **X-ray** and **Particles** inside the
  plot area.

## [2026.1108_003] — 2026-11-08

### Added

- Offer the FLEX-8400 transmit path on every supported FlexRadio model (FLEX-6300, 6400/6400M, 6500, 6600/6600M, 6700, 8400M, 8600/8600M) running SmartSDR 3 or later: USB, LSB, AM, FM, NFM and DAX digital modes with microphone or Input Mixer audio, ANT 1/2, radio-limited drive, native TUNE and two-tone. These radios follow the FLEX-8400 contract on assumption and are labelled TX ASSUMED until a dummy-load session confirms them; the radio's reported power ceiling, antenna, mode, slice rate, interlock owner and a finite TX timeout are still verified before and during every over.
- Follow the DAX TX slice rate the radio reports: 24 kHz slices are decimated as before and 48 kHz slices are fed directly, with the matching packet class and pacing.
- Add CW transmit on FlexRadio: the radio keys its own carrier from HermitSDR's keyer, paddles, keyboard and CAT `send_morse`, with the radio's break-in turned off for the over, its pitch and speed set from the keyer, MOX held by the transmit coordinator and HermitSDR's own sidetone kept. Assumed from the SmartSDR API documentation, not yet bench-validated.
- Add live FlexRadio transmitter telemetry: forward and reflected power, SWR and PA temperature from the SmartSDR meter stream drive the console power/SWR meters, the TX window cells, the PA temperature cell and SWR protection during a Flex over, with no calibration required.
- Add FlexRadio TX relay control: the OC output matrix's transmit row drives the radio's TX1/TX2/TX3/ACC TX relay enables (OC1–OC4), written only on change, read back, and restored on disconnect.
- Add FlexRadio antenna tuner support: ATU TUNE and ATU BYPASS in the TX controls with the radio's tuner status, shown only when the radio reports an internal tuner and gated like TUNE.
- Add FlexRadio transmit filter programming: voice and data overs set the radio's TX filter from the selected TX profile passband, verify the read-back and restore the previous edges on release.

### Fixes

- Bench 2026-11-08 on the FLEX-8400: write the TX relay enables after the transmit slice is on its band (SmartSDR stores them per band) and restore that band's values before the slice is removed; stop waiting for a `break_in` status echo the radio never sends, which delayed every CW over by 1.5 s; keep per-band `interlock band` tables apart from the live interlock; give status read-backs 1.5 s instead of 300 ms and name the read-back that failed.

### Development

- Add `tools/flexradio-tx-bench.py`, a command-line dummy-load bench that drives the production Flex link (TUNE, two-tone, voice tone, CW, ATU) and prints the radio's meters, and `HERMITSDR_FLEX_TRACE=1` to log every SmartSDR command, reply and status line.
- Run CI, Extended and Release on the self-hosted macOS runner again; the GitHub-hosted runner stopped every job at start on the account's spending limit.
- The TX preflight probe accepts `--model`, and the Flex loopback smoke adds FLEX-6600 voice on a 48 kHz slice and FLEX-6300 TUNE on SmartSDR 3.

## [2026.1108_002] — 2026-11-08

### Added

- Add a receive-only FlexRadio preview for the FLEX-6300, 6400/6400M, 6500, 6600/6600M, 6700, 8400M, and 8600/8600M. The preview uses SmartSDR LAN discovery and one DAX IQ receiver on ANT 1 at 48, 96, or 192 kHz. Physical validation on the additional radios is pending.
- Require the SmartSDR control connection to confirm the discovered model before opening an IQ stream. Transmit still requires a FLEX-8400 with SmartSDR 4.3.16.42034.

## [2026.1108_001] — 2026-11-08

### Added

- Add FLEX-8400 transmit controls for USB, LSB, AM, FM, NFM and DAX digital modes on SmartSDR 4.3.16.42034. Supports microphone and Input Mixer, ANT 1/2, radio-limited drive, native TUNE, and an SSB two-tone test.

## [2026.1107_006] — 2026-11-07

### Added

- Mix up to eight running apps with separate input meters, faders and mutes. Blend them with the microphone using its own fader and mute.
- Start and route selected app audio with one button in TX Controls.

## [2026.1107_005] — 2026-11-07

### Development

- Add an offline two-window receiver check for tuning, audio routing and WAV isolation.

## [2026.1107_004] — 2026-11-07

### Fixes

- Prevent NetSDR discovery’s first timer tick from crashing at startup.
- Close ALE watch folder handles after macOS finishes canceling the watch.
- Clarify that the rotator driver is available and physical motion still needs on-site validation.

## [2026.1107_003] — 2026-11-07

### Development

- Give RF Vision compiler-checked ownership of its worker state.

## [2026.1107_002] — 2026-11-07

### Added

- Log completed satellite contacts explicitly and show their grid coverage separately.

### Fixes

- Show when App level is off and identify the capture meter as a reading before gain in TX Controls.
- Wait for an independent receiver’s WAV to finish saving before starting another recording from that window.
- Keep an ALE recording when the watched path changes during decoding.
- Update the rotator guide to reflect its release and remaining physical acceptance.

## [2026.1107_001] — 2026-11-07

### Fixes

- Prevent a Swift Charts trap in Space Weather’s Particles plot with a positive logarithmic domain and one sample per timestamp and energy.

## [2026.1106_002] — 2026-11-06

### Added

- Open independent receive windows on supported Protocol 2 receivers.
- Preview IC-7610 LAN receive, including audio and scope, and monitor Meshtastic
  nodes over TCP or USB. These integrations still need broader hardware checks.
- Preview satellite Doppler and transponder mappings, and add explicit Hamlib
  rotator point and stop controls.
- Inspect recorded RDS and stereo FM, channelize offline RX-888 captures, and
  inspect Ozy, RX-888 and Saturn hardware or firmware data offline.
- Check Metis application gateware size, checksum and block layout, and
  simulate its bootloader exchange offline.

### Fixes

- Bound video and RTMP buffering, tighten camera shutdown, and reject oversized
  offline transmit-latency imports.

### Performance

- Reduce receive tone processing and sample-buffer copies, and move optional
  mixer diagnostic recording off the audio callback.
- Reduce CPU use in the 2G ALE tone detector, including the wideband skimmer.

### Development

- Exercise portable HPSDR reception, Control API relay security, FreeDV and
  neural noise reduction offline. Qualify synthetic media transfer for WHIP.

- Make updater, Feld Hell ownership, offline decode pause, shared-program,
  transmit lease expiry and discovery lock tests less sensitive to hosted runner scheduling.
- Update the Worked World and SUB receiver smoke tests for the rotator and independent receive windows.
- Give the Control API loopback fixture time to verify complete audio and spectrum frames on hosted runners.
- Inspect IC-7610 LAN scope captures offline during receive integration.
- Run contributor CI and release automation on GitHub-hosted macOS runners
  and document the reviewed pull request workflow.

## [2026.1106_001] — 2026-11-06

### Added

- Discover and receive from the FLEX-8400 over SmartSDR DAX IQ. The first
  receive profile uses one stream at 48, 96, or 192 kHz on ANT 1. It feeds
  the live waterfall, Mac audio, decoders and IQ recording. (#47)

### Development

- Exercise the Flex receive link in CI with simulated SmartSDR traffic and
  provide an isolated native receive qualification tool. (#47)

## [2026.1105_002] — 2026-11-05

### Added

- Run offline SSB profile experiments from an agent-authored recipe and export
  level-matched clips and measurements.
- Record and export recent waterfall, spectrum, link and audio diagnostics from
  the Performance window.
- Scan saved IQ with a declarative receive recipe and export signal evidence
  for agent review. Include a shareable HermitSDR lab skill.
- Share receive and transmit settings, offline SSB experiment metrics, marked waterfall
  diagnostics and completed receive-watch summaries with local MCP clients.
  Each share is explicit, expires and can be revoked.
- Preview receive watch recipes on saved IQ and run them on the live receive
  span. Optional local IQ excerpts capture the start of a detection.
- Compare up to four decoder trials on a recording and export the resulting
  transcript, decoded messages and session evidence.
- Compare exported TX latency maps and loopback runs, and analyze synchronized
  stereo reference and return recordings with optional calibration. (#25)
- Manage DXpedition plans in UTC, compare them with log and cluster evidence,
  and refresh the afu.tools calendar on demand. Plans can be exchanged as JSON
  or iCalendar files. (#315)
- Import HF path prediction tables alongside observed cluster activity and
  export point-to-point inputs for a separately installed P.533 solver. (#314)
- Merge Field Day position journals into a club scoreboard, sync them with an
  encrypted private-LAN host, and export a read-only page for a browser or TV.
  (#317)
- Plan true short- and long-path antenna bearings from grid locators and
  request a read-only rotctld position. (#320)
- Import station-specific LEO satellite pass predictions, with UTC windows,
  orbital element provenance and a sky plot. (#319)
- Audition agent-authored SSB recipes in the app, including optional
  parametric EQ and single-band compressor settings.
- Review waterfall timing near a marked incident and reopen saved cases
  directly in the Performance window.
- Create and edit receive watch recipes locally, open saved session reports,
  and compare decoders on the selected interval of a recording.
- Decode RDS station metadata from an offline FM multiplex WAV or HermitSDR
  IQ recording. (#121)
- Select multiple MIDI controllers and learn device-specific controls, so two
  controllers can use the same channel and control number independently.
  Route lamp updates to the paired device and preserve shared keying mappings.

### Fixes

- Localize menu titles, key commands, Set Frequency and radio connection labels
  in 40 locales, with English as the default. Wrap longer connection labels
  onto two rows. Accept regional decimal separators and Unicode digits when
  tuning.
- Ask The Crab reviews the configured SSB transmit audio chain without
  changing radio settings. Advice requests cannot run control setters.
- App Audio distinguishes waiting, silence and signal. Route selection
  checks the process launch identity as well as its PID. (#329)

### Performance

- Keep AppKit responsive when all Metal staging buffers are busy. The
  waterfall drains pending rows on subsequent frames and records skipped
  draws in the flight recorder.
- Average FFT bins in reusable storage and rotate only emitted spectrum rows.
- Save waterfall zoom once the glide settles, and sample CPU and GPU usage
  without enumerating threads or copying the GPU registry.
- Coalesce history resize requests and release obsolete Metal shift storage.

## [2026.1105_001] — 2026-11-05

### Fixes

- Show whole seconds in the console clock and avoid recursive native slider
  sizing. Use one scrollable tuning bank at a time to reduce console layout work.

### Performance

- Limit the spectrum persistence texture and decay pass to the part of the
  display that draws the spectrum trace.
- Use Accelerate's in-place transform for receive-side RSID detection.
- Decimate remote spectrum rows on the Control API server queue, freeing
  the receive DSP thread to return as soon as it hands off the row.

## [2026.1104_001] — 2026-11-04

### Fixes

- Updater rollback smoke waits up to four monotonic seconds for its exact
  acknowledged child to exit before asserting absence. It sends no extra
  signal, retains all acknowledgement/stage/recovery assertions, and leaves
  the production helper and frozen startup-health timeout unchanged. (#334)

### Engineering

- Extracted the receive decoder fleet and raw-demod dispatch into independent,
  compiler-checked `DecoderEngineService`; the engine retains compatibility
  accessors and session-generation admission. (#60)
- QRSS analysis now owns its non-Sendable FFT/filter/history state through a
  compiler-enforced worker gate, separate from its bounded audio inbox. Frame
  callbacks run after releasing gates. SDRplay helper pipe lifecycle uses a
  typed closed-state gate, with compiler-checked Sendable conformance. The
  unchecked-conformance ceiling falls from 48 to 46. (#61)
- Added actual-process updater acknowledgement/exit and helper-channel tests,
  decoder-fleet isolation/corrupt-input tests and QRSS concurrency stress.
  Extended sanitizer jobs include the new ownership fixtures. The broader
  architecture and concurrency issues remain open.

## [2026.1103_001] — 2026-11-03

### Features

- **HermitSDR Tab Audio**: a Chrome 116+ extension captures the selected tab on
  another LAN computer and streams 48 kHz mono audio into the native TX chain.
  Uses the existing TLS Control API, HMAC pairing, local ARM and per-session
  TX approval, with tab gain, local monitoring, peak meter and explicit Stop.
  Available as an unpacked-extension ZIP beside the DMG; setup in
  `docs/BrowserTabAudio.md`. The receive-only Web console is unchanged. (#333)
- **No remote stream duration limit**, as requested by the operator. Removed
  the Control API's former 60-second voice/program cutoff; neither the server
  nor extension imposes a timed cutoff or silence/VOX duration cutoff. Lease,
  audio-stall, ownership, session and transmitter protection remain active;
  loss/refusal never auto-reconnects or re-keys. The separate, explicitly
  requested TUNE test tone retains its requested completion time.

### Fixes

- Tab capture rejects delayed end/start callbacks from previous captures, so
  an old stream cannot stop its replacement after a manual reconnect.
- Control API client disconnects now remove their session TX approval and
  notify the remote TX owner immediately, matching server-initiated closure.
  The wire lease remains the independent fallback for a stalled UI.

### Verification

- Extension protocol/worklet and failure/cancellation fixtures; real unpacked
  Chrome tab capture, gain and Stop cleanup on a synthetic-tone tab; production
  TLS server and remote TX controller with inert coordinator ports and synthetic
  PCM; simulated four-hour host renewals pin the absence of a duration cap.
  The Chrome fixture waits for committed navigation before requesting its
  temporary tab grant, including in launch-agent CI. Physical cross-LAN capture
  and dummy-load RF remain operator acceptance.

## [2026.1102_002] — 2026-11-02

### Features

- Log → QSO Log → **Confirmations…**: LoTW, eQSL and QRZ Logbook
  confirmations reconciled against the log as a dry run first. Tolerant
  matching on call, band, mode family (USB/LSB → SSB, MFSK/FT4 → FT4) and
  time, strict at the document's own precision (second, or minute for eQSL's
  HHMM) or loose inside a configurable ±N-minute window, with the own-station
  check; every unmatched record says why (no contact, band / mode / station
  differs, time off by N min with the nearest contact named, ambiguous) and
  every field disagreement is a visible conflict that is never overwritten.
  Apply records each source in its own ADIF fields (`LOTW_QSL_RCVD`,
  `EQSL_QSL_RCVD`, `QRZCOM_QSO_DOWNLOAD_STATUS` + `APP_QRZLOG_STATUS`, with
  dates and provenance), fills only empty geography, is idempotent, and a
  coverage summary counts confirmations per source, band and mode. LoTW
  downloads incrementally (`qso_qslsince` from the last applied sync, the
  report's `APP_LoTW_LASTQSL` as the next cursor, per account); eQSL inbox
  and QRZ `FETCH` downloads run only with upload credentials already in the
  Keychain, otherwise import the exported file. The QSL column, filter,
  Awards and Statistics gain eQSL / QRZ / Any source; the LoTW window's
  strict fetch is unchanged. (#323)
- New radio family: **SDRplay RSPdx** over USB, receive only. A signed
  `HermitSDR SDRplay Helper` embedded in the app bundle is the only process
  that loads SDRplay's API 3.15 library (its hardened runtime allows the
  external library; the app's does not), enumerates and drives the radio and
  streams I/Q to the app over a versioned pipe protocol. Discovery lists
  "SDRplay RSPdx <serial>"; with the API missing, the plugged-in RSPdx still
  appears and says what to install. Chain rates 48 kHz – 1.536 MHz from one
  3.072 MHz ADC clock; Settings ▸ SDRplay RSPdx: antenna A/B/C, LNA state
  with the specification's per-band gain-reduction table, IF gain reduction
  with AGC, HDR mode below 2 MHz (fixed centres, digital shift; rates up to
  192 kHz), bias-T on ANT B behind a confirmation, AM/FM and DAB notches, IF
  bandwidth, helper diagnostics (API version, gain readback, dropped samples).
  ADC overload lights the header lamp. The profile is receive-only by
  construction (no ARM, PTT, TUNE or drive). First hardware run recorded in
  docs/SDRplay.md. (#332)
- Painless SDRplay API dependency: one availability probe (library, `pkgutil`
  receipt, `com.sdrplay.service` daemon, helper hello) shown in Settings ▸
  SDRplay API with Check again; an "SDRplay API required" sheet wherever an
  RSP meets a missing API (connect-sheet row, a once-per-launch toast with an
  Install… action, Settings) with "Install for me…", "Open SDRplay download
  page" and "Not now". The assisted install downloads SDRplay's installer
  (20 MB cap, timeout, progress), verifies the filename, Developer ID
  Installer signer "SDRplay Limited (2J9W5H85P2)" and Apple notarization
  before anything runs (mismatch → file deleted, download page opened), hands
  the package to the macOS Installer so SDRplay's licence and the admin prompt
  are seen by the user, then waits up to ten minutes for the service and
  reconnects. Fixture-tested with injected downloader, verifier, opener and
  probe. (#332)

### Documentation

- `docs/QSLSync.md` (mirrored): sources and the exact documented queries,
  the per-account ledger and cursor rule, matching rules, what Apply writes,
  where confirmations show, and the fixture validation. (#323)

### Tests

- `QSLReconciliationTests` (anonymised LoTW / eQSL / QRZ fixtures: strict and
  loose matching, midnight, window edges, ambiguity, duplicates, conflicts,
  per-source fields, idempotence, coverage text) and `QSLSyncProtocolTests`
  (exact requests, eQSL link safety, QRZ unwrapping, loopback HTTP server for
  the LoTW cursor, the eQSL two-step and QRZ paging); awards per-source
  confirmation cases. (#323)

### Changed

- Move the engine-side receiver bank — the sub-receiver (RX2) chain with its
  DSP configuration, mixed / separate-device audio routing and meter delivery,
  the Super Skimmer monitor decode chains, and the diversity steering weight —
  out of `RadioEngine` into a compiler-checked `Sendable` `ReceiverBankService`
  behind a narrow `ReceiverBankPort` (3,340 → 2,978 engine lines; the line
  ratchet drops from 3,400 to 3,050). Behaviour is unchanged: the engine keeps
  thin forwards only where the link or the live IQ graph is touched (stream
  restart and receiver count, RX2 NCO, diversity DDC mode and weight write,
  monitor DDC configuration), the keyed-mute edge still freezes the SUB chain
  and blanks its audio/meters, and the lock and queue inventories are
  unchanged. (#60)

## [2026.1102_001] — 2026-11-02

### Fixes

- Name the NetSDR frequency-calibration Store / Restore buttons and both
  confirmation alerts' Write / Cancel buttons to accessibility, so an
  accessibility client can tell the write from the cancel (the 2026-10-07
  live session found them unnamed). The in-app lock text and refusal now
  say the hidden `netsdrCalibrationWrites` default gates writes, instead
  of "until validated on a NetSDR" — it has been. (#142)
- A Media Deck pad whose output device disappeared stayed "Playing" with no
  sound for the rest of the session: the pad's engine now observes
  `AVAudioEngineConfigurationChange`, re-validates the bound device and output
  format behind the AVFAudio exception guard, restarts where it left off when
  the device is still there, and otherwise stops the pad, shows it as failed
  and logs why. The failure also releases the pad's TX program ring and Auto
  PTT like any other stop. (#309)
- Manual-host aliases slipped past the per-radio instance locks: `anan.local`
  and its IP address, or an empty MAC, could open the same radio in two
  station instances. The lock identity now resolves a typed hostname to its
  addresses (bounded, about one second, on a detached thread) and locks the
  name, every canonical address and the MAC when known, so aliases of one
  radio collide. (#309)
- Remove the images a Zoom/SIP caller heard in the "Radio receive audio" return:
  the 12 kHz receiver mix now reaches the 48 kHz return through a 256-tap
  polyphase interpolator (flat to about 5 kHz, images at least 60 dB down,
  2.7 ms filter delay) instead of a linear ramp. (#328)
- Start the receive return smoothly: playout waits until one receiver block plus
  10 ms is queued and then plays whole blocks only, so the receiver's bursty
  block clock no longer pads partial blocks with silence at start-up or at
  every block boundary. The steady return cushion is about 55 ms. (#328)

### Documentation

- `docs/JS8Conversations.md` (mirrored): the JS8 Conversations window, the
  inbox rule, message status badges, the JS8Call grammar sources
  (`varicode.cpp` command / checksum tables, `mainwindow.cpp` buffering,
  relay and store-and-forward handling, the `♢` display glyph) and what the
  slice leaves out. (#324)
- State the NetSDR calibration truth in `docs/RadioProfiles.md`: measurement
  available in every build, storing to the radio requires the hidden
  `netsdrCalibrationWrites` default (write path validated live 2026-10-07 on
  MC000359, 79,999,494 Hz, +0.29 Hz residual), REF LOCK status needs a unit
  with the reflock option (the lab unit reports none). Corrected the model's
  "loopback only" comment and the wave3 handoff header. (#142)
- Record the verified 2026.1101_001 publication, integrated transmitter boundaries,
  exact-source CI/native/sanitizer receipts, public hashes/clean scan, mirror/site
  synchronization, issue disposition and updated isolated Dev/cleanup handoff.
- `docs/ConcurrencyOwnership.md` opens with the measured 2026-11-02 inventory
  (44 unchecked / 153 locks / 62 queues / 52 timers / 230 unsafe-or-mmap
  references), per-domain counts, the converted types and the status of the
  lock-order assertion and virtual-radio TSan items; `CLAUDE.md` gains a
  "Threading model" section. (#61)
- Add `docs/WeakSignalParity.md`: a verified RX / native-TX / external matrix
  for FT8, FT4, JS8, WSPR, JT65, JT9, Q65, Feld Hell and the absent MSK144,
  FST4/FST4W and FT2 (name-only or zero occurrences), feasibility notes with
  reusable components, licensing and size estimates, and a recommended order
  starting with an FST4W receive-only spike; linked from DigitalModes.md and
  mirrored (#326).
- Describe the Media Deck output-device-loss behaviour and the hostname/IP
  alias rule for radio ownership across station instances. (#309)
- `docs/HL2IOBoard.md`: IO Board wiring, SPE Expert CAT settings (YAESU
  FTxxxx 2007+, 19200 baud), detection and troubleshooting; the HL2 I2C
  bridge frame layout and its sources. (#331)
- Add the Received Images operator guide. (#268)
- Document Input Mixer strip-LED feedback in `docs/MIDIController.md` with the
  KORG parameter-guide source for LED Mode = External and the factory CC scene;
  the nanoKONTROL2 sheet and manual no longer say mixer LEDs are unsupported. (#307)

### Changed

- `BookmarkScanMeter`, `AudioDiagnosticJournal` and `LogbookStatisticsEngine`
  are compiler-checked `Sendable`: the scan meter's single slot is the state of
  one `OSAllocatedUnfairLock` (`withLockIfAvailable` keeps the DSP writer
  drop-never-wait), the journal's bounded inbox and queue-owned session history
  are two typed locks with disk writes after the copy-out, and the statistics
  engine's cache lock already held every mutable field. No TX type changed. The
  audited `@unchecked Sendable` inventory falls from 47 to 44. (#61)
- Move the engine-side recording domain — IQ `.hiq` recorder, demod WAV
  recorder, RF time-machine history ring and epoch, Band DVR store and enable
  flag — out of `RadioEngine` into a compiler-checked `Sendable`
  `RecordingEngineService` (3,466 → 3,313 engine lines). Behaviour, file
  names, the `RecordingEnginePort` contract and the live-only DVR/recorder tee
  rules are unchanged; the engine keeps thin forwards only where the IQ graph
  must be rewired. (#60)

### Tests

- `JS8MessageAssemblerTests` drive the assembler with hand-written frame
  sequences — heartbeat / CQ, queries and replies, a checksummed multi-frame
  `MSG`, a missing middle frame (partial, bad checksum), a 10-fragment
  message, two interleaved stations, relay paths and `MSG TO:`, group calls,
  HEARING / ACK / NACK, compound callsign frames, stale expiry and orphan
  continuations; `JS8ConversationCenterTests` cover threads, inbox and
  roster, base-call and group membership, duplicate and replay handling,
  stale expiry and the bounded JSON persistence round trip. (#324)
- `DocsConsistencyTests` ratchets the `@unchecked Sendable` count with the audit
  script's pattern against a recorded ceiling (44) and fails when it rises;
  checked-`Sendable` compile guards and concurrent stress tests cover the three
  converted types (2,000-operation journal storm, 256 cross-revision statistics
  requests on 16 threads, the existing 40,000-operation meter slot storm). (#61)
- TCI IQ: rate negotiation and its ignore-and-read-back rule, the stream
  rate plan against every HPSDR rate, framer decimation at every rate pair
  (tone level and frequency, header fields, packet counter, partial packets,
  a mid-stream rate change), the 2.1 header counter bytes, the IQ mailbox,
  and a loopback WebSocket client that negotiates 96 kHz from a 192 kHz
  receiver, decodes the frames, stops reading to count dropped frames, and
  sees the baseband tap released on `iq_stop` and on disconnect (#125).
- Media Deck output recovery: departed device, invalid format, thrown and
  raised-NSException restarts, notification delivery on the main actor and
  observer cancellation; radio lock identity with a fake resolver, slow
  resolver bound and literal canonicalisation. (#309)
- HL2 I2C bridge framing, IO Board register map across band edges, detection
  / coalescing / reconnect scheduler, and the production P1 connection against
  the virtual radio: probe then one five-write burst per tune, nothing when off
  or undetected, filter-board and LNA registers still cycling. (#331)
- Cover the KPA500 codec byte for byte (band table, `^WS`/`^VI` implied
  decimals, fault numbers), the driver against a simulator through the pure
  session and the real serial transport on a pseudo-terminal, band follow,
  operate/standby, fault → inhibit, and disconnect handling. (#112)
- Add `RecordingEngineServiceTests` (standalone service with a private DVR
  store and scratch folder: start/tee/stop/rotation, WAV lifecycle, epoch
  transitions, time-shift clamping, save/excerpt export, DVR roll/delete) and
  a `RadioEngine.swift` line-count ratchet in `DocsConsistencyTests`. (#60)
- Pin the receive-return interpolator (image rejection, passband flatness,
  group delay, block invariance) and bursty-delivery playout (prompt start,
  gap-free waveform, bounded queue, clean re-enable). (#328)
- `MixerLampFeedbackTests` pin the nanoKONTROL2 S/M/R table against the presets'
  M buttons, the changed-lamps-only diff, the explicit resync on connect, silence
  with the layout off or unknown, and the document field's round trip; the
  Input Mixer MIDI smoke covers the sheet opt-in through the production
  mapping controller. (#307)
- APRS-IS (#325): exact login line and filter clauses, `# logresp` /
  refusal / banner parsing, TNC2 lines to packets, an in-process loopback
  server that checks the client sends exactly the login line and nothing
  else even while packets flow, reconnect with backoff after the server
  drops the socket, the single-write source guard, settings persistence,
  and RF/Internet tagging with cross-feed duplicate folding in the APRS map
  store.
- `ContestRulesTests`: Field Day and CQ WW scoring vectors from the published
  rules (points per mode and continent, same-country 0 points yet a
  multiplier, per-band / per-band-and-mode dupes, power multiplier, zones +
  countries per band), exchange validation, the ADIF fields a contest QSO
  carries, the Cabrillo lines the exporter writes for both contests, contest
  selection by `CONTEST_ID` and period through the country file, legacy header
  decoding and the Super Check Partial parser. (#316)
- `WebConsoleTests` pins the waterfall palette export (bounded, falls back
  to the default), that the page's embedded default is the same table and
  its LUT interpolates like the renderer (JavaScriptCore), and that the
  WebGL2 path, 2D fallback, context-loss handlers and `data-renderer` are
  present with no dynamic code; `tools/web-console-smoke.sh` runs headless
  Chrome with SwiftShader WebGL2, reads a synthetic spectrum row back from
  the GPU canvas, forces a context loss and restore, and opens a second
  `?renderer=canvas2d` tab that must still draw. (#91)

### Features

- **JS8 Conversations** (Decode menu): the native JS8 decoder's frames are
  assembled into JS8Call-style messages — heartbeats and CQs, directed
  `FROM: TO text`, multi-frame continuations closed by the last-frame bit,
  relays (`A>B>C` paths), `@ALLCALL` / `@GROUP` calls, `MSG` / `MSG TO:`
  store-and-forward, `SNR?` / `INFO?` / `GRID?` / `HEARING?` / `QUERY` and
  their replies, `ACK` / `NACK` and `HEARING` lists, with the CRC-16/KERMIT
  checksum of buffered commands verified and stripped. The window shows
  threads (you ↔ station, overheard pairs, one per group) as timestamped
  bubbles, an inbox of traffic to your call, its base call, a relay or
  `MSG TO:` destination or your groups with an unread badge, a heard roster
  (grid, last S/N, heartbeat and message counts) and search; each message
  carries complete / missing-frames / missed-start / bad-checksum / stale and
  REPLAY status. Settings › Station gains a **JS8 groups** field. History is
  bounded (2,000 messages, 512 stations) and persisted in the support folder.
  Read-only — composing, queued transmit and multi-speed decoding are later
  slices; the MAGNET HF transmit path is unchanged. (#324)
- **CHIRP channel import / export** (#321). Bookmarks read and write CHIRP's
  generic CSV (the 21-column `Location … DVCODE` file CHIRP's File → Export
  writes and every CHIRP driver imports). **Import CHIRP…** in the star
  popover parses the file off the UI and shows a preview sheet before anything
  is stored: rows read / skipped, channels to add, exact duplicates skipped,
  same-frequency-and-name conflicts with Keep mine / Replace / Add both per
  row or for all, and a lossy report listing every row and field that a
  memory cannot hold (DCS codes, reverse squelch, mismatched cross tones,
  Skip, Power, D-STAR fields, digital-voice and approximated modes, snapped
  tones, truncated names). Frequency, Duplex / Offset (stored as a signed
  transmit offset and duplex word — never used to key or tune), Tone / TSQL /
  Cross tones onto the one CTCSS tone with its encode and squelch flags, Mode
  (FM / NFM / AM / USB / LSB / CW / DIG and the documented approximations) and
  Comment → notes all map; Replace keeps the memory's identifier and position
  so scan lists survive. **Export… → CHIRP CSV** writes the whole library or
  the displayed results with CHIRP's own formatting (six-decimal MHz, `88.5`
  tones, `023` / `NN` defaults, CRLF, minimal quoting) and reports the fields
  with no CHIRP column; a 20-row repeater / simplex / split / DCS / airband /
  DMR / D-STAR fixture round-trips byte-for-byte for every representable row.
  `docs/CHIRP.md` documents the mapping. Repeater-directory search is not part
  of this: it needs a licensed data source.
- **TCI server: receiver IQ stream** (#125). `iq_samplerate` (48, 96, 192 or
  384 kHz per client, the TCI 2.1 set; an unsupported value is ignored and the
  current rate read back), `iq_start:0` and `iq_stop:0` stream the receiver's
  complex baseband — the whole sampled span centred on the `dds` frequency,
  as the radio or a replay delivers it, before the receiver's filters and the
  time machine — as TCI binary frames: stream type 0, float32 interleaved
  I/Q, two channels, 2048 complex samples per packet, the 2.1 packet counter
  in the header. The client's rate is reached from the radio's by the
  receiver's own /2 decimator cascade; a radio slower than the request
  streams at its rate and the header says so. Each client has a bounded
  16-packet queue fed through a 64-block mailbox that never blocks the DSP
  thread; a slow reader loses the oldest frames, counted in Settings beside
  the audio drops, and the baseband tap exists only while a client streams.
  Settings ▸ CAT shows the IQ client count. Everything transmit-side stays
  refused exactly as before. `docs/TCI.md` documents the stream, its rates,
  format and limits; verified with the loopback client, not yet with a
  skimmer.
- Add WAZ (the 40 CQ zones) to the Awards window, its summary CSV, the log
  statistics window (CQ zones table, chart, card and CSV) and the crab's
  award_progress tool. An explicit ADIF `CQZ` wins and an invalid one is listed
  as unresolved; otherwise the zone is inferred from the installed country file
  with its per-prefix zone overrides (W6 and VE7 → 3, VK6 → 29) and counted as
  inferred. IOTA, formal VUCC rules and satellite credit remain documented
  follow-ups pending organizer confirmation. (#322)
- **Parks & Summits** (Log menu): POTA and SOTA activators on the air now,
  from the public `api.pota.app` activator feed and the SOTAwatch v3 feed —
  opt-in, both polled every 90 s with ETag / If-Modified-Since revalidation,
  fixed GETs with no station data sent, bounded to 400 rows, deduplicated by
  activator + reference + band and aged out after an hour, with per-source
  health. Columns: age, program, activator, reference and park/summit name,
  kHz, mode and a worked-before badge from the logbook (same activator at the
  reference, or the reference under another activator; multi-park values and
  /P calls match); filters for program, band, mode group and not-yet-worked.
  A row click tunes VFO A exactly like a cluster spot and stages a
  one-contact hunt: the next contact with that activator — the hunt strip's
  quick log, QSO Log ▸ Add… (prefilled) or any other quick log — carries
  `POTA_REF` / `SOTA_REF`, while `MY_POTA_REF` / `MY_SOTA_REF` stay empty
  unless the operator's own activation references are set in Settings ▸
  Station (new fields; then stamped on every logged contact). The draft is
  taken exactly once, so a hunt can never leak into the contact after it.
  The four fields join the contact editor and round-trip through import,
  edit, export and the online uploads; Cabrillo is untouched. No TX path is
  involved; the app does not submit to the program databases.
  `docs/ParksAndSummits.md`. (#318)
- HL2: write the transmit frequency to the N2ADR IO Board over the Protocol 1
  I2C bridge so an amplifier, antenna switch or transverter wired to the
  board follows the dial — e.g. an SPE Expert on the board's serial port.
  Off by default (Settings › Radio › N2ADR IO Board band-follow); detects the
  board (0x41 reads 0xF1), reports its firmware, writes 0x1D registers 0–4
  MSB first with register 4 last on every TX-frequency change (split / XIT /
  CAT / transverter aware, receive-only operation included), coalesced to one
  burst per 50 ms, held while keyed, resent on reconnect. Never keys, arms or
  changes drive; off sends exactly the previous wire. (#331)
- Add a native Elecraft KPA500 amplifier driver to Station Devices, the first
  vendor codec on the station-device framework: `^RVM`/`^SN` identity,
  operate/standby, forward power and SWR, PA temperature and supply, band and
  the `^FL` fault number with its owner's-manual meaning, polled over the
  amplifier's RS232 PC port (38400 8N1). A fault inhibits TX through the
  existing station interlock until the amplifier clears it; the band command
  follows the radio's TX band once per band change and a manual Set band holds
  until then. Simulator-verified only — no KPA500 has been connected yet; the
  RF2K-S and SPE native drivers remain open. See docs/KPA500.md. (#112)
- Add the Received Images library (Decode ▸ Received Images): every SSTV,
  Weather Fax and MFSK picture the decoders save is indexed with its mode,
  UTC time, dial frequency, receiver mode and radio; existing PNGs are
  indexed on first launch. The window shows a thumbnail grid with mode,
  date and text filters, sort, a detail pane with an editable callsign,
  Reveal in Finder, Delete to the Trash and Export. An optional export
  folder with a `{date}`/`{time}`/`{mode}`/`{freq}`/`{call}` filename
  template copies each new picture as it arrives, remembered per radio.
  FTP/FTPS gallery upload is a later slice. (#268)
- Light a control surface's strip buttons from the TX Input Mixer: a
  data-driven `MixerLampLayout` maps strip mute (M) and Deck voice-over
  ducking (S) to the Korg nanoKONTROL2's factory S/M/R CCs (32–39 / 48–55 /
  64–71, LED Mode = External), sends only changed lamps through the existing
  MIDI output port, rewrites every driven lamp on controller (re)connect and
  darkens them on disable, quit and source loss. Off by default — enable it
  under MIDI Controller → Controls → Mixer LEDs or in the nanoKONTROL2 sheet.
  Output only: lamps cannot move a fader, select a source, arm, key or change
  drive/policy. (#307)
- Explain why a decoder shows nothing: a pure receive-path diagnosis
  classifies the live state as disconnected (naming a denied Local Network
  permission), no IQ, unsteady IQ stream, ADC overload, decoder paused,
  wrong mode or band, clock offset, muted, squelched, quiet-but-healthy or
  healthy, each with one sentence of evidence and one suggested action.
  The verdict appears under the Digital Modes window header, as a short cue
  beside the FT8/FT4 toggles when decoding is impaired, and in full with
  its evidence line in About › Copy System Information. Muted and squelched
  are notices only — decoders tap the audio ahead of those stages. Nothing
  is fixed automatically; the guided setup flow is a later slice. See
  `docs/ReceiveHealth.md`. (#311)
- **Needed DX** (Log ▸ Needed DX): a live board that ranks DX cluster spots
  and this receiver's own FT8/FT4 decodes against the logbook's award coverage
  — new DXCC entity, CQ zone, state or grid; new band, mode or band+mode slot;
  worked but unconfirmed — with a chip for every reason, a score, the age and
  the best source (heard here outranks a human spot outranks a skimmer).
  Sightings of one call/band/mode merge across feeds; stale spots decay after
  two minutes and leave after thirty; unresolved and `/MM` calls stay unknown
  rather than guessed. Scope, confirmation source, band/mode filters and a
  minimum score are persisted; an optional watch toast fires once per
  opportunity above a chosen score (off by default). A row click tunes like
  the cluster or decode row it came from; nothing keys. The ranker is a pure,
  fixture-tested package type (`NeededDXRanker`); `docs/NeededDX.md`
  documents the points and the rules. (#312)
- **APRS-IS Internet feed, read-only** (#325). Settings › Station gains an
  off-by-default APRS-IS connection (`rotate.aprs2.net:14580` by default,
  server/port editable) that logs in with passcode −1 — an unverified,
  receive-only session — and a server-side filter built from the station
  grid (`r/lat/lon/km`, radius 1–1000 km) plus an optional buddy list
  (`b/CALL…`). The packets it streams run through the existing APRS parser
  and land on the Stations Heard APRS layer tagged by provenance: green pins
  heard off the air, violet pins relayed by APRS-IS, a violet ring when a
  station was heard both ways, "heard on RF" / "via APRS-IS" with per-feed
  counts in the hover; the same report arriving on the other feed within
  60 s is one report, not two, and only RF ever sets a pin's dial and S/N.
  An **APRS-IS** checkbox on the map hides Internet-only pins. The status
  row shows connection, server, filter, packets per minute and total;
  reconnects back off 2 → 60 s and a refused login stops rather than
  retries. Privacy: the login line is the only thing the client can send —
  there is one write in the client and a test pins it — nothing heard is
  uploaded; the RF→Internet iGate upload is a later, separate opt-in.
  `docs/APRSIS.md` documents the protocol sources, the filter and the
  boundaries.
- Add a native contest logger, first slice (Log → Contest): versioned,
  data-driven rule sets for ARRL Field Day (class + ARRL/RAC section, dupes
  per band per mode, CW/digital 2 points and phone 1, the ×5/×2/×1 power
  multiplier) and CQ WW DX SSB / CW (RS(T) + CQ zone, dupes per band,
  0/1/2/3 points by country and continent with the North America exception,
  zones + countries per band), transcribed from the sponsors' published rules
  with the URLs recorded; a persisted session with the station's sent
  exchange, Start / End / Reopen, serial allocation that never reuses a
  number; a keyboard-first entry row whose fields follow the rules (sections,
  zones 1–40, classes and RST validated), a live DUPE indicator with the
  earlier contact's time and a points / new-zone / new-country preview; the
  running score, multipliers, total, hourly rate and a per-band table computed
  off the main actor over the logbook's `CONTEST_ID` contacts, so edits and
  deletions in the QSO Log change the score; a recent-contacts list; optional
  MASTER.SCP Super Check Partial suggestions; and End contest → the existing
  Cabrillo exporter with contest, mode, power, sent exchange and claimed score
  prepared. Contest QSOs are ordinary logbook contacts in standard ADIF fields
  (`CONTEST_ID`, `RST_SENT` / `RST_RCVD`, `STX` / `SRX`, `STX_STRING` /
  `SRX_STRING`, `CLASS`, `ARRL_SECT`, `CQZ`, `MY_ARRL_SECT`, `MY_CQ_ZONE`);
  the Cabrillo header gains a report-less QSO line layout for Field Day.
  Log only: ESM / F-key message sending is a later, transmit-gated milestone.
  See `docs/Contest.md`. (#316)
- Add a local 6 m / VHF opening detector with explainable reception evidence:
  header "Openings" chips for 10 m, 6 m, 2 m and 70 cm judge a 15-minute
  rolling window of this station's own decodes (FT8/FT4, WSPR, JS8, every
  heard-station source) and DX cluster spots (RBN grids kept on the spot)
  into Disconnected / Feed quiet / Quiet / Insufficient / Opening / Strong
  opening from data-driven per-band thresholds — distinct reporter→reported
  paths over a minimum distance with an end near the station, distinct
  stations (one far superstation never qualifies), at least one grid-located
  path, rate — with hysteresis (held at least 5 min, exits at 60 % of the
  entry count) and a feed-dead versus genuinely-quiet distinction (no decode
  or spot of any kind for 10 min while connected). The chip popover lists the
  paths, farthest station, Es/tropo distance buckets, compass sectors and
  rate behind the call; an optional toast announces a band opening (off by
  default). Sampled at 0.2 Hz on the main actor; receive only, nothing is
  sent, nothing retunes. PSKReporter download is not an input yet (the app
  only uploads). See docs/BandOpenings.md. (#313)
- **Web console: the waterfall is drawn by the GPU.** The browser page's
  waterfall is now a WebGL2 ring texture — each Control API spectrum row is
  uploaded once as 8-bit dB bins (`texSubImage2D`), a write offset scrolls
  the 512-row history and the fragment shader maps dB through a 256-entry
  palette texture with the page's floor / top and draws the passband tint
  and VFO line, so a row costs one upload and one triangle with no per-frame
  allocation. The palette is the shack's own: `config.json` carries the
  operator's static waterfall colormap (`palette`, 2–16 stops) and the page
  embeds Classic as its default for procedural colormaps or older servers.
  When `webgl2` is unavailable or the GPU context is lost, the same rows are
  drawn from a CPU copy of the history with the 2D canvas, and the GPU takes
  over again on `webglcontextrestored`; the side panel's **Waterfall** line
  and `data-renderer` name the active path, `?renderer=canvas2d` forces the
  fallback. Still no libraries, no transmit surface, no new gestures;
  decoder panels remain a later slice. (#91)
- **Diversity RX: Find null** (#294, first slice). The diversity panel gains a
  Find null button: about ¾ s of both coherent ADC streams is captured ahead
  of the combiner (bounded bank, copy-only on the packet thread, analysis on
  a utility worker), and a pure closed-form estimator proposes the weight
  that deepens everything outside the current passband while bounding the
  passband's own loss to 3 dB. The preview shows the predicted noise depth,
  the passband change and the weight, with coherence as the confidence gate
  (an uncorrelated or silent second input yields no suggestion, never a
  guess); Apply sends it through the existing polar-pad path and Restore
  brings the previous weight back. Disabled while the transmitter is keyed
  or PureSignal capture is armed; a retune, rate change, disconnect or a
  hand on the pad stops a running capture. One-shot by design: continuous
  tracking is a later slice. Synthetic two-antenna fixtures pin ≥ 20 dB of
  noise reduction with ≤ 3 dB wanted-signal loss, the no-correlation and
  silent-input refusals, |w| clipping to the pad, the wanted-signal guard,
  bounded capture, late-worker rejection and the P2 pair tap. (#294)

## [2026.1101_001] — 2026-11-01

### Features

- Add native capture of a selected external app in TX Controls, with a visual
  source → capture → program → radio chain, raw input meter, app gain/mute,
  explicit program admission and private listening. Input Mixer can add this
  audio before the existing master processing and limiter. No manual BlackHole
  configuration is required for native app capture. Capture remains visible in
  a main-window banner and stops on app exit, source change, disarm or failure.
  Actual Discord/GarageBand and RF acceptance remain operator tests.
- Keep whole-system capture private-preview-only. Refuse app-only identities
  shared with a terminal/code launch host and pin selections to process launch
  identity. These limits prevent ambiguous app attribution and newly launched
  HermitSDR instances from entering the transmitted program through broad capture.
- Add persisted Mercury IIIS (3S), Mercury Lite and Custom amplifier profiles.
  IIIS is an operator reference linked to the manufacturer's full-unit v4.5
  manual, with ratings and capability scope in TX Controls and diagnostics.
  Selecting a profile preserves drive and timing; only Lite offers an explicit
  timing preset. Physical IIIS hardware/firmware matching remains pending.
- Integrate the owner-authorized transmitter staging: VOX with anti-trip,
  hysteresis, hang and watchdog; MIDI PTT/TUNE/MOX and CW paddles through ARM
  and coordinator ownership; HL2 filter-board selection; separate TUNE and
  per-band drive memory; keyed OC outputs and serial footswitch/inhibit/output
  routing. Optional functions retain their existing off/zero defaults.
- Add automatic DATA-U/DATA-L TX bundles with Digital profile, input selection,
  drive ceiling and voice-setting restoration. Honour the selected FT8 CQ slot
  parity. Add HL2 companion-board codec microphone and straight-key inputs;
  codec capture requires ARM and cannot supply SAFE shared/call audio.
  These transmitter integrations are software-tested; hardware validation is
  deferred and no new RF acceptance is claimed.

### Fixes

- Integrate staged transmitter safety fixes for re-arm/disarm tails, global
  console release, TX inhibit, non-finite PCM, retuning after RF drops and lost
  controller releases. Remove the engine's fallback TX policy: every key-down
  requires the current policy, while release remains unconditional. Preserve
  shared-program wire leases, mixer ownership and ordered serial shutdown.
  Defer automatic data-mode input/profile changes while shared/call audio owns
  capture, so mode changes cannot replace a live shared microphone.
- Suppress local TX monitor recapture and flush 200 ms of captured embedded
  player audio after key-down. Preserve independent selected-app routing.
- Correct duplicate CW elements and stale paddle memory after forced release;
  straight-key and paddle inputs must all release before a fresh authorization.
- Let sheets and application-modal dialogs own global radio shortcuts, including
  Escape. Always release previously held PTT/CW inputs before focus gates.
- Pin the Yeti Nano stale-mono/two-hardware-channel regression behind the native
  microphone-format fix already shipped in 2026.1030_001. Add actionable recovery
  instructions for a missing or reconfigured input device.
- Make TX file EOF callbacks explicitly main-actor/Sendable and preserve
  synchronous audio-loopback playback ordering.

### Validation and tooling

- Add a Metal compile/link preflight to CI and release dry runs, actionable
  toolchain recovery instructions, and four failure/cleanup tests. The installed
  Metal compiler and linker pass on this Mac.
- Exercise app-capture owner lifecycle, process identity and privacy boundaries;
  preserve public/private callback epochs, readiness gates and stale-source
  refusal. Add combined straight-key/paddle release regression coverage, and verify filter/accessory
  pin merging across preload, keyed frames and unkey using the virtual radio.
- Update the MIDI mixer fixture for the integrated guarded keying path while
  retaining its no-ARM/no-drive-change checks for mixer edits.
- Publish the operator-facing App Audio and amplifier-profile guides alongside
  the release documentation.

## [2026.1031_001] — 2026-10-31

### UI

- Retain the full receive-filter options beside inline Width/Shift: SAM RF
  sideband and filter-phase selection remain accessible in both console banks.
  Give the shared filter popover an opaque palette background so waterfall
  colors cannot obscure its labels in Light.

- Replace chunky rounded meter segments with slim square divisions: 5 pt high,
  at least double the standard density, adapting to the available width.

- Add TX Meters processing detail: live expander/de-esser attenuation, signed
  platform AGC gain, 3/5-band compressor reduction, SSB CESSB envelope clipping
  and pre-limiter octave-band energy. Show OFF/BYP/DIGITAL/IDLE/RAMP/WAIT TX
  instead of fake zero readings; clear meters on disarm and require fresh input.
  Keep RF diagnostics ahead of the new section in the scrolling meter window.

- Correct shared TX Controls Drive and telemetry hover tips that incorrectly
  identified every connected radio as an HL2; use radio-neutral descriptions.

- Default new installations to Chakra Petch Bold Italic with blue main digits
  and red final three digits; retain saved font/color choices. Reset colors
  restores the same blue/red defaults.
- Put UTC/LOCAL labels and local-clock settings to the left of the digits;
  center the clock bank vertically beside the tuning controls.
- Share the console display row between Zoom, Floor and Ref with identical
  label/track/value styling, retaining Auto and manual-override behavior. Put a
  labeled Space weather group with always-visible Kp/SFI in the bottom strip;
  missing readings display an unavailable dash.
- Expose mode-aware Width and Shift tracks with shift reset in both console
  control banks, retaining quick presets and the classic filter popover.
- Verify the existing 6 m band key follows the connected radio's tuning limit
  and retains band memory; no new RF or transmitter behavior.

## [2026.1030_001] — 2026-10-30

### DJ booth and shared audio

- Add voice-over ducking to the Input Mixer: the Media Deck strip dips by a chosen depth (up to 30 dB) while the post-fader microphone sits above a chosen threshold, dipping within about 15 ms and swelling back within about a second. It is a level control ahead of the profile filtering and final limiter; private talkback and Digital leave the Deck level alone, guests are never ducked, and the setting persists with the mixer.
- Pin the host microphone to one exact device for the whole life of a call bridge and refuse setup routes that use the host microphone as the caller input or return. A stale or "system default" host input could previously fall back to whatever macOS made the default, including the caller's own virtual route, which would have put a private guest on the program and into their own ear. A host microphone that fails to restart on a talkback change now reports the failure and disarms instead of running on silently; the banner shows "guests on air" during talkback.
- Tell followers at once when a master stops sharing: cushions drop, any leased shared-input voice key expires immediately and the status says why. Hide a crashed master's stale listing once the kernel shows its process is gone (the advertisement records the process start time, so a reused PID is never mistaken for the old master). Never restore Shared program as the TX input at launch after a crash while following.
- Give every Media Deck clip session its own TX program ring. Re-pressing a pad during its fade-out used to leave the fading tail and the new clip writing one ring, which garbled the air for the length of the fade.
- Keep the DJ booth overlay's trace colours stable: a manual A/B choice survives a brief report gap, automatic slots are reassigned only after a station has been absent for a few seconds, and a polling outage is drawn as a gap instead of a straight line. Move the 10 Hz display feed off the center that the main-window banner, TX Controls and Console settings observe, so those stop re-rendering ten times a second for the whole session.
- Instances: a Main station lease that is already held no longer aborts the app (parallel Dev copies and a second `open -n` keep working; named profiles are still refused when open), connecting waits briefly for another instance's discovery probe instead of reporting the radio busy, only a Protocol 2 owner pauses other instances' discovery (an HL2 owner leaves it running), the feedback outbox is per profile and named profiles get their own TCI port.
- MIDI: a follower session restores the operator's previous MIDI setting when the link stops instead of leaving the preference off for every later launch; the follower refusal is enforced inside the transport start as well; preset apply and Undo also look at the live port of the copy, not only the shared preference; imported mapping files with mixer rows are stamped version 2; the pre-import backup is the file on disk; a fast knob sweep after an on-screen fader move now crosses and picks up; effect processors are built outside the mixer lock.
- Pack and unpack shared-program audio blocks in place (one allocation per block instead of 960 appends), make the wire codec safe for sliced data, count rejected microphone callback formats in the real-time diagnostics, and keep a guest strip's fader where it was when the processing mode changes.
- Add Work offline to connection setup so a disconnected master can operate Media Deck and shared audio without a blocking connection dialog; no connection is cancelled or started.
- Add a two-color, solid/dashed audio-envelope overlay for two station instances, with shared-input and actual processed-TX RMS views, transmit-frequency/mode/SAFE-state legends, stale-report expiry, local Neon glow and Freeze picture controls. The processed display is blank while SAFE or when no recent voice audio exists; it never claims RF power or AM modulation percentage. Keep display polling active during mouse fader/menu tracking. Put the monitor at the top of setup, add a direct Transmit menu entry and offline help.
- Fix selected microphone startup using the device's native rate/channel count instead of the stale default client format. Explicit discrete channel layouts support the four-channel M4; fixed-44.1-kHz inputs are extracted to mono before resampling. Retain format rechecks, Objective-C assertion guards, strict caller-device/channel binding and delivery watchdogs; reject changed callback formats before copying.
- Keep Media Deck hold/reorder gestures limited to the playback policies and modes that use them. Give configured pads explicit accessibility activation through the same click/keyboard policy, and add a named-pad selector with a Trigger selected pad control as a keyboard/accessibility alternative to the grid. Preserve focus on existing pads when assigning new files.
- Convert mono/stereo local Deck files to a stereo 48-kHz effects bus before the rack. Bypassed effects could reject mono input with an uncaught AVFAudio format assertion, leaving pads stuck at Ready. Guard graph setup/start and surface typed playback failures; render-test both common sample rates.
- Apply microphone device changes to SAFE shared/call capture immediately, replacing capture epochs so delayed old-device audio cannot be relabeled as the new input.
- Disable inactive channel strips, guest setup and mixer reset when Shared program is selected; explain that the master owns the channel mix while each radio retains its final processing. Correct the unavailable-profile recovery menu path.
- Ask for microphone access before advertising a shared master, expose actionable startup errors at the top of setup, expire stale audio/readings, and remove departing followers immediately with bounded lease expiry as fallback. Audio display reports are optional, bounded, session-bound and local-only; they cannot control another radio. No group ARM/PTT or automatic re-key is added.

### Release tooling

- Tolerate VirusTotal's short window after an upload in which the new analysis answers "not found": the scan gate now retries that case for up to two minutes and accepts a finished file report in the meantime. Both 2026.1030_001 publication attempts had failed on the first poll 20 seconds after upload while the analyses completed with zero detections moments later. Any other API failure or any detection still stops publication.

### Fixes

- Show unavailable ANAN temperature as a dash in TX Meters and Multimeter; preserve real
  zero-degree HL2 readings and withhold untrusted profile telemetry. Reconcile
  the snapshot after Published setters commit, so ARM/key/test-source and
  telemetry changes do not lag one event. Observe profile changes directly.
- Apply the same committed-state reconciliation to TX Latency Map so a profile,
  mode or connection edit does not wait for a second event to refresh.

### Validation

- Make optional recorded-speech checks require HERMITSDR_TX_VOICE_FIXTURE.
  Default/CI runs no longer open a hardcoded personal Documents recording,
  which blocked the headless runner in AVAudioFile.open. Keep every DSP
  assertion and threshold; retain explicit local real-voice validation.
  Add fixture-selection regressions and keep CI's ambient fixture path empty.
- Full package regression: 3,347 tests, 13 intentional skips, zero failures. Production mixer lifecycle/real TX-chain, separate-process IPC, ASan/TSan, Deck tap/TX, AppKit tracking-mode polling, follower-control lock/unlock and Light/Dark rendering checks pass. Final signed Debug/Release builds and strict signature checks pass. Actual final-source M4/FM-1 captures and two disconnected GUI instances verified shared audio levels and controls; physical speech/call/MIDI and dual-radio RF acceptance remain pending.

### Validation

- Local package suite: 3,365 tests, 13 intentional skips, zero failures. All
  88 smoke scripts pass; signed Debug/Release and strict signatures pass.
  Native SAFE, minimum-width scrolling, Dark/Light/legacy layouts, both
  three-instance window gates, Release startup and full updater rollback pass.
  Deterministic benchmark: 10 seconds against the unchanged 30-second gate.
- Include the TX processing telemetry concurrency and signal-identity regressions
  in both Extended sanitizer runs. Add an actual TX-meter presentation-owner
  smoke for both owners: state/meter changes, profile switches, sensor availability, deduplication
  and facade release, and run it in CI.

### Documentation

- Add a detailed Claude handoff for the multi-radio/DJ mixer, Korg controller,
  shared audio and call-in work, with commit/release boundaries, portable
  validation evidence, an illustrative UI preview and remaining acceptance.
  The new transmit audit remains on stage/309-shared-program for review;
  no new public DMG or transmitter implementation is promoted by this sync.

## [2026.1029_001] — 2026-10-29

### Features

- Added a local external-app call-in prototype: a Remote Guests mixer strip, private headphone preview, explicit guest admission, private host talkback and a separate mix-minus return with selectable microphone, Deck and receiver sends. Two distinct virtual audio routes connect Zoom or a SIP calling app; HermitSDR does not place/answer calls or embed a meeting SDK.
- Added three-route setup/help, a persistent admission/talkback banner, exact caller-device binding with no default fallback, session-only routing and fresh capture epochs across admission/talkback. Master instances share admitted audio; followers do not open a second call bridge. ARM/PTT and final transmitter protections remain local.
- Added optional per-strip voice compression and nanoKONTROL2 Call-in Mixer mapping for three levels, three FX amounts and three momentary mutes. Existing two-channel layouts and old saved mixer settings remain readable. External call, physical device/controller and RF acceptance remain pending.

- Added named station instances on one Mac with separate settings, files, Keychain services and default CAT/control ports. Main station settings retain their established domain and paths. New stations begin with MIDI input, automatic reporting and update checks off.
- Added a local Master/Follower shared program: publish the Input Mixer's microphone and Media Deck mix while SAFE, or receive it through a new Shared program TX input. Radios keep independent local ARM/PTT, mode, drive and final TX processing. Consumed PCM renews a short existing host TX lease; a stopped source or stalled consumer cannot hold that leased voice key.
- Added guided setup, offline operator help, contextual TX-source guidance, recovery instructions and a persistent sharing/stop banner. Roles start off on launch; LAN followers and linked group PTT remain future phases.
- Added per-radio ownership and discovery coordination so another local instance cannot connect/release the same radio or broadcast probes over an active ANAN stream. Passive known-radio entries remain available while probing pauses.
- Registered shared-program codec/transport in the SwiftPM test target and added regression/CI coverage for isolated defaults and radio catalogs, bounded local IPC, stalled-consumer expiry, production engine handoffs, three concurrent app instances and light/dark setup/help rendering.
- Multi-radio hardware/audio acceptance remains pending. No RF verification is claimed by software/loopback checks.

### Documentation and validation

- Added guided Remote Guests setup, a persistent privacy/admission banner, offline operator help and public call-in/shared-program guides. Zoom/SIP apps own calls, phone numbers and hold/hang-up; all guests share one channel in this first prototype.
- Software validation: 3,339 tests, 13 intentional skips, zero failures; engine lifecycle and three-source TX processing fixtures; ASan/TSan; native/offscreen UI and MIDI tests. Real calls, physical audio routes/controller behavior and multi-radio RF remain operator-assisted acceptance.

### Build and CI

- The launch-agent runner checks three-instance process survival, independent settings/ports/consent and clean shutdown in explicit headless mode. Full three-window verification remains mandatory locally in both signed configurations before release; CI's lack of desktop-window visibility does not bypass that release gate.

## [2026.1028_001] — 2026-10-28

### Features

- Add Input Mixer as the fourth TX source: simultaneous microphone and direct
  Media Deck audio with per-channel faders/mute, seven-band EQ and effects.
  Use the existing final profile/limiter and coordinator, preserve the mixer
  through Deck Auto PTT, and bypass channel processing for Digital programs.
  Software-validated; RF and physical-controller acceptance remain pending.
- Extend MIDI Learn to both mixer strips: levels, mute buttons, each EQ band,
  effect selection and FX amount. Absolute faders use pickup/crossing protection
  and reacquire after a software change; relative encoders use fixed audio steps.
  Mapping documents use version 2 for these targets; old mappings remain readable.
  MIDI keying stays refused. Physical controller acceptance remains pending.
- Add dedicated Korg nanoKONTROL2 Mix + FX and Full EQ profiles, with a CC/channel
  preview, disabled-input guard, atomic backup/Undo and setup instructions.
  Profiles configure audio settings only; transport/keying buttons are unassigned.
  Device CC assignments must match the preview; physical verification awaits arrival.

## [2026.1027_001] — 2026-10-27

### Fixes

- Automatically discover recent HermitSDR macOS crash reports at startup and
  after delayed report creation; deliver redacted summaries to the website
  feedback collector with durable incident IDs and automatic offline retry
  (#306). Settings exposes the automatic-report switch and delivery status;
  prior crash-report opt-outs and individual refusals are preserved. Enabled
  by default otherwise: check the last 14 days, retry once a minute while
  running, and retain a local copy until the collector confirms receipt.
- Attach bounded, private audio-output lifecycle breadcrumbs to crash reports:
  starts, device transport/binding codes, configuration changes, failures and
  failovers. No audio, device names/UIDs, station data or credentials are logged.
- Exercise real startup collection in CI with its unsigned Debug fixture;
  signed Release startup is checked locally and again against the public ZIP.

## [2026.1026_002] — 2026-10-26

### Fixes

- Keep DVR and SigMF exports bound to the previewed recording and sample
  prefix. Later appends cannot silently expand a confirmed export; replaced,
  changed-header and shortened sources are refused before publication (#301).
- Wait for the current contact's complete local save before automatic upload.
  An older save cannot consume upload intent or publish superseded reports,
  location or other contact fields (#302).
- Require numeric Wavelog receipt counts; JSON booleans cannot falsely mark
  a contact Accepted. Unrecognized counts remain unconfirmed (#303).
- Honor HTTP-date Retry-After on busy upload replies, including legacy HTTP
  date spellings, within the existing 30-second to one-hour bounds (#304).
- Preserve unavailable QSO outboxes, including dangling symbolic links.
  Read regular files through one bounded descriptor and refuse linked or
  nonregular persistence targets rather than forgetting receipts (#305).

### Validation and documentation

- Add regressions for save ordering, receipt types, deterministic retry dates,
  descriptor bounds, source replacement and append races. Exercise the actual
  export controller with private file panels and reject outbox FIFOs in a
  bounded subprocess. Update recording/export and QSO upload guides.

## [2026.1026_001] — 2026-10-26

### Features

- Scan named lists of up to 128 existing bookmarks from Radio → Bookmark
  Scanner: bounded settle/dwell, receive-power hold with hysteresis/hang,
  Pause/Resume/Stop/Skip and temporary lockout. Fresh DSP-tagged meter windows
  reject prior-hop reports; manual edits, session changes and unsafe
  owners pause/refuse scanning. Stop offers a guarded restore; restart never
  resumes a scan automatically. Bounded UTC activity and native Dark/Light
  controls; live radio settling/listening remains operator acceptance (#295).

### Fixes

- Automated scanner hops preserve saved per-mode filter memories and band
  stacks. FM scanning applies receive deviation/tone squelch without applying
  bookmark transmit tones. Show scan frequencies in MHz with a pinned unit
  conversion; restore cannot overwrite an intervening operator edit.

### Documentation

- Add the bookmark scanner guide, scope/limits and a receive-only hardware
  acceptance procedure; synchronize the manual, feature catalog and public
  guide mirror.

## [2026.1025_001] — 2026-10-25

### Features

- Select Both / Upper / Lower RF sidebands in the main SAM receive filter. Keep the
  original Both/C-QUAM default, restore the saved stereo choice on return, show the
  selected RF footprint and remember the choice in receive presets. Selected audio
  adds 10.7 ms; bench validation and deep-fade limits are documented, with live
  listening kept as operator acceptance ([SAM
  guide](https://github.com/dzcassell/HermitSDR-releases/blob/main/docs/SAMSideband.md),
  #297).
- Open local SigMF metadata/sample sibling pairs in IQ replay and Decode a
  Recording: one complex channel, `cf32_le` or `ci16_le`, exact fixed-rate
  adaptation, capture offsets and fractional UTC. Prompt for missing frequency
  or time; refuse unsupported geometry and required extensions before reading
  samples. Stream recordings with bounded memory and refuse blocking or linked
  correction sidecars (#296).
- Export a selected `.hiq` or Band DVR interval as a new `cf32_le` SigMF pair.
  Preview RF center, first-sample UTC, sample count, size and privacy defaults;
  normalize inverted transverter IQ, preserve originals and clean up failed or
  cancelled exports. Native `.hiq` recording remains unchanged (#296).

### Fixes

- Restore the SAM sideband through the actual named receive-preset Recall action, with a production-facade regression check (#297).
- Keep SAM audio-waterfall notch toggles and paint on the selected RF side while preserving opposite-side notches. Clamp selected passband paint at the real IF edge, and fit the 20 kHz readout and Filter phase label in the native popover (#297).

### Documentation

- Document SAM sideband operation, original DSP design, acceptance bounds, deep-fade limits, main/SUB scope and native control layout checks (#297).

- Record #296 implementation, local acceptance, successful main CI, closure
  evidence and temporary-product cleanup receipts.

- Render explicit private source-issue links as plain references in public
  operator guides, including the QSO upload acceptance reference. Keep other
  private links blocked and historical changelogs byte exact; add focused
  publication checks in CI (#300).

- Record verified 2026.1024_001 publication, public-asset/native-launch checks,
  mirror synchronization and live website receipts.

## [2026.1024_001] — 2026-10-24

### Features

- Rebuild Harvest Vortex and Midnight Noel as moonlit woodland dioramas with
  four fog-separated forest planes, a rippling stream, warm cabin windows,
  shaded harvest objects and a volumetric evergreen with individual lights.
  Leaves tumble through different depth planes; snowfall mixes fine distant
  crystals with soft near flakes. Add occasional waving crab visitors,
  Christmas sleigh/reindeer and meteors, with an independent saved toggle.
  Keep signal overlays, high contrast, Freeze and Reduce Motion independent
  of the scenery; expand actual GPU checks to exercise the cameos (#227).

### Documentation

- Publish a [DSP comparison page](https://hermitsdr.com/dsp-comparison.html)
  covering HermitSDR and Warren Pratt's WDSP
  2.11, verified adoption, measured inference limits and the optional NNR
  roadmap. Mark NNR as coming soon, not included in this release (#299).
- Mirror the comparison page with the public release documentation and link
  it from the website and README; deploy the tagged page atomically with
  the release card. This installer also includes the recording
  memory, Carrier Sleuth and optional QSO upload changes in 2026.1023_002/003.

### Staged fixes

- Fix doubled keyboard CW dots/dashes from a brief single paddle press
  (#291). Preserve held repetition, fresh-tap memory, opposite-paddle memory
  and iambic A/B squeeze-release behavior. Discard paddle memory at a blocked
  forced-release boundary so it cannot leak into the next authorized press.
  TX timing changes are staged for
  owner review and are not landed on main.

## [2026.1023_003] — 2026-10-23

### Fixes

- Keep Carrier Sleuth's Auto contrast inside the native sliders' -160…+20 dB
  range, including silence, hot recordings and invalid summaries (#292).
  Share the bounds and preserve the minimum ten dB automatic contrast span.

### Features

- Optional QRZ Logbook, eQSL, Club Log real-time and Wavelog contact uploads
  (#266), off by default. Upload only after the local log save; preserve LoTW
  and imports/restores. Add Keychain account settings, a durable bounded
  outbox, per-contact service receipts, selected/failed upload, paced bounded
  retries and explicit review of interrupted delivery. Pin queued contacts to
  their original account and credential reference; never follow POST redirects.
- Add scripted HTTP/outbox fixtures, Light/Dark minimum-size production-view
  rendering in CI, and operator documentation for uploads;
  include the upload and logbook guides in the release mirror inventory.

## [2026.1023_002] — 2026-10-23

### Fixes

- Bound bulk-read memory during Decode a Recording for native `.hiq`, audio
  WAV and imported I/Q WAV files (#290). Drain Foundation's autoreleased
  read buffers after each chunk instead of keeping them until the job ends.
  Add opt-in 1 GiB peak-memory regressions for all three paths, plus exact
  final-chunk clock and truncated-file cleanup checks.
- Keep Carrier Sleuth's channel grid inside its window after analysis (#160).
  The split pane fills the available space and the column count adapts to
  the pane width, including when the carrier-offset table is open.

### Documentation

- Synchronize the validated #290/#160 patch to main as source version
  2026.1023_002; the latest published installer remains 2026.1023_001.
- Record the local #290 memory proof, focused recording-tool GUI validation
  and remaining #160 operator acceptance in the project handoff.
- Record the verified 2026.1023_001 publication (release run 39961983540, DMG
  sha256 9f5385da…e7d6, VirusTotal 0/75, mirror 9e90e12, website 13:44Z).

## [2026.1023_001] — 2026-10-23

### Features

- **ALE Skimmer, folder-watch batch decode and ALE Nets** (Decode menu,
  #281). SKIM in the new ALE Skimmer window runs a 2G-ALE decoder on every
  channel across the whole sampled span at once — a 1 kHz or 500 Hz grid,
  dials aligned to the grid whatever the radio's centre, a channel bound
  you choose (nearest the centre first) — so a 384 kHz span watches up to
  377 (1 kHz) or 760 (500 Hz) channels. Each channel's audio comes from an
  oversampled polyphase bank (vDSP) that delivers exactly the 12 kHz USB
  audio the single-channel monitor decodes; an energy gate plus an
  eight-tone signature decides which channel a sounding was really sent on
  before a decoder is committed, so a 3 kHz signal lighting five
  overlapping channels costs one decoder. Soundings (TWAS/TIS) and calls
  (TO + TIS/TWAS) are logged as whole addresses — extended addresses
  rebuilt from their DATA/REP words, repetitions folded with a count — into
  the ALE heard log tagged with the channel frequency and UTC, listed in
  the window (click to tune), sparked on the waterfall and reported as an
  "ALE SKIM" session in Decoder Activity with a bookmark per address. The
  window shows hosted channels, active decoders and the measured CPU
  figure. Decode a Recording gains the same ALE Skimmer over any `.hiq` or
  Band DVR segment (results dated by the recording's clock, badged REPLAY,
  logged to the heard log). Folder watch (lower half of the window): choose
  a folder and every new IQ recording that finishes writing is skimmed one
  at a time, a `<name>.ale.txt` log written beside it; processed files are
  kept by default, or moved / deleted after a once-per-session
  confirmation; nothing starts at launch. The ALE Nets window folds the
  heard log into caller → called pairs, sounding counts, who-calls-whom nets
  and a per-address table, each exportable as CSV. Crab: `decode.aleSkimmer`,
  `decode.aleSkimStep`. Receive only — the skimmer never touches the ALE
  caller or the transmitter. `docs/ALE.md`.
- **Carrier Sleuth** (Decode menu, #282): sub-hertz carrier waterfalls of
  every medium-wave channel in a Band DVR segment or `.hiq` recording. Pick
  the 9 kHz (ITU Regions 1/3, long and medium wave) or 10 kHz (Region 2)
  raster or type your own kHz list, the window width (±50…±200 Hz), the FFT
  length (2^14…2^24 points) and the speed-up (⅛×…8× overlap or skip), press
  Analyse: one pass channelises the file, long Hann-windowed FFTs then draw
  one narrow waterfall per channel — 0.5 mHz to 34 mHz per bin, 4096 columns
  of at most 0.1 Hz — stacked in a scrollable grid with hour / ten-minute /
  minute UTC markers from the recording clock, a cursor readout (Hz offset
  and UTC), Min/Max dB sliders, a click-to-open detail view, a note per
  channel, a carrier-offset table (median of each row's peak bin, copy as
  TSV), PNG export and Copy with the recording facts in the PNG Description.
  Results are cached under Application Support (512 MB, least recently
  loaded evicted, Clear Cache) keyed by a file fingerprint and the
  parameters, so reopening a segment is instant; notes survive a clear.
  The job runs on its own queue, streams the file (spill files for the
  decimated channels, at most 256 MB of rows), reports progress and
  cancels cleanly; it never touches the live receiver and nothing leaves
  the Mac. `CarrierSleuthTests` synthesizes a 20-minute MW recording with
  three carriers 0.3 Hz apart (one signing off at minute 10) and a 2 Hz
  drifter and pins resolution, drift tracking, sign-off time, cache
  hit/miss/eviction, cancellation and a byte-reproducible export.
  `docs/CarrierSleuth.md`.
- **Radiofax Schedules** window (Decode menu) over HermitSDR's own JSON
  transcription of the public-domain NWS *Worldwide Marine Radiofacsimile
  Broadcast Schedules* (rfax.pdf, March 7, 2025): 21 stations and 640
  scheduled charts from Tokyo, Kagoshima, Seoul, Bangkok, Guangzhou, Kyodo
  News, Pevek, Valparaíso, Punta Arenas, Sydney NS, Kodiak, Point Reyes, New
  Orleans, Boston, Charleville, Wiluna, Honolulu, Athens, Murmansk,
  Hamburg/Pinneberg and Northwood, each with assigned frequencies, UTC start
  times, product, RPM/IOC, valid time, map area and the document's own
  "information dated" line. Now / Next / All, search by station, place, chart
  or kHz, filter by region or station, the outlets open at the chart's start
  with the recommended one in bold, your distance from the transmitter, and
  double-click or Tune to put the dial on it in USB 1.9 kHz below the
  assigned frequency (the listed carrier for Athens). Tick **Capture** on any
  chart and switch on **Timed capture**: at the published minute HermitSDR
  tunes, selects the matching IOC/LPM profile, starts the Weather Fax decoder
  and stops it at the chart's end (the next chart or 20 minutes), exactly once
  per occurrence (a bounded in-memory fired map; only a relaunch inside the
  three-minute grace can start one again), restoring the decoder's previous
  state afterwards; a start is skipped while the
  transmitter is keyed, RF-hot or owned by a transmit program, with no radio
  connected, or more than three minutes late. The crab's named-station fax
  tune ("Northwood fax") now knows every station in the table. A file at
  `~/Library/Application Support/HermitSDR/rfax-schedule.json` overrides the
  bundled table so the schedule can be refreshed without an app update;
  rows with impossible clocks or frequencies are dropped and counted (#286).
  Documented in `docs/Radiofax.md`; APT satellite imagery is out of scope.
- **Recording Schedule** (Radio menu, #289): record a broadcast, a net or a
  band segment while you are away. Each entry has a name, a UTC start time
  and duration, the days it applies to (daily, chosen weekdays or one
  date), what to record (audio WAV, IQ `.hiq` or both), an optional receive
  preset (dial and mode) applied at the start and restored afterwards, and
  a file-size roll-over that continues into numbered parts; the table
  shows each entry's next run and last outcome, the window and the header
  chip show the running capture with a Stop button, and the log lists
  starts, refusals, misses and roll-overs. Entries are kept per radio.
  Each occurrence fires exactly once from the minute clock; a start is
  refused — and logged — while the transmitter is armed, keyed or owned by
  a program, or while a recorder is already in use; a start missed while
  the app was asleep is logged, never back-filled. The crab's
  `recording_schedule` tool adds ("record 9.420 MHz AM at 0300Z for 30
  minutes"), lists, toggles, deletes and stops entries. `docs/Recording.md`.
- **Shortwave Schedules** window (Radio menu) over the bundled EiBi broadcast
  database: search by station, kHz, UTC hour, country, language or target;
  Now / Next / All; stations on the air now in bold; utility rows (EiBi code
  ≥ 90) hidden unless asked for and tagged; star favourites (kept across
  season refreshes) and tick **Remind** for a toast and a crab line five
  minutes before a favourite comes on the air, exactly once per occurrence;
  double-click or Tune puts the dial on the channel in AM (SAM kept) (#279).
  **View → Shortwave Broadcast Labels** names the broadcasters EiBi says are
  transmitting now inside the visible span, in the same layer as the cluster
  spots — at most 24, favourites first, click to tune, off by default; the
  crab's `shortwave_schedule` answers "what is on the dial" and time-of-day
  questions. EiBi (eibispace.de) is credited in About › Licenses, the window
  and `docs/ShortwaveSchedules.md`.
- **NCDXF/IARU beacon tracker** (#278): Log ▸ NCDXF Beacons lists the five
  beacon frequencies (14.100 / 18.110 / 21.150 / 24.930 / 28.200 MHz) with
  the beacon transmitting now, its place and grid, a slot countdown, the next
  beacon and a Listen button that tunes in CW; a `NOW: <callsign>` label sits
  over the beacon frequency on the panadapter whenever one is in the visible
  span (click to listen). The eighteen-beacon, three-minute, ten-second-slot
  schedule is modelled from the published NCDXF table and pinned by tests
  across slot boundaries and a UTC day. With Log S/N on, each ten-second slot
  of a beacon inside the sampled span is measured from the existing spectrum
  rows (peak carrier over the median band noise, referred to 500 Hz; the
  10 W / 1 W / 100 mW steps inferred from the peak) into a 24-hour
  per-beacon, per-band history (512 slots per series at most) with a
  sparkline per beacon, saved locally and reloaded at launch, and the band
  scout quotes the beacons heard in the last 30 minutes as propagation
  evidence. Crab controls `beacons.labels` / `beacons.logSNR`. Receive only;
  nothing is uploaded. `docs/NCDXFBeacons.md`.
- **Space Weather** window (Log ▸ Space Weather) with the NOAA SWPC picture
  beyond the Kp and SFI chips: 3-hourly Kp, daily A-index and sunspot number,
  GOES X-ray flux with its flare class and the seven-day flare list, solar wind
  speed / density / Bz, proton and electron flux, NOAA R / S / G scale badges
  with the three-day outlook, the 27-day outlook, the 45-day AP forecast and the
  SWPC alert / watch / warning feed, plus one-month and one-day plots and the
  WWV / WCY line relayed by a DX cluster beside the fetched values (#277).
  Twelve fixed public HTTPS requests, hourly, with per-product freshness limits
  (minute products 2 h, daily products 48 h like SFI, outlooks 10 d); a stale,
  unreadable or unreachable product shows a dash and never an old number.
  Crab watches now also cover a flare of a class or stronger, an R / S / G
  level and a proton event — each fires exactly once per event (a flare by its
  begin time; a scale level or proton event on onset, re-armed when it
  clears) — with an optional spoken alert (off by default), and the crab's
  `band_conditions` tool reports the same values. `docs/SpaceWeather.md`.
- **GMDSS DSC** in Decode › Digital Modes (#276): an ITU-R M.493 digital
  selective calling decoder for the six HF distress channels (2187.5,
  4207.5, 6312, 8414.5, 12577 and 16804.5 kHz, a channel menu that tunes
  USB 1.7 kHz below) — 100 Bd FSK, dot-pattern and phasing detection,
  ten-bit zero-count symbols, DX/RX time-diversity recovery, check
  character, every format specifier parsed (distress, all ships,
  individual, group, area, automatic; categories, telecommands, distress
  nature, position, time, frequency/channel, EOS, M.1082 expansion) with
  MMSI classification and ITU MID → country. Calls go to a per-radio
  searchable database (2,000 calls, saved across launches; bad check
  characters kept but hidden unless "Show bad ECC"), a coast-station
  summary with counts per station and country, and the Stations Heard map
  under a DSC layer (coast stations at their site or country, ships at
  reported distress positions). Also available in Decode a Recording.
  Fixture floor 0 dB S/N in 2.5 kHz; not yet heard off the air; one hosted
  decoder on the selected receiver (no parallel DDC monitors yet).
  `docs/DigitalModes-Window.md`.
- RTTY decoder: **Detect** measures the tuned FSK signal from the decoder's
  last 3 s of audio — the two tones, shift, baud (snapped to 45.45 / 50 / 75 /
  100 / 110 / 150 / 200 / 300 Bd when within 4.5 %, otherwise the free
  estimate), polarity, the weaker tone's S/N and a confidence — and **Apply**
  writes them into the decoder's mark / shift / baud / REV with one click;
  nothing changes until Apply, and voice, noise or CW report "No FSK found"
  (#284). Ask the Crab: `rtty-detect` (value `apply`). Fixtures: every baud
  preset × 170 / 425 / 850 Hz × both polarities at +10 dB S/N (2.5 kHz) land
  within 2 Hz and 2 Bd; measured floor +2 dB (45.45 Bd / 170 Hz) and +6 dB
  (100 Bd / 850 Hz). The estimator (`FSKParameterEstimator`) is a package type
  with a narrow feed / analyze API for the maritime 100 Bd decoders.
  `docs/DigitalModes-Window.md` › RTTY parameter auto-detect.
- **NAVTEX / SITOR-B / SITOR-A receive** (#275): Decode › NAVTEX / SITOR
  decodes the 518 / 490 / 4209.5 kHz maritime safety broadcasts (one-click
  presets tune DATA-U with the 170 Hz tone pair on the chosen audio centre)
  through a 100 Bd FSK front end with bit sync and bounded AFC and a CCIR 476
  4-of-7 decoder: SITOR-B FEC with DX/RX time diversity, phasing and `*` / `_`
  error marking, and a SITOR-A listener that prints both sides of a simplex
  ARQ exchange and drops repeated blocks. Messages are framed `ZCZC B1B2B3B4 …
  NNNN` into a searchable list with station (NAVAREA I / IV / XII tables),
  subject, serial, error rate against the 4 % criterion and 72-hour duplicate
  suppression (serial 00 always prints), with plain-text export; a now / next
  strip models the IMO timetable (ten-minute slots by B1 letter every four
  hours) for the selected NAVAREA and frequency, click to tune. Sessions
  appear in Decoder Activity with a bookmark per message, the decoder is
  available to Decode a Recording, Ask the Crab can start it ("monitor
  NAVTEX"), and the fixture decodes a NAVTEX message bit-exact down to +6 dB
  S/N in 300 Hz. Receive only; nothing transmits.
- **QRSS Grabber** window (Decode menu, #283): a sub-hertz, minutes-per-screen
  waterfall of the demodulated audio for QRSS / DFCW / FSKCW beacons. Bin
  width 0.73–0.046 Hz (the 12 kHz-equivalent FFT 2^14–2^18, exact after
  power-of-two decimation to a 375 / 750 Hz complex window), Hann /
  Blackman-Harris / flat-top windows, ×1–×8 overlap speed-up, 100–500 Hz
  span around an audio centre, 2–30 minutes per screen, left / right / down
  scroll, dB floor and ceiling, UTC minute ticks and a cursor readout in Hz,
  MHz and UTC. Band presets from the public QRSS frequency table
  (swharden.com/qrss: 160 m 1.8379, 80 m 3.5699, 40 m 7.0399, 30 m 10.1400,
  20 m 14.0969, 17 m, 15 m, 12 m, 10 m 28.1257 and 28.322 MHz) put the
  window at 1500 Hz audio and **Tune** sets the dial 1.5 kHz below it in
  USB. **Snapshot** writes a stamped PNG (call, grid, UTC, dial, RF window,
  bin width, seconds per row; the same text in the PNG Description) to a
  capture folder; **Timed capture** writes one at every 2 / 5 / 10 / 15 /
  30-minute UTC boundary while the window is open, keeps at most N of its
  own files, is off by default and never restores as on. The FFT work runs
  on its own bounded worker queue off the audio thread (a 4 s input FIFO
  that drops the oldest audio when starved, one pending drain, a 2048-row ×
  4096-bin history, renders coalesced to two a second); `feed` is a single
  flag read while the window is closed. Ask The Crab controls `qrss.preset`,
  `qrss.bin`, `qrss.scroll`, `qrss.minutes` and `qrss.timedCapture`. Tests
  pin every bin width and row period, a 0 dBFS tone in its bin, a
  synthesized QRSS6 "CQ" rendered as readable dashes with the expected
  column gap, a two-tone 0.2 Hz DFCW separation at the finest bin, the
  exact-once capture schedule and the file bound, FIFO drops, worker cost
  and the stamp text. `docs/QRSS.md`.
- **MW Stations** window (Radio › MW Stations) — medium-wave broadcasters
  from the FCC's public AM Query extract and, optionally, a CSV of your own
  (#288). One search field: call letters match fuzzily (a misheard "WBZZ"
  finds WBZ), a frequency in kHz lists every station on the channel nearest
  your station grid first, and words match city, state, country or licensee;
  the table shows day / night power with the directional flag, class, licence
  status (CP / APP tagged), distance and bearing from your grid; Tune or
  double-click puts the dial on the channel in AM, Plot on Map sends the rows
  (at most 200) to a new MW layer of the Stations Heard map. Nothing is
  bundled and nothing downloads by itself: Refresh fetches the FCC extract
  (one HTTPS request, about 10 MB, cached under Application Support), the
  Refresh-weekly switch is off by default, and a download that is too large,
  not the FCC format or implausibly short is refused with the reason while the
  previous copy keeps serving; Import CSV… reads an MWList-style file by
  column name (mapping in `docs/MWStations.md`) and refuses a file without a
  frequency column. **View › Medium-Wave Station Labels** names the station
  most likely heard on each 10 kHz (or 9 kHz) channel inside the visible span
  — nearest your grid, or the most powerful at this daypart without one — in
  the same panadapter layer as the shortwave labels, at most 24, click to
  tune. The crab's new `mw_station` tool answers "what's on 1030 kHz" and
  "who is WBZZ"; `display.mwLabels` and `data.mwFCCAutoRefresh` are
  crab-settable. The FCC's public data is credited in About › Licenses and
  the fetch is described under Privacy in the README.
- **Tone-signalling decoders** in Decode › Digital Modes (#285): **DTMF**
  (ITU-T Q.23 tone pairs with the Q.24 receiver limits — 40 ms accepted,
  23 ms rejected, 10 ms interruptions bridged, −8 … +4 dB twist; digits
  print as they arrive and close into a sequence after 1 s), **ICAO
  SELCAL** (all 32 tones of Annex 10 Vol III Table 3-1 including SELCAL
  32, two ≈1 s pulses with a 0.2 s gap decoded to the four-letter code) and
  **EAS/SAME** (47 CFR 11.31: 520.83 Bd AFSK, 0xAB preamble, the ZCZC
  header voted byte by byte across its three bursts, originator / event /
  state tables, NNNN end of message, 853 + 960 Hz and 1050 Hz attention
  signals). Each is its own Decoder Activity session with a bookmark and
  waterfall marker per detection, a log of UTC, dial, code and reading that
  is kept across relaunches (last 500), and a **SELCAL watch** — type a code
  in the window or tell the Crab “alert me on SELCAL AB-CD” — that toasts
  and notes the call when it is heard. Receive only; the FM sub-audio
  filter and CTCSS squelch are unchanged. `docs/DigitalModes-Window.md`.
- **Import third-party I/Q recordings** (#280): File ▸ Open IQ Recording…
  and Decode ▸ Decode a Recording… now open two-channel I/Q WAV files from
  other receivers and programs — RIFF/WAVE with the RFSpace `auxi` chunk
  (SpectraVue, SdrDx, HDSDR, SDRuno, Elad SW2: centre, start/stop time,
  A/D rate, bandwidth), SDR# (`SDRSharp_…Z_<Hz>_IQ.wav`) and SDR++
  (`baseband_<Hz>Hz_…`) names, Perseus files (`rcvr` chunk or a kHz token in
  the name), KiwiSDR browser / kiwirecorder captures (`kiwi` GPS stamps, one
  `data` chunk per packet, or the `…Z_<kHz>_iq.wav` name) and any other
  stereo WAV, for which a small open sheet shows the whole-file overview
  (format, encoding, rate, duration, chain rate) and asks once for the
  centre frequency and UTC start, with an I/Q swap for mirrored recorders.
  Whatever was learned is kept beside the file in a `.hiqmeta` sidecar, so
  the recording then replays, scrubs on the Band DVR timeline and decodes
  offline exactly like a `.hiq`. 8/16/24/32-bit PCM and 32-bit float,
  WAVE_FORMAT_EXTENSIBLE, odd-sized chunks and overrun or zero `data` sizes
  are handled; RIFX, RF64, other encodings and mono files are refused with
  the reason. Files are streamed in 20 ms blocks (a 2 GiB file probes in a
  few reads) and resampled to the nearest 48 kHz × 2ⁿ chain rate (KiwiSDR
  12 kHz → 48 kHz, Perseus 125 kHz → 192 kHz, SDR# 2.4 MHz → 1.536 MHz);
  `.hiq` is unchanged. `docs/IQImport.md` lists the layouts and limits.
- **1200 Bd packet and parsed APRS on the heard map** (#287): the Packet /
  APRS decoder in Digital Modes now runs at 300 Bd (HF, 1600/1800 Hz) or
  1200 Bd Bell 202 (1200/2200 Hz) — a speed picker beside the mode menu,
  persisted, and a Preset menu for 6 m APRS (50.620 MHz NFM, 1200 Bd) and
  30 m APRS (10.1476 MHz LSB, 300 Bd); 2 m APRS is reachable only through a
  transverter profile. Both speeds share a new analytic-signal front end
  (mix to the tone-pair centre, 21-tap low-pass, one-bit correlators) that
  bought about 3 dB at 1200 Bd: fixture frames decode at 8 dB S/N in 3 kHz,
  at 12 dB C/N through the production NFM discriminator and clean through
  the USB detector; 300 Bd fixtures are unchanged. Every APRS UI frame is
  parsed per the Protocol Reference 1.0.1 — uncompressed, compressed and
  Mic-E positions, timestamps, course/speed, PHG/RNG/DFS, altitude, weather
  (positional and positionless), messages/acks/rejects/bulletins, objects
  and items (live or killed), status with locator, raw telemetry, queries,
  third-party and NMEA — into a summary column in the packet panel, a
  Decoder Activity diagnostic per frame and an **APRS** layer on Stations
  Heard: stations, objects and items at their exact positions with a glyph
  per symbol class, hover for symbol, age, motion, weather, comment and
  digipeater path, fading over two hours, bounded to 512 with Clear APRS.
  Crab: `decode.packetSpeed`. Receive only.

### Documentation

- Record the verified 2026.1022_001 publication (release run 39793481845, DMG
  sha256 0ace24c7…1c06, VirusTotal 0/75, mirror e0391f9/0451ad9, website
  14:42Z) and mirror the two new operator guides (receive filter phase, logger
  broadcasts) to the public repository.

## [2026.1022_001] — 2026-10-22

### Features

- FT8/FT4 decode panel: live-list **filters** (CQ, directed to me, new
  call / new DXCC / new grid from the logbook, minimum S/N; shown-of-total
  count, Show all), **WSJT-X-style row colours** with a Light/Dark-aware
  palette and a legend (my call, new DXCC, new grid, CQ, logged — classified
  by a pure function against the logbook), a **cycle indicator** (EVEN/ODD
  plus seconds into the slot on the sequencer's corrected clock), a saved
  **CQ ON Next / Even / Odd** parity preference (resolved in the panel; the
  sequencer's parity hand-off is staged separately) and an opt-in **FOLLOW**
  that moves the panel's receive offset (never the VFO or the TX offset) to
  the caller's tone on Reply (#271). Filters and colours never change what
  is decoded, exported, uploaded or sequenced. `docs/DigitalModes-Window.md`.
- Add an opt-in **Filter phase** control to the receive filter popover (Linear /
  Low latency (experimental), also Crab `rx.filterPhase`, saved per radio) (#221).
  Low latency rebuilds the 513-tap channel filter as a minimum-phase filter of
  the same design — same width, skirts and stopband (magnitude within 1e-5 dB)
  — so SSB audio reaches the speaker about 20 ms sooner (measured 47 → 27 ms to
  the audio callback at 96 kHz) and a 100 Hz CW filter about 6 ms sooner. It
  applies to USB/LSB, CW and DATA on the main receiver only; AM/SAM, DSB, FM,
  the SUB receiver, diversity and every decoder keep the linear-phase filter,
  and the default is unchanged. Buffering, network and audio-device latency are
  not affected; a listening comparison is still owed. `docs/ReceiveFilterPhase.md`.
- Export a contest log as **Cabrillo 3.0** from the QSO Log's Export menu
  (#269): a persisted per-contest header form (CALLSIGN, CONTEST, every
  CATEGORY-* line, CLAIMED-SCORE, CLUB, LOCATION, NAME, ADDRESS, OPERATORS,
  SOAPBOX, CREATED-BY), contacts chosen by the current or a saved filter plus
  a UTC day range, fixed-width QSO lines with kHz frequencies and the
  CW / PH / FM / RY / DG mode mapping, and a preview that lists every contact
  whose exchange or RST had to be left empty or defaulted — nothing is
  invented silently. ADIF export is unchanged.
- A **Statistics** window off the QSO Log (#270): contacts per UTC day, month
  and year, per band, per mode, per DXCC entity and continent, worked versus
  confirmed (LoTW, recorded QSL, or either), for the full log or the
  workspace's current or a saved filter, as native bar/line charts in the
  active palette (Light and Dark) with a table beneath each chart and CSV
  export of every table. The computation (`LogbookStatistics`, package-
  compiled and pinned against an independent tally across UTC day / month /
  year boundaries) runs on its own serial queue off the main actor and is
  cached per log revision, so an unchanged log never recomputes; the
  100,000-contact fixture computes in about 0.15 s optimised. Logbook
  persistence is unchanged. `docs/Logbook.md` › Statistics.
- SSTV now decodes 41 modes: Martin M3/M4, Scottie S3/S4, Robot 8/12/24
  black-and-white, Wraase SC2-60/120/180, Pasokon P3/P5/P7, the MMSSTV
  MP73–175, MR73–175 and ML180–320 families (16-bit VIS words) and FAX480
  join the original fourteen as table entries with three new colour plans
  (luma-only, line-sequential RGB, 4:2:2 YCrCb). The VIS detector reads the
  MMSSTV 16-bit header; the manual-mode picker, Decoder Activity, slant/
  phase correction and PNG export cover every mode; every new mode has a
  synthesize→decode fixture, damaged standard/16-bit headers are rejected
  and recovered from, and the original fourteen are pinned bit-identical
  (#263). AVT 90 (header-based sync, no line sync) is not included.
- **WSPR decodes on the Stations Heard map, with great-circle paths** (#272).
  Each WSPR decode from the Digital Modes window (call, grid, dBm, S/N, drift,
  slot UTC) now feeds the same bounded heard-grid store as FT8/FT4, tagged with
  its source, and the map gains FT8 / FT4 / WSPR layer checkboxes plus a
  **Paths** layer: great-circle lines from the station grid (validated as in
  #234; no grid, no paths) to each heard station, shaded by S/N from blue
  (−30 dB) to orange (+10 dB), fading over 30 minutes. Paths crossing the
  antimeridian are split at ±180° so nothing is drawn the long way round.
  Bounds: 4,096 grid pins (unchanged), 256 station paths (oldest decode
  evicted), at most 67 coordinates per path. The WSPR decoder also reports
  frequency drift. Optional **Upload WSPR reports to wsprnet.org** sits under
  Settings › Station beside the PSKReporter switch: off by default, needs a
  callsign and a valid grid, posts the fields the public WSJT-X and
  rtlsdr-wsprd clients send (`function=wspr`, `rcall`, `rgrid`, `rqrg`,
  `date`, `time`, `sig`, `dt`, `drift`, `tqrg`, `tcall`, `tgrid`, `dbm`,
  `version`, `mode=2`), exactly once per decode with three bounded attempts,
  never from a replay or the time machine, and never on the decoder's thread.
- QPSK31 / QPSK63 / QPSK125 receive beside PSK31/63/125 in the Digital Modes
  window (#260): rate-1/2 K=5 convolutional code (0x17/0x19) with a 16-state
  soft Viterbi, upper- or lower-sideband phase sense (LSB-sense switch), a
  coarse ±50 Hz carrier search on top of the fine AFC, and gates that keep a
  BPSK text or the other phase sense from printing garbage. Decoder Activity
  names the variant (PSK31 … QPSK125); "monitor qpsk63" picks it. Receive only.
- RSID receive detection (#261): the Reed-Solomon mode identifier that
  fldigi, MultiPSK and iDigi send before a transmission (16 tones, 10.766 Bd,
  172 Hz, RS(15,3) over GF(16)) is read across the whole audio passband
  whenever a hosted text decoder or the Contestia decoder is on. Each
  identifier is reported with mode, audio frequency, UTC time and S/N in the
  Digital Modes window and Decoder Activity; **Switch here** selects the
  matching decoder with its parameters (Olivia/Contestia tones and bandwidth,
  MFSK preset, PSK rate, THOR/DominoEX speed, RTTY baud) centred on the
  identifier's frequency, and an **Auto-switch** setting (off by default,
  `decode.rsidAutoSwitch` for the Crab) follows them. Only the decoder centre
  moves — never the VFO. Codes without a hosted decoder are shown by name. QPSK31/63/125 identifiers hand off to the new QPSK decoder.
- **Callsign lookup** from QRZ.com (XML interface) or HamQTH (XML) fills
  station details into the logbook (#265): name, QTH, grid, country/DXCC,
  state, QSL manager, email and CQ/ITU zones. Runs after every logged contact
  (LOG IT, FT8/FT4 auto-log, Crab quick log) and on demand from the contact
  editor's new **Look up** button; only fields that are still empty are
  written, and the provider plus UTC lookup time are recorded on the contact
  (`APP_HERMITSDR_LOOKUP_SRC` / `_TIME`, exported with the ADIF). Settings ›
  Station gains the switch (off by default), a QRZ.com / HamQTH picker,
  username and a Keychain-only password with a status row that reports
  no-account, not-found, login-rejected and session-expired states; the
  editor shows the same states. One session per provider with automatic
  re-login on "Session Timeout" / expired-session replies (HamQTH renewed at
  55 minutes), at most one request per second and 60 per 10 minutes, a
  512-entry 24-hour LRU cache, a bounded queue and cancellation on disable
  or quit. ADIF imports are not looked up automatically. Fixtures replay
  recorded QRZ/HamQTH XML (success, not found, expiry → re-login, malformed,
  HTTP error) through a scripted transport; no network. `docs/Logbook.md`.
- **Logger broadcasts** (#267, Settings › Station › Logger broadcasts, both
  feeds off by default): the **WSJT-X UDP protocol** — Heartbeat, Status,
  Decode (FT8/FT4 from the native decode panel; JS8 never), Clear, QSO Logged,
  Logged ADIF and Close — to a unicast host or multicast group (127.0.0.1:2237
  by default, multicast TTL 1) so GridTracker2, JT-Bridge, MacLoggerDX,
  RUMlogNG and any WSJT-X-aware logger see HermitSDR like WSJT-X; inbound
  **Reply** selects the decoded station exactly as a click on its row does
  and **Halt Tx** presses the panel's STOP (both behind a second switch, off
  by default; nothing can key, arm or enable TX). **N1MM Logger+**
  `contactinfo` / `contactreplace` / `contactdelete` XML on every logged,
  edited or deleted contact (port 12060 by default; imports and restores are
  not broadcast). Own owning queue with a bounded (256) send queue, a
  bounds-checked inbound decoder that refuses malformed frames, and a Settings
  status row with sent / received / dropped counts. Byte-exact fixtures in
  `LoggerBroadcastTests`; `docs/LoggerBroadcasts.md`.
- **MFSK picture reception** (#262): the Digital Modes MFSK decoder now
  receives the pictures fldigi and Shortwave Radiogram embed in MFSK16/32/64/
  128 text. The fldigi `Pic:WxH[C][p4|p2];` header in the decoded text
  switches the modem to analog-FM pixel sampling at 1000 / 2000 / 4000
  pixels per second (deviation ±bandwidth/2, colour line-sequential RGB or
  greyscale, fldigi's picture passband), the first pixel is derived from the
  coder pipeline to the sample, the picture paints row by row under the
  text, auto-saves as `MFSK-<mode>-<date>.png` with reception metadata
  through the SSTV/WEFAX PNG path, appears in Decoder Activity as its own
  session with a time-machine bookmark, and can be re-rendered with slant /
  shift sliders and saved again; text resumes cleanly afterwards. New
  MFSK64 and MFSK128 presets and an MFSK16/32/64/128/8/4 variant picker
  (persisted `digitalMFSK`, also `monitor mfsk32` for the crab); the MFSK
  default centre is now 1500 Hz as documented. Fixtures cover clean, noisy
  (documented to 0 dB) and ±5 Hz-off pictures in three modes with text on
  both sides; `docs/DigitalModes-Window.md` § MFSK pictures.
- **Decode a Recording…** (Decode menu, #264): run a `.hiq` IQ recording
  (including Band DVR segments) or a WAV audio recording through FT8/FT4,
  SSTV, Weather Fax, CW, RTTY, Contestia, ALE or any Digital Modes decoder
  faster than real time (Max / 10× / 1×) on a private copy of the receive
  chain, with pause, cancel and progress. Slot-clocked decoders take their
  slot boundaries, and every session its timestamps, from the recording's
  clock, not wall time; results are badged REPLAY in Decoder Activity and
  never reach PSKReporter, wsprnet, the FT8 sequencer, Discord or the
  transmitter. A fixture decoded at 1×/10× and Max is result-identical
  (`OfflineDecodeTests`; a 61 s 48 kHz four-slot FT8 IQ recording decodes
  in 0.13 s Release / 2.2 s Debug on an M4 Pro, ≈470× / ≈27× real time;
  PSK31 audio ≈320× in Debug). The FT8 engine now keeps a bounded list of undelivered slot
  results instead of one, so several slots decoded between two main-queue
  turns are all presented. `docs/DigitalModes-Window.md`.

### Fixes

- Quick repeated clicks on a dial digit no longer have to open the MHz entry:
  the step menu gains **Double-click a digit types a frequency** (on by
  default). Off, every click on a digit steps, and a double-click on the
  decimal point or the MHz label still types a frequency (#259).

### Documentation

- Document the console defaults, inline filter options, bottom weather group
  and read-only processing telemetry with its unavailable/stale states.
  Correct the stale engineering note about Keychain-backed credentials.

## [2026.1020_001] — 2026-10-20

### Features

- Add observed NOAA noon F10.7 solar flux (SFI) beside Kp, with UTC observation
  time, units, hourly refresh and a 48-hour freshness limit (#251). Crab can
  read both observations through its existing band-conditions tool.

### Ask The Crab

- Add searchable, paged capability discovery and typed app settings/commands for
  both AI providers, with navigation to every feature and real execution receipts.
  Match natural words and common aliases to native camel-cased control names.
- Connect Media Deck URL/pad playback, transport and capture/TX status. Handle
  explicit video requests without model generation; refuse unrelated receiver
  changes, invented URLs and accidental local-to-air/stream routing.
- Add explicit-request integration commands and locally enabled native Hell/ALE/
  single-attempt WSPR operations. Preserve ARM, policy, ownership, protection and
  wire leases; expire temporary media Auto PTT authorization with the clip.
- Keep unregistered workflows honest, public chat isolated and how-to questions
  free of mutations. Add focused and isolated actual-owner regression coverage.

### Fixes

- Keep fixed-black console header and glowing instrument controls readable in
  Light, including weather chips and disabled/hover/pressed faces; retain Light
  colors in the classic header and auxiliary windows (#258).

- Make Pause/Resume All reach captured YouTube players, keep requested resume
  pending until confirmed Playing, and silence/discard captured ring data across
  transport transitions with a consumer-owned atomic generation (#257). Preserve
  a pause requested before the embedded player becomes ready.

- Reject non-finite and oversized YouTube/pad trim times before native player
  integer conversion, preserving valid share times and explicit overrides (#256).

- Bound embedded YouTube startup to 30 seconds and surface script-load errors;
  bind player callbacks, command sinks and timeouts to each exact play attempt,
  including same-pad restarts. Progress cannot manufacture playback (#255).

- Preserve sanitizer build arguments when locating the remote-session smoke
  binary, so extended ASan/TSan checks use the product actually built (#252).
- Wait for P1 receiver/rate/frequency registers before test sample generation;
  pin the RUN-before-register race without changing wire behavior or relaxing
  exact sample assertions (#250).
- Reject typographic negation, deferred send requests and incidental route
  words in Crab media titles/URLs. Honor explicit on-stream routing, refuse
  unrequested inherited stream routes on resume, and reject negative or
  decimal/exponent-suffix WSPR power matches, including separated minus signs
  and written negative values (#254).
- Give Native Transmit a narrow immutable presentation snapshot, suppress
  duplicate updates and keep receiver/meter traffic out of the form (#60).

- Make Transmit the menu home for sending tools: direct Feld Hell, ALE and WSPR
  tabs; FT8/FT4 workspace; JS8/MAGNET; Media Deck/Auto PTT and audio-source controls.
  Label waterfall save/share and local-only image experiments distinctly.
  Menu navigation cannot retarget an active native program or start sending.

- Let Native Transmit mode checkboxes work while SAFE so messages and schedules
  can be prepared before ARM. Pin mode selection and live send-readiness guidance
  above the scrolling form, add Open TX Controls, and disable send actions until
  ready. ARM and all transmission-time interlocks remain required; selection or
  later arming never starts a transmission.

### Research

- Pin current WDSP 2.11 NNR sources for #189 and document model/rate, latency,
  initialization and distribution questions. An isolated M4 Pro probe measures
  four models (p99 2.02–4.33 ms per inference frame), with manifests and original
  probe glue; FFT/resampling, full-chain cost and listening remain unmeasured.
  No application dependency, model weights or receive-processing change is added.

### Documentation

- Synchronize menu maps, operator/Crab directions and feature guides with the
  Transmit navigation; LUMEN now links directly to its local setup controls.

- Record verified autonomous 2026.1018_002 publication, exact-source CI and clean
  signed/notarized DMG, independent native rollback, three scoped issue closures,
  production-chain research, public guide/mirror and HTTPS website verification.

## [2026.1018_002] — 2026-10-18

### Features

- Add the Web Console's installable PWA/offline shell (#248, part of #91): local
  manifest/icons, a single marked static-shell cache, explicit update/disconnect and
  removable browser-local offline copy. Configuration, pairing responses and
  receiver/audio/spectrum data are never cached. Secure-origin install/offline
  requirements remain explicit; ordinary LAN HTTP continues to work online.
- Disable browser receive editors while disconnected/read-only and until a new
  full snapshot arrives; offline views clear receiver imagery and indications.

### Fixes

- Cancel queued Web Audio on Listen-off, disconnect/offline and stream gaps;
  bound pending sources and cancel old nodes before backlog rescheduling (#249).
  Reject zero-length, oversized and unsupported-rate audio frames before Web Audio.
- Measure the native updater smoke's health deadline from a monotonic child-
  launch timestamp (#247), including deliberately delayed exec. Preserve the
  production helper, frozen handshake, timing thresholds and all recovery cases.

### Research and verification

- Extend #221 with an offline production-source RX pipeline/minimum-phase probe,
  source-identity comparisons, decoder/adjacent-signal cases and modeled Mac/radio
  output queues. Keep the application filter and default unchanged; modeled
  sample-clock results are separate from physical latency and listening.
- Add PWA routing/cache-policy, delayed-response cloning, and real-browser
  offline/update/reconnect/cache-eviction checks,
  and the updater timing regression to routine CI. No new dependency or service.

### Documentation

- Document browser install/offline/update/removal boundaries and production-pipeline
  latency qualifications; mark the native TX guide as available since 001 while
  retaining all operator acceptance requirements.
- Record verified combined 2026.1018_001 publication, exact-source CI, signed/
  notarized clean-scanned DMG, independent downloads and updater rollback,
  issue disposition, public guides/mirror and HTTPS website verification.
  Preserve published release notes and remaining hardware acceptance.

## [2026.1018_001] — 2026-10-18

### Features

- Pin optional UTC time lines to acquired 2D waterfall rows: Off, 15/30 seconds,
  1/5/10/15 minutes. Labels follow the history and captured Metal scene;
  file replay uses the recording's original start time and playhead.
- Save up to 30 named console layouts, including panel visibility, dimensions
  and workspace tabs. Recall, replace and delete from View → Console Layout
  Presets; radio settings and decoder enable states remain independent.
- Add one-hour, in-memory performance history with 1/5/15/60-minute charts
  for process CPU, resident memory and main-actor tick delay. Missing samples
  and pauses remain visible as gaps; no telemetry service or dependency added.

### Verification

- Add regression coverage for layout validation/persistence scope, timestamp
  interpolation/discontinuities/ring wrapping, bounded GPU labels, CPU deltas
  and bounded chronological history. Hardware acceptance remains pending.

### Features

- Add Waterfall Postcard Studio to File, the capture popover and Features:
  Clean / Observatory / Tabloid / Crab Emergency frames, editable local Crab
  captions, crop/circle/arrow/text tools, crab/UFO/monster/goblin stickers,
  recent logged-contact cards with optional grid-center distance, and labeled
  before/after captures with independent acquisition timestamps. Captures
  retain their displayed RF frequency/mode/span; decoration is export-only.
- Record bounded 6- or 12-second waterfall animations (up to 24 frames),
  preview the loop and export GIF through Save / Share. PNG export, clipboard,
  configured Discord delivery and explicit Mastodon/Bluesky previews reuse
  existing destinations. No account, background posting or RF operation is
  enabled by opening the studio.

### Tests and documentation

- Add recipe validation and production bitmap/GIF export fixtures, invalid
  input checks, visible-span comparison checks and studio operator guidance.
  Physical radio capture and external-service delivery remain operator checks.

### Features

- Add session-approved Control API TX with local ARM, bounded PTT/TUNE leases,
  microphone jitter buffering and protocol-queue MOX expiry (#122).
- Add native Feld Hell text/raster TX, live ALE caller integration and finite
  UTC WSPR schedules in Transmit → Native Transmit (#223, #72, #174).
  Preserve coordinator/protection gates, exclusive input through RF tails,
  generation-scoped audio cancellation and amplifier limits. Software checks
  are separate from still-required operator-approved dummy-load acceptance.

### Documentation

- Track the completed Postcard and console/runtime delivery in #246; add their
  production render/session/runtime smoke scripts to routine CI.
- Combine the completed Postcard, console/runtime and native TX software for
  owner-authorized publication; retain hardware acceptance on all four TX issues.
  Publish their operator guides and the revision-3 Control API contract.

- Record verified combined 2026.1016_002 publication, exact-source CI,
  notarization and 0/75 final-DMG scan, public checksums, downloaded-app startup
  and updater rollback, mirror/website verification and Claude handoff.
  Published version sections and immutable assets remain unchanged.
- Record verified 2026.1015_002 publication, eight feature closures,
  exact-source CI, native interval/JSON export evidence, public checksums,
  notarization/scan and downloaded-app rollback, mirror/site receipts and
  Claude's remaining paused/review-only work. Published release notes and
  assets remain immutable.

## [2026.1016_002] — 2026-10-16

### Features

- Include the earlier unpublished morning batch: bookmark CSV export (#243)
  for the whole library or displayed results, with stable IF units and
  formula-safe names; searchable Decoder Activity history with decoder/outcome
  filters (#244); and live DVR export duration, IQ-pair and file-size previews
  backed by complete on-disk samples (#245). JSON remains the bookmark restore
  format, live decoder sessions remain visible, and DVR confirmation rechecks
  the source before export.

- Complete the browser receiver-control request (#201) with custom filter
  width and shift in Hz, advertised mode bounds, Apply/Revert and native
  numeric validation. In-progress fields survive state updates; only edited
  fields are sent, and mode changes discard the old draft. Read-only and
  disconnected sessions cannot edit. Existing receive-only pairing, grants,
  server limits and tuning holds remain authoritative. Match the browser
  receive footprint to the native geometry, including voice/data sideband
  offsets and RIT.

### Tests and documentation

- Compare the page's actual receive-footprint JavaScript with the native
  receiver geometry in every mode, with shifts and RIT.
- Extend the real-page, production-server browser smoke over plaintext loopback
  and throwaway TLS for custom filters, invalid values, draft preservation,
  partial edits and mode/permission/session transitions.
- Reconcile the deskHPSDR capability catalog (#139) with current source and
  issue status, preserving separate TX-review and hardware acceptance work.
  Document the completed browser scope and the broader #91 follow-ups. Record
  successful exact-source CI, measured browser acceptance and both closure
  receipts in the Claude handoff. Prepare the combined 2026.1016_002 release
  with both morning batches and retain separate hardware/TX acceptance gates.

## [2026.1016_001] — 2026-10-16

### Features

- Add bookmark CSV spreadsheet export (#243) for the whole saved library or
  displayed search/sort results in either layout. Preserve IDs, stored IF
  frequencies and all optional receiver/FM settings; use UTF-8, stable numeric
  units, proper quoting and formula-safe user text. JSON remains the portable
  backup/restore format. File writes use the existing atomic utility worker.
- Add local Decoder Activity history search and decoder/outcome filters (#244),
  with result counts, Reset and empty states. Search stored summaries,
  diagnostics, bookmark labels and MHz/Hz frequencies; live sessions stay
  visible and Clear all history explicitly clears the entire retained list.
- Add live DVR export previews (#245): inspect complete on-disk samples off
  the UI/audio paths, then show available/selected duration, IQ pairs and
  estimated file size as offsets change. Invalid ranges have immediate
  feedback and native save validation. Confirmation rechecks the source;
  closing the DVR window cancels pending inspection without opening a late
  panel, while an authorized export can finish independently.

### Tests and documentation

- Add pure CSV, history-query and actual-file preview fixtures; extend real
  transfer-controller checks for CSV and asynchronous preview ownership.
  Update the compiled operator manual, catalog and capability matrix; record
  measured software/native acceptance, successful exact-source CI and closure
  receipts for Claude. This version is prepared for the next release; no new
  DMG was published in the morning batch.

## [2026.1015_002] — 2026-10-15

### Features

- Add session-only **SAT / Reverse SAT linked VFO tuning** (#220). Either
  dial can lead; both IF values are validated together using displayed RF
  deltas, including inverting transverters. Wheel/dial/key, B entry, SUB,
  CAT and remote commands share the owner gate; remote steps acknowledge
  refused pairs as refusals. Invalid pairs are refused
  atomically; RIT/XIT remain independent. Band/bookmark recall, copy/swap,
  transverter selection and new sessions restore independent dials. Linked
  tuning holds while TX is armed or active and never arms or keys RF.
- Add **portable bookmark JSON libraries** (#236): native import/export in
  both layouts, whole-file validation, 1 MiB / 2,048-memory bounds,
  duplicate-safe merge and conflicting-ID reassignment. Existing memories
  are retained and import never tunes. Stored frequencies remain IF Hz;
  no transverter profile, unrelated settings or credentials are exported.
- Add **bookmark search** (#238) by name, mode and MHz/Hz frequency,
  case/diacritic-insensitive all-word matching, result counts and empty-state
  guidance. Filtering preserves stored order; add/import/export stay visible.
- Add **bookmark display sorting** (#240): saved order, name or frequency,
  combined with search and stable ties. Sorting never reorders persistence
  or recalls a memory. The current ordering stays visible and accessible.
- Add **in-place bookmark renaming** (#239) with native text editing and
  Save/Cancel. Renaming preserves identity, position and every saved station
  field; invalid names and missing/deleted memories cannot change the library.
- Add **DVR segment export** (#237) through a native save panel. A bounded
  utility-worker copy preserves v1/v2 headers and complete on-disk IQ pairs,
  excluding later appends, incomplete pairs and buffered samples. Opened
  segments survive pruning; failed/shortened copies preserve an existing
  destination. Export outside the rolling shelf without stopping or replaying
  the receiver.

- Add optional **DVR export intervals** (#241): native start/end offsets,
  validation against the opened on-disk snapshot, inward whole-pair rounding
  and a timestamp advanced to the actual first retained sample. Whole exports
  remain byte-identical; sample rate, IF center, transverter mapping and every
  other header byte are preserved. Invalid intervals and timestamp overflow
  leave any existing destination untouched.

- Add **displayed-results bookmark export** (#242). The single-level export
  menu offers the whole library or the current search/sort results with
  counts; empty result export is disabled. Subset export preserves displayed
  order and memory IDs while leaving the library and receiver unchanged.
  Library imports use bounded regular-file reads and reject pipes/devices;
  explicit transfer descriptors use close-on-exec.

### Tests and documentation

- Add focused pure-model/file tests and production-owner smoke coverage for
  linked tuning, bookmark merging, provenance, publication and inert lifetime
  behavior; register linked-VFO and file-transfer owner checks in CI. Adapt
  the SUB DSP fixture to shared VFO B routing and verify its gesture source.
  Update the compiled manual, feature catalog and generated capability matrix
  for the new workflows.
  Record software/native validation, remaining publication gates and Claude's
  paused/review-only hardware and toolchain work in the handoff.

## [2026.1015_001] — 2026-10-15

### Features

- Add **Harvest Vortex — Thanksgiving** and **Midnight Noel — Christmas**
  dynamic waterfall underlays (#227): copper feather mandalas, sculpted
  pumpkins, an emerald spiral tree, orbiting glass ornaments, wrapped gifts,
  kaleidoscopic auroras and drifting leaves/snow crystals. Both are opt-in,
  dark by default and independently configurable, with foreground signal and
  scenery brightness controls, High contrast, Freeze and macOS Reduce Motion.
  Procedural Metal uses fixed instance budgets and the existing signal overlay.

### Fixes

- Reject non-ASCII Maidenhead station grids before case conversion and
  geometry calculations (#234). Preserve valid lowercase, four/six-character
  grid centers and surrounding whitespace; cover all 32,400 four-character
  cells and Unicode numeral/case-expansion regressions.
- Preserve local SRT backups for long Unicode broadcast titles (#235). Bound
  sanitized filename titles to 200 UTF-8 bytes while retaining whole graphemes
  and the existing character cap; verify actual atomic writes and transcript
  round trips, including emoji, combining marks and oversized graphemes.

- Preserve Band Geology history at full retention (#232). New strata snapshots
  save the newest 2,880 layers, including the open minute; recover older valid
  2,881-layer files instead of rejecting the entire archive. The version-1
  format and live accumulation behavior remain compatible.
- Keep delayed DVR IQ appends out of replacement recordings after retunes,
  rate changes, interruptions, restarts or Clear All (#233). Reject superseded
  control generations before file effects and count dropped blocks; preserve
  ordinary queued IQ, no-op controls and automatic duration rolls. Add real
  recording-owner/file regression fixtures with default/ASan/TSan CI gates.

- Remove a minute-long shortwave schedule first-query stall by normalizing
  decoded string storage once before parsing (#230). Preserve all 9,289
  bundled broadcasts and Unicode/newline behavior; add an optimized snapshot
  equivalence and parse-time regression gate to CI.
- Reject impossible UTC clock fields and non-finite shortwave frequencies
  before they can qualify a malformed cache or downloaded schedule (#231).
  Preserve valid midnight/all-day rows, fractional frequencies and fallback;
  extend actual-owner cache fixtures and sanitizer checks.

- Recover immediately from corrupt/truncated fresh shortwave schedule caches
  and prevent pending refreshes retaining discarded schedule owners (#228).
  Preserve the bundled first-query fallback and reject failed transports.
- Validate LoTW activity HTTP status and parsed uploader contents before
  replacing the cache or badges; invalid fresh caches now refresh immediately.
  Keep one load cycle through bootstrap, download parsing and publication,
  and reject cancelled generations before starting HTTP or committing (#229).
  Actual-owner offline fixtures for both loaders run normally and under
  AddressSanitizer/ThreadSanitizer in CI.

- Serialize country-file bootstrap, validation, cache cleanup and refresh
  publication (#226). Old work cannot overwrite a newer map or unlink its
  cache; a fresh but invalid cache now falls back and refreshes in the same
  startup. Downloaded data is parsed once off-main and atomically cached.
  Inert production-owner fixtures reproduce the old races and run in CI,
  including AddressSanitizer and ThreadSanitizer.

- Xcode 27: explicitly isolate Metal-view setup, native window-chrome owners
  and launch-notification ownership on the main actor; keep immutable logging,
  keychain identifiers and schedule decoding accessible to background work
  without suppressing diagnostics (#214). Removed redundant builder/unsafe
  annotations and made intentionally discarded results explicit.
- Correct outer callback captures in CAT, background data refresh and streaming
  lifecycles. The keep-awake timer no longer retains its owner, and owner
  destruction releases the active display-sleep assertion and heartbeat (#224).
- Migrate receive decoders and speaker analysis to Accelerate's supported
  discrete Fourier transform API, retaining split-complex geometry, buffers
  and numerical behavior (#214). RF Vision uses the supported Metal math
  options with the same safe arithmetic and precise functions as before.

- Keep cancelled Clublog responses from publishing after an off/on toggle,
  overwriting a newer cache, clearing the current loading flag or orphaning
  the active request. Current-generation ownership is checked before any
  callback effects; inert success/cancellation/cache fixtures cover the race
  (#225).

### Verification

- Add holiday configuration/persistence/clock tests and an actual-renderer
  Metal API validation gate for 1,164 frames, signal contrast, clipping,
  bounded detail and animation/freeze/Reduce Motion. Run the GPU gate in CI;
  refresh the generated feature inventory and bundled operator guidance.

- Add exact transform-backend comparisons, including JS8's 3840-point transform,
  cancelled CAT-peer lifetime checks and inert keep-awake resource tests. The
  keep-awake lifetime fixture also runs in CI.

### Research

- Added an offline, SDK-only channel-filter latency/response probe and an
  original minimum-phase prototype for #221. It reports Float32-coefficient
  phase delay, magnitude error, impulse energy/ringing and delivery batching;
  no receiver setting, default, audio buffer or transmitter filter changes.

### Documentation

- Recorded verified 2026.1014_003 publication, exact-source CI, public hashes,
  notarization/scan, mirror/website receipts and the paused operator-testing
  state. Runtime release notes and assets remain unchanged.

## [2026.1014_003] — 2026-10-14

### Features

- Added named receive DSP presets with full preview, current-mode filter
  adaptation, persistent rename/remove/undo and preserved hardware/TX domains
  (#218). Corrupt libraries remain intact and read-only.
- Added optional automatic AGC threshold from post-EQ/pre-AGC noise with
  bounded slew, manual takeover and remembered manual gain; per-radio intent
  persists, unsafe/replay states pause and independent SUB stays manual (#217).
- Added 300–1000 Hz CW receive pitch shared by filter, APF, decoder, binaural
  center and markers; RF dial and keyer sidetone remain independent (#219).

### Changed

- Replaced the small waterfall zoom buttons with a prominent full-width slider
  above the waterfall, logarithmic ×1–×32 travel and a large readout. It stays
  visible at narrow window widths; existing zoom/menu/pinch commands remain.
  Native slider focus owns arrow adjustments instead of retuning the VFO;
  held-action release continues to precede all focus gates.
- UTC and local clocks share a single red seconds/hundredths group (`SS.hh`),
  with smaller fractional digits; separate hour/minute rows retain zone/DST.

### Fixes

- Migrated package/CI/smoke tooling to Swift Build with products outside synced
  source trees, automatic app-only exclusions and a smoke-probe linking adapter
  for aggregate objects/modules. Source/fixture xattrs and app signing retained.

### Verification and performance

- Added bounded in-place percentile selection for Auto AGC analysis; selection
  equivalence, manual preference ownership and lifecycle holds have production
  fixture coverage. Receive-profile and SUB fixtures cover selected pitch,
  automatic intent and legacy radio defaults.
- Final full regression: 2672 tests, 7 skips, no failures; targeted receive/CW
  tests passed under Address/Thread Sanitizer. Production smoke/audit gates and
  optimized benchmark passed. Native Demo preset/zoom/clock checks and one
  operator-assisted Square voice-net Auto AGC comparison are recorded separately
  from software fixtures; the live voice test reported clear, steady speech.

### Documentation

- Added public operator guides for Auto AGC threshold, named receive presets
  and CW listening pitch; release mirror validation includes all three.

- Filed native Feld Hellschreiber transmit request #223; the current digital
  Hell decoder remains receive-only.

- Surveyed piHPSDR against current capabilities and existing issues; #222
  catalogs five scoped additions (#217–#221), with pinned source evidence
  and acceptance criteria. No upstream code imported.

- Recorded first operator-assisted main Adaptive NR listening on a real 40 m
  net: MMSE at 50% preferred to Minimum, no pumping/watery sound reported;
  gain smoothing produced no noticeable difference. Single-net evidence,
  broader #189 scope and SUB/weak-signal acceptance remain open.

- Recorded operator-assisted SquareSDR 2 v75 receive acceptance: DATA-U/L CAT
  mode/filter-edge readback and native UI, plus physical headphone output,
  level reduction and codec switch-off. TX, HL2 and chip identity remain
  unverified; #126/#209 retain their broader open scope.

- Recorded the verified 2026.1014_002 publication, public hashes/scan verdict,
  mirror/website update, closed issues and successful exact-source CI rerun in
  the canonical handoff. The released runtime and dated changelog are frozen.

## [2026.1014_002] — 2026-10-14

### Fixes

- **Failed updater rollback preserves the recovery point (#215).** When the
  previous app cannot be verified or moved back, the helper keeps it in a
  uniquely named folder beside the app and includes that path in its recovery
  notice. The replacement reports its own failed first start once. It also
  protects unacknowledged backups left in `.update.*` by older installed
  helpers from ordinary startup cleanup. Successful updates still clean up;
  an interrupted, unacknowledged backup may require manual recovery/removal.
  The startup handshake flags and required record keys remain compatible.
- **Serial-line adapters reopen in order (#215).** Real-port path changes use
  one runtime's close/open state machine. Rapid disable/enable, restore and
  demo-source changes drain the previous exclusive descriptor before opening
  another. Quit waits for an already queued close within its existing bound;
  snapshots from superseded configurations are discarded. No staged keying
  behavior or HUPCL polarity changes.

- **Xcode 27 serial-actor sanitizer ordering (#214).** Serial-line actors keep their
  existing queues but enqueue Swift jobs through an explicit Dispatch-backed
  executor. A standalone async-actor probe reproduced TSan reports with exact
  counters and no overlapping queue operations; the bridge cleared repeated
  probe runs. No sanitizer suppression or transmitter behavior change.

### Performance and verification

- JT65 receive downconversion (#216) uses mirrored circular FIR history instead of
  shifting four arrays per sample. The FIR coefficients, oldest-to-newest sum
  order, phase and output pacing are unchanged; regression fixtures compare
  every output bit with the prior implementation across irregular blocks and
  copied state. An opt-in Release timing comparison records the local cost.
- Added failed-rollback native checks with real signature rejection and
  preserved/legacy folder layouts, deterministic delayed-exclusive-port and
  queued-quit tests, plus the JT65 parity fixtures. Full sweep results and
  remaining optimization opportunities are recorded in the release handoff.

## [2026.1014_001] — 2026-10-14

The first build on Xcode 27.0 / Swift 6.4 after the Mac's unattended macOS 27
update, plus a review sweep over everything added since 2026-09-29.

### Fixes

- **Kenwood / PowerSDR CAT: two malformed AGC commands could crash the app.**
  `ZZGT` with a non-ASCII numeral (one that counts as a digit in Unicode but
  not to the parser) and a signed three-digit `GT-05;` in the PowerSDR
  dialect both reached a force-unwrap and aborted the whole app, radio
  stream included, from any trusted CAT peer. Both now answer `?;` like every
  other bad argument. Found by the review sweep; regression tests added.
- **Serial lines (station I/O): editing the port path by hand no longer
  reopens the adapter on every keystroke.** The path field is a draft that
  commits on Return or when it loses focus; before, each character closed the
  port, drove both outputs inactive, tried to open the half-typed path and
  saved it. Three more hardening fixes in the same device: when the app quits
  it now waits (bounded) for the TX / TUNE outputs to be driven inactive and
  the port closed before exiting, so a test pulse in flight or an inverted
  output can never outlive the process; the inhibit input reads as INHIBITED
  while its level is still unknown (just opened, or right after a
  configuration change) instead of "clear"; and an unplugged adapter counts
  as one loss, not one per output, so the reopen backoff no longer jumps
  three rungs at once (the dead descriptor is released at once, too).
- **Kenwood / Thetis CAT: filter edges in DATA-U / DATA-L.** `SL`/`SH` and
  `ZZFL`/`ZZFH` treated the data modes as symmetric filters, so a 100…3100 Hz
  request landed at 700…3700 Hz and cut the low FT8 / RTTY tones; they now use
  the data modes' 100 Hz sideband edge like USB / LSB use their 300 Hz one.
- **Web console:** the panadapter and waterfall resume after the page
  reconnects (the spectrum subscription is per connection and was not
  re-sent); ⌘ / Ctrl / Option shortcuts such as ⌘R or ⌘A reach the browser
  instead of toggling RIT, ANF, NR, squelch or mute at the shack; automatic
  reconnection now really retries five times with backoff (a failed first
  retry used to end it); a shared link with a mangled fragment no longer
  leaves a blank page; audio frames are not scheduled while the phone's audio
  context is suspended (they piled up and played as a burst on resume); and
  the panadapter no longer blocks page scrolling on a phone.
- **OC outputs:** the panel's band label and "on the wire" bytes followed one
  band step behind the dial (the bytes actually sent were always right); the
  Full tune / Memory tune fields commit when they lose focus, not only on
  Return, and show the stored value again after a rejected entry.
- **CTCSS tone squelch** gains level hysteresis: once open it holds through a
  tone sitting at the opening threshold (a loud talker on low CTCSS
  deviation) instead of dropping audio for a quarter second every few
  seconds. No listening test yet.
- **Crash report prompt** only offers a report newer than the run that just
  ended; a two-week-old unrelated crash was eligible after a power loss.
- **MIDI mapping import** keeps one "before import" backup instead of a new
  file per import, forever.
- Two latent audio-device teardown bugs: the Media Deck process tap destroyed
  its CoreAudio objects twice when its IO proc failed to start, and an audio
  output released without being stopped could free its stereo scratch under
  a running render.
- The SSB carrier estimator's spectrum average no longer copies two spectrum
  rows per update on the radio thread (a Swift copy-on-write trap).

### Under the hood

- **Built with Swift 6.4 (Xcode 27.0).** The toolchain update arrived
  unattended on 2026-10-13; this release is the first compiled with it. One
  expression the new compiler could no longer type-check (the OBS overlay's
  event-stream header) was rewritten with identical bytes on the wire. Nothing
  else in the app changed for the compiler. The build system now pins SwiftPM
  to its native engine until the Swift Build migration (#214) lands.
- A timing-sensitive Speaker Tracker test now waits for the last event
  callback before asserting, so a parallel build no longer flakes it.

## [2026.1013_002] — 2026-10-13

Four open feature issues advanced in one cycle: the browser console, NetSDR
wideband rate switching, the adaptive noise reducer and the SUB receiver's
audio routing.

### Features

- **Web console: the rest of the receiver from your phone (#201).** The
  browser page now has RF gain (bounded by the radio's own range) and the step
  attenuator, NR / NB / ANF, squelch on/off and level, RIT on/off with a
  ±10 Hz / typed offset, split, and the shack's own volume and mute, kept
  clearly apart from the page's local Listen / Mute / volume. Every control
  follows the shack live. The step picker's new "shack step" entry moves the
  dial by the shack's own tuning step, so ◀ ▶, the arrow keys and the scroll
  wheel match what the operator set at the radio. While the shack is
  transmitting the page greys the dial, step, mode, band and VFO controls and
  says why instead of sending commands the server would refuse. Still receive
  only; nothing on the page can key.
- **SUB receiver output device (#165).** The SUB window's new **Out** picker
  routes SUB audio to its own output device instead of summing it into the
  main speaker mix; Mixed with main stays the default and is bit-identical to
  before. Routed separately, the SUB slider is the SUB device level, keyed TX
  mutes and fades it like the main speakers, and streams / Discord hear main
  only. A SUB output device that disappears falls back to mixed with a warning
  and a toast, and re-attaches by itself when it returns; the choice is saved
  per radio and older profiles load unchanged.
- **Adaptive NR: SNR-driven gain smoothing (#189).** Receiver DSP ▸ Noise
  reduction (adaptive) gains "Smooth gain (SNR-driven)", off by default. In
  frames the a-posteriori SNR says are noise alone the per-bin gains settle
  onto their ~100 ms time average; frames with speech keep the ordinary
  response. On synthetic fixtures the gain's temporal flutter in stationary
  noise drops 74 % (Minimum) / 43 % (MMSE) while the speech component stays
  within 0.3 dB and a block costs under 0.2 ms. Off is bit-identical to before
  (pinned against the frozen copy). Saved as `nrAdaptiveGainSmoothing` and in
  per-radio profiles. No listening test was done.
- **SUB receiver: own Adaptive NR noise estimate and gain smoothing (#189).**
  SUB NR ▸ Amount… offers Minimum / MMSE and Smooth gain independently of
  main; stored with the SUB DSP block, older catalogs decode unchanged (SUB
  stays on Minimum, smoothing off).

### Fixes

- **NetSDR: rate changes across the 16/24-bit boundary (#140).** Changing the
  rate while streaming between 384 and 1536 kHz no longer stalls the stream
  into the 5 s watchdog disconnect: the restart waits for the radio to go idle
  and re-sends sample rate and packet size with the RUN, the way a fresh
  connect does. A radio that keeps the previous bit depth after a rate change
  now streams 16-bit audio instead of silence, and the mismatch is logged.
  Data packets held back or rejected by the link are counted and the first one
  after each start is logged with its format, for bench diagnosis. Loopback
  verified only; the live check in both directions is still owed.
- **Adaptive NR Strength hover tip (#189)** said 2× and −25 dB; the code does
  1.6× over-estimation and a −20 dB a-priori SNR floor. The tip now quotes the
  code's law and a test pins it.

### Checks

- `WebConsoleTests` proves every command the page forms is a protocol command
  a browser session with Control can send (and a read-only one cannot); the
  web-console smoke drives the new controls through the real page in headless
  Chrome and checks the on-air hold (#201).
- `SubAudioRouteTests` pins the routing decision, the FIFO bypass, the keyed
  gate and legacy decoding; the SUB DSP smoke covers the engine seams (#165).
- The NetSDR loopback server now models rate, depth, sequence restart and NAK;
  three engine-style tests cover 384→1536, 1536→384 and a radio that never
  changes depth (#140).

## [2026.1013_001] — 2026-10-13

Four website-inbox reports from 2026-10-12, all against 2026.1011_003.

### Features

- **FM / NFM tone squelch (TSQL) (#211).** Settings ▸ RX Audio ▸ FM gains
  "Tone squelch (TSQL)": the speaker audio opens only while the selected CTCSS
  tone is on the carrier, AND-ed with the carrier squelch, so a shared or noisy
  channel stays quiet until the right repeater or station is heard. A dedicated
  200 ms Goertzel gate opens about 0.2 s after the tone appears (0.3 s end to
  end, measured through the loopback fixture), holds 250 ms through a fade,
  resolves adjacent tones (100.0 vs 103.5 Hz, 67.0 vs 69.3 Hz) and ignores
  speech, hum and open-squelch noise. Off by default; stored FM settings decode
  with it off. A "TSQL" badge beside SQL in the control bar and console explains
  a silent FM receiver; the tone picker is enabled for encode or tone squelch.
  Applies to the sub receiver too, and FM bookmarks remember the setting.
- **Waterfall zoom is discoverable (#213).** − / ×N / + zoom buttons sit right
  above the waterfall beside the keyboard and capture icons in both Console
  Layout banks; View ▸ Zoom In / Zoom Out now show ⌘= / ⌘- (the bare `=` /
  `-` keys still work and stay rebindable); a trackpad pinch on the panadapter
  zooms. The operator manual's display page lists every way to zoom.
- **Ask The Crab gives directions for "how do I…" questions (#213).** A
  question phrased "how do I / how do you / where is / which key" is answered
  with the control(s) — zoom, tuning, mode, filter, band, bookmarks, recording,
  palette, layout, volume, squelch, notch, 3D view, CRT glass and more — naming
  the live key bindings and offering to do it, instead of silently doing it.
  The on-device model is no longer handed the matching tool for such questions.

### Fixes

- **Bookmarks remember CTCSS (#210).** Bookmarks saved in FM or NFM now carry
  their CTCSS encode state, tone, FM deviation and tone-squelch setting, and
  restore them on recall from the Bookmarks panel, the console star, a Stream
  Deck bookmark key or the crab, so switching between repeater memories no
  longer leaves the previous station's tone active. Bookmarks saved in other
  modes never touch the FM settings, older saved bookmarks still load, and the
  Bookmarks list shows the tone beside each FM entry that transmits one.
- **Waterfall / Display menus keep their check marks current (#212).** On
  macOS 26.6 the in-window paint-palette menu and the FX menu no longer rebuilt
  their content at open, so after choosing a new palette the old one stayed
  checked and an enabled CRT Glass showed unchecked — the "fish-eye waterfall"
  report was CRT Glass hidden by that stale check. Both menus now follow the
  same settings-only publisher as the View menu (operator changes only, never
  meter traffic, so the #191 open-menu flicker cannot return), and the console
  skin menu shows a check mark beside the current palette.

## [2026.1011_003] — 2026-10-11

### Features

- **Data modes DATA-U / DATA-L (#130, receive side).** Two new demodulation
  modes beside USB and LSB for sound-card digital work: the same sideband
  detectors with a 3 kHz filter from 100 Hz by default (presets 2.4/3.0/4.0/
  5.0 kHz) and their own filter memory, so switching to FT8 never disturbs the
  voice filter. FT8/FT4, the hosted digital decoders and the ALE monitor decode
  in USB or DATA-U; Ask the Crab and the band stack's FT8 registers use DATA-U.
  Every CAT dialect maps them both ways — hamlib `PKTUSB`/`PKTLSB` (what WSJT-X
  and fldigi set, now read back as such), Kenwood MD 9/6 and ZZMD 07/09, TCI
  `DIGU`/`DIGL`, Control API `DATA-U`/`DATA-L` (revision 2, additive). The
  Digital Mode Check learns the state. Transmitting in a data mode still uses
  the selected source, profile and drive; the automatic data TX bundle is
  staged on `stage/130-data-mode-tx` for the transmit-path review.
- **Serial-line station I/O, first half (#128).** Station › Control Devices ›
  Serial Lines turns a USB-serial adapter's modem-control lines into station
  I/O: a footswitch on CTS/DSR/DCD/RI as PTT, another input as a TX-inhibit
  loop, DTR as the amplifier TX line and RTS as an autotuner TUNE pulse, each
  with an invert option, a 20 ms debounce and lead/tail/pulse timing, polled
  every 20 ms on the device's own queue, reopened with backoff when the adapter
  vanishes, and exercisable with no hardware through the demo adapter. This
  build displays and logs the inputs and drives an output only for the manual
  test pulse — outputs rest at their inactive level after open, on every
  mapping change and before close, and nothing here keys the radio; the
  footswitch → hardware-PTT path, TX/TUNE line sequencing and the interlock
  fold are staged on `stage/128-serial-lines` for the transmit-path review.
  `docs/SerialLines.md` has the wiring notes.
- **Web console: listen to and tune the receiver from a phone, tablet or any
  browser (#154; first browser slice of #91, requested in #201).** Settings ›
  Web console serves one static page from the OBS overlay server
  (`http://<shack>:4997/console`, loopback unless Allow LAN) that pairs with
  the Control API over `wss://` with the same code, certificate and grants,
  then shows the panadapter and waterfall, S-meter, dial and receiver audio and
  tunes it: click or tap, steps, arrow keys, mode, filter presets, bands, AGC,
  VFO A⇄B / A→B, local volume and mute. Receive only — the page has no
  transmit control and the API refuses transmit. Browser-session cap (1–4,
  default 3) and an optional time limit; "Copy link with pairing code"; the
  first contact per browser accepts the shack's self-signed certificate
  (`docs/WebConsole.md`). The Control API now also binds during file replay and
  Demo Mode. Off by default. New `tools/web-console-smoke.sh` runs in CI.
- **Kenwood CAT speaks the PowerSDR/Thetis `ZZ` set loggers poll (#126,
  receive side).** When a logger or digital program is set to "PowerSDR/Thetis"
  or "TS-2000" it now gets the commands it actually sends: `ZZMD` with
  Thetis's mode table (DSB included), `ZZFL`/`ZZFH`/`ZZFI`/`ZZIT` filter edges,
  presets and shift, `ZZAR`/`ZZGT`/`GT` AGC, `ZZAG`/`ZZMA`/`ZZSO`/`ZZSQ`,
  `ZZRT`/`ZZRF`/`ZZRU`/`ZZRD`/`ZZRC` RIT, `ZZVS`, `ZZBS`, `ZZRM` meter text and
  Thetis-style `ZZAI` broadcasts, each reply byte-for-byte the width the
  TS-2000 manual and Thetis's command table specify. `IF`/`ZZIF` now carry the
  step and RIT fields exactly as the radio does. Every keying, TUNE, drive,
  monitor, mic-gain or VOX command answers `?;` and is written to the audit
  log (drive via `PC`/`ZZPC`, allowed in milestone 1, is now refused too). The
  poll sequences of hamlib (TS-2000 and PowerSDR) and fldigi (TS-2000 and
  PowerSDR) are replayed in tests over TCP and the serial pseudo-terminal.
  `docs/KenwoodCAT.md` has the tables.
- **Band data to station devices (#88, #89).** Station › Control Devices ›
  Station Devices gains push-only drivers that make HermitSDR the radio side
  of a link: the VK-Amps (VK3AMP) amplifier's automatic band switching as
  *CAT Yaesu* (`FA…;` on a serial port, polls answered) or *CAT Icom* (CI-V
  transceive), a Kenwood TS-2000 frequency stream, and the Palstar HF-AUTO
  through W1TR's HF Auto app as N1MM `RadioInfo` or `USERDOC` XML over a new
  UDP transport. The RF-side, transverter-mapped frequency goes out on every
  change and is repeated each poll interval; the panel shows what was sent.
  No device feedback is interpreted and nothing here can key, inhibit or tune
  the radio. Fixture-verified against virtual devices, not yet tried on the
  hardware (`docs/VKAmpsBandData.md`, `docs/PalstarHFAuto.md`).
- Kenwood CAT: the TS-2000 poll cycle used by W1TR Rig Control and
  Kenwood-polling band decoders is pinned by a test (#89).

## [2026.1011_002] — 2026-10-11

### Features

- Per-band open-collector outputs, receive side (#124). Station › Control
  Devices › OC Outputs sets the seven open-collector pins on the radio's
  accessory connector per band — a receive row, a transmit row, a TUNE mask
  and tune pulse timers — stored for the connected physical radio, the
  zero-extra-hardware way to band-switch an amplifier, band decoder or antenna
  relay. This build puts the band's receive row on the wire while receiving:
  Protocol 1 register-0 byte C2 bits 1–7 and Protocol 2 high-priority byte
  1401 bits 1–7. Every keyed frame still sends 0 — the transmit row, TUNE
  mask and timers are staged on `stage/124-oc-tx-outputs` for the
  transmit-path review. With the default all-zero matrix both protocols are
  byte-identical to before (pinned by the wire-baseline tests); the virtual
  radio reports the OC bytes it saw. `docs/OCOutputs.md` has the bit map.

- The updater keeps the version you were running until the new one has started (#180). After Install & Relaunch, the previous app stays beside the new one until the new one's main window has been up for three seconds; only then is it deleted. If the new version cannot be started, crashes first, or has not confirmed within 60 seconds, the installer closes it, puts the previous version back, reopens it, and the Software Update window says what happened and why. Quitting the new version yourself during those three seconds counts as a start, not a failure. HermitSDR does not offer that version again by itself in that session; Check Now or the release page is the retry. Only the exact bundle that was installed is ever restored (bound by its code hash), never an older release, and every existing check stays: signature, Team ID, notarization, version, the refusal to update while the transmitter is armed or keyed, and the clean quit. The installer also re-checks that the copy it is about to install is the build the app verified, refuses to run two installs at once, and leaves a recoverable state if it is interrupted. Applies to updates started by a build that contains it. Details and limits: `docs/UpdateStartupHealth.md`.
- Hermes-Lite 2 / SquareSDR AK4951 audio codec companion board, receive side (#209, requested by LB2EG; first part — the board's microphone and key jack are staged separately for the transmit-path review). **Not yet verified on a radio: no companion board was available when this was written.** A switch under Settings › Hermes-Lite 2 Hardware, off by default, shown only for the HL2 / SquareSDR profile and remembered per radio, tells the gateware the board is fitted — register 0, C3 bit 3, the bit stock gateware reads as Fan / Band Volts PWM and the ak4951 gateware variants read as the codec speaker switch, exactly as piHPSDR's "HL2 audio codec" option sets it — and fills the 63 left / right 16-bit codec slots of every outgoing Protocol 1 frame with the receiver's speaker mix (the same block the Mac speakers get: receiver while receiving, the app's CW sidetone and the TX monitor while keyed), at its own level, through the same bounded 12 → 48 kHz buffer as the ANAN path (#188). The gateware initialises the AK4951 itself at power-up (verified in the gateware's `i2c.v`), so no I2C writes are sent. With the switch off HermitSDR sends an HL2 byte-for-byte what it sent before: a new `P1WireBaselineTests` pins a scripted receive / key / unkey session against a digest taken before this change, and the virtual radio now reports the register-0 C3 values and the codec audio frames it saw. `docs/HL2AudioCodec.md` records what was verified against the gateware and what the first hardware session has to check.
- Radio audio output for the ANAN-7000/8000DLE on Protocol 2 (#188, first part of #132; requested by an operator who uses the radio's own audio connections). **Not yet verified on a radio: no ANAN was available when this was written, so nobody has heard it.** A switch under Settings › ANAN Hardware, off by default and shown only for the reviewed Orion MkII profile, sends the receiver's speaker mix to the radio's audio codec as well as to the Mac, so headphones or a speaker plugged into the radio play it. It has its own level, separate from the Mac volume and mute, and the choice is remembered per radio. It plays what the Mac speakers are given: while you transmit the receiver is muted, and your own voice is heard only with TX Monitor on. The wire format is the Protocol 2 "DDC Audio" packet from the published specification (port 1028, 260 bytes: a sequence number and 64 stereo frames of 16-bit big-endian audio at 48 kHz), one packet for each microphone packet the radio sends, which is the codec's own clock. With the switch off HermitSDR sends byte-for-byte what it sent before: a test compares a scripted receive, key, unkey and antenna-change session against a digest taken from the code before this change. The radio's microphone as a transmit source and a key plugged into the radio are not in this build; `docs/Protocol2-Spec-Notes.md` section 8 lists what the first hardware session has to check.

### Fixes

- Signal-aware click places the carrier by the band's transmit low-cut (#192,
  experimental): 280 Hz on the amateur bands, 120 Hz on 11 m, instead of a
  single 120 Hz fitted to CB rigs. On the 2026-10-11 20 m USB recording the
  median error falls from 162 Hz (+162 signed, audibly off pitch) to 15 Hz with
  90% of clicks within 100 Hz; the 11 m LSB measurements are unchanged. The
  estimate reports the edge and distance it used, synthesised-voice tests pin
  both sidebands within 100 Hz, and docs/Tuning.md carries the measured limits.

- Stop the transmitter microphone from crashing the app when the input device
  changes mid-session (#208). `MicInput` re-validates the tap format against the
  hardware right before installing it and catches the Objective-C exception
  AVFAudio raises on a mismatch, so a departed or reconfiguring microphone
  becomes a logged, retried capture restart instead of a SIGABRT. Regression
  tests pin the rejected formats and the exception-to-error conversion.

### Changed

- The Release workflow was changed to run `tools/release-launch-smoke.sh` and the #180 `tools/update-rollback-smoke.sh` gate on the self-hosted runner before notarization; the first attempt (run 38155595855) failed because the runner's launch-agent session cannot see the candidate's window, so the hosted job skips them again with that reason recorded, the local release path cannot skip them, and the exact published app is launch-smoked after publication as before. `DocsConsistencyTests` pins that the skip carries the documented reason.

### Tests

- #180: package tests for the clean-quit acknowledgement (health code, the real helper treating "acknowledged, then exited" as healthy, the run gate), a `quit in delay` scenario in the native rollback gate, and a two-build end-to-end run (previous release running → helper → new build by direct exec, with rollback and the on-screen recovery note) recorded under `docs/bench/2026-10-11/`.

### Documentation

- Record October 11 operator receive validation: close #171/#136, retain #192
  USB pitch-error measurements, and document NetSDR #140 rate-transition failure
  and reconnect recovery with a Claude handoff; no new binary release.
- Document repair of invalid duplicate local Git refs with backed-up contents
  and preserved recovery pointers; verified fetch and object integrity.

- Record independently verified 2026.1010_002 publication, issue closures,
  public mirror/website hashes and preserved working-tree limits for agents.

## [2026.1010_002] — 2026-10-10

### Fixes

- Remove the Media Deck's fixed 180-second Auto PTT cutoff (#205) so long videos,
  streams and loops continue until playback stops or normal transmitter
  controls/protections release the key. Preserve refusal and external-unkey
  blocking; regressions cover one hour of simulated playback and release.
  Update the Auto PTT tooltip and pad-editor routing guidance to match.
- Flatten Speaker Tracker assignment and cluster-merge menus (#206) into native
  sections, avoiding the in-window submenu pointer-loss defect. Keep the
  existing actions and identify each destination explicitly. Anchor short
  transmission lists to the top while retaining horizontal scrolling.
- Keep Media Deck toolbar toggles and Keyboard Shortcuts binding buttons on
  the active palette during live palette changes, using the window's observed
  skin owner rather than rereading saved or launch-override settings (#160).
- Put Media Deck edit-mode page tools on a separate compact footer row so
  Rename/Delete/Export/Import labels do not wrap into vertical characters in
  narrow windows (#160). Empty pad outlines also use the active theme border
  instead of white, preserving visible pad boundaries in Light.

- Include console Keyboard Shortcuts and Waterfall Capture controls in both
  full and compact banks (#202).

### Documentation

- Correct amplifier bridge 1.1 documentation: monitoring is the default;
  explicit control enables verified Operate/Standby, and Tune/Set band remain
  refused. Document the unauthenticated control exposure and fixture-only
  validation accurately. Retain physical acceptance and optional native SPE
  work in #207 when closing the delivered #190 protocol/bridge alternative.
- Correct release/agent guidance to match the existing strict VirusTotal gate:
  missing keys and unscanned verdicts stop publication.

## [2026.1010_001] — 2026-10-10

### Fixes

- Restore Keyboard Shortcuts and Waterfall Capture in both full and compact
  Console Layout banks (#202), using the existing controls and owners. Give
  their buttons stable accessible names; popovers follow the selected palette
  even when opened from the black tuning strip. Opening either control does
  not change bindings, capture an image or post to Discord.

### Documentation

- Close completed hpsdr-rs and ANAN Core research catalogs (#173, #183), retaining
  all unfinished implementation and hardware acceptance in their child issues.
- Save verified 2026.1009_003 publication and operator acceptance limits.

## [2026.1009_003] — 2026-10-09

### Fixes

- Route the processed Media Deck mix, including embedded YouTube pads, directly
  to TX during Auto PTT (#204) instead of keying the selected microphone/file input.
  Preserve stereo, pad/master gain and FX across monitor/stream routes; restore
  the prior TX input on release or disarm. Wait for captured YouTube audio before
  keying, retaining ARM, ownership, timeout and hardware protections.

### Documentation and validation

- Publish the updated Media Deck routing guide in the public documentation mirror.
- Record verified 2026.1009_001 and 2026.1009_002 publication and agent handoff evidence; add production-code stereo TX routing, input restoration, muted-output and rate-conversion fixtures to local checks and CI.
- Live YouTube-to-radio acceptance remains operator-assisted; no radio was keyed during automated validation.

### Features

## [2026.1009_002] — 2026-10-09

### Fixes

- **Typing in embedded websites no longer triggers radio shortcuts** (#203). YouTube sign-in could lose the letter A to the Arcade FX shortcut, along with other configured shortcut letters. The keyboard manager now recognizes WebKit's internal editor through its view/responder ancestry and lets the website handle its keys. Native text editing stays protected, radio controls retain their shortcuts, and release of an already-held key still takes precedence over focus changes.

### Validation

- Native/WebKit focus checks and real keyboard entry on a local HTML page verified A, uppercase A, space and shortcut letters without firing app actions. No account credentials or radio keying were used.

## [2026.1009_001] — 2026-10-09

### Fixes

- **Roger beeps now work in FM and NFM** (#199). The beep uses the configured FM deviation and pre-emphasis, retains the CTCSS tone when enabled, and keeps the carrier continuous from voice into beep before unkeying. Existing SSB/AM behavior and transmit protections remain unchanged.

### Build

- Pin CI and release checks to the selected Xcode SDK, preventing a newer Command Line Tools SDK from being combined with an older Swift compiler.

### Validation

- Operator dummy-load checks on an ANAN-7000DLE MkII at 29.600 MHz, ANT1 and 3% drive confirmed clean Classic beeps in FM, NFM, NFM with 100 Hz CTCSS detected during TX, and USB, monitored on a receive-only SquareSDR 2. RF deviation and tone-squelch continuity were not measured; these limits are recorded in the review packet.
- Automated regressions cover FM deviation, pre-emphasis, CTCSS continuity, all-preset bounded tails and unchanged non-FM wire output.

## [2026.1008_001] — 2026-10-08

### Fixes

- **Bookmarks stay reachable in every Console Layout** (#198). The full and compact console banks now carry the Bookmarks star, and Radio → Bookmarks… (⌘⇧B) opens the saved list in any layout. Switching layouts never deleted saved frequencies; it hid their entry point. The shared control exposes the bookmark count to accessibility.

- **Warning toasts remain readable in the Light palette.** PA thermal notices and Crab watch alerts use white text on their fixed dark overlay, instead of inheriting dark primary text from Light appearance. Bookmarks and the thermal threshold popover use the shared palette and their own colour scheme, so their text remains readable beside the dark instrument header. The PA temperature chip keeps its single-line width beside the classic TX banner rather than collapsing into a narrow vertical strip.

### Features

- **PA temperature and current on the main panel** (#200). A Hermes-Lite 2 shows its PA temperature and drain current under RF Pwr / SWR, live during receive; an ANAN Orion MkII shows current only because its status packet has no temperature sensor. Missing samples and current below the conversion's trust floor show “—”.
- **Configurable HL2 thermal warning** (#200). Temperature turns amber at an adjustable threshold (default 50 °C) and red at 55 °C, with a one-time session warning and a temperature chip beside the TX banner while warm or hot. The warning labels 55 °C as an operator-reported cut-off that has not been verified. These readouts only inform the operator; they do not key, unkey, inhibit or throttle the transmitter.

### Documentation

- Clarify the source and limits of the thermal thresholds, and update the engineering handoff with release validation and the remaining operator acceptance checks.

## [2026.1007_003] — 2026-10-07

### Fixes

- **Every ANAN on Protocol 2 is now recognised by name and receives through its Alex relays** (after #197, for #196). ANAN-10/100 (Hermes, board 1), ANAN-10E/100B (board 2), ANAN-G2 (Saturn, board 10) and an Atlas/Metis backplane (board 0) no longer fall to "Unknown P2 Board", whose fallback never sent an Alex word — the likely cause of K6AVP's "band active, no decodes" on his ANAN-100B (#196). Hermes-class boards get the single classic Alex word with their receivers on DDC0/1; the G2 gets the Orion MkII's two-filter-board words. Transmit stays closed on all of them until a dummy-load session validates it.
- **The reduced-firmware ANAN-10E/100B keeps everything optional off**: one receiver, no sub-RX, monitors, dither or random, and no mid-stream configuration resends.
- **Protocol 1 Hermes, Griffin, Angelia, Orion and Orion MkII boards are named in the connect sheet** with their ADC count, still receive-only: the Protocol 1 stack sends no Alex bytes, so their filters and antennas are not driven yet, and the row's hover says so.
- **Byte-identical guarantee for the validated and reviewed boards.** Full-packet hashes of the Orion MkII, Orion and Angelia General, DDC-specific and High-priority packets are pinned by test, recorded on the previous release's tree with a settle wait (the first recording captured whichever of the General or the High-priority packet landed first and flapped between boards from run to run) and reproduced on this one; the loopback virtual radio now streams a second receiver from DDC1 for DDC0/1 boards.

## [2026.1007_002] — 2026-10-07

### Features

- **YouTube clips play in the Media Deck mix, alongside wav pads.** A YouTube pad's audio is now tapped from WebKit's media process (a Core Audio process tap, muted at the source so nothing is heard twice) into the deck's own graph, so pad gain, the FX rack, the output device, "Send to stream mix", the deck meter and the TX App-audio source treat it exactly like a local pad — and a wav pad plays at the same time in the same mix. macOS asks once for System Audio Recording on the first YouTube play; refuse it and the clip plays to the speakers as before, and the pad, the player panel and the pad editor say "speakers only" with the reason. The tap exists only while a YouTube pad is active and is never created at launch. Nothing is downloaded or cached.
- **The YouTube player is a panel, not a sheet.** It sits under the pad grid, serves every YouTube pad (pressing another swaps the clip) and leaves the grid fully usable while a clip plays.
- **YouTube pads play again.** The embedded player had started refusing every clip with error 152 (embed origin); the deck now embeds from its own page origin, and every public clip tried plays.

### Fixes

- **ANAN-200D (Orion) and ANAN-100D (Angelia) are recognised and receive through their Alex relays** (#197). An operator's ANAN-200D on Protocol 2 firmware 1.9 showed up as "Unknown P2 Board (receive only)" and connected to white noise with no relay clicks on a band change: only the Orion MkII (board 5) had a profile, and the unknown-board fallback never sends an Alex word, so the Alex RX input and filter relays never closed. Boards 4 and 3 now take a reviewed receive profile with the single Alex board's word — RX high-pass and low-pass filter for the band, ANT1/2/3, EXT1, XVTR and bypass inputs — and one General latches each change, so band changes click relays as in Thetis. Transmit stays closed on both boards until a dummy-load session validates it; the connect sheet now reads "RECEIVE ONLY (transmit not validated on this board yet)" and hovering the row shows the resolver's reasoning. The loopback virtual radio now advertises a board type and firmware, and a new suite pins board resolution, the Alex bytes for every topology across seven bands and three inputs, an end-to-end connect against a virtual ANAN-200D, and byte-identical Orion MkII packets.
- **NetSDR clock calibration no longer refuses a fading WWV carrier, and no longer mistakes the receiver's own clock for WWV** (#142). Measured live on MC000359 on 2026-10-07: WWV 20 MHz arrived 45 dB over the noise but faded 6–16 dB between the halves of the 8 s capture, so the amplitude-steadiness gate refused it although its frequency held to 0.16 Hz across fifteen windows. The gate now asks whether the two halves of the capture agree in frequency (within 0.5 Hz; the real 20 MHz capture differed by up to 0.42 Hz between halves) and each still shows a carrier; the amplitude ratio is only the fallback for a capture too short to split. The same session found the NetSDR hears its own 80 MHz clock at 10 and 20 MHz (80 MHz ÷ 8 and ÷ 4) at 26–35 dB over the noise, exactly on the dial with no fading, and the 10 MHz "measurement" had locked onto that spur rather than the real WWV 62 Hz away. Those references are labelled "(clock spur)" in the picker, a measurement that lands on one is refused with the reason, and the default reference is WWV 15 MHz. The refusal text now names what fell short (dB over the noise, half-capture disagreement, a missing half). The measurement also recentres the span on the dial first: with the span centred on the reference, the NetSDR's DC spike sat at exactly 1 kHz in the audio, where the WWV tone is expected, and the two halves of a capture flipped between the spike and WWV ("disagree by 94.25 Hz"). **Validated end to end on MC000359 the same day:** WWV 15 MHz read +94.5 and +94.8 Hz (+6.3 ppm) on two runs, the write stored 79,999,494 Hz and read it back, and afterwards WWV 15 MHz read +0.29 Hz and WWV 25 MHz +0.79 Hz (0.02–0.03 ppm). The write stays behind its confirmation and the hidden unlock key for this release.

### Changed

- **CHU is no longer offered as a frequency reference.** Canada's CHU time signal left the air for good in 2026, so the NetSDR clock-calibration picker lists WWV only (WWVH shares those frequencies) and the Settings button reads "Measure against WWV". Operator fact from Damon, 2026-10-07.

## [2026.1007_001] — 2026-10-07

Six workstreams merged in one build: the Light palette across every window, the
streaming checklist's offline half, the vendored RNNoise analyzer review, MIDI
lamp feedback, more per-radio profile domains, and the #192 click-tune matrix.

### Fixes

- **Light palette reaches every auxiliary window** (#160). Yesterday's Light palette was only seen on the main console. All 58 catalogued windows were opened and captured in Light, and one defect explained dozens of symptoms: the shared window chrome and seven views still pinned a dark colour scheme from before Light existed, so secondary labels, placeholders, native pickers and text editors came out near-white on paper in TX Controls, Performance, Digital Mode Check, MAGNET, RX EQ, Multimeter, Speaker Tracker, Discord, Viewer Chat, About, Provide Feedback, QSO Log and others. Windows now take their colour scheme from the palette; unlit LED segments, image borders, hover washes and Media Deck page tabs use a palette-aware lift instead of white-on-dark alpha. TX Meters and the console tuning strip stay black-face instruments by design.
- **RTMPS: a refused certificate now reads as a TLS failure, not a missing route** (#157). Network.framework reports a rejected server certificate as a *waiting* state; HermitSDR logged "No network path … Still trying…" and then timed out twenty seconds later blaming TCP, so a wrong `rtmps://` host, a proxy or VPN intercepting TLS, or a bad edge certificate on Kick or Facebook Live would have been chased as a firewall problem. The log now says "TLS connection failed" at once with a certificate hint, and the reconnect ladder still re-dials. Found by the new loopback RTMPS fixture; the real Kick/Facebook edges remain a live check.
- **Vendored RNNoise contracts made explicit, analyzer clean** (#164). The built-in model's dimension and activation contract and the pitch/LPC helpers' argument contracts are now stated in the vendored sources (`rnn_model_is_supported`, an `rnnoise_init` that refuses an unsupported model, `celt_assert`s that are live for the static analyzer and in the invariant fixture, call-site `_Static_assert`s). The deliberate null writes for unsupported activations, which clang silently deleted as undefined behaviour, are now real traps. Clang analyzer reports in the vendored DSP went from ten to zero, and the noise reducer's output is bit-identical before and after (2,000 frames fingerprinted). The shipped app compiles the assertions out exactly as before.
- **A port collision no longer takes the whole DSP test bundle down.** `KenwoodCATTransportTests` now retries its random loopback port, listens for the server's failure event, and fails the one test instead of trapping on an empty peer list (CI run 37520009662 on a docs-only commit crashed xctest with signal 5).

### Features

- **MIDI controllers light their pads** (#127). A pad mapped to a band, mode, NB/NR/ANF, mute, split, dial lock, antenna, tuning step, bookmark or Media Deck clip can now echo the radio's state to the controller's LED: switch **Lamp** on in the row (Station ▸ Control Devices ▸ MIDI Controller) and set the velocity the controller reads as colour. Only changes are sent, nothing goes out while MIDI is off or at an idle launch, every lit lamp is darkened on disable, quit or unplug, and a re-plugged controller is relit. PTT, TUNE and MOX never light — a pad is not an ON AIR indicator. Seen with a virtual controller only; no physical LED panel yet.
- **MIDI 2.0 controllers decode to the same controls** (#127). CoreMIDI already converts them for the input port; a 2.0 channel-voice word that arrives anyway now decodes to the same note/CC/wheel events, scaled to 7 bits, so Learn and the mappings behave identically.
- **Lamp output goes only to the controller it came from** (#127). Lamp messages are paired by name to a connected source (or the source filter); a synth on the same Mac never hears the radio, and a controller whose input vanished is not relit through its lingering output.
- **Spectrum averaging and waterfall speed now follow the radio** (#171). The per-radio receive profile gains the averaging mode (Fast/Med/Slow/Peak) and waterfall rows/s, so an HL2 at 48 kHz and an ANAN at 1.5 MHz each keep the display dynamics you tuned for them. A profile saved before this release keeps your current setting on first reconnect rather than resetting it, and fills in from there.
- **NetSDR front-end choices are remembered per receiver** (#171). RF 1/RF 2 jack, preselector, A/D dither and the +1.5 dB gain step now live in that NetSDR's profile instead of one shared setting; a second NetSDR no longer inherits the first one's jack. The radio still only receives these in the connect sequence, and RF 2 still waits for the X2 confirmation.

### Tests and documentation

- **Sideband click tuning pinned by a before/after matrix** (#192). `TuningControlsTests` now records, for USB and LSB with 2.4/2.7/3.4 kHz filters and with or without filter shift, where the old filter-centred click put the dial (1.5 to 2.2 kHz off — the "LSB tunes about 2 kHz high" report) and asserts the default lands the dial on the click with the receive filter starting 300 Hz plus shift to the sideband's side, and that the hover band and the drawn filter agree. Measured the same way in Demo: a click at 14.205000 lands on 14.205000 in both sidebands; the old rule put it at 14.207000 in LSB with a 3.4 kHz filter.
- **"Click tuning" documented** in `docs/Tuning.md` (#192): what a click means in each mode, which edge of a voice signal to click, and the opt-in *Filter centres on the click* rule, with the numbers.
- **Click probe takes `mode=` and `bw=`** (Debug builds, #192): a Demo check of click tuning no longer needs edits to the preferences domain two Dev builds share, and it logs the resulting passband.
- **Streaming checklist, offline half** (#157). Thirty-one loopback tests retire the risks of the reconnect ladder (every rung to give-up, BadName on a reconnect, stop mid-rung, two destinations with one dropping), RTMPS against a self-signed TLS edge, decoder captions under the 6-per-10 s cap with speech winning, the exact viewer-chat replies and the no-transmit invariant, obs-websocket scene list / `40m` rule within about a second / wrong-password close, `/listen`, HLS rollover, `/stream.aac` framing, the voice-only gate, Icecast 401/200, Mastodon and Bluesky posts over a real HTTP transport, and a QSO clip rendered from a synthetic 60 s buffer. `docs/StreamingValidation.md` lists what each line proves and what still needs a real service.
- **Internals** (#157): `tools/fake-rtmp-server.py` learns `--drop-at handshake|connect|publish`, `--rst`, `--reject-publish CODE` and `--error-connect`; the audio-listener pipeline and Icecast client, the overlay server and the clip renderer now compile under `swift test`.
- **RNNoise bit-identity and invariant fixtures** (#164). A new test fingerprints 2,000 frames through the noise reducer, and `tools/rnnoise-invariants-smoke.sh` now refuses five deliberately broken model copies under plain, AddressSanitizer and UndefinedBehaviorSanitizer builds.
- **Icon-only buttons read as actions** (#160). Explicit accessibility labels on the icon-only buttons in TX Controls (play/pause, stop, delete profile, open aircheck folder), Settings (the three copy buttons), Control API and Media Deck (add page); `DocsConsistencyTests` now gate icon-only buttons without labels and window colour-scheme pins. The tuning-strip overflow at 1280 points and the TX EQ A/B row wrap were re-checked and are resolved.
- **Receive profiles stay receive-only, pinned by test** (#171). A new test reflects over every stored profile field and fails if any name carries a transmit-domain token; unknown spellings in a profile now bound to the hardware default instead of discarding the whole catalog, and the schema stays readable by older builds.

## [2026.1006_004] — 2026-10-06

### Fixes

- **"Configure ANAN Network" no longer leaves you staring at "Command sent"** (#196, K6AVP's first-run report on an ANAN-100B). Protocol 2's set-address command has no acknowledgement, and the sheet said so only by sitting there with a Cancel button. It now watches the rescan for the same board answering discovery again — at the requested address for a static write — and says so with a Close button; after 25 seconds without an answer it says plainly that no acknowledgement is expected, suggests Rescan, and names the case where the radio's firmware does not implement address changes (some reduced Protocol 2 builds, the ANAN-100B among them), so the operator knows to use the manufacturer's tool instead of waiting.
- **FT8 / FT4 say when they are paused** (#196). The decoders only run in USB — the tooltip said so, but a lit FT8 key in another mode decoded nothing in silence. The decoder row now shows "paused · needs USB" beside the keys whenever FT8 or FT4 is on and the receiver is not in USB. (The operator's "band active, no decodes" has not been reproduced; this is the one thing the app could have told him at the time.)

### Features

- **TCI server can accept clients from other machines** (#196). Settings ▸ CAT ▸ "Allow TCI clients from other machines on this LAN" binds every interface instead of loopback, so WSJT-X or a logger on another computer can connect to ws://<this Mac>:port. TCI has no pairing step, so the setting's note says what that means: anyone on the LAN who can reach the port can tune the receiver and hear its audio. Transmit commands stay refused whatever the source. Off by default; the status line names the binding.
- **A Light palette** (#196, "dark mode too hard on eyes — need a normal lite mode"). "Light" joins the palette menu beside the dark skins: paper-grey surfaces, ink text, one blue selection accent, meter and state colours darkened to read on light ground, and the native appearance switched to Aqua for that skin only so menus and popovers follow. Dark remains the default and nothing about the existing palettes changed. Instrument faces that are black by design (the header strip with the dial, S-meter, clocks and power meters; the waterfall; the branded About and update panels) stay black. Seen on screen in Demo Mode: light sidebar, control bank and status bars around the black instruments. Debug builds take `HERMITSDR_SKIN=<palette name>` for screen checks.

## [2026.1006_003] — 2026-10-06

### Features

- **SPE Expert: Operate and Standby from HermitSDR** (#190). `tools/expert-amp-bridge.py` 1.1 gains `--allow-control`. Expert Amp Server only offers the amplifier's OPERATE key, which toggles, so the bridge turns the protocol's absolute OPER and STBY into a verified toggle: it reads the amplifier's state fresh, presses the key only if the state differs, waits a second (`--control-settle`), reads back, and answers OK only when the amplifier reports the requested state; one retry if nothing moved, never more than two presses, and any other outcome is an `ERR STATE` naming what the amplifier reports. OPER is refused while the amplifier reports an alarm; TUNE and BAND stay refused. The Operate and Standby buttons in Station Devices then work; keying is unchanged (the radio's PTT line keys the amplifier, never the bridge). Checked against the bridge's built-in fake server only (self-test 65 checks); not yet run against Expert Amp Server or a 2K-FA.

- **After an unexpected quit, HermitSDR offers to send the crash report** (#195). If the previous run never reached the quit path and macOS wrote a crash report for this app since, the next launch shows a sheet: the exact text that would go to the feedback inbox (app and macOS versions, the fault, the crashed thread's stack, other threads' HermitSDR frames, and the app's binary image; register state, instruction bytes, the VM summary, code-signing details and the crash-reporter key are left out, and the home folder and user name are replaced wherever they appear), an optional note and email, and Send or Don't send. Nothing is sent automatically, a report is offered once whatever the choice, reports older than two weeks are never offered, and "Don't offer to send crash reports again" is remembered. A force quit or a power loss leaves no crash report and so no prompt. Sending goes through the same delivery centre as Provide Feedback, so the retry outbox applies. The digest is built by a pure function with package tests against a sanitised real report; the sheet and the launch check have been compiled only. Debug builds accept `HERMITSDR_CRASH_FIXTURE=<file.ips>` to show the sheet from a file.
## [2026.1006_002] — 2026-10-06

### Fixes

- **NFM receive: the CTCSS tone is no longer heard as hum** (#193, reported through the website inbox: "can you fix HUM come with CTCSS in receive NFM mode?"). A repeater's sub-audible access tone (67–254.1 Hz) rode the discriminator output under every over, and nothing after the detector removed it. Worse, the de-emphasis is flat below its 300 Hz corner and unity at 1 kHz, so the tone left the speaker about 10 dB louder relative to speech than it was sent — in the loopback fixture a tone at the usual 15 % of deviation came out at twice the amplitude of a 1 kHz program, loud enough to push the AGC-off limiter into compressing the voice. The FM and NFM speaker audio now passes a sub-audio filter: a sixth-order Butterworth high-pass cornered at 300 Hz (flat to ±0.2 dB from 500 Hz up, −3 dB at the corner, 67 Hz down 75 dB, 100 Hz down 55 dB, 150 Hz down 34 dB, 203.5 Hz down 18 dB) plus a 12 Hz-wide notch that follows whichever tone the CTCSS detector has locked onto, which takes care of the 203–254 Hz tones that sit just under the corner where the high-pass alone only manages 8–12 dB. The detector keeps hearing the unfiltered audio, so the Detected tone readout is unchanged; every non-FM mode is byte-identical. The toggle "Filter sub-audible tones" sits with the FM controls in the DSP popover, on by default and saved with the other FM preferences (a configuration saved before this release decodes with it on and keeps its deviation and tone choices). Checked through the production transmitter and receiver chains: NFM with a 100 Hz tone and a 1 kHz program — tone down more than 40 dB, program within 3 %, detector still reports 100.0 Hz. **Not yet heard on a repeater.**

### Features

- **Stream Deck: Bookmarks on keys, fixed-amount tuning and a tuning-step key** (#194, asked for through the website inbox: "Please add/mapping frequencies from MEMORY to a Stream Deck pad. Too please add tunning step 1kHz (there is only 5/10 kHz)"). The key editor's action list gains three groups. *Bookmarks* lists the operator's saved Bookmarks (the app's memories) by name, frequency and mode; the key recalls one with its stored filter and RF settings, shows its frequency, lights when the dial is within 50 Hz of it in the same mode, and reads "missing" if the bookmark was deleted (the press is refused with a receipt rather than tuning somewhere else). *Tune by a fixed amount* moves the dial by ±100 Hz, ±1 kHz, ±5 kHz, ±10 kHz, ±12.5 kHz or ±25 kHz regardless of the console's tuning step — until now the deck's UP/DOWN keys only moved by whatever step the console had selected, Auto by default, which follows the zoom and can land on 5 or 10 kHz at wide spans. *Tuning step* sets the console step itself (Auto, 100 Hz, 1 kHz, 5 kHz, 10 kHz, 12.5 kHz, 25 kHz) and lights when that step is selected, so the existing UP/DOWN and ×10 keys can be put on 1 kHz from the deck. Both tuning actions honour the dial lock like the existing step keys. Existing layouts decode unchanged. The editor still owns no radio: the bookmark list reaches it through the live-state snapshot the radio installs on the device controller, and without one the group is simply empty.

### Internals

- The feedback inbox at hermitsdr.com gained a **Reply in Gmail** button beside the reporter's address: it opens a Gmail compose window with the recipient, "Re: <subject>" and the report quoted, so a reply is one click. Deployed 2026-10-06; the previous files are in the server's backup folder.
- New issue #195 scopes a crash-report prompt: after an unclean exit, offer to send a trimmed, redacted macOS crash report to the feedback inbox. Not built in this release.

## [2026.1006_001] — 2026-10-06

### Features

- **Binaural CW** (#136, the half left open when the audio peak filter shipped). A "Binaural CW" toggle and a Spread slider sit under the CW peak filter in the DSP popover, CW mode only. With headphones on, each tone's place between the ears follows its pitch: a station on the 700 Hz pitch sits in the middle, one above it toward the right, one below toward the left, and band noise spreads out instead of piling up in the centre. The model is an interaural phase that is linear in frequency and zero at the pitch (−2π·τ·(f − 700), τ = 1/(4·spread)); Spread is how far off the pitch a tone must be to reach the edge of the field (±90°), 50–400 Hz, 150 Hz by default, and twice that far it wraps round to the other side, so set it near a quarter of the filter width. Each ear is one 255-tap FIR with the closed-form response of a fractional delay plus a Hilbert phase rotation; both ears are flat to ±0.3 dB from 300 Hz to 3 kHz, the phase law holds to ±1.5° across the field, L + R at the pitch is the mono signal to −40 dB, and nothing adds DC — all pinned by `BinauralCWTests`. It runs on the final speaker mix only (sidetone and sub-receiver audio included), so the CW decoder, skimmer, recorder, Discord and YouTube keep the mono audio exactly as before; off, the speaker path is the mono ring and node it always was, byte for byte. Saved with the other settings and in the per-radio receive profile (older catalogs decode with it off). **Not yet listened to:** this was built and pinned on synthetic tones and noise only — the stereo image, how it sits with the peak filter, and the hand-over when switching it on (the mono ring plays out what it holds while the stereo ring primes, as the wide AM path already does, with the usual 60 ms duck over the edge) all want a headphone session on a CW band.
- **PA Linearity reads IMD7 beside IMD3 and IMD5, and says which figures are real** (#182). Each product is checked against the noise around its own bin; one that clears it by 6 dB shows as a measurement, one that does not shows as a bound such as `≥ 63.4 dBc` with an orange "floor limited" note, and one the capture cannot resolve (clipped feedback, no two-tone, products outside the captured bandwidth) shows a dash and the reason. The `≥` stays with the number in a fixed-width cell, so a bound can never be mistaken for a measurement and the rows do not shift as readings change. A short line under the table explains the dBc convention (suppression below one fundamental, from the PA-feedback ADC). Nothing about correction changed: a floor-limited IMD3 still cannot fit or judge a candidate, and IMD5/IMD7 are diagnostics only. Checked on synthetic two-tones with a known third/fifth/seventh-order polynomial (within 0.1 dB of the analytic 25.7 / 45.3 / 71.2 dBc) and on clean pairs, which read as bounds at every noise level tried; no radio was keyed and no live IMD accuracy is claimed.

### Fixes

- **Control API smoke: the CI stall was the smoke waiting for a Python client that had already exited** (#141). The only Control API failure since the 2026-09-29 close-ordering fix was the 2026-10-04 run that the wrapper killed at its 180 s limit having printed nothing. The step's own timestamps (killed 183 s after the step began, when the plain pass starts 4 s in and the sanitizer pass only 33 s in) show it was the **plain** pass that stalled, not the Thread Sanitizer pass the issue blamed, and nothing in the fixture can wait that long on its own — every reply budget is 3 s (12 s under the sanitizer) and a failed check exits at once — so the process itself had stopped. The smoke now arms a stall watchdog: after 120 s it names the last stage, samples every thread of its own process with `/usr/bin/sample` and exits with status 3. On its first outing it caught the stall on the runner Mac (plain pass, TLS phase, 111 s with no progress): the main thread idle, and the one busy thread inside `Process.waitUntilExit` for the Python reference client, whose output pipe had already reached end of file and whose process was already gone. The smoke reads the client's pipe to EOF and only then waits for exit, so the child dies in the same instant the wait begins, and `waitUntilExit` — which spins the calling thread's run loop until Foundation's termination source wakes it — never returns. The wait is now two steps that cannot miss an exit that has already happened: poll Foundation's `isRunning` for up to 2 s after EOF, then reap the child directly with `waitpid`. Every deadline in the fixture is also measured on the monotonic clock instead of `Date()`. No threshold, timeout or check was loosened. Counts on the runner Mac while another worker's `swift test` was running (load average 9–35): before the change 41 runs of the two passes (both run the same client wait) produced 1 stall — the Thread Sanitizer pass itself went 10/10; after it the sanitizer pass went 15/15 through the script and the bare plain binary 120/120, with the `waitpid` fallback never needed and no run slower than 12 s. The bare wait pattern alone did not stall in 6,000 rounds on a trivial child, so the exact lost step is not pinned; the new wait depends on neither the run loop nor the termination event. Along the way the issue's other suspects were ruled out again: 300 consecutive refusals under 16 CPU spinners lost none, the strike book saw `127.0.0.1` on every connection, and the plain pass survived a file-descriptor limit of 32 (a launchd service such as the runner starts with 256).
- **Header, record bank and status bar labels hold their width.** The same fault as the ADC OVF lamp in 2026.1005_006, found by reading every state-changing label in the console: the header's TX button grew from "TX SAFE" to "TX ON AIR" on every over and moved the antenna chips, Kp and the gear button both times; the Record bank's REC latches became "STOP 0:00" when recording started and pushed the folder button sideways; the legacy header's recording timers grew at ten minutes; and the status bar's CPU, GPU, frame-time, packet-rate, throughput and sequence-error readouts each moved everything left of them whenever a number gained a digit. Each of these is now a `HeldWidthText`: sized for its widest value, so the control around it never changes size. The TX window's telemetry cells, clip timer and status lamp already had fixed widths and are unchanged.

### Internals

- The speaker output gained a third source node: two channels at 12 kHz fed from one interleaved ring, beside the mono and wide (24 kHz) nodes. One ring rather than two so the pair can never slip a frame (every write and read is a whole number of frames, and the ring's own priming and trim moves are even); the render callback splits frames into the two planes through a fixed scratch, no allocation. The DSP thread hands the speakers between the three rings exactly as the wide path already did.

### Validation

- Seen on screen (isolated Demo Mode Dev build): the held-width header, Record bank and status bar labels; the DSP popover's Binaural CW toggle and Spread slider; and the stereo speaker path running for about forty seconds in CW with Binaural on — engine up, no `AudioOutput` errors, no ring underruns. Nobody has listened to binaural CW, the PA Linearity view was not opened, and no radio was connected.
- Full suite: 2,305 tests, six skips, zero failures (698.3 s). Signed Debug and unsigned Release builds, the repository audit, the benchmark and all 51 smoke fixtures other than the Release launch smoke passed, after the receive-profile and RX-audio fixtures learned the two binaural members (the profile fixture's field generator now keeps optional fields' type annotations).

### Not done

- The NetSDR follow-ups in #140 (overflow badge on a real overload, rate picker while streaming) were not checked: the NetSDR at 192.168.40.13 did not answer ARP, ping or TCP 50000 during this session. Its overflow path already feeds the new lamp with its own clear hold (`NetSDRConnection`).

## [2026.1005_006] — 2026-10-05

### Fixes

- **The ADC OVF indicator no longer shoves the header controls around** (reported by Damon with a screenshot of the strip "glitching like crazy"). The chip was added to the header row only while the radio's overflow flag was set, and a radio near clipping reports that flag on and off many times a second, so every edge inserted or removed about 60 points and moved the bandwidth toggle, Ask the Crab and Provide Feedback sideways. ADC OVF is now a lamp with a permanent slot between the connection button and the bandwidth toggle: dark and dim while the converter is clear, red while it clips. Lit, it pulses twice a second with a soft halo and throws small yellow and orange sparks from its edges; the pulse and sparks are drawn in an overlay that takes no layout space and stays inside the header row. The lamp stays lit for 0.6 s after the last overflow report, so packet-rate flicker reads as one steady burst instead of a strobe. With Reduce Motion on it lights without the pulse or sparks. It has a hover tip and an accessibility label and value. The overflow flag itself (Auto gain back-off, the Control API's `overload` field) is unchanged.

### Tooling

- Debug builds accept `HERMITSDR_ADC_OVF_PROBE="start=4;burst=3;rest=3;count=6"`, which flips the published overflow flag every 50 ms in bursts so the lamp can be checked without a radio or a pointer.

### Validation

- Seen on screen: a Debug build in Demo Mode, launched through the network-isolated launcher with the overflow probe flipping the flag every 50 ms, was captured 60 times across bursts and rests. The Disconnect button and the Full and Ask the Crab buttons were pixel-identical in every frame, lit or dark; the lamp was dark between bursts and lit, haloed and sparking during them, with the sparks inside the header row. Not checked: a real radio's overflow, the legacy (non-console) header, Reduce Motion, and the hover tip.
- Full suite: 2,292 tests, six skips, zero failures (689.9 s). Signed Debug and unsigned Release builds, the repository audit, the benchmark and all 51 smoke fixtures other than the Release launch smoke passed.

### Operations

- Record the verified 2026.1005_005 publication and the second Haunted Hollow pass in the project notes and handoff record.

## [2026.1005_005] — 2026-10-05

### Features

- **Haunted Hollow, second pass** (asked for by Damon). **The moon** is now a lunar disc rather than a pale ball: seas laid out as on the near side with ragged shores that run together, rayed craters (Tycho low on the disc, Copernicus, Kepler, Aristarchus), crater speckle, a gibbous shade, a halo, and cloud that curls and is lit from behind with a faint rust-coloured corona ring. It **moves**: it rises behind the firs on the left, crosses in about 28 minutes, sets on the right and is below the ridge for about two and a half minutes, twice an hour; a low moon is dimmer and warmer. Moonlight on branches, lanterns, fog and the ridge follows it, and the witch's course bends so that she still crosses its disc wherever it is. **A face** is worked into the surface — brows, a nose and a thin crooked mouth made of sea and shadow — with two eyes set in the largest seas. The eyes follow whichever shadow is walking (zombie, goblin or horned monster), with a short lag and small hops between its head, hands and feet; they watch the witch come and go and blink after she crosses; otherwise they wander between the lanterns, the aurora, a ghost if one is out, and you. They blink at irregular intervals, now and then one eye a hair late. **Face in the moon** in Haunted Hollow Settings turns the face off and leaves a plain moon; it is on by default and existing settings keep everything else as it was. **The walkers** are no longer two drawings cross-dissolved (which showed doubled limbs mid-stride): each is a jointed figure posed every frame, with feet that stay planted while the body moves over them. The zombie shambles — one clean step and one dragged foot, a body that surges and stalls, a head that lolls a beat behind, arms that swing on their own time and rags that follow; the goblin scuttles hunched with a sack on its shoulder, stops dead twice, stands up and looks behind it; the horned monster treads heavily with rolling shoulders and a swinging tail. Lanterns rim them with warm light as they pass, and the goblin now runs in front of the ground fog so it is no longer lost in it. GPU time with every population on screen is 0.57 ms median / 0.59 ms p95 at 1800 × 720 in three steady runs (was 0.53 ms); the release gate's run, made right after a rebuild, measured 0.97 ms median / 1.27 ms p95 — the first run after shaders are rebuilt is consistently about twice the steady figure, for a reason not yet established. Gaze, gait, the moon's arc and the blink schedule are pure functions of scene time with package tests (planted feet never slide, legs never overreach, no joint jumps, the eyes are on the walker); the offscreen smoke can now write contact sheets cropped round the moon or the walker. Judged from stills and frame strips only — see `docs/HauntedHollow.md` for what has not been watched in motion.
- The experimental signal-aware click honours "Snap to step grid" (#192): with Snap on and a tuning step of 500 Hz or more, a carrier estimate within 350 Hz of a step multiple (and within 40% of the step) lands exactly on that multiple; one further from the grid is left as measured. Phone stations mostly sit on round frequencies and the estimate is good to a hundred hertz or two, so a 1 kHz step with Snap turns "about 14.2002" into 14.200.
- **Adaptive NR: selectable noise estimate (Minimum / MMSE)** (#189). Receiver DSP ▸ Noise reduction (adaptive) gains a "Noise estimate" control. Minimum is the existing tracker and remains the default; with it selected the audio is bit-identical to before (pinned against a frozen copy of the previous code). MMSE is an original implementation of the speech-presence-probability noise power estimator of Gerkmann & Hendriks (IEEE TASLP, 2012), written from the published method. On synthetic fixtures it comes within 3 dB of a noise floor that jumps 10 dB in 0.38 s instead of 0.96 s (0.10 s instead of 0.42 s when the floor drops), keeps the speech component within 0.3 dB of the Minimum tracker's level, and leaves no suppression hole after a static crash. Main receiver only (SUB stays on Minimum); saved as `nrAdaptiveEstimator` and in per-radio profiles. **No listening test was done and no radio was connected** — judge it by ear with the A/B latch. Details and the full table: `docs/AdaptiveNR.md`.

### Fixes

- The QSO Log's Saved filters menu lists its "Remove …" entries in a section instead of a submenu (#191): the last in-window menu with a nested level.

### Validation

- Full suite: 2,292 tests, six skips, zero failures (690.4 s). It includes the new gaze, blink and walker-pose tests (planted feet never move, no leg overreaches, no joint jumps between frames, the witch passes within half a radius of the moon on every flight, the eyes agree with the direction to the walker), 17 noise-estimator tests with the bit-identity pin against a frozen copy of the previous reducer, and the snap arithmetic. Signed Debug and unsigned Release builds, the repository audit, the benchmark and all 51 smoke fixtures other than the Release launch smoke passed.
- Haunted Hollow's second pass was judged from offscreen stills and 16-frame contact strips of each walk cycle (`docs/ui-reference/haunted-hollow-*.png`); it has not been watched in motion, the settings window with the new switch was not opened, and the app was not launched for it, because the operator's own instance was streaming at the time. The MMSE noise estimate has fixture measurements only: no listening test and no radio. The signal-aware snap and the QSO Log menu change are compile- and test-checked only.

### Operations

- Record the verified 2026.1005_004 publication and the Haunted Hollow build notes in the project notes and handoff record.

## [2026.1005_004] — 2026-10-05

### Features

- **Haunted Hollow**, a Halloween Dynamic Underlay (palette icon → Dynamic Underlays → Haunted Hollow 🎃 — Halloween, or Receiver → Display → FX). Slow aurora curtains, faint stars and a low moon behind cloud hang over a hollow of dead trees, gravestones and up to nine carved jack-o'-lanterns. Every candle flickers on its own irregular track — flutter, lean, draughts and the occasional gutter — and lights the cavity seen through the carving, the cut edge of the shell, the flesh around the cuts, the air and the ground; branches and stones catch it on the side that faces it. About every minute and a half a shadow crosses (a witch and her cat on a broom across the moon, a lurching zombie, a darting goblin, a horned brute), and every two minutes one to four ghosts drift through: translucent, flow-warped wisps computed per pixel, not sprites. Settings: lantern count, ghosts per haunting, candle flicker, motion, and switches for the aurora, moon, shadows, fog and bats, plus the same signal presets, colours, signal brightness, Signals over scenery, Underlay brightness and High contrast as the other scenes, saved separately as `hauntedHollow.v1`. All artwork is procedural or drawn in code and baked once into a signed-distance atlas when the scene is selected; nothing is loaded from disk. See `docs/HauntedHollow.md` and `docs/HauntedHollowArtwork.md`. Verified with package tests and `tools/haunted-hollow-smoke.sh` (240 offscreen frames under Metal API validation); the scene has been judged from rendered stills only, not yet watched in motion on a display.

### Validation

- Full suite: 2,267 tests, six skips, zero failures (659.2 s), including the scene's scheduler, settings and layout tests. Signed Debug and unsigned Release builds, the repository audit, the benchmark and all 51 smoke fixtures other than the Release launch smoke passed; the new `tools/haunted-hollow-smoke.sh` and the three existing scene smokes render the production shaders under Metal API validation. Measured GPU time for the scene alone at 1800×720, 4× MSAA with maximum populations: 0.53 ms median in three steady runs and 0.89 ms in the run made right after a rebuild; the first run after shaders are rebuilt is consistently slower and the reason has not been established.
- The scene was built and judged from offscreen stills (kept in `docs/ui-reference/haunted-hollow-*.png`). In the app it was then run for two minutes in a network-denied Demo build and seen through window captures: lanterns, trees, moon, aurora and a ghost that appeared and faded, with the Demo band's signals on top; the whole Debug frame took about 3.3 ms against about 1.5–2 ms for the Classic palette. Nobody has watched it in continuous motion yet, the settings window was not opened, and the walker gaits, flicker feel and pacing are as designed rather than as observed.

### Operations

- Record the verified 2026.1005_003 publication, the afternoon's delegated branches (staged transmit fixes, updater rollback, radio audio output) and the day's automation lessons in the project notes and handoff record.

## [2026.1005_003] — 2026-10-05

### Features

- Experimental signal-aware click for sideband voice (#192): the tuning-step menu's "A click on the panadapter" gains "Find the voice signal's carrier". It averages the last second or two of spectrum, finds the strongest part of the voice near the click, follows it toward the carrier side until the level is 14 dB below that peak, and puts the dial 120 Hz beyond that edge on the 100 Hz grid. The hover band turns green when it has found a carrier; with no clear voice signal the dial lands on the click and a note says so. It declines for carriers, CW, digital tones and AM. The average runs only while this choice is selected. Measured on one 15-minute receive-only recording of 27.385 MHz LSB traffic (SquareSDR 2, 2026-10-05), taking the channel frequency as the true carrier: 1,798 of 1,808 clicks placed anywhere in a transmitting station's voice produced an estimate, with a median absolute error of 36 Hz, 76% within 100 Hz, 96% within 200 Hz and a worst case of 1.4 kHz. The stations are not frequency standards and the two constants were chosen on the first minutes of the same recording, so read that as "usually within a hundred hertz or two". Not measured on amateur SSB, weak fading signals or overlapping stations. The default click is unchanged.

### Fixes

- Every in-window menu is now one level (#191 follow-up). A real-pointer probe showed that the Waterfall appearance menu loses its submenus the same way the Peaks menu did: the submenu opens, then closes as the pointer moves into it. Waterfall view, History, Skin and Dynamic Underlays are inline sections there (the console's copy leaves out Skin and Dynamic Underlays, which have their own buttons beside it), the RX and TX antenna and NetSDR RF-input chips list their choices directly, and the RX EQ Profiles menu lists "Delete …" entries in a section. Menu-bar submenus were never affected.
- A hover tip no longer appears underneath an open menu.

### Development

- `tools/verify-public-release.sh` downloads a published release again and checks it independently (checksums, scan record, both signatures and tickets, Gatekeeper, ZIP/DMG equality, bundle identity, the empty source anchor, the notes). `tools/update_public_mirror.py` brings the public repository's README, changelog and mirrored operator documents up to a release tag, with `--check` and `--dry-run`; it refuses a document that links to the private repository. `tools/update-website-release.sh` now refuses to advertise a version the public repository does not document. `docs/Release.md` describes the sequence and a documentation test pins the tools.
- Debug-only hooks for checks that do not touch the operator's console: `HERMITSDR_RX_CAPTURE` (wait for a named radio to be idle, connect, tune, record IQ, disconnect — it calls no transmit entry point), `HERMITSDR_REPLAY` (open a recording at launch) and `HERMITSDR_CLICK_PROBE` (hover and click a frequency without a pointer and log where the dial lands). Release builds contain none of them.

### Validation

- Full suite: 2,258 tests, six skips (the five standing ones and the opt-in recording measurement), zero failures (645.1 s), including seven new estimator and spectrum-average tests on synthetic voice shapes (both sidebands, a click just outside the signal, adjacent stations, weak and buried signals, refusal of carriers and wide signals, pause hold-over and retune reset, concurrent feed and read) and one for the new click choice. Signed Debug and unsigned Release builds, the repository audit, the benchmark and all 50 smoke fixtures other than the Release launch smoke passed.
- Receive-only on the SquareSDR 2 (11 m antenna, never armed): a Debug build connected through the new capture hook and recorded 15 minutes at 27.385 MHz LSB; the estimator figures above come from that recording. In the app, replaying the recording in a network-denied Debug build, ten pointer-free probes clicking 1.2 kHz into the voice put the dial on 27.3850–27.3854 MHz (run before the edge-to-carrier constant was trimmed from 150 to 120 Hz), and the preview band was seen green over the signal. Live on the radio the channel had gone quiet, so the only live click exercised the "no clear voice signal" path.
- Menus, with a real pointer in a network-denied Demo build: before the change the Waterfall view submenu opened and then closed as the pointer entered it; after it the appearance and Peaks menus are single-level and no tip shows behind them. The antenna chips are visible only on a live multi-antenna radio and the EQ delete entries only with saved profiles; both were changed by the same rule and not seen on screen.

### Operations

- Split `CLAUDE.md` (477 KB) into a 67 KB durable project record with a replaceable "Current state" section, and move the session history verbatim into `docs/handoffs/` (three files by period, plus the per-release notes from the old Workflow section); a script asserted that no line was lost. `AGENTS.md` now tells every agent to write session records there. Record the verified 2026.1005_002 publication, the refreshed staged transmit branches (#161) and the cleanup of merged worktrees and branches.

## [2026.1005_002] — 2026-10-05

### Fixes

- A click on the panadapter in USB or LSB now puts the dial on the clicked frequency (#192, reported by GW4GTE and by Damon). Until now the click centred the receive filter instead, so the dial landed 300 Hz plus half the filter width away from the click — about 2 kHz high in LSB with a 3.4 kHz filter. The new default matches SDR#, SmartSDR and Thetis: click the carrier edge of a voice signal. The tuning-step menu's "A click on the panadapter" choice keeps the previous behaviour ("Filter centres on the click") for operators who prefer to click the middle of a signal. The sub-receiver window follows the same choice. CW, AM, SAM, FM and DSB are unchanged, as are the 100 Hz click grid, the dial lock and the marker drag.
- The Peaks menu in the status bar is one level (#191, reported by GW4GTE). "How many" and "Level in" were submenus, and the submenu closed as soon as the pointer moved from the parent row into it, so the count could never be chosen with a mouse or trackpad. Reproduced on macOS 26 in Demo with a real pointer (a menu-bar submenu survives the same movement); the two choices are now inline sections of the same menu. The cause inside the nested SwiftUI menu was not isolated, and other in-window menus with submenus have not yet been probed the same way.

### Features

- One-click band keys in the console's Mode / Filter bank (#191): 160 through 10 m, plus 6 m on radios that tune it, replacing the Band dropdown there. They run the same command as the Band menu — each band restores its own frequency, mode, filter and RF gain, and pressing the lit band steps its band stack. The key for the band the dial is on is lit; none is lit while a transverter is active. Both the full bank (wide windows) and the compact bank (1280 points) carry the row inside the unchanged 124-point strip.
- A faint band beside the hover cursor on the panadapter shows where the receive filter will sit if you click there (#192). It uses the same arithmetic as the click in either click mode and includes RIT, so the preview and the result cannot disagree.

### Documentation

- Document the "Reference amplifier (line protocol)" driver for operators (#190, requested by AI5OS): `docs/ReferenceAmplifierProtocol.md` covers Station Devices setup over TCP, every command and reply, timing, alarms, the inhibit-only safety contract and the known limits. Add `tools/expert-amp-bridge.py`, a dependency-free, monitor-only bridge that presents an SPE Expert amplifier behind Expert Amp Server (`GET /api/v1/status` only) to that driver; missing or stale readings are reported as unavailable, an amplifier alarm is a fault, and a lost status link is a warning unless `--link-loss fault` is given. Verified by its built-in selftest (54 checks) against stand-ins written from the Expert Amp Server 0.4.8 source; not yet run against a real server, a real amplifier or the app. No app code changed for this.
- `docs/Tuning.md`, the README controls table and the in-app manual describe the new click behaviour, the preview band and the band keys.

### Development

- `HERMITSDR_DEMO=1` in the environment of a Debug build enters Demo Mode shortly after launch, so a UI check needs no pointer click on a console the operator may be using. Release builds ignore it.
- `tools/dev-launch-isolated.sh` starts a Debug build with all networking denied by the OS and writes to the production support folder refused, for UI checks beside a running operator instance.

### Validation

- Full suite: 2,249 tests, five intentional skips, zero failures (675.7 s), including five new click-tune regressions (default carrier placement in both sidebands, the previous filter-centred arithmetic with shift, non-sideband modes, preview equals result, stored-choice fallback). Signed Debug and unsigned Release builds, the repository audit and the optimized benchmark (9 s against the 30 s limit) passed. All 50 `tools/*-smoke.sh` fixtures other than the Release launch smoke passed; the sub-receiver fixture now exercises both click modes.
- Native checks used a network-denied Debug build in Demo beside the operator's running app, which was not touched: at 1280 and 1920 points the band row fits both banks; in LSB a click at 14.2050 MHz set the dial to 14.205000 with the default and a click at 14.2150 set 14.216500 with "Filter centres on the click" (2.4 kHz filter); the preview band sat below the pointer in LSB and centred on it in the other mode. With a real pointer the old Peaks submenu closed on entry and the new one-level menu highlighted its items; a count was chosen through accessibility and read back checked. Demo clamps tuning to its recorded 20 m span, so a band key's jump to another band was observed only as the restored mode and filter; no radio was connected and nothing was transmitted.

### Operations

- Save the final release CI result, deployed-feedback checkpoint and operator-reported issues #188–#192 in the canonical project handoff before session exit.

- Enable the website feedback backend and password-protected inbox over HTTPS using the existing Apache/localhost service. Preserve telemetry and service sandboxing, keep credentials outside source, back up deployment files/SQLite, and verify durable receipts, duplicate handling, authentication, CSRF/revision checks and private inbox updates with a synthetic record removed after validation. This server activation requires no new app build.

## [2026.1005_001] — 2026-10-05

### Fixes

- Keep UTC/local clocks and RF power/SWR meters fixed at the right of the console header (#160). Measure the actual tuning-control content and choose the full or compact bank; only overflowing controls scroll, with visible indicators. Compact mode retains band, filter presets/editor, VFO B/offset controls and palette selection, and exposes the unchanged decoder controls in a native popover with an enabled-decoder count. Preserve the 124-point header height, clock digit geometry/colors, calibrated meter style and right-edge padding. Give UTC/local clocks separate accessibility announcements and retain native time-zone/DST editing.

### Validation

- Verify all eight normal mode preset rows at 1280 points, the full bank at 1920, three native dial styles, palette propagation and decoder count/controls. Exercise control-only fallback scrolling with a private receive-only 2.414 GHz display while clocks/meters stay fixed. Pass 2,244 tests (five intentional skips), actual presentation/native instrument fixtures, both app configurations, all 30 dial styles and serial benchmark 9/30 s. No physical radio, transmitter or installed-app operation. A separate 45-minute exact signed Release process/window/RSS check passed with bounded memory (189.3 MiB settled baseline, 189.4 MiB peak). Publish the signed, notarized, stapled 001 DMG after a matching VirusTotal 0/75 verdict; independently download and verify all five public assets, validate the inner app and update the website.

## [2026.1004_010] — 2026-10-04

### Features

- Add a direct FX menu in Receiver → Display for animated waterfall backgrounds, their settings, a Classic static fallback and feature visibility. Keep the existing appearance submenu and the Receiver panel width (#160).

- Add independent SUB seven-band audio EQ and automatic tone notch (#165). Both default off and remain independent with Follow main enabled. EQ gains are bounded and saved per radio; Flat resets the curve without changing the enable choice. Optional fields keep earlier profiles compatible. SUB recordings include this processing. Automatic notch applies to the narrow audio path; bypass it for CW and tone-based digital signals.

### Fixes

- Give Dev builds separate “HermitSDR Dev” support and document folders for settings, auxiliary stores, calibration, caches, recordings and CAT (#187). Dev skips production SquareDeck migration entirely. Released builds retain their existing folders, preference restore rules and legacy migration. Existing preference and Keychain namespaces remain separate. Shared historical Dev files are deliberately not imported because they may contain production data.

### Validation

- Exercise actual settings-mirror and migration sources with fake filesystem roots and in-memory preferences in DEBUG and Release, covering fresh/existing mirrors, privacy precedence, export filtering and shutdown. DEBUG leaves fifteen seeded production/legacy files byte-identical. Verify SUB profile compatibility, finite EQ bounds, main/SUB control isolation and real DSP tone-shaping/notch behavior.

- Deny credential-service IPC and operator Keychain reads in the exact Release launch test. Verify the endpoint exists outside the isolation policy and is explicitly refused inside it, without accessing an operator credential. The corrected full package suite passed 2,244 tests, five intentional skips and zero failures. A two-hour actual RXChain/WAV soak passed 360 rate rebuilds and 28,440 cleanup changes with zero recorder drops and bounded memory; the finalized WAV header, frame/byte counts and sampled PCM were verified. A separate 90-minute signed Release process/window/memory check and serial benchmark (10/30 s) passed. These software and isolated native checks do not establish physical-radio or listening quality. Publish the signed, notarized, stapled 010 DMG after a matching VirusTotal 0/75 verdict; independently download and verify all five public assets, check the inner app and update the website.

## [2026.1004_009] — 2026-10-04

### Features

- Add independent SUB Spectral, Adaptive and ML noise reduction, Off by default, with bounded Spectral/Adaptive amount controls (#165 milestone). Follow main continues to cover mode/filter/AGC; main NR never overrides this slice. Optional profile fields preserve 007/008 catalog decoding and retain choices through rebuild/reconnect. SUB recordings include its own processed audio. Add a narrow SUB-only filtered pre-AGC dBFS LED meter with a single coalesced UI delivery slot, unavailable/keyed blanking and stale-generation rejection; expose one dedicated accessibility value and do not imply calibrated RF power.

### Fixes

- Keep SUB NR/amount and AGC edits on their existing control mailbox; rebuild its channel filter only when the effective mode, width or shift changes, avoiding unnecessary detector resets.

- Remove the three source-reviewed FT8 analyzer dead stores while preserving final message writes, debug logging and bounded duplicate/full-table refusal (#164). RNNoise/pitch generic-model diagnostics remain documented and open.

### Validation

- Select one reducer atomically under the chain lock and apply amounts through the existing synchronized controls; retain TX freeze and generation guards. Cover legacy profile decoding, hostile amounts, actual engine/presentation/main isolation and production-chain exclusive selection. Native receive-only controls require isolated test copies; no listening-quality claim follows from muted checks.

- Verify 2,239 tests (five skips, zero failures), serial benchmark 9/30 s, final signed/unsigned builds and actual passband reset boundaries. Document the distinct Spectral/Adaptive synchronization paths and both FT8 log levels. Publish the signed, notarized, stapled 009 DMG after a matching VirusTotal 0/75 verdict; independently download/verify all five assets and update the website. Retain #187's shared-mirror repair and unbaselined auxiliary-store residual rather than claiming operator data was untouched.

## [2026.1004_008] — 2026-10-04

### Features

- Record unmixed SUB audio independently from the SUB window (#165 milestone), before speaker mix volume/mute. Use distinct SUB/VFO-B filenames, bounded producer buffering and utility-task 48 kHz mono WAV finalization; display duration, dropped frames and saved/error status. Stop on SUB off, rate change, disconnect, window close and quit, with a twelve-hour RIFF duration bound; never restore recording intent or grant transmitter authority.

### Validation

- Linearize recorder producer detachment before asynchronous finalization, so already-snapshotted audio sinks cannot append after STOP. Verify unmixed source ownership, stale generation rejection, independent recordings, availability boundaries and finalized private WAV headers. Extend the actual receiver-controls and diversity facade fixtures with the recording availability owner and assert SUB-off detachment.

### Release safeguards

- Require a protected VirusTotal key and a completed zero-detection verdict matching the final DMG name/hash/size/provenance before automated publication (#186). Remove the missing-key publication bypass while retaining unsigned offline dry runs; add private refusal fixtures and CI enforcement.

### Documentation and diagnostics

- Record the interactive native adapter’s post-Quit relaunch hazard (#187) and exact-PID/temporary-executable guard; distinguish successful private recording checks from the unexpected unsandboxed Dev reopen and restored shared mirror.

- Review application RNNoise built-in model call-site invariants (#164) and add plain/Address/Undefined sanitizer model-weight and finite-input fixtures. Preserve vendored algorithms/licenses and explicitly retain generic pitch/LPC and FT8 analyzer residuals. Published signed/notarized 008 DMG passed the full 2,237-test suite (five skips), exact isolated Release native gate and VirusTotal 0/75; public hashes, sizes, provenance and notarization were independently verified.

## [2026.1004_007] — 2026-10-04

### Features

- Add independent mode, filter width/shift and AGC speed/gain/slope controls to the SUB receiver window, plus its audio mix slider (#165 first milestone). Default Follow main preserves existing behavior and remembers independent choices while following. Persist bounded receive-only settings per physical radio with compatibility for earlier catalogs.

### Fixes

- Use the effective SUB mode/filter for its displayed passband, click tuning, chain rebuilds and FM deviation; main mode/filter/AGC changes no longer overwrite independent SUB choices. Restore the shared AM de-emphasis choice when creating a SUB chain; preserve the existing dial lock and VFO B tuning behavior.

### Validation

- Cover independent/following transitions, hostile numeric settings, sideband/wide passbands, per-radio compatibility and extracted production engine/facade/presentation commands. Run SUB command isolation in CI and document the new receive gates. General receiver-bank allocation, individual output devices and recordings remain open scope in #165. Published signed/notarized DMG passed 2,236 tests (five skips), exact isolated native Release launch and VirusTotal 0/75; public asset hashes and notarization independently verified.

## [2026.1004_006] — 2026-10-04

### Features

- Allow concurrent diversity and independently tuned SUB reception on capable P2 profiles (#176). Reserve the coherent DDC0/1 pair and independent DDC3, preserve monitor suspension and the existing PureSignal allocation, and decode the two streams separately. Explain shared ADC RF front ends and resource refusals; retain both receive choices across supported profile restores.

### Fixes

- Deliver P2 receiver-count changes immediately once bring-up is complete and reset only the toggled SUB sequence tracker; the prior setter updated its working state without sending the promised live DDC configuration.

- Explicitly disable radio mic-jack PTT in RX-only probe DUC configuration, matching the application while PA/MOX/drive remain zero.

### Validation

- Make the virtual P2 radio follow the selected normal/coherent primary DDC and rate; verify stream assignments, independent NCOs, mode transitions, reconnect, resource refusal and stale-port rejection. Add an identity/ownership-gated RX-only concurrent-stream probe with fake-socket safety checks; run its safety and production presentation fixtures in CI.

### Documentation

- Record verified 006 publication, concurrent-stream RX-only measurements and exact release gates; keep coherent RF null acceptance and the general receiver bank explicit, and record the corrected temporary native relay limitation.

## [2026.1004_005] — 2026-10-04

### Features

- Add an original independent spectral impulse blanker in Receiver DSP (#170), Off by default. A broadband FFT rise and robust time-domain spike test qualify bounded complex reconstruction; main/SUB receive audio and decoder taps share the setting. Keep clean samples unchanged at fixed 159-sample IF delay, retain raw full-span displays/recorded IQ, reset on mode/rate/unkey and preserve FIFO continuity on retune. Optional profile fields preserve compatibility with 004 catalogs.

### Fixes

- Keep the expanded Receiver DSP popover at a stable, bounded height and scroll its contents within the display, so SNB and mode-specific controls remain reachable.

- Declare the pure decoded RGBA-to-CGImage factory nonisolated so SSTV/WEFAX worker queues construct immutable images without an implicit main-actor call; UI publication remains on the main actor.

### Validation

- Strengthen isolated release launch checks against cached operator preferences by denying both local/global cfprefsd lookups and all operator preference-directory reads; prime a fake parent preference cache in the policy fixture (#184). Seed interactive copies through their private settings mirror.

- Write Control API fixture stage/refusal progress directly to stderr with elapsed times so sanitizer CI timeouts retain actionable diagnostics (#141); preserve timeout budgets, assertions and actual server behavior.

### Documentation

- Record verified 005 publication, exact-binary isolation, full-suite and successful CI evidence, with explicit remaining issue scope and protected live operator session.

## [2026.1004_004] — 2026-10-04

### Features

- Restore receive operating profiles by physical-radio MAC/protocol before connecting (#171): tuning/rate/RF gain/antenna, band stacks and mode filter memories, NB/NB2/NR/AGC/EQ/APF, squelch, output/volume and sub-receiver/diversity choices. Freeze a shared-settings migration seed; retain saved preferences when a capability or audio device is temporarily unavailable. Transmitter/service settings remain global and no TX authorization is restored.

### Fixes

- Gate RX-only P2 rate-probe control/cleanup on verified idle Orion2 identity and an explicit expected MAC (#185). BUSY, malformed, wrong-identity and timed-out discovery never send RUN=0; partial owned starts still tear down. Receive BPF follows the production Orion2 band map; PA/MOX/drive remain zero.

- Keep Media Deck WebKit script-message reads and playback updates on the SDK-defined main actor, preserving delivery order and removing the untyped cross-task handoff (#164). Vendored DSP analyzer diagnostics remain a separate review.

### Release validation

- Isolate the local exact-binary Release launch probe from live operator sessions (#184): OS-denied network traffic and operator settings access, private preferences/home, exact child-PID cleanup and a native-window ownership check. It no longer discovers radios or selects a process with pgrep.

### Documentation

- Record verified publication of 004 and the existing Control API sanitizer CI timeout/local-pass evidence; keep its diagnostic issue open.

- Record the autonomous 003 feature/release checkpoint and preserve the unshipped #180 startup-health spike, native launch failure, corrected fixture preference impact and required isolation/launcher follow-ups. Published 003 application sources remain unchanged.

## [2026.1004_003] — 2026-10-04

### Features

- Add an Off/NB/NB2 receiver selector and an original bounded causal complex predictor for short impulse reconstruction (#169). The existing hold blanker remains the default; threshold, duty governor, event counting and disabled-sample behavior are retained.
- Add a bundled offline operator manual with sixteen searchable chapters, contextual Help routing for every cataloged instrument, native selectable text and keyboard navigation (#179).
- Import Thetis Midi2Cat XML through a controller/channel/encoder preview, report skipped commands and duplicates, review keying bindings explicitly, and preserve an atomic JSON backup with Undo import (#172). MIDI input must remain disabled during import; existing keying refusal is unchanged.
- Add measured RF IMD5 and explicit floor-limited/unavailable IMD3/IMD5 diagnostics; refine off-bin tone locations, reject clipped/invalid samples and insufficient product bandwidth, and prevent floor-limited IMD3 from qualifying predistortion trials (#182).

### Documentation

- Survey Apache Labs ANAN Core v1.128, open nine focused feature-gap issues (#174–#182), and record overlap, source evidence and validation limits in catalog #183.

- Survey hpsdr-rs at pinned revision, open eight confirmed feature-gap issues (#165–#172), and record the comparison catalog (#173) with existing-feature and validation distinctions.

- Record independently verified publication of 2026.1004_002, including signed/notarized release, clean VirusTotal scan, website update and dashboard country display fix.

## [2026.1004_002] — 2026-10-04

### Receiver layout
- Move console tuning arrows and step picker to a centered horizontal row in the bottom Receiver/Transmitter/Workspace strip.
- Pair Auto gain/Blanker, AGC/NR and Notch/Squelch horizontally in the Receiver bank, reclaiming three control rows and a divider at the existing panel width.

### Website
- Show all countries in the dashboard overview table and group smaller donut categories into Other so chart totals match the full dataset.
- Add Ask The Crab audio troubleshooting screenshot and explanation to hermitsdr.com, including on-device and optional online assistant modes.

### Added

- Add the selectable Black Hole theme with pure-black window, panel, title,
  control, inset and app-owned popover surfaces. Native menu popups use macOS
  dark appearance; colored safety indicators and selection cues remain.

- Add a local clock below UTC with matching seven-segment geometry, green
  hours/minutes and red seconds. A local-clock settings picker selects a
  time zone and automatic daylight-saving correction or standard time.

### Fixed

- Render unselected console filter presets in darker orange/amber to separate
  them visually from mode selectors while retaining the selected green state.

- Remove the duplicate console UTC heading, keeping its amber trailing tag.

- Add a small right inset to the main console RF power/SWR meters so the
  bars and scale labels clear the window boundary.

- Match TX Meters to the main console's black-face, full-width ruled LED
  meters, with centered readouts and the same RF power/SWR scales. Preserve
  audio warning thresholds, peak holds and transmitter controls.

- Fit the Software Update window to its compact content instead of leaving
  wide empty margins. Check for updates promptly on every launch and present
  available releases, retaining automatic-check opt-out and skipped versions.

### Documentation

- Record independently verified publication of 2026.1004_001, including
  public release documentation and website download-card update.

## [2026.1004_001] — 2026-10-04

### Changed

- Enlarge the console UTC clock with prominent amber hours/minutes and smaller
  red seconds, aligned along the bottom of the black instrument face.

- Move the amber UTC clock onto the black tuning face beside power/SWR, make
  the console header black, and illuminate controls yellow/green/red according
  to availability, enabled/window-open state and stop/transmit/fault state.

- Give the entire console tuning strip a continuous solid black face, including
  section labels and unused space. Remove beveled title bars and the frequency
  outline, keeping meters and controls overlaid with their existing colors.

### Documentation

- Record independently verified publication of 2026.1003_002, public release
  documentation and website download-card update; retain frozen release notes.

## [2026.1003_002] — 2026-10-03

### Added

- Pulse the status-bar version yellow and float an “Update Available!” sticker
  above it when the existing updater offers a newer release. Clicking the
  version opens Software Update; the standard app-menu update entry remains.
  Reduce Motion keeps the highlight and sticker steady.

### Changed

- Extend console RF power and SWR bars to the right edge of their panel by
  placing readings beside the scale labels instead of reserving a blank column.
  Keep end-of-scale numbers inside the meter bounds.
- Draw attention to Provide Feedback with a gentle theme-colored breathing
  glow. Keep a steady highlight with Reduce Motion and pause when inactive.

### Fixed

- Make feedback connection checks show progress and the last check time, and
  explain missing server setup, disabled delivery, HTTP failures and invalid
  responses instead of repeating an unchanged generic message.

### Validation

- Pass all 2,170 regression tests (five intentional skips), clean Debug/Release
  builds, feedback delivery and native control checks, repository audit, and
  the optimized performance gate (nine seconds against a 30-second limit).
- Inspect offscreen production feedback, full-width meter and update-sticker
  renders. No live radio/RF session or real feedback submission.

## [2026.1003_001] — 2026-10-03

### Changed

- Give the console frequency readout and RF power/SWR meters solid black faces.
- Replace the decorative tuning ribs beneath the console frequency with a
  calibrated S-meter in the same ruled LED style as power/SWR, showing S-units
  and dBm. Remove the duplicate console header S-meter; digit click/scroll,
  frequency entry, font/color menus and the legacy-layout dial remain available.
- Expose every receive mode as a compact button beside the filter controls,
  with the selected mode highlighted and announced for accessibility.
- Enlarge the console UTC digits and use amber across interface palettes.

### Validation

- Pass the full 2,170-test regression suite (five intentional skips), complete
  Debug/Release builds, native presentation checks and the performance gate.
  Inspect the revised console in synthetic Demo; no live radio/RF session.

### Documentation

- Record verified signed/notarized release publication, matching public assets,
  0/75 final-DMG scan, isolated launch and website/documentation updates.

## [2026.1002_001] — 2026-10-02

### Changed

- Redesign the upper console strip with tunable digital frequency numerals,
  mode-specific filter presets and calibrated power/SWR scales. Narrow
  windows can scroll the strip.
- Add 30 frequency display styles: 24 variations from the supplied fonts
  and six earlier designs. Native color pickers independently adjust the
  main digits and the final three digits; font/color choices persist.
- Import custom `.ttf` frequency fonts, with private copies that survive
  moving the original file and checks for digits and a decimal point.
- Add **Provide Feedback** beside Ask the Crab and in Help: complaints,
  issues, praise, feature requests and other feedback, optional contact
  email/app versions, validated fields and local JSON draft export.
- Add explicit feedback delivery with matching receipts and manual retries
  from a private local outbox. Include a separate server endpoint and
  authenticated dashboard inbox with read/unread, completed status and
  internal notes. **Server delivery remains unavailable until configured
  and deployed**; no automatic background retries or telemetry identifier
  accompany a report.

### Documentation

- Record release-candidate regression, performance and DMG packaging validation.
- Record signed/notarized 2026.1002_001 publication, matching public assets,
  0/75 final-DMG scan, isolated launch and website/documentation update.
- Record independently verified 2026.0930_002 publication, clean final-DMG
  scan, isolated signed-app launch, public documentation and website update.

## [2026.0930_002] — 2026-09-30

### Checked

- **The entire codebase was checked with the new GPT-6.1 Sol model (#163).**
  This run combines repository-wide build/static analysis and regression
  checks with focused source review of recording, network lifecycle and
  audio streaming. Physical radio/RF behavior and live external services
  were not exercised; this is not a claim that every source line was
  manually reviewed or that no bugs remain.

### Fixed

- Wave Editor recording finalization now serializes close, rename and
  cancellation, and preserves errors for every caller. Concurrent saves
  no longer race to publish the same partial file.
- Old TCI and Kenwood CAT listener callbacks can no longer stop a replacement
  listener, publish obsolete events or admit peers after shutdown. Kenwood
  receive callbacks also discard data from disconnected peers. TCI Network
  callbacks enter through the actor scheduler, removing peer-state access
  reports reproduced under ThreadSanitizer.
- Overlay AAC queued during the HTTP handshake now flows as soon as the
  response header finishes sending, without waiting for another audio frame.
- Icecast handles joined or fragmented interim/final HTTP responses without
  dropping response bytes or prematurely accepting an incomplete header.
- Correct the coarse Wave Editor peak test to check each column's actual
  sample rather than an unrelated random sample.

### Optimized

- TCI audio bursts schedule one pending drain instead of one dispatch task
  per block, while retaining the bounded newest-audio queue and loss count.
- Wave Editor interpolation and output allocation run outside the producer's
  FIFO lock, reducing contention with the real-time recording tap.

### Added

- Deterministic production-owner regressions for TCI/Kenwood listener restart
  and overlay AAC delivery, plus recorder, TCI burst and Icecast regressions.
  The new owner smokes run in CI and the extended sanitizer workflow.

### Documentation

- Add the sweep report and revised concurrency ownership record; track
  remaining WebKit/vendored-DSP analyzer diagnostics in #164.
- Record the reproduced CAT timer crash, local regression/build results and
  independently verified 2026.0930_001 release, scan and website publication.

## [2026.0930_001] — 2026-09-30

### Fixed

- **Crash shortly after connecting with paired LAN CAT enabled (#162).**
  The idle-client timer introduced in 2026.0929_001 inherited main-actor
  isolation but fired on the CAT background queue, causing a Swift runtime
  trap on its first ten-second tick, even without a CAT client connected.
  Its callback is now explicitly Sendable. Pairing, idle-client cleanup and
  transmit interlocks retain their existing behavior.
- A regression keeps the production timer running through four ticks and
  verifies that idle unpaired LAN peers expire while paired and loopback
  peers remain. The same test reproduces SIGTRAP against the previous code.

## [2026.0929_001] — 2026-09-29

Overnight issue sweep, bug sweep and release. Everything here was built
without a hand on hardware; the "Verified live" paragraph at the end says
what was exercised on the SquareSDR 2 and what was not. Nothing that touches
the transmit path landed: the transmit-side findings of the sweep are staged
on `stage/tx-safety-sweep` and tracked in #161.

### Added

- **AM, SAM and DSB filters to 20 kHz (#158).** The filter slider for AM, SAM
  and DSB now runs to 20 kHz, with 12, 16 and 20 kHz presets beside the
  existing ones. Above 11 kHz the receiver keeps a 24 kHz IF through the
  detector and the audio stages, so the speakers get audio out to half the
  filter width — 10 kHz from a 20 kHz channel — rather than a wider filter
  feeding the same 6 kHz of audio. Widths up to 11 kHz are unchanged, sample
  for sample. C-QUAM stereo, NRSC de-emphasis, RX EQ, AGC and squelch all run
  on the wide path; noise reduction, auto-notch and Audio Unit inserts are
  voice-band tools and are bypassed while it is active, which the filter
  popover says. Decoders, recordings, streams and remote audio stay at
  12 kHz, fed an anti-aliased copy.
- **TCI server, receive-only (#125 milestones 1–3).** Digital-mode programs
  and loggers that speak Expert Electronics' TCI can connect to
  `ws://127.0.0.1:50001` for frequency, mode, filter width, RIT, split,
  volume and mute; signal-level reports; receiver audio at 8, 12, 24 or
  48 kHz (float32 or 16/24/32-bit integer, one or two channels); and spots,
  which appear on the panadapter with the DX cluster's and are removed by the
  program's own `spot_delete` / `spot_clear`. Settings ▸ CAT ▸ TCI server,
  off by default, loopback only, up to eight clients. Tuning goes through
  the same gate as CAT, so the dial lock and transverter ranges apply.
  Nothing sent over TCI can transmit: `trx`, `tune`, `drive`, XIT changes,
  transmit audio and every `tx_` / `cw_` command are refused; the client is
  told `receive_only:true` and reads `trx:0,false` back. Refusals are counted
  in Settings and logged under `cat-audit`. `docs/TCI.md` lists the supported
  and refused commands, the audio frame layout and the sources the wire
  format was checked against (the TCI Protocol v2.0 document, a recorded
  ExpertSDR3 handshake, two other servers and two clients). No third-party
  TCI client has been connected yet.
- **Kenwood CAT over a serial port (#126).** *Settings ▸ CAT ▸ Kenwood CAT ▸
  Serial port for apps on this Mac* creates a pseudo-terminal that software
  which can only open a serial port uses as the radio: give it the path shown
  (`~/Library/Application Support/HermitSDR/CAT/kenwood-tty`). The port is raw
  from the first byte, each client that opens it gets a fresh session, and
  the path disappears when the switch goes off. Apps that pick their port
  from a list of hardware devices will not list it. A *Serial device* picker
  does the same over a real USB-serial adapter (4800–115200 baud) for band
  decoders and amplifier controllers, and retries every five seconds if the
  adapter is unplugged. Not yet tried with a real logger or adapter.
- **Kenwood CAT on the LAN (#126).** *Reach* chooses who may connect over
  TCP: this Mac only (the default), the LAN with pairing, or the LAN without.
  Only private addresses are ever admitted. With pairing a LAN client may
  read at once and must send `HSPAIR` followed by the code from Settings
  before it can tune; a wrong code closes the connection and the third
  starts a one-minute cool-down. The unpaired setting is for loggers that
  cannot send the code and carries the same red warning as rigctl's.
- **More Kenwood commands, all receive-side (#126):** `RT` `RC` `RU` `RD`
  (RIT), `AG0` and `ZZAG` (volume), `ZZSM0` (PowerSDR S-meter), `ZZSP`
  (split). `IF` now carries the RIT offset and the RIT/XIT flags, and `KS`
  reports the keyer's own speed. Keying (`TX`, `RX`, `KY`, `ZZTX`) is still
  refused on every transport and at every trust level.
- **Control API revision 1 (#122):** `setVFOB` sets VFO B, `setFilterPreset`
  picks one of the widths the mode offers, `welcome.radio.filters` lists
  those widths and the range per mode, and the state gains `filterPreset`.
  `welcome.apiRevision` says which additions a server understands;
  `apiVersion` stays 1 and version-1 clients are unaffected. The Python
  reference client gained `--vfo-b` and `--filter-preset` and prints the
  presets. Transmit messages are refused exactly as before.
- **RFSpace NetSDR: 2 MHz span (#140).** The rate picker offers 1536 k on
  NetSDR sessions. The radio runs at its 2 MHz maximum (80 MHz / 40), which
  exists only in 16-bit mode, and a 96/125 polyphase stage brings it to the
  1536 k chain rate. The 25/24 rates up to 768 k stay 24-bit. Signal levels
  read the same in both depths. Verified on loopback fixtures only — the lab
  unit has not been run at 2 MHz.
- **RFSpace NetSDR: frequency calibration (#142).** Settings ▸ RFSpace NetSDR
  shows the A/D clock value the radio holds (control item 0x00B0) and can
  measure a standard-frequency carrier (WWV 2.5–25 MHz, CHU 3.330 / 7.850 /
  14.670 MHz): it tunes USB 1 kHz below the reference, listens for eight
  seconds, measures the carrier to a few hundredths of a hertz and puts the
  dial back. Receive only. Storing the corrected value, or restoring the
  nominal 80,000,000 Hz, is a separate step behind a confirmation, because
  the radio keeps the value across power cycles. A single measurement may
  move the clock by at most 50 ppm and the stored value stays within
  ±100 ppm of nominal. With a reflock board fitted the section says the
  calibration is unnecessary. Never exercised on a radio — see Changed for
  the lock on the write step. The codec also understands the DC-offset
  calibration item (0x00D0); no control in the window yet.
- **Speaker Tracker: jump to an over (#119).** Each row has a ↺ button that
  retunes to the over's frequency and mode and rewinds the RF time machine to
  two seconds before it began. The over is replayed from the IQ history; the
  tracker still keeps no audio. The button is dim, and says why, when the
  history was replaced since the over began, when the over has aged out, when
  it was itself heard from a recording or a rewind, or when the time machine
  is unavailable (not connected, a recording playing, sub-receiver on). When
  only the start of the over has left the history the jump lands on the
  oldest buffered RF and says so.

### Changed

- **NetSDR clock-calibration writes are locked in this release.** Reading the
  stored value and measuring against WWV/CHU work; the *Store* and *Restore
  nominal* buttons stay disabled until the workflow has been validated on a
  NetSDR, because the value is non-volatile in the radio and the correction's
  sign has only been checked against a loopback fixture.
  `defaults write com.hermitsdr.app netsdrCalibrationWrites -bool YES`
  unlocks them for that bench session.
- The usage-statistics service on hermitsdr.com was hardened (see Fixed) and
  redeployed.

### Fixed

- Kenwood CAT settings: the serial-device row was wider than the Settings
  window and pushed the whole column off its left edge; it is now two rows.

#### Crashes found before release

- A change made during this sweep (keeping the IQ inlet across a mid-stream
  rewire, below) made the receive DSP thread overflow its stack about 25 s
  into a live session. Caught on the SquareSDR before anything shipped; it
  never reached a release. The cause is general enough to name: a closure
  held directly as a lock's state is re-wrapped on every access, two frames
  deeper each time.
- **The same pattern was already in shipped code.** The audio-listener
  pipeline (`/stream.aac`, HLS and Icecast, since 2026.0927_007) read such a
  callback on every AAC frame and would have crashed the app after a few
  minutes with listeners connected; the Audio Unit fault sink had it too.
  Both are boxed now, and a documentation test refuses the pattern anywhere
  in the sources.

#### Panadapter, tuning and display

- Dragging the waterfall toward 0 Hz no longer crashes: the pan asked the radio
  for a negative centre when the tuned station sat in the bottom few hundred
  kHz of a wide span (600 kHz AM on a 1536 kHz span). The centre now stops at
  0 Hz and at the radio's top frequency, and a drag never moves the span
  backwards when the dial is parked at the very edge with a wide filter.
- A held ◀ ▶ step button stops when its header disappears under the pointer
  (layout switch, the connect sheet after a lost radio) and after a minute at
  most; it used to keep stepping the dial with nothing held.
- The sub-receiver's green passband fill is clipped to the window like the main
  passband and the TX footprint, so a filter wider than the zoomed view no
  longer stretches the frequency scale.
- Rows waiting to be drawn slide with the waterfall during a drag-pan instead of
  landing a few bins off at the top, and the spectrum trace follows at once.
- The second waterfall texture used while panning is released two seconds after
  the drag (it could hold as much GPU memory as the waterfall itself).
- The resize and closed-hand cursors are restored when the AGC threshold line or
  the spectrum goes away mid-hover or mid-drag.

#### Radio link and receiver engine

- An ANAN that goes silent (power cycle, or another program's discovery probe
  taking the session) is recovered by the stream watchdog: the restart now
  re-establishes command ownership with one discovery probe before the
  bring-up. It used to repeat the bring-up every ~1.7 s at 0 pkt/s while the
  header still read connected, because the firmware ignores commands from a
  host it has not seen a probe from. Test-verified only; the ANAN was offline.
- Starting or stopping an IQ recording, the Band DVR or Remote Access
  mid-stream no longer drops up to one DSP batch (about 5 ms) of IQ from the
  receiver, the time machine and the recording itself.
- Time-machine bookmarks expire, and a rewind returns to live, when the stream
  had a hole the radio link made itself (a watchdog restart, a keyed PureSignal
  capture). They used to replay off by the length of the hole and still look
  valid.
- A Protocol 2 radio with an unreviewed board or old firmware (receive-only
  profile) streams after Connect; it connected without an error and never
  delivered IQ.
- The discovery socket is stored and released on the discovery queue, closing a
  narrow race between Release/Set IP and Connect.
- **NetSDR rate change while streaming.** After the link paused a capture to
  change rate (or input) and started the next one, packets of the old
  capture still in the socket buffer were resampled as if they belonged to
  the new rate. The link now holds packets back until the radio's
  capture-start sequence 0 arrives (or 0.5 s has passed, in case that packet
  was lost) and always drops packets of the other bit depth. The first start
  after connect is unaffected.

#### Decoders

- FT8/FT4 decodes are no longer stamped with the previous band's frequency
  after a retune in the middle of a slot: a capture is dropped when the dial
  moves more than 5 Hz, and decoding resumes at the next slot boundary. Labels,
  the log and PSKReporter spots came from the old carrier before.
- An FT8, FT4 or JS8 slot whose audio stopped part-way (disconnect, replay
  pause) is abandoned instead of being completed minutes later with unrelated
  audio under the old slot time.
- The FT8 station-clock estimate uses the correction that was in force when each
  slot's capture started. The once-a-second tick could move the correction in
  mid-slot and the next measurement then overshot (0.30 s read as 0.50 s).
- Rewinding the RF time machine now moves the slot clock of JS8, WSPR, JT9, JT65
  and Q65 as well as FT8/FT4, so a replayed slot decodes under its own time, and
  RF Vision starts new regions instead of keeping the live ones listed over
  historical signal.
- The CW decoder's noise floor can no longer settle at exactly zero after
  digital silence, which left its signal gate open until the decoder was
  switched off and on.
- A demodulated block containing a NaN or an infinity is dropped before it
  reaches the decoders; one such block used to silence every enabled decoder
  until it was re-enabled.
- **Speaker Tracker times follow the clock, not the sample count (#119).**
  An over heard after a disconnect, a paused stream or audio dropped under
  load was dated too early, by the length of the gap. Times are now taken
  from when the audio arrived.
- Speaker Tracker: channel statistics of the wrong length in a hand-edited or
  damaged store start over instead of indexing out of bounds.

#### Remote control, viewer chat and streaming

- Viewer chat commands are refused whenever the transmitter is armed, keyed,
  tuning, in its unkey tail or held by native FT8/JS8/beacon — not only while
  keyed. An armed station keys by itself at the next slot, and a viewer's
  `!freq` could choose the frequency it transmitted on. The viewer is told
  "The operator has the transmitter armed — viewer tuning is paused".
- Control API tuning commands (`tune`, `tuneStep`, `setBand`, `setMode`,
  `swapVFO`, `setVFOB`) are refused while the shack is keyed, RF-hot or
  between the frames of a native FT8/JS8 program. An armed but idle shack
  still tunes, so a remote FT8 session keeps working.
- **A refused Control API client could lose the reason (#141).** The server
  closed its socket as soon as it had sent its refusal and close frame. A
  WebSocket client answers a close frame with its own; when that answer met
  the closed socket the connection was reset and the client's stack threw
  the refusal away before the application read it — the client saw "socket
  is not connected" instead of `revoked`, `auth_failed` or `cooldown`. The
  server now waits (up to five seconds) for the client's close. This was
  the Thread Sanitizer failure in CI's Control API smoke: under load 25
  refusals in 900 were lost before the change, none in 1,200 after.
- YouTube viewers are recognised by their channel ID instead of their display
  name, and YouTube chat moderators are recognised as moderators. A viewer who
  copies an allow-listed display name no longer gains its privileges; for
  YouTube the allow list takes channel IDs (shown in brackets in the Activity
  log). Twitch login names work as before. Cooldowns follow the account
  through a rename.
- Replies to refused commands and `!help` are limited to one per viewer every
  30 seconds and one every 3 seconds overall, so a viewer typing nonsense
  commands can no longer make the bot answer every line. Every line is still
  logged in the window.
- Viewer commands on YouTube are read when Viewer Commands is on, even with the
  crab co-host off (the chat was only polled for the co-host).
- `!zoom` during a zoom animation no longer over-steps, and can never step the
  sample rate.
- Saving stream keys, the Google client secret or the Mastodon/Bluesky tokens
  writes only the fields you changed. After a Keychain read that failed at
  launch, the next Go Live used to delete the stored keys.
- An idle launch no longer reads the Keychain for the streaming and social
  accounts: the usage heartbeat, the OBS overlay and Auto-Clips read the
  stream status without building the streaming service, and the social tokens
  are read when the window opens or a post trigger fires.
- Live audio for `/stream.aac` listeners and Icecast is handed over in encoder
  order (a burst of frames could arrive shuffled).
- The overlay server drops a connection that has not sent a complete request
  within 10 seconds, so idle connections cannot fill all sixteen slots.
- `HEAD` requests to the overlay server get headers only; a player's `HEAD`
  probe of `/stream.aac` no longer becomes a permanent listener.
- The shack cam picture disappears two seconds after the camera stops
  delivering frames instead of freezing on the last one.
- A streaming destination that attaches while the encoder is producing gets
  its codec headers before any media.
- Discord interaction and webhook tokens are redacted from the system log.
- Stopping a YouTube account-mode start during the silent sign-in refresh no
  longer opens the browser consent page afterwards.
- None of the streaming changes has run against a real service or camera;
  they are covered by tests and the production-code smokes.

#### Settings, files and lifecycle

- Quitting with the main window closed and another window still open now
  releases the radio and saves the last settings. The clean-quit steps lived
  inside the main window, so closing it first left an ANAN "in use", lost the
  final settings and reported an unclean exit.
- A saved or exported time-machine buffer recorded through a transverter
  replays on the RF dial it was heard on, like a normal IQ recording, instead
  of on the radio's IF.
- Seeking inside an IQ recording made through a transverter lands on the
  right samples (it was 12 bytes early, which swaps I and Q), and the Band DVR
  shelf lists such files with their true length.
- Starting the app with paired LAN CAT enabled no longer waits on the
  Keychain: CAT comes up for this Mac at once and opens to paired LAN clients
  a moment later.
- A CAT port that is busy at launch no longer switches the CAT server off in
  your saved settings. The error is shown; the preference stays.
- LAN CAT clients can no longer take every connection: this Mac's own
  programs have their own eight slots, and a LAN client that has not paired
  and stays silent for 30 seconds is disconnected.
- The Meeting Share passcode is kept in the Keychain, and a passcode inside a
  pasted Zoom link is no longer written to settings. Existing values move
  over the first time the window opens.
- Usage-statistics server: malformed dates, identifiers and numbers are
  rejected at the door, and one bad stored row can no longer stop the
  dashboard from loading. Deployed to hermitsdr.com with a self-test.
- Release script: a Gatekeeper rejection now fails the release instead of
  printing "Distributable ready"; the launch check explains a failed start
  instead of exiting silently, and runs with a scratch home folder so it
  cannot overwrite the installed app's settings.

#### Logbook, cluster and station tools

- LoTW confirmation downloads parse again: every real report ends with a bare
  `<APP_LoTW_EOF>` marker that the ADIF reader rejected, so no confirmation was
  ever applied. The marker is accepted only in LoTW reports and never stands in
  for a missing end-of-record. Checked against the documented report format,
  not a fresh download.
- Portable callsigns show the country they are operating from: `W4/DL1XYZ` is
  the United States and `F/DL1XYZ` is France in spot labels, rarity flames and
  the crab's callsign lookups (both used to read Germany). `/P`, `/M`, `/QRP`
  and call-area suffixes are ignored; `/MM` and `/AM` stations belong to no
  country.
- DX spots can be posted on a quiet or heavily filtered cluster node: the
  node's greeting now counts as a completed login instead of waiting for the
  first spot to arrive.
- Stream Deck "open URL" keys open web links (http/https) only; a layout can no
  longer launch a local file or another app's custom link.
- A damaged country-file download (a captive-portal or proxy page) is never
  cached, and an unusable cached file falls back to the built-in copy and is
  refreshed at once instead of degrading country lookups for a week.
- Wave Editor recordings keep their samples in order when stopping coincides
  with a background write, and finishing a recording replaces an existing file
  in one step.
- A MIDI pad or pedal that reports pressure as a stream of controller values
  fires its button once per press instead of once per value.
- The WAV reader rejects files whose header claims an impossible frame layout
  or tens of thousands of channels.

#### Windows (#160)

- **TX EQ A/B row no longer wraps inside its labels.** At narrow widths the
  row takes a second (or third) line of whole controls.
- **MIDI Controller: an encoder mapped to tuning no longer overhangs the
  window.** The row's fixed-width pickers add up to about 830 points in a
  640-point window; the action and step now move to a second line.

### Verified live

On the SquareSDR 2 with the 40 m dipole, receive only, TX SAFE throughout:
drag-to-pan with the NCO following at ×1 on a real Protocol 1 radio (signal
columns stayed aligned through 500 px drags each way, no sequence errors);
zoom-out stepping the sample rate 96 → 192 → 384 kHz with a clean waterfall;
and wide AM/SAM at 20 kHz on a 41 m broadcaster — a recording of the mixer
output shows programme energy to 9.5 kHz that is absent at 10 kHz and
narrower, AM and SAM within ±3 dB of each other above 6 kHz, and clean
hand-overs across 11 kHz in both directions. Also on that session, with
scripted clients rather than real programs: the TCI server's init burst,
`vfo` moving the dial, `trx`/`tune` refused, sensor reports and 12 kHz audio
frames; and the Kenwood pseudo-terminal answering `FA`/`MD`/`IF`, moving the
dial on `FA`, refusing `TX`/`ZZTX1`/`KY`, and serving a client that closed
and reopened the port. Not exercised tonight: the ANAN and the NetSDR (both
offline — every ANAN and NetSDR change above is test-verified only), TCI and
Kenwood with real logging or digital-mode programs, Kenwood over a real
serial adapter or the LAN, any streaming service, a fresh LoTW download, and
the transmit-side fixes, which remain staged (#161).

## [2026.0928_006] — 2026-09-28

### Fixed
- Restore the YouTube Streaming name in the Station menu, window, feature catalog
  and help text, retaining existing streaming settings and destinations.

### Changed
- Compact the TX Controls header into one pinned row with bounded PTT/Tune/test
  buttons, a shared-font status badge, smaller frequency readout and normal log
  button. Combine native digital timing controls to save vertical space without
  changing commands, settings or TX interlocks.

## [2026.0928_005] — 2026-09-28

### Changed
- Render TX Audio Chain as compact left-to-right stage cards with precedence arrows,
  section navigation and horizontally ordered rack units; preserve all live bindings.
- Give auxiliary windows and popovers the main console's shared default label font;
  align measurement headers and update notes with its compact themed surfaces.

### Fixed
- Show Digital-profile forced bypasses consistently on the chain cards.
- Keep the horizontal chain top-aligned when restoring an older tall window.
- Show popup choices directly instead of nesting a single named picker submenu.
- Restore Roger beep directly below Effect in the compact Transmitter Source panel.

## [2026.0928_004] — 2026-09-28

### Changed
- Add an offscreen production-control smoke test for numeric bindings, Float
  conversion, native step snapping, disabled state and accessible labels.
- Extend Aether-style chrome across auxiliary windows, group boxes, menus,
  fields, toggles, DSP numeric tracks and full TX controls. Native menu behavior,
  radio/DSP paths, existing palettes and the previous layout are preserved.
- Add an agent-facing UI inventory, reference mapping and validation checklist.

- Aether Dark is the default palette for fresh settings. The native console now
  uses blue-gray surfaces, cyan accents, narrow applet headers, boxed readouts,
  compact tuning groups and rectangular workspace tabs. Existing palettes and
  the previous layout remain selectable. Tuning, waterfall panning and all TX
  actions/interlocks retain their existing implementations.

### Fixed
- Keep long station/streaming configuration windows scrollable as mappings,
  destinations and diagnostics expand, rather than growing beyond the display.
- Keep Speaker Tracker diagnostics on a separate row and make its event table
  horizontally scrollable, preventing clipped columns and extremely tall rows.
- Keep Audio Unit fallback slider identity stable while refreshing values, so
  keyboard focus and dragging are not reset every second.
- Give RX/TX EQ faders keyboard adjustment and reject edits while disabled.
- Prevent TX policy labels wrapping into single characters beside gain sliders.
- Clarify why the sub-receiver is unavailable in Demo mode or IQ replay.

- Clarify a Kenwood CAT documentation comment so the tuning-source regression
  scanner does not mistake shorthand prose for an unguarded call. No CAT code changed.

## [2026.0928_003] — 2026-09-28

### Fixed
- **Report an Issue, View on GitHub, the guide and the changelog link now
  open the public download repository.** They pointed at the private
  source repository, which shows every ordinary user a GitHub 404. A test
  now fails the build if any app link points there again.

## [2026.0928_002] — 2026-09-28

### Fixed
- **Drag-to-pan no longer wipes the waterfall.** At ×1 zoom (and whenever
  a swipe reaches the edge of the sampled span) the pan retunes the
  radio's centre, and that retune used to clear the waterfall to black and
  restart it from the top. The history now slides sideways by exactly the
  move — every row stays under the relabelled scale and keeps scrolling,
  the way SmartSDR and GQRX behave — with only the strip that scrolled in
  from beyond the old span dark until new rows fill it. Peak-hold and the
  long-exposure ghost slide with it. Other retunes (band change, typed
  frequency, recenter) still clear, because their rows really are stale.
  The pan also keeps the whole receive passband inside the span, not just
  the carrier.

## [2026.0928_001] — 2026-09-28

### Added
- **Tuning controls (Damon: "flexibility in tuning").** A step cluster
  sits right of the frequency readout in the console: ◀ ▶ move one step,
  ◀◀ ▶▶ ten, ⌥ ×10, ⇧ a fifth, press-and-hold repeats and counts ×10 after
  two seconds. The step menu beside it now runs 1 Hz … 1 MHz (with the 9 /
  10 kHz broadcast and 12.5 / 25 kHz channel rasters) or Auto, and a
  *Snap to step grid* switch makes each press land on the grid — channel
  stepping. The same step drives the wheel, the arrow keys and the
  flywheel.
- **Drag the waterfall or spectrum sideways to pan.** Press, hold and swipe
  moves the display window over the sampled span; at the span's edge the
  radio's centre follows on a live session, never so far that the tuned
  signal leaves the span. A click still tunes (now on release), the red
  marker still drags, ⌘-drag keeps the old drag-tune, ⌥-drag in the
  waterfall still scrubs the time machine. docs/Tuning.md lists every
  tuning control and what was borrowed from SDR Console, Thetis, SDR#,
  SmartSDR and GQRX.

## [2026.0927_010] — 2026-09-27

### Added
- **Kenwood CAT emulation, receive-only (#126 milestone 1).** Settings ▸ CAT
  ▸ *Kenwood CAT* serves the TS-2000 command set (FA/FB/MD/IF/AI/FT/FR/SM/
  PC/KS/ID/PS) plus the PowerSDR ZZ equivalents (ZZFA/ZZFB/ZZMD/ZZIF/ZZAI/
  ZZSW/ZZPC) on TCP 127.0.0.1:19090 for loggers and band decoders that
  speak Kenwood rather than hamlib. Tuning and mode go through the same
  paths as rigctl; auto-information sends an `IF` after every change at
  most four times a second. Every keying command (TX, RX, KY, ZZTX) is
  refused — the transmit milestone is a separately reviewed diff. Off by
  default; loopback only. Verified in Demo over TCP and with hamlib's own
  TS-2000 driver. See docs/KenwoodCAT.md.

## [2026.0927_009] — 2026-09-27

### Added
- **AGC threshold line on the panadapter (#134).** DSP ▸ AGC ▸ *Threshold
  line on the panadapter* draws the AGC threshold — the input level below
  which the AGC has no gain left, derived from the gain law
  (target −4.6 dBFS − slope − max gain, ≈ −88 dBFS at the defaults) — as a
  dashed line with its level and the max gain that puts it there. Drag the
  line to set max gain; only the line's grab strip takes the pointer, so
  click-tuning and wheel tuning are untouched. Off by default; draws
  nothing with AGC Off. Pure math and round trip are package-tested.
- **VOX detector on main (#129, keying staged).** The pure voice-operated
  transmit state machine ships in the package with its tests; the keying
  glue and controls wait on `stage/129-vox` for review.

## [2026.0927_008] — 2026-09-27

### Changed
- **Console header on one instrument row.** In the console layout every
  header control now sits on the same 24 pt row with the same rectangular
  face: Connect/Disconnect, the Full/VPN latch, Ask the Crab (a compact
  bordered face instead of the tall pill), the TX button, the UTC clock
  (shorter digits in a 2 pt-radius LCD cell) and the Settings gear (now a
  bordered button). The legacy header is unchanged.
- **TX fault face.** A protection trip (SWR guard, rear-panel inhibit) that
  force-unkeyed the radio now shows as a red FAULT chip in the Transmitter
  bank with a Clear button and the reason as its tooltip, and the header's
  TX button reads TX FAULT until it is cleared — the same acknowledgement
  the TX window's alert performs.

## [2026.0927_007] — 2026-09-27

### Added
- **Audio-only listeners: HLS, a live AAC stream and Icecast (#155).** The
  OBS Studio window's new *Audio listeners* section serves the receiver
  audio (the speaker mix, 44.1 kHz mono AAC-LC) from the overlay HTTP
  server: `/listen` is a phone-sized page with a play button,
  `/stream.aac` a live ADTS stream any player opens, and `/hls/live.m3u8`
  an HLS playlist of ~2 s packed-audio segments for Safari, VLC and car
  radios that take a URL. Same port and LAN switch as the overlay. An
  optional *Voice only* mode zeroes the audio between overs using the
  Speaker Tracker's pre-AGC gate, so a phone across the house hears voices,
  not hiss. The same frames can also feed an Icecast 2 server (HTTP PUT or
  the legacy SOURCE verb, TLS optional, source password in the Keychain)
  with a bounded reconnect ladder and plain-English refusals (401 password,
  403 mount in use, 404 mount). Everything is off by default; nothing here
  can arm, key or tune. The framing, segmenter/playlist, Icecast head and
  response parsing, listen page and HTTP routing are pure and
  package-tested (`AudioBroadcastTests`, `OverlayAudioRoutingTests`).
  Not exercised: a real Icecast server or a phone on the LAN.

## [2026.0927_006] — 2026-09-27

### Added
- **Shack cam picture-in-picture on the stream (#150).** The Live Streaming
  window has a *Shack cam* section: pick a camera (built-in, USB, Continuity
  or Desk View), a corner, a size (10–50 % of the frame width) and Mirror.
  While live, the newest camera frame is composited onto every outgoing
  video frame before encoding, so every destination (YouTube, Twitch, Kick,
  Facebook, custom RTMP) and any recording of the stream carries the picture.
  Camera permission is requested the first time the switch is turned on;
  the camera runs only while the stream is live and stops with it. The
  window itself, local monitoring and the Meeting Share path are untouched.
  Settings persist; changes apply immediately on a live stream. If the
  camera cannot be opened the stream continues without the picture and the
  section says why. Geometry is pure and package-tested
  (`ShackCamLayoutTests`); the compositor is checked by an offline smoke that
  composites synthetic frames (`tools/shackcam-smoke.sh`).

## [2026.0927_005] — 2026-09-27

### Changed

- **Usage ping, round two** (Damon: "proceed with all of the additional
  telemetry"). Heartbeats now also carry the radio firmware, audio output
  class, display size, console panel widths, hidden-feature count, update
  state, the install's first-run date, whether the previous exit was clean,
  and per-interval counts — FT8/FT4 decodes, completed decoder sessions,
  QSOs logged, seconds streaming, seconds keyed (with band/mode), average
  CPU %, average renderer frame time and dropped packets. Counts only, never
  decoded text, callsigns or frequencies. Server side (`tools/server/`): the
  store is now SQLite (typed columns, unique key, indexes, WAL) with a
  gzip-rotated raw JSON-lines archive and a CSV/JSONL export tool; the
  dashboard gains Activity and Performance tabs.

## [2026.0927_004] — 2026-09-27

### Added

- **Auto-Clips** (Station ▸ Audio & Streaming ▸ Auto-Clips, #152): a short
  MP4 highlight after each logged QSO or completed decoder session — a 2 s
  title card (call or decoder kind, band · mode, UTC, your callsign on the
  instrument palette) and then the scrolling waterfall with the receive
  audio, 20 s before the event to 5 s after by default (clamped to what is
  buffered, never shorter than 8 s), 960×540 H.264 + AAC, written to
  `~/Documents/HermitSDR Recordings/Clips/Clip-YYYYMMDD-HHMMSS-<CALL>.mp4`.
  Off by default: while the switch is on the app keeps the last 60 s of the
  final receive mix and of peak-decimated analyzer rows in two bounded rings
  (about 3.8 MB), fed from the existing `audioFanout` / `spectrumFanout`
  taps; nothing is buffered or written while it is off. Policy: scope
  (always / only while a YouTube Live broadcast is up), per-trigger
  switches, clips per rolling hour, pre/post-roll. The window lists clips
  with title-card thumbnails, Reveal in Finder, Post to Discord (thumbnail +
  caption through the snapshot path), a Share to YouTube Shorts placeholder
  (reveals the file — the API layer has no `videos.insert` yet), Remove,
  Render test clip, and an activity log naming every queued / saved /
  skipped decision. Feature catalog entry; hidden like any other tool.
  Nothing in it can arm or key. See `docs/Clips.md`.
- **Live Streaming to several destinations at once** (#144): the YouTube Live
  window is now *Live Streaming* (Station ▸ Audio & Streaming; window and
  feature ids unchanged). One capture of the HermitSDR window + receiver/TX
  audio is encoded once and published to every enabled destination —
  YouTube (stream key or account), Twitch, Kick, Facebook Live, and custom
  `rtmp://` / `rtmps://` servers — each with its own stream key in the
  Keychain (`stream.key.<uuid>`), its own startup/live reconnect ladder, its
  own row lamp (IDLE / OFF / CONNECTING / LIVE / RECONNECTING / FAILED) and
  its own `[Name]`-prefixed log rows. Add/remove rows, reveal/paste keys, Test
  per row or all at once; the header reads `LIVE 2/3`. A destination that
  drops is rebuilt alone while the others keep streaming; the session only
  ends when no destination is left.
- **RTMPS** (`rtmps://`, TLS on 443 — what Kick and Facebook Live require)
  through Network.framework's TLS on the existing `RTMPClient`; the URL
  parser accepts both schemes. Implemented, not yet verified against a real
  Kick/Facebook edge.
- `docs/Streaming.md`; `tools/fake-rtmp-server.py` (loopback fake ingest,
  `--port/--log/--drop-after`) and a Dev-only `HERMITSDR_STREAM_FIXTURE`
  in-memory destination list for the two-destination loopback check.
- **OBS Studio window (#148, #149)** — Station ▸ Audio & Streaming ▸ OBS
  Studio. A built-in HTTP server (port 4997, 127.0.0.1 unless "Allow LAN"
  is on, off by default) serves a transparent **browser-source overlay** —
  callsign, grid, dial, mode, band, S-meter with S-units, SAFE/ARMED/ON AIR,
  the newest decodes, the last logged QSO and the stream state — as one
  self-contained page (`GET /`) plus `GET /snapshot.json` and a Server-Sent
  Events stream (`GET /events`, snapshot on change + 1 Hz heartbeat). The
  snapshot is built from RadioState facts on a 5 Hz coalescing tick and
  pushed only when it changes; every field is bounded. Colours follow the
  skin as CSS variables, every field carries a `data-hs` attribute for OBS's
  custom CSS, and `?accent=`/`?scale=`/`?align=`/`?hide=` restyle a source
  without touching the page. An **obs-websocket 5 client** (host/port in
  defaults, password in the Keychain as `obs.password`) identifies with the
  SHA-256 challenge, keeps OBS's scene list, applies a band-or-mode → scene
  table through SetCurrentProgramScene one second after the dial settles
  (band rules beat mode rules; one request per change), and offers Start /
  Stop stream buttons for OBS's own output. Reconnects with backoff; a
  refused password stops and says so. Nothing in the window can arm, key or
  tune the radio. Docs: `docs/OBS.md`.
- **Viewer chat commands (#151).** YouTube and Twitch viewers can tune the
  receiver from chat — `!freq 7.074 [lsb]`, `!mode LSB|USB|CW|AM|SAM|FM|NFM|DSB`,
  `!band 20m`, `!zoom 1–32`, `!help` — inside the bands, extra frequency
  windows, per-viewer / room cooldowns, allow / block lists and
  moderators-only switch the operator sets in the new **Station ▸ Audio &
  Streaming ▸ Viewer Chat** window (master switch off by default; 40 m and
  20 m open once it is on). Receive-only by construction: the command
  vocabulary has no transmit verb, accepted actions run through
  `setVFO(_, source: .remoteClient)`, `mode`, `goToBand` and the zoom
  buttons only, and a command that arrives while keyed is refused. The pure
  `ViewerCommandGate` (`Integration/Chat/ViewerCommands.swift`) is
  deterministic and package-tested; replies read "Tuned to 7.074 MHz LSB",
  "Outside the allowed 40 m range", "Wait 20 s". Twitch chat arrives over a
  new TLS IRC client (`irc.chat.twitch.tv:6697`, IRCv3 tags for
  display-name / moderator badges, PING/PONG, reconnect with backoff, token
  in Keychain `twitch.token`, anonymous read-only login without one); the
  codec is the pure, tested `TwitchIRCProtocol`. Activity log and a test box
  in the window; `docs/ViewerChat.md`.
- **Social Announcements** (Station ▸ Audio & Streaming ▸ Social
  Announcements, #153): "now live" and logged-QSO posts to **Mastodon** and
  **Bluesky** with the waterfall snapshot as the image. Mastodon takes an
  instance plus a personal access token (`write:media`, `write:statuses`)
  and a visibility; Bluesky a handle plus an app password — both secrets
  in Keychain, Bluesky session tokens in memory only, refreshed ahead of
  expiry. Two editable templates with `{band} {freq} {mode} {call} {grid}
  {link} {utc}` and optional `[…]` segments that vanish when empty; text is
  clamped to 500 characters / 300 graphemes without ever splitting a link,
  and every link becomes a Bluesky facet (UTF-8 byte offsets). Triggers —
  Post when going live, Post each logged QSO — start off; automatic posts
  are ≥ 10 min apart and one per contact; the first post ever is held for a
  preview (text + image), and **Post now** always previews. Activity log
  with the post URLs. The Discord waterfall post is unchanged. Pure
  builders and the two client flows are pinned by tests on a fake
  transport; no post has been made to a real account.
- **Decoder text as live captions (#145).** YouTube Live ▸ *Decoder captions
  (FT8 / CW / RTTY / digital)* (account mode, default off, persisted
  `ytDecoderCaptions`) posts what the decoders copy as caption lines prefixed
  `DEC:` — FT8/FT4 spots with SNR (`DEC: FT8 CQ AA1V FN42 −12 dB`), CW
  skimmer rows with their kHz (`DEC: CW 7028.5 kHz CQ CQ DE W1AW`), and the
  CW, RTTY, Contestia and Digital Modes transcripts assembled into lines
  (newline, 72 characters, or 2.5 s idle) — on the same live-CC HTTP POST and
  VOD-transcript path as the spoken captions, with or without the speech
  transcriber. Pure `Integration/Streaming/DecoderCaptionFeed.swift`
  (`DecoderCaptionFeed`: per-source enable flags, a 6-per-10 s token bucket,
  30 s exact-line dedupe, 96-character cap, `merge` that orders speech before
  decoder cues at the same instant; `DecoderLineAssembler`; `DecoderTextDiff`
  for the rolling transcripts) with 31 `DecoderCaptionFeedTests`;
  `App/DecoderCaptionAdapter.swift` observes `$ft8Spots`, `$skimmerSpots` and
  DecoderCenter's `$cwText` / `$rttyText` / `$contestiaText` /
  `$digitalText` / `$digitalSpots` one publisher at a time (no broad
  RadioState observation). The YouTube Live window shows the last merged
  caption line under the toggles. Not exercised against a live broadcast.

### Changed

- Destinations persist as JSON in UserDefaults `streamDestinations.v1`
  without any secret; the previous single YouTube target
  (`ytIngestURL` + Keychain `youtubeStreamKey`) migrates into the first
  destination on launch (the legacy Keychain item is left in place).
- YouTube account (API) mode is unchanged in behaviour — broadcast creation,
  automatic title, captions/transcript, co-host chat, health poll — and now
  also streams the other enabled non-YouTube destinations alongside; YouTube
  stream-key rows are skipped in that mode.
- Capture and encoders are no longer rebuilt per reconnect attempt: the
  fan-out replays the metadata + sequence headers to a re-attached publisher,
  waits for the next keyframe and re-bases its timestamps.
- Mode segment reads "Stream keys" / "YouTube account (API)".
- **Usage ping heartbeat.** With the anonymous usage ping on, HermitSDR now
  reports at launch and every 15 minutes while running (it was once a
  day), so hermitsdr.com/dashboard can show how many installs are running
  right now and where. Heartbeats add uptime, Mac model, locale/time zone
  and coarse operating facts: radio family, mode, band (never the
  frequency), sample rate, layout, palette and which decoders or streams
  are on. A new Settings ▸ Privacy switch, off by default, adds the first
  four characters of your grid square. Server side (`tools/server/`): DB-IP
  city-level geolocation resolved locally, an active-now model, and a
  rebuilt dashboard with Overview / Where (country → state/province drill
  down, world map) / Live now / Versions / Radios & features / Sessions &
  retention tabs.

## [2026.0927_003] — 2026-09-27

### Added

- **Meeting Share** (Station ▸ Audio & Streaming ▸ Meeting Share): put the
  HermitSDR window and its audio into a Zoom, Google Meet or Webex meeting
  through the meeting client you already run. Paste the invitation link, a
  bare Zoom meeting ID (with passcode) or a Meet code; **Join** opens it in
  the Zoom or Webex app when installed (Zoom deep link with the passcode) or
  in the browser otherwise. A per-provider checklist walks the window-share
  step — Zoom and Webex carry the Mac's sound inside the share, so the radio
  stays on your speakers; Google Meet's browser share carries no audio on
  macOS, so the window offers one-click routing of the radio audio to any
  virtual loopback device it finds (BlackHole and friends) for use as the
  meeting's microphone, plus **Back to speakers**. Any other https meeting
  link (Teams, Jitsi, …) works as "Other". HermitSDR never joins a meeting
  itself and embeds no meeting SDK: the meeting client shares the window.
  Feature catalog entry; hidden like any other tool.

## [2026.0927_002] — 2026-09-27

### Changed

- **Panadapter zoom reaches ×32** (was ×8). The 8192-bin analyzer still puts
  256 bins across the window at ×32, so a single SSB or CW signal can fill the
  display without going blocky: at 384 kHz that is a 12 kHz window, at 96 kHz
  3 kHz. Zoom stays a pure GPU texture transform; history, click-tuning and
  the frequency scale follow as before. The Crab's `set_zoom` accepts 1–32.
- **Zooming out at ×1 widens the sampled span.** When the radio offers a
  higher sample rate on a live session, the zoom-out button, the View menu
  and the Crab step to the next rate instead of doing nothing; at the radio's
  top rate (or during replay) the button disables as it did before. Zoom
  buttons in the console bank, the classic bar and the View menu share the
  same enable rules.
- Zoom steps compound from the animation's target, so a quick second click
  lands on exactly ×16 instead of an in-between value, and the frequency
  scale prints as many decimals as its tick step needs (500 Hz ticks read
  14.1975 / 14.1980, not "14.198" twice).

### Fixed

- The frequency scale drew its ticks stretched whenever the visible span was
  narrower than the RX passband or the transmit footprint (a 9.5 kHz AM
  profile at ×16 on a 96 kHz span): those fills were sized in pixels from
  their bandwidth, a fixed-width child wider than the window grows the whole
  overlay stack, and the scale's canvas filled that wider stack while the
  cursor readout stayed right. Both fills are now clipped to the visible
  width before layout, and the overlay is pinned to the spectrum's size.

## [2026.0927_001] — 2026-09-27

### Changed

- **The console layout is now the default.** Receiver bank, transmitter bank
  and workspace around a full-height spectrum, six interface palettes and the
  compact header greet every launch. The original layout remains available as
  **View → Appearance → Console Layout** (untick it); a saved choice either
  way is respected. The footer's "CONSOLE PREVIEW" caption is gone.
- A pointing hand beside the footer's Receiver / Transmitter / Workspace
  buttons nods continuously so the panel toggles are never overlooked; it
  holds still under Reduce Motion and its tooltip names the ⌘⌥1/2/3 shortcuts.

## [2026.0926_004] — 2026-09-26

### Changed

- Release workflow: a failed dry-run artifact upload (GitHub artifact-storage
  quota) no longer blocks signing and publishing; the dry run's build and
  verification remain the gate.

- Console Preview receiver bank fills its column to the bottom edge; the
  bottom workspace now sits under the spectrum only; the transmitter bank is a
  full-height column as well.
- The receiver bank gained AGC speed and noise-reduction popups, an auto-notch
  latch, and a Record group: IQ (.hiq) and audio (WAV) start/stop latches with
  elapsed time, a recordings-folder button and the RF time machine. These use
  the existing recording and DSP presentation owners. While Console Preview is
  on, the header's recording cluster and the File menu's start/stop recording
  items are removed because the bank owns them; the legacy layout, the KeyMap
  record binding and Open IQ Recording / Show Recordings Folder are unchanged.

## [2026.0926_003] — 2026-09-26

### Changed

- Console Preview transmitter bank now uses the sample-based instrument
  treatment piloted on the receiver bank: a lit "Transmitter" tab with the
  fixed-color SAFE/ARMED/ON AIR chip, a boxed monospaced TX frequency readout,
  a two-row rectangular ARM/PTT and TUNE/2 TONE cluster, Drive and Mic gain
  as aligned label/track/boxed-value rows, adjoining Source/Processing/Keyer
  tabs, boxed popups, lamp-style toggles and compact wrapped shortcut buttons.
  Every gate, action, refusal notice, accessibility label and hover tip of the
  shared operating row is unchanged; the full TX window keeps its original row.
- The transmitter bank is a narrow instrument column: 240–400 points (default
  260) instead of 470–650. Widths saved by the earlier wide panel restore the
  default, and the receiver bank no longer shrinks to 298 points at 1280 wide.
  Reset Layout restores 220 / 260 / 160.
- Console header TX status button and the footer status chip share the
  instrument metrics and the fixed safety colors.
- Shared `InstrumentRow`, `InstrumentPopup` and `InstrumentBankHeader`
  components join the instrument design system; the receiver bank uses them.
  Still opt-in and awaiting operator visual acceptance; no radio behavior,
  DSP, protocol or TX interlock code changed.

## [2026.0926_002] — 2026-09-26

### Added

- Claude continuation handoff with recovered visual references and receiver pilot
  screenshots. The console remains experimental and opt-in pending visual acceptance.

- Sample-based receiver-bank pilot in Console Preview: aligned compact rows,
  boxed values, thin filled slider tracks and rectangular handles. Native slider
  tracking/accessibility and explicit click focus retain keyboard adjustment.
  Existing receiver commands and popup tools remain in use.

- Accessible UTC clock time and descriptive settings, display, waterfall,
  recenter, sub-receiver, decoder activity and RF time-machine control labels,
  including live/replay status and display floor/reference values in dB.

- Optional **View → Appearance → Console Preview**: compact tuning bar,
  collapsible receiver, transmitter and bottom workspace surfaces, persistent
  visibility and keyboard toggles (Command-Option-1/2/3), and Reset Layout.
  Existing renderer, tuning actions and decoder owners remain in use. The
  original layout is still the default.
- Resizable console panels with saved sizes, bounded spectrum space, accessible
  adjustment actions and reset. Compact TX tab includes status, drive, mic gain
  and shortcuts; footer status and Stop & Disarm stay accessible when collapsed.
  ARM/PTT/Tune/Two-Tone now share the full TX window's existing operating row,
  with focused policy updates, pinned controls and visible TX refusals. Arming
  failures also appear in the existing TX notice. Console minimum is 1280×800 with bounded panel space;
  legacy minimum remains unchanged.
- Bottom workspace tabs for Activity, Decoders, Log and Media. Decoder actions
  reopen their selected tab in one click; old right-side Analysis preferences
  migrate to the bottom. Compact FT8 places TX controls beside decodes, Log
  retains searches across tabs/collapse, and Media exposes playback/queue controls.
  Full logbook and media editors remain available. Hidden surfaces are removed
  from accessibility navigation; changing tabs does not enable decoder engines.
- Compact TX Source, Processing and Keyer tabs: source/device/channel, voice
  profile/effect/monitor, RNNoise, gate, de-esser, compressor, AGC and CESSB;
  CW mode/speed/weight/hang/paddle swap/sidetone settings and live key bindings.
  Controls use the existing transmitter owner and facade setters, synchronize
  with TX Controls, and preserve pinned ARM/PTT and scrolling at small sizes.
  File/capture transport, EQ, rack and advanced editors remain in TX Controls.
- Console header now uses a compact, explicitly labeled TX status/window button
  with fixed safety colors. Processing offers the shared graphic/parametric TX
  EQ in a sized popover plus direct rack/chain and Audio Units links.
- Accessibility: descriptive decoder/recording button names, explicit console
  frequency entry with six-decimal prefill (existing 10 Hz tuning preserved),
  adjustable graphic EQ gains and labeled parametric controls with physical
  values. The tenth parametric band label no longer wraps. Updated the inert
  header/settings smoke fixture for the existing NetSDR presentation fields.
- Six interface palettes: Cold Cyan, Arena Teal, Instrument Amber, Phosphor
  Green, Ion Blue and Ultraviolet. Fresh settings default to Cold Cyan; saved
  Hermit/Flux Radio choices remain valid. Waterfall palette is independent.
  Console frequency digits retain amber with the last three red, the RX meter
  graduates through amber to red, and the Crab button has original vector art.
  Safety colors remain fixed across the six palettes.

### Changed

- hermitsdr.com: the VirusTotal verdict and the DMG's SHA-256 now sit inside
  the *Current release* card, in green for a clean scan (amber when a
  release was published unscanned), both linking to the VirusTotal report
  for that exact file. Website script only; no app change.

## [2026.0926_001] — 2026-09-26

### Fixed

- The header RX chip on a NetSDR session now reads **RX RF 1** (or RF 2)
  instead of "ANT1 — this radio has a single RX input", and its tooltip
  names all three rear-panel jacks: RF 1 (main A/D), RF 2 (the X2 option
  board's input, inactive when the radio reports no X2 board) and REF (the
  reflock board's 10 MHz reference). With an X2 board the chip becomes the
  RF 1 / RF 2 switch, mirroring Settings ▸ RFSpace NetSDR.
- CI: the Control API smoke's Thread Sanitizer pass now allows 12 s per
  reply (plain pass stays at 3 s) — it timed out twice on the runner while a
  release signing job shared the CPU. Test harness only; no app change.

## [2026.0925_004] — 2026-09-25

### Changed

- Debug builds (the "HermitSDR Dev" app and the test bundle) now keep their
  secrets under their own Keychain service (`com.hermitsdr.app.debug`), so a
  test or a throwaway Dev-app sign-in can never overwrite the installed app's
  real YouTube stream key, Discord token or pairing tokens again. Public
  builds are unchanged; the Dev app starts with an empty secret store.

### Added

- **RFSpace NetSDR front end in Settings** (new *RFSpace NetSDR* section while
  a NetSDR is connected): RF input selector (RF 1 / RF 2 — RF 2 is the X2
  option board's input and stays greyed out until the radio's options reply
  reports that board, so a unit without one can never be switched onto a dead
  jack), the four hardware RF gain steps (0 / −10 / −20 / −30 dB; the RF gain
  slider snaps to the same steps), a preselector menu (Automatic, the ten fixed
  bandpass filters, Bypass, Mute, and the down-converter path when fitted), and
  A/D dither / A/D gain 1.5× toggles. Choices persist and are re-applied on
  connect; per-channel items carry the selected input's channel ID.
- The link now asks the radio for its installed options (control item 0x000A)
  on every connect and shows them in the section ("No X2 board — the RF 2 jack
  has no A/D behind it · no reflock board (REF jack unused) · sound on" on the
  lab unit); discovery rows badge X2 / REF LOCK / DOWN CONV / UP CONV.

### Changed

- RF 2 requests made before the options reply are held until the radio
  confirms an X2 board; the switch pauses the stream, changes channel mode,
  re-sends filter / A/D modes / frequency / gain on channel 2 and resumes
  (§4.2.2 of the interface spec). Loopback tests pin the sequence and the
  no-X2 refusal.

### Fixed

- NetSDR control writes now retain partial messages in a bounded queue and
  resume on socket readiness, preserving command order under backpressure.
  Socket failures end the session; missing control replies or I/Q for five
  seconds return to the connection screen with an explanation.
- NetSDR connection setup and teardown share the owning queue, reject stale
  socket callbacks, close TCP after failed UDP setup, and cancel socket sources
  when a connected link is released without an explicit disconnect.
- Duplicate/late NetSDR I/Q packets are discarded; a forward gap or capture
  restart clears the resampler and partial output frame instead of blending
  unrelated samples. Packet sequence wrap continues to skip zero.
- NetSDR static-IP validation checks the actual subnet mask, network/broadcast
  addresses and gateway. Valid host addresses ending in .0/.255 on larger
  subnets are accepted; malformed masks and unreachable gateways are refused.
- RF-gain quantization handles extreme integer inputs without overflow. The
  rational resampler safely handles downsampling steps larger than a small
  input block and keeps its stream indices bounded.
- Added deterministic TCP backpressure, packet-order, watchdog, subnet and
  resampler regressions plus production loopback connection/rate/reconnect/
  release tests. These fixtures do not access a physical radio.
- Live-checked on the lab NetSDR (fw 1.13): 40 min without a watchdog trip,
  zero sequence errors; an Ethernet pull returns to the connection sheet
  within 5 s with the reason shown, and the next Connect succeeds.

## [2026.0925_001] — 2026-09-25

### Fixed

- **YouTube Live no longer ends the stream when the live link drops.** A
  2026-09-24 broadcast died after 2,547.9 s on a single remote TCP close
  ("Connection lost while live") because `YouTubeLiveService` only ever
  reconnected during startup; once live, any socket failure went straight to
  teardown and completed the broadcast. A dropped live link now enters a new
  `reconnecting` state and climbs a bounded ladder (1, 2, 5, 10, 15, 20, 30,
  30 s — eight attempts, about two minutes of waiting) that rebuilds the
  capture/encoders on a fresh RTMP session while the broadcast stays up on
  YouTube (auto-stop only fires about a minute after ingest goes quiet;
  stream-key mode resumes on the same key). Even attempts alternate onto
  YouTube's backup ingest (`rtmp://b.rtmp.youtube.com/live2?backup=1`, taken
  from the Data API response in account mode and derived from the primary
  URL in stream-key mode). The caption transcriber and chat state survive the
  gap, so the transcript stays whole; a resumed link logs "Reconnected —
  media is flowing again". The window shows RECONNECTING with a Stop button,
  and the Crab's status text reports it. Pure policy in
  `Integration/YouTube/YouTubeStreamResilience.swift`
  (`YouTubeReconnectPolicy`), pinned by `YouTubeStreamResilienceTests`.
- `RTMPURLParser` keeps a URL query inside the RTMP app name
  (`live2?backup=1`) — that is how YouTube's backup ingest is addressed, and
  dropping it would have published to the primary app on the backup host.
- `RTMPClient` fails a refused TCP connect immediately (retryable) instead of
  sitting in NWConnection's waiting state until the 20 s setup watchdog — on
  a dead ingest edge every reconnect attempt used to cost 20 s, stretching
  the ladder to ~4.5 minutes. The watchdog's coaching now distinguishes "TCP
  never connected" from "connected but no RTMP handshake" (it previously
  claimed the handshake had finished when zero bytes had arrived), and the
  stage is reported as `tcp` until the socket is actually up.
- Verification: the reconnect ladder was driven end to end on the Dev build
  against a loopback fake ingest (three live sessions dropped by the server
  and resumed ~1 s later with media flowing, then a dead listener climbing
  all eight attempts to the "Couldn't re-establish the live link" failure).
  The window capture needs the Screen Recording grant the Dev build lacks, so
  `YouTubeVideoEncoder` gained an environment-gated test-pattern source
  (`HERMITSDR_YT_SYNTHETIC_CAPTURE=1`, never on by default) that feeds the
  same VideoToolbox/FLV path. Not yet exercised against YouTube itself.
- CI: the standalone connection-sheet smoke fixture now stubs the NetSDR
  network-configuration types, so `tools/connection-presentation-smoke.sh`
  compiles again (it failed on 648956c after 2026.0924_001 was tagged; the
  release dry run does not run the smokes, so the published build is the
  same source).

### Added

- **Automatic broadcast title: date · frequency · mode.** Leave the YouTube
  Live Title field blank and account mode creates the broadcast as, e.g.,
  "2026-09-25 · 7.074 MHz USB" (operator-local date, transverter-aware dial
  frequency to the kHz, current mode), resolved at the moment you press Go
  Live; the field's placeholder and a caption preview it, and a typed title
  still wins. The old stored default "HermitSDR live" is treated as blank so
  existing installs pick this up. Stream-key mode cannot name the broadcast
  (YouTube Studio's stream settings do) — the log now says so at Go Live.
  The transcript file name follows the title actually used.
- Account mode polls Stream Health and the broadcast lifecycle once a minute
  while live: BAD/noData/OK/good transitions land in the diagnostics log with
  the fix (bitrate first), and a broadcast ended from YouTube Studio (or
  auto-stopped) stops the local capture cleanly instead of streaming into a
  finished event until the socket happens to drop
  (`YouTubeLiveHealthPolicy`).

## [2026.0924_001] — 2026-09-24

### Added

- **RFSpace NetSDR receive support (#45).** The connect sheet now finds an
  RFSpace NetSDR beside the openHPSDR radios: HermitSDR broadcasts the
  RFSpace discovery request (UDP 48321) every 3 s and listens on 48322, and
  the row shows firmware, serial and MAC with a **RECEIVE ONLY** tag. A
  receiver that has no address — it answers discovery from 0.0.0.0 when its
  DHCP request goes unanswered, which is how the lab unit arrived — gets an
  **Assign IP…** button that writes a static address, mask and gateway (or
  DHCP mode) into the unit through the discovery Set datagram; the change
  applies within seconds, no reboot. Connecting opens the TCP control
  channel on port 50000 (`NetSDRConnection`, the third `HPSDRLink`), binds
  the same port for the UDP I/Q stream and pins it with the radio's
  0x00C5 item, then runs the DDC in 24-bit contiguous mode. The NetSDR's
  DDC rates are 80 MHz divisors, never 12 kHz·2ⁿ, so the link runs the
  radio at rate·25/24 (50 k, 100 k, 200 k, 400 k, 800 k) and a new
  polyphase 24/25 resampler (`RationalResampler`, 64 taps per phase,
  Blackman) delivers the 48–768 kHz chain rate the rest of the receiver
  expects; the outer few percent of the span roll off. RF gain maps the
  slider onto the hardware's four steps (0/−10/−20/−30 dB), the
  preselector stays automatic, dither is on, and an A/D overload status
  lights the OVF badge. **Receive-only by construction:** the NetSDR
  profile reports `supportsTX == false`, so the TX banner, ARM, PTT, TUNE,
  drive, TX antenna and every keying source (UI, CAT, hardware key, Stream
  Deck, MIDI) are absent or refused exactly as they are for a Hermit
  Remote relay — the link's whole TX surface is empty; the TX antenna
  chip and the panadapter's orange TX footprint now also hide on every
  receive-only session. Measured on the lab unit (serial MC000359,
  firmware 1.13): the discovery mode byte is 0 = static, 1 = DHCP, the
  reverse of the CuteSDR header comment; a static write applies within a
  second or two with no reboot. **Live-validated 2026-09-24:** the row
  appeared beside the ANAN and SquareSDR, Connect brought up TCP + UDP on
  the same port, 1667 pkt/s / 2.41 MB/s at 400 k → 384 k, the sideband
  sense is correct (FT8 hump above 7.074 in a raw-stream probe, decodes
  in the app), and 40 m FT8 decoded — CQ AA1V FN42, W1DRC AA1V RR73,
  VE2QE W1DRC 73, CT7AIU KE2IIG FN30. Found on the way: the engine's IQ
  ingress drops every frame whose length differs from the first, and
  240·24/25 alternates 230/231, so the link re-blocks the resampled
  stream into fixed 240-sample frames (`NetSDRFrameAssembler`, pinned by
  test). Not yet exercised: the in-app Assign IP… sheet (the identical
  datagram was sent from a script and is test-pinned byte for byte), the
  sample-rate picker while streaming, the OVF badge on a real overload.

## [2026.0921_002] — 2026-09-21

### Added

- **MIDI controllers as a radio panel (#127).** Station ▸ Control Devices ▸
  **MIDI Controller** opens a CoreMIDI client (no permission prompt) and
  reads every source on the Mac — USB, Bluetooth MIDI, network sessions,
  DJ decks, CTR2-MIDI, an Arduino knob box — filtered by source name and
  MIDI channel so a music keyboard on the same machine cannot tune the
  radio. **Learn** captures the next press, turn or wheel move as a row,
  guessing whether it is a button, an endless encoder or a knob/fader from
  the message itself; the row's pickers correct that, choose one of the
  three relative-encoder conventions (2's complement, binary offset,
  sign-magnitude — controllers rarely say which), and assign the action.
  An encoder mapped to **Tune VFO** moves one tune step per detent (fixed
  step or the control bar's) with speed acceleration — ≥ 8 detents/s ×4,
  ≥ 20/s ×10, both editable — through the dial lock (`TuningSource
  .tuningDevice`); a knob or pitch wheel mapped to **AF volume** does not
  jump when first touched but waits until it passes within 4 % of the
  current volume, then follows (pickup); a pad, key or pedal fires any of
  the Stream Deck's actions — bands, modes, NB/NR/ANF, mute, memories,
  antennas, spoken status, media pads — through the same `performDeckAction`
  executor, so the two panels can never disagree about what a key does.
  Mappings persist in `~/Library/Application Support/HermitSDR/MIDI/
  mappings.json` (versioned; a newer file is refused, not truncated).
  Unplugging the controller, switching it off or quitting the app releases
  every held pad first. **It cannot key the radio in this build:** PTT,
  TUNE, MOX and CW-paddle rows are accepted by the editor but refused at
  press time with a receipt naming the reason — that keying wiring is on
  `stage/127-midi-keying` for review, per the issue's TX gate. The pure
  half (`Integration/MIDI/MIDIMapping.swift`: decoder, document, mapping
  engine) is package-tested (`MIDIMappingTests`, 13 tests) and
  `DocsConsistencyTests` pins that the transport, device controller, editor
  and setup window hold no radio handle. Live on this Mac with a virtual
  CoreMIDI source: connect on appearance, +500 Hz for five slow detents and
  −5.7 kHz for a 12-detent spin (3×1 + 6×4 + 3×10 steps), volume pickup
  engaging at 0.378 and then tracking, a pad switching to 40 m, a PTT pad
  refused with `t` still 0, and source loss/return detected within a
  second. Not yet tried on a physical controller. Docs:
  `docs/MIDIController.md`. Found on the first live run and fixed before
  landing: the CoreMIDI receive block must be `@Sendable` (the #113 crash
  class — a closure literal inside a `@MainActor` class is inferred
  main-isolated and traps on the MIDI thread); the test now pins both
  blocks. `DeckKeyPhase` moved from the Stream Deck device controller into
  the shared `DeckAction.swift` so the package can see it.

## [2026.0921_001] — 2026-09-21

### Added

- **Control API: a documented endpoint for lightweight clients on other
  computers (#122, milestone 1 — receive only).** Settings gains a Control
  API section that, once enabled and while a radio is connected, serves a
  WebSocket over TLS on port 4996 to thin clients that need no SDR code of
  their own: the shack Mac does all the DSP and sends the receiver audio you
  hear (12 kHz, 20 ms frames), a decimated spectrum row stream for the span
  you are looking at (the client picks up to 1024 bins and 10 rows a second)
  and the radio's state — a full snapshot on connect, then only what
  changed, with the S-meter at 10 Hz. A client can tune, step, change band,
  mode, filter, RF gain, attenuator, AGC, NR/NB/ANF, volume, mute, squelch
  and RIT, swap VFOs and arm split, through the same setters the panel uses.
  It shares Hermit Remote's certificate fingerprint for pinning but has its
  own pairing code (Copy / Rotate); each paired client gets Control, Audio
  and Spectrum permissions you can change while it is connected, plus Kick,
  Revoke and Forget, and every pairing, failure, cool-down and refusal is
  written to the `controlapi-audit` log. Three wrong codes from one address
  start a 60-second cool-down; a client that stops reading only loses frames
  or is closed, never slowing the radio, audio or waterfall. **It cannot
  transmit:** the protocol reserves `ptt`, TUNE, drive, TX-profile, mic-gain
  and microphone-uplink messages for a later milestone, and this build
  answers each with a typed `tx_disabled` error and does nothing else
  (test-pinned). The contract is `docs/ControlAPI.md` — transport,
  handshake, every message with units and ranges, exact binary layouts,
  error codes, versioning and a byte-level worked example — and
  `tools/control-api-client.py` (Python standard library only) pairs, prints
  state, tunes and records receiver audio to a WAV.
  `tools/control-api-smoke.sh` runs the production server against a fake
  radio on loopback, including the Python client over real TLS. Off by
  default; the production Keychain identity path, the Settings section and a
  second machine on the LAN are not yet tried.

- **The panadapter can now trim itself, and label what it sees (#135).** An
  **Auto** latch beside the Floor/Ref sliders measures the band noise across
  whatever is on screen — the level a quarter of the visible bins sit below,
  so carriers, broadcast slabs and busy segments don't count — and parks the
  display floor about 8 dB under it while keeping the floor-to-reference
  width you had. Change bands and it re-trims within a second; otherwise it
  moves slowly (smoothed, 8 dB/s at most, 1.5 dB of hysteresis) so fading
  doesn't pump the colors. It holds still while you transmit, for a moment
  after you unkey, and across time-machine jumps. The sliders show the live
  values; nudge either one and Auto lets go. A new **Peaks** menu labels the
  strongest 1–8 signals on the spectrum with frequency and level in dBm or
  S-units (through the S-meter calibration — a steady carrier agrees with
  the meter within a few dB; a wide voice signal reads lower because only
  its tallest bin is measured), with minimum spacing so one signal earns one
  label, an optional passband-only mode, and hysteresis so labels don't hop
  between adjacent bins. Labels never take a click, hide while keyed, and
  are off by default. No work was added to the DSP thread. Not yet seen on a
  live radio.

- **The AGC now has a Max gain control, so a quiet band stops roaring up
  between overs (#134).** The +80 dB ceiling that was fixed in the AGC is
  now a slider under the AGC speed in the DSP popover (−20…+120 dB). Lower
  it until the noise between transmissions stays where you want it; strong
  signals sound the same at any setting. Changes glide in over 50 ms, so
  dragging it makes no zipper noise. The default is exactly the old
  behaviour, pinned bit-for-bit by test.
- **AGC slope and hang are adjustable, and there is a Long speed (#134).** A
  fold-away section adds slope, hang time and hang level. Long holds its
  gain for 2 s and recovers over 2 more, for nets with long pauses. Picking
  a speed loads that speed's hang into the sliders. All of it is saved, and
  the sub receiver now follows the main receiver's AGC settings live (it
  used to keep the speed it was created with).
- **CW audio peak filter (#136).** In CW mode the DSP popover gains an APF: a
  narrow peak at the 700 Hz pitch (30–300 Hz wide, +4…+20 dB) that lifts the
  station you zero-beat while the rest of the passband stays at normal
  level. A Double pole option gives steeper sides and a shallow dip either
  side of the peak. Only the speaker hears it; the CW decoder and the
  skimmer keep un-peaked audio. Off is bit-identical audio. Not yet judged
  by ear.

- **Dial lock (#138).** A padlock beside the MHz legend in the dial (also
  Radio → Dial Lock, the `L` key, a Stream Deck LOCK key and a tuning-knob
  button) holds the VFO against the things a stray hand does: the wheel and
  trackpad scroll, click-tune and marker drag, arrow keys, the dial digits
  and flywheel, the ◀ ▶ step keys, tuning knobs, Stream Deck tune steps,
  Bandscope clicks and the Sub Receiver window. Anything that names a
  destination still tunes — a band, bookmark or spot, a typed frequency, the
  Crab, A⇄B, a remote client — and so does CAT, unless **Also Hold Against
  CAT** is on (off by default so loggers and WSJT-X keep steering the
  radio). **Hold While Transmitting** locks the dial for as long as the
  transmitter is keyed. A refused gesture flashes the padlock and does
  nothing else. The lock is never saved: every launch starts unlocked. Every
  tuning path in the app now names itself to one gate, and a test pins the
  list so a future path cannot slip past it.
- **Band stack (#138).** Each band now keeps four registers instead of one
  memory. The live register follows the dial, so leaving a band always
  leaves where you were; choosing the band you are already on (Band menu,
  Radio → Band, a Stream Deck band key) steps to the next register, and a
  fresh register starts on the band's phone, CW or FT8 frequency with your
  filter, RF gain and antenna intact. Your existing band memories become
  register 1, older builds still find their one memory per band, and with a
  transverter active the stack is left alone, as band memory always was.
- **Spoken status for eyes-free operation (#137).** Radio → Speak, F5–F8
  (rebindable), Stream Deck keys and tuning-device buttons read out the
  frequency ("seven point zero seven four megahertz" — the dial's RF, so a
  transverter reads 144 MHz, not its IF), the mode and filter width, the
  S-meter in S-units ("S nine plus ten"), or the full status; while a TUNE,
  two-tone or CW carrier is keyed the S-meter readout becomes power and SWR.
  It speaks with the system voice on the Mac's own output and never enters
  network speakers, Discord, recordings or the TX monitor. It is refused,
  with a toast, while a voice transmission is keyed or while **App audio**
  is the armed TX source, because that source transmits whatever this app
  plays. **Announce Band Changes** is optional and off by default. Not yet
  heard.

- **Speaker Tracker no longer mistakes the receiver for the voice: a
  channel-normalized voiceprint is the new default, with a tag-and-measure
  report so a real net can settle whether it tells operators apart (#119).**
  On the one real net it had heard (7.255 LSB, 2026-09-16) every over from a
  roundtable landed in a single unknown cluster: what the filter, its ripple
  and the band noise put into every over dwarfed the difference between two
  people. A synthetic reproduction of that channel now fails the same way
  under the old model (36 overs from six talkers → one cluster). The new
  `hermit-spectral-stats-v2-cmn` model keeps the same 28 statistics with the
  channel they were heard on (dial kHz + mode + filter passband) and, at
  comparison time, removes that channel's running, duration-weighted mean
  and scales each cepstrum by how busy it is. On the fixture the same 36
  overs form 5–6 clusters, and equal error rate falls from 21 % to 8 % at
  6 s overs. A channel's mean is trusted only after four overs and 12 s of
  speech that differ by more than one talker's words explain; until then
  unknown overs are grouped provisionally and nothing can claim more than
  *possible* against a named speaker. One person alone on a channel is
  deliberately left un-normalized. The header shows the channel's state and
  the model menu offers **Forget this channel's running mean**; v1 stays
  selectable for an A/B. **Model change:** existing unknown clusters and
  voiceprints are dropped and named speakers show *re-enroll*; thresholds
  move to the new scale, all provisional. New **tag** column: mark who *you*
  heard (A, B, C… or a callsign) — tags never train anything — then
  **Similarity report…** compares same-talker and different-talker
  similarity, d′ and equal error rate for v1 and v2 side by side, and copies
  or saves Markdown and a CSV of tags plus the statistics (never audio). The
  detector now relearns its noise floor whenever the receiver moves to
  another kHz, mode, filter, sample rate, session or replay. **Not verified
  on real voices**; the numbers come from formant toys
  (`docs/SpeakerTracker.md`), and #119 stays open for the labelled net.

- **Sub-receiver on the ANAN's RX2 input.** Settings ▸ ANAN Hardware gains
  "Sub-receiver on RX2 input (ADC1)": VFO B's receiver is fed from the RX2
  jack and the second ADC, with the second filter board following VFO B's
  band, instead of sharing the main receiver's antenna and filters — a
  second antenna, or a second band, at the same time. Off (the default) is
  byte-identical to the previous two-receiver layout; the main receiver
  never leaves ADC0, and the RX2 input is still grounded and fully
  attenuated while transmitting. Packet-tested against the virtual radio;
  not yet tried on the ANAN (#133).

- **Media Deck Auto PTT.** A latch in the deck header keys the transmitter
  while a pad plays and unkeys 0.4 s after the deck goes quiet, so a pad no
  longer needs a hand on PTT. It keys through the ordinary PTT path — ARM,
  TX policy, protection and coordinator ownership all still decide — and a
  refusal is written to the deck's activity log. The deck never takes over
  a key it did not raise and never re-keys after a manual unkey, disarm or
  protection trip; a 180 s time-out timer stops a looping pad from holding
  the transmitter. The latch is off at every launch and is not part of the
  deck document. Choose **TX Controls → App audio** (or File) so the pad
  actually reaches the transmitter.

### Release engineering

- **Every release DMG is scanned by VirusTotal before it is published.** The
  Release workflow runs the new `tools/virustotal-check.sh` on the stapled
  DMG (lookup by SHA-256, upload when unknown, poll to completion), fails
  the release on any engine detection, and publishes the verdict as a
  `virustotal.json` asset beside `SHA256SUMS`. The website updater now shows
  the DMG's SHA-256 and the VirusTotal result, linked to the report, and
  refuses to run if the two records describe different files. The rules for
  coding agents are in `AGENTS.md`, `CLAUDE.md` and `docs/Release.md`, and a
  consistency test keeps the scan ahead of publication.

### Fixed

- **An armed shack microphone no longer reaches Discord or a live stream
  between overs.** With ARM and TX Monitor on, the processed microphone is
  mixed into the speakers even while unkeyed (the mic-check feature), and
  the same mix fed Discord voice, YouTube Live and every other fan-out
  listener — so shack conversation went out with the receiver audio. The
  speakers keep the mic check; the fan-out now carries the monitor voice
  only while the transmitter is keyed. Remote listeners also hear the
  transmitted audio when TX Monitor is off, instead of silence during an
  over.

- **Time-machine problems are now visible while connected.** Tapping an
  expired event, exporting an excerpt whose IQ had left the ring, or
  rewinding an RF Vision detection with the sub-receiver on stored its
  explanation in the connect sheet's error line, which is not on screen
  during a session — the tap simply did nothing, and the message could
  resurface later when a lost connection reopened the sheet. These
  messages now appear as the waterfall toast at the moment they happen.
  The expired-event tip also names a rebuilt ring (retune, rate change,
  reconnect) as a cause, not only age.

## [2026.0920_001] — 2026-09-20

### Fixed
- **Discord mention commands now answer immediately and deterministically.**
  Exact `@HermitSDR status`, `help`, `frequency`, `mode`, `signal`, `uptime`,
  `recording`, `decoders`, and `waterfall` requests bypass the public AI-chat
  cooldown and reuse the slash-command status formatter. Open-ended mentions
  still use the isolated, rate-limited co-host. Privacy-safe diagnostics now
  show whether a mention was received, accepted, rate-limited, generated, and
  successfully posted without logging its content.
- **Discord voice now supports the required DAVE end-to-end encryption.** Voice
  gateway v8 advertises HermitSDR's supported DAVE version, processes the MLS
  transition messages with a pinned static build of Discord's official
  `libdave`, and encrypts each Opus frame before the existing Discord transport
  encryption. DAVE identities are ephemeral and never written to disk or the
  Keychain. Voice-control JSON is now sent as text frames after HELLO, binary
  frames are reserved for DAVE, v8 heartbeats acknowledge the latest gateway
  sequence, and diagnostics distinguish joining from DAVE readiness and active
  audio streaming.
- **Time-machine bookmark errors no longer compare stale and current buffer
  depths.** A connected-session bookmark error was stored invisibly and then
  appeared as soon as a deliberate disconnect reopened the connect sheet,
  making an earlier 49-second snapshot look inconsistent with the 147 seconds
  just shown by the time machine. Deliberate disconnect now clears stale
  operational errors, and bookmark checks distinguish ordinary age expiry
  from an IQ-history generation replaced by disconnect, retune, rate change,
  or receiver reconfiguration.
- **Protocol 2 Diversity could freeze receiver DSP and the waterfall when
  enabled or disabled mid-stream.** The bounded IQ ingress now discards an
  incomplete packet-coalescing tail when the radio changes callback geometry
  between ordinary 238-sample frames and Diversity's combined 119-sample
  frames. Previously that tail could never finish after the DDC switch, so all
  frames in the new geometry were rejected while packet counters and GPU-only
  waterfall effects kept moving. Regression coverage exercises both live
  238→119 and 119→238 transitions.

### Verified
- **Discord end to end with a live server and radio.** In `#hermitsdr`, exact
  mention commands answered back to back, `/status` returned the live ANAN
  state, `/waterfall` posted a current 7.104 MHz LSB image, and disabling
  status-event notifications suppressed a receive-only tuning event before the
  preference was restored. The bot also completed a DAVE voice session and
  delivered radio audio while local speaker monitoring continued.

## [2026.0916_003] — 2026-09-16

### Fixed
- **Speaker Tracker on the air (#27).** The first live pass (SquareSDR 2,
  40 m phone, 2026-09-16) found the tracker unusable: every "transmission"
  ran to the 60 s cap back to back, band noise on a dead 27.385 clustered
  with itself at 0.98, and one 60 s voiceprint took 26 s to compute while
  1.1 million samples fell out of the 3 s FIFO. Three causes, all fixed.
  (1) The gate ran on the final AGC-levelled audio mix, which never drops
  between overs because a slow AGC pulls band noise back up within a
  second; `VoiceTransmissionDetector` now gates on the receiver's
  **pre-AGC S-meter level** (`RadioEngine.rxSignalDbFS`, the same quantity
  the squelch uses, read atomically by the audio tap) and falls back to
  audio RMS only without a radio. (2) The noise floor started at −60 dBFS
  and could only rise while the gate was closed, so a floor seeded far
  below the band reopened 150 ms after every cap and never converged; the
  floor now learns from the first 0.5 s after enable, ignores pre-stream
  placeholder levels, and a capped segment whose level spread is under
  3 dB (noise or a carrier, never speech) lifts the floor to its quiet
  decile so the train stops. (3) Segmentation and voiceprint analysis now
  run on separate serial queues with a three-deep analysis backlog (later
  segments are dropped and counted as "late"), the FIFO grew to 6 s, and
  the pitch search uses vDSP dot products — 93 ms per segment in the Debug
  app on the same net. The window header shows the gate source and level
  against the floor. Four new tests (level gating against AGC-flat audio,
  loud-floor calibration, capped-train recovery, backlog bounding);
  `docs/SpeakerTracker.md` updated.

### Added
- **#66 audit closure.** FM sideband-orientation tests (a positive audio
  excursion raises the wire's instantaneous frequency, the phase increment
  follows the drive sign, the discriminator loopback keeps audio polarity),
  a wide-FM channel-occupancy assertion, CAT `M FM` / `M FMN` / `m` round
  trip, `FMSettingsModelTests` for the persisted `fmConfiguration.v1`,
  `Capabilities.swift` rows for the CW keyer and the operator TX policy
  (README table regenerated), a Menus.md pointer to both TX Controls
  sections, `DocsConsistencyTests` coverage of `CWKeyer.md`,
  `TXOperatingPolicy.md` and `DigitalModes.md`, a "Device changes and
  latency" subsection in `docs/DigitalModes.md`, and the sidetone-vs-RF
  bound (≤ ~65 ms) in `docs/CWKeyer.md`. The CW hardware items (break-in,
  paddle jack into the keyer, keying latency compensation) are #118.

## [2026.0916_002] — 2026-09-16

### Added
- **Physical Stream Deck support (#52).** Station ▸ Control Devices ▸ Stream
  Deck Setup gains a **Connect** switch (defaults key `streamDeckOn`, off by
  default) that opens an Elgato panel over USB HID and drives it from the
  saved layout. New `Integration/StreamDeck/StreamDeckHID.swift` (IOKit
  transport modelled on the tuning-device manager: manager and input
  callbacks on the main run loop, tile/feature writes on one serial queue,
  Input Monitoring detected and explained, exclusive-owner and unsupported-
  model refusals named, USB write errors counted into the status line) and
  `StreamDeckDeviceController.swift` (layout mirroring, per-key face diffing
  so only changed tiles cross USB, `.page`/`.brightness` handled locally,
  key edges → `DeckAction`s, every held key released when the panel vanishes
  or the app quits, panel reset to the Elgato logo on close). The model table
  adds the 2019 "Original V2" panel (PID 0x006d — the bench unit, serial
  AL26J2C07451, firmware 1.03.000), which shares the MK.2 protocol byte for
  byte; the 15-key layout document is interchangeable between the two.
- **Radio executor** (`App/RadioState+StreamDeck.swift`): band, mode, tune
  steps, band-memory slots, NB/NR/ANF/split/sub-RX/arcade/FT8/skimmer/record/
  mute toggles, palette cycling, RX/TX antenna selection clamped to the
  connected radio's jacks (TX swap refused while keyed), Media Deck pads by
  file/segment/URL, stop-all media and open-URL. **PTT is momentary** (key
  while held, unkey on release) and TUNE toggles; both go through `setPTT`/
  `toggleTune` with the hardware source, so ARM, profile, operator policy,
  protection and the coordinator apply exactly as for the radio's own key
  jack. A refusal comes back as the key's receipt in the setup window.
- **Live faces** (`StreamDeckLiveState.swift`, pure, tested): band keys light
  on the current band and show the dial, mode/antenna/page keys light when
  current, toggle keys show their state, PTT/TUNE keys read SAFE / ARMED /
  ON AIR / CARRIER, cycle keys show the current antenna/palette/step, and
  radio-only actions read "no radio" while disconnected. RadioState's change
  publisher triggers a coalesced (80 ms) redraw. The setup window's grid
  mirrors the panel exactly while it shows the edited page, including held
  keys; a "Show page N on panel" button switches the panel to the page being
  edited, and the status line shows the last key and its receipt.
- **Starter page**: a first run (no layout on disk) and the new wand button
  provide bands / modes / NB / NR / ANF / MUTE / TUNE / PTT laid out for a
  15-key grid, PTT bottom-right. New presets: PTT (hold to transmit), MOX
  toggle, ±10-step tuning, Arcade FX.

### Fixed
- **Stream Deck tiles never rendered.** `StreamDeckRenderer` asked AppKit for
  a 4-sample bitmap without alpha, which `NSBitmapImageRep` rejects as
  inconsistent and returns nil — so since 2026.0818_006 every editor preview
  was blank and a panel would have received nothing. The bitmap is RGBA now
  (the face paints its full background, so the JPEG is plain opaque RGB).

### Verified
- On the bench: the panel opens, its serial and firmware read back over
  feature reports, brightness and all fifteen starter tiles are accepted with
  zero write errors, and the editor renders the same tiles. Physical key
  presses were not exercised in this session (nobody at the panel); the
  input path is the tested `pressedKeys` parser on input report 0x01 and the
  first report is logged (`log show --predicate 'category == "streamdeck"'`).
  No radio was connected and nothing was keyed.
- `StreamDeckProtocolTests` (12) and `StreamDeckLiveStateTests` (5);
  `DocsConsistencyTests` gains a guard that the device controller and
  transport hold no radio handle and the executor keys only via `setPTT`
  with the hardware source.

## [2026.0916_001] — 2026-09-16

### Documentation
- Record publication of 2026.0916_001 from 791c4e7: CI 35081540296 passed;
  tagged release 35082894589 succeeded on the first attempt. Public ZIP/DMG
  checksums, Developer ID signatures, notarization and stapling verified
  independently; mirror and hermitsdr.com updated.

### Fixed
- **Ask the Crab: nets and band words are resolved by the app, not the
  model.** Asked to "monitor the Magnet HF net on 40m", the on-device model
  announced 14.000 MHz (invented) and handed the tune tool 40 MHz (the band
  word read as a frequency), so the receipt said "40.0000 MHz is outside what
  this radio tunes". HermitSDR already held the answer in `MAGNETHF.swift`
  (7.115 MHz USB, Contestia 4/250 at 900 Hz, the JS8Call watch channels and
  the regional net schedule); the crab now uses it. New pure
  `Integration/AI/NetDirectory.swift`:
  - `NetDirectory.resolve` turns the operator's words into a `CrabTarget`
    (dial, demodulator, decoder, waterfall offset, schedule sentence): MAGNET
    HF from the bundled schedule — the 40 m Contestia net, the JS8Call watch
    on 40 m/20 m by band word or time of day, honest notes when the asked
    band carries nothing — then the crab's own remembered skeds by name. The
    schedule line names the operator's region's next net when the MAGNET
    window knows the region, or the net in progress.
  - Band words are bands: "40m", "40 meters", "forty metres" parse as a band
    and never as 40 MHz. Both tune tools (on-device and Claude) switch band
    when the unit is metres, and the executors recognise a model-produced
    40 MHz backed only by "40m" in the operator's words and switch band
    instead of refusing.
  - **Preflight.** `AIAssistant` runs the resolver on the question itself
    before the model sees it; when the words ask to hear a net the app
    knows, the radio is tuned, the decoder started and the receipt posted
    first, and the model is handed that receipt to relay. The `.tune` and
    `.monitor` executors apply the same resolution to whatever the model
    passes, so a hosted model that names the net but invents a frequency is
    redirected to the published dial.
  - **Reply guard.** `CrabReplyGuard` compares every frequency the model
    narrates with the turn's receipts (and the telemetry line it saw); a
    number the receipts never came near is replaced by the last receipt.
  - `web_search` answers about MAGNET HF from the app's fact sheet
    (channels, nets, next occurrence) before any catalog or web hit; the
    router now offers the monitor tool for "magnet", "the net", "listen
    to", "check in". Tool descriptions and the crab's instructions say a
    named net or station is passed by name, never with a frequency from
    memory, and that a band word is a band. Nine new tests
    (`NetDirectoryTests`), including the exact screenshot prompt.

## [2026.0915_008] — 2026-09-15

### Documentation
- Record publication of 2026.0915_008 from 8419184: CI 35010566081 passed;
  tagged release 35012064544 succeeded on the first attempt. Public ZIP/DMG
  checksums, Developer ID signatures, notarization and stapling verified
  independently; mirror and hermitsdr.com updated.

### Added
- **App audio as a TX source.** TX Controls › Source gains **App audio**:
  ScreenCaptureKit captures HermitSDR's own audio output — the Media Deck's
  YouTube and web pads — and feeds it to the TX chain as 48 kHz stereo blocks
  with the file player's contract (silence while idle, so keyed carrier modes
  are unchanged). Only this process is captured; the first arm asks for the
  macOS Screen Recording permission; ARM, PTT and every interlock apply as
  for the mic. This reverses the earlier "YouTube audio is never routed to
  TX" rule at Damon's explicit request; the Media Deck docs and pad text say
  so.
- **YouTube sign-in for the Media Deck.** The pad editor and the player
  sheet show a YouTube account row with Sign in… / Sign out. Google's own
  page loads inside a persistent per-install web session shared by every
  YouTube pad (`WKWebsiteDataStore(forIdentifier:)`, Safari-equivalent user
  agent so Google accepts the embedded sign-in), so a YouTube Premium
  account plays ad-free. HermitSDR reads only the cookie names that prove a
  session exists; Sign out wipes the store. Three new tests.

## [2026.0915_007] — 2026-09-15

### Documentation
- Record publication of 2026.0915_007 from 4eafcc3: CI passed; tagged
  release 35003991671 succeeded on the first attempt. Public ZIP/DMG
  checksums, Developer ID signatures, notarization and stapling verified
  independently; mirror and hermitsdr.com updated.

### Added
- **Digital Modes window** (Decode › Digital Modes): twelve new native
  receive-only decoders hosted one at a time behind a shared
  `DigitalModeDecoding` contract — PSK31/63/125, Olivia (the Contestia MFSK
  codec generalised to both families), MFSK16 (4/8/16/32), THOR, DominoEX,
  Feld Hellschreiber (raster panel), 300 Bd HF packet/APRS (AX.25, FCS
  checked), JS8 receive (normal speed, LDPC(174,87) sum-product decoder,
  frame reassembly), WSPR (type-1, K=32 Fano), JT65A (RS(63,12)
  Berlekamp–Massey), JT9A, and Q65-30A/60A (QRA(65,15) belief propagation).
  Text modes print, weak-signal and packet modes list decodes with S/N, dT
  and audio offset, Hell paints. Mode and centre persist; Ask the Crab starts
  any of them ("monitor PSK31", "decode WSPR here"). 140 new tests with
  modulator fixtures; measured loopback thresholds and every limitation are
  in `docs/DigitalModes-Window.md`. No on-air reception yet. Built by five
  parallel workers from the published protocols; constants confirmed
  against WSJT-X, JS8Call and fldigi sources, implementations our own.

## [2026.0915_006] — 2026-09-15

### Documentation
- Record publication of 2026.0915_006 from 1861337: CI 34990451993 passed;
  tagged release 34991823752 succeeded on the first attempt. Public ZIP/DMG
  checksums, Developer ID signatures, notarization and stapling verified
  independently; mirror and hermitsdr.com updated. Live NMF radiofax
  evidence recorded on #117.

### Fixed
- Ask the Crab's station tuning now survives the on-device model's habits.
  Live on the SquareSDR 2, "Take me to a WEFAX frequency and mode for Boston
  Coast Guard and begin decoding" made Apple's model call `monitor_mode`
  with an invented 13.375 MHz and an empty station argument; the executor
  now resolves the station from the argument, the mode text or the
  operator's own question, and a resolved station's schedule overrides any
  model-supplied frequency. Verified live: the second try landed on NMF's
  9110 kHz outlet (dial 9.1081 MHz USB) with the fax decoder on.
- When Apple's on-device model fails to narrate after a tool has already
  run (GenerationError −1 was seen right after the station reply), the crab
  now answers with the tool's own result instead of "skittered into a
  snag" — the radio had moved and the receipt already said so.
- The station reply is shorter (callsign, place, dial, schedule note, other
  outlets) so it fits the on-device context.
- Outlet choice now uses the listener's distance. From FN42, 50 km from
  NMF's Marshfield transmitter, the day rule picked 9110 kHz and a forced
  start painted noise; NMF's 6340.5 kHz outlet was S9+27 and painted the
  1538Z surface analysis (`docs/bench/2026-09-15/claude-nmf-6340-wefax-*.png`).
  Within ~700 km of a station the crab now takes the lowest open outlet
  (skipping the 2 MHz-class one by day); farther away the time rule stays.

## [2026.0915_005] — 2026-09-15

### Documentation
- Record publication of 2026.0915_005 from adb8b18: CI 34983735803 passed;
  tagged release 34984993447 succeeded on the first attempt. Public ZIP/DMG
  checksums, Developer ID signatures, notarization and stapling verified
  independently; mirror and hermitsdr.com updated.

### Added
- Ask the Crab can look things up. A new `web_search` tool answers "what is
  MAGNET HF?"-class questions: HermitSDR's own feature catalog first (no
  network), then — only with the new **Web search for unfamiliar terms**
  toggle under the crab's gear, off by default — a bounded web lookup. The
  on-device crab sends the search terms to DuckDuckGo, then its instant
  answers, then Wikipedia (8 s each, five results, 1,600 characters); the
  Claude backend uses Anthropic's hosted `web_search_20260209` tool instead
  and the reply lists its cited sources. Only the search terms leave the
  Mac; viewer chat never gets web search.
- Ask the Crab knows the U.S. Coast Guard / NWS radiofax outlets. "Take me
  to a WEFAX frequency for Boston Coast Guard and begin decoding" now tunes
  NMF's scheduled outlet for the current UTC hour (4235 / 6340.5 / 9110 /
  12750 kHz, dial 1.9 kHz below in USB so black/white land on 1500/2300 Hz),
  starts the decoder and lists the other outlets and broadcast blocks; NMG
  New Orleans, NMC Point Reyes, NOJ Kodiak and KVM70 Honolulu likewise
  (`UtilityStations.swift`, from the NWS rfax schedule). `monitor_mode`
  gained a `station` argument; a bare "weather fax" request names the
  stations instead of pretending 7.190 is one.

### Fixed
- The crab no longer claims a ham frequency is "a Coast Guard frequency":
  without a matching station it says which ones it knows.

## [2026.0915_004] — 2026-09-15

### Documentation
- Record publication of 2026.0915_004 from 0a99e31: CI 34970087891 passed;
  tagged release 34971256374 (dry run + signed job) succeeded on the first
  attempt. Public ZIP/DMG checksums, Developer ID signatures (UG29A6ZW54),
  Gatekeeper Notarized Developer ID and stapled tickets were independently
  verified, with identical app contents and the empty public tag anchor.
  Mirror updated in HermitSDR-releases; hermitsdr.com links the new 28.5 MB
  DMG.

### Added
- Contestia decoder (Decode › Contestia Decoder): native receive of Pawel
  Jalocha's MFSK mode, written from the published protocol — Walsh-Hadamard
  FEC blocks, `0xEDB88320` scrambling with 5-bit plane rotation, Gray-coded
  tones, the 6-bit uppercase alphabet, fldigi's carrier placement, and block
  sync with per-phase S/N gating over ±8 bins. Eleven standard geometries
  from 4/125 to 64/2000, audio centre and REV controls, live LOCK / S/N /
  offset readouts, Decoder Activity session reporting. Nine tests including
  noisy, offset and reversed loopbacks; `docs/Contestia.md`. No on-air
  reception yet.
- Ask the Crab now handles digital modes. A new `monitor_mode` tool tunes
  (if a frequency was given), sets the right demodulator and starts the
  matching decoder — Contestia, FT8/FT4, CW, RTTY, SSTV, weather fax, ALE —
  and `set_mode` accepts those names too. "Monitor Contestia on 7.115"
  therefore tunes 7.115 USB and starts the Contestia decoder instead of
  refusing. JS8 points to the MAGNET window; modes with no native decoder
  (Olivia, PSK, MFSK…) get an honest answer and the fldigi audio route.
  `set_decoder` also learned Contestia, SSTV and fax.

## [2026.0915_003] — 2026-09-15

### Added
- Speaker Tracker (#27), Decode › Speaker Tracker, off by default. Received
  voice transmissions are segmented by an adaptive gate, a local
  spectral-statistics voiceprint (mel cepstra, tilt, pitch) is computed off
  the audio thread, recurring unknown voices are grouped as `UNKNOWN n`, and
  a named speaker is matched with a visible similarity and one of
  match / likely / possible / unknown / ambiguous / insufficient. Rename a
  cluster, assign, create, mark wrong, merge, exclude and delete; profiles
  learn only from confirmed evidence and stay provisional until 6 s is
  enrolled; replayed audio is listed but never enrolled. Everything lives in
  a versioned local JSON file with a recovery copy on corruption and a
  "Delete all data" action; no audio is retained and nothing is uploaded.
  The embedding model is versioned and swappable behind a protocol. 15 tests
  with synthetic formant voices; `docs/SpeakerTracker.md`.

## [2026.0915_002] — 2026-09-15

### Added
- Transverter profiles (#66 §3). Named IF→RF station paths with an RF
  offset, optional inversion, an IF window, RX/TX enables, an explicit
  per-profile drive ceiling and antenna paths, edited in Settings ›
  Transverters. The dial (with GHz/100 MHz digits when needed), CAT `f`/`F`
  and `\dump_state`, Ask the Crab, the logbook, PSK Reporter, DX self-spots
  and the operator TX policy read RF; the NCO, waterfall, DSP, hardware and
  calibration limits stay on the IF. RF requests outside the profile are
  refused with a reason instead of clamped; profile changes are refused
  while keyed; TX is refused for receive-only profiles, out-of-window IF, or
  drive above the ceiling. `.hiq` recordings made through a profile carry a
  v2 header with the mapping and replay with the recorded RF on the dial.
  Band memory is not written while a profile is active. Nine model tests;
  `docs/Transverters.md`. No transverter hardware was connected.

## [2026.0915_001] — 2026-09-15

### Added
- Authenticated CAT over the LAN (#66 §6). With **Allow LAN** on, peers that
  are not on this Mac may read but must `\pair` before any command that
  tunes, changes mode/antenna/drive, or keys — those answer `RPRT -9` until
  then. Pairing accepts the plain 32-character code from Settings or a
  single-use HMAC-SHA256 challenge/response (`\pair` → `PAIR <nonce>`), so
  a captured exchange cannot be replayed. The token lives in the Keychain
  (`cat.lan.token`, minted lazily on first LAN start), Settings shows the
  code with Copy and **Rotate** (drops every paired peer), three failed
  attempts from one address start a 60 s cooldown, a flood of more than 200
  commands/s closes the connection, and every decision is audited to the
  unified log (`cat-audit`, peer address and command head only). Loopback
  peers are unchanged. A separate **Legacy** toggle restores the old
  unauthenticated LAN behaviour for Hamlib NET rigctl clients on another
  machine, with a red warning and a Digital Mode Check flag. PTT still
  passes ARM and every interlock. 12 new parser tests plus a TCP gate test;
  `docs/DigitalModes.md` "CAT over the LAN".

## [2026.0914_004] — 2026-09-15

### Fixed
- FT8/FT4 panel rows decoded from the time machine or a file replay now
  carry an orange REPLAY badge (#117), matching the Decoder Activity
  sessions. Those rows were already kept away from the sequencer and
  PSKReporter; only the marker was missing.

### Documentation
- Record 2026-09-15 on-air QSOs #3 (KN1B) and #4 (KJ5DZV) on the installed
  2026.0914_003 at 20 % on 40 m, and the time-machine replay / `.hiq`
  re-open checks for #117 (`docs/SquareBench-2026-09-14-Claude.md` §10).

### Documentation
- Record publication of 2026.0914_004 from 5a95431: exact-source CI
  34958402650 passed; tagged release 34958404616 (dry run + signed job)
  succeeded on the first attempt. Public ZIP/DMG checksums, Developer ID
  signatures (UG29A6ZW54), Gatekeeper Notarized Developer ID and stapled
  tickets were independently verified, with identical app contents and the
  empty public tag anchor. Mirror 3e06d8d in HermitSDR-releases; hermitsdr.com
  now links the new 28.2 MB DMG.

## [2026.0914_003] — 2026-09-14

### Fixed
- OmniSkimmer no longer decodes FT8/FT4 bursts or steady carriers as CW.
  A tone that stays up through the whole 1.5 s probe is now DATA (not
  keyed), and a candidate whose carrier follows FT8's 12.6 s on / 2.4 s
  off cadence twice is locked as DATA until the pattern breaks. DATA rows
  show no text and are re-probed every 10 s so a station that opened with
  a tune-up gets its decoder back.
- The About window's Copy System Information button now carries an
  accessibility label and identifier so diagnostics can be pulled by
  automation.

### Documentation
- Record publication of 2026.0914_003 from 20268b9: exact-source CI
  34871602903 passed; tagged release 34871605257 (dry run + signed job)
  succeeded on the first attempt. Public ZIP/DMG checksums, Developer ID
  signatures (UG29A6ZW54), Gatekeeper Notarized Developer ID and stapled
  tickets were independently verified, with identical app contents and the
  empty public tag anchor. Mirror 7ef520d in HermitSDR-releases; hermitsdr.com
  now links the new 28.2 MB DMG.

## [2026.0914_002] — 2026-09-14

Second on-air QSO, this time validating the sequencer fixes below at 20 %
drive: **WU1T ↔ W8NGA (EM89), FT8, 7.074 MHz, 15:53 UTC** — report,
R-report, one RR73, their 73, idle. A decode-row click during the keyed CQ
left the dial at 7,074,000 Hz. Report: `docs/SquareBench-2026-09-14-Claude.md` §6–8.

### Fixed
- FT8 sequencer: the RR73 allowance is now a hard bound (#66). On the first
  on-air QSO every message addressed to us — a repeated report, a third
  caller — reset the stall budget and with it the RR73 repeat count, so the
  sequencer kept sending RR73 until STOP. A separate RR73 counter that no
  incoming traffic resets, a stall budget that only the partner's progress
  clears, and an immediate close when the partner is decoded calling
  someone else. After the first RR73 a new caller with a grid or report is
  answered straight away (run mode) instead of being ignored.
- Decode-row clicks no longer retune the dial while native FT8/FT4/JS8 is
  sequencing, beaconing or keying (#66): a click during the first QSO moved
  the dial 470 Hz mid-exchange. The row reports the frozen dial instead.
- OmniSkimmer's chatter gate no longer blanks genuine high-speed CW: it
  now needs pinned-fast marks *and* a last dozen letters made only of
  dit/dah runs (E T I S H 5 M O 0), which is what threshold noise prints. The 35 dB station at 7020.3 kHz on the 2026-09-14 capture is a
  real 52 WPM sender (dits 8.7 / dahs 27.5 frames) and copies throughout
  again; the capture fixture can trace one candidate
  (`HERMITSDR_SKIM_TRACE=<kHz>`).
- RF Vision no longer labels threshold flicker as CW: a narrowband track
  that keys at the 20 rows/s cadence must also stand 12 dB above the mask,
  otherwise it stays "?". On 9 MHz every CW row had been an 8–9 dB flicker
  while real 40 m CW ran 15–35 dB (Codex's "implausibly fast CW" note).
- OmniSkimmer's RTTY verdict now requires two tightly clustered tones,
  not just a 110–320 Hz spread of instantaneous frequencies: two FT8
  signals sharing a 375 Hz channel (the 40 m FT8 segment) kept appearing
  as garbage RTTY rows.

### Documentation
- Record publication of 2026.0914_002 from 6dbe3a2: exact-source CI
  34867502027 passed; tagged release 34867504021 (dry run + signed job)
  succeeded on the first attempt. Public ZIP/DMG checksums, Developer ID
  signatures (UG29A6ZW54), Gatekeeper Notarized Developer ID and stapled
  tickets were independently verified, with identical app contents and the
  empty public tag anchor. Mirror 5064f72 in HermitSDR-releases; hermitsdr.com
  now links the new 28.2 MB DMG.

## [2026.0914_001] — 2026-09-14

First on-air QSO: **WU1T ↔ KA3MAJ, FT8, 7.074 MHz, 14:06 UTC** (#9), native
FT8 sequencer end to end on the SquareSDR 2 → Mercury Lite → 40 m dipole at
30 % drive, six frames keyed 12.61–12.73 s with 17.3–17.5 s receive gaps
under the Mercury Lite timing preset. Session report:
`docs/SquareBench-2026-09-14-Claude.md`.

### Fixed
- OmniSkimmer CW rows no longer read 90–150 WPM E/T soup on real
  traffic (#39 item 3). The per-signal decoder seeded its dit length from
  the very first accepted mark, took 8 ms envelope glitches as marks and
  had no upward re-seed, so one glitch at spawn pinned a candidate at the
  maximum speed for life. It now seeds from the first three plausible
  marks, rejects sub-16 ms glitches, re-seeds upward on two agreeing
  over-long marks, holds keying off while the peak sits in the noise
  between overs, and blanks a row whose marks stay pinned above ~43 WPM.
  On the 2026-09-14 7.030 MHz / 192 kHz SquareSDR capture this turns four
  candidates into verbatim copy at 19–41 WPM (one 40 m ragchew reads
  clean) where every one of 30 rows had been garbage; an opt-in fixture
  (`HERMITSDR_SKIM_CAPTURE=<file.hiq>`) replays any receive capture.
- Reject stale OmniSkimmer results after retuning, sample-rate changes,
  disable/re-enable, callback replacement and disconnect (#61, #39). Apply
  new channelizer geometry before accepting queued input, and reset decoding
  across input overload or failed GPU processing so separated IQ cannot be
  mistaken for continuous Morse/RTTY. Drop counts now belong to the current
  configured session; queue ownership and lifecycle regressions cover these
  boundaries without transmitting.
- Apply the same revision/geometry protection to RF Vision so old detection
  labels cannot return after retune, restart, callback replacement or
  disconnect (#61). Preserve wall-clock timestamps for rewound IQ while
  using monotonic admission/publish intervals. Keep policy shedding and
  queue/processing drops separate and reset them for each configured session.

### Added
- Spaced-JS8 reassembly validated (#116): a six-frame native JS8 message
  sent in alternate 15-second slots — the cadence the Mercury Lite preset
  produces — was reassembled in order by JS8Call-improved 3.0.3 over an
  audio loopback. The play tool's device match now prefers an exact or
  shortest name, and its header documents the ffmpeg AudioToolbox route
  that works when AVAudioEngine ignores the device selection (macOS 26.6).
- Enrich Deep Space Observatory with shooting stars, clustered meteor showers,
  passing nebula filaments, and photographic astronaut, radio probe, asteroid
  and rare flying-saucer visitors. Encounters start within seconds and vary
  roughly once a minute, with separate shooting-star and visitor switches.
- Enrich Night Garden with dragonflies, hedgehogs, hopping rabbits and a slow
  snail, drifting petals/seeds, and fireflies that gather and disperse in
  luminous swirls and an occasional glowing heart. New effects retain the independent scene/signal contrast
  controls, and garden visitors follow the Wildlife switch.
- Add bounded encounter scheduling/migration regression checks and exercise
  the new effect switches in the production Metal scene smoke tools.

### Documentation
- Record publication of 2026.0914_001 from 0d3edde: exact-source CI
  34854104346 passed; tagged release 34854105431 (dry run + signed job)
  succeeded on the first attempt. Public ZIP/DMG checksums, Developer ID
  signatures (UG29A6ZW54), Gatekeeper Notarized Developer ID and stapled
  tickets were independently verified, with identical app contents and the
  empty public tag anchor. Mirror 1e3b97c in HermitSDR-releases; hermitsdr.com
  now links the new 28.2 MB DMG.

## [2026.0913_001] — 2026-09-13

### Fixed
- Give CAL PROFILE a fixed-height scrolling body so the calibration fields
  and Guided measurement fit cannot collapse out of view. Label the footer
  actions Import profile / Export profile to distinguish JSON profiles from
  the measurement assistant's CSV points. Reload measurement points when
  importing a profile or resetting defaults so a later Save cannot restore
  stale points or erase imported evidence.
- Native JS8 now owns a 15-second slot clock and the normal-mode watchdog,
  independently of the FT4 receive selection (#114). Clock changes rebase
  boundary detection, and elapsed-time watchdogs use a monotonic clock.
- Starting CQ or replying cancels an active, pending or completed JS8
  program (#115). Request IDs reject stale synthesis, main-queue key
  requests, grants/refusals and feeder completions after STOP/replacement.
  The FT8 panel's STOP also remains available between JS8 frames.

### Added
- Persisted, opt-in native digital amplifier timing controls in TX Controls
  (#116), including a Mercury Lite preset of 60 seconds maximum TX and
  15 seconds minimum RX. Frame admission reserves the coordinator's entire
  1.5-second maximum drain tail; existing shorter FT8/FT4 watchdogs remain.
  Receive time starts at the coordinator's RF-drop acknowledgement and
  survives STOP, mode/program replacement and preference edits. Frames wait
  for an eligible UTC slot without consuming the program queue. Controls
  apply to native FT8/FT4/JS8 only, not manual PTT or external CAT applications.
- Deterministic fake-clock/port regressions for JS8 handoffs, stale requests,
  clock changes, tail/cooldown accounting, duration refusal and persistence.
  No new RF or spaced-JS8 receiver validation is claimed; see
  `docs/NativeDigitalTX.md` for scope and the pending bench checks.

### Documentation
- Record publication of 2026.0913_001 from 514865c: exact-source CI
  34759277080 and inspected dry run 34759285481 passed; signed release
  34759965892 succeeded. Public ZIP/DMG checksums, Developer ID signatures,
  Gatekeeper and stapled tickets were independently verified, with matching
  app contents and the empty public tag anchor. hermitsdr.com now links the
  new 25.9 MB DMG.
- Record the operator-approved Square/Mercury operate sweep with Input 10W
  OFF: approximate Bird input 2.2/4.5/7.5 W and Mercury FWD output 224/343/450 W
  at 50/75/100% drive. Apply the provisional k=1.3880767 physical-radio profile
  with all three raw points retained. A 75% repeat at 7.100 MHz indicated
  4.6 W in HermitSDR, agreement on the Bird, and 343 W on the Mercury; release
  TUNE after 10.004 s and finish disarmed at 20% drive. This is a coarse
  single-frequency check; native digital timing remains pending.
- Record the first operator-approved SquareSDR 2 / Mercury Lite standby
  carrier check at 7.100 MHz / 1% drive: five-count spoken cue through the Mac
  mini speaker, 2.005-second TUNE command and verified return to disarmed/off.
  App-indicated 0.7 W / 1.00 SWR remains uncalibrated; the operator heard the
  cue and saw no amp forward indication. A separately approved 20% / 10.003 s
  repeat indicated 1.0–1.1 W / 1.00 SWR in the app and returned to disarmed/off;
  the operator reports zero Mercury FWD and movement of its visual input
  indicator. The manual does not establish calibrated input watts in standby;
  no calibration point was saved. After the operator confirmed a Bird meter
  inline with a Coaxial Dynamics 82003 (2–30 MHz, 25 W) element, another 20%
  check released TUNE after 10.004 s and returned to disarmed/off. App watts
  were again 1.0–1.1; the operator reports the Bird near the second tick,
  estimated around 1 W or slightly less. Record this as a coarse observation,
  not a calibration point.
- Record the explicitly approved 100% drive standby check at 7.100 MHz:
  release after 10.004 s, steady app-indicated 4.6 W / 1.00 SWR, then verified
  PTT/TUNE/ARM off and drive restored to 20%. The operator reports approximately
  7 W on a Bird 43, certainly above 5 W, suggesting the legacy app calibration
  under-reports full-drive power. No fit, spectral-purity or amplified-output
  claim.
- Record the 2026.0911_002 publication: exact-source CI 34654002299 and dry run
  34654021214 on bfb848b passed and the dry-run ZIP/DMG were inspected; tag
  v2026.0911_002 → signed run 34654962150 success. Public ZIP/DMG SHA-256
  verified, `codesign --verify --deep --strict` OK (Team UG29A6ZW54), Gatekeeper
  "Notarized Developer ID" and stapled tickets on app and DMG, identical app
  trees, tag on the public anchor. Mirror 7c77f63; hermitsdr.com updated.

## [2026.0911_002] — 2026-09-11

### Added
- **Native JS8 transmit** (`TX/JS8Modulator.swift`): a clean-room port of
  JS8Call's transmit path — `Varicode::buildMessageFrames` (heartbeat,
  compound, compound-directed, directed and huffman data frames; JS8Call's
  JSC compressed data frames and fast-mode data frames are not ported, the
  huffman flavour is always decodable), `genjs8` (12-character 72-bit frame +
  3-bit transmission type, Boost augmented CRC-12 poly 0xC06 `^ 42`, LDPC
  (174,87) generator + column order, original Costas array in all three
  sync positions, 79 channel symbols) and the JS8-normal waveform, which is
  FT8's (6.25 baud, 6.25 Hz spacing, 12.64 s in a 15 s slot, GFSK BT = 2).
  Verified against a running **JS8Call-improved 3.0.3**: a six-frame
  `@MAGNET FLASH EMERGENCY TEST FROM HERMITSDR GRID FN42` transmission
  rendered to a WAV by the encoder and played into BlackHole decoded every
  frame at +35 dB / DT 0.1 / 1000 Hz with the exact frame strings
  (`C3Ktb734OiD0 KnAJIbbiW+N8 YSpeDbS0BBul WtPJKa7wqS1M kRJi2A3dQJT+
  lKI+++++++++`), and DIRECTED.TXT carried the reassembled message
  `WU1T: @MAGNET FLASH EMERGENCY TEST FROM HERMITSDR GRID FN42`.
- **Frame programs on the FT8/FT4 TX controller** (`FT8TXProgram`,
  `startProgram` / `stopProgram`, `FT8TXAction.requestCoordinatorKeyProgram`,
  `FT8TXStatus.program*`): pre-encoded frames go out one per consecutive
  slot boundary, each behind the same ENABLE TX + ARM gate, TX coordinator
  handshake, Digital profile override, feed pacing and watchdog as a native
  FT8 frame. A closed gate, a coordinator refusal, a watchdog trip or an
  external unkey stops the program (unattended automation never waits behind
  an interlock); STOP releases an on-air frame exactly once. Programs, QSOs
  and beacons are mutually exclusive.
- **MAGNET HF Emergency → Native JS8 row**: ENABLE TX (the FT8 panel's
  consent switch, never persisted), the exact frame plan (kinds, slots,
  seconds, offset) and **SEND NATIVE JS8**, enabled only when connected,
  ARMED, USB, ENABLE TX on and a message is composed; live frame progress
  and STOP while a program runs. `RadioState.startJS8Program` /
  `stopJS8Program` are the only new facade entry points. The JS8Call-app
  hand-off, CW auto-key and voice script remain as alternatives. The message
  text is now folded onto JS8's huffman alphabet (commas and colons become
  spaces) and the airtime is the real frame count × 15 s.

### Verification
- `JS8ModulatorTests` (8 + opt-in fixture writer): 72-bit packing round
  trip, callsign/grid/base-call arithmetic, callsign classification (group
  calls are compound), the `@MAGNET` compound → compound-directed → data
  frame sequence with bit-level field checks, a standard directed SNR
  frame, plain-text identification, heartbeat, huffman padding, CRC-12 and
  LDPC shapes. `FT8TXControllerTests` +5: one frame per consecutive slot
  and finish, closed gate / refusal stop, STOP / watchdog / external-unkey
  exit paths with exactly one release, mutual exclusion with QSO and
  beacon, and the real JS8 encoder driving the program end to end.
  Targeted suites 129 tests / 0 failures; unsigned Debug build; the window
  opened in the Dev app. **No RF**: the live check used the encoder's WAV
  into a BlackHole-fed JS8Call, not the radio; the first keyed native JS8
  frame into a dummy load is a separately approved step. The scratch
  JS8Call was granted microphone access for the check (System Settings →
  Privacy → Microphone → JS8Call) and left `~/Library/Preferences/JS8Call.ini`.

### Documentation
- Record the 2026.0911_001 publication: exact-source CI 34650143605 and dry run
  34650181608 on 5286d64 passed and the dry-run ZIP/DMG were inspected; tag
  v2026.0911_001 → signed run 34651180906 success. Public ZIP/DMG SHA-256
  verified, `codesign --verify --deep --strict` OK (Team UG29A6ZW54), Gatekeeper
  "Notarized Developer ID" and stapled tickets on app and DMG, identical app
  trees, tag on the public anchor. Mirror 758d278; hermitsdr.com updated.

## [2026.0911_001] — 2026-09-11

### Added
- **MAGNET HF Emergency Broadcast** (Transmit → MAGNET HF Emergency…, ⌘⌥⇧E;
  window `magnet-hf-emergency`, core feature, always visible). A distress
  instrument for the MAGNET HF Mutual Assistance Groups Network
  (magnethf.com): a live "NOW ON MAGNET HF" panel says whether a regional
  Contestia 4/250 net is on the air (with its end countdown) or only the
  round-the-clock JS8Call watch is available, shows the next net in UTC and
  local time, and lists the published channels — JS8Call watch 7.115 MHz and
  14.115 MHz USB, Contestia nets 7.115 MHz USB at a 900 Hz offset — each with
  a receive-only **Tune** button and an ON CHANNEL badge. The net schedule
  (MR01–03 Wed 9 PM ET, MR04 Thu 9 PM ET, MR05/07 Mon 8 PM CT, MR06 Tue
  8 PM CT, MR08–10 Thu 8 PM MT, DocDrop Sat 7:30 PM CT) is kept in each net's
  own time zone so it reproduces the site's Z hints in daylight time and
  stays on the local evening in standard time. Regions follow the AFMARS/FEMA
  map; a state code fills the region and the `@MAGNET` / `@MRxx` / `@MRxxST`
  JS8Call groups.
- Sender identity is configurable (callsign, grid, state, region; blank
  callsign/grid fall back to the station identity from Settings) and
  persisted as `magnetHF.v1`. The message takes a MAGNET precedence (FLASH /
  IMMEDIATE / PRIORITY / ROUTINE), free text and an optional notify contact,
  and previews three on-air shapes with Copy: a JS8Call directed text to
  `@MAGNET` (upper-case ASCII, character count, airtime estimate), a spoken
  MAYDAY / PAN PAN script with ICAO phonetics, and a keyer-ready CW string
  (SOS / XXX / QRRR / CQ MAGNET prefixes).
- **Native JS8Call bridge** (`Integration/MAGNET/JS8CallBridge.swift`):
  HermitSDR has no JS8 modulator, so the window drives a running JS8Call over
  its local JSON/UDP API (Settings → Reporting → API, default port 2242):
  Probe (`STATION.GET_STATUS` / `STATION.GET_CALLSIGN`, reachability with a
  2 s timeout, PING/`STATION.STATUS` parsing), Point JS8Call at a watch
  channel (`RIG.SET_FREQ` at the operator's offset), Stage (`TX.SET_TEXT`)
  and SEND (`TX.SEND_MESSAGE`). JS8Call keys its rig itself — normally
  HermitSDR's hamlib NET rigctl server with audio on a virtual device, the
  WSJT-X arrangement — so PTT still passes ARM, the coordinator and every
  interlock.
- **CW auto-key** through `RadioState.magnetKeyCW`, the same gated engine
  path as CAT `send_morse` (CW mode + ARM + coordinator grant; refusals are
  reported in the window and the TX policy notice, never retried; Stop CW
  lets the keyer finish its envelope). TX chain, coordinator and keyer code
  are untouched.
- `docs/MAGNETHF.md` (research summary, window guide, ownership); Menus.md
  Transmit row; capability table Extras.

### Verification
- `MAGNETHFTests`: region map covers 58 codes once and matches the site's
  `MR08CO` example; channel constants; every published UTC hint reproduced
  for a September reference date and the MR01–03 net moving to Thu 0200Z in
  December; active/next availability and countdowns; station validation,
  region auto-fill, groups and JSON round-trip; JS8Call/voice/CW message
  shapes including sanitising, blank text and non-ASCII input; JS8Call API
  byte-exact encoding and reply decoding. No radio, no sockets, no RF:
  JS8Call is not installed on the build Mac, so the bridge was exercised only
  through its codec fixtures and the socket path is unverified against a
  live JS8Call.

### Documentation
- Record the 2026.0909_001 publication: exact-source CI 34410058634 (incl. the
  new Media Deck tap smoke step) and dry run 34410065725 on b09e287 passed and
  the dry-run ZIP/DMG were inspected; tag v2026.0909_001 → signed run
  34411308463 attempt 2 success (attempt 1 wedged 25 min in the DMG notarytool
  pre-submission phase — ZIP Accepted, DMG never in Apple's history — killed
  and rerun with fresh bytes). Public ZIP/DMG SHA-256 verified,
  `codesign --verify --deep --strict` OK (Team UG29A6ZW54), Gatekeeper
  "Notarized Developer ID" and stapled tickets on app and DMG, identical app
  trees; tag pinned to the empty anchor; GitHub latest, the public
  guide/CHANGELOG mirror (1bb8731) and hermitsdr.com updated to 001. No
  runtime change.
- Record the 2026.0908_005 publication: exact-source CI 34275623102 and dry
  run 34275622296 on ce56443 passed and the dry-run ZIP/DMG were inspected;
  tag v2026.0908_005 → signed run 34276969279 success; public ZIP/DMG SHA-256
  verified, `codesign --verify --deep --strict` OK (Team UG29A6ZW54), Gatekeeper
  "Notarized Developer ID" and stapled tickets on app and DMG, identical app
  trees; tag pinned to the empty anchor; GitHub latest, the public
  guide/CHANGELOG mirror (7cffcc5) and hermitsdr.com updated to 005. No
  runtime change.

## [2026.0909_001] — 2026-09-09

### Fixed
- Media Deck crash (#113): playing a pad on 2026.0908_003 aborted the app with
  `EXC_BREAKPOINT` on AVFAudio's `RealtimeMessenger.mServiceQueue`
  (`closure #1 in MediaClipSession.installLevelTap()` →
  `_swift_task_checkIsolatedSwift` → `dispatch_assert_queue_fail`).
  `MediaClipSession` is `@MainActor`; its two `installTap` closures were plain
  closures written inside main-actor methods, so Swift 6 inferred them
  main-actor-isolated and verified that at entry — on a queue that is never
  the main actor. Both closures (level-meter tap and stream tap) are now
  `@Sendable`; they capture only the already-Sendable, lock-protected
  `MediaDeckLevelMeter` / `MediaDeckStreamTapProcessor`, so no DSP, ownership,
  routing or audio behaviour changed. The crab-voice dictation tap in
  `CrabEars.beginListening()` had the identical shape and is fixed the same
  way. `TXLatencyAudioLoopbackSession` already built its tap block outside the
  actor for exactly this reason; the other tap owners (`AudioOutput`,
  `MicInput`) are not actor-isolated and were unaffected.

### Verification
- New `tools/media-deck-tap-smoke.sh` (CI step): splices the production meter,
  stream-tap processor and both `install*Tap` methods verbatim into an offline
  `AVAudioEngine` fixture (AVFAudio still delivers tap buffers on its messenger
  queue in manual rendering). Level tap observes the 0.5 peak tone; the stream
  path observes it and delivers 20 sink blocks; the pre-fix closure shape is
  run as a control and must die with `SIGTRAP`, so a pass proves the fixture
  can see the crash. The script also fails if either production tap closure
  loses `@Sendable`.
- Full suite 1,376 tests, two intentional skips, zero failures (314 s);
  unsigned Debug and Release builds clean; repository audit passed;
  concurrency inventory unchanged (no new locks, queues or unsafe pointers).
  Not exercised by hand in the running app: the fixture compiles the exact
  production closures, and the first real pad play on this build is the live
  confirmation. No radio involved.

## [2026.0908_005] — 2026-09-08

### Added
- Audio Unit hosting (#79): Station ▸ Audio & Streaming ▸ **Audio Units**
  hosts installed macOS effect Audio Units (aufx/aumf) as independent RX and
  TX insert chains. Units are instantiated out-of-process where the component
  allows it (AUv3 and Apple's remote-hosted v2 effects); in-process-only units
  are flagged. Each chain is rendered manually (`AUAudioUnit.renderBlock`,
  48 kHz mono, stereo fallback) from the chain's own block callback through
  one immutable snapshot per block — no scanning, disk I/O, main-thread wait,
  lock shared with the control plane or allocation growth on the audio thread.
  RX inserts sit after the native noise reducers and before the tone/AGC
  stages (×4 resampled around the plugins); TX inserts run through the #78
  stage crossfade after FX and before the A/B trim and limiter, so the Digital
  profile hard-bypasses them and the limiter and band cleanup still guard the
  wire. **Master bypass defaults on** per chain until the operator auditions
  it (the unkeyed Monitor mic-check path carries the TX inserts). Supervision:
  a render error, or two consecutive blocks over 80 % of the block period,
  snaps the insert to bypass, keeps the chain flowing dry, and quarantines the
  unit; a live-chain marker left behind by a crash quarantines what was
  engaged. Per-insert latency/tail/format and total added latency are shown
  (displayed, not compensated). Editors open in managed windows via
  `requestViewController`, with a generic parameter-slider fallback. Chains,
  favorites, quarantine and plugin state persist in `audioUnits.v1` (all keys
  optional, restore-safe). The host holds no coordinator, PTT, ARM or
  connection reference. VST3 is not hosted; docs/AudioUnits.md records why and
  the in-process risk of v2 units. Feature catalog count 54; TX Audio Chain
  map shows the AUDIO UNITS block with its BYP latch.

### Verification
- 18 `AudioUnitHostingTests` (documents, ordering, quarantine policy, bypass
  bit-identity, persistence/version tolerance, Digital-profile bypass, unkeyed
  monitor path) plus a hosting fixture on Apple's built-in effects: AULowpass
  negotiated 48 kHz mono out-of-process, AUNewTimePitch reports 85.3 ms
  latency, master and per-insert bypass bit-identical with zero render work,
  0 bytes heap growth over 2,000 steady-state blocks, peak render 56.6 µs
  (out-of-process) / 27.4 µs (in-process) per 10 ms block, injected render
  error trips to dry pass-through with one fault and a quarantine entry, two
  consecutive 9 ms overruns trip `.renderTimeout`. Full suite 1,376 tests.
- Not yet exercised live in the running app beyond opening the window; no
  radio involved. A hung *in-process* plugin can still stall the thread it
  renders on (documented); out-of-process units cannot.

## [2026.0908_004] — 2026-09-08

### Added
- PureSignal memory-term corrector (#51): PA Linearity gains a LUT / Memory
  candidate picker. "Memory" fits `PureSignalMemoryPredistorter` — the
  memoryless 65-node LUT composed with a gain-type memory polynomial (nine
  complex coefficients: constant gain, two envelope-slope terms at 192 kHz, and
  deviation terms from three one-pole envelope states with τ = 60/250/1000 µs)
  by ridge least squares on the steady bank's aligned pairs, which
  `PureSignalAnalysis` now retains for steady windows only. The candidate
  inherits every LUT safety rule (wire-domain mapping, attenuation-only target,
  gain 0.75…1.35, phase ±20°, 0.98 wire clamp, correlation ≥0.90) and adds its
  own refusals (ill-conditioned fit, >2 % clamped samples, raised peak,
  <1 dB predicted gain). The P2 packet path carries a fixed SIMD envelope
  history reset at key-down and on install; the LUT ignores it. Default stays
  the memoryless LUT; nothing is persisted; the trial toggle, ≥1 dB gate and
  auto-unkey/hard-bypass are unchanged and verdicts carry a `memory` tag.

### Verification
- 12 new `PureSignalMemoryPredistorterTests` (coefficient recovery, constant
  envelope refused as ill-conditioned, refusals, history continuity/reset,
  clamps, verdict tag) and loopback fixtures with a first-order thermal PA
  model: memoryless PA 31.9 → LUT 68.6 → memory 71.4 dBc; memory PA 29.1 →
  LUT 39.1 (plateau) → memory 52.1 dBc. Release fit cost 1.1 ms per bank.
- Live on the ANAN ANT1 load (14.074 USB, FB atten 0 dB, authorized ≤50 %):
  30 % **ACCEPTED · memory · 32.3 → 53.8 dBc (+21.5 dB)** against the LUT's
  52.3 dBc at the same drive; 50 % **REJECTED · memory · steady banks never
  agreed** (52.6 → 58.4 dBc drifting upward over 8 s) — the no-agreement
  fail-safe unkeyed and restored hard bypass, its first live exercise. The
  fit's on-bank residual (−63 dB) did not transfer to the PA; every corrected
  trial today, LUT or memory, bottomed at an SFDR of 51.5–53.3 dBc, which
  points at a floor in the feedback measurement path rather than at PA memory.
  Bench: docs/ANANBench-2026-09-08-Claude.md.

### Documentation
- Bench (#11, #12, #39): receive-only ANAN checks at 768/1536 kHz with SUB
  (clean, 13.7 k pkt/s at 1536 k, no steady-state sequence errors), the RF time
  machine cap (90 s / 45 s), and antenna per-band memory (verified across
  27 MHz ↔ 20 m ↔ 10 m; TX jack never moved); #12's two-antenna null test is
  blocked because the second ADC is fed from RX2 IN, not ANT2. #39 item 1
  completed with a file-source 40 % pulse into the ANT1 load: PWR √-scale and
  SWR ladders live beside the flat-topped phosphor envelope and lamps. Evidence
  in docs/bench/2026-09-08/, notes in docs/ANANBench-2026-09-08-Claude.md.
- Bench: PureSignal DPD drive sweep on the ANAN-7000DLE MkII into the ANT1
  1500 W load at 14.074 USB, owner-authorized to 50 %. Bounded two-tone
  baseline + Trial LUT pulses at 20/30/40/50 % all **ACCEPTED**: 32.3 → 52.7,
  32.2 → 52.3, 32.6 → 53.3 and 33.1 → 54.6 dBc (+20.3…+21.6 dB); corr 1.000,
  two agreeing steady banks, no clamp/fail-safe/SWR-guard trip, SAFE after every
  pulse. Baseline IMD3 is nearly flat 10–50 %, and the ~53 dBc post-correction
  residual is flat across drive (memory effects the memoryless LUT cannot
  reach). docs/ANANBench-2026-09-08-Claude.md, docs/bench/2026-09-08/. No
  runtime change; correction stays session-only and hard-bypassed by default.
- Record the 2026.0908_003 publication: exact-source CI on ed846e7, dry run
  34230926322 inspected, tagged signed run 34231338485; public ZIP/DMG
  checksums, Developer ID signature, Gatekeeper and stapled tickets verified
  independently; GitHub latest, the public guide/CHANGELOG mirror and
  hermitsdr.com updated to 003. No runtime change.

## [2026.0908_003] — 2026-09-08

### Added
- FT8 free-text beacon (owner request): the FT8 panel's BEACON row takes up
  to 13 characters from the FT8 free-text set (`A–Z 0–9 space + - . / ?`,
  uppercased live, invalid characters named), an interval in seconds (15–3600,
  default 30) and a repeat limit (default 5; 0 = until stopped). Frames go on
  the first 15 s UTC slot boundary at or after the previous frame's slot start
  plus the interval (30 = every other slot). The beacon rides the native FT8 TX
  path unchanged — ARM, ENABLE TX, USB and the TXCoordinator handshake are
  re-checked at every boundary — and, being unattended, stops itself on any
  refusal, encode failure, watchdog trip or external unkey with the reason in
  the status line. Starting a beacon aborts a QSO; CQ/Reply stop the beacon;
  disarm, ENABLE TX off, mode/protocol change, disconnect and replay stop it.
  Text, interval and limit persist (`ft8BeaconText`, `ft8BeaconInterval`,
  `ft8BeaconLimit`); a running beacon is never persisted. Beacon frames force
  free-text packing: standard-first packing turned "HELLO DE WU1T" into a
  hashed-callsign message. Operators remain responsible for identification and
  band-plan compliance; nothing here automates on-air use.

### Verification
- 21 `FT8BeaconTests`: validation, scheduler intervals 15/30/45/odd, limit 5
  and unlimited, stop/restart, key request only when enabled and armed, one
  release per frame against the real coordinator, refusal/encode/watchdog/
  external-unkey stop rules, abort and CQ exclusion, protocol switch, free-text
  round trips through the production decoder (including punctuation), forced
  free-text packing, and persistence of exactly the three keys. Full suite
  1,346 tests, two intentional skips, zero failures; Debug build clean.
- ANAN ANT1 → 1500 W dummy load, 14.074 USB, 3 % drive: a two-frame 30 s
  beacon of `TEST DE WU1T` keyed on the 12:56:45 UTC boundary, again exactly
  30 s later on 12:57:15, and not again (limit reached; CAT PTT sampled every
  9 s), the row returned to Start, ENABLE TX was cleared and the radio was
  disarmed. Off-air decode of the free-text frame is by the production decoder
  in tests; no external receiver confirmed it.

## [2026.0906_001] — 2026-09-06

### Fixed
- RTMP reconnects reset handshake, chunk, acknowledgement and send-budget state.
  Command replies are matched to their transactions; malformed or fractional
  stream IDs fail cleanly. Stopping or replacing a session invalidates queued
  callbacks, and terminal failure supersedes an undelivered ready notification.
- RTMP compressed messages inherit timestamp deltas correctly, Abort discards
  partial messages, and malformed chunk sizes, missing context, incomplete AMF
  objects and excessive nesting/buffering are rejected within explicit limits.
  A shared 4,096-value AMF budget bounds decoded allocation as well as wire bytes.
- YouTube capture now disposes a stream even when Stop races enumeration or
  asynchronous startup. Capture ownership and callback generations reject old
  screen/video events and late failures after a replacement session starts.
  Encoded frame values cross queues without sharing CMSampleBuffer objects.
- AAC callback replacement is synchronized with encoding. Converter output is
  accepted when it returns a packet without pulling fresh input. Audio/video
  clocks reject non-finite times and wrap 32-bit RTMP timestamps for long streams.
- The arcade overlay subscribes only to its events through a narrow presentation
  model; sampled meter/display readings and unrelated state changes add no
  publications. Its existing animation schedule and calibration are preserved.
- Closing or reopening Connect rejects queued Bonjour results from a cancelled
  browser, preventing stale remote destinations from replacing the current list.

### Verification
- Add loopback TCP reconnect/cancellation fixtures, malformed RTMP/AMF cases,
  synthetic capture lifecycle tests, AAC continuity/concurrency tests and a
  compiled arcade presentation isolation harness. A production Bonjour-browser
  harness verifies close/reopen, stale delivery and weak ownership. CI runs the harnesses and
  the extended sanitizer workflow covers these integration boundaries.

### Documentation
- Record the completed 2026.0905_001 bug-sweep publication, exact-source CI,
  independent public signature/notarization/checksum verification and website
  synchronization. Refresh website capability prose and the public download
  guide; synchronize the public changelog. No runtime changes after the release.

## [2026.0905_001] — 2026-09-05

### Fixed
- IQ replay now emits exactly one 20 ms block per tick across every loop seam,
  preserving all tail samples and the declared sample rate even for recordings
  shorter than a tick. Tiny loops use a bounded memory cache. Concurrent
  start/stop/seek operations cannot close the file under a queued seek or publish
  an incompletely configured timer; empty recordings and unsupported or extreme
  header metadata are rejected before DSP/display use.
- In-app updating no longer opens a second staged app when quitting stalls or a
  copy fails. Both installation moves are checked, failed replacement restores the
  old app, and failed rollback retains the recoverable original. The updater
  requires the exact versioned ZIP, HTTPS URLs, complete signed bundle identity
  and matching version; it rechecks transmitter state after downloading and
  refuses overlapping installs.
- ADIF export maps native NFM to FM and DSB/SAM to AM. Padded imported parent modes
  and submodes retain their canonical identity through export, duplicate matching
  and LoTW matching instead of losing the submode.
- Worked World reconnects live feeds after reopening and recovers when reopened
  during a cancelled computation. Its periodic age refresh now has a stable
  view-lifetime task, so frequent spot updates cannot keep restarting its timer.
- Build-date parsing rejects impossible calendar dates; extreme stored clock
  readings produce the existing receive-only recovery state without integer traps.
- Website publication stages a complete page beside the live index before a
  same-filesystem rename, so requests cannot read a partially copied release card.

### Verification and documentation
- Regression fixtures cover replay timing, malformed inputs, concurrent lifecycle,
  ADIF mode identity, update metadata and real installer success/failure/rollback
  paths against disposable files. A production WorkedWorldModel harness covers
  feed updates, close/reopen and cancellation recovery and runs in CI.
- Extend sanitizer coverage to replay regressions and image-decoder concurrency.
  Refresh versioning/roadmap documentation and native FT8 hardware-status prose
  from the retained dummy-load evidence. See `docs/BugSweep-2026-09-05.md` for
  the completed validation record and remaining hardware-only checks.

### Documentation
- Record the completed 2026.0904_002 publication and Claude handoff: source CI,
  package inspection, independent public signature/notarization/checksum checks,
  website synchronization and remaining operator-assisted validation. The public
  download guide now reflects current features, menus and provider options.

## [2026.0904_002] — 2026-09-04

### Added
- Release documentation and public download guide updated for the feature catalog,
  logbook/awards/world tools and dynamic-underlay visibility controls.
- **Features catalog** (Zeus parity #93), under Station → Features (⌘⇧F) and
  Settings: search 51 bundled tools and surfaces, inspect hardware requirements,
  dependencies and privacy/RF implications, and show or hide entry points.
  Dependency choices persist; reset restores visibility without enabling services,
  AI, decoders or TX. Essential controls remain available and hidden tools retain
  saved data and existing in-window state.
- Aquarium, Night Garden, Deep Space and marquee settings have shared windows
  reachable from the palette, View menu and feature catalog. Visibility follows
  the same preference at each entry point, with no meter-rate menu invalidation.
- Catalog/window consistency, dependency, migration, required-control, search and
  hardware-status regression coverage. See docs/Features.md for operation.
- **Worked World & DX Radar** (Zeus parity #82): an interactive Metal-backed
  globe, 2D fallback, UTC day/night lighting and gray line, great-circle paths,
  beam heading/distance, logged/confirmed/spotted/decoded layers, and band/mode/date
  filters. Local radar prioritizes new contacts using the full log; unknown or
  ambiguous locations remain explicit. Coastlines are bundled public-domain data.
- **Logbook workspace** (Zeus parity #81): streaming ADIF import with validation,
  duplicate preview/policy, preserved unknown/typed fields, standard-field editing,
  bulk changes/deletion, saved filters, sortable paged tables and scoped exports.
  Atomic background persistence retains the legacy JSON format, creates migration
  and per-operation backups, supports recovery, and flushes safely at shutdown.
- **Worked and confirmed awards** (Zeus parity #83): filtered-log DXCC, WAS and
  2/4/6-character grid coverage, needed targets, band/mode matrices, QSO drill-downs,
  local CSV summaries, explicit unknowns and versioned entity/country data.
  Portable calls and state ambiguity are handled conservatively; six-character
  missing grids are generated in bounded pages.
- Large-log benchmark and regression fixtures for ADIF preservation, malformed
  imports, duplicate policy, atomic recovery, LoTW identity and award edge cases.
- Independent **Signals over scenery** (0–100% foreground visibility) and
  **Underlay brightness** (0–100%) controls for Deep Space and Night Garden.
  Dimming affects the entire scene, including particles, without dimming the
  signal overlay. Existing four presets, six signal colors and signal brightness
  remain available together in a Waterfall visibility section.
- **High contrast** shortcut selects bright amber signals over dimmed scenery.
  Settings remain independent per scene and preserve older saved appearances.
  Scrollable settings keep the title and action buttons reachable.
- Regression coverage for migration, bounds, persistence, preset overrides and
  independent controls; Metal smoke exercises full foreground opacity and dimming.

### Fixed
- Duplicate detection retains the full recorded ADIF parent-mode/submode pair,
  including distinctions between broad quick logs and more specific imports.
- LoTW confirmations now require a positive QSL and the contact's UTC second,
  call, band, mode/submode and station identity. Fractional quick-log timestamps
  match their exported whole second. Contact location details are retained only
  when matching reports agree; malformed responses do not partially apply.
- Cluster/radar receiver tuning honors explicit FM, NFM and DSB mode tokens.
- Quick-log entry points preserve station identity; FT8/FT4 logs retain exchanged
  grids/reports. Imported frequency-only contacts resolve all ADIF band ranges.

### Validation
- Feature-catalog source CI passes the full suite, unsigned Debug/Release builds
  and generated-file checks. Zeus #93 is closed, the #94 tracker is updated,
  and the implementation/native-validation handoff is recorded in CLAUDE.md.
- Native feature-catalog checks cover search, hardware messages, dependency
  reveal, hidden menu/palette entries, recovery without starting decoders,
  preserved window state, restart persistence and reset. Ten checked scene,
  decoder and service settings remain unchanged after reset. The palette menu
  stays stable across a 4.5-second accessibility check during Demo rendering.
- Full regression suite: 1,090 tests, two intentional skips, zero failures. Unsigned
  Debug/Release builds, documentation checks, repository audit and the
  11-second performance smoke (30-second limit) pass.
- A synthetic 100,000-contact log passes import/export, duplicate handling,
  adding/editing, multi-contact bulk changes/deletion, invalid-input rejection,
  saved filters, pagination, backup restoration and awards drill-downs in
  isolated muted Demo. Optimized import/export take about 1.1/2.3 seconds;
  awards/world snapshots take about 0.26/0.28 seconds and LoTW matching 0.15 seconds.
- Worked World passes deterministic geometry tests, native globe rotation,
  Home/selection navigation, 2D/layer/filter checks, and a 2,500-marker, 90-frame
  Metal API validation smoke (0.09/0.66 ms median/p95 GPU time).
- Deep Space and Night Garden pass 240-frame Metal API validation and native
  settings checks for sliders, High contrast, colors, presets, Reset, scrolling
  and independent preferences. No RF transmission or live LoTW requests were made.

## [2026.0904_001] — 2026-09-04

### Added
- **Deep Space Observatory** in Dynamic Underlays: slowly curling violet/teal
  nebulae, layered stars, a rotating gas giant, translucent planetary rings,
  an orbiting moon with transits/shadows, drifting dust, and rare comets.
  Independent settings include star density, motion, all signal colors/levels,
  brightness, and individual scene effects. Planet/ring/moon occlusion and
  surface motion are rendered directly on the GPU.
- **Night Garden** under the palette icon: a lush moonlit rainforest with GPU
  animated ferns and orchid vines, glowing fungi, drifting mist, moonbeams,
  fireflies with trails, rain, reflective stream ripples, frogs, moths and a
  rare distant owl. Includes independent scene settings, four signal levels,
  six overlay colors and adjustable brightness. Aquarium preferences remain
  separate, and the marquee and receiver controls remain available.
- Focused configuration, persistence, mesh-budget and rare-visitor tests plus
  a native Metal validation smoke with deterministic rare-event sampling.

### Changed
- Group Aquarium, Night Garden, Deep Space, and their settings in the palette icon's
  **Dynamic Underlays** submenu. Ordinary and animated color palettes remain
  in the main palette list; active selections retain native checkmarks.

### Validation
- Full regression suite: 1,042 tests, two intentional skips, zero failures.
  Unsigned Debug/Release builds, all 44 documentation checks, repository audit,
  and the 9-second performance smoke (30-second limit) pass.
- Native 240-frame Metal API validation covers Deep Space, Night Garden and
  the shared Aquarium signal passes. At 1800×720 with 4× MSAA, Deep Space
  with 1,600 stars measured 0.38 ms median / 0.47 ms p95 GPU time; Night Garden
  with 160 fireflies measured 0.61 ms / 0.90 ms on the development Mac.
- Muted Demo checks cover the Dynamic Underlays submenu, scene switching,
  settings launchers, color/brightness controls, Reset and saved preferences.
  Planet visibility preserves ring/moon choices. SKIM stays off after startup
  with an old enabled preference and after quitting while enabled.
- Night Garden and Deep Space default to Balanced/Ice blue to preserve their
  scenery under strong signals; Broadcast and Intense remain available.
  No RF was transmitted.

### Fixed
- **SKIM starts off every launch**, including when an older settings file
  saved it enabled. Enabling it remains available for the current session.

## [2026.0903_006] — 2026-09-03

### Added
- **More visible aquarium signals** — add Intense above Broadcast, a 50–300%
  signal-brightness control, and Sea glass, Ice blue, Amber, Violet, White,
  and Thermal signal colors under the palette icon's Aquarium Settings.
  Color changes affect the signal overlay while retaining the reef's colors.
- A photographic orange sea star creeps very slowly across the sand, and a
  large silver-blue trevally occasionally passes through the distant water.
  Both have independent toggles. Visits last 50 seconds, start after eight
  minutes, and recur roughly every ten minutes; Activity cannot speed up the
  visit schedule or sea-star crawl.

### Changed
- Fish now occasionally reverse within the tank as well as at its ends,
  slowing into a smooth edge-on turn with their orientation following actual
  travel. Shallow vertical drift and restrained tail motion remain.
- Existing saved intensity, fish counts, and effects survive the settings
  upgrade. New/reset settings select Intense; previous saved levels stay selected.

### Tests
- Cover color/brightness persistence, legacy settings, bounded signal controls,
  and rare-visit timing/directions/hourly wrap. The Metal smoke exercises four
  intensities, six colors, new wildlife toggles, and selectable scene times
  for rendering rare visits without waiting eight minutes.

### Validation
- Final full suite: 1,030 tests, two intentional skips, zero failures; unsigned
  Debug/Release builds, 44 documentation checks, repository audit, 8-second
  performance smoke, and Metal API validation pass. The 240-frame smoke
  covers new controls and a rare visitor at a deterministic scene time;
  1800×720, 4× MSAA, 64 fish plus the visitor measured 0.69 ms median / 0.89 ms
  p95 GPU time on the development Mac.
- Muted Debug Demo checks cover color switching, brightness adjustment,
  wildlife toggles, Reset, entry, persistence after relaunch, and picker layout.
  Extra HDR gain is confined to the water pass at default brightness so strong
  signals do not clip foreground wildlife to white. No RF was transmitted.

## [2026.0903_005] — 2026-09-03

### Changed
- **Broadcast aquarium signals** — add selectable Subtle, Balanced, and
  Broadcast signal treatments. The chosen preview C becomes the Broadcast
  default: brighter cyan-to-mint signals reach 100% opacity inside the water
  and a fainter 36% over fish, plants, coral, and crabs. Weaker signals fade
  progressively and the noise floor stays transparent, making band history
  easier to read in normal use and livestreams. Existing `_004`
  aquarium preferences migrate to Broadcast without losing scene choices.

### Tests
- Cover all three compositing levels and legacy aquarium preference migration;
  exercise the foreground overlay in the Metal validation smoke.

### Validation
- Debug app build and the 240-frame Metal API validation smoke pass. The
  built renderer's Broadcast PNG matches approved preview C pixel for pixel
  using identical synthetic history and fish positions. All three levels,
  28/64/0 fish, and effect toggles pass; the 64-fish composite measured
  0.60 ms median / 0.70 ms p95 at 1800×720 with 4× MSAA on the development Mac.
- Full regression suite: 1,028 tests, two intentional skips, zero failures
  (293 seconds). The preceding overlay revision also passed an isolated Demo
  Mode UI check; the stronger C treatment was verified offscreen.
- Release gates: unsigned Debug/Release builds, 44 version/documentation
  checks, repository audit, and a 9-second performance smoke all pass.

## [2026.0903_004] — 2026-09-03

### Added
- **Aquarium palette and living reef** — select Aquarium under the main
  palette icon to pair sea-glass waterfall colors with photographic reef
  artwork, eight fish species, flexing fins and tails, swaying plants/coral,
  crawling crabs, bubble streams, drifting particles, sunbeams, and moving
  caustics. Metal animates bounded, instanced meshes in the existing HDR scene;
  PNG captures and YouTube window capture include the reef. Aquarium Settings
  controls fish population, activity, waterfall visibility, and individual FX.
  Other palettes restore ordinary effects; reef GPU resources are released.
- **Waterfall scrolling marquee** — the main palette icon now opens saved
  message, installed font family, size, bold, color, speed, repeat pause, and
  vertical-position controls. Show now starts a fresh pass. Text scrolls fully
  offscreen before the next pause and appears in YouTube Live window capture.
  Off by default; animation does not intercept waterfall tuning or publish
  through the radio/Scene menu graph.
- Regression coverage for complete passes, long messages, repeat timing,
  disabled/blank content, invalid settings, persistence, and replay timing.

### Changed
- **Calmer aquarium fish** — default fish now make fluid 100–200 second
  circuits instead of racing around the tank. Whole-fish vertical travel is
  reduced by roughly fourfold; slower, tail-weighted deformation and gentler
  pitch keep bodies stable while fins and tails remain alive.

### Validation
- Full suite: 1,026 tests, two intentional skips, zero failures; unsigned Debug
  and Release builds, repository audit, and the 9-second performance smoke
  pass. Demo Mode checks cover settings, moving/repeating text, persistence
  after relaunch, aquarium palette re-entry, PNG capture, and Station
  child-window selection during animation. A timed visual pass covers the
  revised fish speed, shallow vertical drift, and tail-weighted deformation.
- Aquarium Metal smoke: 240 frames with 28/64/0 fish, effect toggles, and
  population changes; no API validation errors. At 1800×720 with 4× MSAA and
  64 fish, the revised aquarium pass measured 0.31 ms median / 0.40 ms p95 on the
  development Mac (not the whole SDR frame).

### Documentation
- Catalog the major ZeusSDR feature gaps in GitHub issue #94 and group the
  resulting implementation tracks under one milestone with area labels.

## [2026.0903_003] — 2026-09-03

### Fixed
- **Disappearing submenus during reception (#74)** — keep the application scene
  independent of frequent meter and decoder updates, so Station and other
  nested menus remain open and their items can be selected. Menu checkmarks
  and availability still follow operator settings through the focused menu
  model, whose changes also refresh the application scene so labels stay current.
  Preserve deferred radio initialization after settings migration.

### Tests
- Guard the application ownership boundary against observing the broad radio
  publisher and reintroducing menu rebuilds during reception. Full regression
  suite: 1,016 tests, two intentional skips, zero failures; Debug/Release builds,
  native child-window selection in Demo Mode, and release gates pass.

### Documentation
- Record the Codex-to-Claude handoff: published versus installed version,
  completed validation, bench findings, remaining issue scope, and release
  synchronization notes; update the record after Damon installed `_002` and
  resumed Codex to report the submenu regression.

## [2026.0903_002] — 2026-09-03

### Fixed
- **SSTV and weather-fax callback locking (#61)** — image, text-status, and
  decoder-session handlers now run after the decoder state lock is released.
  Handlers can read capture/configuration state and replace callbacks without
  deadlocking. Callback replacement shares the same protected state as DSP,
  lifecycle, mode/profile, polarity, and retained image captures.

### Changed
- **Checked image-decoder ownership (#61)** — both decoders now conform to
  checked `Sendable`, reducing unchecked declarations from 32 to 30. Immutable
  image/status effects cross the lock boundary; slant/phase re-rendering still
  works outside the lock on a capture snapshot. Wire formats and RF paths are
  unchanged.

### Validation
- All 1,015 tests pass with two intentional skips and no failures. Debug and
  Release app builds, the repository audit, and the signed Release launch
  smoke pass. The performance smoke completes in 9 seconds against a 30-second
  limit.
- Generated fixtures cover all SSTV modes and WEFAX profiles, manual starts,
  polarity, retained-image corrections, and session completion/failure.
- Callback reentry checks and 2,000 concurrent feed, lifecycle, configuration,
  capture, and handler-replacement operations per decoder pass under Thread
  Sanitizer without race reports. No live radio or RF validation was performed
  for this software-only change.

## [2026.0903_001] — 2026-09-03

### Fixed
- **Click on return to receive** — fade RX/sub audio in over 20 ms after
  transmit, starting after the AGC's silent look-ahead prefix. Rekey still
  mutes immediately; CW sidetone, TX-monitor audio, and RF timing are unchanged.
- **Retained PureSignal trial verdict** — PA Linearity now keeps the last
  accepted/rejected IMD comparison and capture-quality measurements separate
  from the current candidate status. Later feedback can no longer hide the
  reason a trial automatically unkeyed and returned to bypass. Its Capture
  and Trial LUT controls also return to idle eligibility after unkey by
  consuming the newly published TX flags instead of their previous values.
- **Choppy CW sidetone** — bridge the packet-clock keyer into block-based
  speaker playback with a 64 ms cushion, preserve short dits and queued rekey
  tails, and disable audio latency trimming through the last CW sample.
  Independent CW and native-digital continuity owners prevent one source's
  completion from releasing the other's protection. RF timing is unchanged.
  Start the cushion at the first produced audio block so SquareSDR's 63 ms
  Protocol 1 preload cannot consume it before the tone begins.

### Changed
- **Menus organized by operating task (#73)** — Radio, Transmit, Decode, Log, and
  Station give every instrument a primary home. Window now contains native
  window management and the open-window list. File exposes IQ/audio recording
  and waterfall capture; View exposes display controls. Settings (⌘,) and RX
  EQ open shared dedicated surfaces, and Help keeps documentation, issue
  reporting, and Ask The Crab. Multimeter retains ⌘⇧M.
- **Checked wideband-spectrum ownership (#61)** — `WidebandSpectrum` now
  protects its vDSP setup handle, reusable FFT buffers, smoothed output,
  callback, and row-rate gate behind one compiler-visible unfair-lock state.
  Concurrent processing is serialized and row callbacks execute only after
  unlocking, reducing unchecked-Sendable declarations from 33 to 32.

### Validation
- All 1,009 tests pass with two intentional skips. Signed Debug and Release
  builds, strict signature verification, the optimized launch smoke,
  repository audit, and performance benchmark pass.
- The menu inventory checks every existing instrument has one primary menu
  home. Native app checks cover the complete menu bar, the shortened Window
  menu, Settings, RX EQ, recording availability, and the Multimeter shortcut.
- CW regressions cover Protocol 1 preload, Protocol 2 packet cadence, short
  dits, rekeys, backlog preservation, and overlapping continuity owners.
  On an ANAN ANT1 dummy load at 14.074 MHz / 3% drive, the operator confirmed
  clean headphone sidetone. SquareSDR captures retain continuous TEST marks;
  the operator approved the receive-return fade preview. No RF timing changed.
- An ANAN dummy-load PureSignal trial measured 49.6 → 49.5 dBc IMD3 and
  correctly unkeyed/bypassed below the +1 dB improvement gate. The verdict
  survives candidate updates, disarm, and Capture off; controls become
  eligible again after unkey. No PA linearity improvement is claimed.
- Wideband tone placement and concurrent process/configuration stress pass
  under Thread Sanitizer. A receive-only ANAN probe assembled three complete
  wideband frames; its 384/768/1536 kHz matrix reported zero gaps, missing
  packets, duplicates, or reordering and ended at RUN=0.

## [2026.0825_005] — 2026-08-25

### Added
- **Deterministic 2G-ALE calling laboratory (#72)** — the default-off ALE
  software surface now drives the pure controller through a complete accepted
  call/response/acknowledgment sequence or a disarmed authorization refusal.
  It displays the final controller phase and a bounded 24-line scan,
  authorization, frame, exchange, release, and refusal log. Local value events
  supply every grant, completion, and remote response; the laboratory has no
  engine, socket, radio, MOX, or coordinator instance and cannot produce RF.

### Changed
- **Checked RTTY decoder ownership (#61)** — `RTTYDecoder` now keeps its
  callback, configuration, UART, detector, AFC, quality, and session state in
  one compiler-visible unfair lock. Text and decoder-status effects leave only
  after unlocking, reducing unchecked declarations from 34 to 33.
- **Narrow Ask The Crab state surface (#60)** — the chat window now observes
  `AIAssistant`, a settings-only `CrabPresentationModel`, and `SkinCenter`
  instead of the full `RadioState`. Direct facade-observing view files fall
  from 7 to 6 without changing provider, Keychain, voice, co-host, or tool
  behavior.

### Validation
- Accepted and refused ALE laboratory exercises are deterministic; the
  accepted trace reaches linked state and requests the third-way
  acknowledgment, while refusal restores scanning without beginning a
  waveform. Source guards keep the controller/laboratory free of physical RF
  dependencies.
- All configurable RTTY fixtures pass unchanged. A checked-Sendable compile
  guard and 2,000-operation concurrent lifecycle, feed, recenter,
  configuration, meter, and callback-replacement stress cover the new lock
  boundary, including a focused Thread Sanitizer run. The complete 997-test
  suite, repository/concurrency audits, and unsigned Debug and Release app
  builds pass. No physical radio was accessed or keyed.

## [2026.0825_004] — 2026-08-25

### Added
- **Software-only 2G-ALE calling control plane (#72)** — a pure controller now
  composes scan ownership, coordinator-gated calling, complete decoded
  exchanges, bounded retries, refusal, cancellation, termination, and exact
  disconnect/protection teardown. The production decoder emits complete burst
  snapshots after unlocking; receive-side summaries and the controller's
  semantic input share the same exchange assembler. The controller has no
  engine, socket, MOX, radio, or coordinator reference, so this batch cannot
  produce RF.

### Changed
- **Checked CW decoder ownership (#61)** — `CWDecoder` now keeps callbacks and
  all mutable capture, timing, adaptive-threshold, symbol, and speed state in
  one compiler-visible unfair lock. Callback and decoder-status effects leave
  only after unlocking, reducing unchecked declarations from 35 to 34.
- **Narrow RF Vision state surface (#60)** — the overlay, live-region panel,
  rows, and context actions now observe `RFVisionPresentationModel` rather
  than the full `RadioState`. Geometry, classifier results, replay readiness,
  skin, and arcade updates are limited to that adapter; mutations retain the
  existing weak facade action paths. Direct facade-observing view files fall
  from 8 to 7.

### Validation
- Generated accepted-response audio passes through the production 8-FSK/FEC
  decoder's burst boundary and drives the caller to request its third-way
  acknowledgment. Deterministic tests cover scan suspension/restoration,
  malformed bursts, linked termination, refusal, exact-once forced teardown,
  and retry elimination after protection or disconnect.
- Checked-Sendable compile guards and 2,000-operation concurrent lifecycle,
  feed, and callback-replacement stress cover both ALE and CW decoders. Focused
  Thread Sanitizer, the full unit suite, repository audits, and unsigned Debug
  and Release app builds pass; no physical radio was accessed or keyed.

## [2026.0825_003] — 2026-08-25

### Added
- **2G-ALE receive/exchange foundation (#72)** — a pure burst assembler now
  reconstructs extended TO/TIS/TWAS/FROM address groups, validates duplicate
  called-address conclusions, and reports accepted or rejected handshakes.
  Scan/call arbitration suspends scanning before a call and restores the prior
  preference after teardown. The ALE window also exposes an explicitly gated,
  default-off software frame preview that cannot ARM, key, or reach a radio.

### Changed
- **Checked ALE decoder ownership (#61)** — `ALEDecoder` now keeps callbacks,
  capture, timing recovery, FEC ring, and session state in one compiler-visible
  unfair lock and is checked `Sendable`. Immutable callbacks and status effects
  run only after the lock is released, reducing the unchecked inventory from
  36 to 35 declarations.
- **Narrow ALE and Weather Fax state surfaces (#60)** — the remaining decoder
  window file now observes feature-specific presentation models and
  `SkinCenter`, not `RadioState`. CW and RTTY were already narrow; ALE and
  Weather Fax complete this decoder slice and reduce direct facade-observing
  view files from 9 to 8.

### Validation
- A complete generated ALE call waveform passes through the production
  demodulator/FEC decoder and exchange assembler. Additional tests cover
  extended addresses, mismatched conclusions, scan suspension/restoration,
  and the rule that monitoring alone never enters calling state.
- A checked-Sendable guard and 2,000-operation concurrent feed/reset/configure
  stress cover the ALE decoder, including a focused Thread Sanitizer run.
  Unsigned Debug and Release app builds succeed; no physical radio was accessed
  or keyed for this batch.

## [2026.0825_002] — 2026-08-25

### Added
- **2G-ALE caller foundation (#72)** — pure MIL-STD-188-141B call, response,
  acknowledgment, rejection, and termination frames now reuse the existing
  exact Golay/interleave encoder and continuous-phase 8-FSK modem. A caller
  state machine handles authorization, response deadlines, bounded retries,
  rejection, cancellation, and teardown through typed TXCoordinator actions.
  A coordinator-backed virtual-radio harness makes physical RF unreachable.

### Changed
- **Checked FT8 slot ownership (#61)** — `FT8SpotEngine` now carries all
  mutable capture/configuration/callback state inside one compiler-visible
  lock and is checked `Sendable`. Status and decode callbacks execute after
  unlocking, and UTC slot labels no longer share a mutable formatter.
- **Narrow FT8 and SSTV state surfaces (#60)** — both leaf views now observe
  feature-specific presentation models instead of the full `RadioState`.
  Decoder, export, tuning, correction, and digital-TX mutations continue
  through weak facade actions; SSTV skin updates come from `SkinCenter`.

### Validation
- Standard-frame tests cover extended addresses, TO/TIS/TWAS framing, exact
  147-bit word-to-tribit conversion, and per-symbol 8-FSK demodulation.
  Lifecycle tests cover successful three-way handshakes, busy/reject, no-
  response retry exhaustion, stale/duplicate input, cancellation, exact-once
  release, forced reset, coordinator refusal, and virtual RF teardown.
- The checked-Sendable FT8 boundary passes concurrent configuration/feed
  stress. Unsigned Debug and Release app builds succeed with both narrow
  views; no physical radio was accessed or keyed for this batch.

## [2026.0825_001] — 2026-08-25

### Fixed
- **OmniSkimmer tune accessibility (#39)** — live list rows and waterfall
  labels are real plain-style buttons instead of mouse-only tap gestures.
  VoiceOver and keyboard automation now receive one stable tune target with
  decoded text, mode, frequency, signal level, speed where available, and an
  explicit VFO-A action hint.

### Added
- **Measured ANAN PA-feedback latency segment (#25)** — TX Latency Map now
  consumes an already-retained PureSignal analysis and displays the physical
  DAC-reference-to-coupled-PA-feedback skew, sample rate, and correlation.
  The latency window remains read-only and cannot enable capture, ARM, or PTT;
  this bounded segment is explicitly not presented as microphone-to-PA
  end-to-end latency.
- **Release-aware website updater** — `tools/update-website-release.sh` reads
  the immutable GitHub release metadata, updates the hermitsdr.com release
  card through the authorized server path, retains a timestamped backup, and
  verifies the live HTTPS version and DMG link. A dry-run shows the exact
  change without touching the server.

### Validation
- **Native FT8/FT4 TX closure (#69)** — retained WSJT-X audio from the fresh
  post-clock-fix ANAN ANT1 dummy-load cycle independently decoded
  `CQ WU1T FN42` at 34 dB, DT 0.1, and 1500 Hz with WSJT-X's bundled decoder.
  The issue is closed; the separately gated first on-air contact remains #9.
- A live receive-only ANAN session sustained Protocol 2 at 1.536 MHz with
  4096 skimmer channels, approximately 7,260 packets/s, 10.48 MB/s, and no
  displayed sequence errors. W3LPL supplied real DX spots; three forced local
  disconnect/reconnect cycles each recovered, parsed fresh traffic, and reset
  the reconnect delay. No RF was transmitted.
- The full suite passes 961 tests with two intentional skips and zero
  failures. Unsigned Debug and Release app builds, the repository audit, and
  every release benchmark gate pass; the benchmark smoke run finishes in
  9 seconds against its 30-second budget. The website updater dry-run changes
  only the release metadata and leaves the server untouched.

## [2026.0824_010] — 2026-08-24

### Fixed
- **High-rate main-RX fidelity (#11, #61)** — the bounded socket handoff now
  coalesces packet-sized IQ into approximately 5 ms batches before invoking
  RXChain and its fan-out. At 1.536 MHz this replaces 6,453 DSP dispatches per
  second with about 202 ordered batches, while eight reusable slots preserve
  bounded drop-newest backpressure and leave the protocol/control queue free.

### Changed
- **Narrow OmniSkimmer surfaces (#60)** — the panel, rows, and waterfall
  labels now observe a skimmer-only presentation model plus `SkinCenter`.
  Spot/stat cadence no longer gives those leaves a broad `RadioState`
  subscription; tune, ignore, and enable operations cross weak actions.
- **Ingress performance gate** — the release benchmark now measures a full
  thirty-two-packet 1.536 MHz enqueue/drain cycle, and the focused TSan stress
  overlaps 16,000 packet pushes with the serial consumer.

### Validation
- The first `_009` live receive-only pass proved the socket boundary—739,774
  Protocol 2 decodes had zero packet drops—but also exposed 360,621 bounded
  RX-DSP frame drops because packet-sized RXChain calls could not keep up.
  The radio was disarmed throughout and left at RUN=0.
- After batching, the release ingress cycle measures 63.166 µs p99 against a
  5 ms deadline with zero retained allocator growth; all 31 release scenarios
  meet their deadlines. Functional and focused TSan ingress stress pass with
  zero loss or data races.
- A signed optimized app then completed the receive-only 384/768/1536 kHz
  ANAN matrix with TX disarmed. At 1.536 MHz its diagnostics recorded 516,756
  Protocol 2 decodes and 99,252 RX-DSP batches with zero drops; RX DSP averaged
  64.3 µs and peaked at 4.478 ms inside the 5 ms budget. The unoptimized Debug
  app still sheds bounded work at this rate, as expected for `-Onone`. The
  radio was disconnected cleanly and no RF was transmitted.

## [2026.0824_009] — 2026-08-24

### Fixed
- **Bounded live-IQ processing handoff (#11, #61)** — main-receiver DSP,
  recording, DVR, remote relay, skimmer, and time-shift work now leave the
  protocol socket/control queue through 64 reusable frame slots. Overload
  drops the newest frame and increments the RX-DSP diagnostic instead of
  allowing high-rate Protocol 2 traffic to fill the kernel receive buffer.
- **Remote listener Swift 6 ownership warning (#61)** — new connections are
  accepted directly on the queue already supplied to `NWListener`, removing
  a redundant hop and its concurrently captured weak reference.
- **Modern IPv4 decoding** — UDP display addresses and both protocol hostname
  resolvers truncate their fixed C buffers at NUL and decode UTF-8 explicitly,
  replacing Swift 6.2's deprecated array-based C-string initializer.

### Changed
- **Narrow TX Meters state surface (#60)** — the floating TX instrument now
  observes a TX-lifecycle/telemetry snapshot, its existing `MeterState`, and
  `SkinCenter`; unrelated receiver, decoder, CAT, waterfall, and integration
  publications no longer invalidate the window.

### Validation
- A deterministic two-slot ingress test stalls the consumer, fills the bound,
  verifies newest-frame rejection and RX/IQ ordering, then proves clean drain
  and frame-size recovery. The signed Debug macOS app builds successfully
  with the new handoff and no new unchecked-Sendable declaration; the former
  remote capture and three deprecated address-decoding warnings are absent.
  The complete Swift suite passes all 956 tests (2 opt-in skips).

## [2026.0824_008] — 2026-08-24

### Added
- **Receive-only Protocol 2 high-rate probe (#11)** —
  `tools/p2_rx_rate_test.py` refuses a busy radio, measures 384/768/1536 kHz
  packet cadence and sequence continuity independently of app DSP, and leaves
  the radio at RUN=0 without ever enabling PA, drive, MOX, or PTT.
- **WSJT-X saved-slot diagnostic (#69)** — the digital-mode guide now shows
  how to run WSJT-X's bundled decoder against its own saved WAV, separating a
  live scheduler/display miss from virtual-audio or waveform loss.

### Changed
- **Wideband callback ownership (#61)** — bandscope callback replacement and
  row-rate state now share the existing configuration lock. The connection
  queue invokes an immutable callback snapshot after unlocking, with a
  concurrent replacement regression covering the boundary.

### Validation
- The ANAN-7000DLE MkII receive-only probe on ANT2 delivered 1,613.6,
  3,226.7, and 6,453.7 packets/s at 384, 768, and 1536 kHz respectively,
  with zero gaps, missing packets, duplicates, or reordering. The full-rate
  stream carried 9.32 MB/s and the radio finished at RUN=0. This isolates the
  unoptimized app's high-rate UDP drops to synchronous DSP backpressure rather
  than the radio, LAN, or macOS UDP stack.
- In the approved post-2026.0824_007 dummy-load cycle, WSJT-X saved the exact
  20:40:30 UTC input but skipped it in the live table. Its bundled `jt9` at
  default depth decoded that saved WAV as `CQ WU1T FN42`, 34 dB, DT 0.1, and
  1500 Hz. The frame and virtual-audio path are valid; separately gated on-air
  validation remains.

## [2026.0824_007] — 2026-08-24

### Fixed
- **End-to-end native FT8 monitor continuity (#69)** — timed digital audio
  now holds a no-trim lease through both the TX-monitor FIFO and the final
  CoreAudio output ring. Returning to ordinary voice mode captures the exact
  downstream write boundary, so an already-queued FT8/FT4 tail is played
  intact before gentle voice drift correction resumes. The output ring grows
  from about 2.7 to 5.5 seconds to absorb the measured ANAN packet/audio clock
  lead without overflow.
- **Testable real-time output ring** — the lock-free ring is now a standalone
  DSP source with regression coverage for continuity-mode startup, queued-tail
  preservation, return to voice trimming, and a complete `CQ WU1T FN42`
  decode while the producer runs 11% ahead of the consumer.

### Validation
- One explicitly approved ANAN-7000DLE MkII cycle used 14.074 MHz USB, TX
  ANT1 into the 1500 W dummy load, 3% drive, the 3.1:1 SWR guard, and TX
  Monitor at 59%. It keyed for one native FT8 CQ, stopped before the next
  slot, returned CAT PTT 0, and finished disarmed with native TX disabled.
- The independent 62.35-second BlackHole capture carried the keyed frame at
  -18.5 dBFS mean / -8.9 dBFS peak instead of digital zero, but neither live
  WSJT-X nor eight offline `jt9` timing offsets decoded it. Costas timing
  isolated the remaining defect: nominal 160 ms symbols contracted from about
  156 ms at the first sync block to 147/145 ms at the middle/final blocks,
  matching repeated 64-sample drift trims in the downstream output ring.
  Issue #69 remains open for a fresh post-fix dummy-load decode and its
  separately authorized on-air validation; this batch itself performs no
  additional RF test.

## [2026.0824_006] — 2026-08-24

### Changed
- **Native FT8 external-loopback guidance (#69)** — the ENABLE TX help and
  digital-mode guide now state that TX Controls › Monitor must be on for
  WSJT-X to hear HermitSDR's generated frame through BlackHole. The ordinary
  RX mix is intentionally silenced while keyed; the processed-TX monitor is
  the separate post-mute path used for this validation.

### Validation
- One explicitly approved native FT8 cycle on the ANAN-7000DLE MkII used
  14.074 MHz USB, TX ANT1 into the 1500 W dummy load, 3% drive, and the 3.1:1
  SWR guard. The complete frame keyed/unkeyed cleanly, the sequencer stopped
  before its next slot, CAT returned PTT 0, and the radio finished disarmed
  with native TX disabled. A simultaneous 35.84-second BlackHole recording
  measured -47.0 dBFS mean / -31.0 dBFS peak during receive, then exact
  digital zero from 26.457 seconds onward at key-down because TX Monitor was
  off. Issue #69 remains open for one separately approved repeat with TX
  Monitor on and for the separately gated on-air validation.

## [2026.0824_005] — 2026-08-24

### Fixed
- **Digital-mode receive-route readiness (#69)** — Tools ▸ Digital Mode
  Check now fails explicitly when RX mute or zero receive volume would send
  digital zero to BlackHole/WSJT-X, reports a missing saved output device, and
  warns when the system-default route must be verified manually. The checks
  refresh immediately when the route, mute, or volume changes.

### Validation
- Off-air probes isolated the previous BlackHole silence to persisted RX mute:
  the pre-output DSP stream measured -28.3 dBFS RMS and the render queue was
  healthy while mixer and BlackHole captures were exact zero. After unmuting
  at 51%, an independent five-second BlackHole capture measured -39.6 dBFS RMS
  and -24.8 dBFS peak. No radio was armed or keyed.

## [2026.0824_004] — 2026-08-24

### Added
- **Selectable CoreAudio TX-latency loopback (#25 Phase 2)** — Tools ▸ TX
  Latency Map can now play the bounded 80 ms probe to an explicit output,
  capture an explicit input/channel, and run 3–10 host-clock-aligned trials.
  BlackHole and physical-cable routes are supported; device names/UIDs and
  channel are preserved in schema-v2 JSON, CSV, and Markdown while schema-v1
  results remain readable. Calibration remains visible and raw observations
  are never replaced. The independent session requests microphone permission
  only on Run, refuses to start while ARM/key/tune/two-tone is active, tears
  down both engines on cancel/close, and has no radio/PTT/TXChain dependency.
- **Independent ALE recording gate (#35)** — an opt-in
  `HERMITSDR_ALE_FIXTURE` test loads a genuine external receiver recording
  through CoreAudio, down-samples it to the decoder contract, and requires a
  sustained GPR/KQ6XA/AMD word stream. The third-party WAV is not copied into
  the repository.

### Changed
- **Checked-Sendable IQ replay owner (#61)** — `IQFilePlayer` no longer makes
  a class-wide unchecked promise. Its timer, callback, and closed flag share
  one compiler-visible protected state; callbacks run after that lock is
  released, duplicate starts are harmless, and stop atomically hands file
  closure to the dispatch-source cancel boundary. The unchecked inventory
  falls from 38 to 37 declarations.

### Validation
- The independently produced 16-second HFLINK/PCALE recording decodes repeated
  GPR calls, KQ6XA, position/data words, and the sustained AMD suffix
  `ERYTHING FINE HERE NOW`. Focused ALE, latency, replay lifecycle, callback
  replacement, and seek tests pass. No third-party audio is redistributed.
- Five live BlackHole 2ch output-to-input trials complete with 1.00 confidence,
  a 0.00 ms median, and 0.00 ms jitter, as expected for the same virtual
  device. The first two runtime attempts exposed and fixed main-actor executor
  traps in AVFAudio completion/tap callbacks; playback now uses no completion
  closure and the capture callback is created from a nonisolated checked-
  Sendable processor.
- One post-fix native FT8 cycle on the ANAN-7000DLE MkII used 14.074 MHz USB,
  TX ANT1 into the confirmed 1500 W dummy load, 3% drive, and the 3.1:1 SWR
  guard. RF keyed/unkeyed cleanly and HermitSDR decoded its own
  `CQ WU1T FN42` at 1500 Hz. WSJT-X could not provide the independent decode:
  after the debug-app restart HermitSDR's selected BlackHole output delivered
  digital zero, confirmed by a separate four-second CoreAudio capture. The
  radio finished with native TX disabled, ARM off, and PTT/Tune/Two-tone off;
  ANT2 was never selected. Issue #69 remains open for the external decode and
  separately gated on-air validation.

## [2026.0824_003] — 2026-08-24

### Fixed
- **Native FT8/FT4 monitor continuity (#69)** — native data monitoring now
  primes a 100 ms cushion and preserves every queued sample instead of using
  the voice monitor's deliberate retain-newest latency trim. Temporary
  producer/consumer clock backlog can no longer delete symbols from the
  BlackHole/WSJT-X feed; already-queued digital tail samples also survive the
  transition back to ordinary mic monitoring. Voice monitoring keeps its
  established low-latency trim policy.
- **Standards-correct 2G-ALE Golay words (#35)** — ALE now uses the exact
  MIL-STD-188-141 systematic `[W|G]` generator matrix rather than the former
  provisional cyclic approximation, corrects any combination of up to three
  errors across the complete 24-bit word, rejects four-error fixtures, and
  applies the mandated inversion to the second transmitted word's twelve
  check bits. Published figure and on-wire frame vectors lock the convention.

### Added
- **TX audio-loopback measurement core (#25 Phase 2)** — a deterministic,
  bounded 80 ms chirp and normalized correlator recover integer and
  sub-sample delays despite gain, clipping, polarity reversal, and noise.
  Repeated-trial summaries retain raw observations, reject outliers with MAD,
  keep calibration explicit, and export versioned JSON, CSV, or Markdown.
  This is the non-RF analysis core; CoreAudio device capture remains a later
  integration step and results are never labeled microphone-to-PA latency.

### Validation
- **ANAN dummy-load diagnosis** — two explicitly approved native FT8 cycles on
  the ANAN-7000DLE MkII used 14.074 MHz USB, TX ANT1 into the 1500 W dummy
  load, 3% drive, and the 3.1:1 SWR guard. RF keyed and unkeyed cleanly and the
  native receiver displayed `CQ WU1T FN42` at the intended 1500 Hz offset, but
  WSJT-X rejected the virtual-audio copy. A simultaneous BlackHole capture was
  unclipped yet undecodable and showed missing monitor timing; the production
  post-DSP waveform decoded cleanly before that queue. New tests reproduce a
  backlog more than ten times the former trim threshold and prove the complete
  message remains decodable. One fresh cycle with this rebuilt version remains
  required before closing #69 milestone 4; the radio finished disarmed.
- **Software-only ALE and latency gates** — official ALE vectors plus
  exhaustive one- and two-bit correction positions pass without a radio.
  Loopback fixtures cover exact/fractional delay, clipping, polarity, noise
  rejection, outlier classification, calibration visibility, and export
  round-tripping. No RF was keyed for either addition.

## [2026.0824_002] — 2026-08-24

### Added
- **Native FT8/FT4 TX integration (#69 milestone 3)** — the FT8 panel can
  call CQ or reply to a decoded CQ through the production modulator and pure
  auto-sequencer. UTC slot-clock keying requests the central TXCoordinator as
  a system-owned Digital transmission, temporarily applies the
  processor-enforced Digital profile, paces the waveform through TXChain, and
  logs completed QSOs through the existing QSOLog/ADIF path. Station identity
  is shared with PSKReporter and the logbook rather than duplicated.
- **Explicit native-data safety controls** — ENABLE TX never persists and is
  unavailable until ARM; connected/live/USB/policy/interlock gates are
  rechecked before each coordinator request. STOP, disarm, protection,
  disconnect, and a bounded slot watchdog all use the coordinator's release or
  forced-unkey paths with exactly-once release coverage. Replay decodes cannot
  advance the live sequencer.

### Fixed
- **Exclusive FT8 program ownership** — the native data lease is now enforced
  under TXChain's DSP-owner lock as well as at the mic/file callback boundary,
  closing a race where an already in-flight voice block could cross the
  ownership change immediately before key-down. The lease and Digital profile
  now remain active through the RF-hot drain tail, and native data suppresses
  any saved voice roger beep.
- **FT4 passband/protocol edges** — the tone-zero offset now tops out at
  2.8 kHz so all eight FT4 tones remain inside the 3 kHz Digital channel, and
  replying to a decoded row explicitly selects that row's FT8 or FT4 clock.

### Validation
- **Software-only gate** — 20 focused controller/integration tests cover slot
  geometry, coordinator refusal, watchdogs, aborts, QSO flow, and exclusive
  program audio. No radio was keyed for this batch; issue #69 milestone 4
  retains the operator-approved dummy-load and on-air validation.

## [2026.0824_001] — 2026-08-24

### Fixed
- **About version label** — Help ▸ About now shows only the public HermitSDR
  version and no longer appends the internal bundle build number. The build
  identifier remains available in Copy System Information for diagnostics.

## [2026.0820_003] — 2026-08-20

### Added
- **The Colony** — a physarum simulation living on the waterfall. A few
  hundred thousand GPU agents (65k/262k/524k by resource preset) feed on
  the live spectrum: signals become food sources, glowing filament
  networks grow between active stations, and a dead band starves the
  colony until its trails fade. Entirely Metal compute on the existing
  draw clock (seed/update/diffuse kernels + an additive composite
  colored through the active palette, EDR-aware); the CPU never meets a
  single agent. Trail space is texture space, so zoom/pan apply for
  free. "Colony" toggle beside CRT Glass and Arcade FX, off by default;
  buffers are freed the moment it's switched off.
- **Band Geology** — Tools ▸ Band Geology compresses up to 48 hours of
  band activity into sediment strata: one 512-bin layer per minute
  (max-pooled, averaged, persisted across launches), rendered in a
  rock-toned LUT where band openings read as ore veins. Retunes draw
  fault lines; decoder bookmarks fossilize as kind-colored glyphs in
  the layer where they happened; a gutter shows Band DVR shelf
  coverage, and clicking a covered layer replays that minute through
  the production chain. The strata tee rides the existing spectrum row
  path, live-only, and costs a bounded max-pool per row.

## [2026.0820_002] — 2026-08-20

### Added
- **DVR timeline bookmark markers (#71 remainder)** — decoder bookmarks
  (the same events the time machine pins) now draw as indigo ticks on the
  Band DVR's wall-clock timeline, refreshed live as sessions complete.
  Clicking a marker replays that moment; the timeline model already
  computed the positions, so this closes the one cosmetic remainder from
  the DVR ship.

## [2026.0820_001] — 2026-08-20

### Added
- **Hermit Remote Phase 1 (#66, `docs/RemoteOperation.md`)** — operate the
  shack away from the shack: a second HermitSDR connects over an
  authenticated, encrypted link and becomes a full receive-only receiver
  (its own waterfall, DSP chain, and decoders) fed by relayed IQ.
  - **Wire protocol v1** (`Integration/Remote/RemoteWireProtocol.swift`,
    pure + package-tested): big-endian TLV frames
    (HELLO/CHALLENGE/AUTH/WELCOME/DENIED · TUNE/RATE/GAIN ·
    IQ/STATE/METER/BYE) with an incremental bounded parser,
    HMAC-SHA256 challenge/response (the pairing token never crosses the
    wire; the answer binds the HELLO+CHALLENGE transcript), float32↔int16
    IQ conversion (vDSP, >80 dB round-trip pinned), pure auth state
    machines for BOTH roles, the /2-reachable relay-rate plan, base32
    pairing codes, and the self-signed P-256 certificate builder. **The
    protocol has no transmit opcodes — absent, not refused** (test-pinned
    against enum drift).
  - **Shack server** (`Integration/Remote/RemoteAccessServer.swift`):
    NWListener + TLS with a Keychain-stored self-signed identity minted at
    first enable (SHA-256 fingerprint + pairing code shown in the gear
    popover's new Remote Access section, with copy buttons, connected-client
    name, and a kick button). One authenticated client in v1 (second connect
    is DENIED busy; three auth failures per address earn a 60 s cooldown).
    Inbound TUNE/GAIN hop to the main actor and drive the same
    RadioState entry points the UI uses; RATE retargets only the relay
    decimator — the radio keeps streaming at its own full rate. IQ tees
    live-only and generation-gated in `RadioEngine.rewireIQ` beside the DVR
    tee, decimates full-rate→relay-rate (default 96 k, cap 192 k) on the
    server's own queue, and drops frames under send backpressure (bounded
    in-flight, never blocking the radio path; drops surface as sequence
    gaps). STATE mirrors center/rate/gain changes, METER rides the 10 Hz
    S-meter tick, and the server advertises `_hermitsdr-remote._tcp` while
    enabled. The enable is persisted, but the listener binds only while a
    radio session is active.
  - **Remote client** (`Protocol/HermitRemoteConnection.swift`): an
    `HPSDRLink` whose radio is the shack. Certificate pinning
    (trust-on-first-use, exact match thereafter), Keychain pairing token
    read only at connect, relayed IQ through the standard `onIQ` seam with
    UDP-style sequence-gap accounting, and a **receive-only RadioProfile**
    (`.conservativeUnknown`, TX ceiling 0 Hz, one receiver) so the existing
    profile machinery keeps every TX/PA/Alex path closed — the entire TX
    surface is empty no-ops on a protocol that couldn't carry them anyway.
  - **Connect sheet**: a Remote HermitSDR section listing
    Bonjour-discovered shacks plus a manual host:port field; first contact
    runs the pairing sheet (code entry + fingerprint pinning), then the
    normal connect flow.

### Added
- **Multi-band Super-Skimmer (#70)** — the ANAN's spare DDCs (4–7 on an
  Orion MkII) become independent receive-only **monitor receivers**, each
  parked on a band's standard FT8 sub-band at 48 kHz and feeding its own
  slim decode chain + FT8 decoder: simultaneous FT8 spotting on up to four
  extra bands, every spot stamped with its own monitor's carrier and fed to
  PSKReporter and the heard map (never the main waterfall/FT8 log — those
  belong to the main receiver's band). Tools ▸ Super Skimmer window (narrow
  #60 presentation adapter): master enable, per-slot band picker over the
  standard FT8 frequencies, per-monitor rolling decodes/min + last-decode
  age, and a bounded recent-spot table; radios without spare DDCs (HL2) get
  a capability placeholder. Monitor NCO words ride every 100 ms
  High-Priority packet (bytes 25/29/33/37); enables apply via the
  measured-safe mid-RUN DDC-Specific resend. Monitors run only in the
  normal RX DDC branch — diversity and PureSignal capture suspend them and
  drop their in-flight packets until the mode ends. RECEIVE-ONLY by
  construction: no ARM/PTT/DUC surface anywhere in the monitor path, and no
  audio path (decode tap only). Config persists as one JSON key
  (`superSkimmerConfig`); wire bytes, suspension branches, port demux, and
  the pure model are pinned by `SuperSkimmerTests` against the virtual
  radio. See `docs/SuperSkimmer.md`; live-hardware validation (milestone 4)
  remains open.

## [2026.0819_007] — 2026-08-19

### Added
- **Band DVR (#71)** — continuous, bounded, disk-backed full-span IQ
  recording with a timeline and scrub-to-replay. While enabled and
  connected, live IQ tees into `Recording/DVRStore.swift`: standard
  `.hiq` segments in `~/Library/Application Support/HermitSDR/DVR/`,
  rolled at 300 s and at every center/rate change or stream restart (a
  `.hiq` carries exactly one center + rate), pruned oldest-first to the
  performance preset's new DVR disk budget (Conservative 2 GiB /
  Balanced 8 GiB / Maximum 32 GiB). Appends hop off the network thread
  behind a bounded pending counter (drop, never block); a failed disk
  write stops the DVR and surfaces why. Tools ▸ Band DVR (narrow #60
  presentation adapter) shows the shelf, a wall-clock timeline with
  gaps (`Recording/DVRTimeline.swift`, pure and fully unit-tested), and
  a per-segment list — click the timeline to replay that exact moment
  through the ordinary file-replay path via the new
  `IQFilePlayer.seek(toSampleOffset:)`/`positionSeconds`. Replay of a
  DVR segment never truncates it: disconnect only ends the recording
  session, segments stay on the shelf. Enable state persists
  (`dvrEnabled`) and the session resumes on the next connect.

### Added
- **Native FT8/FT4 TX core (#69, milestones 1–2)** — `TX/FT8Modulator.swift`
  exposes the vendored ft8_lib encoder (pack77 + CRC-14 + LDPC(174,91) +
  Costas + Gray) to Swift and synthesizes the WSJT-X GFSK waveform
  (BT = 2 Gaussian frequency pulse, continuous phase, raised-cosine key
  envelope). `TX/FT8Sequencer.swift` is the pure WSJT-X-style QSO state
  machine: answer-CQ and run-a-frequency flows, opposite-parity slot
  selection, bounded retries, single QSO-record emission, plus the
  standard-message parser and signed report formatting. Both are pure —
  no radio, coordinator, ARM, or key dependency; nothing here can reach
  RF. Round-trip pinned through the production slot decoder for FT8 and
  FT4, GFSK spectral containment pinned ≥35 dB at 150 Hz out, both QSO
  flows, retry exhaustion, RR73 repeat cap, and third-party rejection
  table-tested. TX integration (slot-clock keying through TXCoordinator,
  FT8 panel reply buttons) is milestone 3 and remains unwired; the
  README capability row intentionally still reads "no native FT8/FT4
  modulator" until transmission actually works end to end.

## [2026.0819_005] — 2026-08-19

### Fixed
- **Hermes-Lite 2 profile documentation (#68)** — the public discovery table
  now matches the shipped resolver: native Protocol 1 board 6 requires
  gateware 68+, while board-ID 1 Hermes emulation is accepted only when its
  extended discovery data carries HL2 build marker 2, 3, or 5. An ordinary
  Hermes reply remains conservatively receive-only.

### Tests
- Documentation consistency coverage rejects the obsolete gateware-75 HL2
  minimum so the safety-critical profile description cannot drift from the
  regression-tested resolver again.

## [2026.0819_004] — 2026-08-19

### Fixed
- **Developer ID-signed release DMGs** — the release pipeline now signs the
  outer disk-image container before notarization, protecting the complete
  drag-to-Applications layout as well as the app inside it. The post-staple
  signature and Gatekeeper checks now fail closed instead of allowing zsh's
  conditional-list behavior to hide a rejected DMG container.

### Tests
- Release-consistency coverage pins outer-DMG signing and the fail-closed
  Gatekeeper check. The published artifact is independently downloaded and
  checked for its SHA-256 digest, disk-image integrity, Developer ID signature,
  stapled notarization ticket, inner-app signature, and Gatekeeper acceptance.

## [2026.0819_003] — 2026-08-19

### Fixed
- **ANAN Protocol 2 connection ownership and control latency** — the discovery
  scanner now stops before the stream socket opens, and that socket sends the
  profile-required one-time discovery handshake before its first command. A
  failed connection restarts scanning instead of leaving the connect sheet
  inert. This prevents a scanner socket from competing with the active stream
  for the ANAN firmware's source-port ownership.
- **384 kHz dual-receiver packet loss and delayed relay/PTT commands** — RX2
  DSP now runs on a bounded serial worker instead of the Protocol 2 socket
  queue, and UDP receive draining yields after bounded batches so queued
  control-plane work cannot starve under sustained IQ load.

### Tests
- The virtual Protocol 2 radio now distinguishes discovery from General
  packets and proves that the stream socket discovers exactly once, before
  every command, with no discovery probes during keepalive.
- Receive-only hardware validation on the ANAN-7000DLE MkII (fw 2.2.10,
  169.254.76.129) sustained RX1+RX2 at 384 kHz at the expected 3,225 packets/s
  and 4.66 MB/s with zero sequence errors. RX ANT1→ANT2→ANT1 changes remained
  immediate under that load, with TX SAFE and no RF generated.
- All 848 SwiftPM tests pass with the one intentional benchmark skip; the
  Developer ID-signed Debug application also passes strict deep signature
  verification and reports version `2026.0819_003`.

## [2026.0819_002] — 2026-08-19

### Fixed
- **Hermes-Lite 2 discovery regression (#68)** — the reviewed Protocol 1
  profile now accepts the official 68p4 gateware family instead of requiring
  the later lab-radio version. HL2's board-ID 1 Hermes-emulation mode is also
  recognized from its extended build marker; an ordinary Hermes reply without
  that marker remains conservatively receive-only.
- **Named TX operate controls (#39)** — PTT, tune-carrier, and two-tone buttons
  now publish stable accessibility labels and keyed values instead of appearing
  as three anonymous buttons to assistive technology and UI test harnesses.

### Added
- **Gated PureSignal memoryless predistortion (#51 Phase 2)** — a valid,
  monotonic two-tone AM-AM/AM-PM measurement may build an immutable 65-node
  inverse LUT. Hard bypass remains the session default; an operator must
  explicitly enable Trial LUT while unkeyed, packet conversion clamps the wire
  envelope to 0.98, and a result that fails to improve RF-domain IMD by at
  least 1 dB automatically unkeys and restores bypass. Candidates and validation
  never persist across disconnects.

### Tests
- Added official HL2 68p4/native/emulation discovery fixtures, conservative
  unknown-Hermes coverage, foldback/correlation rejection, memoryless-PA error
  reduction, and hard wire-envelope bounds. All 848 SwiftPM tests pass with the
  one intentional benchmark skip; the Developer ID-signed Debug application
  also passes strict deep signature verification.

## [2026.0819_001] — 2026-08-19

### Changed
- **Powerwerx calibration record cleanup (#34)** — corrected obsolete Protocol
  2 source and project notes that still described an external DC-current
  measurement as pending. They now point to the retained, identity-bound
  2026-08-18 fixture and its 2.3 A trust floor. Telemetry math and runtime
  behavior are unchanged.

## [2026.0818_009] — 2026-08-18

### Changed
- **Narrow Multimeter ownership (#60)** — the standalone meter window now
  observes a scalar-only presentation snapshot of connection state, receiver
  gain, radio telemetry, and its six high-rate TX/RX meter inputs. Skin changes
  come from `SkinCenter`; decoder, waterfall, CAT, and integration churn no
  longer redraws the window. Direct facade-observing view files fall from 14
  to 13.
- **Checked IQ recorder concurrency (#61)** — the `.hiq` writer moves its file
  handle, interleaved buffer, completion flag, sample count, and failure state
  into one compiler-visible protected value. The unchecked-Sendable inventory
  falls from 36 to 35.

### Tests
- Added concurrent 16-writer append coverage, eight-way idempotent finish,
  exact file-size/progress assertions, late-write rejection, and source guards
  for both the narrow Multimeter boundary and checked recorder storage.

## [2026.0818_008] — 2026-08-18

### Added
- **Digital Mode Check (#66 milestone 4)** — a new Tools window converts the
  WSJT-X/fldigi contract into explicit pass, warning, and fail results for the
  resolved Digital profile, USB convention, audio-source availability, CAT
  listener health, loopback-only exposure, end-of-over audio, C-QUAM, and the
  safe local-check ARM state.
- **Reproducible local audio/CAT fixture** — private unkeyed production
  `TXChain` instances prove that hostile saved voice settings remain
  bit-identical under the Digital profile, measure 1500 Hz pass-through and
  4500 Hz rejection, and exercise the in-memory Hamlib capability, frequency,
  PKTUSB/passband, PTT set/read/release, and malformed-value contract.

### Safety
- The check window is read-only and the local fixture starts no TCP listener,
  installs no CAT callbacks, and has no RadioState, coordinator, connection,
  ARM, key, or RF path. A local pass is explicitly not presented as proof of
  virtual-audio routing or transmitted RF.

### Tests
- Added deterministic local-fixture, passband, profile-bypass, CAT-roundtrip,
  malformed-input, and source-boundary coverage. The signed Debug app builds
  with the narrow readiness adapter and no radio operation.

## [2026.0818_007] — 2026-08-18

### Added
- **Software-only TX Latency Map (#25 Phase 1)** — Tools now shows a live,
  read-only pipeline from the selected CoreAudio input through TXChain and the
  protocol packetizer. Every stage labels its delay as measured, calculated,
  device-reported, estimated, or unknown and separates observed CPU time from
  algorithmic, buffered, transport, and unobservable delay.
- The map includes CoreAudio latency/safety/buffer properties, the largest
  observed callback block, fixed RNNoise/filter/limiter/Hilbert delays, current
  TX I/Q queue depth, key-down prime, callback timing, and P1/P2 packetization.
  Network transit and radio DSP/DAC/PA remain explicitly unknown. Snapshots
  export as versioned JSON, CSV, or Markdown without captured audio.

### Safety
- The latency window has no ARM, PTT, key, test-signal, or protocol mutation
  control. It calls the component total diagnostic bookkeeping—not a physical
  microphone-to-PA measurement—because host buffers can overlap and the radio
  endpoint remains unobserved until later guarded loopback phases.

### Tests
- Added seven focused model, provenance, protocol-duration, optional-delay,
  unknown-boundary, and export/schema tests. The signed Debug app builds with
  the new narrow presentation adapter and window without connecting to or
  transmitting through a radio.

## [2026.0818_006] — 2026-08-18

### Added
- **Offline Stream Deck setup and MK.2 tile renderer (#52)** — Tools now opens
  a persistent 15-key layout editor with named pages, brightness, titles, SF
  Symbols/emoji, face colors, and curated band/mode/tuning/DSP/media/page
  assignments. The AppKit renderer produces cached 72×72 JPEG wire tiles with
  active, pressed, and live-value variants plus the MK.2's required 180°
  rotation; the editor previews those exact bytes in physical orientation.
- Stream Deck layouts now carry a version and normalize legacy/malformed
  documents safely: brightness clamps to the feature-report range, empty
  layouts gain a Main page, missing MK.2 keys become inert, and excess keys are
  retained for future larger models. Operator and safety notes live in
  `docs/StreamDeck.md`.

### Safety
- This slice is deliberately offline. The setup owner and view have no HID
  manager, radio facade, engine, coordinator, protocol connection, or action
  executor, so assigning PTT or TUNE cannot enumerate a device or key a radio.
  Device I/O, live lamps, action execution, and TX refusal/drop validation
  remain hardware-backed phases of #52.

### Tests
- Expanded Stream Deck coverage from six to nine focused tests with legacy-document
  migration, model normalization, face/color canonicalization, stable unique
  action presets, and page-action round trips. A source guard pins the offline
  control boundary; the complete suite passes with 829 tests (one skipped),
  and the Developer ID-signed Debug app builds and passes strict deep-signature
  verification without connecting to or transmitting through a radio.

## [2026.0818_005] — 2026-08-18

### Added
- **Hi-Fi SSB Profile Laboratory (#67)** — a standalone Tools window records a
  bounded ten-second microphone passage or imports up to thirty seconds of any
  CoreAudio-readable file, then renders the same DC-removed, repeatably
  normalized 48 kHz mono source through two selectable built-in SSB profiles.
  Original/A/B playback is active-RMS matched to prevent loudness bias, while
  the displayed measurements retain each profile's real gain behavior.
- The lab plots the production 513-tap passband plus voicing-EQ response and
  compares active RMS, peak, crest factor, central-99% occupied bandwidth,
  out-of-passband energy, ceiling activity, maximum compressor/limiter
  reduction, and warmth/body/presence/air energy balance.

### Safety
- The laboratory receives no `RadioState`, `RadioEngine`, `TXCoordinator`,
  protocol, network, ARM, or PTT dependency. Its private `TXChain` instances
  remain unkeyed, so recording, rendering, and playback cannot radiate.
  Baseband prediction is explicitly distinguished from RF/PA/antenna proof.

### Tests
- Added deterministic production-chain profile comparisons, normalization/DC
  removal and duration bounds, silence/finite-metric handling, loudness-match
  headroom, repeatability, profile containment, and wide-vs-normal-channel
  spectral regressions, plus a real 44.1 kHz stereo WAV resample/manual-downmix
  fixture.

## [2026.0818_004] — 2026-08-18

### Added
- **Sample-clock CAT Morse (#66)** — Hamlib `send_morse` / `b` and
  `stop_morse` now enter the same deterministic keyer and `TXCoordinator`
  boundary as local paddles. Text is pre-tokenized with exact element,
  character, and word spacing; the packet callback only advances fixed timing
  state. Messages are bounded to 256 bytes, cannot replace a keyboard/CAT
  owner, and stop safely when their CAT client disconnects.

### Changed
- **Narrow diagnostic-window ownership (#60)** — Performance Budget and PA
  Linearity now observe focused presentation adapters plus `SkinCenter`, not
  the root `RadioState`. Budget/configuration churn and paired-IQ analysis
  invalidate only their relevant windows, while PA Linearity retains a single
  guarded capture action and no ARM/PTT/drive/protocol surface. Direct facade-
  observing view files fall from 16 to 14.
- **Checked decoder status concurrency (#61)** — `DecoderStatusReporter`
  replaces its class-wide unchecked promise with compiler-visible protected
  session/callback state while preserving synchronous callbacks in exact state
  order. The audited unchecked inventory falls from 37 to 36 declarations.

### Tests
- Added exact automatic-message timing, weighting, punctuation, stop, source-
  collision, CAT ownership/disconnect, refusal, and coordinator-path coverage;
  ownership guards for both migrated windows; and a checked-Sendable reporter
  guard. The complete suite passes (817 tests, one skipped, zero failures),
  and the Developer ID-signed Debug app builds and passes strict signature
  verification without connecting to or transmitting through a radio.

## [2026.0818_003] — 2026-08-18

### Added
- **Production host-keyed CW bridge (#66)** — independently held keyboard dot
  and dash actions (default `[` / `]`) now enter the deterministic sample-clock
  keyer through the single `TXCoordinator`. Only an authorized CW generation
  can raise MOX; its exact raised-cosine envelope drives both the dial-frequency
  carrier and a separately mixed sidetone. Generic PTT retains its continuous
  CW-carrier fallback, and mode/focus/disconnect/watchdog/protection exits reset
  logical paddles without bypassing the normal RF tail/drop path.
- **Controlled AM hardware source (#38)** — the Protocol 2 dummy-load harness
  can now generate a production-level unmodulated AM carrier or repeatable
  symmetric AM tone, validate carrier/sideband shape in the radio's own-signal
  capture, summarize keyed voltage/current/power telemetry, and perform a
  best-effort PA/PTT/RUN hard-off on normal exit, exception, or interruption.

### Tests
- Added exact external-CW-envelope and generic-PTT-fallback coverage plus a
  forced-release regression requiring a genuine all-up paddle edge before
  reauthorization. The complete suite passes (806 tests, one skipped, zero
  failures), the AM harness compiles, and the Developer ID-signed Debug app
  builds and passes strict signature verification.
- Live ANAN-7000DLE MkII validation on ANT 1 into a 1500 W dummy load compared
  an eight-second 3.885 MHz AM carrier with the same carrier at 75% / 700 Hz
  modulation. The external Powerwerx analyzer held the same 13.54 V minimum
  in both cases (9.56 A / 129.4 W carrier; 9.32 A / 126.1 W modulated), while
  the radio reported 1.00–1.04 SWR, zero packet errors, and the own-signal
  capture verified symmetric sidebands. This exonerates modulation-related
  supply sag as the watery-audio mechanism in #38; the radio's internal
  voltage AIN remains too noisy to substitute for an external analyzer.

## [2026.0818_002] — 2026-08-18

### Added
- **Traceable PA-current calibration evidence (#34)** — the opt-in TX
  telemetry CSV now records the radio's smoothed raw PA-current detector count
  beside the existing converted amperage. The local rigctl calibration
  interface exposes the same count as `PA_CURRENT_RAW`, so an external DC
  power-analyzer observation can be paired with detector evidence during a
  deliberately operator-controlled dummy-load pulse.

### Fixed
- **ANAN low-end PA-current calibration (#34)** — three measurement levels
  across four six-second, zero-error dummy-load pulses on the ANAN-7000DLE
  MkII paired median raw AIN counts with a Powerwerx inline DC analyzer. After
  subtracting the measured
  1.00 A receive-idle baseline, the retained points are 96→2.75 A,
  326→7.14 A, and 767→15.44 A. Their affine fit
  (`A = 0.01889990567958 × count + 0.9526707157`) has 0.019 A RMS residual,
  exposes the real keyed PA-bias load, and agrees through ~62 W RF instead of
  hiding or substantially under-reporting it. The existing 2.3 A trust floor
  still suppresses the positive intercept while receiving.
- Untouched legacy Orion2 profiles carrying the exact former default are
  upgraded and saved on activation. Operator-measured or edited profiles are
  never overwritten.

### Tests
- Extended rigctl telemetry coverage to pin the raw current-detector command,
  including its unavailable default and stable one-decimal wire format.
- Added the identity/firmware/path-bound Powerwerx CSV fixture, fit residual
  regression, runtime conversion coverage, and guarded legacy-profile
  migration coverage. The complete suite passes (804 tests, one skipped,
  zero failures), and the Developer ID-signed Debug app passes strict
  signature verification.

## [2026.0818_001] — 2026-08-18

### Added
- **Virtual Media Deck completion (#24)** — pads may now hold local audio,
  the audio track of a movie, an authorized embedded YouTube player, or a
  normal web link. YouTube URLs are normalized behind a provider boundary,
  preserve optional start/end points, report preparing/buffering/playing/
  paused/completed/error state, and never download or extract media.
- Media Deck now has global pause/resume, a live output meter, an activity
  and queue popover with bounded error history, source badges, pad
  duplication, restored page selection, and a persisted always-on-top pin.

### Changed
- STOP ALL now leaves every interrupted or queued pad in an explicit stopped
  state. Web playback is deliberately system-output-only; radio transmission
  remains in TX Controls' File source so ARM, manual PTT, and all
  `TXCoordinator` interlocks cannot be bypassed by a soundboard pad.
- Added `docs/MediaDeck.md` as the operator and safety reference for local,
  YouTube, and open-URL sources, routing, keyboard controls, and deck files.

### Tests
- Added provider tests for YouTube watch/share/shorts/embed URLs, timestamp
  normalization, invalid/unsafe URLs, and generic links, plus document
  migration and playback-lifecycle coverage. The focused Media Deck suite
  now contains 36 passing tests. The complete suite passes (800 tests, one
  skipped, zero failures), as does the signed Debug app build.

## [2026.0817_018] — 2026-08-17

### Fixed
- **Keychain-free notarization on the self-hosted release runner** — the
  signed job failed at `notarytool store-credentials`, which insists on
  writing to the default keychain and a headless launchd runner session
  cannot unlock it. The workflow now materializes the App Store Connect API
  key as a file, and `tools/release.sh` / `tools/make-dmg.sh` pass
  `--key/--key-id/--issuer` directly when `NOTARY_KEY_PATH`,
  `NOTARY_KEY_ID`, and `NOTARY_ISSUER_ID` are set, falling back to the
  local `NOTARY_PROFILE` keychain profile otherwise. The `always()` cleanup
  step now also removes the materialized key and certificate files.

## [2026.0817_017] — 2026-08-17

### Changed
- **Fully self-hosted release pipeline** — the signed release job now runs on
  the repository's own Apple-silicon runner instead of GitHub's metered
  `macos-26` image, so publication can never be blocked by hosted-runner
  billing. The signing/notarization secrets originate from the same machine,
  so the move adds no new exposure. Because the runner is persistent, the job
  now ends with an `always()` cleanup step that restores the user keychain
  search list and deletes the ephemeral release keychain. The self-hosted
  runner requires `NODE_EXTRA_CA_CERTS` pointing at the local TLS-inspection
  root CA in its `.env`, or Node-based actions (artifact upload) fail with
  "self-signed certificate in certificate chain" while git operations
  succeed. The `release` environment's deployment policy now allows `main`
  and `v*` tags — "protected branches only" silently rejected the
  tag-triggered publish path. `docs/Release.md` records all three findings.

## [2026.0817_016] — 2026-08-17

### Changed
- **Narrow primary-frequency ownership (#60)** — the VFO digit readout and
  flywheel now observe `FrequencyPresentationModel` plus `SkinCenter`, not
  `RadioState`. The adapter publishes only current frequency and effective
  tune step; weak actions preserve the facade-owned clamping, replay, pan/NCO,
  CAT, persistence, and band-memory behavior. Auto-step derivation is shared
  with the facade, and direct facade-observing view files fall from 17 to 16.

### Tests
- Added a source-level ownership guard covering both frequency controls. The
  complete suite passes (794 tests, one skipped, zero failures), as does the
  signed Debug app build, without connecting to a radio.

## [2026.0817_015] — 2026-08-17

### Changed
- **Narrow Sub Receiver ownership (#60)** — the standalone RX2 panadapter now
  observes `SubReceiverPresentationModel` rather than `RadioState`. Live/idle
  state derives from session and recording owners; VFOs, span, and passband
  derive from typed receiver configuration; display limits retain narrow
  publications; the renderer stays engine-owned; and tune/enable operations
  cross weak actions. Direct facade-observing view files fall from 18 to 17.
- **Shared channel-passband derivation (#60)** — USB, LSB, and symmetric-mode
  filter offsets now belong to `ReceiverConfiguration`, removing duplicate
  edge calculations from both the Sub Receiver overlay and `RadioState`.

### Tests
- Added regression coverage for channel-passband orientation across every
  mode family and a source-level ownership guard for the Sub Receiver window.
  The complete suite passes (793 tests, one skipped, zero failures), as does
  the signed Debug app build, without connecting to a radio.

## [2026.0817_014] — 2026-08-17

### Changed
- **Narrow Diversity settings ownership (#60)** — the synchronized dual-ADC
  settings section now observes `DiversityPresentationModel` and `SkinCenter`
  rather than the broad `RadioState` facade. The adapter publishes only
  enable, gain, and phase; mutations retain the facade-owned sub-receiver
  interlock, engine commands, and persistence. Direct facade-observing view
  files fall from 19 to 18.
- **Warning-free real-voice fixtures (#61)** — both AVAudioConverter test
  loaders now signal end-of-stream directly from a zero-length read instead
  of capturing a mutable non-Sendable cursor in the converter's Sendable
  callback. This removes both Swift 6 warnings without unchecked conformance
  or extra synchronization.

### Tests
- Added a source-level ownership guard for the Diversity settings section.
  The complete suite passes (791 tests, one skipped, zero failures) without
  Swift concurrency warnings, and the signed Debug app passes strict codesign
  verification without connecting to a radio.

## [2026.0817_013] — 2026-08-17

### Changed
- **Narrow audio-waterfall ownership (#60)** — the demodulated-audio
  mini-waterfall now observes `AudioWaterfallPresentationModel` rather than
  the broad `RadioState` facade. The adapter publishes only mode, derived
  passband, and manual-notch markers; retains the engine-owned renderer; and
  exposes one weak notch action. The shared passband calculation now belongs
  to typed `ReceiverConfiguration`, reducing direct facade-observing view
  files from 20 to 19 without changing DSP or radio behavior.

### Tests
- Added a source-level ownership guard that prevents the audio-waterfall leaf
  from regaining a `RadioState` dependency, plus typed passband coverage for
  every mode family. The complete suite passes (790 tests, one skipped, zero
  failures), as does the signed Debug app build, without connecting to a radio.

## [2026.0817_012] — 2026-08-17

### Changed
- **Compiler-visible Media Deck playback ownership (#61)** —
  `MediaClipSession` is now main-actor isolated instead of unchecked
  `Sendable`. Its AVAudioEngine render callback captures a dedicated checked-
  `Sendable` processor whose converter, one-shot input, overlap gate, and
  master volume share one `OSAllocatedUnfairLock` state. Unsafe channel
  pointers remain local to the nonescaping render callback, while completion,
  fades, playback state, and security-scoped lifetime stay on the main actor.
- **Cancellable fade lifecycle (#61)** — clip fades now use one owned
  main-actor task rather than a Foundation timer with a cross-executor
  completion capture. Stop/restart cancels the task deterministically. The
  unchecked declaration inventory falls from 38 to 37; locks/queues/timers/
  unsafe references remain 49/21/26/70.

### Tests
- Added a source-level isolation guard for the Media Deck session/render
  boundary. The complete suite passes (788 tests, one skipped, zero failures),
  as does the signed Debug app build, without connecting to a radio.

## [2026.0817_011] — 2026-08-17

### Changed
- **Durable Media Deck file references (#24)** — Finder drops and file-picker
  assignments now persist read-only security-scoped bookmarks alongside their
  readable fallback paths. Playback resolves the bookmark first, follows moved
  files, falls back safely for older/corrupt documents, refreshes stale paths
  and bookmark data, and retains scoped access for the complete AVAudioFile
  session lifetime. Relinking an existing missing pad preserves its identity
  and configuration.

### Tests
- Added deterministic coverage for bookmark resolution after a stale absolute
  path, corrupt-bookmark fallback, and missing-reference refusal. The complete
  suite passes (787 tests, one skipped, zero failures), as does the signed
  Debug app build, without connecting to a radio.

## [2026.0817_010] — 2026-08-17

### Changed
- **Narrow bandwidth-mode presentation (#60)** — the startup Full/VPN choice
  and the always-visible header toggle now observe a dedicated
  `BandwidthPresentationModel` instead of the full `RadioState`. The adapter
  publishes only the selected mode and prompt preference, forwards mutations
  through the existing facade, and leaves skin updates with `SkinCenter`.
  Direct broad-facade view consumers fall from 21 files to 20.

### Tests
- Added a source-level ownership guard that prevents the bandwidth leaf views
  from regaining a `RadioState` dependency. The complete suite passes (784
  tests, one skipped, zero failures), as does the signed Debug app build,
  without transmitting.

## [2026.0817_009] — 2026-08-17

### Added
- **Media Deck keyboard navigation (#24)** — arrow keys now move focus
  deterministically through the pad grid, skipping unassigned pads in perform
  mode while exposing every slot in edit mode. Previous/next page buttons and
  Command-[ / Command-] cycle pages with wraparound, completing a keyboard-only
  path alongside per-pad shortcuts and the existing STOP ALL command.

### Changed
- **Narrow Bandscope presentation (#60)** — the standalone raw-ADC Bandscope
  no longer observes `RadioState`. Its adapter publishes only connection state,
  wideband availability, VFO position, and preselector bypass while preserving
  the engine-owned renderer and existing tuning/lifecycle actions.
- **Compiler-visible WAV ownership (#61)** — `WavRecorder` now keeps its file
  handle, PCM buffer, counters, completion flag, and error state inside one
  `OSAllocatedUnfairLock` value and conforms to checked `Sendable`. The audited
  unchecked-declaration count falls from 39 to 38.

### Tests
- Added sparse-grid and page-wrap navigation tests, a Bandscope source-level
  ownership guard, and concurrent WAV append/header/sample-clamping tests. The
  complete suite passes (783 tests, one skipped, zero failures), as does the
  signed Debug app build, without transmitting.

## [2026.0817_008] — 2026-08-17

### Added
- **Media Deck keyboard workflow and accessibility (#24)** — pads may have
  window-scoped Command/Option/Control shortcuts, with duplicate, invalid, and
  reserved STOP ALL conflicts rejected in the editor. Perform-mode pads expose
  their shortcuts visually and now provide VoiceOver labels, state values, and
  action hints for idle, playing, paused, queued, missing, and failed clips.
- **CW sidetone oscillator contract (#66)** — the non-transmitting keyer core
  now owns an allocation-free oscillator whose sample clock continues through
  silence and whose amplitude uses the exact same attack/release envelope
  exported for a future RF owner.

### Changed
- **Narrow DX-cluster presentation boundary (#60)** — the DX Cluster window,
  rows, ticker, and waterfall overlay no longer observe `RadioState`. A narrow
  presentation adapter snapshots only their persisted configuration, station,
  receiver, logbook, and lookup inputs while `DXClusterRuntime` remains the
  sole owner of transient spot/status/filter state.

### Tests
- Added deterministic CW oscillator/envelope tests, Media Deck shortcut and
  compatibility tests, stable DX-node color coverage, and a source-level guard
  against restoring broad `RadioState` observation in the DX-cluster view.
  The complete suite passes (778 tests, one skipped, zero failures), as does
  the signed Debug app build, without transmitting.

## [2026.0817_007] — 2026-08-17

### Added
- **CW setup and virtual-radio integration (#66)** — TX Controls now exposes
  persisted straight/iambic mode, WPM, weighting, paddle swap, hang, and
  sidetone preferences. A repeat-safe keyboard/HID edge mapper and a strictly
  in-memory harness carry CW intent through the production `TXCoordinator`,
  proving authorization, refusal, tail, reset, and watchdog behavior without
  any engine, socket, MOX, or HPSDR protocol access.
- **Media Deck group queues (#24)** — grouped pads can now Interrupt, Queue,
  or Ignore when their group is busy. Queues are duplicate-free FIFO,
  cancellable, visibly numbered on pads, and advance after completion, stop,
  fade-out, or an unreadable queued clip.

### Changed
- **DX-cluster runtime ownership (#60)** — transient spots, node statuses,
  filters, WWV text, dedupe, cap, and expiry move into `DXClusterRuntime`.
  The cluster window, ticker, and waterfall overlay observe that narrow owner
  directly while `RadioState` retains temporary action/configuration adapters.
- **Discord gateway queue boundary (#61)** — callbacks are immutable after
  construction; dispatch events cross queues as `Data` and are decoded on the
  service queue. A pure lifecycle value now owns generation rejection,
  heartbeat acknowledgement, READY state, and capped reconnect backoff.

### Fixed
- **CW watchdog reauthorization** — a forced watchdog drop can no longer
  reauthorize while the physical paddle remains held; a genuine all-up edge is
  required before the next coordinator request.

### Tests
- Added four CW input/virtual-radio tests, three DX runtime tests, two Discord
  lifecycle tests, and four Media Deck queue/policy tests. The complete suite
  passes (771 tests, one skipped, zero failures), as does the full signed Debug
  app build, without transmitting.

## [2026.0817_006] — 2026-08-17

### Added
- **Coordinator-gated CW session contract (#66)** — added a non-transmitting
  handshake that withholds sample-clock keying until `TXCoordinator`
  authorizes it, produces one release after hang, forces immediate unkey on
  watchdog, and requires fresh authorization after reset/release. Keyer
  preferences now persist in the versioned transmitter snapshot with safe
  defaults for older v2 data; actual engine/MOX/protocol wiring remains a
  later hardware-gated milestone.

### Changed
- **Narrow CW/RTTY decoder windows (#60)** — the two auxiliary windows now
  observe `DecoderCenter` (and CW's narrow receiver mode) instead of the broad
  facade. `DecoderCenter` owns their bounded transcripts and CW speed, while a
  stateless action bridge preserves engine commands and persistence.
- **Compiler-enforced DX-cluster ownership (#61)** — `DXClusterClient` is now
  main-actor isolated; Network callbacks explicitly return to that owner and a
  pure generation gate ensures duplicate failure callbacks schedule only one
  reconnect. The concurrency audit falls to 39 unchecked declarations.

### Fixed
- **Decoder transcript append path** — CW, RTTY, and ALE text now enters its
  single domain owner exactly once and remains bounded, avoiding duplicate or
  independently published facade transcript state.

### Tests
- Added six coordinator/keyer session tests, backward-compatible keyer
  persistence coverage, transcript ownership/bounds tests, and deterministic
  DX-cluster reconnect-generation tests.

## [2026.0817_005] — 2026-08-17

### Added
- **Deterministic CW keyer core (#66)** — added a pure sample-clock engine for
  straight key and iambic A/B behavior, WPM and weighting, paddle swap,
  sidetone ramping, transmit-intent hang, a stuck-key watchdog, and immediate
  disconnect/reset unkeying. This milestone is deliberately disconnected from
  the radio, MOX, and protocol paths, so it cannot transmit on attached
  hardware until a later coordinator-routed integration.

### Changed
- **Three more narrow control leaves (#60)** — the Kp chip, S-meter renderer,
  and PSKReporter status now receive only their display values and tokens from
  their existing parent boundary instead of independently observing the full
  `RadioState` facade.
- **Compiler-enforced OAuth ownership (#61)** — the interactive Google OAuth
  flow is now main-actor isolated, with Network callbacks explicitly hopping
  to that owner. Its one-shot continuation no longer needs a class-wide
  `@unchecked Sendable` promise or an `NSLock`; the audit falls to 40 unchecked
  declarations and 49 lock constructions.

### Tests
- Added nine CW keyer regressions covering exact 48/96 kHz timing across
  arbitrary render blocks, weighting, squeeze alternation, iambic A/B release,
  paddle swap, bounded sidetone ramps, hang time, watchdog rearm, and reset.

## [2026.0817_004] — 2026-08-17

### Changed
- **Repository-scoped self-hosted CI** — ordinary CI, weekly extended gates,
  and no-secret release dry runs now target the dedicated Apple-silicon Mac
  runner instead of consuming hosted macOS minutes. Fork pull requests are
  excluded from the personal machine, persistent Xcode products are always
  unregistered and removed to prevent duplicate app sightings, and the
  secret-bearing signed release remains isolated on a disposable hosted
  runner.

## [2026.0817_003] — 2026-08-17

### Added
- **Traceable calibration hardware fixture (#65)** — retained the measured
  ANAN Orion MkII / Bird 43 forward-power sweep as an identity-, profile-,
  firmware-, source-log-, and path-bound CSV fixture. A new operator procedure
  covers dummy-load prerequisites, one-point-at-a-time capture, rejection of
  under-range/saturated evidence, residual review, export, and recovery while
  explicitly preserving the rule that calibration never keys automatically.

### Changed
- **Three narrower control views (#60)** — bookmark, keyboard-map, and
  waterfall-capture controls now receive only their displayed values and
  actions from `ControlBar` instead of independently observing the full
  `RadioState` facade. Direct root-facade view declarations fall from 62 to 59
  without changing persistence, navigation, sharing, or Discord behavior.
- **Compiler-enforced clip-player ownership (#61)** — `ClipPlayer` and its
  AVFoundation lifecycle are now main-actor isolated, with framework
  completions explicitly returning to that actor. This removes another
  `@unchecked Sendable` promise; the audited inventory falls from 42 to 41.

### Tests
- Added a known-measurement regression that imports the retained seven-point
  CSV and pins its identity, path, range, fitted coefficient, RMS residual,
  and maximum residual, plus explicit under-range and saturated-plateau
  rejection coverage. All 740 SwiftPM tests pass (one hardware benchmark
  skipped), and the signed Debug app builds without radio hardware or RF
  transmission.

## [2026.0817_002] — 2026-08-17

### Fixed
- **CAT two-tone/tune shutdown truth** — every unkey path now clears its
  specialized carrier flag before publishing the final rigctl snapshot. A
  `U TWOTONE 0`, `U TUNER 0`, disarm, or asynchronous RF-tail completion can
  no longer leave CAT reporting stale `PTT=1` / function-on state after the
  radio has returned to receive.
- **ANAN TX harness current telemetry** — `tools/p2_tx_test.py` now uses the
  same Orion MkII PA-current fit and 2.3 A trust floor as the app, and prints
  the raw current/voltage detector counts needed to finish issue #34's
  low-end calibration instead of presenting the obsolete current fit as fact.

### Tests
- Live-validated the ANAN ANT1 dummy-load two-tone diagnostic at 14.074 MHz,
  USB, and 3% drive. The 100 ms phosphor displayed the actual wire-IQ
  two-tone envelope, identified the audio-chain bypass, kept every fault lamp
  clear, and reported 0.01 V forward / 0.00 V reverse at this sub-calibration
  power level.
- Extended the rigctl function fixture through the `TWOTONE 0` transition.

## [2026.0817_001] — 2026-08-17

### Added
- **ANAN network configuration** — each idle Protocol 2 radio in the connect
  sheet now has a guarded Configure flow for selecting DHCP/link-local fallback
  or writing a validated static IPv4 address. The MAC-targeted v4.4 Set IP
  command is confirmed before it writes EEPROM, broadcasts only while
  discovery is active, and triggers bounded rescans as the radio changes
  address.
- **Operator FM controls and CTCSS (#66)** — the DSP popover now exposes
  separately remembered wide/narrow FM deviation, an off-by-default transmit
  CTCSS encoder with the standard 50-tone set, and received-tone detection.
  CTCSS is injected after speech shaping with reserved deviation headroom;
  receive detection requires two stable half-second windows and reports only
  state changes.

### Changed
- **Three more narrow view dependencies (#60)** — the FT8 heard-map button now
  observes `DecoderCenter`, Network Speakers observes `SkinCenter`, and About
  uses a refreshable support-info snapshot adapter. Direct `RadioState` view
  consumers fall from 28 to 25, avoiding unrelated redraws without changing
  window behavior.

### Fixed
- **TX-policy phantom range** — the compact TX editor no longer lets an
  operator confirm its displayed 0–54 MHz fallback while the typed range list
  is actually empty. Empty policies now say “Edit range” and disable
  confirmation; changing a range or IARU-region tag also clears the previous
  confirmation so the revised policy must be acknowledged explicitly.
- **Manual/unknown radio connection crash** — the RF-gain control now renders
  an inert fixed-gain slider for the conservative zero-width hardware profile
  instead of asking SwiftUI to normalize `0...0`, which trapped immediately
  after a manual connection. Profile changes clamp gain before publishing the
  new range, and app discovery once again retains the ANAN link-local fallback
  while adding the operator's last manual host.

### Tests
- Added byte-exact Protocol 2 Set IP fixtures for static addressing, DHCP,
  malformed MAC/IP input, and unsafe unicast destinations.
- Live-validated the ANAN Set IP flow on MAC `80:1F:12:6E:4C:81`: DHCP
  returned at its link-local fallback, static `169.254.76.129` restored, and
  both states rediscovered idle before a successful receive connection.
- Re-ran the independent ANAN ANT1 dummy-load harness at 29.600 MHz and low
  drive: zero stream sequence errors, 0.1–0.3 W forward, negligible reflected
  power, 1.00–1.05 SWR, correct sideband, and a clean forced unkey.
- Added a TX-policy regression fixture proving range/region edits invalidate
  prior confirmation and an empty displayed fallback cannot be confirmed.
- Added CTCSS configuration, tone acquisition/clear, adjacent-tone rejection,
  speech-only rejection, configurable-deviation, and TX injection fixtures.
  All 738 SwiftPM tests pass (one hardware benchmark skipped), and both
  unsigned Debug and Release app builds pass. A rebuilt Debug app also
  completes the formerly crashing manual/unknown-radio connection and presents
  its fixed RF gain as disabled, receive-only UI.

## [2026.0816_003] — 2026-08-16

### Added
- **Chat-aware Crab co-host (#54)** — in OAuth YouTube Live sessions the crab
  polls live chat and answers explicit viewer questions; in Discord it answers
  direct bot mentions in the configured text channel without requesting the
  privileged Message Content intent. YouTube replies refresh expired OAuth
  access tokens, skip pre-session backlog, and follow the API's polling pace.
  Discord and YouTube both ignore self-authored messages to prevent loops.
- **Public-chat safety boundary** — viewer questions run in a separate model
  conversation that resets after every message, use a reporting-only tool
  allowlist, and pass through bounded duplicate/global/per-viewer cooldown
  gates. Public text cannot tune, change settings, inspect private logs,
  transcripts, skeds, credentials, or contaminate the operator's conversation;
  accepted exchanges remain visible to the operator in Ask The Crab.

### Changed
- **Three more narrow view dependencies (#60)** — Software Update now observes
  only a two-property TX-safety adapter, while QSO Log and LoTW observe a
  bounded logbook/LoTW adapter plus their concrete activity service. All three
  read theme changes from `SkinCenter` and no longer observe `RadioState`,
  reducing direct root-facade view consumers from 31 to 28 without changing
  persistence, logging, export, update interlocks, or LoTW behavior.
- The Crab and YouTube settings explain that viewer-chat answers require
  Co-host mode and YouTube account/OAuth mode; pasted stream keys have no Data
  API identity and therefore cannot read chat.

### Tests
- Added pure fixtures for chat sanitization, question selection, bounded
  duplicate/cooldown behavior, the external AI-command allowlist, Discord
  mention parsing and gateway intents, and YouTube live-chat request/response
  parsing. All 728 SwiftPM tests pass (one hardware benchmark skipped), both
  unsigned Debug and Release app builds pass, the repository audit is clean,
  and every deterministic benchmark-smoke deadline passes.

## [2026.0816_002] — 2026-08-16

### Added
- **Active Band Scout (#54)** — Ask The Crab now performs a receive-only,
  time-of-day-ranked sweep across seven representative HF CW/digital stops,
  dwells with OmniSkimmer and RF Vision, ranks sustained signals by analyzer
  evidence and SNR, and returns exact tune-to offers. The sweep refuses armed
  TX, recording, replay/time-shift, and sub-RX states; cancellation and normal
  completion restore the original VFO, center, display pan, mode, filter, CAT
  mirror, and analyzer-enable choices without ever touching the TX frequency.

### Changed
- **YouTube view ownership (#60)** — the YouTube Live window now observes its
  narrow `YouTubeLiveService` directly and reads chrome from `SkinCenter`, so
  broadcast status, diagnostics, and configuration changes no longer require
  the 7,000-line `RadioState` compatibility facade as a view dependency.
- **Release automation closeout evidence (#63)** — all seven protected
  environment secret names are configured, the hosted no-secret release dry
  run produced and uploaded its exact asset layout, and the public
  `2026.0816_001` DMG independently passed checksums, strict deep Developer ID
  verification, Team ID validation, Gatekeeper's notarized assessment, and
  stapler validation.

### Tests
- Band Scout fixtures pin day/night stop selection, radio tuning-range
  filtering, analyzer-evidence ranking, exact tune offers, and the no-signal
  DX-cluster fallback. All 721 SwiftPM tests pass (one hardware benchmark
  skipped), both unsigned Debug and Release app builds pass, the repository
  audit is clean, and every benchmark-smoke deadline passes.

## [2026.0816_001] — 2026-08-16

### Fixed
- **CI flake: `testRegionTimesBackOutTheTimeShift` timeout** — the test
  pushed all 40 spectrum rows in one up-front burst. On a slow hosted
  runner the engine's first drain could cover only the tracker's warm-up
  rows, publish an empty snapshot, and close the 0.25 s publish gate;
  with no further rows the confirmed region never published and the
  5-second wait timed out (two red runs on 2026-08-15). The test now
  streams rows until the region publishes, matching the live spectrum
  tee, whose continuous ~30 rows/s cadence is what keeps the gate
  reopening in production. Engine behavior is unchanged.

## [2026.0815_005] — 2026-08-15

### Added
- **Actual-IQ two-tone scope (#39)** — TX Meters now switches to a 100 ms
  envelope trace tapped from the complex IQ that the internal 700 + 1900 Hz
  source delivers to the protocol packetizer. The face explicitly labels the
  source as wire IQ and the coach states that the clean RF generator bypasses
  the microphone, audio processing, limiter, and audio-chain IMD analyzer.
  The fixed lock-free SPSC tap drops optional diagnostic bins instead of ever
  delaying the radio queue.

### Changed
- **One release app, one development app** — Xcode Debug products are now
  named `HermitSDR Dev` with bundle id `com.hermitsdr.app.debug`; LaunchServices
  can no longer register DerivedData as a second installed HermitSDR. Debug
  builds skip automatic update checks and cannot self-install over their build
  artifact, while the signed release keeps its canonical name/id and continues
  to replace its running bundle in place. Local release/dry-run verification
  now builds in temporary DerivedData, unregisters its canonical-name product,
  and removes all staging directories on exit.
- **YouTube session cleanup** — OAuth cancellation now closes its loopback
  listener immediately, and every OAuth session deletes its temporary
  `liveStream` resource after completion. Cancelling during setup also deletes
  any stream/broadcast already created. Stop/failure finalization blocks a new
  start until the exact prior broadcast has been completed (or an unstarted one
  deleted), preventing a quick restart from completing the new broadcast.
- **YouTube startup recovery** — HermitSDR no longer calls a stream live merely
  because RTMP accepted the publish command. It waits for a real H.264 access
  unit, polls the OAuth stream's ingest/health and broadcast lifecycle, surfaces
  YouTube configuration errors, explicitly advances a stuck ready broadcast
  after ingest becomes active, and confirms LIVE only when viewers can watch.
  Transient startup failures retry the same bound ingest up to twice with
  backoff, preserving the broadcast URL and avoiding duplicate Studio events.
  OAuth streams use YouTube's recommended resolution/frame-rate auto-detection
  so an aspect-preserved app window cannot conflict with a fixed CDN profile
  and remain stuck on Preparing Stream.
- **Discord view ownership (#60)** — the Discord settings window now observes
  `IntegrationCenter` instead of the whole `RadioState` facade. Persisted
  configuration, ephemeral Keychain-loaded credential buffers, connection and
  voice status, directory results, and the bounded diagnostics log have one
  domain owner; UI commands retain the established persistence and service
  lifecycle bridge.
- **Hosted CI stabilization (#63)** — the RF Vision historical-timestamp test
  can force its deterministic CPU mask instead of racing first-use Metal
  pipeline compilation on shared macOS runners. A documentation-consistency
  test now pins the scheduled Address/Thread Sanitizer virtual-radio jobs,
  benchmark and repository audits, release dry run, protected environment,
  and complete seven-secret release contract already present in the workflows.

### Fixed
- **YouTube quality selection** now constrains the actual ScreenCaptureKit
  encoder dimensions (360p/480p/720p/1080p, aspect-preserving and even-sized)
  instead of changing only the Data API declaration while always capturing at
  the old near-1080p size. An AAC-converter initialization failure now stops
  the session instead of falsely reporting a 128 kbps audio stream.
- **YouTube OAuth reliability/security** — the callback listener is explicitly
  loopback-only, accumulates fragmented HTTP requests through the header
  terminator, rejects wrong-state callbacks without aborting the real browser
  flow, escapes browser error text, and accepts only one token exchange.
- **YouTube real-time fan-out** — AAC and caption input buffers now use the
  fixed-capacity FIFO rather than `Array.removeFirst` compaction on the DSP
  audio callback; overflow remains bounded and AAC timestamps still account
  for dropped wall time.
- RTMP ingest parsing rejects malformed/out-of-range ports and credentials and
  correctly handles bracketed IPv6 hosts. Transcript filenames are sanitized
  and bounded, writes are atomic, and a filesystem failure is reported instead
  of logging a false success.

### Tests
- Focused coverage drains and grades the synthesized two-tone wire envelope,
  proves Discord credentials never enter persisted integration configuration,
  caps the Discord diagnostic log at 200 entries, and exercises the previously
  flaky RF Vision timestamp contract in milliseconds on the CPU path.
- 56 focused YouTube/update tests pin capture geometry, resource-delete
  requests, safe transcript filenames, strict RTMP endpoint parsing, and the
  invariant that Debug and Release products have distinct identities.
- The reviewed concurrency inventory advances from 41 to 42 unchecked types
  and from 69 to 70 unsafe references for the fixed-storage TX diagnostic tap;
  lock, queue, and timer counts remain 50, 21, and 26.
- The complete SwiftPM suite passes 717 tests with 0 failures and the one
  intentionally skipped opt-in benchmark; unsigned Debug and Release app
  builds also succeed, and the repository dependency/license/workflow/secret
  audit is clean.

## [2026.0815_004] — 2026-08-15

### Added
- **PureSignal Phase 1 PA characterization (#51)** — ANAN paired feedback now
  feeds a capture-only PA Linearity instrument with fractional loop-delay and
  correlation estimates, small-signal gain/phase, binned AM–AM and AM–PM
  curves, and RF-domain IMD3/SFDR when a credible two-tone is present. The
  analyzer produces observations only; no correction coefficients exist or
  enter the transmit path.

### Changed
- **Narrower transmitter diagnostics ownership (#60)** — the packet-rate
  PureSignal capture monitor has left `RadioEngine` for a dedicated bounded
  service. Borrowed protocol arrays are copied only into one fixed 8,192-pair
  bank, heavy analysis runs at most twice per second on its own queue, and an
  occupied bank drops optional analysis samples instead of blocking radio
  delivery. Level telemetry remains bounded to 10 updates per second.
- TX Controls links directly to the new instrument, Tools exposes it beside
  TX Meters, and the audio-chain IMD tooltip now distinguishes its post-limiter
  measurement from ANAN PA/RF feedback analysis.

### Tests
- Deterministic analyzer coverage pins fractional delay, complex gain/phase,
  visible AM–AM compression and AM–PM rotation, and a bin-centered two-tone
  with 30 dBc injected third-order products.
- The documented unchecked-Sendable inventory baseline advances from 40 to 41
  for the independently synchronized PureSignal service.
- The full SwiftPM suite passes 705 tests with 0 failures and the one
  intentionally skipped opt-in benchmark; the Developer-ID-signed Debug app
  also passes strict deep signature verification.
- Approved ANAN-7000DLE MkII ANT1 dummy-load validation at 14.074 MHz USB and
  3% drive captured 130,512 paired frames. Phase 1 reported 1.000 correlation,
  0.03-sample (0.15 µs) loop delay, -31.0 dB / -137.2° small-signal gain,
  and 48.8 dBc RF IMD3/SFDR, with visually linear AM–AM and flat AM–PM curves.
  Unkey/disarm returned forward and reverse readings to 0.00 V.
- The same live run leaves #39 open: TX Meters continued to label the source
  `MIC METERS IDLE` and showed an empty phosphor trace while the two-tone was
  active, so the requested live pre/post-limiter scope proof is not yet met.

## [2026.0815_003] — 2026-08-15

### Changed
- **WSJT-X end-to-end closeout (#8)** — the documented digital-mode contract is
  now backed by a final SquareSDR own-receiver check, and the setup guide no
  longer lists hardware validation as outstanding.

### Tests
- Live SquareSDR dummy-load validation at 14.074 MHz USB completed a
  `WU1T TEST` FT8 transmission through WSJT-X 2.7, Hamlib NET rigctl, CAT PTT,
  BlackHole 2ch, and HermitSDR's Digital profile. At 3% drive the continuously
  streaming receiver showed one narrow FT8 trace consistent with the protocol's
  approximately 50 Hz occupied width at the intended 1500 Hz audio offset
  (14.0755 MHz), peaking at S9+30 / -42 dBm with 1.0 SWR and no reverse
  indication. WSJT-X logged the 10:17:30 UTC cycle, then HermitSDR was
  explicitly unkeyed and disarmed; a later WSJT-X software-only queued cycle
  occurred after ARM was off and therefore produced no RF.
- `DocsConsistencyTests` confirms the release number remains synchronized
  across the Xcode project, README, and changelog.

## [2026.0815_002] — 2026-08-15

### Changed
- **Real-time performance closeout (#62)** — the measured callback contract
  now records cadence, deadlines, ownership, overload behavior, and the
  benchmark-backed transient-storage exceptions for every packet, DSP, audio,
  spectrum, skimmer, and GPU boundary. The audio-render support snapshot now
  includes ring fill high-water and producer-overrun sample counts without
  adding work to the CoreAudio callback.

### Tests
- The complete 30-scenario Apple M4 Pro release benchmark is retained as the
  issue-closeout report under `docs/performance/`: every deadline passes,
  29 paths return to zero live allocator growth, and the only retained
  exception is the documented 640-byte Metal RF Vision framework block.
  Focused diagnostics tests pin audio drop and queue-high-water formatting in
  Copy System Information. The full regression suite completes 702 tests with
  no failures and one intentional benchmark skip; the Developer ID-signed
  Debug app build and strict deep signature verification both succeed.

## [2026.0815_001] — 2026-08-15

### Added
- **ANAN PureSignal Phase 0 capture (#51)** — Protocol 2 can opt into a
  session-scoped, keyed-only pair of synchronous 192 kHz/24-bit streams: DDC0
  captures the internal PA-feedback sample routed to ADC0 and DDC1 captures
  the firmware's DAC/TX reference. The TX panel exposes ANAN-only capture and
  0–31 dB feedback-attenuation controls plus bounded feedback/reference level
  telemetry. Capture is off by default, restores the normal receive DDC layout
  after unkey and protection trips, and deliberately performs no predistortion
  correction in this phase.

### Fixed
- **Keychain-safe startup** — enabled Discord integrations now load their
  credentials off the main actor, and all in-process Keychain operations are
  serialized. A Discord restore can no longer race the lifecycle high-water
  check and leave HermitSDR running without ever creating its first window.
- **WSJT-X CAT handshake (#8)** — the built-in NET rigctl server now returns
  the bare integer Hamlib expects for `\chk_vfo` and acknowledges `q` before
  closing the socket, allowing WSJT-X Test CAT/PTT and Tune to complete the
  real end-to-end handshake instead of timing out during setup.
- **WSJT-X CAT PTT capability (#8)** — rigctl `\dump_state` now advertises
  protocol 1, the connected radio's real TX frequency range, and
  `RIG_PTT_RIG_MICDATA`. Current Hamlib clients can now discover the explicit
  CAT PTT port and send `T` for Test PTT and normal digital transmit.

### Tests
- The focused Protocol 2 fixture verifies the PureSignal DDC assignments,
  synchronized paired-IQ dispatch, Alex routing, attenuation, and receive-path
  restoration without connecting a radio or producing RF.
- The full regression suite completes 702 tests with no failures and one
  intentional benchmark skip. Focused rigctl coverage verifies the protocol-1
  CAT PTT capability block and the connected radio's advertised TX range. The
  final Developer ID-signed Debug app build and strict deep signature check
  both succeed.
- Live SquareSDR dummy-load validation at 14.074 MHz USB confirms WSJT-X 2.7
  Test CAT, CAT PTT, a three-second Tune, and one complete 13.9-second FT8
  free-text cycle end to end through BlackHole 2ch. At 3% drive the Tune
  measured 0.15 V forward, 0.00 V reverse, and 1.0 SWR; the TX meters captured
  the waveform with no clip, flat-top, overdrive, or underrun flags. The radio
  was explicitly unkeyed and disarmed after the test.
- Live ANAN-7000DLE MK2 dummy-load validation on ANT1 at 14.074 MHz USB and
  3% drive confirms Phase 0's keyed paired-IQ path. A brief two-tone capture at
  31 dB feedback attenuation retained 7,290 paired frames; feedback measured
  -77.8 dBFS RMS / -74.7 dBFS peak and reference measured -13.7 dBFS RMS /
  -10.7 dBFS peak. Forward/reverse detector readings were 0.01/0.00 V, and
  the capture unkeyed cleanly before the radio was explicitly disarmed.
  Automated fixtures separately pin restoration of the normal receive layout.

## [2026.0814_002] — 2026-08-14

### Changed
- **Narrow runtime statistics owner (#60)** — one-second packet, byte,
  sequence-error, CPU, GPU, and GPU-frame telemetry now belongs to a dedicated
  main-actor observable model. The status bar observes it directly, so routine
  statistics sampling no longer invalidates every `RadioState` observer.
- **Compiler-visible AI-provider state (#61)** — Claude conversation history,
  generation, and API-key state plus Foundation Models session/tool/budget
  state now live behind `OSAllocatedUnfairLock`. Neither provider needs a
  class-wide `@unchecked Sendable` promise, and no protected state is held
  across an awaited model request. The inventory falls from 42 to 40 unchecked
  declarations while retaining 48 visible lock constructions.
- **Borrowed TX IQ output (#62)** — the Protocol 1 and 2 connection queues own
  reusable 63- and 60-sample I/Q scratch arrays and lend them to TXChain for
  in-place voice, tune, two-tone, CW, starvation, and unkey-tail output. Live
  packet pacing no longer creates a new output tuple and two arrays per packet;
  the owned-array API remains available only for tests and non-hot callers.

### Tests
- The focused runtime-statistics, borrowed-output, and protocol lifecycle set
  completes 25 tests with no failures. The full suite completes 698 tests with
  no failures and one intentional benchmark skip. The Apple M4 Pro release
  matrix meets all 30 deadlines; every TX scenario reports zero live allocator
  growth after warm-up, with voice at 160.333 µs p99 and key/unkey tail at
  97.291 µs p99. The unsigned Debug app build and complete release dry-run
  packaging both succeed. No radio was connected and no RF was emitted.

## [2026.0814_001] — 2026-08-14

### Changed
- **Clublog acceptance closeout (#48)** — live most-wanted downloads are now
  explicitly opt-in from the DX Cluster window and persist that choice. Turning
  the service off cancels an in-flight refresh, removes the live overlay, and
  immediately restores the bundled offline ranking; cached data remains
  available for the next opt-in enable. The existing weekly atomic cache,
  current-rank overlay, and authoritative full-call/longest-prefix DXCC mapping
  retain their offline fallbacks.
- **RF Vision acceptance closeout (#14)** — the release performance matrix now
  measures a complete 2,048-bin RF Vision mask-and-track row against its 30 Hz
  cadence budget. Each Metal row drains its own autorelease pool so a long
  analysis batch does not retain command objects until the outer dispatch work
  item finishes.
- **Release-secret readiness (#63)** — the protected signed-release job now
  validates all seven required secret names before decoding or importing any
  credential and reports only missing names. Release documentation fixes the
  inventory count and records the non-leaking preflight behavior. Repository-
  side CI, extended gates, dry-run packaging, and release automation are
  complete; hosted signing remains gated on configuring the environment
  secrets and proving one real signed release.

### Tests
- Clublog/DXCC and RF Vision acceptance fixtures complete 33 focused tests with
  no failures. The full suite completes 694 tests with no failures and one
  intentional benchmark skip; the unsigned Debug app build and complete release
  dry-run packaging both succeed. On the Apple M4 Pro, all 30 release scenarios
  meet their deadlines with zero live allocator growth; RF Vision Metal analysis
  is 564.542 µs p99 against a 33,333 µs row budget. No radio was connected and
  no RF was emitted.

## [2026.0813_007] — 2026-08-13

### Changed
- **Independent PSKReporter lifecycle (#60)** — `IntegrationCenter` now owns
  a main-actor `PSKReporterService`; decoded spots and station configuration no
  longer route through `RadioEngine`, and the settings status observes the
  narrow service directly. Upload DNS/socket work remains off-main, while a
  generation rejects results that finish after disable or reconfiguration.
- **Compiler-visible integration/audio synchronization (#61)** —
  `PSKReporterClient` is main-actor isolated and uses a cancellable task rather
  than an unchecked class, lock, private queue, and dispatch timer. Audio
  fanout and TQSL pipe draining now encapsulate mutable state in
  `OSAllocatedUnfairLock`, removing two more class-wide unchecked promises.
  The inventory falls from 45 to 42 `@unchecked Sendable` declarations, 49 to
  48 lock constructions, 20 to 19 queues, and 27 to 26 timers.
- **Allocation-stable TX queues (#62)** — a fixed-capacity paired I/Q FIFO now
  backs the TX output ring, and bounded Float FIFOs back pre/post scope and IMD
  windows. The monitor null-test uses cursor-based streaming storage. Normal
  TX feed/pull no longer grows arrays or periodically compacts consumed
  prefixes with `removeFirst`; overflow retains the newest bounded samples.

### Tests
- Added wrap/overflow/pairing tests for the complex FIFO and single-sample/
  snapshot tests for the Float FIFO. A local Thread Sanitizer run completed 28
  lifecycle/configuration tests with 20 stress iterations and no races or
  failures. The Apple M4 Pro release matrix meets all 29 deadlines with zero
  live allocator growth in every scenario: voice TX is 92.875 µs p99,
  key/unkey tail is 119.208 µs, 1.536 MHz RX is 247.042 µs, and the combined
  load is 328.583 µs. The unsigned Debug app build succeeds. No radio was
  connected and no RF was emitted.

## [2026.0813_006] — 2026-08-13

### Changed
- **Narrow domain views (#60)** — the Tuning Device, Decoder Activity, and
  Stations Heard windows now observe `IntegrationCenter` or `DecoderCenter`
  directly instead of invalidating on every `RadioState` change. Time-machine
  and bookmark controls likewise observe recording/decoder state directly and
  use a stateless action bridge for facade-owned effects. Tuning-device runtime,
  learning, and mapping state now have one owner in `IntegrationCenter`.
- **Deterministic async finalization (#61)** — audio configuration restarts use
  a tested rolling-window breaker that stays latched until an explicit reset.
  LoTW refreshes cancel their transport and reject late transport/cache
  completions by generation. Application shutdown now stops integrations and
  discovery without restarting discovery, while the settings mirror removes
  its observer, drains any in-flight export, and writes one authoritative final
  snapshot.
- **TX/audio performance matrix (#62)** — the release harness now covers TX
  voice, tune, two-tone, and CW production, key/unkey tail transition,
  Protocol 2 60-to-240-sample TX upsampling, audio callback sizes from 64 to
  1,024 frames, and deterministic Protocol 2/audio jitter-loss schedules.

### Tests
- Added tuning mapping/learning ownership and LoTW cancellation tests plus
  restart-window storm/reset coverage and 250 rapid voice key/tail/re-key
  cycles with finite, bounded IQ. The Apple M4 Pro release report meets all
  29 deadlines: voice TX is 85.541 µs p99, key/unkey tail is 124.708 µs,
  Protocol 2 TX upsampling is 3.292 µs, and the 1,024-frame audio callback is
  6.167 µs p99. Every scenario has zero live-block growth; 28 also have zero
  live-byte growth, while the stateful tail fixture retains 5,120 bytes after
  warm-up. The Debug suite completes 691 tests with one opt-in benchmark skip
  and zero failures, and the unsigned Debug app build succeeds. No radio was
  connected and no RF was emitted.

## [2026.0813_005] — 2026-08-13

### Changed
- **Integration configuration owner (#60)** — `IntegrationCenter` now owns
  CAT listener intent, Discord routing/notification selection, tuning-device
  lifecycle settings, DX-cluster connections/ticker state, and LoTW display
  preferences. Typed lifecycle commands cross to the existing concrete service
  adapter while `RadioState` keeps compatible bindings and legacy preference
  keys without retaining a second configuration copy. Credentials remain in
  Keychain and are intentionally absent from the model.
- **Extended lifecycle sanitizer matrix (#61)** — the scheduled Address/Thread
  Sanitizer job now repeats Protocol 1 and 2 reconnects while changing sample
  rates, receiver counts, diversity, wideband, TX state, and callback
  generations. Replay and recording start/stop cycles and concurrent DSP
  reconfiguration run in the same extended gate; iteration count is bounded
  and configurable for local reproduction.
- **Complete release performance matrix (#62)** — the deterministic harness
  now measures P1 one/two-receiver decode, P2 normal/diversity decode, 5 ms RX
  blocks at every supported 48–1536 kHz rate, and a combined P2 decode +
  384 kHz RX + IQ-history + OmniSkimmer workload. Resource-budget tests cover
  every rate, receiver count, preset, and pressure level and require either a
  bounded fit or an explicit degradation/overage report.

### Tests
- Added focused `IntegrationCenter` transition/restore tests and lifecycle,
  replay, recording, and budget-matrix stress. The Debug suite completed 686
  tests with zero failures (the one opt-in release benchmark was skipped there
  and run separately), along with a successful unsigned Debug app build and
  focused TSan run. The Apple M4 Pro release report
  meets all 17 deadlines: 1.536 MHz RX is 373.875 µs p99 against 5 ms and the
  combined workload is 239.542 µs p99 against 10 ms, both with zero live
  allocator growth after warm-up. No radio was connected and no RF was emitted.

## [2026.0813_004] — 2026-08-13

### Changed
- **OmniSkimmer channelizer framing (#62)** — CPU and Metal channelizers now
  retain input history in `StreamingFloatBuffer` rings and consume prefixes
  without `Array.removeFirst`. Persistent linear/interleaved staging buffers
  preserve CPU/GPU output equivalence while steady fixed-cadence storage is
  reused after warm-up.
- **Sendable stream callbacks (#61)** — Protocol 1, Protocol 2, UDP transport,
  replay IQ, wideband, TX-IQ, and lifecycle callback contracts are explicitly
  `@Sendable`. `RadioEngine` now supplies sendable handlers, keeps ADC overflow
  edge state atomic, and treats the wideband FFT as queue-owned.
- **Decoder configuration owner (#60)** — `DecoderCenter` now exclusively owns
  SSTV, WEFAX, CW, RTTY, and ALE enablement/configuration, including session-only
  ALE scan intent. Typed commands adapt those transitions to decoder engines
  and scanner infrastructure while `RadioState` keeps compatible bindings and
  legacy preference keys without retaining duplicate state.

### Tests
- Added fixed-cadence CPU-channelizer storage reuse, 64-way callback replacement
  and disconnect/replay lifecycle stress, and decoder configuration/command
  transition coverage. The unsigned Debug app build, focused TSan callback
  runs, 670 executed non-documentation tests, and all eight documentation/
  version consistency tests pass (the opt-in benchmark skip is run separately
  in release).
  The Apple M4 Pro release benchmark meets all nine deadlines; the new 4,800-
  sample CPU channelizer scenario reports 144.417 µs p99 and zero live allocator
  growth after warm-up. No radio was connected and no RF was emitted.

## [2026.0813_003] — 2026-08-13

### Added
- **Recording domain owner (#60)** — `RecordingModel` now exclusively owns
  IQ/WAV recording state, elapsed-time polling, time-shift/history status,
  replay identity, and restoration of the live sample rate. Engine operations
  cross a narrow port and failures return as typed effects while `RadioState`
  remains a compatibility facade.
- **Atomic callback epochs (#61)** — connection, main-RX, and sub-RX callbacks
  capture lock-free generation tokens. Disconnects and DSP replacement reject
  late IQ, audio, spectrum, decoder, meter, protection, and wideband delivery
  from superseded sessions without blocking a real-time queue.

### Changed
- **Capacity-stable DSP framing (#62)** — FIR decimation, overlap-save channel
  filtering, the audio spectrum, spectral NR, RX RNNoise, and TX mic RNNoise
  now consume a reusable grow-on-demand float ring. Steady-state framing no
  longer shifts an `Array` prefix; fixed-cadence storage remains stable after
  warm-up without dropping samples.
- The release benchmark now covers a 1.536 MHz FIR block, 12 kHz spectral-NR
  cadence, and the reusable 480-sample framer in addition to packet, RX/TX,
  and bounded-mix paths.

### Tests
- Added recording lifecycle/failure/replay tests, sequential and concurrent
  generation-gate checks, and ring wrap/growth/10,000-cycle reuse coverage.
  Focused DSP tests and an unsigned Debug app build pass. The Apple M4 Pro
  release benchmark meets all eight deadlines; all three new scenarios report
  zero live allocator growth after warm-up. No radio was connected and no RF
  was emitted.

## [2026.0813_002] — 2026-08-13

### Added
- **Decoder domain owner (#60)** — `DecoderCenter` now independently owns
  live/recent decoder sessions, replay-safe time-machine bookmarks, and the
  bounded FT8/FT4 heard-grid map. Engine and integration side effects cross
  the boundary as typed values while `RadioState` remains a compatibility
  facade for existing views.
- **Block-boundary configuration mailbox (#61)** — RX retune, attenuation,
  squelch/overload thresholds, and TX mic gain publish immutable latest-value
  snapshots. The packet/mic owner copies the newest version at a block
  boundary instead of making UI setters wait behind a multi-millisecond DSP
  pass.

### Changed
- **Reusable protocol conversion storage (#62)** — live Protocol 1 and 2 IQ
  decoding now writes into queue-confined, capacity-stable arrays borrowed by
  synchronous callbacks. P1 no longer builds four fresh float arrays per EP6
  packet; P2 no longer creates a new I/Q pair per DDC packet, and diversity
  combines directly into the reusable output. Wideband storage is reserved
  to its fixed frame size at connection construction.
- The real-time benchmark now measures the production reusable P1/P2 decode
  APIs rather than compatibility helpers that intentionally return owned
  arrays.

### Tests
- Added DecoderCenter lifecycle/stamp/bookmark/heard-data tests, reusable
  buffer capacity/orientation/diversity checks, and a TSan-ready concurrent
  reconfigure/process stress scenario. Virtual-radio lifecycle coverage
  passes without connecting to hardware or emitting RF. The final Apple M4
  Pro release benchmark meets all five deadlines with zero live allocator
  growth in both reusable packet decoders.

## [2026.0813_001] — 2026-08-13

### Added
- **Evidence-based audio doctor (#54)** — Ask The Crab's `fix_my_audio` tool
  now interprets silence/quiet, hiss, whine, boomy, harsh, and hollow
  complaints. A live audio-spectrum observation reports a prominent tone's
  frequency and floor-relative level; an approved whine fix adds one
  idempotent manual notch, while complaint-specific NR/EQ A/B fixes remain
  explicit and reversible.
- **Bounded FIFO benchmark (#62)** — the opt-in release harness now measures a
  120-sample append/mix/consume cycle against a 100 µs p99 deadline.

### Changed
- **Bounded real-time queues (#62)** — spectrum overlap, sub-receiver audio,
  TX monitor, and media-deck mixing now use fixed-capacity head-cursor FIFOs.
  Steady-state consumption no longer performs `Array.removeFirst` compaction;
  overflow keeps the newest samples within each queue's explicit latency cap.
- **Complete transmitter state ownership (#60)** — `TransmitterModel` v2 now
  exclusively owns all persisted TX user configuration: safety policy,
  antenna/drive, mic/profile/source/file/monitor settings, EQ/effects, and the
  complete processing rack. v1 and individual defaults migrate once, the v2
  snapshot is authoritative, and ephemeral ARM/PTT/TUNE/tail/playback/meter
  state remains outside persistence.

### Tests
- Added ring wrap/overflow/order tests, an Apple M4 Pro bounded-FIFO baseline,
  complaint/tone-evidence fixtures, and v1/legacy/full-v2 transmitter
  migration and validation coverage. Focused Swift tests and a signed Debug
  app build pass without connecting to a radio or emitting RF.

## [2026.0812_009] — 2026-08-12

### Added
- **Operational real-time diagnostics (#62)** — Instruments signposts and
  lock-free counters now cover Protocol 1/2 decode, RX DSP, TX feed/pull,
  CoreAudio capture/render, spectrum, OmniSkimmer, and Metal submission.
  Support information reports sample counts, average/maximum latency,
  deadline misses, drops, underruns, and queue high-water marks without
  formatting or taking a telemetry lock on a real-time path.
- **Debug lock-order enforcement (#61)** — the one permitted nested order,
  `TXChain.lock` then `TXChain.ringLock`, now uses ranked locks that trap on
  inversion, recursion, or non-LIFO release in Debug builds while preserving
  plain `NSLock` behavior in Release.

### Changed
- **Transmitter state ownership (#60)** — `TransmitterModel` now exclusively
  owns the versioned SWR-protection and operator-policy snapshot, migrates the
  legacy defaults, and builds the immutable policy consumed by
  `TXCoordinator`. `RadioState` remains an observing compatibility facade;
  ARM, PTT, TUNE, trip, and tail state still cannot persist.
- **Concurrency inventory (#61)** — replacing TXChain's two independently
  constructed locks with the ranked wrapper reduces source lock constructions
  from 48 to 47; cross-component nested locks remain forbidden.

### Tests
- Added deterministic counter/summary/deadline tests, transmitter migration,
  ownership, and coordinator-policy tests, plus positive and adversarial
  lock-order policy coverage. Focused tests and the unsigned Debug app build
  validate the new paths without connected-radio or RF-emission claims.

## [2026.0812_008] — 2026-08-12

### Added
- **Deterministic real-time benchmark (#62)** — added an opt-in release
  harness for Protocol 1/2 packet decode plus 192 kHz RX and 48 kHz TX DSP
  blocks. JSON reports capture p50/p95/p99/max timing, CPU time, post-warm-up
  allocator growth, and enforced p99 deadlines; the first Apple M4 Pro
  baseline and methodology are documented in `docs/RealTimePerformance.md`.
- **Typed receiver ownership (#60)** — `ReceiverModel` now exclusively owns
  versioned VFO, mode/filter, rate/zoom, gain/attenuation/antenna, split,
  RIT, and XIT configuration plus transient tuning geometry. Existing
  `RadioState` properties remain an observing compatibility facade and legacy
  defaults migrate into the typed snapshot.

### Changed
- **Adaptive RF Vision workload (#14)** — resource presets now cap optional
  RF Vision analysis at 10/20/30 rows per second, falling with memory pressure
  without changing live RX or TX. Admission uses monotonic arrival time while
  replay age remains the detection timestamp; UI/support diagnostics separate
  policy shedding, queue overflow, and processing failures.
- **CI benchmark smoke (#62)** — the smoke script runs packet/resource tests
  and the real-time benchmark in release mode, requires a non-empty JSON
  report, and excludes compilation time from the deadline window.

### Tests
- Added receiver snapshot migration/validation/ownership tests, deterministic
  RF Vision cadence and pressure-policy coverage, and four opt-in percentile
  benchmark scenarios. Debug and release app builds plus the full Swift test
  suite validate the compatibility facade without connected-radio claims.

## [2026.0812_007] — 2026-08-12

### Added
- **Guided calibration fitting (#65)** — CAL PROFILE now captures operator-
  approved forward-power and PA-current points without controlling PTT,
  rejects invalid/duplicate/non-monotonic evidence, fits the production
  detector models, and displays RMS/maximum residuals before the operator
  applies them. Raw points round-trip through identity-bound CSV and remain
  embedded in JSON profile backups.
- **Concurrency ownership inventory (#61)** — added a reproducible audit of
  unchecked Sendable declarations, locks, queues, timers, and unsafe-buffer
  sites, plus documented control/real-time ownership and transition lock
  ordering in `docs/ConcurrencyOwnership.md`.

### Changed
- **Station configuration ownership (#60)** — the main-actor
  `StationConfigurationController` now exclusively owns station identity,
  reporting preferences, typed per-band memories, the calibration catalog,
  active physical-radio profile, and persistence/recovery status. Legacy band
  dictionaries migrate without losing compatibility. `RadioState` remains an
  observing compatibility facade rather than a second source of truth.
- **Discovery concurrency contract (#61)** — discovery targets are immutable,
  callback payloads are Sendable, and the queue/main-actor safety invariant is
  explicit. Raw PA-current AIN counts are retained only as calibration
  evidence; display trust behavior remains unchanged.

### Tests
- Added exact forward-power and PA-current fit fixtures, residual/error and
  hostile-evidence checks, quoted CSV/identity round trips, independent
  station-controller calibration and band-memory migration/persistence
  coverage, and a gate requiring every unchecked Sendable type to remain
  classified in the ownership inventory.

## [2026.0812_006] — 2026-08-12

### Added
- **Calibration editor and interchange (#65)** — TX Controls now edits the
  connected radio's S-meter offset, forward-power constant, PA-current
  slope/offset/trust floor, equipment/notes, and per-frequency/path drive
  ceilings. Profiles import/export as validated versioned JSON and reject a
  different physical identity, board profile, or firmware.
- **Formal Digital TX profile (#66 milestone 4)** — the new 200–3000 Hz
  Digital profile enforces a voice-processing bypass inside `TXChain`, even
  when saved voice controls remain enabled; only channel filtering and the
  lookahead safety limiter remain. A reproducible WSJT-X/virtual-audio setup
  and off-air diagnostic are documented in `docs/DigitalModes.md`.
- **Session lifecycle domain (#60)** — `RadioSessionController` now owns
  discovery results/diagnosis, connection status, and selected identity/
  profile behind the existing `RadioState` facade. Independent generation
  tokens reject discoveries and completions from stopped or superseded
  sessions.

### Changed
- **Per-radio telemetry conversion (#65)** — P1/P2 connections receive the
  active physical radio's detector calibration before streaming and use it
  for forward watts, PA-current conversion, and trust-floor display. Live
  edits install atomically; protocol-global constants remain migration-only
  compatibility values.
- **CAT failure safety (#66)** — rigctl tracks the TCP client that asserted
  PTT and force-unkeys through the normal coordinator callback if that client
  quits, disconnects, or fails. Digital-profile PTT requests are typed as
  digital at the coordinator boundary.
- **Connection callback hardening (#60/#61)** — ADC-overflow delivery now
  carries the same engine connection-generation check as hardware key,
  forced-unkey, and protection callbacks.

### Tests
- Added detector conversion/trust-floor and calibration JSON interchange
  fixtures, stale discovery/connection generation tests, a hostile-control
  Digital profile bypass test, and CAT-owner disconnect-unkey coverage.

## [2026.0812_005] — 2026-08-12

### Added
- **Per-radio calibration foundation (#65)** — versioned calibration profiles
  are keyed by stable radio identity, board profile, and reviewed firmware,
  stored atomically in Application Support, and migrated from the former
  protocol-global S-meter/forward-power values as legacy/unverified data.
  Invalid or unknown-schema catalogs fail closed while preserving a recovery
  copy. Optional frequency/path drive limits feed the centralized TX policy,
  and support information states the active calibration provenance.
- **Region-aware operator TX policy (#66 milestone 5)** — the operator can tag
  confirmed station ranges with an IARU region or Custom context and choose
  Off, Warn, or Inhibit behavior. Split/XIT-aware decisions apply to every key
  source through `TXCoordinator`; warning mode remains visible without
  bypassing other interlocks, while inhibit and calibration-limit decisions
  cannot produce a key effect.

### Changed
- **First application-state extraction (#60)** — station identity/reporting
  and persisted transmitter safety policy now live in independent, Codable
  domain models. `RadioState` remains a compatibility facade and preserves
  the existing defaults while writing authoritative versioned snapshots;
  ephemeral ARM/PTT state remains solely in `TXCoordinator`.

### Tests
- Added per-radio/IP/firmware isolation, atomic round-trip, corrupt-store
  recovery, non-finite input, drive-limit, model-persistence, policy boundary,
  warning/inhibit, every-source, and coordinator choke-point tests.

## [2026.0812_004] — 2026-08-12

### Added
- **Board- and firmware-aware radio profiles (#59)** — discovery identity now
  follows a radio through UI, engine, and protocol connections; validated HL2
  and Orion MkII profiles centrally define DDC/ADC layout, rates, gain and
  frequency ranges, antennas/Alex, telemetry, quirks, and TX support. Unknown
  boards and manual hosts default to receive-only without PA/Alex/TX commands,
  and support information records the stable identity and match rationale.
- **Authoritative transmit coordinator (#58)** — a pure state/event/effect
  machine now coordinates UI, CAT, hardware, keyboard, voice/CW, TUNE, and
  TWO-TONE requests. Typed policy refusals cover connection, replay, radio,
  build, mode, hardware/operator frequency limits, protection, and TX INHIBIT;
  generation-checked tails preserve roger beeps while stale callbacks cannot
  affect a later over. The TX panel adds an optional persistent operator
  frequency envelope, and support bundles include recent TX transitions.

### Changed
- **Transmit hot paths (#53)** — completed an implementation and regression
  audit of the previously landed split-lock/vectorized TX path and its
  documented dummy-load validation; focused TX/voice/C-QUAM tests remain green.

### Tests
- Added radio-profile resolution and receive-only virtual-radio tests plus
  exhaustive/adversarial TX coordinator tests for policy denial, ownership,
  protection, watchdog, disconnect/restart/termination, tail preservation, and
  stale generations. Existing P1/P2 virtual lifecycle and wire-safety tests
  remain green.

## [2026.0812_003] — 2026-08-12

### Fixed
- **Hosted release publishing targets the download repository (#63)** — the
  release workflow's publish stage was creating its GitHub release on the
  private source repository with auto-generated notes. It now publishes to
  `dzcassell/HermitSDR-releases` via a dedicated `RELEASES_REPO_TOKEN`
  environment secret (the default workflow token cannot write cross-repo),
  points the tag at that repository's empty anchor commit so tag archives
  contain no source, and takes release notes from the version's CHANGELOG
  section — refusing to publish if the section is missing.

## [2026.0812_002] — 2026-08-12

### Added
- **Adaptive resource budgets (#64)** — Conservative, Balanced, and Maximum
  are now live operating policies rather than advisory estimates. HermitSDR
  sizes IQ history and waterfall textures against unified-memory and Metal
  limits, rate-limits waterfall work, sheds optional history under pressure,
  and reports every degradation in Performance Budget and support bundles.
  IQ history uses a single virtual-memory reservation and falls back to a
  shorter safe duration if the requested allocation cannot be made.
- **Deterministic virtual radios (#57)** — production Protocol 1 and Protocol
  2 packet codecs now have typed malformed-packet failures and run unchanged
  against deterministic, manually stepped virtual transports. Golden captures
  and lifecycle tests cover connect, receive, rate/receiver reconfiguration,
  key/unkey safety, SWR/TX inhibits, sequence wrap, loss, duplication,
  truncation, reordering, restarts, stalls, and wrong-source traffic without
  touching RF hardware.
- **Release and extended CI gates (#63)** — CI now compiles both Debug and
  unsigned Release apps. Weekly/manual AddressSanitizer, ThreadSanitizer,
  deterministic benchmark, dependency/license, and secret audits preserve
  failure diagnostics. A protected release workflow performs a reproducible
  dry run before its separately permissioned signing, notarization, checksum,
  metadata, DMG, and immutable GitHub Release stages; the operator runbook
  documents local equivalents, retry, and rollback.
- **Stable workflow status badges (#63)** — README now exposes the current CI,
  extended-quality, and release-workflow results after all three gates passed
  on the completed implementation.

### Fixed
- **Virtual-radio lifecycle hardening (#57)** — Protocol 1 rejects traffic
  from the wrong source port as well as the wrong host; Protocol 2 virtual
  streams exercise both configured receivers; retune, rate/receiver changes,
  reconnects, and autonomous P1/P2 watchdog unkeys have named regressions.
- **Bounded IQ-history replacement (#64)** — sample-rate changes now release
  the old RX chain and mmap-backed history before allocating the replacement,
  avoiding a transient double allocation at high rates.
- **Hosted extended gates (#63)** — repository auditing no longer assumes
  ripgrep is installed on GitHub runners, and the deterministic benchmark
  measures the warmed test workload rather than charging cold compilation
  against its runtime threshold.
- **Agent changelog discipline** — repository guidance now requires every
  landed code, test, documentation, build, CI, or workflow change to update
  this changelog in the same commit.

## [2026.0812_001] — 2026-08-12

### Added
- **RF Vision click actions (#14)** — every detection now dispatches, not
  just tunes. Each panel row (and the right-click menu on rows and the
  waterfall overlay bands) offers: **open the matching decoder** (CW-shaped
  → CW decoder, FSK-shaped → RTTY decoder, FT8-shaped → FT8 spots panel),
  tuned first so the audio lands in the decoder's passband; **rewind to
  signal start** — the RF time machine jumps to 5 s before the region first
  appeared and replays it through the live chain; and **pin + export** —
  the event joins the time machine's pinned-events list (with the same
  expiry handling as decoder bookmarks) and its IQ writes out immediately
  as a bounded `.hiq` + `.json` sidecar. Signals older than the ring clamp
  to the oldest buffered RF instead of refusing.
- **Time-shift-proof detection times (#14)** — RF Vision rows are stamped
  with their data's true age at the spectrum tee (the same stamp the
  waterfall renderer takes), so regions detected during a rewind report
  the signal's historical wall-clock time. Pinned by a regression test.
- **Performance Budget window (#64)** — Tools ▸ Performance Budget feeds
  the advisory estimator with this Mac's unified memory, Metal's
  recommended GPU working set, and the live sample-rate/receiver
  configuration: RAM/GPU targets, affordable IQ-history depth, the current
  waterfall texture footprint, GPU headroom or overage, analysis lanes,
  plus Metal's live allocation as ground truth. The Conservative/Balanced/
  Maximum preset persists (`resourceBudgetPreset`). Still advisory only —
  nothing resizes at runtime yet.

### Fixed
- **RF Vision panel overflow** — the main window gave the panel a 340 pt
  slot while the panel itself insisted on 410 pt (since 2026.0810_004's
  six-way sort row), so it overhung the waterfall by ~70 pt. The slot now
  matches the panel width (470 pt, including the new action buttons).

## [2026.0810_006] — 2026-08-10

### Fixed
- **CI Xcode compatibility (#63)** — the full app build now runs on the
  GitHub-hosted macOS 26 ARM image with Xcode 26.6, matching HermitSDR's
  use of the macOS 26 Speech framework APIs.

## [2026.0810_005] — 2026-08-10

### Fixed
- **CI environment scoping (#63)** — the diagnostics directory now uses
  the `runner` context only at step scope, allowing GitHub Actions to
  validate and start the workflow.

## [2026.0810_004] — 2026-08-10

### Added
- **CI foundation (#63)** — GitHub Actions now runs the complete Swift
  package test suite and an unsigned Debug app build for pushes to `main`,
  pull requests, and manual dispatches. Runs cancel when superseded and
  preserve test logs plus the Xcode result bundle on failure.
- **RF Vision sort completion (#14)** — the detection panel can now order
  regions by lifetime, novelty (most recently first observed), or classifier
  confidence in addition to SNR, frequency, and signal family. All six pure
  ordering rules have deterministic tie-breakers and regression tests.
- **Advisory resource budgeting foundation (#64)** — pure, tested
  Conservative/Balanced/Maximum estimates cover IQ-history RAM, the current
  waterfall texture footprint, GPU headroom/overage, receiver count, and
  optional-analysis concurrency. This milestone reports plans only; it does
  not resize live buffers or react to memory pressure.

### Fixed
- Removed the duplicate `Recording/IQFile.swift` entry from the Swift package
  source manifest.

## [2026.0810_003] — 2026-08-10

### Added
- **DSB (double sideband, suppressed carrier) mode**, receive and
  transmit. Transmit is the textbook case: the band-limited, limited
  audio IS the wire (I = x, Q = 0) — both sidebands, ≥40 dB carrier
  suppression (pinned), and the true-peak limiter bounds the wire
  directly since no Hilbert means no analytic-envelope regrowth. Receive
  is zero-beat product detection: a symmetric passband and the real part
  of the complex baseband, which is a coherent product detector with a
  0 Hz LO — both sidebands add in phase when tuned on frequency. The
  roger beep rides the same real modulator. Filter 2–11 kHz (default
  6 k, own memory group); CAT `DSB` (hamlib-native name). New
  `DSBChainTests` (4): loopback recovery, carrier suppression, sideband
  symmetry within 1 dB, wire bound. Mode row is now eight segments wide;
  main window minimum width 1365 → 1410.

## [2026.0810_002] — 2026-08-10

### Added
- **FM and Narrow FM (NFM) modes**, receive and transmit. Receive: both
  flavors demodulate at a **24 kHz IF** — the decimation cascade stops one
  stage early so the full Carson bandwidth of ±5 kHz-deviation FM
  (~16 kHz) fits, where the 12 kHz IF caps channels at 11 kHz — through a
  quadrature discriminator, −6 dB/oct de-emphasis, and a final ÷2 back to
  the 12 kHz audio chain. The S-meter and squelch read the channel
  envelope (carrier power — proper FM squelch behavior), and manual IF
  notches are deliberately inert ahead of the discriminator. Transmit: a
  phase-continuous constant-envelope modulator behind the same ARM/PTT
  interlocks; +6 dB/oct pre-emphasis sits ahead of the leveler (the NRSC
  arrangement) so the true-peak limiter's 0.95 ceiling doubles as the
  deviation cap — rated ±5 kHz (FM) / ±2.5 kHz (NFM), and the transmitter
  cannot over-deviate. The roger beep FM-modulates with click-free carrier
  ramps. Filter widths: FM 8–20 kHz (default 16 k), NFM 3–12.5 kHz
  (default 11 k), remembered per mode group. CAT: `FM`/`PKTFM` and
  `FMN`/`NFM` select the modes; NFM reports as plain `FM` (hamlib has no
  narrow name). New `FMChainTests` (7) pin loopback recovery, the
  deviation bound, constant envelope, channel occupancy, emphasis
  flatness, and a deviation-meter self-check — which caught a
  stride-aliased spectrum scan reading phantom splatter before it could
  lie (the sensitivity-check rule pays again).

### Fixed
- **OmniSkimmer and RF Vision panels no longer squat on the waterfall
  after their features are switched off.** The enable toggles opened
  their panels but never closed them; the panel now follows the feature
  both ways, and a panel can no longer render at all while its engine is
  off.

### Changed
- The Crab now keeps sand between his claws: sea, marine, seafood, and
  beach puns are part of the house style — one or two per reply, never at
  the cost of a clear answer.

## [2026.0810_001] — 2026-08-10

### Added
- **C-QUAM matched difference chain (#32 milestone 4)** — reviewed and
  approved, promoted from the staged TX commit. In AM stereo the L−R
  difference channel now experiences the same net processing as the sum:
  linear stages (phase rotator, voicing + user EQ, NRSC emphasis, both
  profile bandpass passes) are cloned with their own filter state, and
  the nonlinear stages' composite gains are recovered per sample as
  guarded out/in ratios over three spans of the sum path (gate + platform
  AGC, de-esser, compressor→limiter with the 120-sample lookahead folded
  into the alignment) and applied to the difference in stage order. The
  multiband leveler — whose per-band gains and LR4 crossover allpass
  phase cannot collapse to a scalar trace — is reproduced exactly by a
  slaved clone driven by the sum instance's recorded per-band gain
  traces. Stereo separation through the full production loopback:
  collapse → ~20 dB (pinned >15 by
  `testFullLoopbackSeparationWithMatchedDifferenceChain`); right-only
  content at the 1600 Hz 5-band crossover: 23.5 dB (pinned by
  `testFullLoopbackSeparationWithFiveBandMultiband`). Hardware-validated
  2026-08-04 on the dummy load at 0.3 W with the full broadcast stack
  live: L-only 35.5 dB / R-only 32.4 dB separation, correct orientation,
  pilot −28 dBc, dual-mono mono-compatibility margin 41 dB. With C-QUAM
  off (or any non-AM mode, or a mono source) the new code costs one nil
  check per block and the wire is untouched. On-air antenna L/R
  validation remains the last open item on #32.

## [2026.0809_001] — 2026-08-09

### Fixed
- **YouTube Stream Health: "The audio stream's current bitrate (0) is
  lower than the recommended bitrate."** Two independent defects, both
  real, and the first one alone explains the literal zero.

  1. **`onMetaData` never declared `audiodatarate`.** Video declared
     `videodatarate`; audio declared its codec and sample rate but not its
     bitrate, so YouTube's health panel had nothing to report and printed
     **0** — while perfectly good audio was arriving and playing back.
     The metadata now carries `audiodatarate`, `audiochannels`,
     `audiosamplesize` and `duration` (0 = live), and `stereo` is derived
     from the channel count instead of being hardcoded false.
  2. **The AAC encoder was running at 64 kbps.** `AVAudioConverter`
     defaults AAC-LC to 64 kbps and the encoder never set a rate
     (measured on this machine: `bitRate` 64000 out of the box). That is
     half what YouTube asks for, so even once the rate was declared the
     warning would have stood. It now requests 128 kbps, choosing the
     lowest *applicable* rate that meets the target rather than assuming
     128000 is on offer — the applicable set depends on channel count and
     sample rate. Verified end to end: 117 kbps actual on program-like
     material, up from 19 kbps.

  The declared rate is read back from the converter rather than assumed,
  so a stream can never advertise 128 while sending 64. The startup
  diagnostic now prints the negotiated audio format and warns if it
  landed below 128.

## [2026.0808_002] — 2026-08-08

### Fixed
- **CESSB's user-facing description no longer overclaims.** The toggle
  tooltip, the TX Audio Chain stage help, and the `txCESSBEnabled` doc
  comment all promised "~2–3 dB more average talk power at the same PEP".
  Measured (2026.0808_001), it delivers −0.09 dB of talk power and
  3.9–10.6 dB less out-of-band energy. All three now describe it as the
  cleanliness feature it is, so nobody enables it expecting to be louder.

### Added
- `AMPumpingTests` — an objective probe for hypothesis 2 of #38 (watery
  75 m AM TX audio: "the unvalidated 5.10 broadcast rack is pumping").
  Wateriness is measured as gain-trace modulation in the 0.3–8 Hz swirl
  band: recover the audio a listener's detector would hear from the
  transmitted analytic pair, divide by the source envelope, and look for
  energy at syllabic-and-slower rates.

  **Result: the rack is largely exonerated.** Against the same profile and
  the same real-voice program, platform AGC, 3- and 5-band multiband, the
  de-esser, the gate, Hall Reverb, and the full stack together all land
  within **−0.58 to +0.35 dB** of the bare profile. Hall Reverb actually
  *reduces* the number, which is what a reverb tail should do to envelope
  modulation. Nothing here behaves like a pumping rack.

  The metric ships with its own sensitivity check
  (`testSwirlMetricDetectsKnownPumping`), because a null result is only
  worth anything if the instrument could have seen a positive one: it
  reads 0.000 dB on a flat gain trace and 0.83 / 1.65 / 3.30 dB for
  injected 1 / 2 / 4 dB wobble at 3 Hz, localizing the rate to within
  0.1 Hz. So a real pumping artifact of even 1 dB would have been visible,
  and none of the rack configurations produced one.

  Two measurement notes recorded in the test for whoever measures this
  next: the AM envelope is mostly CARRIER, so dividing it by a source
  envelope yields a trace dominated by 1/source that is identical no
  matter what the rack does (every configuration read 5.84 dB before the
  detector was added); and the cross-profile numbers the sweep also prints
  are bandwidth-confounded and deliberately marked not-for-ranking.

  This does not close #38 — it removes the one hypothesis that could be
  tested without a radio, an ionosphere, and an ear, which leaves
  selective fading (the original favourite) in front.

## [2026.0808_001] — 2026-08-08

### Changed
- **CESSB's documented benefit corrected: it is a cleanliness feature,
  not a talk-power feature.** The 3.80 notes claimed 2–3 dB more average
  power at equal PEP. Measured on a dummy load (SquareSDR 2, 3.885 LSB,
  own-signal IQ recorded through the receiver and analysed offline) and
  then again offline on real off-air voice through the production
  `TXChain`, CESSB delivers **−0.09 dB** of talk power at equal PEP —
  i.e. nothing. On a two-tone it is bit-identical with CESSB on and off,
  which is expected: the 3.80 lookahead limiter already caps the envelope,
  leaving CESSB nothing to clip.

  What it *does* deliver is real and worth keeping. The always-on wire
  guard (which trims analytic-envelope overshoot to 1.0 before the Int16
  conversion) stops having to engage at all — 0.051% → 0.000% of samples
  on a bare chain, 0.154% → 0.000% on the full broadcast stack — and
  out-of-band energy drops **10.6 dB** (bare) / **3.9 dB** (broadcast
  stack). The guard is a zero-attack gain modulation, so every sample it
  touches is splatter that no upstream filter can still clean up; CESSB's
  job in this chain is to prevent that, not to raise average power.

### Added
- `CESSBRealVoiceTests` — measures CESSB through the production chain on
  a real off-air aircheck, in both a bare and a fully-loaded configuration.
  Asserts only the physics (CESSB must never raise PEP, never destroy
  average power, never leave the wire guard *more* to clip) and prints the
  dB figures, since how much there is to reclaim is a setting rather than
  an invariant. The aircheck is not bundled; the test skips without it.

  Ships with two ruler checks that exist because each caught a wrong
  answer during this work, and any future TX measurement is liable to
  repeat them: `testSplatterAnalyzerSelfCheck` (known-spectrum tones
  through the analyzer) and `testHarnessCleanlinessWithPureTone` (a pure
  sine through the real chain must come out pure). The three traps were:
  feeding a long clip in one call and pulling it back measures **silence**
  (the IQ ring holds ~4 s, so a 41 s push is dropped and `pull` zero-pads
  — 1,987,200 samples returned, 192,000 non-zero); feeding one block and
  immediately pulling one block **starves the ring** (the Hilbert pair
  alone is 1025 taps, so prime first); and assuming which sideband carries
  USB **measures the empty one**, comparing two numerical noise floors and
  returning a confident, meaningless number — it read −30 dB out-of-band
  on a tone whose analytic envelope was flat to 0.01 dB.

### Validated on a dummy load (issue #13)
- TUNE: SWR 1.02–1.04, 0.40–0.56 W at 15% drive, carrier PAPR 0.12 dB,
  all other products ≥78 dB down.
- Two-tone at 15/50/80% drive: PAPR 3.05–3.28 dB against a 3.01 dB
  theoretical floor, so the envelope is **not** flat-topping even at 80%;
  IMD3 −31 to −40 dBc, IMD5 −39 to −47 dBc.
- Speech splatter: −59/−60 dBc immediately outside the passband.
- **The Studio SSB trio, on real RF**: 3.0k flat within ±2 dB from
  200–2900 Hz with 3400 Hz at −46 dB; 2.9k identical but 2900 Hz at
  −2.5 dB, correctly rolling off earlier; ESSB Wide flat out to 3400 Hz.
  All three read −10 dB at 100 Hz, which is the 513-tap bandpass skirt
  sitting on the profile's low corner rather than a defect.
- The TRANSMIT section of the 2026.0807_004 LED meter bridge read
  correctly live while keyed.

  Still requiring a human ear and explicitly NOT covered: gate behaviour
  on word onsets, de-esser judgement, multiband A/B, roger beep with
  CESSB, Optimod AM +125% positive peaks, and rack-unit voicing.

## [2026.0807_005] — 2026-08-07

### Added
- **Receive squelch beside the RF gain.** The squelch DSP has existed
  since 3.x (dBm threshold → dBFS, 6 dB hysteresis, 10 ms ramps) but was
  only reachable from the DSP popover. It now sits in the control bar
  next to the LNA/RF gain — the pair an operator actually works together:
  set the gain for the band, then set the gate just above its noise
  floor. SQL latch, threshold slider, dBm readout, and a dot that shows
  green while the signal is above the threshold (indicative — the real
  gate carries hysteresis, so it can disagree for a moment right at the
  setting; it answers "why am I hearing nothing").
- **Eight new Arcade FX sprites**, because the shack is a strange place
  at 3 am: a **jellyfish bloom** (three bells on independent pulse
  phases — quick contraction, slow relax, with eight fine tentacles and
  four frilled oral arms lagging behind the power stroke, gonad rings
  and a bioluminescent glow), a **fish hook** that drops from above on a
  line, dangles, twitches hopefully twice and reels back up with
  nothing, plus a **flying toaster** (After Dark, wings and all,
  launching a slice mid-flight), a **UFO** that tractor-beams a scrap of
  spectrum away, a **banana FOR SCALE**, a **shark fin** cutting a wake
  across the waterfall, a **sasquatch** peeking over the panadapter
  edge, and a **portal** that opens in the noise floor and waves a
  tentacle. Three carry new achievements. The critter cadence also
  tightened (was one per 5–12 min, now one per ~3–7) since the roster
  more than doubled.

## [2026.0807_004] — 2026-08-07

### Changed
- **The Multimeter is now a collapsible stack of LED segment meters**
  (SmartSDR-style), replacing the single-function analog dial. One
  needle showing one quantity meant knowing in advance which reading
  mattered — and while transmitting, they all do.
  - Three collapsible sections: **RECEIVE** (signal in S-units, signal in
    dBm, AF gain, attenuator), **TRANSMIT** (forward power, SWR, mic
    level, ALC, compression, talk power) and **PA / HEALTH** (temperature,
    drain current, forward and reverse volts).
  - Each meter is a scale row with the numbers at their true positions
    and the name centred, over a 48-segment bar that lights cyan and
    turns **red past the danger threshold** — with the scale numbers in
    that zone red too, exactly like the reference. A white peak-hold
    marker rides the bar and decays after 1.6 s.
  - The stack **follows the radio**: TRANSMIT opens the instant RF is hot
    (`txRFHot` — keyed or inside the unkey tail) and RECEIVE returns on
    unkey, so stale TX numbers are never presented as current. The
    audio-chain meters read while ARMED, not just keyed, because that is
    when mic gain gets set.
  - Non-linear scales are honest: power on a square-root curve so a QRP
    rig isn't squashed into two segments, SWR spaced by reflection
    coefficient the way a real meter is printed. `LEDMeterScaleTests`
    (11) pins the mappings, the danger zones and the S-unit convention
    (S9 = −73 dBm, 6 dB per unit).
  - No data reads "—" on a dimmed bar rather than a confident zero, and
    PA current still respects the #34 trust floor.

### Fixed
- Views must not read `engine.isConnected` directly — the engine is not
  an ObservableObject, so the window sat on "Not connected" through a
  live connect. The meters read the published `status`/`replayingName`.

## [2026.0807_003] — 2026-08-07

### Fixed
- **Ask The Crab was a narrow island in a comically wide window.** The
  view declared a fixed `.frame(width: 420)` while the window itself
  restored a much larger saved frame (900 pt), so the chat sat marooned
  in the middle with dead margins either side and a prompt box that used
  a fraction of the real estate.
  - The content is now flexible (min 360, ideal 460) and fills whatever
    the window is, so no size looks broken.
  - The window opens at a sensible 460×560 and is resizable down to its
    content minimum rather than pinned to it.
  - Bubbles hug their text with Spacer gutters instead of stretching to
    the full width: a one-word reply and a long answer both read
    correctly, and line length stays comfortable as the window widens.
  - The stale saved 900-pt frame is cleared, so the tidy default
    actually takes effect rather than being overridden on open.

## [2026.0807_002] — 2026-08-07

### Added
- **"Tune back to the last frequency" actually works.** The crab had no
  notion of a previous frequency, so asked to go back it did the only
  thing it could: read the current frequency out of its own telemetry
  line and *narrate* a tune it never performed — no tool call, no
  receipt, and (verified against CAT) a radio that never moved.
  - New `TuningHistory`: a bounded stack of frequencies the operator
    actually **parked** on. RadioState records a position once tuning
    settles for 2 s, so a scroll-tune sweep doesn't fill the history with
    every sample, and moves under 500 Hz count as the same spot (RIT
    nudges and click-tune snapping don't manufacture entries).
  - New `tune_back` tool + `.tuneBack` command, in the router's **core**
    set so any phrasing of "back" reaches it.
  - Semantics are browser-back, not A/B toggle: repeated calls walk
    further back, and running out says so rather than inventing a
    destination.

### Fixed
- **A tune to the frequency the radio is already on now says so.** It
  used to report "Tuned to 7.2000 MHz" — a no-op that read as success,
  which is precisely the fiction the ✓ receipt system exists to prevent.
  It now answers "We're already on 7.2000 MHz — I didn't move the radio",
  and points at `tune_back`.
- The live telemetry line now carries the **previous parked frequency**.
  Tool descriptions alone did not move the on-device model off
  `tune_radio` for "go back" (tested), but handing it the *fact* lands
  the tune correctly whichever tool it reaches for — the same lever that
  fixed the band-name guess yesterday.

## [2026.0807_001] — 2026-08-07

### Fixed
- **The crab's context-window failure, properly this time.** The
  2026.0804_004 fix trimmed the *instructions* and missed the real cost:
  every one of the **42 tools** spends its name, description and
  parameter schema from Apple's small on-device window *before the
  operator's question arrives*. A completely fresh session overflowed on
  "How are you" — which is why the reset-and-retry couldn't save it and
  the in-character "too big a bite" line kept coming back. Slimming the
  instructions had bought ~700 tokens against a shortfall several times
  that.
  - New `CrabToolRouter`: the crab is handed a **per-question subset** —
    six always-on core tools (tune, nudge, mode, band, volume, status)
    plus whatever the question's words point at, capped at 14. Sessions
    are reused while the toolset still covers the question, so follow-ups
    keep their conversational context; a question needing something new
    rebuilds.
  - `CrabToolRouterTests` pins the budget, that the routing table only
    names tools that exist, and — the one that matters when tool #43
    arrives — that **every registered tool is reachable**, since a tool
    in no topic row is silently never offered to the model.
  - Verified live: "How are you", "what band am I on?", "set the volume
    to 40" (with its ✓ receipt), "who is on the cluster?" and "which band
    is open right now?" all answer normally again.
- **"What band am I on?" answered wrongly.** The live telemetry line
  prepended to every question carried raw megahertz and no band label,
  and the on-device model cannot do that mapping — at 27.385 MHz it
  confidently said "160-meter band". The line now carries the band label,
  and says *"outside the ham bands"* when there isn't one, because an
  absent fact is what invited the guess.

## [2026.0806_002] — 2026-08-06

### Added
- **Experimental Modes lab gate** (Tools ▸ Experimental Modes) — the
  master interlock for the CASCADE arc, built *before* any transmit path
  exists on purpose: an interlock added after the fact is one nobody
  trusts. Off by default. Enabling it presents a disclaimer naming the
  real hazards (up to 48 kHz occupied, not a mode anyone else can
  decode, the operator's own licence responsibility) that must be
  accepted before the modes open; the accepted revision is recorded, so
  rewording the warning re-asks. A dummy-load / closed-network
  affirmation is required **every launch** and deliberately never
  persisted — that's a statement about right now, not a preference.
  The mode list is honest about what exists (DUET and ARIA are tagged
  "not built yet") and every row states, in plain words, why it cannot
  transmit. `ExperimentalGateTests` (8) pins the fail-shut defaults and
  the load-bearing rule: **no experimental mode can key the radio under
  any gate configuration today**, because nothing wires CASCADE to the
  transmitter. A future transmit path has to consciously rewrite that
  test.
- **LUMEN mode window** — the progressive image mode's face. Load any
  image (downscaled to 320 px on the long edge; LUMEN sends pictures
  over tens of kbit/s, so a camera frame would be meaningless), pick a
  quality, and read the real numbers: bytes and seconds on the air per
  pass, computed from the production CASCADE throughput model. "Play
  transfer" paces the passes by their true on-air duration and paints
  the picture in exactly as a receiving station would see it —
  measured on a 320×240 test card: **8 passes, 21.7 kB, 1.2 s total,
  with a recognizable picture after 0.08 s.** The receiving side is a
  single accumulating `LumenDecoder`, like a real receiver, and reports
  live PSNR against the source. Nothing here touches the radio.
- `LumenImageBridge`: NSImage ↔ planar YCbCr 4:2:0 with box-averaged
  chroma (point sampling aliased hard on the sharp edges these test
  cards are full of).

## [2026.0806_001] — 2026-08-06

### Changed
- **The 30-day expiry now degrades to receive-only instead of quitting.**
  A hard wall took the *receiver* away from an operator mid-net (or
  off-grid with no bandwidth for a 9 MB dmg) for a reason that was only
  ever about stale TX code reaching the air. The new shape:
  - **Days 0–23**: normal.
  - **Days 23–30**: "stops transmitting in N days" nag strip.
  - **Days 30–90**: **receive-only.** The receiver, decoders, streaming
    and everything else keep working; the transmitter is locked out at
    the arming interlock and a persistent strip says so and counts down
    to the hard stop.
  - **Day 90+**: the app stops entirely, as before.
  - **Tampering is unchanged** — a positively invalid signature still
    refuses to run immediately, with no grace window.
  - An **implausible clock** (dead PRAM battery) now locks TX but never
    hard-stops: we can't trust a reading we don't believe, and a
    locked-out transmitter is already safe.
  - The TX lockout is a pure refusal at `applyTXArm`, the single arming
    choke point — it can only ever prevent emission, never cause it, and
    it sits outside the TX signal path. CAT PTT and the hardware KEY jack
    are covered transitively (both require an armed transmitter).
  - `BuildLifecycleTests` grew to 15: the grace window, the hard-stop
    boundary, the countdown, and that tampering gets no grace.

### Fixed
- The lifecycle strip is now a `safeAreaInset` rather than an overlay —
  as an overlay it sat **on top of** the header controls (measured: it
  covered Ask The Crab and the record button), which would have been
  unacceptable for a strip that can be up for 60 days.

## [2026.0804_005] — 2026-08-04

### Added
- **Build lifecycle timer (dev-cycle expiry).** Every build now stops
  working **30 days after its release date** and sends the operator to
  the download page, with a nag strip over the last 7 days. Beyond
  "hams are stubborn": this is a transmitter control app under heavy
  development, a months-old build can carry a known TX defect onto the
  air, and there is no other way to reach an operator who never updates
  (Xcode betas and TestFlight work the same way).
  - The build date is parsed from the version string itself
    (`YYYY.MMDD_XXX`), which lives in the code-signed Info.plist —
    editing it to buy time breaks the signature.
  - **Anti-rollback**: the verdict runs against the LATEST time ever
    seen, not the current clock. That high-water mark lives in three
    independent stores (UserDefaults, the Keychain, an Application
    Support file) plus any server `Date` header the app already
    receives (update check, cty.dat refresh — no new network calls);
    the max wins, so winding the Mac back buys nothing. An implausible
    future reading (dead PRAM battery) is never persisted, so one bad
    clock can't brick an honest operator forever.
  - **Anti-patch**: release builds verify their own Developer-ID
    signature. Only a POSITIVE seal failure walls the app; inconclusive
    results are treated as fine — bricking a legitimate operator over a
    Gatekeeper quirk would be worse than letting a patched build run.
  - **TX-safe**: expiry disarms the transmitter and stops any stream
    before the wall appears, so it can never strand a keyed radio.
  - Fails OPEN on anything it can't parse; `BuildLifecycleTests` (12)
    pins the boundaries, the rollback rules and the fail-open policy.
  - Debug-only `HERMITSDR_LIFECYCLE_RESET=1` clears the rollback
    history for testing (no such door in release builds; it cannot
    extend a build in any case).

### Fixed
- Two launch-path bugs found while testing the above, both pre-existing
  hazards this feature would otherwise have inherited: an `.overlay`
  view does not reliably inherit `@EnvironmentObject` (it crashed on
  launch — the banner now takes its dependency explicitly), and a
  Keychain read on the launch path can wedge the app **invisibly** on an
  authorization prompt (measured: alive, no window, no explanation).
  The project rule already said secrets are read lazily; the lifecycle
  guard now honors it, reading the Keychain off-thread after launch.

## [2026.0804_004] — 2026-08-04

### Fixed
- **The crab's "Exceeded model context window size" snag.** The
  instructions had grown a ~3,600-character per-tool capability
  enumeration — pure duplication of the 35 tools' own self-describing
  schemas, all sharing Apple's small on-device context window — until a
  fresh session barely fit and the reset-and-retry couldn't save it.
  Three-part fix: (1) instructions slimmed 5.1k → 2.3k chars (tools
  document themselves; summary + rules + personality stay); (2) a
  proactive rolling reset retires a long conversation before it
  overflows (chat memory yields to the receipts feed — losing small talk
  beats erroring); (3) if even a fresh session overflows, the crab now
  answers in character ("too big a bite — ask it in a smaller piece")
  instead of leaking a raw error. `AIKnowledgeBudgetTests` pins the
  instructions under 3,000 chars and the load-bearing rules present, so
  tool #36 can't quietly regrow the enumeration.

## [2026.0804_003] — 2026-08-04

### Added
- **LUMEN codec core** (Experimental Modes arc, LAB ONLY — the first of
  the three CASCADE modes): a progressive image codec built to ride
  CASCADE frames. 8×8 DCT + libjpeg-style quality scaling, YCbCr 4:2:0
  (grayscale = luma only), JPEG-style spectral-selection passes — the
  first pass paints every block's DC (an instant thumbnail), each later
  pass sharpens a zig-zag coefficient band, luma before chroma. Byte-
  oriented zero-run + signed-LEB128 entropy coding (FEC/ARQ move whole
  frames, so no bit-level resync needed), DC delta-prediction, self-
  describing payloads decodable in ANY order with duplicates ignored —
  a truncated transfer is a complete, merely softer, picture (pinned:
  progressive PSNR monotonicity, out-of-order equivalence, half-transfer
  renders). One pass survives the full production CASCADE loopback
  (frame → offset + AWGN → sync → decode → pixels). `LumenCodecTests`,
  10 tests. Protocol lesson recorded in-test: pad link frames with a
  PRBS, never zeros — constant bytes collapse OFDM symbols into
  energy-spike deltas that blind the sync detector's energy gate.
  Still to come for LUMEN: the mode window + Lab gate UI, and TX
  plumbing (behind interlocks, after the C-QUAM gate clears).

## [2026.0804_002] — 2026-08-04

### Added
- **Studio SSB profile trio** — broadcast-quality voice inside the
  standard SSB channel widths, for when eSSB is unwelcome but
  "communications quality" undersells the mic: **Studio SSB 2.8k**
  (100–2900 Hz), **2.9k** (100–3000), **3.0k** (100–3100). One shared
  voicing, pick by passband: lows extended to 100 Hz (where most of the
  hi-fi impression lives), +2 dB presence so articulation survives the
  sub-3 kHz top, a whisper of air off the 3.5 kHz shelf's skirt, and the
  Broadcast profile's smooth 3:1 leveling. `testStudioSSBTrio` pins the
  exact edges and that the RF respects the 2.8k channel (2.7 kHz passes,
  3.4 kHz crushed ≥30 dB).

## [2026.0804_001] — 2026-08-04

### Added
- **Media Deck Phase 2 (#24)** — the soundboard grows up:
  - **Exclusive groups** (1–8, across pages): starting a pad fades out
    every other sounding pad in its group — one music bed at a time,
    radio-station style. Each victim rides its own fade-out.
  - **Fades**: per-pad fade-in/out (0–10 s), applied at start and on
    stop/group-bump; STOP ALL (⌘.) still cuts instantly — it's a panic
    switch, not a segue. Fading pads read idle and are restartable
    immediately (a restart plays over the old tail, DJ-style).
  - **Send to stream mix**: a pad toggle that routes its audio through
    the radio's speaker mix instead of its own output device — you hear
    it through the app, and every audioFanout sink (Discord voice,
    YouTube Live) carries it. 12 kHz mono mirror via a pad-mixer tap
    (hand-averaged channels + rate-only AVAudioConverter — the
    MicInput/TXFilePlayer lessons), summed AFTER the keyed-mute zero so
    deck audio survives TX overs. Needs the receiver streaming (the mix
    is packet-paced). Never touches the transmitter — TX routing remains
    a later phase behind interlocks.
  - **Import/export**: the whole deck (pages, pads, trims, groups) as
    pretty-printed JSON — version-gated on import, newer documents
    refused rather than mangled. Audio travels by path, not embedded.
  - Phase-2 model fields are optional keys, so every existing v1
    document decodes unchanged (and older builds ignore the additions);
    document version stays 1. `MediaDeckPhase2Tests` pins groups,
    compatibility, and the round-trip.

## [2026.0803_007] — 2026-08-03

### Fixed
- **Screen saver no longer kills a live stream**: while a YouTube stream
  is up, HermitSDR holds a `PreventUserIdleDisplaySleep` power assertion
  AND re-declares user activity every 30 s
  (`IOPMAssertionDeclareUserActivity`, the VLC playback idiom — the
  assertion alone does not stop the screen saver, only the idle-clock
  reset does). Both engage at go-live and release at teardown through
  `teardownMedia`, so stop() and fail() can never leak the assertion.
  A diagnostics row confirms the hold (or warns with the System Settings
  fallback if the assertion is refused). `StreamKeepAwake.swift`.

## [2026.0803_006] — 2026-08-03

### Added
- **Clublog live most-wanted rankings (#48)**: the rarity flames (spot
  rows, waterfall labels, the Times Square ticker) now rank from
  Clublog's current monthly DXCC most-wanted list — fetched weekly from
  the free JSON endpoint into an App Support cache (the cty.dat idiom),
  bridged ADIF-number→entity-name through a bundled AD1C-aligned
  snapshot (`Resources/adif-entities.csv`), and applied as an exact
  normalized-name overlay on `rarityRank`. The curated static tables
  remain the offline fallback; a status line in the DX cluster window
  shows which list is live. Pure layer `ClublogMostWanted.swift`,
  package-tested.
- **Caption ham vocabulary**: the YouTube caption transcriber now feeds
  Apple's speech model contextual strings — the ITU phonetic alphabet
  (plus the informal phone-net phonetics), Q-codes, band/mode/propagation
  vocabulary, and the callsigns actually in play (station call, last 50
  QSOs logged, last 80 DX spots) — so "whiskey one alpha whiskey" has a
  fighting chance of landing as W1AW. `HamVocabulary.swift`,
  package-tested; wired via `AnalysisContext.contextualStrings`.

## [2026.0803_005] — 2026-08-03

### Added
- **YouTube Live captions + transcript** (account/OAuth mode): the receiver
  audio is transcribed on-device (macOS 26 SpeechAnalyzer/SpeechTranscriber —
  long-form, fully offline, first use downloads Apple's speech model) and
  published two ways. LIVE: the broadcast is created with
  `closedCaptionsType=closedCaptionsHttpPost` and each finalized utterance is
  POSTed to the stream's `closedCaptionsIngestionUrl` (`&seq=N`, UTC-millisecond
  timestamp line + text), so viewers can toggle CC on the player in near-real
  time. VOD: every cue is accumulated into an SRT and uploaded via
  `captions.insert` (multipart, 400 quota units) when the stream ends — that
  track replaces the auto-captions and fills the watch page's "Show
  transcript" panel. The SRT is also always saved to
  `~/Documents/HermitSDR Transcripts/` (upload failures lose nothing).
  "Live captions + transcript" toggle in the YouTube Live window (OAuth mode,
  default on); the whole pipeline degrades gracefully — caption trouble logs
  a diagnostic and never touches the stream itself.
- New pure layer `Integration/YouTube/CaptionFormats.swift` (live-POST wire,
  SRT builder, captions.insert multipart) + caption fields on the
  YouTubeAPI builders — package-tested (`YouTubeCaptionsTests`, 14 tests).

### Changed
- **OAuth scope moved to `youtube.force-ssl`** (superset of the old plain
  `youtube`; `captions.insert` accepts only force-ssl). The granted scope is
  now stored beside the refresh token in the Keychain — an existing sign-in
  is detected as under-scoped and the one-time browser consent re-runs on
  the next Go Live. Approve it once and everything (including captions)
  works as before.

## [2026.0803_004] — 2026-08-03

**Skins are selectable again** (user report: hovering "Skin" under the
palette menu flashed the submenu open then collapsed it, highlight
flickering — unusable). Root cause: `ColormapMenu` observed the whole of
RadioState via @EnvironmentObject, so every publish (10 Hz S-meter,
skimmer, cluster…) re-evaluated its body while the menu was open, and
AppKit rebuilds an open NSMenu when its SwiftUI content re-renders —
top-level rows survive the rebuild visually, but any open SUBMENU (Skin,
Waterfall view, History — the latter two were latently flaky too)
collapses under the cursor on every rebuild. Fix: the menu now holds a
plain unobserved RadioState reference with keypath-derived bindings —
menu content is built fresh at open (checkmarks stay correct), and the
stable reference means SwiftUI skips the body on parent re-renders, so
an open menu is never rebuilt. Same reference-not-observation idiom as
the 9.71 timer-starvation class; apply it to any future Menu living in
a high-publish-rate hierarchy.

## [2026.0803_003] — 2026-08-03

**YouTube Live "server closed the connection" ROOT-CAUSED AND FIXED — it
was never the stream key.** The _003 diagnostics log (thanks, yesterday's
work) showed the tell: exactly 3073 bytes from the server = S0+S1+S2 and
nothing else — YouTube completed the handshake and never answered our
`connect`. Root cause: `sendConnectSequenceStart` announced an outbound
chunk size of 4096, then serialized the connect command at the 128-byte
DEFAULT — splicing type-3 continuation bytes into what a 4096-chunk
server consumes as payload. YouTube discarded the garbled connect and
idle-killed the TCP ~30 s later, which the old code (and yesterday's
coaching) misread as a bad key. **Proven by live A/B probe against
a.rtmp.youtube.com: split-at-128 framing → 0 bytes back; single-chunk →
WindowAck + PeerBW + `_result`.** Fixed by serializing connect (and the
FMLE trio + FCUnpublish) at the announced chunk size; regression pinned
in RTMPProtocolTests both directions (correct framing round-trips; buggy
framing must NOT parse). Also: a 20 s setup watchdog fails a stalled
ladder with the stage it died in (the Test-ingest client used to dangle
forever — Damon's log showed its 30 s corpse interleaving into the next
attempt), Go Live cancels an in-flight ingest test, and `closeHelp` now
distinguishes handshake-only closes (≤3073 bytes: "protocol-level, NOT
your key — file an issue") from post-connect drops (the real key
signature).

## [2026.0803_002] — 2026-08-03

**The crab can read the integration diagnostics** (user question: "is
there a log the crab is ingesting so it can assist with this?" — there
wasn't; now there is). New read-only `integration_diagnostics` tool (36th
tool, both providers — on-device Foundation Models + Claude): returns the
Discord status pair + the YouTube Live status plus the last 8 entries of
each window's connection-diagnostics log, timestamps and levels included,
fix-it hints attached to warnings/errors (trimmed for the small on-device
window). "Crab, why won't my stream connect?" now gets the actual failing
RTMP stage and its checklist instead of a shrug. Instructions teach it to
summarize the last error + fix rather than recite the log. Wired through
the standard four-site recipe (AICommand case, executor, FM Tool,
ClaudeToolCatalog Spec).

## [2026.0803_001] — 2026-08-03

**YouTube Live gets real diagnostics** (user report: gave it a stream key
and got "server closed the connection" with nothing beyond). The Discord
treatment, applied: a **Connection diagnostics** log in the YouTube Live
window shows every step of the RTMP ladder as it happens (TCP → handshake
→ connect → createStream → publish → media), with Copy/Clear for bug
reports. The key insight wired in: **where the connection died is the
diagnosis** — YouTube refuses a bad/expired/not-yet-activated stream key
by silently dropping TCP mid-sequence, so a close during the publish
sequence now coaches the key checklist (re-copy from Studio, the ~24 h
first-time live-streaming activation, right channel, no pasted
whitespace), a close during the handshake coaches network/firewall (it
never reached RTMP — not a key problem), and a close while live coaches
uplink/Studio. Also surfaced: NWConnection's `.waiting` state (a
firewalled port 1935 used to look like an eternal silent "Connecting…"),
explicit publish rejections (BadName → another encoder is on the key),
YouTube API errors with a Google Cloud checklist hint, and screen-capture
start failures with Screen Recording permission coaching. **Preflight**
checks run before any socket opens: URL-pasted-into-the-key-field,
whitespace/odd characters in the key, unparseable ingest URL (the key is
only ever logged masked: last 4 chars + length). New **Test ingest**
button (stream-key mode) runs the entire ladder and disconnects the
moment YouTube accepts the publish — validates the key end-to-end with
no screen capture and nothing streamed. New pure `YTDiag` coaching layer
+ `StreamDiagnostic`, package-tested (stage→hint mapping pinned).

## [2026.0802_009] — 2026-08-02

**Overnight whole-codebase bug sweep** (5 parallel review agents over
Discord/network, app+persistence, DSP+decoders, P1/P2 protocol, and
integrations+UI; every finding personally verified before fixing; 21
fixes, 1 TX-gated finding staged for review, not shipped).

Discord (the _007/_008 new code, highest priority): webhook-only mode's
notifications actually fire (the poll gate demanded a text-channel ID
that mode doesn't have); token-change restart now does a FULL teardown
(was leaking the voice streamer mid-stream and, with credentials
cleared, the poll timer forever) and is debounced 0.8 s (hand-typing a
token opened one gateway per keystroke, each IDENTIFYing a truncated
token); `startDiscord` reentrancy through the lazy Keychain load could
build two live services (duplicate gateway, orphaned audio tap) — didSet
retries now gate on `loadingKeychainToken` + a post-load re-check; two
service-side `onState` emissions hopped to main (off-main @Published
writes); pending gateway backoff reconnects die on stop()/start()
(generation counter — stale block double-opened sockets); manual
guild-ID typing no longer fires a channel fetch per keystroke (snowflake
gate); network-supplied application ID validated before the
force-unwrapped invite URL (crashable); the offline presence message is
no longer swallowed by the 10 s rate limit; webhook-only start posts the
online presence; duplicate "joined voice" log rows suppressed on server
mute/region events.

App layer: the `micChan` restore clamp no longer destroys the saved TX
mic channel when the interface is absent at launch (stale-UID channel
count falls back to the 1-ch system default; now clamps only against a
PRESENT device); ALE heard log written `.atomic` (torn file = whole
history lost); DX cluster node label colors are launch-stable
(deterministic UUID hash replaces per-process-seeded `hashValue`); five
filename date formatters pinned to en_US_POSIX (Buddhist/Japanese system
calendars rendered e.g. 25690802 in export names).

DSP: noise-blanker threshold floored at 1.5 (a hand-edited/corrupt
Settings.plist value ≤ 1 inverted the reference tracker into sustained
audio-chewing); WEFAX 60 LPM phasing fold gated on one full fold span of
history (enable-mid-tone wrapped the fold into unwritten ring samples
and could mis-phase the chart).

Integrations/UI: the YouTube Live window now OBSERVES its service —
status flips, error rows, and the LIVE badge repainted only on unrelated
app publishes (split into an @ObservedObject pane); the multimeter's
60 Hz ballistics moved off a stored `Timer.publish` (the 9.71
publish-storm starvation class) onto a `.task` loop; EiBi schedule cache
written `.atomic` + a load-path sanity floor falls back to the bundled
snapshot over a torn cache; cancelling Ask-the-Crab (Claude) mid-turn
now persists the exchange — tools that already executed no longer vanish
from history (the model would contradict or re-run them); AMF0 string
encoding truncates payload WITH the declared length (a >64 KiB string
would have desynchronized the whole RTMP stream — latent).

Protocol: no findings shipped — the full P1/P2 byte-map, length-guard,
pacing, and lifecycle audit came back clean. One TX-gated finding
(disarm during the unkey tail truncates the roger beep and leaves a
keyed dead carrier; fix is `txRFHot` in `disarmTX`) is STAGED on top of
this release for review — not in this build.

## [2026.0802_008] — 2026-08-02

**Discord setup, de-portaled** (user report: "too many workflows on the
Developer Portal side, and I'm technical"): the portal is now one step —
create the app and copy the bot token. Everything else moved in-app, or
away from the bot entirely. (1) **Webhook easy mode**: paste a channel
webhook URL (one right-click in Discord: channel → Integrations →
Webhooks → Copy URL) and notifications + `/waterfall` snapshots post
with **no bot, no token, no IDs, no gateway** — the service runs
webhook-only, `postEvent`/`postImage` route through the webhook (which
wins over the bot path when both are set), and a **Test webhook** button
validates then posts a real message. The URL embeds its own secret, so
it lives in the Keychain like the token (never in defaults or the
Settings.plist mirror). (2) **Invite bot button**: the app derives the
application ID from the token (READY, or `/oauth2/applications/@me`) and
opens the browser on an invite URL with scopes + exactly the needed
permissions (view/send/attach/connect/speak = 3181568) pre-baked —
the OAuth2 URL Generator workflow is gone. (3) **Server & channel
dropdown pickers**: the bot lists its own servers
(`/users/@me/guilds`, auto-refreshed on READY) and the picked server's
channels (type-filtered: text/announcement vs voice/stage, sidebar
order) — Developer Mode and Copy-ID are gone; a lone server
auto-selects, manual ID fields remain as a disclosure fallback, and a
stored ID not in the fetched list stays selectable. Setup checklist
rewritten around the two paths. New pure `DiscordDirectory` parsers +
invite/webhook helpers, package-tested.

## [2026.0802_007] — 2026-08-02

**Discord connection tests** (user request — Discord setup was failing
silently): new **Test text** and **Test voice** buttons in the Discord
settings window. Both run a staged REST diagnostic ladder where each rung
only runs after the previous one passes, so the first error in the log is
the actual problem, not a cascade: token identity (`/users/@me`, flags
user tokens vs bot tokens), guild membership (`/guilds/{id}` — a bot
that was never invited is the top cause of the silent voice-join
timeout), channel fetch (exists? visible? right **type** — text vs
voice vs stage/forum/category? belongs to the **configured** server, not
one pasted from elsewhere?), then a definitive action: Test text posts a
real message to the channel (403 split into can't-see vs can't-post
coaching); Test voice hands off to the real gateway join with its
existing timeout coach. New pure helpers in `DiscordDiag`
(`channelTypeName`, `identityCheck`, `guildFetchHelp`, `guildCheck`,
`channelCheck`; `preflight` generalized to name the channel kind) are all
package-tested. Tests run even while the gateway is down — REST-only
rungs isolate token/ID problems from gateway problems, and the ladder
opens with a gateway-state line.

## [2026.0802_006] — 2026-08-02

**Hover bubbles everywhere** (user request: sweep the whole UI): the
instrument-styled hover bubble from `_005` now covers every window —
main chrome and its seven control-bar popovers (DSP, display, RIT/XIT,
filter, RX EQ, settings, time machine), all decoder windows, TX Meters
and the TX Audio Chain rack, DX Cluster, LoTW, QSO Log, Stations Heard,
Multimeter, Discord, YouTube Live, Network Speakers, Ask The Crab,
Media Deck (pad editor included), Tuning Device, Keys, Connect sheet,
Software Update, About. **359 tips total**: ~190 existing descriptions
converted verbatim plus **~110 newly written** for controls that never
had any — Floor/Ref sliders, frequency entry, RIT/XIT, filter shift,
squelch, RTTY baud/shift conventions, ALE channels, rack slot
reorder/amount, the entire YouTube Live panel, LoTW credentials,
Discord voice, Multimeter functions, Media Deck editor, updater
buttons, and more. Native `.help` remains only where hover plumbing
can't reach: AppKit-backed menu items, one MapKit annotation, and
Bandscope's whole-window hint.

## [2026.0802_005] — 2026-08-02

**Hover bubbles in TX Controls** (user request): every control in the
TX window now explains itself in an instrument-styled bubble overlay on
hover (~0.4 s), replacing the native tooltip there — panel surface,
hairline border, skin-tokened, clamped to the window, flips above the
control when there's no room below, never intercepts the mouse. New
`Views/HoverTips.swift`: `.hoverTip("…")` tags a control (anchor
preference carries text + frame up the hierarchy), `.hoverTipHost`
renders the single bubble at the window root — 49 controls converted,
reusable window-by-window. Popover/sheet interiors (PWR CAL, save
dialog) keep native `.help` — preferences don't cross into separate
window hierarchies. The main-window banner and the shared RX/TX EQ
fader readouts also keep `.help` for now.

## [2026.0802_004] — 2026-08-02

**Expander ratio** (user request, dbx 286s-style): the TX noise gate was
always a downward expander with a fixed 2:1 slope — it now has the
missing knob. **Ratio 1.5:1–10:1** (default 2:1 = the historical
behavior, bit-identical: the slope multiplier is exactly 1.0 there) sets
how many dB the output drops per dB below threshold; depth still caps
the total cut and release still sets the close speed. The TX window row
is relabeled **Expander** with the Ratio slider joining Rel/Depth.
Pinned by `testNoiseGateRatioSteepensSlope` (relative slopes exact:
ratio 4 cuts 3× ratio 2's dB) plus the untouched legacy gate test
passing unchanged. Persisted as `txGateRatio`.

## [2026.0802_003] — 2026-08-02

**TX EQ ghost curve** (user question: "should the EQ track the
profile?"): each TX profile carries a hidden voicing stage — passband
edges plus a 3-band EQ (250 Hz shelf / 2.2 kHz presence / 3.5 kHz
shelf) — that never showed anywhere, so switching profiles looked like
it did nothing to tone. The 8-band user EQ now draws the selected
profile's composite voicing response as a dashed ghost line behind the
faders: the real 513-tap bandpass response × the real RBJ biquad
responses, single-sourced so the drawing can never drift from the chain
(`TXProfile.voicingEQ` now builds the chain's biquads AND the curve;
`Biquad.magnitudeDb` is pure coefficient math; pinned by
`testTXVoicingCurve`). Custom profiles resolve to their base voicing.
The user EQ deliberately stays independent — your mic correction
survives profile switches; the ghost shows what it sits on top of.

## [2026.0802_002] — 2026-08-02

**Hardware KEY/PTT jack now keys the transmitter** (user report: a
mechanical switch in the SquareSDR front-panel KEY/PTT jack T/R-switched
the radio but produced zero RF — the radio keys its own relay in
firmware, but the host never noticed, so no MOX, no TX IQ, nothing on
the wattmeter). The radio reports the jack state over the protocol (P1:
EP6 C0 bits [2:0] PTT/dash/dot, present in every status frame; P2: HP
status byte 4 bits [2:0] PTT/dot/dash — ANAN PTT and key jacks
included), and HermitSDR now edge-detects it and drives the exact same
interlocked keying path as the PTT button: ARM required, USB/LSB/AM/CW
on a live connection, roger-beep tail, aircheck, RX freeze — all of it.
Unarmed or wrong-mode presses are refused with the usual explanation
(the radio still T/R-switches itself; that part is firmware, not ours).
A hardware press never cuts short a software over and vice versa — only
the side that keyed may unkey. In CW mode a straight key in the jack
keys the clean carrier (PTT semantics with the 10 ms envelope — fine
for testing, not a speed-key path). Hardware validation: Damon's
switch + wattmeter.

## [2026.0802_001] — 2026-08-02

**"Wide ESSB" TX profile** (user request): a full-range eSSB voicing at
**50–4550 Hz** — real chest bass at the bottom, the classic "4.5k" eSSB
width at the top. Gentle +3 dB low shelf and +2 dB air, feather-light
1.7:1 leveling; sits next to ESSB Wide (100–4000) in the profile picker.
The 50 Hz low edge dips below the Hilbert modulator's ~70 Hz
clean-quadrature floor, so bottom-octave image rejection is now pinned by
a regression test (`testTXWideESSBProfile`: 4.3 kHz passes Wide ESSB and
is rejected by ESSB Wide; a 100 Hz tone passes and stays single-sideband
by >30 dB). Preset-table addition only — no TX processing-path changes.

## [2026.0801_006] — 2026-08-01

**Review-sweep bugfixes** — four parallel review agents read everything
new since this morning (Claude provider, crab voice/skeds/scout, antenna
+ CAT, the TX EQ tap and instrument components); every finding was
verified against the code before fixing. Nothing here changes behavior
you'd bug-check visually — the redesign target from `_005` is unchanged.

TX safety (the two that mattered):
- **TX-antenna interlock now covers the unkey tail.** `txKeyed` drops the
  instant PTT releases, but MOX stays up while the faded voice remainder
  and roger beep drain (up to 1.5 s) — the picker, rigctl `Y`, and the
  crab could all swap the Alex relay under PA power mid-beep. The
  interlock (and the crab's refusal) now key off `RadioEngine.txRFHot`,
  which stays true until MOX actually falls.
- **rigctl `Y n` while transmitting is refused whole.** It used to move
  the RX side and quietly refuse only the TX half — `y` then reported the
  new jack as truth while the PA stayed routed to the old one (the
  "keyed cal script aims at the dummy load, next over radiates on the
  air antenna" trap). Refused sets push the unchanged truth to the CAT
  mirror instead.

CAT / antennas:
- The CAT antenna mirror no longer goes stale: the RX-antenna didSet and
  connect/disconnect port-count changes push state immediately (before,
  a disconnected radio advertised 3 ports forever and `Y 2` returned
  success for a silent no-op).
- The connect-time antenna clamp is bracketed like the LNA clamp — it no
  longer grinds a remembered EXT1/ANT2 band preference down to ANT1 when
  the HL2 connects.
- Antenna phrase parsing: the first digit decides ("ANT12" was ANT2), and
  a bare "antenna" no longer silently means ANT1 — the crab asks which
  jack instead of throwing a relay you never named.

Crab (voice, skeds, scout, provider):
- CrabEars guards the zero-Hz input format (no mic connected used to be
  an uncatchable AVAudioEngine crash), refuses double-starts during the
  async permission hop (two engines, hot-mic leak), always ends the
  session on a recognizer error (an error after partials left the mic
  hot forever — the words heard so far are delivered, not lost), and
  retains its SFSpeechRecognizer for the session.
- The mic button always works while listening (a co-host interjection
  used to trap a hot mic behind a disabled button), and a transcript that
  can't send stages into the draft field instead of vanishing.
- Sked times: 1–2 digit input is a bare hour — "the net's at 7 UTC" now
  means 0700Z, not 0007Z. The persisted sked wire format is pinned by a
  canned-JSON test so future fields must decode as optional.
- Band scout only claims "cluster connected" when a cluster is enabled.
- Claude provider: history saves are generation-guarded (a slow reply
  can't resurrect a conversation you cleared), the context-overflow trim
  can no longer strand an orphaned tool_result at the head (an API-400
  loop), cancelled asks no longer clobber the next question's thinking
  state, and `set_volume` clamps before integer conversion.
- Crab commands issued through a cancelled turn now actually stop — the
  executor hop kept Task cancellation intact instead of severing it.

TX EQ meters:
- The per-band tap no longer allocates: the scratch-buffer copy was COW'd
  into 8 fresh allocations per feed block; the bandpasses now run
  sample-wise accumulating only the peak (the transmitted IQ stays
  bit-identical — pinned by test).
- The display is dark during TUNE/two-tone/CW (those synthesize RF past
  the chain, so the meters were showing the room mic, same reasoning as
  the IMD gate) and band envelopes reset at key-down (re-arming used to
  replay the previous session's peaks as ~1.8 s of ghost bars).
- `EQBandSlider` takes its dB range as a parameter — the RX EQ shares the
  control and was silently riding on the two ranges being equal.

## [2026.0801_005] — 2026-08-01

**The compact-instrument redesign** (CODEX-DESIGN.md, executed phase by
phase with visual gates) — HermitSDR's chrome now reads as RF test
equipment instead of enlarged macOS defaults, with the waterfall as the
centerpiece of a contiguous panel frame. **Plus a live TX EQ.**

The design system:
- `InstrumentMetrics` (2/4/6/8 pt spacing scale, 20/24/28 pt control
  heights, 2 pt radii, the 62/46 label/value columns, 10–11 pt type)
  and nine new semantic `SkinTokens` per skin (surfaces, border, text,
  selection, rx-green, armed-amber, danger-red, disabled).
- Reusable components: instrument buttons, illuminated lamp toggles,
  latched text buttons, adjoining segment banks, status chips/lamps,
  `ValueSliderRow`, `MonoValue`, uppercase section labels.

Converted end to end: header, both control-bar rows, status bar, DSP/
Display/gear/filter/RIT-adjacent popovers, decoder windows, side
panels, the crab window, and TX Controls (last, under a safety
protocol — interlock conditions, tooltips, and bindings verified
untouched; PTT/TUNE/2-TONE keep their lit/dim interlock encodings).

- **TX EQ, jazzed**: spectral band colors (warm 63 Hz → cool 8 kHz),
  a ±12 dB scale with gridlines, taller faders, and **live per-band
  modulation columns** while armed — a read-only 8-band envelope tap
  on the same pre-limiter point as the mod scope (bit-identical-IQ
  pinned by test), fed through the 30 Hz meter tick.
- **Flux Radio fixed**: six windows hard-coded the Hermit navy over
  the skin since skins shipped; all follow the skin now, and the
  selection accent renders per-skin (Hermit amber / Flux cyan).
- Main-window minimum re-derived for the new chrome: 1240 → 1270, with
  the root layout now leading-pinned so an over-wide bar can only ever
  clip at its trailing edge.

## [2026.0801_004] — 2026-08-01

**Antenna follow-ons + the rest of the crab slate (#54).** The morning's
per-radio antenna model grows its control surfaces, and the crab learns
its last six planned tricks — including a Claude API brain and a voice.

Antennas everywhere:
- **Crab `set_antenna` tool** — "put RX on the transverter input" routes
  a jack the connected radio actually has; TX swaps are refused while
  transmitting.
- **rigctl CAT antenna** — `Y n` / `y` (`\\set_ant` / `\\get_ant`)
  select ANT 1–N (bounded by the radio's jack count); `Y` moves RX and,
  when unkeyed, TX with it. RX-only inputs report antenna 0.
- **Stream Deck `DeckAction`s** — `setRXAntenna` / `setTXAntenna` /
  `cycleRXAntenna` join the shared action model for #52's next phase.
- **Model-level TX-antenna interlock** — the hot-relay lock that lived
  only in the TX window's disabled picker now lives in `txAntenna`
  itself, so CAT, deck, and crab paths can't swap the Alex relay under
  PA power.

The crab (#54 knowledge → full slate):
- **Claude API provider** — pick "Claude API" under the new gear in the
  crab window: `claude-opus-5` with the full 41-tool table, prompt-cached
  instructions, and a tool-use loop. API key lives in the Keychain
  (never the plaintext settings mirror); on-device stays the default.
- **Band scout** — "which band is open?" ranked from 15 minutes of DX
  cluster spots + Kp + time of day (`BandScout`, package-tested).
- **Net/sked memory** — "the 3905 net is 0100Z on 3.908 LSB, daily" →
  a ⏰ toast + chat line ~10 minutes before every occurrence
  (`SkedEngine` UTC math, package-tested; persists like watches).
- **Fix-my-audio** — RX audio doctor: mute, buried volume, closed
  squelch, pinched filter, needless attenuation, forgotten notches;
  `apply` fixes the safe knobs (overload-doctor pattern).
- **Voice** — a mic button dictates to the crab (on-device speech when
  available; auto-sends on final transcript) and "Speak replies" reads
  answers aloud. New speech-recognition privacy string.
- **Co-host mode** — while connected, the crab chimes in on its own
  every few jittered minutes: spots, conditions, whatever's on the air.
  Rides the 60 s watch clock; off by default.

Suite: +4 test files (SkedMemory, BandScout, ClaudeWire/catalog
dispatch, rigctl Y/y) plus antenna-parse and DeckAction round-trips.

## [2026.0801_003] — 2026-08-01

**Every radio now shows its antennas.** The header RX/TX antenna chips
appear for every connected radio, sized by how many ANT jacks the
hardware actually has — a new `HPSDRLink.antennaPortCount` capability
(HL2/SquareSDR: 1, ANAN-7000/Orion-class: 3). Single-jack radios get
static ANT1 chips (nowhere else to route); multi-jack radios keep the
full switch menus.

- `RXAntenna`/`TXAntenna` extracted to `Protocol/Antennas.swift` with
  per-model `available(ports:matrix:)` lists, package-tested
  (`AntennaSelectionTests`) — every picker now lists only jacks that
  exist, instead of a hardcoded `allCases`.
- Connect-time clamp: a persisted or band-memory antenna pick from a
  bigger radio (e.g. EXT1 from an ANAN session) lands on ANT1 when the
  connected radio doesn't have that input — same class as the LNA range
  clamp, and offline band-hopping still applies memories verbatim.
- Chips hide during file replay (no live jacks to show).

## [2026.0801_002] — 2026-08-01

**The #55 post-mortem: no DSP bug — four stacked measurement artifacts**
(and one real operator trap). A CAT-instrumented shack session traced
the "positive-peak ceiling not observable" finding to: the mod scope
drawing abs-max bins (cannot show asymmetry); aircheck file peaks being
the roger beep (0.700 FS, appended by design — every file "railed"
identically); the file-player level parked at 1% (a two-tone whispering
at 14% modulation); and steady two-tone physics (the +peak ceiling
needs transient program). Full-level confirmation on the dummy load:
tap +0.960/−0.950, 11.4 W peaks — chain healthy, matching the package
harness within 2%. #55 closed.

- **File level readout now shows ×-multiplier** (like Mic gain) instead
  of "%", and turns orange below 0.1× — "1" reading as 1% put an
  operator's AM at 14% modulation with no visible tell.
- **Warmth rack unit honors "exact bypass" at amount 0** — its low
  shelf used to keep coloring the audio with the knob fully down.
- New `TXAMHarnessTests`: an AM calibration harness reproducing the
  operator configuration with deterministic two-tone — pins the healthy
  limiter rails, per-stage non-starvation, symmetric control, and the
  1%-level undermodulation signature, with the measurement lessons
  documented in-file.

## [2026.0801_001] — 2026-08-01

**TX gate cleared — the four staged sweep fixes ship**, validated on the
dummy load (operator session, ANT 1): beeped unkeys clean ×3 with zero
underruns; disarm-mid-over beep confirmed making RF on the wattmeter;
airchecks verified closing per-over with sane headers (the previous
build left a 27 MB runaway file recording off-air mic audio — the bug
in the wild); C-QUAM/asymmetry interlock validated as no-regression
against the published build with a deterministic two-tone source.

- **Aircheck closes on force-unkey and disarm** — SWR trip, TX INHIBIT,
  stream-watchdog, or disarm no longer leave the recorder running on
  your off-air mic with an unfinished WAV header.
- **Roger beep renders outside the ring lock** — the up-to-1 s beep
  synthesis + FIR chain used to hold the lock that paces the radio's
  DUC (~6 ms cushion), risking an on-air glitch at the voice-tail/beep
  boundary. The ring now takes a microseconds-cheap append.
- **Asymmetric AM and C-QUAM are mutually exclusive** — the polarity
  follower's sign flips never reached the stereo difference path, which
  would decode as a hard L/R channel swap toggling on syllables.
- **Disarm zeroes drive after the unkey tail** — disarming mid-over on
  P2 used to transmit the voice fade and roger beep at zero drive.
- Follow-up filed as #55: the +125% positive-peak ceiling is not
  observable in processed audio on ANY recent build (pre-existing;
  measured this session with a two-tone control on both builds).

## [2026.0731_007] — 2026-07-31

**The overnight bug sweep: 43 verified fixes across seven subsystems**
(8 parallel review agents over every recent subsystem; every finding
verified against the code before fixing; 4 additional TX-chain findings
are staged separately for operator review per the TX gate).

*Media Deck (7):* stale completion no longer tears down a re-pressed
pad's fresh session; pausing a looping clip at the loop boundary stays
paused; the debounced deck save flushes at quit; a previewed editor
clip can't outlive the sheet (ESC included); Cancel no longer kills pad
playback the editor didn't start; drag/drop and slot-swap are edit-mode
only; an unreadable/newer deck document moves aside instead of being
overwritten by the next edit.

*YouTube Live (12):* OAuth broadcasts now actually go live
(enableAutoStart/AutoStop + monitor stream off — the old ready→live
call was guaranteed-rejected and try?-swallowed); the OAuth loopback
ignores favicon/prefetch requests instead of aborting consent, takes
its completion under a lock (double-resume crash), and times out after
5 min; a server close during RTMP setup now surfaces ("check the
stream key") instead of pinning "Connecting…"; audio+video share one
epoch (lip-sync) and overflow drops advance the audio clock; screen
capture death and repeated VT encode failures are detected (delegate +
session rebuild); RTMP send gets backpressure (sheds inter-frames,
resyncs on keyframe) and error propagation; the chunk reader parses
2/3-byte basic headers and fmt-3 extended timestamps (the ~4.66 h
desync); createStream's server Double converts safely; stop() during
OAuth startup can't resurrect the stream; the stop-time transition
refreshes its expired token and failures also end the broadcast.

*Audio infrastructure (4):* switching the output picker back to
"Default" actually rebinds (was stuck on the last device — BlackHole,
failover targets — forever); the restart-storm breaker LATCHES instead
of duty-cycling the HAL hammering every 30 s; the mic delivery watchdog
backs off exponentially (1→30 s) instead of hammering a dead input at
~1 Hz; ClipPlayer detects engine death so the voice-check transport
can't wedge in "playing".

*CASCADE + skimmer (3):* the ARQ sender no longer false-ACKs unsent
frames on >128-seq queues (a 13 KB message died silently) and bounds
its window to the receiver's 8-seq acceptance span (retry-storm →
spurious link failure); two new pinning tests. The Metal channelizer
recomputes metrics on CPU when a batch fails mid-drain (the failed
batch could scribble the GPU metrics buffer).

*Ask The Crab (8):* streaming replies address their bubble by ID so
Clear-mid-turn can't overwrite receipts; explicit VHF/UHF MHz values
clamp honestly instead of silently tuning kHz ("146.52 MHz" ≠ 146 kHz);
the storm-failover toast auto-clears (20 s) and toast lifecycles no
longer race; clear_watch matches exactly before falling back to
substring ("5" no longer deletes K5RSA); Enter-while-thinking no longer
eats the typed question; identify_signal keeps a running best across
polls (intermittent CW); the mode tool no longer advertises FM; model
availability re-checks live ("still downloading" is no longer forever).

*RX/DSP (6):* PSKReporter and the ALE heard/LQA log are gated during
file replay (real uploads/log pollution from replayed recordings);
time-machine bookmarks created while shifted land on the true event
time, and bookmarks from continuous decoders (CW/RTTY/ALE) record the
CURRENT dial, not the enable-time one; RF Vision click-tune offsets
USB-suggested signals into the passband (they landed at 0 Hz audio and
vanished); the time machine refuses to engage while the sub-RX runs
(mixed time epochs in one audio stream) and the slider says why.

*App layer (3):* leaving VPN Mode clamps the snapshot's sample rate to
the connected radio (an ANAN-era 1536 k snapshot desynced every overlay
on an HL2); the Settings.plist mirror now exports AFTER the final
settings flush at quit (last-moment changes made it to defaults but not
the mirror); shared toast helper (above).

## [2026.0731_006] — 2026-07-31

**The Virtual Media Deck lands (issue #24, Phase 1).** Tools ▸ Media
Deck… opens a broadcast-soundboard grid of programmable pads that play
local audio clips — station IDs, sweepers, sound effects, net-control
beds.

- **Pages + grid presets** (3×5 / 4×6 / 5×8), sparse slots — shrinking a
  grid hides off-grid pads without deleting their configs.
- **Per-pad config:** title, emoji face, color, gain (0–2×), start/end
  trim, loop, and press policy (Restart / Pause-Resume / One-shot).
- **Edit mode:** click a pad to configure, drop an audio file from
  Finder straight onto a pad, drag pads between slots to rearrange;
  per-pad context menu (Edit / Stop / Clear).
- **Playback:** one engine session per active pad (the ClipPlayer
  lesson — no shared-graph glitches), per-pad output device routing
  (system default or any CoreAudio output), live progress bar, paused /
  missing-media / failed states on the pad face.
- **STOP ALL** (⌘.) halts everything instantly; master volume rides all
  playing clips live; activity lamp shows when any pad is sounding.
- **Persistence:** versioned JSON document in Application Support
  (atomic writes, newer-version documents refused rather than mangled);
  missing files keep their pad config and flag for relinking.
- Buttons bridge to the shared `DeckAction` model, so a future physical
  Stream Deck key can fire the same clips (#52).
- Radio TX routing is deliberately **not** in Phase 1 — it arrives in
  Phase 2 behind explicit interlocks per the issue's transmit
  safeguards.
- New pure-layer test suite `MediaDeckTests` (13 tests: document
  round-trip + version gate, policy state machine, trim math,
  off-grid survival, DeckAction bridge).

## [2026.0731_005] — 2026-07-31

**Shack-session polish from the validation day.**

- **TX Controls window can no longer restore itself too narrow** — macOS
  was restoring the pre-relayout 440-wide saved frame over the new
  layout's 820 minimum and silently clipping the entire right column
  (processing rack, Aircheck toggle) off the window edge.
  `.windowResizability(.contentMinSize)` makes restored frames honor the
  content minimum.
- **IMD3 readout capped at "≥60 dB"** — a pure tone pair with products
  below the noise floor used to display an absurd "IMD3 155 dB".

Validated on the dummy load this session (see issues #13/#53/#34):
TUNE + 2-TONE keying, SSB voice PTT, talk-power coach, aircheck logger
(format/duration/content verified), roger beep placement (clean gap
after the final word), AM carrier + upward modulation, Optimod AM
positive-peak engagement (22× positive-peak density), full-drive
verification of the new power cal (app 137 W vs Bird ~120 W).

## [2026.0731_004] — 2026-07-31

**TX Meters honesty during built-in TUNE/2-TONE.** Caught live in the
dummy-load session: the built-in test tones are synthesized directly at
the modulator (chain bypassed), so the IMD3 readout and mic coach were
grading the *idle live mic* — a monitor sidetone looping back
acoustically graded as a red "DIRTY" tone pair while the transmitted
signal was clean by construction.

- IMD3 readout suppressed while TUNE or 2-TONE own the output — it's
  only meaningful when the chain carries the program (two-tone file
  through the file player, or voice).
- Mic coach line shows "TEST TONE — MIC METERS IDLE" instead of voice
  advice during test tones.

## [2026.0731_003] — 2026-07-31

**The ANAN was a 120-watt radio all along: Bird-43 dummy-load
calibration (#34).** First hardware-validated power cal — an 8-point
scripted TUNE sweep (10–100% drive, driven over the new rigctl TX
automation) against a Bird 43 with 25/50/100/1000 W elements.

- **P2 forward-power cal `k` 0.28 → 0.122** (log-LSQ over 7 Bird
  points; per-point spread 0.106–0.138, best-resolution points at
  0.119). The old 0.28 was circular — it trusted PA-current telemetry
  whose own fit assumed the same wrong power. pihpsdr's 0.12 was right.
  Full drive is ~120 W, not ~60 W.
- **PA current fit rescaled by the same 2.295×** (slope 0.0101725 →
  0.02335, offset 3.0 → 6.885): 17.5 A at full drive → 49.6% PA
  efficiency at 13.8 V, coherent class AB across the whole sweep. The
  near-zero under-read (#34) remains until a DC-ammeter measurement;
  the untrusted-region floor is now stamped per connection (P2 2.3 A,
  HL2 unchanged at 1.0 A) so readings in the rescaled fit's fuzzy zone
  show "—" instead of a precise-looking wrong number.
- Measured sweep (drive → Bird): 20% → 2 W, 30% → 7.5 W, 40% → 19 W,
  55% → 46 W, 70% → 77 W, 85% → 100 W, 100% → 120 W into a 1.0:1
  dummy load (SWR 1.00–1.03 app-side throughout).

## [2026.0731_002] — 2026-07-31

**TX Controls relayout: wide two-column window, operate controls always
reachable.** Shack report: the rack had grown so tall (reverb, gate,
Comp+, Mic NR, aircheck…) that the fixed stack outgrew the screen and
the ARM switch was pushed off the top with no way to scroll to it.

- **Pinned operate core** — state/frequency header, then ARM + PTT +
  TUNE + 2-TONE on ONE row, then TX ANT / SWR guard / quick-log, then
  Drive + Mic gain side by side. These never scroll.
- **Two-column scrollable rack** — voicing (source/file/mic, profile,
  FX + variable reverb, beep, EQ) on the left; processing + monitoring
  (Mic NR, gate, de-esser, comp/Comp+, AGC, AM controls, monitor,
  voice check, aircheck) on the right, in a ScrollView.
- **Pinned bottom** — mic/ALC meters, telemetry strip, underrun lamp,
  PWR CAL, condensed safety line.
- Window is now wide-and-short: default 940×660 (min 820×560) instead
  of 440×790.

## [2026.0731_001] — 2026-07-31

**CAT grows TX-automation hands: scripted dummy-load sweeps over rigctl.**

- **rigctl `L`/`l RFPOWER`** — get/set TX drive over CAT (hamlib 0–1
  scale ↔ the app's 0–100 %). Same finite-range boundary validation as
  `set_freq`.
- **rigctl `U`/`u TUNER`** — key/release the steady TUNE carrier
  remotely, and **`U`/`u TWOTONE`** (HermitSDR extension) for the
  700 + 1900 Hz IMD pair. Both run through the same model-level guards
  as the UI buttons: ARM interlock, never over a live voice over,
  mutually exclusive with each other.
- **Telemetry readback levels** — `l RFPOWER_METER_WATTS`, `l SWR`, and
  `l PA_CURRENT_A` (extension) mirror the TX telemetry at poll rate, so
  a power-cal sweep script (issue #34) can log the app's estimates next
  to the external wattmeter readings.
- `RigctlServer` command parser is now covered by the package test suite
  (`RigctlServerTests`, incl. the "F nan" trap regression).
- **Fixed: loopback-only CAT never started** (broken since 2026.0728_006).
  Setting `requiredLocalEndpoint` *and* passing `on: port` to
  `NWListener.init` throws EINVAL, so enabling CAT silently snapped the
  toggle back off. The endpoint already carries the port; the listener is
  now created without the redundant argument. LAN mode was unaffected.

## [2026.0730_007] — 2026-07-30

**The crab passes the Extra exam: band plan + award bookkeeping (35 tools).**
Knowledge group of #54 complete.

- **`band_plan`** — "where can I run AM tonight?" gets a real answer: a
  bundled **US/FCC Part 97 table** (160 m–6 m, post-2006 class splits —
  Extra/Advanced/General/Technician segments, 60 m channels with the
  100 W ERP note, 30 m's no-phone-ever) plus **conventions** labeled as
  such: the AM windows (3885, 7290, 29.0–29.2 …), FT8 calling
  frequencies, SSTV spots. Ask with a mode and/or band — or with
  nothing, and it reports what's legal **at the current dial**,
  most-permissive class row per mode family. Table is package-tested
  (`BandPlanTests` pins the class splits the crab will be quoted on).
- **`award_progress`** — DXCC straight from the QSO log: unique entities
  worked and LoTW-confirmed (entity-level, resolved through cty.dat),
  distance to the 100, best bands, and per-band counts on request. Pure
  `AwardTally` counter, package-tested (dedupe across calls from the
  same entity, confirmation at entity level).

## [2026.0730_006] — 2026-07-30

**The crab turns clinician: overload doctor + modulation coach (33 tools).**
Two more from the #54 bundle.

- **`overload_doctor`** — "why does everything sound like splatter?" Reads
  the ADC overflow lamp and the gain ladder (LNA, digital ATT, S-meter)
  and explains the physics: the step attenuator sits *after* the
  converter, so it can't cure ADC clipping — the LNA is the knob. With
  `apply` it actually drops the LNA 6 dB (clamped to the radio's range)
  and reports the move; at the LNA floor it says so honestly (external
  attenuation territory). Healthy front ends get a status line plus
  headroom advice (drop unneeded ATT, consider Auto-LNA).
- **`modulation_coach`** — "how's my audio?" Reads the live TX meters
  (mic-clip latch, compressor/limiter split, ALC, speech-gated talk
  power, PAPR) and coaches: clipped source → fix the interface gain;
  limiter shaving > 1.5 dB → flat-topping; heavy ALC → overdriven chain;
  low talk power → raise gain; peaky voice → compressor/Leveler. Clean
  chains get told they're clean. Read-only — it never touches the TX
  chain, and requires TX armed (the meters only run while armed).

## [2026.0730_005] — 2026-07-30

**Aggregate-audio defense-in-depth: storm failover + picker warning.**
Follow-up to the _001 lockup fix after a report that the lockup can still
occur — layered protection that doesn't wait on the root cause.

- **Storm failover**: when the config-change restart breaker opens (5
  restarts in 30 s), the engine no longer just leaves audio dead — it
  abandons the storming device and binds a safe **non-aggregate** output
  (built-in speakers preferred), restarting once. One-shot per storm: if
  the safe device also storms, the breaker stays open for real. A toast
  tells the operator what happened and why; a deliberate device pick or
  reconnect returns to their choice.
- The failover overrides follow-the-system-default too — the two-monitor
  lockup case is exactly "the system default *is* the aggregate".
- **Device picker warning**: aggregate/auto-aggregate outputs are now
  flagged "⚠️ aggregate" in the speaker menu
  (`kAudioDevicePropertyTransportType` surfaced through
  `AudioDevices.Device.isAggregate`).

## [2026.0730_004] — 2026-07-30

**Crab watches (31 tools).** The initiative group of #54: "let me know
when…" now sticks.

- **`add_watch` / `list_watches` / `clear_watch`** — persistent watches,
  three kinds: a **callsign** appearing on the DX cluster (exact call or
  a `VP8*` prefix), a **shortwave station** coming on the air (checked
  against the EiBi schedule clock every minute), and the **Kp index**
  reaching a threshold (checked on the hourly NOAA fetch). Watches
  survive relaunch (same persistence idiom as bookmarks).
- When a watch hits, the crab posts a line into the chat's action feed
  AND slides a toast over the waterfall (auto-dismisses in 8 s; the chat
  line stays). Per-kind refire cooldowns — spots 30 min, stations 6 h,
  Kp 3 h — keep an armed watch from nagging.
- Matching logic is its own pure subsystem
  (`Integration/AI/CrabWatches.swift`) in the SPM package with a full
  test suite (wildcards, cooldowns, kind phrasing, Codable round-trip).
- Honest edges: adding a callsign watch with no cluster node connected
  says so; an unparseable Kp threshold is rejected at add time.

## [2026.0730_003] — 2026-07-30

**Callsign intelligence (28 tools).** First checkbox of the #54 knowledge
group: ask the crab "who is JA1NUT?" and get an actual briefing.

- **`callsign_info`** — DXCC entity, continent, and CQ zone for any
  callsign (via the bundled/weekly-refreshed AD1C cty.dat), the
  most-wanted rank when the entity is rare, **beam heading and distance**
  from the operator's grid square (the PSKReporter `stationGrid`
  setting; the crab tells you where to set it if it's empty), and a QSO-
  log cross-check: worked-before (with QSO count + LoTW state), new-call-
  but-worked-entity, or the money line — **ALL-TIME NEW ONE**.
- `CountryFile` now keeps the header metadata it used to discard
  (continent, CQ zone, lat/long — cty.dat's west-positive longitude
  normalized to east-positive, pinned by test).
- New pure `Maidenhead` helper (4/6-char locator → coordinates, haversine
  distance, initial great-circle bearing, 16-point compass) in the SPM
  package with its own test suite.

## [2026.0730_002] — 2026-07-30

**The crab reads the mail (27 tools).** First checkbox of the #54 senses
group.

- **`read_transcript`** — "what's he sending?" now works: the crab reads
  the live decoded text from the **CW**, **RTTY**, or **ALE** decoder
  (last ~400 characters, newline-flattened) and can summarize or quote
  it. Stale text from a since-disabled decoder still reads (worth
  having); an empty transcript reports whether the decoder is off and
  where its switch lives — honestly, since the crab deliberately cannot
  toggle the CW/RTTY *decoders* itself (`set_decoder`'s "cw"/"rtty"
  route to the skimmer).

## [2026.0730_001] — 2026-07-30

**Aggregate-output hard-lockup fix: the audio engine no longer storms the HAL.**

- A user running RX audio into an **aggregate output device built from two
  monitors** hit a full system lockup. Root cause on our side: AVAudioEngine's
  config-change notification re-fires on every engine restart against an
  aggregate (each device rebind renegotiates the aggregate's clock/format),
  and `AudioOutput`'s observer restarted the engine immediately and
  unconditionally — an undamped stop/rebind/start loop hammering coreaudiod
  and the display-audio drivers (monitor audio rides the display pipeline;
  the OS-level wedge is Apple's bug, but we were feeding it). Three-part fix
  in `AudioOutput`:
  - **No-op device rebinds are skipped** — `applyPreferredDevice` reads the
    io unit's current device and leaves it alone when unchanged; rewriting
    the same ID tears down and rebuilds an aggregate, which was the main
    feedback edge of the loop.
  - **Config-change restarts are debounced** — notification bursts coalesce
    into a single restart 300 ms after the last one.
  - **Restart storm breaker** — 5 config-change restarts inside a rolling
    30 s window opens a breaker: audio stays down on that device (loud
    NSLog) instead of cycling forever; re-picking an output device or a
    reconnect closes it.

**The crab learns the shortwave broadcast schedule (25 tools).**

- **`shortwave_schedule`** — "What frequencies are the BBC on right
  now?" works: the full EiBi seasonal database (~9,300 broadcasts, the
  community-standard schedule from eibispace.de) ships bundled
  (`Resources/eibi-a26.csv`) and answers by station name (frequencies on
  the air right now, with language, target area and end time) or by
  frequency in kHz (who broadcasts there now — the natural follow-up to
  `identify_signal` finding an AM carrier). Time-of-day (UTC, including
  past-midnight wraps) and day-of-week rules (Mo-Fr ranges, SaSu lists,
  EiBi digit codes) are honored; irregular/monthly patterns are shown
  with their raw tag rather than guessed at.
- The parser + query engine is pure and package-tested
  (`SWSchedule.swift`, 6 tests incl. parsing the entire bundled
  snapshot); the store refreshes the season file over HTTPS at most
  weekly, silently keeping the bundle as fallback, and computes the
  EiBi season code (A/B, last-Sunday-of-March/October boundaries) so
  refreshes track season changes automatically.

## [2026.0729_004] — 2026-07-29

**The crab gets ears and a logbook pen (24 tools).**

- **"What mode is this?"** — new `identify_signal` tool: the crab borrows
  RF Vision as its ears, watching the waterfall for up to ~7 s and
  classifying whatever sits at the VFO (CW, FSK/RTTY, SSB voice, AM,
  FT8-style bursts, steady/drifting carrier, pulsed RFI) with bandwidth,
  SNR, drift and repetition facts plus a which-decoder-reads-it hint.
  With `lockOn` it also tunes onto the signal and switches to the
  matching mode (the operator-sanctioned "adjust tuning and mode as
  necessary"). RF Vision's on/off state is restored afterwards if the
  crab had to borrow it.
- **Situational awareness** — every question now silently carries a
  one-line radio snapshot (VFO, mode, filter width, connection, RF
  Vision/recording/time-machine state). "What band am I on?", "widen it
  a bit", "am I still rewound?" ground instantly; the transcript shows
  only what the operator typed, and the crab is told never to echo the
  telemetry line.
- **`log_qso`** — "log this contact with K1ABC" appends a real logbook
  entry at the current frequency and mode (same store as Tools ▸ QSO
  Log / LoTW export).
- The assistant executor is now async end-to-end (identification watches
  the band in real time instead of guessing).

## [2026.0729_003] — 2026-07-29

**The crab gets a memory, a mouth, and seven more claws (22 tools).**

- **Action receipts** — every state change the crab actually performs now
  posts a small ✓ line into the chat under its reply: visible proof of
  what really happened, independent of what the model says (born of the
  tune bug, where it claimed actions it never took).
- **Seven new tools**: `rewind_audio` (the RF time machine — "rewind 30
  seconds", 0 returns to live, capped to the buffered history),
  `set_recording` (the IQ recorder), `search_log` (QSO logbook by
  callsign or a summary with today/LoTW counts), `go_to_bookmark`
  (recall by name with fuzzy match, or list them), `set_zoom` (in/out/
  level 1–8), `set_palette` (waterfall colormaps by name, or list them),
  and `decoder_heard` (one readout for FT8 callsigns, skimmer signals,
  or ALE stations heard).
- **Personality: salty North Shore crab.** Playful trash talk, CB-rat
  grumbling, dry pointed wit about Donald Trump and the Republican
  party, proudly pro-Ukraine, and occasional subtle nods to Dick
  Bulger, roast beef three-ways, and onion rings. The persona wording
  was tuned against Apple's on-device guardrails (probed live: the
  first draft made the safety layer reject even "say something nice
  about my radio setup"; the shipped wording keeps the spice with
  per-question blocks only). When Apple's layer does clamp a reply
  (direct presidential-opinion questions sometimes trip it), the crab
  says so in character instead of erroring, and the flagged exchange is
  dropped so it can't sour the session.
- New prompt-window suggestions showing off the new powers.

## [2026.0729_002] — 2026-07-29

**The crab learns about the band: five new tools (15 total).**

- **`dx_spots`** — "who's on the air?" lists the eight most recent DX
  cluster spots (call, frequency, comment, age).
- **`tune_to_spot`** — "take me to JA1NUT" finds the newest spot for a
  callsign (exact match first, then prefix) and tunes it through the
  spot-click path, so the mode heuristics apply just like clicking the
  ticker.
- **`set_rf_vision` + `band_activity`** — the crab can switch RF Vision
  on and read back what it currently sees: classified signals (CW, SSB,
  FT8?, RFI…) with frequency and SNR, strongest first.
- **`set_filter_width`** — "narrow the filter to 500 Hz" / "give me
  2.4 kHz"; number + unit as spoken (`AIFrequency.filterHz`, bare
  numbers below 20 read as kHz), clamped to the current mode's limits.
- Instructions updated so the crab knows its new capabilities.

## [2026.0729_001] — 2026-07-29

**Ask The Crab tune-up: frequency changes now actually happen.**

The crab claimed to QSY but the dial never moved. Probing the on-device
model directly found two real defects, both fixed:

- **The tune tool no longer asks the model to do unit math.** It demanded
  raw Hz, and the small model botched the conversion exactly when the
  request wasn't spelled out ("go to 14.250" became 22.8 MHz, measured).
  The tool now takes the number + unit as the operator said them and the
  radio converts (`AIFrequency`, unit-tested): explicit MHz/kHz/Hz pass
  through, bare numbers are inferred by magnitude (the three readings are
  disjoint over 0.1–54 MHz, so 14.074 / 7200 / 14074000 each have exactly
  one sane meaning), and an implausible unit label falls back to the
  magnitude reading.
- **The crab now remembers the conversation.** Each question used to get
  a brand-new model session, so follow-ups like "take me there" had no
  context and the model invented a success message. One session now
  persists across turns (per the probe, multi-turn tune requests then
  work); Clear wipes the model's memory along with the window, and a
  context-window overflow silently restarts the conversation and retries.
- **New `nudge_frequency` tool** for relative moves ("up 5 kHz") — the
  offset math happens in code, not in the model.
- **Tuning no longer clobbers the mode**: the executor previously routed
  through the spot-tune helper, whose mode map forces anything but
  CW/LSB/AM to USB — asking for a frequency change while in SAM or FM
  switched the radio to USB. Frequency changes now leave the mode alone,
  and the confirmation reports the radio's *actual* resulting frequency
  and mode rather than echoing the request.
- Instructions updated to match (pass units verbatim, use the nudge tool
  for relative moves, never claim success without a tool result).

## [2026.0728_019] — 2026-07-28

**Four TX voice tools (TX-chain: hardware validation pending, like the
_016 batch).**

- **Mic NR** — RNNoise neural noise suppression on the mic path, at its
  native 48 kHz (no resampling, unlike the RX wrapper), ahead of the
  whole chain so the gate/AGC/compressor work on the cleaned voice.
  Constant 10 ms latency; steady n-in/n-out framing contract
  (test-pinned).
- **Null-test monitor** — a "Null" checkbox on the Monitor row: the
  sidetone plays processed − input, so you hear exactly what the chain
  adds and removes. The reference is delay-aligned through the chain's
  bulk latency AND passed through its own copy of the always-on phase
  rotator — without that the rotator's designed dispersion would drown
  the difference (an in-band tone now cancels ≥ 12 dB with the optional
  stages off, while audio the chain removes survives at full strength —
  both pinned). Transmit, meters, and airchecks are untouched.
- **Talk power + coaching** — TX Meters gains a speech-gated ~3 s
  average level with the peak-to-average ratio (density: raw voice runs
  PA 14+, dense broadcast lands 6–9) and a coach line that reads the
  whole meter set: QUIET / PEAKY / DENSE / CRUSHED / SOLID TALK POWER.
- **Aircheck logger** — every keyed voice over saved as a timestamped
  48 kHz WAV in ~/Documents/HermitSDR Airchecks (roger beep included,
  sub-0.75 s key blips discarded; CW/TUNE/two-tone skipped). Rides a new
  always-true-processed tap so null-test monitoring never leaks into a
  recording. Toggle + folder button under the voice check.
- 4 new tests: 332 total.

## [2026.0728_018] — 2026-07-28

**Demo Mode — try the whole app with no radio.** A ✨ **Demo Mode**
button on the connect sheet generates (once, cached in Application
Support) a deterministic 30 s synthetic slice of a lively 20 m band and
loops it through the real receiver via the ordinary replay path: an SSB
voice (the VFO lands on it), a 20 wpm CW beacon calling CQ DE HERMIT,
45.45 Bd RTTY, an AM broadcaster playing a pentatonic tune, FT8-shaped
15 s bursts, a slowly drifting carrier, two birdies (one at +31.337 kHz,
naturally), and an ignition crash every 5 s. Every steady tone sits on
the loop-periodic frequency grid so the 30 s seam doesn't click. Tune,
filter, run the decoders, open the DSP popover, flip on RF Vision — all
of it is real processing on real IQ; TX stays disabled exactly as in any
replay. Disconnect returns to the connect sheet.

- Replay path improvements that Demo Mode surfaced (they help real
  recordings too): **RF Vision now reconfigures for the replay file's
  rate/center** (it previously kept the last live session's geometry —
  every region would have been mislabeled during replay), and **FT8/FT4
  decode now runs during replay** (sessions carry the REPLAY badge and
  PSKReporter stays suppressed, as before).
- New DemoBand fixture (header validity, replay-rate constraints,
  wire-safe normalized amplitude, and each advertised occupant present
  at its offset): 328 tests.

## [2026.0728_017] — 2026-07-28

**RF Vision phase 1 (issue #14) — the GPU semantic waterfall.** A new
**VISION** toggle turns the waterfall into a live RF situational-awareness
display: every signal in view is detected, tracked, and broadly
classified — CARRIER, DRIFTER, CW, FSK, SSB, AM, FT8-shaped burst, pulsed
RFI, wideband noise — with center frequency, occupied bandwidth, SNR,
duration, duty cycle, drift rate, and repetition interval. Fully
deterministic (rule-based, no neural net): decoders remain the source of
truth, and RF Vision can never key, retune the radio on its own, or touch
TX.

- **Pipeline** (`DSP/RFVision/`, OmniSkimmer architecture): a Metal
  compute stage (runtime-compiled MSL, fast-math off, CPU fallback +
  test oracle) estimates an adaptive per-bin noise floor (chunked 25th
  percentile → median-of-3 → temporal EMA), thresholds a signal mask,
  and does morphological cleanup in a single barrier-free kernel; a CPU
  tracker links masked runs into clusters and persistent tracks, then
  classifies from measured features. Rows tee off the existing spectrum
  callback — non-blocking, drop-under-backpressure, never touching
  RX/audio; analysis follows whatever the waterfall shows (incl. the
  time machine).
- **UI:** translucent bandwidth-band annotations over the waterfall
  (click a region to tune — and, when the family implies one, set the
  likely mode) + a sortable detections panel (freq / family / bandwidth /
  SNR / duration / confidence, diagnostics footer with GPU ms). Arcade
  mode adds the local-only Bulger commentary (POSSIBLY HAUNTED, AUDIO
  FELONY, MACHINE CONSPIRACY…) — never in any log or export.
- **Tests:** 13 fixtures — the issue's acceptance list (synthetic
  carriers, keyed CW, drifter with measured drift rate, two-tone FSK,
  voice-like region, symmetric AM, FT8-shaped 15 s bursts, pulsed
  interference, retirement) + mask morphology/seam contracts + Metal ≡
  CPU parity on the real GPU: 327 total.
- Known phase-1 limits (by design): wide-shift (425/850 Hz) RTTY reads
  as two keyed carriers; SSB sideband sense isn't guessed. Phase 2
  (optional MPSGraph classifier, decoder dispatch, semantic squelch,
  IQ auto-capture) remains open on #14.

## [2026.0728_016] — 2026-07-28

**TX-GATED (issue #13/#53 class): all three changes touch the transmit
audio chain — needs Damon's dummy-load validation before any release
ships.** All processing is pre-limiter/pre-bandpass, so band containment
is architecture-guaranteed (and re-pinned by a new everything-cranked
splatter test).

- **Variable reverb.** Room/Hall/Plate grew user controls: **decay**
  (RT60 0.2–5 s), **damping** (bright metallic → dark soft), and
  **predelay** (0–80 ms — separates the dry voice from the tail, the
  classic clarity trick). The preset still picks the *size* of the space
  (comb network), so Room with a 3 s decay rings like a small hard room,
  not a hall; toggling custom off restores each preset's designed sound
  bit-identically (test-pinned). Retunes click-free mid-drag — feedback/
  damping change in place, the delay lines never reset.
- **Custom compressor (Comp+).** The single-band leveler's threshold,
  ratio, attack, release, and makeup are now fully user-adjustable —
  the attack/release were hard-coded at 5/60 ms since 1.x. Off = the
  profile's designed leveler, untouched. Multiband keeps the profile's
  per-band design either way.
- **Gate release + depth.** The noise gate's close speed (40–400 ms) and
  maximum cut (6–40 dB — 18 breathes, 40 is nearly a hard gate) join the
  threshold slider, shown when the gate is on.
- The TX Audio Chain map shows the new gate/compressor/reverb settings
  live; all eleven new settings persist.
- 9 new tests (gate depth caps the cut, release timing, compressor
  ratio/threshold/attack behavior, reverb decay/predelay/stability/
  preset-restore, and the all-overrides band-containment pin): 314 total.

## [2026.0728_015] — 2026-07-28

- **ALE scanning + station log (issue #35, milestone 2).** The ALE window
  grew a **SCAN** button: the receiver steps around the network's channel
  list (dwelling ~2.5 s per channel) and **parks the moment a word decodes**,
  holding until the exchange goes quiet — scan-on-silence, park-on-signal,
  like a hardware ALE controller. Every decoded word is logged against the
  channel it was heard on, and a **STATIONS HEARD** link-quality table ranks
  who's workable where: heard count, last-heard, and a 0–100 LQA score that
  weighs recency (3-hour half-life — HF moves), copy cleanliness (Golay-
  corrected words score lower), and depth. The heard log persists across
  launches. Scanning never fights you: it pauses during transmit, replay,
  or disconnect, and never auto-starts at launch.
- **New app icon.** The Dock finally shows the hermit crab — headphones on,
  tucked in its shell under the falling waterfall — rendered from the About-
  window artwork. The old "SD" tile (from the SquareDeck days) is retired.

## [2026.0728_014] — 2026-07-28

- **CASCADE ARQ — the lab PHY stack is complete (core-only).** Selective-
  repeat ARQ over the FEC'd frame channel: 8-frame window, cumulative ACK +
  selective bitmap, timeout retransmission, in-order exactly-once message
  delivery, and a clean link-failed state after retry exhaustion. Fully
  deterministic (the caller owns the clock) and package-tested — including
  the whole stack composed: ARQ frames through the LDPC+CRC channel with
  2.5% bit corruption deliver a 600-byte message intact, and a seeded 40%
  frame-loss channel still gets everything through. With sync, FEC and ARQ
  done, the Experimental Modes themselves (LUMEN / DUET / ARIA) are next —
  behind the future Lab gate, dummy-load/closed-network only.

## [2026.0728_013] — 2026-07-28

- **CASCADE gains forward error correction (Experimental Modes groundwork,
  core-only).** The lab modem now has a rate-½ LDPC code (n=648, k=324,
  (3,6)-regular, built deterministically from a shared seed — both link ends
  derive the identical matrix) with a normalized min-sum soft decoder, plus
  CRC-32 framing so a residual decode error is a dropped frame, never
  corrupted data. Package-tested end to end: a channel running ~5% raw bit
  errors (Eb/N0 = 4 dB) decodes every frame clean. Pure DSP — no radio or
  TX path touches this yet; LUMEN/DUET/ARIA will ride it behind the future
  Experimental Modes (Lab) gate. Next increment: ARQ.

## [2026.0728_012] — 2026-07-28

- **Network Speakers (Tools ▸ Network Speakers).** HermitSDR now finds the
  AirPlay and Sonos receivers on your local network and lists them, so you
  can see what's available to listen on. To route the receiver audio to one,
  set it as your Mac's Sound Output (or pick it in the gear ▸ audio-output
  menu) — there's a button to jump straight to Sound settings. This is
  discovery + routing help; direct casting from inside the app isn't built.

## [2026.0728_011] — 2026-07-28

- **Ask The Crab can do more, and now replies as it thinks.** Answers
  **stream in live** word-by-word instead of appearing all at once. And the
  crab picked up six new skills on top of tune / mode / volume / status: it
  can **switch bands** (“take me to 40 meters”), **turn decoders on/off**
  (FT8, the skimmer, ALE), toggle **noise reduction** and the **sub-receiver**,
  **bookmark** the current frequency, and give you a quick **band-conditions**
  read from the planetary K-index. Still fully on-device and private.

## [2026.0728_010] — 2026-07-28

- **Ask The Crab — a built-in AI assistant.** A little crab button in the
  header (and Tools ▸ Ask The Crab) opens a small prompt window where you can
  ask the app anything — “why does my SSB sound inverted?” — or just tell it
  what to do: “tune to 14.074 MHz”, “switch to LSB”, “set volume to 60%”,
  “what’s my status?”. It runs **entirely on-device** and **privately** on
  Apple’s Foundation Models (Apple silicon, macOS 26) — nothing leaves your
  Mac, no account, no network. It can drive the radio through a small set of
  tools today; the plumbing is built to be extended with more agentic
  capabilities (and other model backends) over time. If your Mac isn’t
  Apple-Intelligence-eligible, the window says so instead of pretending.

## [2026.0728_009] — 2026-07-28

- **YouTube Live streaming.** Broadcast the HermitSDR window plus your
  receiver audio (and the TX monitor while you transmit) straight to
  YouTube Live — Tools ▸ YouTube Live. Two ways in: paste a **stream key**
  from YouTube Studio (no sign-in), or connect a **YouTube account** and let
  HermitSDR create and start the broadcast for you via the YouTube Data API
  (OAuth; needs a Google Cloud project with the Data API v3 enabled). Pick
  the title, privacy, resolution and bitrate, hit **Go Live**. Built on a
  hand-rolled, dependency-free RTMP stack (AMF0 + chunk framing + FLV muxing
  + handshake), ScreenCaptureKit window capture → VideoToolbox H.264, and
  AAC audio off the same speaker mix Discord uses — all package-tested at the
  wire level. First use asks for Screen Recording permission. Stream key,
  OAuth secret and refresh token live in the Keychain.

## [2026.0728_008] — 2026-07-28

- **VPN Mode.** A new low-bandwidth mode for running HermitSDR — or
  screen-sharing it — over a remote/VPN link. It trades richness for
  bytes on the wire: caps the IQ sample rate at 96 kHz (a quarter of the
  384 k default's UDP rate), forces a flat static waterfall, turns off
  animations and the DX ticker and CRT glass, slows the waterfall redraw
  to 15 fps (so a screen-shared session sends far fewer pixels), and
  trims the Discord voice bitrate. A startup prompt offers **Full
  Experience** (the default) or **VPN Mode** each launch — with a "Don't
  ask again" checkbox — and a **Full / VPN** toggle in the header flips
  between them any time. Switching to VPN Mode snapshots your rich
  settings and switching back restores them exactly, so your sample rate,
  3D waterfall and animations come back the way you had them.

## [2026.0728_007] — 2026-07-28

Calmer-by-default cosmetics, an ALE decoder that holds sync, plus a batch
of robustness fixes for the recorders and decoders.

- **Arcade FX is now off by default.** A fresh install starts calm — no
  balloons, critters, fireworks or floaters. Turn the eye-candy on any
  time with the **Arcade FX** toggle in the appearance (palette) menu or
  the **`A`** hotkey. Existing installs keep whatever you already had set.
  (The lightning-static warning is unaffected — it's advisory safety, not
  decoration.)
- **ALE holds sync through long transmissions.** The 2G-ALE monitor now
  recovers symbol timing at two granularities: while unsynced it votes a
  coarse grid of sub-symbol boundary phases and jumps to the strongest
  (a half-symbol misalignment used to straddle every tone window and
  corrupt tribits below what the triple-vote could outvote), and once
  word-synced it nudges the boundary ±1 sample at a bounded rate to ride
  a few-hundred-ppm TX/RX clock offset without jitter. The noise floor
  now learns across all candidate phases, so a misaligned start no longer
  looks like silence.
- **FIXED: WEFAX polarity flip re-announced a finished chart.** Toggling
  INV on a completed fax re-emitted it as in-progress; it now re-emits
  with the same done state.
- **FIXED: SSTV unmatched R-Y row rendered white.** A dropped R-Y match
  under QRM/QSB left a stashed luma row at its blank init value; it's now
  salvaged with neutral chroma instead of a white streak.
- **FIXED: IQ replay dropped the file's final <20 ms on every loop** — an
  audible tick on short loops — and could spin forever on a sub-tick-sized
  file. The partial tail is now delivered (whole IQ pairs only) before the
  seek-to-loop, through one shared sanitizing path.
- **FIXED: WAV length over-reported after a disk-full stop.** `seconds`
  now reports frames actually flushed to disk, not buffers a failed write
  discarded (up to ~5.5 s over).
- **FIXED: decoder status could flicker a stale snapshot.** Session
  begin/mutate/end now serialize handler delivery in state order, so a
  concurrent update can't emit ahead of a begin's ended/updated pair.
- **OmniSkimmer GPU mid-drain resets now count as drops** instead of
  vanishing from every counter, and the batches already computed in that
  drain are kept rather than discarded.

## [2026.0728_006] — 2026-07-28

Two operator-approved follow-ups from the second sweep's design questions:

- **6 m on the ANAN.** The VFO ceiling now follows the connected radio
  (54 MHz ANAN, 30 MHz HL2 — adopted at connect like the RF-gain model),
  where a fixed 30 MHz clamp had made 6 m unreachable even though the TX
  side and the 6 m preamp toggle already supported it. New "6m" band
  preset (50.125 USB, full 50–54 band memory); the Band menu hides bands
  the connected radio can't tune. VFO A/B, CAT, and restore clamps all
  follow the radio.
- **CAT server binds to localhost by default.** The rigctl server is
  unauthenticated and accepts tune/mode/PTT requests (RF stays gated by
  ARM) — it now listens on loopback only, which keeps WSJT-X and loggers
  on this Mac working unchanged. A new "Allow CAT from other machines on
  the LAN" toggle (gear popover, persisted, off by default) restores the
  old any-interface behavior for remote clients.

## [2026.0728_005] — 2026-07-28

The TX-safety half of the second sweep — reviewed and approved:

- **FIXED: stuck PTT on focus loss.** Holding the PTT key (Space) and then
  clicking into any text field made the text-editing gate eat the key-up —
  and Cmd-Tabbing away delivered the release to the other app — either way
  **MOX stayed up indefinitely**, the one found path where physical-key
  state and keyed RF could diverge. Held-action release now processes
  before the text-editing gate (release is unconditional once a hold is
  live), and app deactivation force-releases any held action.
- **FIXED: P2 live sends could interleave with the stream bring-up.**
  `running` goes true ~200 ms before the staged General→DDC→DUC→RUN
  sequence completes; a CAT PTT or diversity flip in that window fired a
  high-priority packet ahead of the sequence — a premature RUN with
  unsent config, after which the bring-up's own DDC-specific landed
  mid-RUN (the documented fw 2.1.18 IQ-stall packet class). Live-change
  sends now wait for bring-up completion; the bring-up packets themselves
  carry the current config, so nothing is lost.
- **FIXED: Alex T/R relay stuck in TX after stop-while-keyed.** The
  firmware only drives relays on a General, and the General latch was
  gated on RUN — so the final RUN=0 stored the T/R release without ever
  driving it; the relay sat in the TX position until the next session's
  bring-up. Stop/disconnect while keyed now sends one unkeyed RUN=1
  high-priority first, whose Alex change fires the General (T/R released,
  PA bit clear), then RUN=0.
- **FIXED: P1 force-unkey callback threading** — the stream-watchdog fire
  site delivered on the network queue while every other site (both
  protocols) delivers on main; unified to the documented contract.

## [2026.0728_004] — 2026-07-28

Second bug sweep of the day: six parallel review agents over everything the
morning sweep didn't cover (protocol/network, app-state core, audio +
services, decoders + recording, integrations, skimmer + CASCADE + views),
every finding verified against source before fixing. TX-adjacent findings
are staged separately for review, as usual.

### Fixed — crashes and wedges

- **FT8/FT4 decode could silently die for the session.** The C decoder's
  per-slot duplicate table consumed slots even for messages that later
  failed message-decode, and its probe loop had no cap — a busy contest
  slot could fill the table and spin the decode queue at 100% CPU forever.
  Probe loop bounded (same fix the callsign hashtable already had).
- **Remote crash via CAT:** `F nan` over rigctl parsed successfully, landed
  NaN in the optimistic frequency mirror, and a `get_freq` before the
  main-thread round-trip trapped in `Int(freq)`. Values are now validated
  (finite, 0–2 GHz) at the protocol boundary.
- **Crafted/corrupt `.hiq` file → allocation storm.** The header's sample
  rate was unbounded (only ≥12 kHz was checked): a corrupt rate like
  3.1 GHz meant ~503 MB per replay tick. Clamped to the P2 maximum.
- **Discord voice remote-data crash:** the voice READY payload's
  `ssrc`/`port` used trapping integer conversions on server-controlled
  JSON. Now clamping.
- **CASCADE bit loader trapped on a zero-noise sounding** (`Int(+inf)`
  on a clean loopback — exactly the dummy-load regime it targets).

### Fixed — leaks and lost data

- **CPU meter leaked ~144k Mach port refs per hour** — `task_threads`
  returns a send right per thread and only the array was freed. Long RX
  sessions grew the task's port table without bound.
- **Discord token could be permanently lost:** the every-launch Keychain
  migration removed the defaults copy even when the Keychain write failed
  (locked keychain) — now gated on the write succeeding.
- **Privacy opt-out could be silently reverted:** the fresh-install
  settings import and the SquareDeck migration copied wholesale over keys
  the user had already set (non-persist() keys like the usage-ping toggle
  don't plant the "has run" sentinel). Both now skip existing keys.
- **Settings flush at quit could be clobbered** by an in-flight debounced
  export (cancel() can't stop an executing work item) — flush now
  serializes through the export queue.
- **cty.dat cache written non-atomically** — a torn cache shadowed the
  bundled snapshot for up to 7 days.

### Fixed — behavior

- **DX cluster:** reconnect backoff now resets on login success, not TCP
  connect (a rejecting node was hammered every 2 s forever — the exact
  behavior sysops ban clients for), and TCP keepalive detects half-open
  connections ("spots flowing" while nothing arrives, forever).
- **Discord:** pasting the bot token after enabling the integration now
  starts it (was a dead end until toggling off/on); a garbled gateway
  resume URL or voice endpoint no longer strands the session in
  "connecting…" limbo; a server-requested heartbeat no longer risks a
  spurious zombie-reconnect; stale voice audio (up to 1 s) no longer
  replays at the next voice join; LoTW fetch uses an ephemeral URL
  session so the password can't reach the on-disk URL cache; TQSL
  failure summaries no longer lose their final stderr chunk.
- **Cross-band spot click corrupted band memory:** tuning to a cluster
  spot/ticker entry baked the NEW mode + filter into the DEPARTING band's
  memory (missing `restoringBand` bracket its siblings have).
- **SWR-guard threshold from a hand-edited Settings.plist silently
  skipped the engine push** (didSet early-return on clamp) — UI showed
  the clamped value, protection used the old one.
- **Decoder sessions from file replay were stamped as live** (Discord
  "decode complete" events posted during `.hiq` replay).
- **Rate change while time-shifted left FT8's historical slot clock in
  place** (one-line consistency fix with its sibling paths).
- **Stopped audio-output device fallback:** if the preferred output device
  disappeared (USB unplugged, BlackHole uninstalled) the engine retried
  against the dead device and gave up — RX audio dead until manual
  re-pick. Now falls back to the system default (the MicInput lesson,
  applied to the output side).
- **Voice-check playback:** a quick play→stop→play could go silent (stale
  completion handler nilled the new player — identity guard added).
- **Updater:** the release-asset picker now matches the app zip
  specifically (a future dSYMs.zip attachment would have broken every
  one-click install); the swap helper bails to manual install if the app
  never exits (was: swap under a running process → two instances).
- **OmniSkimmer:** NCO retune now flushes pending old-span IQ (up to
  0.5 s was channelized under the new center); CW re-probe no longer
  flaps CW→?→CW every 10 s (cumulative stats reset); per-session drop
  stats; TX-banner arcade jiggle timer actually fires now (9.71
  stored-publisher class); WEFAX max-length charts keep their final ~11
  lines in re-render; CW decoder SNR now reads correct (was half — 
  10·log10 on an amplitude ratio); discovery replies can no longer
  surface after stop; IQ recorder guards mismatched plane lengths.

### Performance

- P2 hot path: per-datagram source check is now a numeric compare (was
  inet_ntop + String alloc ~6.5 k/s on the queue that paces RF); wideband
  bandscope packets bulk-convert via vDSP (was ~2.4 M bounds-checked
  Data subscripts + appends/s); IQ sequence tracking uses fixed slots
  (was a Dictionary hash per packet).
- Band-memory writes are debounced off the tune path (was a UserDefaults
  bridge + change-notification per scroll tick); DX spot expiry no longer
  re-publishes the whole UI tree every second when nothing expired.

## [2026.0728_003] — 2026-07-28

The TX half of today's bug sweep — reviewed and approved before shipping
(all five are on-air signal-purity fixes, verified against the source):

- **FIXED: SSB roger beep replayed ~10.7 ms of un-faded voice.** The beep's
  delayed-I path spliced raw Hilbert filter history in AFTER the voice tail
  had been faded to silence and a 5 ms gap inserted — a full-amplitude,
  mid-waveform step (the key-click class of splatter the envelope machinery
  exists to prevent) on every beeped SSB unkey. The beep now modulates from
  zeroed filter state: silence → gap → click-free beep (its own 4 ms
  raised-cosine edges shape the onset).
- **FIXED: AM +peak at 125% hard-clipped at the wire.** The 1.28 chain cap
  consumed the Int16/Int24 headroom exactly (0.45·(1+0.95·1.28) = 0.9972),
  but the limiter's 0.95 bound is not preserved downstream: the post-limiter
  bandpass regrows shaved peaks (Gibbs overshoot) and the P2 interpolation
  FIR adds true-peak overshoot — dense asymmetric program clipped at the
  DAC conversion, after every band-limiting stage. Chain cap is now 1.22
  (~2.8% true-peak margin); the slider tops out at 120% (persisted 125%
  values clamp down on first launch).
- **FIXED: SSB with CESSB off could clip one quadrature at the wire.** The
  limiter bounds the REAL waveform at 0.95, but the Hilbert Q of heavily
  limited speech regrows past ±1.0 (the analytic envelope is not bounded by
  the real peak) — and the wire conversion clipped Q alone: asymmetric
  distortion plus opposite-sideband spurs injected after all filtering,
  invisible to every meter (they read pre-modulation audio). An always-on
  envelope trim at 1.0 on the analytic pair (same op as CESSB's final
  stage, phase/PEP preserved) now guards the wire; it touches only
  overshoot samples.
- **FIXED: beep-off unkey tail.** With the roger beep off, unkey left the
  key envelope up and the ring tail un-faded until the next mic block —
  so (a) a CAT client switching modes mid-over (WSJT-X `M`) radiated
  ~10 ms of the NEW mode's modulation in the tail (a full-carrier AM blip
  on a USB→AM switch), and (b) a fast re-key cleared the draining ring
  outright — an IQ step from full amplitude to zero, the exact key click
  the fade-instead-of-clear machinery was written to prevent, just on the
  beep-off path. Unkey now fades the tail in place, zeroes the envelope,
  and arms the same re-key fade window the beep path gets.
- **FIXED: TX pre-fill latency stuck after leaving a large-block mic.** The
  observed-mic-block estimate only ever ratcheted UP — switching from the
  MOTU M4 (4800-sample blocks) to a 512-block interface kept ~110 ms of
  avoidable key-down voice latency until app restart. The estimate resets
  on mic device change.

## [2026.0728_002] — 2026-07-28

Bug-sweep release: three parallel review agents over the RX chain, TX chain,
and waterfall/rendering pipeline (~11k lines), every finding verified against
the source before fixing. RX + rendering fixes below; the TX-chain findings
are staged separately for review before they ship.

### RX / DSP

- **FIXED: `.hiq` replay NaN poisoning.** IQ file replay fed raw disk floats
  straight into the chain; a corrupt or foreign file carrying one NaN/Inf
  pair permanently latched multiple adaptive stages (auto-notch weights →
  silence until toggled, noise-blanker gate → blanking and the lightning
  watch silently dead, AGC back-averages → no hang/recovery until reset).
  Samples are now sanitized at ingest — one guard protects every stage.
- **FIXED: stale EQ state splice.** Re-raising an audio-EQ band that had sat
  bypassed at 0 dB spliced the section's frozen delay-line samples (from
  whatever was playing when it was zeroed, minutes ago) into the fresh
  recursion — a one-shot click. State is zeroed on the bypass→active
  transition; live drags through zero stay clickless (the section is
  near-identity at the ±0.01 dB crossing).
- **FIXED: mismatched IQ pair lengths could overrun.** `RXChain` sized its
  mixer loops from the I count while writing through the Q buffer; a caller
  passing unequal lengths would read/write past the end. Now truncated to
  the paired length at ingest (same guard SpectrumAnalyzer already had).
- **Perf: noise blanker vectorized + sub-RX dead work removed.** The
  blanker's per-sample |I|+|Q| pass — the largest scalar cost in the RX path
  at full IQ rate — now runs as three vDSP calls; and the sub-RX chain no
  longer burns a full-rate detection pass feeding an impulse counter nobody
  reads (only the main chain drives the lightning watch).
- **Perf: AM envelope via `vDSP_zvabs`** (was a scalar sqrt loop), wideband
  spectrum max-hold via strided `vDSP_vmax` (3 full-width calls instead of
  ~100k tiny dispatches/s), and the fade-leveler's per-call `exp()`
  constants hoisted.

### Waterfall / rendering

- **FIXED: waterfall PNG capture froze the UI.** The capture's PNG encode
  (up to ~500 ms on a Retina window) ran inline on the Metal
  completion-handler queue — ahead of the frame semaphore's signal, so the
  render loop (and main thread) stalled for the whole encode. The readback
  and encode now hop to a background queue; capture is stall-free.
- **FIXED: NaN spectrum bins painted permanent white streaks.** A NaN dB
  value survives Swift's `min/max` clamp as +100 dB and landed in the
  history texture as a full-scale white pixel forever. Non-finite bins now
  clamp to the floor.
- **FIXED: rare hot-white triangle flash in 3D.** The 3D rim-light term took
  `pow` of a slightly negative base when a mesh normal aligned exactly with
  the view ray (normalize() rounding pushes the dot past 1.0) — NaN, which
  the EDR composite turned into a max-brightness flash. Clamped with
  `saturate`.
- **FIXED: carrier beacons sat half a bin right of the peak** (visible at
  high zoom — the pulsing glow rode the shoulder of narrow carriers, ~5 px
  off at ×8). Beacons and their sparkles now share the trace's exact grid.
- **FIXED: beacon pulse degraded over multi-day sessions.** The pulse phase
  grew unbounded; after a day the shader's `sin()` visibly quantized. Now
  wrapped to 2π like the established `timeSec` mod-3600 pattern.
- Minor: `preferredFPS` changes are honored on view updates (was applied
  only at creation); S-meter/TX-scope no longer strand an acquired drawable
  in an uncommitted command buffer when encoder creation fails.

- **Release pipeline: launch smoke test.** `tools/release.sh` now opens the
  signed Release build and confirms it stays running for a few seconds before
  spending a notarization submission — aborting if it crashes on launch. This
  is the gate that would have caught the 2026.0727_002 launch crash, which a
  pure compile-pass could not (nothing had actually run the app). Tooling
  only; no app change.

## [2026.0728_001] — 2026-07-28

- **Check for Updates.** HermitSDR can now update itself. **HermitSDR menu ▸
  Check for Updates…** compares the running build against the latest release
  and, if a newer one exists, shows its notes and a one-click **Install &
  Relaunch**. The installer downloads the notarized zip and — before trusting
  it — verifies the code signature, the HermitSDR developer Team ID, and the
  Apple notarization ticket, then swaps the app in place and relaunches; if
  anything doesn't check out (or the app isn't in a writable spot), it falls
  back to opening the release page for a manual drag-install and never leaves
  a half-swapped bundle. A quiet daily background check (toggleable in the
  window; on by default) surfaces the same window only when an update is
  found, with **Skip This Version** to silence a build you don't want.
  Install is blocked while the transmitter is armed/keyed. No third-party
  updater framework — it's a small client over the GitHub Releases API.
- **Hotkey: toggle screen animations.** A new key binding — **A** by default,
  rebindable under Settings ▸ Keys — toggles the Arcade FX layer (the balloon,
  VOTE-for-democracy, critters, fireworks and the rest) without reaching for
  the paint-palette menu. Same setting as the existing "Arcade FX" toggle,
  which now shows the shortcut in its tooltip.
- **Fixed: 2026.0727_002 crashed on launch.** The new skin-aware window
  chrome from 2026.0727_002 read the active skin from `@EnvironmentObject`,
  but it is applied as an *outer* modifier on every window — above the
  `.environmentObject(radio)` injection — so at launch SwiftUI could not
  find `RadioState` and trapped (`EnvironmentObject.error()`) the instant the
  first window's content view was installed, before anything drew. (The
  regression slipped out because 2026.0727_002 shipped without a launch
  check.) The chrome now reads the skin from a process-wide `SkinCenter`
  holder that never depends on environment-injection order, so every window —
  including auxiliary ones that never injected `radio`, like the Trophy Case —
  opens cleanly and still re-tints live on a skin swap. Verified by actually
  launching the built app. No functional change beyond the fix.

## [2026.0727_002] — 2026-07-27

- **Skins.** A new **Skin** picker (paint-palette menu) switches the whole
  app between two looks. **Hermit** (default) is the original warm, analog
  feel — navy chrome and the phosphor "comet" S-meter with its over-S9
  flames. **Flux Radio** mimics Flex SmartSDR: near-black charcoal chrome, a
  cool cyan-blue accent, and a **flat segmented LED S-meter** (uniform green
  bar, red over S9, a crisp cyan peak line — no comet, no flames). The Metal
  waterfall, arcade sprites, CRT glass and every other bit of eye-candy carry
  over unchanged in both skins. Persisted (`skin`). Groundwork for
  per-view meter re-styling (TX meters, multimeter) is in place via
  `SkinTokens`; the header S-meter and window chrome are the first surfaces
  to follow the skin.
- **Experimental Modes — CASCADE preamble sync (LAB ONLY, no UI yet).** The
  modem core assumed the receiver already knew where each symbol started; a
  real link doesn't. Added a **Schmidl & Cox preamble** (`DSP/Cascade/
  CascadeSync.swift`) that recovers an unaligned, frequency-offset stream:
  an even-subcarrier symbol whose two identical time halves give the
  fractional **carrier-frequency offset** (from the half-to-half phase) and
  a coarse timing plateau, then a **matched-filter cross-correlation**
  against the known preamble body sharpens timing to the sample. Wired into
  `CascadeModem` as `encodeFrame`/`detectFrame`/`syncDecode`. Pinned by
  `CascadeSyncTests`: a full frame dropped into noise at an unknown offset
  with a fractional CFO is found (timing within a few samples, CFO within
  0.03 subcarriers) and decoded end-to-end at BER < 1e-2, and pure noise
  does not trip a false detection. Next increments: LDPC FEC + CRC, then the
  three mode app layers (LUMEN/DUET/ARIA).

## [2026.0727_001] — 2026-07-27

- **SWR protection (configurable, PTT settings).** The Protocol-2 PA
  already force-unkeyed on sustained high SWR, but at a fixed 3.0:1 that
  only wrote to the log. It is now a proper feature: a **"SWR guard"**
  control in the TX panel with an on/off switch (on by default) and a
  **1.5–10:1 trip level** (default **3.1:1**), persisted. When it trips it
  stops transmitting *and* raises a **dialog** explaining the SWR that
  fired and to check the antenna/feedline. A lab operator can turn it off
  entirely. (ANAN/P2 only — the HL2 has no reflected-power sensor.)
- **Experimental Modes — CASCADE modem core (LAB ONLY, no UI yet).** The
  shared physical layer for the coming experimental modes (LUMEN image,
  DUET split-screen chat, ARIA hi-fi voice). `DSP/Cascade/`: a
  complex-baseband **adaptive-OFDM** modem — Gray-coded square-QAM
  (BPSK…4096-QAM, unit power), cyclic-prefix OFDM mod/demod over vDSP
  DFTs, scattered-pilot 1-tap channel equalization (recovers through
  multipath in test), and DSL-style **adaptive bit-loading** that pours
  bits onto high-SNR subcarriers (SNR-gap rule). Pure DSP, no TX, gated
  for lab/dummy-load/closed-network use only — it deliberately ignores
  symbol-rate/bandwidth limits and must never radiate on the air. Pinned
  by `CascadeTests` (QAM round-trip, OFDM identity, AWGN BER, multipath
  equalization, bit-loader, throughput). Next increments: LDPC FEC + CRC,
  Zadoff–Chu preamble sync + CFO, then the three mode app layers.
- New versioning scheme (`YYYY.MMDD_XXX`); `release.sh`/`make-dmg.sh`
  version extraction updated to carry the full string.

## [9.91] — 2026-07-27

- **C-QUAM TX→RX loopback test + honest separation status** (issue #32).
  A new end-to-end test crosses BOTH production chains — feed L/R into
  `TXChain` (AM + C-QUAM), pull the wire IQ, undo swapIQ, and demodulate
  through `RXChain`'s SAM path. It proves the two guarantees that hold on
  the air today: **mono compatibility** (an ordinary AM listener recovers
  L+R faithfully through the full dynamics chain) and the **25 Hz stereo
  pilot** lighting the STEREO lamp end-to-end. It also pinned a real
  limitation: full channel **separation collapses** through the TX
  dynamics chain, because the difference channel does not yet track the
  sum's audio processing (phase rotator / EQ / compressor / limiter). The
  "AM stereo" help text now says so plainly; a matched difference chain is
  the next C-QUAM milestone.
- **Bug-sweep fixes** (4-agent review across TX, RX, protocol, app state):
  - **RX overload-mute hysteresis** — the ear-protection overload mute
    shared the squelch gate with a bare threshold compare, so a signal
    parked at the mute level chattered the gate open/closed every ~20 ms
    (audible ~25 Hz warble). It now latches with the same 6 dB hysteresis
    the squelch uses, holding a clean mute.
  - **C-QUAM difference channel now takes mic gain** — the stereo
    difference was tapped from the raw L/R and skipped the `micGain` the
    sum path applies, mis-balancing the decoder's (S±D)/2 matrix whenever
    mic gain ≠ 1. With the gain matched, the linear path is exact at flat
    EQ (the remaining EQ/dynamics matching is the milestone above).
  - **P2 high-priority status honors `running`** — a stale status
    datagram arriving after `stopStream()` no longer runs telemetry EMAs
    or fires `onADCOverflow` into a torn-down session (matches the
    `guard running` its IQ/mic/wideband siblings already had).
- The full DSP suite is green at 220 tests (two new loopback cases).

## [9.90] — 2026-07-26

- **C-QUAM AM-stereo transmit** (issue #32, milestone 3) — the encoder
  counterpart of the C-QUAM decoder. `CQUAMStereoEncoder` (promoted from
  the spec test fixture, so it is bit-identical and round-trips through
  the production decoder at >30 dB separation) emits the classic
  Motorola form: a pure-AM envelope carrying the mono sum (L+R) — any AM
  receiver hears mono — with the difference (L−R) plus a 25 Hz pilot in
  the phase. Wired into `TXChain`: in AM mode with a stereo source (the
  file player), the sum drives the full processing chain as the envelope
  (peak control rides the envelope only, never the phase) while the
  difference is band-limited and delay-aligned and rides the quadrature.
  New "AM stereo (C-QUAM)" toggle in TX Controls (AM mode), persisted as
  `txCQUAM`. A first cut — the encoder core is exact and test-pinned; the
  through-chain stereo separation still wants dummy-load tuning, and the
  L/R orientation is to be confirmed on the air (like the SSB sideband
  sense was). Not yet transmitted on hardware.
- **TX telemetry logger** (calibration aid, issue #34) — an opt-in CSV
  capture of transmit telemetry for dummy-load work. While keyed it
  appends `burst, elapsed_s, drive_pct, fwd_v, rev_v, swr, watts_est,
  pa_current_a, temp_c` to a per-session file under
  `~/Documents/HermitSDR TX Telemetry/`, one burst index per key-down so
  drive-level sweeps group cleanly. Off unless the `txTelemetryLog`
  default is set (`defaults write com.hermitsdr.app txTelemetryLog -bool
  true`), so it never runs in normal operation and adds no UI. Purpose:
  gather the PA-current-vs-drive points needed to re-fit the low-end
  current curve and to calibrate forward power against an external meter
  over a slow remote link, where reading live meters is impractical.

## [9.80] — 2026-07-22

- **Niagara waterfall mode** — a new hybrid view (the waterfall picker is
  now Flat / 3D / Niagara). The most recent rows lie on a flat "river"
  running toward you, then curl over a lip and fall away into the
  distance for older rows — a spectrum waterfall that pours over a cliff.
  Built on the existing 3D mesh path with a bent geometry and its own
  camera; amplitude adds relief on the flat and fades down the falls.
  A first cut — the cliff position, fall depth, camera angle, and
  shading on the falls are all easy to tune from here.

## [9.73] — 2026-07-22

- **Stream Deck support — foundation** (#52, physical companion to #24):
  the pure, unit-tested groundwork for driving an Elgato Stream Deck as a
  radio operator keypad. `StreamDeckProtocol` (model table + HID image-
  report framing + key-state parse + brightness/reset feature reports,
  MK.2 15-key first) and a **shared action model** (`DeckAction` /
  `DeckButton` / `DeckPage` / `DeckLayout`) that the physical deck and the
  future on-screen deck (#24) both use — radio actions (PTT, TUNE, band,
  mode, tune steps, NB/NR/notch/split/sub toggles, memory, palette) and
  media actions (clip/segment/stop/URL). Native IOKit HID, no third-party
  dependencies. 6 protocol tests green; no user-visible feature yet — the
  HID transport, tile rendering, radio wiring, and config UI follow in
  #52's later phases. TX keys will sit behind the existing ARM interlock.

## [9.72] — 2026-07-21

Two low-hanging issues off the board:

- **OmniSkimmer RTTY handles off-nominal shift** (#15): the probe already
  measures the FSK shift, so the decoder is now seeded from that
  measurement instead of a hardwired ±85 Hz (170 Hz). Shifts from 170
  through ~300 Hz classify and decode; a 250 Hz-shift signal is now a
  regression fixture. Wider shifts (425/850 Hz) put a tone past the
  ~375 Hz channelizer bin edge and still need a multi-bin RTTY combiner
  (noted on #15 as future work).
- **PA drain-current meter stops showing a wrong near-zero value** (#34):
  the AIN→amps fit is calibrated at operating power and its offset
  subtracts the idle-bias baseline, so below ~1 A it under-read ~10× (it
  showed 0.04 A at a real ~0.5 A). The meters now show "—" below the
  trust floor — honestly "unknown" rather than a precise-looking wrong
  number. Operating-power readings (the ones used to confirm the radio's
  power calibration) are unchanged. A correct low-end curve needs a
  dummy-load current measurement to calibrate.

## [9.71] — 2026-07-21

**Bug-sweep + performance pass** (four parallel subsystem reviews — RX
DSP, waterfall/GPU, arcade overlay, memory/CPU — every finding verified
against the source before fixing):

Bugs:
- **Arcade sprites starved under load** (HIGH): the overlay's 1 Hz
  scheduler was a `Timer.publish` stored on the view struct, so every
  `RadioState` publish rebuilt the struct and reset the countdown before
  it could fire. With OmniSkimmer or the DX cluster running (spots
  publish several times a second), time-scheduled sprites never spawned
  AND their cleanup never ran — which also left `comboEvents` growing
  and pinned the overlay at 60 fps. Converted to a `.task` loop tied to
  view identity (the same fix the ticker already uses), so it survives
  rebuilds. This is the same class of bug the ticker hit; it had spread
  to the sprite scheduler.
- **Trophy case miscounted**: six trophies added recently (shack cat,
  QSL pigeon, tumbleweed, fireflies, meteor scatter, disco ball) were
  awarded but missing from the catalog, so they were invisible and the
  counter could read "7/6". Catalog completed; the counter now tallies
  only catalogued trophies.
- **Waterfall peak-hold fell at the wrong rate on ProMotion**: it
  decayed per draw frame, so it dropped twice as fast at 120 Hz as at
  60 Hz. Now scales by ingested rows (like the ghost trace) — refresh-
  rate independent, and it freezes when the data stalls.
- **`heardGrids` grew unbounded**: the FT8 heard-grid map only ever
  appended, one entry per Maidenhead field for the whole session. Now
  capped (least-heard evicted).

Performance:
- **RX down-conversion mixer** fused from six vDSP passes (4×mul + sub +
  add) into a single `vDSP_zvmul` complex multiply — same math, far less
  memory traffic at up to 1536 kHz. Sideband-sense regression tests
  confirm it's identical.
- **Decimator cascade** no longer allocates a fresh output array per
  stage per block (~2.7k heap allocations/s at 1536 kHz eliminated) —
  reuses a persistent buffer, COW-safe.
- **Mixer phase ramp** writes through an unsafe buffer pointer, dropping
  per-element bounds checks on a full-rate scalar loop.
- **Depth-of-field blur target** (a ~15 MB full-drawable texture per
  renderer) is now allocated only while the 3D waterfall's DOF is active
  and freed in the default flat mode, instead of sitting resident always.

Deliberately not changed: the 180 s IQ time-machine ring stays always-on
(gating it would break "rewind what already happened," and its RAM isn't
scarce on the target hardware); the P1 per-sample IQ decode keeps its
current form (a subscript-fill micro-opt wasn't worth risking an
un-hardware-testable receive path).

## [9.70] — 2026-07-20

- **Usage-ping system, both ends** (extends the 8.20 Settings ▸ Privacy
  beacon): the app now POSTs its anonymous daily ping — install UUID,
  app version, build, full macOS version, CPU architecture — as JSON to
  hermitsdr.com/api/ping (endpoint still overridable via the
  `usagePingURL` default, no rebuild needed). The server side ships in
  the repo under `tools/server/`: a stdlib-only Python capture service
  (systemd-sandboxed, nginx-fronted with rate limiting) that appends
  one JSON line per ping and resolves a coarse country from the
  connection's IP **locally** via geoip — no third-party analytics or
  lookup services on either end, IPs never leave the box. Includes a
  `telemetry-report.py` summarizer (unique installs; breakdowns by app
  version / macOS / arch / country, counted per-install rather than
  per-ping) and a step-by-step Debian/Ubuntu install README. Hardened
  and integration-tested against malformed input: strict field
  allow-list, UUID-shape check, 2 KiB body cap, printable-ASCII
  clamping — junk is answered 204 and dropped, never reflected. The
  toggle help text and a new README Privacy section disclose exactly
  what is (and is not) collected.

## [9.60] — 2026-07-20

- **Disco ball**: at most once every 3 hours (the timer re-randomizes
  to 3–6 h after each show), a mirror ball winches down from the top
  of the window with a damped overshoot, spins — facet highlights
  sweep the tiles — and throws twelve hue-cycling rays plus wandering
  sparkle glints for about five seconds before retracting into the
  ceiling like nothing happened. Arcade FX only. New trophy:
  MIRROR BALL — THE BAND IS A DANCE FLOOR.
- **Every build is now code-signed** with the Developer ID Application
  certificate (Damon's Apple Developer Program membership, team
  UG29A6ZW54) — Debug and Release both, wired as manual signing in the
  project. Stable identity means the Keychain authorization dialog now
  appears at most ONCE per protected item, ever, instead of once per
  rebuild; it also clears the runway for the first notarized public
  release (#43 — one `notarytool store-credentials` step remains).

## [9.51] — 2026-07-20

- **Keychain prompt tamed**: the Discord token now loads from the
  Keychain LAZILY — only when the integration is enabled at launch,
  when it starts, or when its settings window opens. Idle launches
  never touch the Keychain, so unsigned Debug rebuilds (whose identity
  churn triggers the macOS authorization dialog) no longer ambush you
  with a prompt when you aren't using Discord. A token freshly read
  from the Keychain is also no longer written straight back (the write
  was its own second prompt). Prompts disappear entirely once Debug
  builds sign with a stable identity (#43 — needs the one-time Xcode
  certificate step).

## [9.50] — 2026-07-20

**The sparkle menagerie** — six new inhabitants for the arcade layer
(all behind Arcade FX, all click-transparent, all rate-limited):

- **Shack cat**: pads along the spectrum boundary, sits, swishes its
  tail, blinks its green lamp eyes, swats one spark out of the
  spectrum, stretches, and leaves. Joins the critter rotation.
- **Tumbleweed**: when the S-meter has sat on the floor with zero
  decode events for 3 straight minutes, a tumbleweed rolls across the
  dead band, hopping less and less. Comedy that doubles as a
  band-condition indicator.
- **Fireflies**: after local sunset (21:00–04:59), a six-firefly swarm
  drifts through the deep waterfall every few minutes, each pulsing on
  its own clock.
- **QSL pigeon**: logging a QSO launches a courier pigeon that flaps
  across the sky towing your QSL card on a string. The bureau was
  never this fast.
- **Meteor showers**: during the nine real annual showers (IMO UTC
  calendar — Quadrantids through Ursids), meteors streak the spectrum
  sky with bright heads and fading trails; some say PING! because
  every ham hears meteor scatter in their heart. First sighting of
  each shower is its own trophy — nine collectibles a year.
- **Satellite pass**: every 15–40 minutes a tiny satellite crosses the
  top of the window — solar panels, blinking beacon, and one specular
  glint mid-pass when the panels catch the sun.

New trophies: SHACK CAT, DEAD AIR, NIGHT SHIFT, PAPER CHASE, and the
nine METEOR SCATTER shower observations.

## [9.40] — 2026-07-20

Three feature remainders off the board (#15, #42):

- **OmniSkimmer multi-bin combining** (#15): off-center RTTY whose far
  tone aliased past the ±187.5 Hz channel edge was classify-only — now
  it decodes verbatim. The filterbank is critically sampled at the
  channel spacing and keeps the input carrier phase, so the
  straddle-side neighbor's stream adds essentially in phase (relative
  phase e^(−jπ/N) ≈ 1.4°); one coherent add restores the far tone at
  full amplitude. Found and fixed on the way: aliasing inverts the
  apparent tone order, and inverted Baudot is 100% printable letters —
  the printable-ratio polarity score could NOT tell the two UARTs apart
  (deterministic garbage from the wrong one). Polarity is now scored by
  stop-bit validity (the line must idle mark after each character):
  correct polarity scores ~1.0, inverted ~0.65, decisive. The +140 Hz
  heavy-straddler fixture is upgraded from classify-only to a full
  verbatim-decode regression.
- **Keychain secrets** (#42): the Discord token now lives in the macOS
  Keychain instead of UserDefaults — it previously rode the settings
  mirror into a plaintext, hand-editable Settings.plist. Migration is
  automatic and sweeps every launch (a stale mirror import can
  reintroduce the defaults copy). The LoTW fetch gains an opt-in
  "Remember password (Keychain)" checkbox — off by default, one-shot
  behavior unchanged — plus username prefill (saved login, else the
  station callsign). Unsigned Debug builds may show one Keychain
  prompt per rebuild for existing items (identity changes); signed
  releases (#43) won't.
- **Post your own spots** (#42): a spot composer in the DX Cluster
  window sends "DX <kHz> <call> <comment>" at the VFO A frequency.
  One node is enough (the cluster network propagates it), so posting
  walks the enabled nodes in config order and stops at the first
  success; receive-only RBN feeds are skipped. The command formatter
  rejects non-callsigns, flattens newlines (no smuggled second telnet
  command), and caps the comment — all regression-pinned.

## [9.31] — 2026-07-20

**Second full bug sweep** (four parallel reviews over everything shipped
since 8.11; every finding verified before fixing — 24 fixes):

The big ones:

- **cty.dat parsing collapsed to ONE entity at runtime**: Swift's
  grapheme clustering makes "\r\n" a single Character, so splitting a
  CRLF file on "\n" never split at all — the authoritative country
  mapping silently fell back to the approximate tables since 9.10.
  Line endings normalized; the real bundled snapshot is now test-pinned
  (300+ entities).
- **LoTW report parser crashed on malformed ADIF** (negative length
  field built an inverted range — reproduced, fixed, regression-pinned)
  and **TQSL uploads could deadlock forever** on a chatty run (pipes
  never drained → 64 KB buffer → TQSL blocks → "Uploading…" for
  eternity). Both pipes now drain continuously.
- **The arcade resync guard ate every busy FT8 slot**: ft8Spots
  republishes wholesale with fresh UUIDs each slot, so >12 "new" spots
  is a NORMAL band, not a resync — fireworks/combo/SPOTTER never fired
  on active bands. Guard now keys on an empty known-set only.
- **Off-center RTTY misclassified as CW**: the probe's 0.4·peak
  envelope gate dropped frames of the prototype-skirt-attenuated far
  tone; gate lowered to 0.15 + decaying peak reference (one static
  crash no longer poisons the verdict) + a confidence-driven re-probe
  escape hatch (≤ once/10 s) + polarity-flip hysteresis on the text.
  Off-grid RTTY regression-pinned (+100 Hz decodes verbatim; +140 Hz
  classifies; single-bin decode past the alias edge stays future work).
- **Cluster reconnect churn**: a failure fired BOTH the receive-error
  and state-failed paths, doubling reconnects that then cancelled each
  other's fresh connections in an endless login loop. Connection
  generations now orphan stale callbacks.
- **QSO log durability**: atomic writes (a crash mid-write could
  silently destroy the whole logbook), no rewrite-on-load, batched
  confirmation flips (was O(k·n) encodes + k disk writes on main).

Also: LoTW passwords with "+" now encode correctly; ADIF export forces
en_US_POSIX/Gregorian (Buddhist-calendar systems exported year 2569);
mode-guess uses whole tokens ("5 EL BEAM" no longer tunes AM); bare
"CONGO" rarity match no longer flames common 9Q calls; the ticker's
spawn timer survives parent re-renders (it could starve entirely on
busy bands), its backdrop no longer swallows waterfall clicks, crawler
clicks outlive spot expiry, and the RBN preset pair is addable
separately; node colors keyed host:port + stable across deletes;
worked/confirmed badges use O(1) sets (was ~10⁶ string compares/s
worst-case); stale post-limiter scope/IMD cleared on disarm; ghost
decay tied to ingested rows (ran 2–4× fast, refresh-dependent); WWV
line clears when all clusters stop; skimmer empty-state and probing
labels updated.

## [9.30] — 2026-07-20

**OmniSkimmer speaks RTTY (issue #15, phase 3 opens):**

- Every fresh candidate is now probed for ~1.5 s and classified: on/off
  keying → CW, continuous carrier with a two-cluster frequency split of
  ~110–260 Hz → RTTY. Verdicts are committed per candidate; the CW
  decoder runs provisionally during the probe so no text is lost.
- **RTTY decode on the subchannels**: a per-candidate frequency
  discriminator (8.25 frames/bit at 45.45 Bd on the 375 Hz frames)
  drives the existing BaudotUART — with BOTH mark/space polarities
  decoded in parallel and the higher printable ratio owning the text,
  so sideband/polarity conventions sort themselves out.
- Panel rows wear a mode chip (CW green / RTTY purple / ? while
  probing); RTTY waterfall labels go violet.
- Acceptance test: three synthesized Baudot FSK carriers through the
  real channelizer+tracker classify RTTY and decode "RYRY DE HERMIT"
  verbatim at >0.8 confidence, while keyed CW neighbors stay CW; the
  25-CW-signal test still passes untouched.

## [9.20] — 2026-07-20

**The logbook grows up (issue #42, continued):**

- **QSO Log window** (Tools ▸ QSO Log): the full searchable logbook —
  filter by call/band/mode, per-band counts, entity names from cty.dat,
  confirmation ticks, per-row delete, ADIF export.
- **LOG IT in the TX console**: a quick-entry field right under PTT —
  type the call as the over ends, hit return, done (current VFO
  frequency, mode, UTC). Confirms with a green tick.
- **"New ones" spot filter**: hide every call already in your log —
  combined with the rarity flames, LoTW ✓, and worked ⭑ badges, the
  spot stream now ranks itself by what YOU still need.

## [9.10] — 2026-07-20

**Authoritative DXCC mapping (issue #48):** callsign→entity now comes
from the AD1C country file (cty.dat — the same database every major
logger uses), with a snapshot bundled in the app and a weekly-refreshed
cache from country-files.com. Full exception lists mean the ticker's
country names are now CORRECT (VP8STI resolves to South Sandwich, not
Falklands), and the rarity flames gained an entity-NAME bridge — the
prefix-ambiguous most-wanted entities the 8.80 table deliberately
omitted (South Sandwich, Malpelo, Mount Athos, Swains, Glorioso,
Tromelin…) now burn when the authoritative file identifies them. The
built-in approximate tables remain as offline fallback; parser,
exact-call precedence, portable forms, and the rarity bridge are
fixture-pinned (CountryFileTests). Live Clublog most-wanted stays open
on #48 (needs an API key).

## [9.00] — 2026-07-20

**The operator release** (milestone: HermitSDR becomes a station tool,
not just a receiver — issues #40 + the #42 MVP):

TX instrumentation (#40, closing it):

- **Post-limiter scope overlay**: a crisp cyan edge line on the phosphor
  mod scope showing what ACTUALLY modulates — the gap under the
  pre-limiter fill is the limiter/CESSB's work, finally visible.
- **Two-tone IMD3 analyzer**: continuously watches the post-limiter
  audio and, when the output is a credible tone pair (feed a two-tone
  file through the TX file player), measures IMD3 by FFT and grades it
  in the TX Meters footer — CLEAN ≥30 dB, OK ≥24, DIRTY below.
  Self-qualifying: voice/noise never gets mis-graded (refusal pinned by
  test, measurement pinned within ±2 dB against injected products).
  Architecture honesty: the 2-TONE button's RF pair is synthesized
  clean and bypasses the audio chain, so this grades the CHAIN;
  PA/RF IMD stays a dummy-load-with-outside-receiver job (#13).

QSO log (the #42 MVP):

- **In-app logbook**: "Log @ VFO" in the LoTW window records call +
  frequency + mode + UTC now; JSON in Application Support; last five
  shown with confirmation ticks.
- **ADIF export** (3.1.4: USB/LSB→SSB, SAM→AM, UTC fields, band
  tokens — test-pinned) ready for TQSL's sign-and-upload.
- **Worked-before badges**: spots now wear ⭑ when the call is in your
  log (cyan) or LoTW-confirmed (green) — alongside 8.50's "will
  confirm" ✓.
- **LoTW confirmation matching**: fetch your QSL report (credentials
  used once, never stored, cleared after the request) and matching log
  entries flip to confirmed; the report parser and call|band|mode match
  keys are test-pinned.

## [8.90] — 2026-07-20

**DX cluster follow-ups (issue #41, closing out):**

- **Spot filters**: band picker, "LoTW only" (needs the badge list),
  and "Humans only" (hide skimmer spots — tame the RBN firehose).
  Filters apply everywhere at once: the window rows, the waterfall
  labels, and the ticker.
- **Per-node colors**: each configured cluster gets a stable color —
  a dot on its config row, the "de spotter" text, and a ring around
  its waterfall labels, so multi-cluster spots are tellable apart at
  a glance.
- **Solar line**: WWV/WCY propagation broadcasts relayed by clusters
  now show in the window footer (SFI / A / K at a glance) instead of
  being dropped.

## [8.80] — 2026-07-20

**Rarity flames** 🔥: ticker crawlers from most-wanted DXCC entities now
burn. A built-in Clublog-derived top-50 table (distinctive prefixes
only — ambiguous ones like VP8 are deliberately omitted so a common
Falklands call never wears an undeserved flame; longest-prefix match,
test-pinned) maps rank → flame intensity: 2–5 flickering tongues,
growing height and vigor toward rank 1, ember bubbles shedding off the
top half of the table, and a bonfire for P5. Rare calls also go gold
with an orange glow and name the entity in their tooltip; the ticker
strip grew to 13 % of the waterfall (was 10) for flame headroom.

## [8.70] — 2026-07-20

**The deluxe eye-candy batch (issue #44) + ticker tuning:**

- **Glowing glyph readout**: the VFO frequency renders in-scene from a
  runtime-built digit atlas, just right of the VFO line — the numerals
  feed the bloom/halo chain like every other light source, and breathe
  with the audio. Flips sides when it would clip.
- **3D depth of field**: in 3D mode the far ridge and horizon melt into
  a blurred copy of the scene while the near rows stay razor sharp;
  eases in and out with the mode toggle.
- **Long-exposure ghost trace**: a minutes-scale max-hold (a ~20 dB
  carrier lingers ~7 minutes) drawn as a dim violet memory behind the
  live and peak traces — where signals WERE. Clears on retune like the
  peak trace.
- **Koi, evolved**: each swim wears its own color morph (gold through
  calico and dusk reds), and mid-crossing the koi now JUMPS — the
  water-warp fades while it's airborne and a splash ring warps the
  surface where it lands.
- **Degauss**: switching palettes rings the tube — a horizontal wobble
  and an RGB purity ripple that settle over ~0.8 s, exactly like
  slapping the side of a 1984 Trinitron.
- **Ticker tuning** (user feedback): crawlers cross in 26–36 s (was
  12–19), spawn 4.5 s apart (was 2.4), carry generous hit targets, and
  clicking one now sets band, frequency, AND mode — the mode guessed
  from the spot comment (FT8/CW/SSB tokens) or band-plan heuristics
  (CW segments, LSB below 10 MHz, USB above), test-pinned.

## [8.61] — 2026-07-20

- Documentation sweep: the README's decade-long intro paragraph is now
  a readable era-by-era story; Highlights, Using, Architecture, and the
  Roadmap catch up with everything through 8.60 (the old roadmap still
  listed the TX antenna picker, EDR, and "a CW skimmer someday" — all
  long since shipped). Capability table gains OmniSkimmer and Spotting
  rows. Outstanding to-dos filed as issues #39–#44.

## [8.60] — 2026-07-20

**DX cluster grows up (and puts on a show):**

- **Multiple clusters at once**: the DX Cluster window manages a list of
  connections — each with its own enable switch, status line, and
  optional login override (empty = station callsign; SSIDs like WU1T-2
  let one call hold several sessions). Add from presets or custom;
  spots from all nodes merge into one deduped stream, each tagged with
  the node it came from (hover any spot). 8.50's single-cluster
  settings migrate automatically.
- **Times Square ticker** (toggle in the DX Cluster window, default
  on): spots crawl across the bottom of the waterfall, left to right,
  capped at 10 % of the waterfall's height — BAND chip (colored by
  band) · CALLSIGN (per-spot font family, size, and hue) · COUNTRY.
  Five deterministic motion personalities: bob, wobble, pulse, a
  mid-flight barrel roll, and the full showboat combo. Click a crawler
  to tune to it. Band + DXCC-prefix country mapping are pure and
  test-pinned (~200-prefix built-in table).
- **RX/TX antenna chips** (header, ANAN only): which jacks are live is
  now unmissable — a green RX chip and an orange TX chip (red while
  keyed, glowing when armed) sit beside the clock, and each doubles as
  a quick-switch menu.
- **Consistent window chrome**: every auxiliary window (DX Cluster, TX
  Meters, decoders, multimeter, …) now wears the main window's dark
  navy and dark controls instead of the system's light-gray chrome
  (user report: mismatched grey-brown backgrounds).

## [8.50] — 2026-07-20

**Two new integrations + the road to signed builds:**

- **DX cluster spotting** (`Integration/DXCluster/`, Integrations ▸ DX
  Cluster): telnet client for DX Spider/AR-Cluster/CC-Cluster nodes
  (and the RBN skimmer feeds) — logs in with your station callsign,
  parses spot lines (parser is pure + test-pinned across the dialects,
  junk rejected), reconnects with capped backoff. Spots appear as
  magenta labels on the waterfall at their frequency (in-span only,
  fading with age, click to tune VFO A) and as live rows in the window
  (time/freq/call/comment/spotter, skimmer spotters tinted). Presets
  for VE7CC, NC7J, W3LPL, and both RBN feeds; per-call dedupe, 300-spot
  cap, 15-minute expiry, persisted host/port/enable.
- **LoTW support** (`Integration/LoTW/`, Integrations ▸ LoTW):
  - *Badges*: opt-in download of ARRL's public LoTW user-activity list
    (cached in Application Support, weekly refresh) — spotted calls
    that upload to LoTW get a green ✓ ("it'll confirm"), portable
    prefixes/suffixes handled. No account needed.
  - *Sign & upload*: pick any ADIF log (WSJT-X's wsjtx_log.adi, the
    FT8 panel export) and it's signed with your callsign certificate
    and uploaded via TrustedQSL's CLI (`tqsl -d -u -a compliant`);
    duplicate-only uploads reported as such. Requires TQSL + a cert;
    the window says so when they're missing. Credentials never touch
    this app.
- **Signed distribution scaffold** (`tools/release.sh`): Release build
  → Developer ID signing with hardened runtime → notarytool submit →
  staple → Gatekeeper-verified zip in `build/`. Two one-time manual
  steps (create the Developer ID certificate in Xcode; store a notary
  keychain profile) are documented in the script header.

## [8.41] — 2026-07-20

- Discovery: the ANAN's link-local fallback address (169.254.76.129) is
  now in the default unicast probe list — when the router ignores its
  DHCP requests (the known lease failure) the radio is found on the
  first probe burst instead of relying on broadcast reach. Diagnosed
  live: a wedged boot (PHY answering ARP, discovery engine silent)
  needed a power cycle; the lease failure then recurred as usual.

## [8.40] — 2026-07-20

**TX Meters, the eye-candy-that-works edition** — the window's zones,
scales, and coach logic are unchanged from the hardware-validated 3.70
originals; the presentation is rebuilt in the app's GPU family look:

- **GPU phosphor modulation scope** (`Rendering/TXScopeRenderer.swift`,
  `txscope_fragment`): the pre-limiter envelope renders as a mirrored
  phosphor trace — dark core at the midline, glowing edge, bin-smooth
  interpolation, half-second time ticks riding the scroll, the target
  zone washed onto the glass. The limiter ceiling is a pulsing amber
  line that RAGES when the flat-top lamp latches, and every peak shaved
  above it burns as a red slab (brighter than SDR white on EDR panels).
  The face dims when TX is disarmed.
- **LED-segment meters**: all seven bars (mic/speech/comp/limiter/ALC/
  PWR/SWR) are now 36-segment LED ladders with zone-colored unlit ghost
  scales, tube shading, and a falling amber peak-hold tick (1.2 s hold)
  — read your syllable peaks without staring. PWR moved to the
  wattmeter √ (voltage-linear) scale, matching the multimeter.
- **Warning jewels**: the MIC CLIP / FLAT TOP / OVERDRIVE / UNDERRUN
  lamps are glass indicator jewels with a specular sparkle and a
  colored glow when lit; labels glow with them.
- **LCD telemetry chips**: TEMP / PA / FWD / REV readouts in the
  multimeter's green-on-black LCD style. Coach text now glows its
  verdict color.

## [8.31] — 2026-07-19

**Lightning-watch false alarm fix** (user report: the "heavy static
crashes" chip stuck on permanently):

- The detector was counting ordinary band activity as weather — CW
  key-downs and voice plosives exceed the noise blanker's 5× blanking
  gate on full-span IQ, so the "crash rate" never fell below the clear
  threshold on any active band. Detection is now storm-specific: a
  fixed 10× threshold (independent of the user's blanker setting) with
  a 20 ms hold-off so one crash counts once, not once per ring of the
  envelope.
- Watch thresholds recalibrated to deduped crashes/s: warn at a
  sustained 4/s, clear after 2 consecutive minutes under 1/s.
- The chip is now click-to-dismiss (✕) — dismissing snoozes the watch
  for 30 minutes. The sprite layer stays click-through; only the chip
  takes the tap.

## [8.30] — 2026-07-19

**Second fruit basket:**

- **Trophy Case** (Tools ▸ Trophy Case): every achievement on one dark
  shelf — earned in gold, locked with a padlock and its how-to-earn
  hint, plus a running count. Reads the persisted trophies from 8.20.
- **Skimmer acquisition sparks**: every newly tracked OmniSkimmer
  candidate now fires the same expanding decode spark on the waterfall
  that FT8/CW decodes get — acquisitions glitter as the skimmer finds
  carriers.

## [8.20] — 2026-07-19

**Low-hanging fruit batch** (small comforts, autonomously gathered):

- **Privacy toggle**: the anonymous daily usage ping (install ID + app/
  macOS version, nothing else) now has a visible switch — Settings ▸
  Privacy. It was previously opt-out only via a hidden defaults key.
- **Kp chip**: the header now shows the live planetary K-index next to
  the UTC clock — green when quiet, orange at Kp 4, red in a storm —
  with a propagation-odds tooltip. Same hourly NOAA number that drives
  the 3D sky's aurora.
- **Multimeter drag pointer**: a passive orange peak-hold pointer rides
  up with the needle, holds 2 s, then drifts back — like the lazy
  pointer on a bench meter. Resets when the function knob turns.
- **Achievements persist**: trophies are earned once, ever — the toast
  no longer repeats every session (`arcadeAchievements` defaults key).
- CLAUDE.md refreshed (issue list current, 7.90–8.20 map for future
  sessions).

## [8.11] — 2026-07-19

**Full-codebase bug sweep** (five parallel reviews over rendering,
OmniSkimmer, the new UI layer, recent DSP changes, and app state; every
finding re-verified against the source before fixing — 18 fixes):

Crash/UB class:
- OmniSkimmer's Metal staging loop read up to N−1 elements past the end
  of its input arrays on nearly every batch (masked only because the
  stdlib compiles the bounds check out and the kernel never touched the
  tail). Staging count now exact.
- `pngData`'s CGContext kept `&raw` past the initializer call —
  formally dangling by `makeImage()`. The whole use now sits inside
  `withUnsafeMutableBytes`.

Correctness:
- **File replay no longer feeds OmniSkimmer**: the tee ran on replayed
  IQ under the previous session's center/rate, producing confident CW
  spots at garbage frequencies that click-to-tune would chase. Live
  radio IQ only, per the issue #15 contract.
- Skimmer spots/stats and the lightning watch now clear on disconnect
  (both froze stale — the panel showed a dead session's spots as live,
  and a tripped warning could persist through hours of idle).
- Lightning watch hysteresis: quiet seconds must now be CONSECUTIVE
  (they accumulated across noisy interludes, clearing mid-storm), and
  sustained legitimate high crash rates are clamped instead of dropped
  (the wrap guard silently muted the watch during the most violent
  storms — its strongest-signal case).
- Tracker: `reset()` clears the ignore list (channel-keyed ignores
  survived retunes and suppressed innocent frequencies); ignore now
  covers ±1 channel (exact-match ignores respawned the spot within
  seconds); drift/acquisition can no longer treat the ±fs/2 wrap seam
  as frequency-adjacent.
- `onUpdate` closure read moved onto the main queue (unsynchronized
  cross-thread read raced RadioState's wiring at launch).
- `writeIndex` now advances under `rowLock` (readers locked, the writer
  didn't — latent race for any off-main `addSpark` caller).
- Decode-spark pruning wraps ring distance like the render path —
  seam-adjacent sparks were killed after 1 s while still visible.
- Waterfall PNG capture times out with nil after 3 s instead of hanging
  its caller forever when the window is occluded/minimized (paused MTK
  view never drains the queue).
- Persistent GPU failure no longer grows the channelizer's input
  buffers without bound (~12 MB/s) — the backlog drops, history stays.
- WEFAX slant/phase re-render caps at the CAPTURED profile's line
  budget (switching the picker to a slower profile after a long chart
  silently truncated the corrected image). Pre-existing since 4.50.
- NoiseBlanker `reset()` clears the impulse edge state (one-event
  undercount per TX unkey).

Arcade polish:
- The balloon is no longer culled 7 s before its fade (it vanished
  abruptly near the top; the fade-out was unreachable).
- Combo meter: ID-cap resets and arcade re-enables no longer re-count
  every displayed spot as a fresh decode (phantom ×50 surges, spurious
  ON FIRE and shatters). Resync bursts are absorbed silently.
- The 4:20 leaf dedupe key includes the day — multi-day sessions only
  fired on day one.
- Periscope: dropped a no-op `.clipped()`; it now emerges from below
  the window edge properly.

Also reviewed clean: every Swift↔MSL struct layout and buffer index,
the CESSB scratch refactor (proven identical to the pre-refactor
output), PrefixMeanTable semantics, capture-buffer lifecycles, the Kp
fetch, persistence-key invariants, and passband-aura math.

## [8.10] — 2026-07-19

**The instrument release:**

- **Analog multimeter** (Tools ▸ Analog Multimeter, ⌘⇧M): a
  finely-detailed taut-band needle meter in its own window — "HERMIT
  ELECTRIC CO. MODEL 800". Canvas-drawn face: colored zone arcs, an
  anti-parallax mirror band, minor/major ticks with serif labels, a
  spring-physics needle (real ballistics with a bounce off the end
  pegs), counterweight, jeweled hub, corner screws, glass highlight
  sweep, warm lamp glow, and a green LCD sub-readout. Six functions on
  a click-to-rotate knob: SIG (dBm/S-units), PWR (voltage-linear watts
  scale, full-scale from `maxExpectedWatts`), SWR (classic compressed
  scale), PA amps, forward bridge volts, PA temperature. Functions with
  no live source park the needle and dim the LCD.
- **Tools menu** (new top menu): the multimeter plus one-stop access to
  Bandscope, Decoder Activity, Stations Heard, TX Meters, and the TX
  Audio Chain windows.

## [8.00] — 2026-07-19

**The full arcade** (milestone: the gamification generation, complete):

- **Koi in the waterfall** (GPU): every few minutes a golden koi swims
  clear across the waterfall — the water (the sample coordinates)
  bulges around its body and warps back behind it, tail wiggling, all
  in the fragment shader. Flat view, Arcade FX gated.
- **Live aurora** (real space weather): the 3D sky's aurora strength
  now follows the actual planetary K-index (NOAA SWPC, fetched
  hourly, silent when offline). Quiet sun = faint curtains; Kp 5+
  storm = the sky rages — and a third crimson curtain unfurls —
  exactly when the bands die.
- **Prefix fireworks**: the first time a callsign prefix is heard this
  session (FT8/FT4 spots), a firework bursts at its waterfall
  frequency.
- **Combo meter**: decode events (new FT8 spots + new skimmer
  candidates) in a rolling 45 s window build a "×N COMBO" badge that
  pulses hotter as it climbs; letting it lapse shatters it into
  star fragments.
- **Achievement toasts** (once per session, gold-bordered, 🏆):
  SPOTTER, BIG GUN (S9+40), RAGCHEW RADAR (10 CW at once), ON FIRE
  (combo ×10), STORM RIDER (lightning watch cleared), BULGER
  MULTIPLICATION COMPLETE.
- **Skimmer health bars**: every waterfall label wears an RPG hit-point
  bar — full green at 40 dB SNR, red sliver when barely alive.
- **The critter parade**: the crab now has friends — a periscope that
  rises from the deep, scans with a glinting lens, and sinks; a
  four-duck convoy paddling the bottom edge; a little yellow submarine
  blowing bubbles. One critter every 5–12 minutes; the crab keeps its
  own never-twice-in-10-minutes rule.
- **4:20 leaf** 🍁: at 04:20 UTC — and at 4:20 am/pm local — a leaf
  flutters down from the top of the window, lands mid-waterfall, and
  goes up in flames and smoke.
- **Realism pass** (user feedback): the lightning airplane is now a
  proper little banner tug — high wing, tailplane, prop-disc blur,
  sagging tow rope, fluttering banner — at a believable ~22 s
  crossing (was 9 s); the Ukraine balloon grew a gored envelope,
  suspension lines, a woven wicker basket, an occasional burner
  flick, and a pendulum sway.

## [7.90] — 2026-07-19

**The arcade release** (sprites, a liquid seam, and a real safety
feature wearing a costume):

- **Liquid boundary** (GPU): the hard seam between the spectrum trace
  and the waterfall is now a glowing ribbon that undulates with two
  drifting waves, swells over strong signals (the vertex shader samples
  the live trace), breathes with the audio, and feeds the bloom chain.
  Flat view only; always on.
- **Arcade sprite layer** (`Views/ArcadeOverlay.swift`, master toggle
  "Arcade FX" in the palette menu, persisted, default on):
  - **S-meter floaters**: signals at S9+10 or better launch their
    reading ("S9+23") from the boundary at the VFO — it rises, wobbles,
    and pops. At most one per 4 s.
  - **Ukraine balloon** 🎈: a blue-over-yellow hot-air balloon drifts
    up through the whole display every 2–5 minutes, swaying.
  - **VOTE FOR DEMOCRACY**: sneaks into the spectrum region every few
    minutes, every letter dancing to its own beat in cycling hues,
    then fades away.
  - **The crab**: at most once every 10 minutes, two eye stalks peek
    over the boundary from a side edge, look down into the waterfall,
    blink twice, a claw sneaks up — then the whole crab pops.
  - **TX banner jiggle**: ACTIVATE TX CONTROLS periodically shimmies
    and cycles through brief hue-rotated psychedelia before composing
    itself. Never while armed or keyed.
- **Lightning watch** (NOT gated by Arcade FX — it's advisory safety):
  the noise blanker's impulse detector now runs even when blanking is
  off and counts broadband crash EVENTS; a sustained crash rate trips
  `lightningWarning` — a pulsing red chip appears, and once a minute an
  airplane flies across the waterfall towing "⚡ LIGHTNING STATIC
  RISING — CONSIDER DISCONNECTING ANTENNA". Heuristic (severe local
  QRN can trip it), self-clears after ~3 quiet minutes.

## [7.80] — 2026-07-19

**OmniSkimmer** (issue #15, phases 1 + 2): the GPU now does DSP, not
just pixels — a Metal polyphase filter-bank channelizer splits the
entire sampled span into ~375 Hz complex subchannels and a full-span CW
skimmer decodes every carrier at once.

- **Metal channelizer** (`DSP/OmniSkimmer/`): polyphase fold kernel +
  batched Stockham radix-2 FFT (one dispatch per stage, ping-pong) +
  per-channel metrics kernel (mean/peak power, fine-frequency offset
  from phase progression). 128 channels at 48 k up to 4096 at 1536 k,
  Blackman-Harris prototype, nothing baked into the shaders — rate/
  channels/taps flow from `ChannelizerConfig`. MSL compiled at runtime,
  so `swift test` instantiates the real GPU path and pins it against
  the CPU reference. CPU polyphase fallback when Metal is unavailable.
- **Secondary-pipeline contract honored**: the radio thread only
  appends to a bounded ring (overflow drops skimmer blocks and counts
  them — live RX/audio are untouchable); all GPU work runs on a
  dedicated coordinator queue; the skimmer always analyses the LIVE
  stream, never time-shifted replay; NCO retune / rate change / restart
  clear FIR history and candidates.
- **CW skimmer**: per-channel candidate tracker (attack hysteresis,
  hang time, drift-follow gated on mean SNR so key-up gaps can't
  random-walk a candidate off its carrier, boundary merge, temporary
  ignore) feeding one envelope-domain CW decoder per signal — adaptive
  keying threshold, self-correcting dit estimate (two agreeing short
  marks re-seed after a dah-first acquisition), WPM and confidence per
  signal, morse table shared with the CW mode decoder.
- **UI**: SKIM toggle in the decoder row (master switch, default off,
  persisted `omniOn`); OmniSkimmer panel — live rows (freq/text/SNR/
  WPM) sortable by SNR or frequency, click = tune VFO A, context menu
  ignore-for-10-min, diagnostics footer (channels × bin width, GPU
  ms/batch, active count, drops); green waterfall labels at each
  skimmed frequency, FT8-overlay conventions, click to tune.
- **Tests** (11 new): tone→channel mapping, IQ orientation pinned
  against SpectrumAnalyzer's display convention, fine-offset sign/
  magnitude, adjacent-tone separability, strong-carrier leakage bound,
  bit-continuity across arbitrary block boundaries, reset semantics,
  frequency mapping across all six rates, GPU-vs-CPU agreement, and
  the phase-2 acceptance test: 25 simultaneous shaped-keying CW
  signals across the span, all tracked exactly once, ≥20 decoding
  "CQ TEST" verbatim.

Not yet: on-air validation (labels against real band activity, click-
to-tune accuracy live, backlog behavior at 1536 k with the radio
connected), RTTY/FSK/other phase-3 detector plug-ins, and time-machine
integration for candidates.

## [7.70] — 2026-07-19

**The Mario Kart release** (eye candy, fifth helping — gamified):

- **3D brightness overhaul** (user report: "pretty dark no matter what
  I do with Floor and Ref"): ambient floor lifted (shade now bottoms at
  0.70 instead of 0.40), hot ridges are emissive (+0.55·t self-glow),
  fog is thinner (density 1.8 → 1.25) and capped at 90 % so far ridges
  keep a shimmer of color, the reflection is less dimmed, and the glass
  floor + grid are brighter.
- **Rainbow rim sheen**: 3D ridge crests catch an iridescent
  grazing-angle rim light whose hue cycles across the span and drifts
  with time — pure Rainbow Road.
- **Carrier sparkles**: the beacon tracker now sheds coin-glint star
  sprites — 4-point flares that rise off strong signals through the
  spectrum region, twinkling gold (with the occasional icy one) before
  burning out. Spawn rate follows carrier strength; capped at 96.
- **Drift streak**: spin the dial fast and a cyan whoosh trails the VFO,
  sharpening toward the marker and fading ~half a second after you
  stop — the VFO shaft also flares while you're moving.
- **Passband aura**: the reception window glows gold with shimmering
  edges (GPU, additive under the SwiftUI overlay), bright in the
  spectrum region and fading down the waterfall.
- **S-meter boost flames**: past S9 the bar tip catches fire —
  flickering flame tongues lick ahead of the comet head, hotter the
  further over nine you go.

## [7.60] — 2026-07-19

**The shenanigans release** (eye candy, fourth helping — all GPU):

- **CRT Glass mode** (palette menu, persisted): gentle barrel
  distortion, scanlines, an RGB aperture-grille mask, animated film
  grain, a slow rolling brightness band, and heavier corner shading —
  all in the composite pass, eased in over ~0.3 s when toggled. Pairs
  outrageously well with the Phosphor and Amber CRT palettes.
- **Dreamy halos**: a second, much wider Gaussian (σ20) of the same
  bright-pass now composites under the tight bloom — hot carriers and
  the trace get big soft halos instead of just a rim glow.
- **3D starfield + aurora backdrop**: in 3D mode the flat clear color
  is replaced by a procedural night sky — two slowly weaving aurora
  curtains and twinkling hash-grid stars; the horizon matches the
  terrain fog so the far ridge dissolves into it.
- **VFO light shaft**: a soft crimson glow column under the VFO marker,
  drawn in the scene pass so the bloom/halo chain picks it up (main
  panadapter only).
- **Audio-reactive glow**: the final speaker mix's RMS envelope (fast
  attack, ~0.3 s release, self-zeroing when audio stops) breathes the
  bloom (+35 %), the halos (+60 %), the phosphor trace deposit, and the
  VFO shaft — the display pulses with what you hear.

## [7.50] — 2026-07-19

**The #37 closeout + a fourth helping of eye candy:**

Performance (the issue #37 rump — the backlog is now fully shipped):

- **SSTV/WEFAX re-render is O(1) per pixel**: the slant/phase slider
  paths now build one prefix-sum table per re-render (`PrefixMeanTable`)
  instead of running an O(window) scalar mean per pixel — a 1200-line
  WEFAX chart no longer re-sums the whole capture once per pixel column
  while you drag. Equivalence with the old scalar mean is test-pinned
  (clamping, fallback, and numerics at gray-level precision).
- **`framebufferOnly = true` restored**: PNG capture re-renders the
  composite pass into an owned texture instead of blitting the drawable
  — the compositor gets the fastest presentation path back, and the
  capture can never tear against presentation again.
- **CESSB allocation-free**: the analytic filter's padded inputs, four
  convolution outputs, and carried tails now live in persistent scratch
  (two fresh-array rounds per TX block gone); vDSP calls unchanged, so
  the output is bit-identical and the pinned envelope/containment tests
  agree.

Waterfall palettes (more colors, and *moving* colors):

- **Turbo** and **Spectral**: two new static multi-hue colormaps — the
  full blue→cyan→green→yellow→red sweep for maximum signal contrast.
- **Prism ✦** and **Nebula ✦**: the first *dynamic* palettes, computed
  procedurally in the shader from wall time. Prism lays the entire hue
  wheel across the dB range and drifts it one lap per minute; Nebula
  slowly rotates while its hue span breathes between moody two-tone and
  full rainbow over 90 s. Both keep a near-black noise floor and
  white-hot carriers, crossfade cleanly with every other palette, and
  color the 3D terrain too. (Uniforms grew `paletteMode`/`timeSec`.)

- **GPU S-meter**: the header meter is now a Metal shader — 57 LED
  segments (2 dB each) with rounded-bar shading, analog ballistics
  (35 ms attack / 300 ms damped decay between the 10 Hz meter ticks),
  a phosphor ember trail behind falling signals, a 1.2 s peak-hold
  marker, a hot comet-head glow at the bar tip (brighter than SDR white
  on EDR panels), etched S-unit ticks, and an S9 notch. Readout text
  stays SwiftUI on top. Same -127…-13 dBm scale and calibration.

## [7.40] — 2026-07-19

**The indulgence release** (eye candy, third helping):

- **Glass-floor reflections in 3D**: the terrain is drawn mirrored
  beneath a translucent gridded floor plane — depth-tested, fogged, and
  dimmed under the glass. Three mesh passes, still trivial GPU load.
- **Draggable 3D camera**: drag on the waterfall region (in 3D mode)
  orbits the camera — azimuth ±66°, elevation 5°–72°; double-click
  resets and resumes the automatic drift. The spectrum-trace region
  keeps its click/drag tuning, and ⌥-scrub still wins.
- **Carrier beacons**: the strongest live-trace peaks (chunk-max scan,
  12 dB over the median, EMA-tracked) get warm pulsing glows that ride
  the trace and follow carriers as they drift. Up to 8, self-managing.
- **Sparks ride the history**: decode rings are now pinned to the row
  they decoded — they scroll into the past with the waterfall and fade
  out as they ride down, instead of hovering at the top.

## [7.30] — 2026-07-19

**Eye candy, second helping** (all GPU, all in the existing post chain):

- **True EDR/HDR output**: the drawable went rgba16Float in extended
  sRGB with `wantsExtendedDynamicRangeContent` — on XDR panels, bloom
  and hot carriers render *brighter than SDR white* (headroom queried
  per frame, capped ×3; SDR panels clamp exactly as before). PNG
  capture handles the float drawable (tone-clamped to SDR).
- **Decode sparks**: every FT8/FT4 spot and CW/RTTY/SSTV decoder
  bookmark fires an expanding glow ring on the waterfall at the decoded
  frequency (additive, ~1.4 s life, 64 live max). The display shows the
  band being *worked*, not just heard.
- **Colormap crossfade**: switching palettes morphs the whole display
  (2D, 3D, all views) over 0.4 s instead of snapping.
- **3D waterfall, phase 2**: slow ±11° orbital camera drift (~63 s
  period), per-vertex diffuse + specular lighting from central-
  difference normals, and a faint graticule on the low terrain.
- **Composite polish**: gentle vignette, and chromatic aberration
  applied to the bloom halo only — the scene underneath stays sharp.

## [7.20] — 2026-07-19

**The waterfall generation**: resolution, smoothness, and a GPU post
chain and a Discord snapshot command.

- **Discord /waterfall**: new slash command snapshots the panadapter and
  posts the PNG to the configured text channel (reuses the existing
  capture + multipart-upload path).
- **3D waterfall** (palette menu): the history ring rendered as a
  perspective heightfield — depth-tested ridges, distance fog, same
  zoom/pan window and colormap. Main panadapter only, not persisted.
- **Long-history waterfall**: the main ring grew 2048 → 16384 rows
  (~9 min at 30 rows/s, 256 MB) with a History ×2/×4/×8 compression
  picker; compressed rows peak-preserve in time so brief transmissions
  survive. The full-ring wipe is now a clear-only render pass (the old
  cold-buffer blit would have needed 512 MB).
- **Blue-noise dither** on the colormap lookup kills gradient banding on
  the dark schemes (Abyss/Glacier) for one `fract()` per pixel.

- **GPU eye candy: phosphor persistence, bloom, springy zoom.** The
  panadapter now renders geometry into an offscreen HDR scene (4× MSAA,
  memoryless resolve) and composites through a post chain:
  - *Phosphor persistence*: the live trace deposits into a decaying
    accumulation buffer (τ ≈ 0.45 s), leaving analog-scope trails that
    make QSB and keying visible as texture. Cleared on retune (trails
    are frequency-indexed). dt-scaled so 120 Hz isn't brighter than 60.
  - *Bloom*: luminance bright-pass at half res + Gaussian blur,
    composited additively — strong carriers glow instead of clipping.
  - *Springy zoom*: zoom animates through the model (log-space
    exponential approach, ~0.2 s), so the shader, scale labels, VFO
    marker, and click-tune math stay in lockstep every tick.
  Whole chain measured at 0.49 ms/frame live. Applies to all
  panadapter-family views; the audio mini-waterfall (split 0) skips
  persistence.
- **Waterfall smoothness + resolution overhaul** (needs eyes-on-hardware
  validation for feel):
  - *Sub-row scroll interpolation*: the scroll position is now continuous
    in time (fractional `writeRow`, advanced by the EMA'd row period each
    frame), so the waterfall glides at display rate instead of stepping
    once per FFT row. Costs one row (~33 ms) of display latency.
  - *ProMotion*: the panadapter display link follows the screen's
    refresh rate (120 Hz on ProMotion) instead of a hardcoded 60; the
    sub-RX/audio/bandscope views keep their 30 fps caps (`fpsCap`).
  - *8192-point FFT* (was 2048): 46.9 Hz/bin at 384 kHz — zoomed-in
    signals stop smearing. History texture grows 8 → 32 MB per renderer.
  - *50 % FFT overlap* (adaptive hop, up to 87.5 % at narrow spans):
    doubles temporal coverage so CW dits/FT8 starts can't fall between
    FFTs, and holds ~30 rows/s at every sample rate. New DSP test pins
    tone placement, row rate, and the adaptive hop.
  - *Shader x-filtering*: minified spans peak-preserve across each
    pixel's footprint (narrow carriers stay solid lines — slight noise-
    floor brightening is expected, ~3 dB order-statistics bias); zoomed
    spans use Catmull-Rom instead of bilinear mush. 4× MSAA smooths the
    spectrum trace/peak lines (near-free on Apple-silicon TBDR).
- **About window artwork + contact info**: Help ▸ About now shows the
  HermitSDR hermit-crab artwork (`HermitSDR/Branding/HermitSDR-About-Art.png`,
  replacing the SVG wordmark), a live environment line (macOS version,
  architecture, radio connection state), and the author's contact email
  as a mailto link next to the copyright. Fixes a latent packaging bug:
  the old SVG lived in a top-level `Resources/` folder that was never
  part of the target, so clean builds silently fell back to the text
  wordmark — the artwork now lives inside the synchronized source group
  and is genuinely bundled.
- IQ recording extension renamed **`.sqiq` → `.hiq`** (the "sq" was
  SquareDeck-derived), finishing the 7.10 rename. No read-compat shim —
  no `.sqiq` recordings exist; the format itself (28-byte header + raw
  float pairs) is unchanged. Also removed a leftover
  `SquareDeck.xcodeproj` husk from the repo root.

## [7.10] — 2026-07-19

**The project is now HermitSDR** (formerly SquareDeck).

- Renamed everywhere that is alive: app/product/target/scheme, source
  tree (`HermitSDR/`), bundle id (**com.hermitsdr.app**), bridging
  header, entitlements, `HermitSDRDSP` package targets, UI strings,
  external-facing names (PSKReporter/ADIF program id, Discord
  user-agent, rigctl greeting), docs, tools. Historical changelog
  entries and git history keep the old name. GitHub repo renamed to
  `dzcassell/HermitSDR` (old URLs redirect).
- **One-time migration** (`App/LegacyMigration.swift`, runs before any
  settings read): copies the com.squaredeck.app defaults domain into
  the new one, moves `Application Support/SquareDeck` →
  `…/HermitSDR`, and `Documents/SquareDeck Recordings` →
  `Documents/HermitSDR Recordings`. No-op once migrated.
- The TCC permissions cannot follow a bundle id: macOS re-prompts once
  each for **Local Network** (on first connect), **Microphone** (on TX
  arm), and **Input Monitoring** (on tuning-device enable).

## [7.00] — 2026-07-19

**Tuning devices: user-remappable controls with per-control tune steps.**
(Version note: 6.9x had no room left for a feature bump — this is the
scheme's Y-digit rolling over, not a milestone claim.)

- Every control in the Tuning Device window is now an editable row:
  action picker (any of the twelve radio actions, or Unassigned) plus,
  for tune actions, a **per-control step** — "UI tune step" (follows
  the control-bar picker, the old behavior) or a fixed 1 Hz…1 MHz
  choice. Dial at a locked 10 Hz with keys jumping 5 kHz is now a
  30-second setup.
- **Learn**: arm it, press anything on the device, and the control
  appears as a new row ready to assign — this is how the D100H's four
  edit keys (Copy/Paste/Undo/Redo, keyboard-page combos we deliberately
  didn't pre-map) become usable, and how a future device's surprises
  get mapped without code changes. While armed, the captured press
  never fires an action. Rows are removable; **Reset to defaults**
  restores the template's factory mapping.
- Mappings persist per template as JSON (`tuningDevMappings`), seeded
  from the template's factory bindings; the template itself stays
  read-only code.
- Architecture: `TuningDeviceManager` no longer resolves actions — it
  reports raw (usage page, usage) presses and RadioState owns the
  mapping, so remap/Learn edits never drop and re-seize the device
  mid-session.

## [6.91] — 2026-07-19

**FIXED: the D100H template never matched the real hardware.** The knob
advertises itself over Bluetooth as **"Ulanzi Dial"** (observed live at
first pairing), not anything containing "D100H", so the product-name
match — and therefore the whole integration — sat at "waiting for
device" forever. The template now matches "ulanzi dial" too.

## [6.90] — 2026-07-19

**Tuning Devices integration: hardware knob controllers drive the VFO,
starting with the Ulanzi D100H.**

- New `Integration/TuningDevices/`: predefined device **templates**
  (match a HID product name → map its controls to radio actions) behind
  a Tuning Device window (Integrations menu). Off by default; nothing
  changes while disabled.
- **Ulanzi D100H** template (Bluetooth 5.0 dial + 7-key pad, factory
  "offline mode" mapping — no Ulanzi Studio needed): dial = tune
  up/down one tune step, dial press = cycle tune step (10…500 → Auto),
  prev/next-track keys = band step down/up, play/pause = RX mute. The
  four edit keys (Copy/Paste/Undo/Redo) are left unmapped for now.
- `TuningDeviceManager` (IOHIDManager, main run loop): enumerates
  consumer-control/keyboard HID devices, claims only template-matched
  ones, and opens them **exclusively** (seize) by default so the D100H
  dial's factory Volume± usages tune the radio without also sliding the
  system volume — with automatic fallback to shared capture (status
  says which). First enable prompts for the macOS **Input Monitoring**
  permission; the window's checklist covers the grant-then-relaunch
  dance.
- Settings window shows live status (waiting/connected/permission
  coaching), the template's control map, a **Live input** monitor
  printing every raw HID press (bring-up aid for unrecognized devices),
  and the product names of all knob-candidate HID devices present.
- Persisted: `tuningDevOn` / `tuningDevTemplate` / `tuningDevExclusive`
  (enable restored last, Discord-style, so the manager starts with
  restored settings).
- Knob actions reuse the existing tuning vocabulary (`tuneBy` at
  `effectiveTuneStep`, `stepBand`, mode cycle, volume/mute, A⇄B) — a
  detent behaves exactly like the equivalent scroll/arrow gesture, and
  the tune-step picker in the control bar reflects dial-press cycling
  live.

*Not yet hardware-validated: written against the D100H's documented
factory HID mapping (consumer-page Volume±/Mute/media keys); the Live
input panel is the bring-up tool if the real device reports different
usages.*

## [6.81] — 2026-07-18

**FIXED: PTT with Source = Audio file made zero RF (field-found on the
ANAN → Mercury IIIS amp chain).** The mic contract is "blocks always
flow while armed" — silence included — and AM's carrier depends on it
(I = 0.45·(1+x) needs x = 0 blocks to exist; a starved TX ring streams
zero IQ, so the amp's relay clicked on PTT but never saw drive). The
file player only delivered while the transport was rolling, so keyed-
with-stopped-transport starved the ring. Now its 10 ms feeder runs for
the whole armed window (`startFeeding`/`stopFeeding` on the engine's
arm lifecycle) and ticks silence blocks whenever the transport is
stopped, paused, at EOF, or has no file loaded — PTT in AM now makes
the same carrier the mic source would, and play/pause merely swaps
program audio in and out of the running stream. Natural EOF stops the
transport, not the feeder.

## [6.80] — 2026-07-18

**RX EQ grows up: dedicated button, 7 bands, profiles.**

- The receive EQ moves out of the DSP popover into its own **RX EQ**
  button on the control bar (label glows orange while active), and
  goes from two shelves to a **7-band graphic EQ** — RBJ peaking
  sections at 100/200/400/800/1600/3200/5000 Hz, ±12 dB, one-octave
  bandwidth. Peaking on the end bands too (a shelf only reaches half
  its gain at the labeled corner — the sliders should mean what they
  say). Vertical faders with 0.5 dB detents, double-click to zero,
  same fader control the TX user EQ uses.
- **Built-in profiles**: Flat, DX / Contest, Rag-Chew Warmth,
  Broadcast Hi-Fi, Presence, Hiss Tamer, AM Music. Picking one
  switches the EQ on.
- **Custom profiles**: Save as… snapshots the current curve under
  your name (persisted, deletable from the Profiles menu). The footer
  shows which profile the current curve matches, or "Custom curve".
- The old bass/treble settings migrate into an equivalent 7-band
  curve on first launch; `AudioEQ` tolerates short/stale persisted
  arrays (missing bands stay flat, gains clamp). Band response,
  profile sanity, flat-passthrough, and clamping pinned by
  `testAudioEQBandSense`.

## [6.70] — 2026-07-18

**RX antenna selector on the main control bar.** The ANT jack picker
(ANT1/2/3, EXT1, XVTR, BYPS) now also lives in the control bar's DSP
row next to the ATT/LNA controls, as a compact menu showing the active
jack — no more digging into the gear popover to switch antennas. Same
per-band memory and P2-only gating as before (`rxAntennaSelectable`);
the gear popover keeps the full section with the filter-bypass and 6 m
preamp toggles.

## [6.60] — 2026-07-18

**Performance pass (#37): the traced hot-path backlog, implemented.**
All behavior pinned by the existing test suites (162/162 green, bit-
identical limiter minima, FIR outputs, multiband flat-sum).

*Structural.* RXChain now fires its callbacks (decoder fleet, audio
ring, meters, Discord fan-out) AFTER releasing the chain lock — the
decoder fan-out alone could hold it for hundreds of µs, every
main-thread setter blocked behind it, and a callback touching a chain
setter was a standing NSLock deadlock trap. And the high-rate readouts
(S-meter 10 Hz, the 11-property TX meter set at 30 Hz, the hover
cursor at pointer-move rate) moved off the monolithic RadioState into
a dedicated `MeterState` object observed only by the leaf views —
hovering the panadapter no longer re-evaluates every window in the
app at pointer rate.

*Allocation churn.* UDP receive hands parsers a zero-copy view into a
reused buffer (was ~6.5 k Data allocations/s at the P2 1536 k rate;
borrow contract documented, all handlers parse synchronously). P2 IQ
unpack subscript-fills; the 800 pkt/s TX IQ packet reuses one scratch
buffer and sends zero-copy (new `UnsafeRawBufferPointer` send
variant), P1 EP2 likewise skips its per-packet Data copy.
TXUpsampler (the hottest FIR site, ×2 channels at 800/s while keyed),
TXChain's `firWithTail`, and the multiband compressor all run on
persistent scratch instead of per-block concat/allocate; the TX ring
drains via a head cursor instead of memmoving the remainder every
pull; the LookaheadLimiter's O(window) sliding-minimum scan (121
compares/sample at 48 k) became a monotonic deque — amortized O(1),
bit-identical output.

*Decoders/UI/misc.* WEFAX renders new lines incrementally instead of
rebuilding the whole RGBA chart every 8 lines (~430 MB of cumulative
conversion per chart, gone). AutoNotch predicts/updates via vDSP over
a doubled history buffer (~3 M modulo ops/s removed). The waterfall
wipe is one full-texture blit instead of 2048 per NCO retune; the
sub-RX window runs its display link at 30 fps. Data sockets set DSCP
EF (0xB8) like pihpsdr — QoS switches prioritize the IQ/TX stream.
Discord voice reuses its PCM buffer and drains a bounded second frame
per tick when backlogged, so clock skew no longer ratchets latency to
the 1 s FIFO cap. PSKReporter resolves DNS and opens its socket once
per upload cycle instead of per 50-spot chunk.

Deferred (still on #37): SSTV/WEFAX `meanFreq` prefix sums, the
offscreen-capture rework that would restore `framebufferOnly`, CESSB
filterPass scratch (default-off path).

## [6.51] — 2026-07-18

**#36 cleared: the twelve minor defects deferred from the 6.50 sweep.**

*Protocol/streaming.* The P2 wideband assembler is now linear (seq 0
starts a frame, any gap drops the partial) — the old dict-by-raw-seq
design collided across frames after a dropped packet and emitted a
spliced half-and-half bandscope frame, and its hole-recovery branch was
unreachable. Discovery unicast probes finally resolve hostnames
(`hl2.local` was silently never probed — `UDPSocket.send` is
inet_pton-only; successes cache, failures retry after 60 s so a dead
name can't stall the 3 s burst), and an unparseable host records EINVAL
instead of leaving a stale errno to poison the Local-Network-denied
classifier. Both stacks now zero-fill a short `onTXIQ` return instead
of indexing out of range mid-over ("starved = silence" is now true).

*TX/audio.* Re-keying while the roger-beep tail is still draining now
fades the tail's next 5 ms into the new over instead of hard-stepping
the transmitted IQ to zero (a key click) — gated on a tail deadline so
a long-dead over's leftover ring still never transmits. The beep runs
on COPIES of the shared bandpass/Hilbert FIR tails, so ~10 ms of beep
no longer convolves into the next over's first mic block. TXFilePlayer
drains the rate converter's internal tail at EOF/loop wrap (the reset
used to drop it — an audible tick on every seamless loop, a clipped
ending on natural EOF).

*Decoders/UI/app.* WEFAX finally has an exit from `imaging` besides a
stop tone or the 1200-line cap: 10 s of solidly out-of-band signal
aborts — salvaging a real partial chart (>30 lines) or failing
`noSignal` for a noise-only run. RTTY's AFC floor creeps only while no
tone rides above the gate, so slow drift-tracking survives long
transmissions (same failure family as 6.50's ALE floor fix). SUB
toggle now clears the IQ history ring and bumps `historyEpoch` (the
stop/start paused the ring's sample clock against wall time, skewing
bookmark ages ~0.5 s per toggle) and drops any time shift back to live
— ending the historical-main-plus-live-sub incoherence. Click-tune
clamps the carrier inside the sampled span (LSB clicks near the pinned
display edge could demodulate an alias with the marker off-screen).
Waterfall captures queue instead of overwriting each other, and the
shared capture texture can't be re-blitted while a readback is still
encoding the PNG (torn image). Discord op 9 honors the resumable flag
— a resumable invalid session resumes instead of discarding the
session and replayed events.

## [6.50] — 2026-07-18

**Full-codebase bug sweep — 7-subsystem audit, ~20 fixes + a perf pass.**
A parallel deep review of every subsystem (protocol, RX DSP, decoders,
TX/audio, app state, UI/rendering, integrations) confirmed the
documented invariants all hold (CAT PTT cannot key without ARM; P2 byte
maps match the spec docs; TXChain/RXChain lock discipline is clean) and
surfaced the defects fixed here.

*ALE (the headline fixes).* The noise-floor estimator fed **every**
symbol's winning-tone power into its EMA — under a continuous 8-FSK
transmission the floor converged toward the signal and the 6× "strong"
test started failing ~1.5 s in, killing decode for the rest of the
transmission (and, floor still elevated, gating out the start of the
next one). It now learns from non-signal symbols only. And ALE finally
reports through the decoder-session layer as 6.20 documented: sessions
in the Decoder Activity window, per-word time-machine bookmarks, proper
acquiring/decoding transitions — plus a real enable toggle
(`aleMonitorEnabled`, persisted, off by default like every other
decoder; tapping a network channel turns it on) so the decoder no
longer burns DSP cycles in every mode with no window open.

*State/persistence.* Recalling a cross-band bookmark (or an ALE
channel) baked the destination's mode/filter/LNA/ATT into the band
being **left** — the exact didSet-vs-stale-VFO clobber `restoringBand`
was invented for, now gated at both call sites. `dbFloor` restored
before `dbCeil` and got clamped against the default ceiling, silently
drifting saved waterfall levels 20 dB darker across launches — restore
order swapped. `disconnect()` now clears the leftover stats/S-meter/
C-QUAM-lamp state and re-arms decoder enables so a half-received SSTV
session can't sit "Receiving" forever. FT8 spot clicks subtract RIT
(the spot's RF was computed RIT-shifted). Replay rejects `.sqiq` rates
the UI can't describe (foreign 24 kHz files tuned at 8× off) and
corrupt headers with non-finite center frequencies.

*TX.* The AM +peak control could arm ratios the 0.45 carrier can't
carry — past ~129% positive peaks flat-topped at the Int16/Int24 wire
conversion, i.e. clip splatter applied AFTER every band-limiting stage.
`setAMPositivePeak` hard-caps at 1.28 and the slider tops out at the
classic Optimod 125%; the pinned test now asserts the wire envelope
stays inside full scale even for a requested 150%. Roger beep: the
next mic block after unkey passed the `keyEnv > 0` gate and appended
~10 ms of live mic scrap BEHIND the beep — envelope now zeroed on the
beep path. WavRecorder headers count only frames that reached disk, so
a disk-full salvage no longer claims audio that isn't there.

*Protocol.* Both stream watchdogs stamped wall-clock `Date()` — an NTP
step or sleep/wake adjustment could fake >1.5 s of "silence" on a
healthy stream, restarting it and force-unkeying a keyed TX; both
stacks now use monotonic uptime. P2 `phaseWord` clamps below 2³²
instead of trapping (a ≥122.88 MHz frequency would have killed the
process mid-stream).

*RX DSP.* NoiseReducer: a bin seeded at exactly 0 (digital-silence
replay leader) could never leave 0 and permanently disabled NR for
that bin — additive epsilon on the creep. C-QUAM: retune now re-arms
the carrier-track warm-up seed (stale weak-station track over-scaled a
strong station ~100× for the first second). WEFAX: the tone-end anchor
captured `pos - blockCount` AFTER the counter reset, landing 0.1 s
late — captured before.

*Integrations.* Discord gateway + voice now track heartbeat ACKs — a
missed ACK reconnects (gateway) or stops with a clear message (voice)
instead of showing "connected"/"streaming" forever on a dead session.
Non-recoverable close codes (4004/4013/4014) stop reconnecting instead
of re-identifying into a rate limit. Voice IP discovery retransmits
(one lost UDP datagram used to hang the join silently) and a re-sent
SESSION DESCRIPTION no longer resets the AES-GCM nonce counter under
an unchanged key. The "going offline" message actually posts now (it
always lost the race with gateway teardown). PSKReporter re-queues
spots on transient send failures (a DNS blip used to silently drop up
to 5 minutes of them) and no longer resets its upload timer on every
callsign/grid keystroke. rigctl surfaces port-in-use to the UI
(NWListener reports it async — CAT used to look healthy while another
rigctld owned 4532). Sub-RX window: clicks within ±8 px of center were
swallowed by a phantom VFO-marker grab (nil drag handler) — exactly
where the tuned signal lives. The stale disabled "PTT — coming in
phase 2" button is gone.

*Performance.* `persist()` (~100 UserDefaults keys + change
notifications) fired on every scroll tick — now debounced 0.3 s with a
guaranteed quit flush; band memory keeps an in-memory cache instead of
bridging the whole dictionary per tick. Filter rebuilds use a
tabulated decimation-droop curve (was ~500k scalar trig ops on the
main thread per bandwidth-slider quantum). NoiseReducer hoists its six
per-call scratch arrays; FT8 slot capture pre-reserves its buffer;
Discord status polling skips the 5 s main-actor round-trip when
notifications are off.

## [6.40] — 2026-07-18

**ALE "easy button" — seeded networks + noise gate (#35).** The ALE
Monitor window now leads with a one-click network/channel picker: the
**HFLINK HFN** amateur 2G-ALE net (active 24/7 since 2001) with all nine
band channels (80 m → 10 m, USB) — tap a band and it tunes the dial to
USB on that channel, ready to monitor (the active channel highlights).
And a false-positive fix: because the perfect Golay decoder "succeeds"
even on noise, the decoder now only emits words whose three characters
are valid ALE address symbols (A–Z, 0–9, space, @, ?), so band noise no
longer spews `[DATA] …` garbage. Frequencies verified against
hflink.com.

## [6.30] — 2026-07-18

**ALE — real 2G reception chain (#35).** Rebuilt the decoder from the
simplified 6.20 framing to the actual MIL-STD-188-141A waveform, pinned
against the standard and the LinuxALE reference: the **Gray tone mapping**
(tribit→tone `[0,1,3,2,7,6,4,5]`), **even/odd bit-interleave** into two
Golay(24,12) codewords, **triple-redundancy majority voting** (each 49-bit
word sent 3×; vote bit *i* against *i*+49 and *i*+98), and **FEC-success
self-synchronization** (no preamble — it slides the symbol phase and locks
where Golay decodes cleanly). The extended `ALEProtocolTests` fixture
proves it end-to-end: junk lead-in → self-sync → both words recovered,
plus majority-vote correction of injected bit errors. Remaining for
genuine off-air decode (issue #35): matching ALE's exact Golay systematic
convention + the second-word bit inversion, then an on-air ear test.

## [6.20] — 2026-07-18

**ALE decoder — working 8-FSK pipeline + monitor window (#35).** Builds
on the 6.10 FEC foundation into an end-to-end decoder: `DSP/ALE/
ALEDecoder.swift` adds the **8-FSK modem** (8 tones 750–2500 Hz, 125
baud, continuous-phase modulate + Goertzel tone-bank demod) and a
**streaming word decoder** (symbol squelch → tribits → 48-bit FEC words →
Golay decode → 24-bit ALE words → TO/FROM/TIS/CMD text). A
**synthesize→decode fixture** proves it end-to-end (words → 8-FSK audio →
decoder recovers `[TO] WU1`, `[FROM] K1A`). Wired into the demod-audio
tap like the other decoders, reporting through the decoder-session
system, with a new **ALE Monitor window** (Window menu). Milestone-1
scope: decodes clean, symbol-aligned 8-FSK; robust real-signal lock
(preamble/dotting sync, 49-bit interleave, redundant-word majority
voting) and off-air validation remain on #35.

## [6.10] — 2026-07-18

**ALE decode core — milestone 1 foundation (#35).** Groundwork for an
Automatic Link Establishment (MIL-STD-188-141A "2G ALE") monitor — no
user surface yet. `DSP/ALE/ALEProtocol.swift` lands the protocol/FEC
base: the **Golay(24,12)** codec (built on the perfect cyclic [23,12,7]
Golay, generator 0xC75, with an exact syndrome→coset-leader table so it
corrects any ≤3-bit error unambiguously), the eight ALE **word types**,
and the 24-bit **word model** (3-bit preamble + three 7-bit chars) with
FEC-protected pack/unpack. `ALEProtocolTests` pins clean encode/decode
over all 4096 data words, full ≤3-error correction, and word round-trips
through FEC-with-errors. Next on #35: the 8-FSK demodulator, deinterleave
+ majority vote, and reporting through the decoder-session system.

## [6.00] — 2026-07-18

**Waterfall image sender.** A new camera button in the control bar
captures the live panadapter (spectrum + waterfall) to a PNG and sends
it two ways: **Save / Share** (writes to the Recordings folder and opens
the macOS share sheet — AirDrop, Messages, Mail, …) and **Post to
Discord** (uploads the image to the configured text channel as a message
attachment, captioned with the current frequency/mode, over the
integration hardened in 5.80). The capture reuses the render: the just-
drawn Metal drawable is blitted to an owned texture and read back to PNG
off the render path, so it matches exactly what's on screen. **Speed
presets** (WSJT-X, KiwiSDR slow/medium/fast, Thetis, Fast) set the
waterfall scroll rate to emulate how each SDR's waterfall looks before
you capture.

## [5.90] — 2026-07-18

**Status-bar CPU indicator + seq-error hover.** A **CPU %** readout now
sits beside the GPU indicator, showing SquareDeck's own usage across all
its threads as a share of one core (can exceed 100% multicore — the same
basis Activity Monitor uses; `CPUMonitor` reads mach thread scheduling
info, polled with the 1 Hz GPU timer). And the **sequence-errors** count
now has a hover explanation: what a seq error is (a dropped/out-of-order
UDP packet = a gap in the IQ stream), the usual causes (Wi-Fi, congested
LAN, sample rate too high for the link), and the fixes.

## [5.80] — 2026-07-18

**Discord integration diagnostics + coaching.** The integration used to
fail silently — a bad token or a bot that couldn't join just looped with
no explanation. Now every connection step and failure surfaces in a
**Connection diagnostics** log in the Discord window, with plain-language
coaching:

- **Gateway close codes** are read and explained — e.g. 4004 → "bad token,
  re-copy from Developer Portal → Bot → Reset Token"; 4013/4014 (intents);
  4008 (rate limited). A drop before the bot ever authenticates falls back
  to the same bad-token / firewall coaching even when the raw code is lost.
- **Voice join** now logs each step (join requested → voice state → voice
  server → media connecting → streaming) and, if Discord sends no voice
  server within 6 s, prints the checklist: bot is in the server, correct
  Server/Voice-channel IDs, it's a voice channel, and the bot has Connect.
- **Voice close codes** (4004/4006/4011/4014/4015/4016) and **REST errors**
  (401 token, 403 permissions/scopes, 404 wrong ID, 429 rate limit) are
  explained instead of only hitting the log.
- **Pre-flight** validates the token/ID fields (snowflake shape) before a
  join and flags a pasted name or invite link.
- A **Setup checklist** disclosure in the window, plus Copy/Clear for the
  log. Pure helpers (`DiscordDiag`) are unit-tested; no change to the
  SDR/audio path.

## [5.70] — 2026-07-18

**Customizable keyboard map + richer bookmarks.**

- **Keyboard shortcuts** (new ⌨ button in the control bar): map keys to
  actions — PTT (push-to-talk, hold), TUNE, mute RX, cycle NR, volume
  ±, mode ±, band ±, VFO A/B swap, zoom ±, bookmark current, toggle
  sub-RX, record. An app-wide key monitor (`App/KeyMap.swift`) fires
  bindings regardless of focus but is suppressed while you're typing in
  a field; PTT uses key-up tracking for true hold-to-talk and, like CAT
  PTT, only transmits when armed. The mapping table supports
  click-to-record rebinding, conflict resolution (a key bound to a new
  action is cleared from its old one), clear, and reset-to-defaults;
  bindings persist as `keyMap`. Defaults: Space=PTT, Esc=mute, N=cycle
  NR, V=VFO swap, =/− zoom, B=bookmark. The panadapter's hardcoded `N`
  moved into the map (arrows still tune the focused panadapter).
- **Bookmarks now store the full station setup** — a bookmark captures
  filter width, IF shift, LNA gain and attenuator alongside frequency +
  mode, and restores them all on recall (mode first, then the saved
  filter so per-mode memory doesn't override it). New fields are
  optional, so pre-5.70 saved bookmarks still load. The popover shows
  the filter width and gain in each row.

## [5.60] — 2026-07-18

**TX bandwidth footprint on the panadapter.** The transmit bandwidth is
set by the selected TX **profile** (its audio passband), independent of
the main-window RX filter width — and it's now drawn so you can see it.
An orange **TX** band (fill + edge lines + label) is always shown on the
panadapter at the profile's occupied bandwidth around the TX carrier
(the dial — RIT slides the RX passband off it, the TX footprint stays
put), mapped to RF per mode: USB above the carrier, LSB mirrored below,
AM/SAM double-sideband, CW nothing (carrier only). Styled apart from the
yellow RX passband so both read at once. The TX Controls Profile row
also gains a live readout — e.g. `100–4000 Hz · 3.9 kHz occupied (LSB)`
— resolving custom profiles to their base voicing. Display-only, no
change to the TX path (`RadioState.txProfilePassband` /
`txFootprintOffsets`).

## [5.50] — 2026-07-18

**Selectable TX antenna on Protocol 2 (ANAN) — live-validated.** The P2
TX path previously force-pinned the PA output to ANT1 while keyed (a
deliberate 3.20 safety default when no picker existed). It now routes to
a **user-selected ANT1/2/3**: new `TXAntenna` type + `supportsTXAntenna`
capability, the keyed Alex0 relay word sets bits 24/25/26 from the
selection (the RX antenna routing is still never allowed to steer the PA
— RF can only ever follow the dedicated TX pick), and a **TX ANT
segmented picker** in the TX Controls window (P2 only, disabled while
keyed/tuning since a hot relay swap under power arcs the Alex contacts).
The selection is a single global setting (not per-band) so a band hop
can never silently move the PA, and it persists as `txAntenna`.

Validated live on the ANAN-7000DLE MK2 (2026-07-18): keyed into a dummy
load on ANT2 through a Bird wattmeter, **flat SWR 1.0 across 3–34 W**,
power-cal `fwdPowerCalK.p2 = 0.28` reconfirmed against the Bird and PA
drain current (~43–48% efficiency, physically consistent), and a 2-tone
test at 80% drive with no flat-topping. The HL2 (single RF port) reports
`supportsTXAntenna = false` and the picker is hidden.

## [5.40] — 2026-07-17

**Eight new waterfall palettes.** The palette menu grows from 5 to 13:
**Plasma** (matplotlib's midnight → violet → magenta → orange →
yellow), **Abyss** (black-blue → indigo → teal → aqua → foam),
**Sunset** (indigo → plum → crimson → orange → gold), **Aurora**
(deep green → emerald → ice cyan → violet-white), **Synthwave**
(indigo → electric purple → hot pink → cyan glow), **Amber CRT**
(the Phosphor idea in vintage-terminal amber), **Glacier** (black →
navy → steel → ice → white) and **Copper** (oxide brown → copper →
rose gold → warm white). All keep a dark floor so the noise level
recedes and saturate near the ceiling so strong signals pop; the
existing five schemes are untouched, and the choice persists as
before (`wfColor`).

## [5.30] — 2026-07-17

**C-QUAM AM stereo in the receiver (#32, milestone 2).** The 5.20
decoder core is now live behind the SAM PLL: in SAM mode the chain
feeds the PLL's carrier-locked I/Q pair — normalized by a slow
carrier-amplitude track so the decoder's envelope math (A ≈ 1+L+R)
holds at any signal level — through `CQUAMStereoDecoder` on every
block, and the DSP popover grows an **AM stereo** row (SAM only): a
STEREO lamp driven by the 25 Hz pilot detector plus a **Mono / L / R**
pick (persisted, `cquamPick`). The audio path is still single-channel,
so milestone 2 is a channel pick, not a blend — Mono is the classic
coherent sum, bit-identical to 5.20's SAM. Wrinkles found and pinned
by the new `CQUAMChainTests` (C-QUAM at RF through the production
mixer → decimators → PLL → decoder chain):

- The SAM loop (ωn = 250 rad/s) **tracks part of the 25 Hz pilot's
  phase wobble** before the decoder sees it, so the lamp threshold is
  scaled by the loop's phase-error transfer at 25 Hz (analytic 0.28,
  measured ~0.6 through the chain — comfortably conservative).
- During PLL acquisition the pilot correlator reads unlocked-phase
  garbage ~10× the real pilot decaying over ~1 s — a bare threshold
  would flash STEREO on every mono station. The lamp requires two
  consecutive ~100 ms reports within ±30% (a real pilot is steady, a
  transient never is); the mono-AM test asserts the lamp never lights,
  even during acquisition.
- The FFT channel filter emits **empty blocks during overlap-save
  warmup**; `vDSP_meanv` over zero samples wrote NaN into the carrier
  seed, and `NaN == 0` kept it from ever re-seeding (permanently dead
  audio in L/R pick). Guarded, and the seed is finite-checked.

Sub-RX stays on the plain sum; L/R pick is main-chain only. Milestone
3 (TX encoder — envelope-only limiting, stereo file-player path)
remains on #32.

## [5.20] — 2026-07-17

**C-QUAM AM stereo decoder core (#32, milestone 1).** Groundwork release
— no user-facing surface yet: `DSP/CQUAM.swift` implements the Motorola
C-QUAM decode math on carrier-locked complex baseband (S = |z|−1,
D′ = |z|·Q/I with a clamp past 100% negative modulation, matrix to L/R)
with a quadrature 25 Hz pilot detector. Pilot removal is **coherent
subtraction** of the tracked estimate, not a filter — a notch deep
enough to kill 25 Hz carries phase lead across the whole program band
(measured: −30 dB Q2 still led +5.5° at 700 Hz, degrading channel
separation to 27 dB), while subtraction leaves the program untouched.
`CQUAMTests` proves the math against a spec-faithful encoder fixture:
envelope exactly 1+L+R (mono compatibility), >30 dB channel separation,
equal-split mono decode with no false pilot lamp, pilot cancelled from
the audio. Next milestones: RXChain integration behind the SAM PLL +
STEREO lamp, then the TX encoder.

## [5.10] — 2026-07-17

**AM broadcast air chain (#31) — NRSC conformance, platform AGC, 5-band,
adjustable positive peaks.** The Optimod-topology batch, all pinned by
`TXBroadcastTests` (dummy-load validation batched with #13):

- **NRSC AM Broadcast profile**: the true NRSC-1 truncated 75 µs
  pre-emphasis curve (`NRSCEmphasis`, bilinear prewarped at the 2.12 kHz
  zero, +10 dB truncation pinned against the analog formula) applied
  just ahead of the leveler so compression/limiting control the
  emphasized modulation; the profile's 10 kHz bandpass edge is the
  NRSC-2 lowpass. 50–10000 Hz, dense 5:1, +125% positive peaks.
- **RX AM de-emphasis** toggle (DSP popover, AM/SAM only, main + sub
  chains): the exact inverse at the 12 kHz audio rate — the 6.71 kHz
  analog pole sits above that Nyquist, so a grid-searched correction
  shelf (3.8 kHz, +2.8 dB, Q 0.7) flattens the 48 k-pre → 12 k-de
  monitor loop to ±0.16 dB through 5.5 kHz (test-pinned ±0.3 dB).
  Applied after the decoder tap — decoders keep raw detector audio.
- **Platform AGC** (`PlatformAGC`, TX Controls toggle): slow feedforward
  gain rider ahead of EQ/compression — ±10 dB toward −14 dBFS RMS,
  +1 dB/s release / −4 dB/s attack, and a 10 ms-envelope gate at
  −45 dBFS so pauses freeze the ride within ~50 ms instead of dragging
  the noise floor up (the slow envelope alone coasts above the gate for
  most of a second — caught by test).
- **5-band compression**: the multiband is now an N-band Linkwitz-Riley
  crossover tree with per-band allpass phase compensation (LR4's LP+HP
  sums to exactly that AP2) — Single/3-band/5-band picker; 5-band splits
  at 100/400/1600/6300 Hz with geometrically-spread time constants; the
  validated 3-band constants are untouched. Flat reconstruction pinned
  for both topologies.
- **AM +peak slider** (100–150%, asymmetric-AM profiles): the user
  ceiling now drives the limiter's positive headroom (the profile flag
  only arms the machinery); test-pinned that 140% yields a 1.40
  positive/negative modulation ratio and 100% never lets positives past
  the cap.
- Chain map: PLATFORM AGC and NRSC PRE-EMPH stages, band-count in the
  compressor row. Persisted: `txAGC`, `txMbBands`, `amPosPeak`,
  `amDeemph`.

## [5.00] — 2026-07-17

**Flexible TX program input (#33) — built-in file player + stereo-capable
source path.** First slice of the AM broadcast roadmap: repeatable lab
program material with no external audio routing.

- **Source picker** in TX Controls: Microphone (unchanged) or **Audio
  file** — `TXFilePlayer` plays any CoreAudio-readable file (WAV/AIFF/
  MP3/AAC/CAF/FLAC) into the same `TXChain` push path as the mic at
  real-time pace (480-frame / 10 ms blocks off a monotonic dispatch
  timer), so profiles, rack, meters, monitor and keying behave
  identically. Transport (play/pause/stop/seek slider), loop, file
  level, position readout; playback is armed-gated like the mic, and
  the file source skips mic capture entirely (no TCC prompt). BlackHole
  loopback remains the zero-code route for live system audio.
- **Stereo-capable source API**: `TXChain.feed(left:right:)` — folds to
  the exact mono average today (pinned bit-identical by
  `TXStereoFeedTests`), reserved to carry L/R deeper for C-QUAM (#32).
  The player delivers a true L/R pair (channels extracted by hand after
  a rate-only AVAudioConverter — never a channel-count conversion, the
  MicInput 3.62 lesson).
- TX Audio Chain map shows the FILE stage when the file source is
  selected. Persisted: `txSource`, `txFilePath`, `txFileLoop`,
  `txFileLevel`.

**Quit can no longer be silently cancelled (P2 busy-latch, third
round).** Found while verifying this release: with the connect sheet
front and its manual-host field editor active, AppKit cancels the ENTIRE
termination sequence before the app delegate is even consulted — Cmd-Q,
AppleScript quit and `kill -TERM` all silently no-oped (so the 4.81
clean-quit guarantee evaporated exactly when the app sat disconnected,
and a previously-connected P2 radio would re-latch; logout would have
been blocked the same way). SwiftUI installs its own NSApplication
subclass, so neither `NSPrincipalClass` nor `applicationShouldTerminate`
can intercept. Fix: `quitUnstoppably()` — end editing, attempt the
normal terminate (never returns when it succeeds), and when it comes
back cancelled, run the same synchronous cleanup the real path runs
(willTerminate observers: RUN=0 disconnect + settings flush) and exit.
Wired into all three entries: the SIGTERM/SIGINT handlers, a replaced
Quit menu command, and our own quit-AppleEvent handler (installed after
AppKit's at launch). Verified 3× SIGTERM + AppleScript + Cmd-Q under
the repro conditions.

## [4.90] — 2026-07-17

**Settings survive uninstall — Application Support config file.** Every
app setting (the whole `com.squaredeck.app` defaults domain: band
memories, TX profiles + rack, cal factors, Discord config, …) now
mirrors to a human-readable XML plist at
`~/Library/Application Support/SquareDeck/Settings.plist`
(`SettingsFileStore`, activated before `RadioState` restores).

- Fresh install / reinstall (empty defaults) → the file is imported
  wholesale at launch and everything comes back.
- Hand edits while the app is closed are honored: each export records
  `savedAt` inside the file, so a later filesystem modification date
  means an editor touched it and the file wins at next launch. (Edits
  while the app is running are clobbered by the next export.)
- Runtime behavior unchanged: UserDefaults stays the source of truth;
  exports ride `UserDefaults.didChangeNotification` on a 2 s debounce
  plus a synchronous flush at quit, so no persist() site changed.

## [4.81] — 2026-07-17

**ANAN busy-latch after app restart — actually fixed.** The 4.02 clean
quit only covered AppKit-mediated termination (Cmd-Q): a raw
`kill -TERM` (or Ctrl-C) kills the process with its default signal
disposition — no `willTerminateNotification`, no RUN=0 — leaving the P2
radio latched "in use" and un-connectable. Confirmed live today: the
scripted restarts between releases left the ANAN reporting busy
(status 0x03).

- SIGTERM/SIGINT now route through `NSApp.terminate` via
  DispatchSourceSignal handlers, so every termination path sends RUN=0.
- **Release button** in the connect sheet for busy P2 radios: sends a
  discovery probe + High-Priority RUN=0 from the discovery socket (the
  firmware only honors C&C from a source it has seen a probe from) and
  refreshes the list — recover in-app from ANY unclean death of a
  previous client (crash, force-kill, power loss), no Python required.

## [4.80] — 2026-07-17

Three-issue batch: Local Network permission detection (#26), the About
window (#28), and the optional Discord integration (#29).

**Local Network detection (#26)**: UDPSocket records failed-send errnos;
discovery classifies a fully-failed probe burst — no broadcast-capable
interfaces = *no network*; all failures EHOSTUNREACH/EPERM/EACCES with
interfaces up = the *macOS Local Network permission wall*; anything else
= plain send failure (firewall/VPN hint). Sticky diagnosis (change-only,
unified-log), auto-clearing the moment sends succeed or a radio answers
(discovery already retries every 3 s). The connect sheet shows a
prominent non-modal banner per case with a System Settings deep link and
a Learn More explainer.

**About window (#28)**: Help ▸ About SquareDeck… (and the app-menu item)
open a single-instance dark branded window — the checked-in SVG logo
(bundled copy; text fallback), version/build from bundle metadata,
description, GitHub/Docs/Issues links, a Licenses popover (RNNoise
BSD-3, ft8_lib MIT), and Copy System Information via the testable
`SupportInfo` formatter (privacy-safe: version, macOS, arch, connection
summary only).

**Discord integration (#29)** — optional, off by default, zero
third-party dependencies (URLSession WebSockets, CryptoKit AES-256-GCM,
AudioToolbox Opus):
- Gateway v10 client (hello/identify/heartbeat/resume, exponential-
  backoff reconnect) on its own queue — Discord outages can't touch the
  SDR path.
- Slash commands `/status /frequency /mode /signal /uptime /recording
  /decoders /help` registered on READY and answered from a main-actor
  state snapshot (`RadioStatusSnapshot`, S-meter in S-units, layout
  matching the issue's example).
- Optional channel notifications (connect/disconnect, tuning, recording,
  live decoder completions — never replays), rate-limited per category.
- **Voice streaming**: gateway op4 → voice gateway v4 → UDP IP
  discovery → `aead_aes256_gcm_rtpsize` → Opus (48 kHz, 20 ms frames,
  encoded by AVAudioConverter) at a paced 20 ms cadence with trailing
  silence frames. Encryption/RTP layout pinned by seal↔open and
  tamper-detection tests.
- **AudioFanout** (`RadioEngine.audioFanout`): the final speaker mix now
  broadcasts to registered sinks — local monitoring, recorder, and the
  Discord encoder run simultaneously off one stream; no virtual audio
  cable anywhere.
- Integrations ▸ Discord… settings window: token, guild/channel IDs,
  notifications toggle, voice join/leave, live status. Settings persist;
  token stays local and is never logged.
- 13 new tests: gateway payloads, status/command formatting, voice
  packet seal↔open + header-tamper auth failure, IP discovery framing,
  SupportInfo. Suite: 137 tests green.

## [4.70] — 2026-07-17

**FT4 promotion + docs single source of truth** (issues #19 and #23 —
the decoder series 4.10–4.70 is complete).

FT4 (#19) — the engine, spots, panel, PSKReporter, persistence, session
layer, and time-machine replay already handled FT4; this release closes
the real gaps:
- **ADIF fix**: FT4 was exported as `MODE=FT4`, which is invalid ADIF —
  FT4 is a SUBMODE of MFSK. Stations-heard exports now write
  `MODE=MFSK` + `SUBMODE=FT4` (`Integration/ADIF.swift`, shared with
  the test package and pinned by tests, incl. UTF-8 byte-count field
  lengths).
- Decode panel title reflects the active mode; log rows carry an FT4
  tag when the session log holds both modes.
- README/capability matrix now states the FT4 support level explicitly.

Docs source of truth (#23):
- **One authoritative version**: `MARKETING_VERSION` in project.pbxproj;
  `DocsConsistencyTests` fails `swift test` when the newest CHANGELOG
  heading or the README "Current version" line disagrees (both configs
  must match each other too).
- **Capability manifest**: `DSP/Capabilities.swift` — SSTV/WEFAX/RTTY
  mode lists derive from the live mode tables (cannot drift); radio/
  platform prose lives there as the single statement. The README
  "Capabilities" table is generated from it and validated by test (the
  failure prints the fresh block to paste).
- **Fixture-coverage gate**: every SSTV mode must be named in
  SSTVModeTests; the WEFAX/RTTY suites must iterate their full preset
  tables — adding a mode without a fixture fails the build.
- README refreshed to 4.70 reality (intro, decoder highlights,
  capability table, contributor doc under Versioning). `swift test` is
  the repo's CI gate; historical changelog entries untouched.

## [4.60] — 2026-07-17

**Decoder events × RF Time Machine** (issue #22, 7/8 of the decoder
series): jump back to, re-decode, and export the signals your decoders
just saw.

- **Bookmarks**: every session bookmark (SSTV image start, fax start
  tone, FT8/FT4 slot decodes, …) is mirrored into a time-machine event
  list (family-colored, capped 60) shown in the clock-button popover
  with age, mode, frequency, and outcome. Bookmarks carry the IQ ring's
  generation counter (`historyEpoch`, bumped on every clear/rebuild/
  free) — retune, rate change, diversity switch, or disconnect marks
  them *expired* rather than silently pointing at the wrong RF.
- **Jump + replay**: tapping an event retunes the VFO to the bookmarked
  frequency (same epoch ⇒ still inside the sampled span) and rewinds
  the time machine to 5 s before it — the enabled decoders then
  re-decode the replayed audio through the exact same production path
  as live reception, with whatever settings you've changed since (RTTY
  config, SSTV manual mode, WEFAX profile). Sessions decoded while
  shifted are stamped `isReplay` and badged REPLAY in the Decoder
  Activity window, so original and replayed results sit side by side in
  the history for comparison. Expired jumps produce a clear error.
- **FT8/FT4 replays now too**: the slot engine gets a historical clock
  offset that follows the (clamped) time shift, so replayed audio
  decodes into its true UTC slots (offset changes abort the in-flight
  capture; PSKReporter uploads are suppressed during replay — those
  slots were already reported when they happened).
- **Excerpt export** (arrow button per event): a bounded IQ excerpt —
  2 s before the event through its end, capped at 60 s / ~96 MB — as a
  standard replayable `.sqiq` plus a same-basename `.json` sidecar
  (`DecoderExcerptMetadata`: decoder, mode, event label/dates, outcome,
  tuned/center Hz, rate, window, truncation flag; ISO-8601, documented
  in code) for regression fixtures and bug reports.
- Tests (7): ring excerpt extraction (window addressing, head clamp,
  2 s freshness margin expiry, wraparound seam, post-clear), metadata
  JSON round-trip + legibility, replay-flag default. Suite: 117 green.

## [4.50] — 2026-07-17

**WEFAX profiles + image recovery** (issue #21, 6/8 of the decoder
series).

- `WEFAXProfile` (data-driven): IOC 576 at 120/90/60 LPM (1200 px,
  300 Hz start tone) and IOC 288 at 120 LPM (600 px, 675 Hz start
  tone) — line rate, width, and start/stop-tone detection windows all
  come from the profile (blocks classify flips to the NEAREST of
  start/stop within ±25%). Profile picker + INV polarity toggle in the
  fax window, both persisted; sessions carry the profile name (#16).
  Fixed en route: the phasing fold reads back 4 line-lengths — 4 s at
  60 LPM — which overran the old 2.7 s discriminator ring; it's now
  5.5 s.
- **Polarity**: rows are stored polarity-neutral; INV applies at
  emit/re-render time, so flipping it re-displays the current chart
  immediately.
- **Correction suite** (SSTV #18 pattern, one shared row renderer):
  the discriminator stream for the current/last chart is retained
  (20 min cap ≈ 58 MB) and re-renders with SLANT (±2000 ppm) / PHASE
  (±250 ms) sliders, live while dragging and usable mid-reception.
  **Crop** top/bottom sliders + **rotation** (90° steps) apply to the
  processed preview and export (`ImageOps`, pure and unit-tested).
  Original stays untouched and auto-saves as before.
- **Metadata**: saved PNGs (auto + processed) carry a tEXt Description —
  profile, frequency, ISO timestamp, and correction values (slant,
  phase, inverted, rotation).
- Tests (7): round-trip fixture per profile (all four), inverted
  polarity (live emit + independent re-render polarity), zero-correction
  re-render vs live pipeline, ±5000 ppm clock error (corrected straight,
  uncorrected visibly leaning, both directions), +125 ms phase shift,
  crop/rotate transform units. Suite: 110 tests green.

## [4.40] — 2026-07-17

**Configurable, more resilient RTTY** (issue #20, 5/8 of the decoder
series — taken ahead of #19/#21 since FT4 is already user-surfaced).

- `RTTYConfig`: baud presets 45.45/50/75/100, shift presets
  170/200/425/850 Hz, adjustable mark tone (space = mark + shift),
  normal/**reverse** polarity, AFC on/off. Classic amateur RTTY
  (45.45/170 at 2125/2295) remains the default; last-used settings
  persist (`rttyBaud/Shift/Mark/Rev/AFC`). Detector bandwidth now
  tracks the baud rate. (No stop-bit setting: the UART re-arms on the
  next start edge rather than timing the stop — documented in code.)
- **Bounded AFC**: a two-stage wide discriminator path estimates the
  tone pair's absolute offset (residual of instantaneous frequency vs
  ±shift/2 around the nominal center) and slews a correction hard-
  clamped to ±min(shift/2 − 20, 100) Hz — it cannot chase adjacent
  signals; Recenter zeroes it. (Bug found during bring-up: one filter
  pole left enough mixing image to swing the estimator across zero and
  cancel the correction — the second pole fixed convergence.)
- **Baudot/ITA2 UART extracted** into `BaudotUART` (framing + LTRS/FIGS,
  explicit `bitSamples` input) — tone detection, symbol timing, and the
  character state machine are now separate per the issue.
- RTTY window: baud/shift pickers, mark stepper, REV/AFC toggles,
  Recenter, plus live mark/space tone lamps, a Q (tone-separation)
  meter, the AFC offset/bound readout, and the session acquisition
  state chip. Session details/confidence report the active config (#16).
- Tests (12): every baud + shift preset, custom mark, both polarities
  (incl. wrong-polarity negative), AFC pull-in at +40 Hz with readout
  accuracy, +150 Hz out-of-range not chased and clamp respected, AFC-off
  applies no correction, noise (~10 dB SNR) and 0.5 Hz fading fixtures,
  FIGS/CR/LF behavior, Q-meter sanity. (Test-encoder gotcha for the
  suite: "\r\n" is ONE Swift Character — encode by unicode scalar.)
  Suite: 104 tests green.

## [4.30] — 2026-07-17

**SSTV slant correction + re-rendering from retained history** (issue
#18, 3/8 of the decoder series).

- The decoder now retains the full discriminator stream for the
  current/last image (seeded with the ring tail as pre-roll, capped
  ~320 s ≈ 15 MB — enough for PD290), surviving image completion. The
  frame renderer was split so live decode and re-render share one pixel
  pipeline (`renderFrameInto`) — the only difference is where line
  starts come from: live = per-line sync tracking, re-render =
  deterministic linear timing from the user's slant/phase.
- **SLANT slider** (±2000 ppm sample-clock correction) and **PHASE
  slider** (±100 ms line-start offset) in the SSTV window re-render
  live while dragging (coalesced background renders, usable
  mid-reception on the partial capture). **Auto** resets to the slant
  estimated from the live sync tracker's accumulated drift; **Original**
  flips back to the as-received image (corrections are never
  destructive); **Save corrected** exports a second PNG alongside the
  auto-saved original, logged to the decoder session as a diagnostic.
- Manual mode + sync-hunt start (4.20) already covers damaged-VIS
  joins; combined with re-render, a mis-phased manual join can now be
  fixed after the fact instead of waiting for a retransmission.
- Tests: zero-correction re-render reproduces the live pipeline
  bit-for-tolerance; a +3000 ppm transmitter fixture pins the
  auto-estimate (±20%), proves the matching slant renders straight
  while the uncorrected render visibly leans; a +20 ms phase fixture
  pins shift direction and magnitude. Suite: 92 tests green.

## [4.20] — 2026-07-17

**SSTV: data-driven modes, Robot/PD families, manual override**
(issue #17, 2/8 of the decoder series). The decoder's mode table is now
pure data (`Mode` + a `ColorPlan` enum) interpreted by one generalized
frame renderer — nothing assumes 320×256 GBR anymore.

- New modes (9): **Scottie DX**, **Robot 36/72** (320×240 YCrCb; Robot
  36's alternating R-Y/B-Y chroma is selected by the separator tone,
  1500/2300 Hz, and rendered as row pairs), and **PD50/90/120/160/180/
  240/290** (YCrCb 4:2:0, two image rows per transmitted frame, up to
  800×616). Existing Martin M1/M2 + Scottie S1/S2 unchanged.
- YCrCb→RGB via the BT.601 relations (R/B straight off the tone scale,
  G reconstructed from luma weights); chroma scans sample at full image
  width over the half-length segment, so subsampled modes need no
  separate interpolation pass.
- **Manual override** (SSTV window): mode picker (Auto/VIS or a fixed
  mode) + "Start now" hunts the next line sync and decodes mid-
  transmission without a VIS header; MANUAL badge + "(manual)" status
  make auto vs. manual unambiguous. Back to Auto aborts a pending hunt.
- Session layer (#16): selected mode, per-frame progress against the
  known frame count, sync-hit confidence, and typed `unsupportedMode`
  failures for clean-parity unknown VIS codes all flow through the
  shared reporter.
- Tests: a generic SSTV encoder synthesizes full transmissions straight
  from the same mode table — **round-trip fixtures for all 14 modes**
  (VIS recognition, dimensions, line count, color reconstruction,
  duration), a published-transmission-time table check, ±500 ppm
  sample-clock-offset cases (GBR + YCrCb), and a manual-start-without-
  VIS fixture. Suite: 89 tests green.

## [4.10] — 2026-07-17

**Shared decoder session layer** (issue #16, 1/8 of the decoder series):
every digital decoder (FT8/FT4, SSTV, WEFAX, CW, RTTY) now narrates a
uniform lifecycle through a `DecoderStatusReporter`
(`DSP/DecoderStatus.swift`) — sessions move
acquiring → synchronized → decoding and end completed / failed /
cancelled, with failures typed (no signal, sync failure, unsupported
mode, insufficient samples, cancelled), progress, SNR/confidence,
diagnostics, and wall-clock bookmarks as the replay hook for the future
RF-time-machine integration (#22).

- Per decoder: SSTV sessions are per-image (VIS parity noise stays in
  session as a diagnostic; a clean-parity unknown VIS — Robot/PD — is a
  typed `unsupportedMode` failure; confidence = sync-pulse hit rate).
  WEFAX sessions are per-chart (`finishNow` on <5 lines →
  `insufficientSamples`; confidence = in-band fraction). CW/RTTY are
  per-enable-span, falling back to *acquiring* after 10 s without copy
  (CW reports envelope SNR, RTTY mark/space separation as confidence).
  FT8/FT4 cycle waiting → capturing (slot-fill progress) → decoding,
  posting per-slot results as diagnostics + bookmarks.
- **Decoder Activity window** (ECG icon in the decoder row): live state /
  progress / signal quality / last diagnostic per running decoder, plus
  a capped history of completed and failed decodes stamped with the RF
  frequency they were tuned to.
- 14 new unit tests pin the reporter state machine (event coalescing,
  begin-replaces-active, no-session no-ops) and drive real decoders
  end-to-end with synthesized audio: SSTV VIS sync + unsupported-VIS
  failure, WEFAX insufficient/complete, CW/RTTY decode-then-complete
  vs. silent-cancel.
- Decoder behavior itself is unchanged — the existing round-trip
  regression suite passes untouched.

## [4.02] — 2026-07-17

Clean radio stop on app quit/SIGTERM (`willTerminateNotification` →
`disconnect()`, queue-sync so RUN=0 is on the wire before exit). Found
the hard way: killing the app mid-connection left the ANAN reporting
"in use" to discovery — the connect sheet correctly greys busy radios,
so the radio was un-selectable until an out-of-band probe + HP RUN=0
released it (`tools/`-style recipe; the P1 HL2 self-recovers on EP2
silence, so only P2 radios stick).

## [4.01] — 2026-07-17

**Whole-codebase bug sweep** — four parallel review passes (TX stack,
protocol stack, RX DSP, app state/UI), every finding verified against
the code before fixing. 17 fixes, no behavior changes outside the bugs
themselves; docs refreshed (README to 4.00 state, CLAUDE.md, issue #13).

RX correctness across TX (extends the 3.52 freeze):
- Noise blanker no longer trains on our own TX signal while keyed
  (it was the one adaptive stage missing from the freeze — real static
  crashes passed unblanked for ~0.5 s after unkey); reset at unkey.
- Squelch/overload gate decision idles while keyed (own signal forced
  the overload mute / pinned the squelch open into the first post-unkey
  window); accumulators cleared at unkey.
- Spectral NR keeps its (valid, pre-key) noise floor across unkey
  instead of reseeding from the first post-unkey frame — reseeding
  treated whatever station was present as noise and max-cut it for ~1 s.
- AGC reset now clears the hang-decay flag (stale flag picked the wrong
  release τ once after unkey). Sub-RX enabled mid-key now starts frozen.

TX interlocks:
- TUNE / 2 TONE can no longer hijack a live voice over (clicking TUNE
  mid-PTT silently replaced speech with a steady carrier, and toggling
  off dropped the whole over); exclusion is now model-level, not just
  button-disable.
- A mode change with MOX up (CAT `M CW` mid-over → continuous dead
  carrier at full drive) now drops MOX first.
- Disarming mid-over no longer unwires the modulator at +30 ms while
  MOX rides out a roger-beep tail (up to 1.5 s of keyed silence, beep
  cut); the unwire now waits out the same tail.
- Stale unkey-tail timers are generation-guarded — a quick unkey/re-key/
  unkey cycle could drop MOX mid-way through the second over's beep.

Protocol robustness:
- P2 bring-up continuations are generation-guarded: two stream restarts
  within ~200 ms could interleave two half-finished bring-up chains,
  landing a DUC-specific mid-RUN (the documented never-safe packet).
- P2 key-down orders the upsampler reset/credit prime BEFORE the keyed
  flag is visible to the mic handler (a mic datagram in the ~µs gap
  transmitted the previous over's filter state with stale credit).
- P2 wideband parser requires exact datagram length — one oversized or
  odd-length packet from the radio's IP crashed the app.
- P1 stop/disconnect while keyed now fires onTXForceUnkey like P2 (the
  keyed lamp and RX mute no longer latch against an unkeyed radio).
- UDPSocket fd teardown is queue-confined (data race with send/drain).

State/UI:
- Connecting to a different radio family no longer overwrites the
  current band's memory via the RF-gain clamp, and band-hopping while
  DISCONNECTED no longer grinds HL2 LNA memories through the previous
  radio's ANAN range.
- Rack sliders retune units in place (state carried across coefficient
  rebuilds) — dragging Leveler/Warmth while armed was resetting
  envelopes every tick, audible as pumping/clicks. Biquad gained a
  state accessor for this.
- Custom-profile EQ arrays are length-normalized on apply (index-crash
  surface); restored mic channel clamps to the present device's count;
  stale UNDERRUN warning clears on disarm; audio-output device picks
  reset the restart-retry budget (a depleted budget left RX audio
  permanently dead after repeated device-swap failures).
- Defensive length guards in IQHistoryRing.write / SpectrumAnalyzer.feed.

## [4.00] — 2026-07-17

**TX audio chain map + snap-in rack** (version rollover from 3.90 —
next feature increment, not a milestone claim). Still no keying this
session; ear checks added to the issue #13 dummy-load list.

- **TX Audio Chain window** (flowchart button in TX Controls, next to
  the meters gauge): a live mic-to-antenna map of every processing
  stage — green = fixed architecture, orange = enabled option, dim =
  bypassed — each with its current settings (profile edges, gate
  threshold, comp topology/ratio, FX, CESSB, Optimod asymmetry when
  active) and live gain-reduction readouts on the compressor/limiter
  rows while armed.
- **Snap-in rack** (managed inside the chain map, persisted as
  `txRack`): ordered character units inserted between the compressor
  and FX — **Tilt EQ** (±6 dB dark↔bright, center flat), **Warmth**
  (low shelf + gentle saturation), **Exciter** (mid-band harmonics →
  sparkle), **Leveler** (slow ±9 dB RMS ride toward −14 dBFS),
  **Density** (tanh loudness at bounded peak). Add / reorder / blend /
  remove; amount 0 is exact bypass. Saturating units are band-safe by
  architecture — the post-limiter bandpass cleans up — pinned by a
  fully-loaded-rack containment test (68 tests total).
- **Fixed: high-shelf EQ biquad** — a sign slip in the RBJ b2
  coefficient (present since the shelf EQ shipped in 2.10) made every
  profile with a high-shelf gain also cut lows it should have left
  alone (≈ −3 dB at 100 Hz for a +3 dB shelf) and overshoot its top
  gain. Found while pinning the new Tilt unit; now regression-tested.
  ESSB Wide / Broadcast / Hi-Fi AM / Top 40 / Optimod voicings all
  shift subtly (more correct lows) — worth an ear pass on the load.

## [3.90] — 2026-07-17

**"Optimod AM Broadcast" TX profile** — the big-city AM air-chain
sound, and the first profile that changes modulator behavior rather
than just voicing (still awaiting dummy-load validation, keying was
off-limits again this session):

- Voicing: NRSC-ish 50–9500 Hz, +6 dB bass shelf, +3 presence, +4 top
  shelf standing in for NRSC pre-emphasis, dense 5:1 leveling with
  +12 dB makeup so program material genuinely drives the peak limiter
  (that "always loud" density is the point — pair with Comp: 3-band).
  19 kHz occupied bandwidth: dummy-load / clear-channel etiquette.
- **Asymmetric positive peak control** (the Optimod signature, AM mode
  only): a new `TXProfile.amPositivePeak` field (1.25 here, 1.0 =
  symmetric everywhere else) gives the lookahead limiter a per-polarity
  ceiling, and a polarity follower in TXChain orients speech so its
  naturally bigger peaks point positive — flips only at zero crossings,
  inaudible. Positive modulation rides to ~125% relative while
  negatives never pass 95%: louder AM with zero carrier pinch-off, peak
  envelope ≈ 0.98 full scale. Limiting stays pure gain (no clipper),
  so the 3.80 band-containment guarantees hold.
- Tests (61 total): asymmetric-ceiling unit test, plus an end-to-end
  burst-speech AM test pinning >100% positive modulation on the Optimod
  profile, no carrier pinch-off, and the symmetric cap on Hi-Fi AM.

## [3.80] — 2026-07-17

**SSB transmit audio quality batch** (issue #13) — five upgrades to the
TX voice chain. DSP validated by 11 new regression tests (59 total);
on-air character unchanged until the new toggles are enabled — except
the limiter change, which is always on because it fixes a real
splatter path. **Dummy-load A/B still pending (no keying this
session).**

- **Lookahead peak limiter** replaces the hard ±0.95 clipper. True-peak,
  provably no overshoot (sliding-min + moving-average gain over a
  2.5 ms lookahead), bit-transparent below the ceiling — and a second
  bandpass pass after it keeps limiter products inside the profile
  edges. The old clipper ran *after* the bandpass, so its harmonics
  went straight to the modulator: heavy compression could splatter.
  Pinned by an end-to-end hard-drive test (≥ 40 dB band containment).
- **Phase rotator** (always on): four cascaded allpasses through the
  low mids symmetrize the speech waveform — the classic broadcast
  trick, worth 1–2 dB of limiter headroom, magnitude-flat by test.
- **Noise gate** (downward expander, −80…−30 dB threshold slider) —
  stops compression makeup gain from transmitting the shack noise
  floor between words. **De-esser** (0–12 dB slider): broadband duck
  driven by a 5 kHz-sidechain dominance detector, so it tracks any
  mic-gain setting; vowels measurably untouched.
- **CESSB** (checkbox, default off — Hershberger W9GR, QEX 2014): the
  transmitted SSB envelope √(I²+Q²) overshoots the audio-domain
  limiter up to ~2× after the Hilbert transform; this clips the
  analytic *envelope*, re-filters with a complex bandpass on the
  profile edges (twice), and final-trims. Envelope provably ≤ 0.95,
  out-of-band products ≥ 40 dB down, ~2–3 dB more average talk power
  at the same PEP. Worth A/B-ing on the dummy load first.
- **3-band compressor** (Comp: Single/3-band): Linkwitz-Riley splits at
  500 Hz / 2.5 kHz, per-band time constants, profile threshold/ratio —
  a bass syllable no longer ducks the presence range (pinned: quiet
  3.5 kHz tone moves < 2 dB while a loud 200 Hz tone compresses 4+ dB).
- **2 TONE button** (next to TUNE): keys the classic 700 + 1900 Hz
  equal-amplitude IMD pair, synthesized as clean complex exponentials
  in pull() — any IMD you see on a monitor RX is the transmitter's.
  Same interlocks as TUNE; mutually exclusive with it.

New settings persist (`txGate`, `txGateThresh`, `txDeEss`,
`txDeEssAmt`, `txMultiband`, `txCESSB`); the meters window's LIMITER
lamp now reads the true lookahead-limiter gain reduction.

## [3.71] — 2026-07-17

Documentation refresh — README brought from 3.30 to 3.70 state
(diversity RX, the 19-effect FX shelf, TX Meters window, mic channel
picker, audio self-healing, updated roadmap/troubleshooting/test
count), CLAUDE.md TX section updated (effects + post-FX bandpass, meter
snapshot/scope plumbing, TX-keyed RX freeze, MicInput channel
extraction + watchdog) and a new gotcha entry for the AVAudioEngine
silent-death pattern with its diagnosis recipe.

## [3.70] — 2026-07-17

**TX Meters window** — floating transmit diagnostics (gauge button in
the TX Controls header; the S-meter stays on the main window):

- **Modulation scope**: scrolling 3 s pre-limiter voice envelope at
  200 bins/s. Green target zone (peaks 0.35–0.95 of full drive), red
  limiter line — peaks crossing it are being flattened and draw red.
  A mic-technique coach reads the last second of peaks: "CLOSER TO THE
  MIC / MORE GAIN" → "GOOD" → "BACK OFF — FLAT-TOPPING".
- **Warning lamps**: MIC CLIP (interface ADC hit full scale — hardware
  preamp problem, latched ~0.7 s), FLAT TOP (limiter shaving > 1.5 dB),
  OVERDRIVE (ALC pinned > 8 dB for a second), UNDERRUN (existing
  counter).
- **Audio meters**: MIC IN (raw device level *before* mic gain — true
  gain staging, 40 dB/s fall), SPEECH (processed voice), COMP and
  LIMITER (split out of the combined ALC with the same 20 dB/s hold
  decay), ALC (classic combined, tick at 6 dB).
- **RF meters**: PWR (full scale auto-picks 10 W HL2 / 100 W ANAN),
  SWR bar (red past 3 — the force-unkey threshold), TEMP / PA A /
  FWD V / REV V readouts.
- Plumbing: `TXChain.meterSnapshot()` (one coherent locked read) +
  `drainScope()` (5 ms abs-max envelope bins, capped ring); the TX
  meter timer now runs 30 Hz while armed. All pinned by a regression
  test (raw level, comp/limiter split, ALC sum, pre-limiter scope
  peaks, drain semantics).

## [3.62] — 2026-07-17

**Fixed TX mic silence on multichannel interfaces + mic channel picker.**
The real root cause of "no TX audio" on the MOTU M4 (3.61's watchdog was
necessary but not sufficient — blocks were flowing, they were just
silent): with the M4 presenting 4 input channels and no readable channel
layout (CoreAudio −10877), `AVAudioConverter`'s 4→1 downmix emits
**all-zero output with no error** — measured live with a standalone
probe (channel 1 carried signal at −56 dBFS; converted mono was exactly
0.0).

- MicInput now extracts ONE channel by hand from the deinterleaved tap
  buffer and gives the converter a mono→mono (rate-only) job. Verified
  against the live M4: extracted channel 1 converts to real audio where
  the downmix produced zeros.
- New "Ch N" picker beside the mic device picker (shown only when the
  device has >1 input channel; persisted `micChan`, 1-based). Takes
  effect live — the tap reads it per block. Switching mic device snaps
  the channel back to 1.

## [3.61] — 2026-07-17

**Fixed TX mic capture dying silently** (root-caused live: mic engine
running, HAL input active, zero blocks reaching TXChain):

- Selecting a non-default mic rebuilds the system input aggregate
  ~100 ms *after* the engine starts (observed: MOTU M4 aggregate going
  4-channel); the io-unit config change that follows can leave the tap's
  `AVAudioConverter` with a stale format, and its error guard dropped
  every block with **no log** — meter dead, monitor dead, nothing to
  modulate.
- MicInput now runs a delivery watchdog: if capture should be running
  and no block has arrived for >1 s, it tears down and rebuilds the
  engine (fresh format query heals any flavor of silent death — config
  change, device unplug, failed earlier start), retrying ~1/s while
  armed and logging each rebuild. Restart-on-notification was rejected:
  every mic start posts a config change here, which would loop.
- Converter errors now log (once per start) instead of vanishing.

## [3.60] — 2026-07-16

**The weird FX shelf** — 11 new TX voice effects joining the classic
reverb/echo family. All causal per-sample DSP: zero added stream latency
(the spectrum-benders pay one extra 513-tap bandpass ≈ 5 ms, nothing
else changes). Existing FX intensity slider drives them all (wet-replace
effects crossfade dry→wet).

- **Jet Flanger** (0.7–7.3 ms swept comb with feedback), **Phaser**
  (6 swept first-order allpasses, 250 Hz–2.8 kHz exponential sweep,
  0.55 feedback), **Space Echo** (330 ms tape echo, ±8 ms wobble at
  0.9 Hz, repeats darken through a 2 kHz one-pole each round trip),
  **Underwater** (±6% vibrato at 4.5 Hz + 1.1 kHz muffle),
  **Helicopter** (13 Hz cubed-raised-cosine rotor chop).
- **Dalek** (30 Hz sine ring mod), **Toy Robot** (50 Hz square ring mod
  into a 6 ms metallic feedback comb), **Chipmunk / Giant** (granular
  dual-tap pitch shift ×1.35 / ×0.72, 30 ms window, sin² crossfade),
  **Alien** (true Bode frequency shifter: Niemitalo IIR Hilbert pair +
  quadrature oscillator, +90 Hz, 49 dB image rejection — measured),
  **8-Bit** (6-bit quantize at a 6 kHz sample-hold).
- Spectrum-bending effects (`TXEffect.bendsSpectrum`) re-run the profile
  bandpass after the effect so ring-mod sidebands, shifted formants, and
  crush harmonics can't leave the transmitted channel — pinned by test
  (5/7 kHz crush harmonics ≥40 dB under the voice at the monitor tap).
- Tests: Alien shifts 1 kHz → exactly 1.09 kHz with image and residual
  buried (catches a swapped Hilbert pairing), Chipmunk moves 400 Hz →
  540 Hz with the original gone, crush containment as above.

## [3.52] — 2026-07-16

**Fixed RX audio taking seconds to come back after PTT release.** Two
things stacked: the roger-beep unkey tail intentionally holds the mute
while the beep transmits (~1.2 s with a 1 s beep — pick Beep "Off" if you
want instant turnaround), but on top of that the RX chain kept
demodulating our own transmit signal all through the over, clamping the
WCPAGC to minimum gain; after unmute it crawled back 40–60 dB at
tauDecay (1.5–2 s on Med, worse on Slow), so band audio faded in from
silence.

- RXChain now freezes its adaptive post-detector stages (auto-notch, NR,
  EQ, AGC) while TX is keyed — our own signal can no longer train them
  (the LMS auto-notch was also learning the roger beep's tones) — and
  resets them at unkey, so full AGC gain is back the instant the mute
  lifts. The 4 ms look-ahead attack still catches strong signals without
  a pop. Driven from every mute transition (key, unkey tail, watchdog
  force-unkey) on both the main and sub-RX chains; spectrum/waterfall
  still show the own-signal picture during TX.
- Regression test: two chains hear quiet tone → 39 dB "own signal" →
  quiet tone; the TX-aware one must be at target level 50 ms after
  unkey while the control is still clamped.

## [3.51] — 2026-07-16

**Fixed RX audio dying silently when AVAudioEngine self-stops** (root-caused
from the unified log of a live failure):

- macOS stops the audio engine on an output-unit configuration change —
  including the one our own preferred-device swap triggers during connect
  bring-up when the saved device's format differs from the system default
  (observed: default stereo → built-in Mac mini speaker, mono; the engine
  self-stopped 50 ms after start). `AudioOutput` never observed
  `AVAudioEngineConfigurationChange`, so audio stayed dead for the rest of
  the session while the DSP kept filling the ring (the every-2 s overrun
  log was the tell).
- Worse, picking a different output device couldn't recover: the device
  setter only restarted the engine `if engine.isRunning`. Both fixed —
  `AudioOutput` now tracks intent (`shouldBeRunning`), restarts on the
  config-change notification, restarts on device selection whenever audio
  *should* be playing, and retries a failed start up to 5× at 0.5 s (the
  notification can beat the device's readiness). Restart failures are
  logged instead of swallowed (`try? engine.start()` hid them before).

## [3.50] — 2026-07-16

**Diversity RX on the ANAN (issue #12)** — dual-ADC combining on the
Orion MkII's phase-synchronous LTC2208 pair, live-validated same day on
fw 2.2.10 (framing + app end-to-end; the two-antenna null hunt awaits a
second antenna on the RX2 jack):

- Protocol: diversity enables DDC0 only (ADC0) with DDC1 (ADC1) synced
  via DDC-Specific byte 1363 = 0x02 — interleaved sample pairs arrive on
  DDC0's port 1035 and are combined per-packet as out = A + w·B with a
  complex weight. Mid-RUN switch both ways measured clean (zero seq
  errors, no stream restart). Alex1 carries ADC1's BPF relay bits, the
  ADC1 step attenuator mirrors ADC0's, and RX-time packets stay
  byte-identical to the validated milestones while diversity is off.
- UI: Diversity section in the gear popover (P2 only) — enable toggle +
  Thetis-style polar steering pad (drag: radius = gain 0–2, angle =
  phase; double-click resets 1∠0°) with live gain/phase readouts.
  Mutually exclusive with SUB (both spend the second signal path).
  Persisted (`divOn`/`divGain`/`divPhase`).
- Spec OPEN #4 resolved by measurement (tools/p2_diversity_test.py):
  samples-per-frame field counts TOTAL samples (238 = 119 pairs, DDC0
  first); the spec's "×164" example is wrong. Also learned: the firmware
  ignores C&C from a client it hasn't seen a discovery probe from — the
  harness lore is now in the spec notes.

## [3.41] — 2026-07-16

CAT bugfixes (reproduced and verified live against the running server)
plus regression tests for the 3.40 features:

- **Fixed the rigctl `F`+`M` batch quirk** (was in the known-bugs list):
  `set_mode` never wrote the optimistic state mirror that `set_freq` and
  `set_ptt` already had, so a hamlib client that set-then-verified in one
  batch read the STALE mode back and treated the set as failed. The
  mirror now updates immediately; RadioState pushes the canonical truth
  right back (normalizing aliases like PKTUSB→USB, restoring the real
  mode if the requested name doesn't map).
- **Fixed dropped replies on batched `q`**: a quit at the end of a
  command batch cancelled the connection while earlier replies were
  still queued — the batch's replies now flush in one send before close.
- New DSP tests: FX intensity wet-mix scaling (0×/1×/2× + carry across
  effect swaps), Top 40 FM Announcer voicing (width/warmth/compression
  density), ALC meter rise and 20 dB/s decay. 43 tests total.

## [3.40] — 2026-07-16

TX audio rack additions (both mics verified working this session):

- **FX intensity slider** (TX Controls, under the FX picker): scales the
  selected effect's wet mix 0–200% (100% = the effect's designed level).
  Feedback/decay are untouched, so echoes and reverbs stay stable at any
  setting. Persisted (`txFXIntensity`) and snapshotted into custom
  profiles (older saved profiles load at 100%).
- **New "Top 40 FM Announcer ESSB" profile**: FM-air-chain voice
  processing translated to 80–4000 Hz ESSB — +5 dB low-shelf warmth,
  +4 dB forward mids at 2.2 kHz, the top shelf eased −1 dB to stay warm
  rather than sibilant, and dense 5:1 compression (−20 dBFS threshold,
  +7 dB makeup) for the always-loud, never-peaky announcer sound.
- **ALC meter** (TX Controls, under the mic meter): live compressor +
  soft-limiter gain reduction in dB, peak-held with a 20 dB/s decay,
  0–20 dB scale with a tick at the 6 dB healthy-peak mark. Runs whenever
  the mic does (armed, keyed or not) — dial in mic gain off-air.
- Mic/ALC/underrun meters now poll at 10 Hz while armed (own timer)
  instead of riding the 1 Hz stats tick — the mic meter finally moves
  like a meter.

## [3.31] — 2026-07-16

Documentation refresh, no code changes:

- README brought from the 2.60 era to 3.30: ANAN transmit, bandscope,
  1536 kHz rates, antenna matrix, roger beeps, updated architecture
  diagram/key files/roadmap, ANAN power-cal troubleshooting note.
- docs/Protocol2-Spec-Notes.md annotated with everything measured on
  hardware this cycle: the Alex relay latch rule (HP stores, General
  drives), the validated TX recipe, PA-enable honored on fw 2.2.10,
  exact mic-stream pacing, TX IQ wire sense, board-5 power fit
  (P ≈ V²/0.28 measured vs the board-4 0.12), the drive/PA saturation
  curve, and TX INHIBIT polarity — with the pre-hardware notes kept
  for reference and OPEN item #2 partially resolved.

## [3.30] — 2026-07-16

**Roger beeps** — a Beep picker in TX Controls with a 16-entry portfolio
(Off, the traditionalists' Classic, and 14 deliberately weird ones: Wolf
Whistle, Morse 73, DTMF 73, Droid, Dial-Up, Laser, Power-Up, Sonar,
Bloop, Geiger, Theremin, Whale, Meep Meep, Sci-Fi). All ≤ 1 s,
deterministic renders, click-free edges — pinned by test.

- The beep transmits *after* the over: on PTT release the ring's voice
  tail gets a 10 ms fade in place, then a 5 ms gap, then the beep — and
  MOX is now held until the whole tail drains (previously a fixed 20 ms;
  live-checked on the dummy load: S-meter shows the whistle going out
  after the PTT lamp clears, then a clean unkey).
- Beeps are band-limited by the live TX profile bandpass *before*
  modulation, so square-wave/chirp content stays inside the transmitted
  passband; AM overs ramp the carrier around the beep.
- Voice modes only — CW and TUNE never beep; leave Off for digital
  modes. The monitor plays your beep too. RX stays muted until MOX
  actually drops (you'd otherwise hear your own beep come back through
  the receiver).
- Persisted as `rogerBeep`; default Off.

**ANAN transmit LIVE-VALIDATED on the dummy load** — first-ever P2 keying
worked on the first try (drive 10/255 → 0.5 W, SWR 1.00–1.04, zero
sequence errors through key → TX → unkey). Full session: sideband sense
confirmed both ways from the radio's own RX (USB tone at +700 Hz, 80 dB
over the −700 Hz image; LSB the mirror), PA-enable bit confirmed honored
by fw 2.2.10 (keying with it clear = 0.01 V forward — a real hardware
interlock), drive sweep mapped the PA's compression knee, in-app
ARM → TUNE → PTT voice overs all clean.

- **TX pinned to ANT1** while keyed regardless of the RX antenna
  selection — that's where the dummy load (and later the TX antenna)
  lives; a TX antenna picker is future work.
- **PA protection**, using the ANAN's fast TX telemetry (~1 ms status
  cadence): sustained SWR > 3 at real power force-unkeys in ~100 ms,
  and the rear-panel TX INHIBIT input (IO5, polarity measured on this
  unit) unkeys in ~3 ms.
- **Drive scale calibrated to the measured PA curve**: forward volts rise
  linearly to register ~80 then flat-top (the PA saturates near 80 on
  the current supply — the rail sags 13.3 → 11.4 V at 9 A), so the UI's
  0–100% now maps onto 0–80: full slider ≈ the PA's clean maximum
  (~60 W estimated), and the top fifth of the old range — pure
  distortion — is unreachable.
- **Power cal corrected**: pihpsdr's k = 0.12 over-read ~2.3× against DC
  input power (4.06 V read "137 W" while the PA drew 97 W DC); default
  is now the current-derived k = 0.28. Still an estimate — trim against
  a real wattmeter via PWR CAL when one is available.
- **TX audio underrun fixed** (found live: 23–89 ms of zero-padding per
  voice over): AVAudioEngine delivers mic taps at whatever block size it
  likes — ~4800 samples (100 ms!) on the MOTU M4, not the requested
  512 — and the TX ring couldn't survive a full inter-block gap.
  TXChain now pre-fills one observed mic-block plus margin of silence at
  key-down (under the still-zero key envelope; no monitor latency, one
  block of on-air voice latency). Underrun accounting now keys off real
  fed audio, not ring delivery.
- tools/p2_tx_test.py grew the measurement kit: own-signal sideband
  check, PA current/supply readout, mic-packet rate, --pa-off-test.

## [3.10] — 2026-07-16

**Protocol 2 transmit for the ANAN** — the full TX stack (mic → TXChain
voicing rack → modulator) now drives the 7000DLE's DUC. Code-complete
and regression-tested, **not yet keyed on hardware**: first RF happens
into a dummy load with the user present (tools/p2_tx_test.py is the
clean-room prototype for that session).

- Keying is a single high-priority packet (PTT bit, drive, Alex T/R) —
  P2 has no NCO-slaving, so no preload phase; the Alex change fires the
  proven General relay latch, which now also carries the PA-enable bit.
  PA-enable, T/R, drive, and the 31 dB RX-protection attenuators are all
  gated on the keyed state, so **RX-time packets stay byte-identical to
  the live-validated 3.01 stream** (only the bring-up DUC-Specific gains
  its inert TX config: TX attenuation 31/31, radio mic-jack PTT
  disabled).
- TX IQ: 240×24-bit pairs at the DUC's fixed 192 kHz (port 1029), paced
  off the radio's own 48 kHz mic stream (64-sample credit per mic packet
  → exactly 800 pkt/s), primed with a ~6 ms send-ahead cushion. The
  TXChain's 48 kHz output is ×4-interpolated by a new 191-tap
  `TXUpsampler` (unity passband, stuffing images ≥60 dB down — pinned by
  a new DSP test).
- Receive keeps running while keyed (the P2 RX NCO is independent):
  waterfall shows your own signal, audio muted, front end at full
  attenuation. Stream-watchdog restarts and stop/disconnect force-unkey
  and reconcile the PTT lamp.
- Telemetry: forward/reverse watts through the ANAN detector fit
  (P = V²/k, k = 0.12 presumptive — PWR CAL popover now calibrates
  per-radio, persisted separately from the HL2's), REV pre-scaled so the
  SWR matches pihpsdr's power-based math; TEMP shows a dash (no sensor
  in the P2 status packet).
- TX frequency clamp is now per-radio (30 MHz HL2 / 54 MHz ANAN — 6 m
  transmit is representable).

## [3.01] — 2026-07-16

**Bandscope live-validated on the ANAN** (fw 2.2.10) and tuned:

- Clean-room probe + in-app test confirmed: wideband packets flow,
  sequences run 0–31 resetting per frame (spec OPEN #5 resolved),
  samples are big-endian signed, and click-to-tune retunes the VFO
  with the main display following.
- dB scale recalibrated to measured raw-ADC levels (per-bin noise
  ~−90 dBFS, carriers −60…−40): floor −100, ceiling −30.
- New in-window hint: the raw ADC sits behind the Alex preselector, so
  with a band BPF engaged the bandscope mostly shows the current band —
  the hint points at the 2.80 "Bypass RX bandpass filters" toggle for a
  true full-span view. (The preselector's passband is plainly visible
  as the energy hump moving when you change bands — a nice live view of
  the Alex relays doing their job.)

## [3.00] — 2026-07-16

**Wideband bandscope** — the entire 0–61.44 MHz HF spectrum in one
window (ANAN/Protocol 2 only; a feature Thetis has and pihpsdr never
implemented):

- New **Bandscope window** (button in the settings popover's ANAN
  section): full-span spectrum + waterfall built from the radio's raw
  16-bit ADC snapshots (16384 samples every 20 ms → 8192 bins at
  7.5 kHz, max-held to 2048 for the display). Amateur bands are shaded
  and labeled straight from the band presets; click anywhere to take
  the VFO there.
- Wideband streaming is enabled via General bytes 23–28 only while the
  window is open (~400 KB/s extra), and rides the measured-safe mid-RUN
  General resend.
- Frame assembly is agnostic to the spec's ambiguous wideband sequence
  semantics (OPEN #5): any 32 consecutive sequence numbers form a
  frame, correct under both readings.
- New DSP test pins the bandscope FFT's bin mapping, dB reference, and
  max-hold decimation. **Live validation pending** (radio was in use):
  first-packet arrival, sequence semantics, and sample endianness are
  spec-derived — see the checklist in issue #11.

## [2.90] — 2026-07-16

**768 k / 1536 k sample rates on the ANAN** — up to 4× the HL2's
maximum span:

- The rate picker is now bounded by the connected radio's hardware
  (`HPSDRLink.maxSampleRate`): 48–384 k on the HL2/SquareSDR, 48–1536 k
  on Protocol 2. A persisted or recorded high rate still shows before a
  radio narrows the list; connecting an HL2 with a 768/1536 k
  preference clamps it to 384 k (same pattern as the RF-gain range).
- The P1 stack hard-clamps to 384 k defensively (its 2-bit EP2 speed
  field can't express more).
- RF time machine at high rates keeps its ~553 MB ceiling by halving
  the window per octave: 180 s up to 384 k, 90 s at 768 k, 45 s at
  1536 k.
- UDP receive buffer doubled to 4 MB (~9.3 MB/s at 1536 k).
- New DSP regression test pins the seven-stage decimation cascade at
  1536 k (clean USB tone, correct pitch, droop comp holding amplitude).

## [2.80] — 2026-07-16

**ANAN hardware batch 2** — the settings popover's ANAN section grows:

- **ADC dither and random** toggles (LTC2208 linearization: dither
  breaks up correlation spurs, random decorrelates bus noise). Applied
  live via a mid-RUN DDC-Specific resend — measured safe on fw 2.2.10
  (zero IQ sequence errors across repeated resends with the bits
  toggling; the fw 2.1.18 "never resend mid-RUN" rule does not apply
  on current firmware).
- **RX bandpass-filter bypass** — route around the Alex preselector
  for wideband listening or an external filter/preamp chain (the
  bit-12 path pihpsdr uses).
- **6 m preamp control** — the auto-engaged >35 MHz preamp can now be
  disabled (falls back to the bypass path).
- All four settings persist; they push to the radio on connect and
  switch live thanks to the 2.71 Alex General-latch fix.

## [2.71] — 2026-07-16

**Fix: ANAN Alex relays now actually switch mid-stream.** Orion MkII
firmware stores the High-Priority Alex word but only drives the relays
when a General packet arrives — so 2.70's antenna picker (and 2.60's
band-following BPF preselector selection) silently never moved the
hardware while streaming; de-energized relays default to ANT1, which
masked it. Root-caused with a clean-room packet prototype against fw
2.2.10: a mid-RUN antenna change via HP alone did nothing; the same
change followed by one General packet switched the relay (−20 dB on an
empty jack) with **zero** IQ sequence errors. The connection now sends
a single General whenever the computed Alex word changes (antenna
picker, or the VFO crossing a BPF/LPF boundary). On fw ≤2.1.18 that
one-shot resend costs its known ~200 ms IQ stall — same class as a
retune, only on explicit changes.

## [2.70] — 2026-07-16

**ANAN RX antenna selection** — the first radio-specific settings GUI:

- **RX antenna picker** in the settings (gear) popover: ANT1 / ANT2 /
  ANT3 / EXT1 / XVTR / BYPS on the ANAN's Alex antenna matrix. EXT1 and
  XVTR route through the "Rx Master in Sel." relay (Alex0 bit 14 + bits
  9/8), BYPS takes the filter-bypass input (bit 11), per pihpsdr's
  ORION2 cases. Switches live via the 100 ms high-priority packet — no
  stream restart.
- **Dynamic per-radio settings**: the section only renders while the
  connected radio reports the capability (`supportsRXAntenna` on
  `HPSDRLink`) — HL2/SquareSDR sessions never see ANAN controls. This
  is the pattern for future ANAN-only settings (dither/random, BPF
  bypass, high sample rates, OC outputs).
- The selection is persisted and **remembered per band** alongside
  freq/mode/filter/LNA/ATT in the band memory.

## [2.60] — 2026-07-16

**Apache Labs ANAN support — openHPSDR Protocol 2 (RX)**, validated live
against an ANAN-7000DLE MK2 (Orion MkII, fw 2.1.18, protocol v3.9):

- **Dual-protocol discovery**: the connect sheet now probes P1 and P2
  simultaneously and lists both radio families (the ANAN shows its P2
  firmware version and MAC; a busy radio is flagged IN USE).
- **`HPSDRProtocol2Connection`**: the full P2 network layer — single
  socket demuxed by source port, General/DDC-specific/DUC-specific/
  High-Priority packet builders, NCO phase words, 100 ms high-priority
  keepalive (the radio safes itself if C&C goes silent >1 s), IQ
  watchdog with automatic stream restart, per-stream sequence tracking,
  and 24-bit/238-sample IQ unpacking into the existing RX chain. Byte
  maps derived from the openHPSDR v3.8/v4.4 spec + pihpsdr and archived
  in `docs/Protocol2-*.md`.
- **Alex filter control**: RX band-pass and TX low-pass relays follow
  the VFO (ANAN-7000 "MkII 5.2" bit map), antenna 1 fixed for now.
- **Step attenuator**: on P2 radios the RF-gain slider becomes the
  0…−31 dB hardware step attenuator (shared S-meter math, per-band
  memory, Auto backoff all work unchanged); connect-time clamping maps
  saved HL2 LNA values onto the legal ANAN range and back.
- **RX-only for now**: the TX banner hides on a P2 connection and
  arming is refused — ANAN transmit is a separate, gated milestone.
- Both connection stacks now sit behind a common `HPSDRLink` protocol;
  the HL2/P1 path is unchanged.

## [2.50] — 2026-07-14

The TX polish batch:

- **CW transmit**: CW mode keys a clean carrier at the dial frequency
  (envelope-shaped, no clicks; the mic never modulates it). The PTT
  button or CAT `T` is the key, so external keyer/logging software can
  send CW today. Verified live: a single narrow column exactly on the
  VFO line. Full iambic keyer/paddle support remains future work.
- **Transmit SWR meter**: a color-coded SWR strip under the S-meter
  (green < 1.5 → red ≥ 2.5, 1–3 scale), lit while keyed, dim when idle.
  Read 1.1 on the dummy load, matching the TX-window telemetry.
- **Watts calibration UI** (PWR CAL… under the telemetry row): key TUNE
  into a known meter, enter the true watts, and k = FWD²/W applies
  immediately and persists — no more `defaults write` + relaunch.
- **TX underrun counter**: keyed zero-fill (mic delivery stalls) is
  counted per over and surfaced as an orange warning row. The intrinsic
  key-down fill gap (~10 ms while the first mic block is in flight) is
  excluded — the instrumentation itself found that gap on its first
  live over. A clean speech over now shows nothing.
- No key-down soak test by design — the PA wasn't stress-tested beyond
  the usual brief validation keys.

## [2.40] — 2026-07-14

- **Voice check** (Check row in the TX window): record up to 10 s of
  your voice EXACTLY as it would be transmitted — profile bandpass, EQ,
  compression, and FX all applied — then play it back off-air to catch
  mic problems or judge EQ moves. Nothing is keyed; recording just needs
  ARM (the mic only runs armed). Playback runs at the full 48 kHz
  through the app's selected output device, so even the lab profiles
  play back at full width (unlike the 12 kHz live monitor). Rec
  auto-stops at 10 s and on disarm; the transport resets itself when
  the clip ends. Validated by capturing the app's output through
  BlackHole during playback with nobody speaking: the recorded phrase
  came back with 13 dB of speech-band dominance.

## [2.30] — 2026-07-14

- **Lab profiles** (dummy-load experiments only — the blurbs say so):
  **Mega-ESSB** (20–12,000 Hz SSB) and **Mega-Fidelity AM** (20–16,000 Hz
  full-carrier AM, ±16 kHz RF). Verified on the air: Mega-ESSB speech
  occupies the full 12 kHz above the carrier on the peak-hold trace.
  The 12 kHz monitor path reproduces them only to ~5 kHz; the RF is the
  full width.
- **Multiband TX EQ**: eight octave faders (63 Hz–8 kHz, ±12 dB, 0.5 dB
  detents, double-click to zero, Flat button) in the TX window — applied
  after the profile voicing, before compression, live while transmitting.
- **Custom profiles**: Save… snapshots the current voicing base + EQ
  curve + FX under your name (★ in the picker, trash to delete);
  selecting one restores all three. Survives relaunch — verified live
  (saved "Lab Wide" = Mega-ESSB + 4 kHz boost + Hall Reverb, quit,
  relaunched, everything came back selected).
- New regression tests: Mega-ESSB passes 9 kHz that ESSB Wide crushes,
  Mega-Fidelity AM puts symmetric sidebands at ±14 kHz, and a +12 dB
  EQ band boost lifts a tone by 12 dB — 33 tests green.

## [2.20] — 2026-07-14

- **TX monitor (sidetone)**: hear your own processed voice — profile,
  EQ, compression, FX included — while armed, keyed or not, so you can
  dial in ESSB or a reverb without radiating a watt. Toggle + level in
  the TX window (headphones advised; speakers feed an open mic back).
  Post-limiter tap in the TX chain → 4:1 anti-aliased decimate to the
  12 kHz output → mixed into the speaker path like the sub-RX, with a
  drift-resync cap so mic-vs-radio clock skew can't grow the latency.
- **RX mutes while keyed** (half duplex done right): the main RX sits on
  our own TX signal during transmit — it now goes silent instead of
  blaring your own sidetone-shifted audio. Verified by recording the
  app's output through BlackHole: band noise −41 dB mean unkeyed,
  digital silence (−91 dB) keyed with monitor off, and with the monitor
  on the recording contains the profile-shaped voice (speech band 17 dB
  above the >3.5 kHz floor).
- Mic capture tap shrunk 2048 → 512 frames (~43 → ~11 ms) — tighter
  monitor latency and faster key-to-audio.
- New regression test pins the monitor tap (runs unkeyed, mirrors every
  sample, carries the profile shaping) — 31 tests.

## [2.10] — 2026-07-14

The TX audio batch — all validated live into the dummy load:

- **Mic input selection** (TX window): capture from any CoreAudio input —
  USB, Bluetooth, or virtual (BlackHole shows up, ready for WSJT-X TX
  audio). Keyed by stable device UID, hot-swaps while armed, falls back
  to the system default if the device leaves.
- **Six TX voicing profiles**: Standard (300–2900), DX SSB (400–2600,
  presence rise, 6:1), Contest (500–2400, 8:1), ESSB Wide (100–4000),
  Broadcast (200–3300), Hi-Fi AM (50–5000). Each sets the transmit
  bandpass, a three-band EQ (250 Hz shelf / 2.2 kHz presence / 3.5 kHz
  shelf), and an envelope compressor with makeup gain. On-air check: DX
  speech cuts off at exactly +2.6 kHz, ESSB reaches +4 kHz with energy
  down at the carrier.
- **AM transmit**: full-carrier AM modulator (carrier + both sidebands)
  — the Hi-Fi AM profile now means something. PTT/TUNE accept AM mode
  alongside USB/LSB. Verified on the waterfall: carrier column at the
  dial, symmetric ±5 kHz speech sidebands.
- **Eight TX voice effects** (FX picker): Doubler, Slap Echo, Echo, Long
  Delay, Chorus, and Room / Hall / Plate reverbs (Schroeder combs +
  allpasses, RT60-derived feedback). Echo tail confirmed still
  transmitting ~1 s after the phrase ends.
- The Hilbert transformer grew 129 → 1025 taps so ESSB's 100 Hz low edge
  keeps clean opposite-sideband suppression (good to ~70 Hz).
- New regression tests: profile bandwidth (ESSB passes 3.6 kHz, Standard
  rejects it), AM carrier + sideband symmetry, echo timing — 30 tests
  total, all green.

## [2.00] — 2026-07-14

**Transmit is live.** Validated on the air into a dummy load on real
hardware (HL2 gw v75, 14.2 MHz): sideband sense correct both ways,
SWR 1.1 flat from 1–5 W, clean key/unkey with instant RX restore, and
speech occupying exactly the USB passband. Issue #7 closed.

- **PA enable (the critical fix)**: EP2 register 0x09 carries the HL2
  onboard-PA switch in C2 bit 3 — we never set it, so every key-up
  transmitted microwatt exciter leakage (visible on our own waterfall,
  0.00 V forward, 0.00 A PA). Now sent throughout the preload/keyed
  sequence and hard-off in RX. First keyed watt: 2026-07-14, 06:53 local.
- **TUNE mode**: steady 700 Hz tone at the drive setting (button under
  PTT) for dummy-load tests and antenna tuning. Synthesized
  phase-continuously in the TX chain behind the same key envelope and
  interlocks as PTT; the mic path idles while tuning. Tone sideband
  sense pinned by a new regression test (27 total).
- **CAT PTT**: rigctl `T 1`/`T 0` now keys the radio (WSJT-X digital TX
  ready) and `t` reports the real key state, pushed on every change.
  Still gated by the in-app ARM interlock — a disarmed rig refuses and
  shows why. Validated live over TCP 4532.
- **Power readout**: PWR cell in the TX telemetry row, P ≈ FWD²/2 —
  the stock detector fits 5.0 W at the measured 3.17 V full-drive
  point. Per-board trim: `defaults write com.squaredeck.app
  fwdPowerCalK <k>`.
- Dummy-load cal points (14.2 MHz): 9% drive → 1.41 V / 0.60 A ≈ 1 W;
  49% → 2.13 V / 0.87 A ≈ 2.3 W; 100% → 3.17 V / 1.35 A ≈ 5 W; SWR 1.1
  and ≤40 °C throughout.

## [1.95] — 2026-07-14

- The FT8/FT4 decode panel has a close (✕) button in its header — the
  only way to dismiss it was the little list-icon toggle by the FT8
  button, which nothing pointed to. Decoding keeps running when closed.

## [1.94] — 2026-07-14

- NR ear A/B verdict (issue #2, closed): the spectral gate wins on this
  station — RNNoise pumps on impulsive QRN (its voice detector rides the
  gain, then the AGC amplifies the wobble). DeepFilterNet/ANE plan
  dropped; RNNoise stays as a toggle for steady-hiss conditions, and the
  DSP-popover help now says so.

## [1.93] — 2026-07-13

The easy-features-and-optimizations batch:

- Network throughput indicator in the status bar next to pkt/s
  (~1.6 MB/s at 192 kHz, ~2.8 MB/s with the sub-RX on).
- Trackpad continuous tuning: two-finger horizontal pan over the
  panadapter tunes smoothly (~⅕ tune-step per point, like the
  flywheel); vertical scrolling and mouse wheels stay stepped, and
  momentum flicks stay dropped.
- FT4 decode (FT4 toggle beside FT8, mutually exclusive): 7.5 s slots
  through the same spot pipeline — panel, overlay, ADIF, and
  PSKReporter all label FT4 correctly. Round-trip tested.
- Frequency bookmarks (star button in the tuning row): named spots
  with mode, yellow markers on the panadapter, jump/delete popover.
- Stations-heard map (globe button in the FT8 panel): grids parsed
  from CQ messages plotted on a world map with decode counts.
- QRZ lookup: right-click any decode row in the FT8/FT4 panel.
- Pixel-art app icon: amber "SD" over a spectrum trace and waterfall.
- Optimizations: Metal views pause while their window is occluded or
  minimized (three renderers no longer burn GPU behind other windows);
  the CW/RTTY/SSTV/WEFAX oscillators use phasor recurrence instead of
  per-sample trig (~5× cheaper detectors, decode-verified by the test
  suite).

## [1.92] — 2026-07-13

Documentation refresh (README rewritten from its stale 1.10 state;
CLAUDE.md brought current) plus a three-agent full-codebase bug sweep —
15 findings, all fixed:

- CRITICAL: enabling the sub-receiver on 1.71–1.91 deadlocked the whole
  RX pipeline (a 1.71 lock-hygiene fix made the mix closure re-take its
  own lock). Live-verified fixed.
- TX safety hardening: the mic-permission dialog can no longer re-arm
  the transmitter after you've disarmed; stopping/disconnecting sends a
  final MOX=0 frame instead of leaving the radio's last word keyed; a
  watchdog stream restart force-unkeys (and the PTT lamp follows); the
  10 ms unkey ramp is now actually transmitted (no key click), including
  when disarming mid-over; sample-rate/sub-RX changes unkey first.
- FT8/PSKReporter: "RR73" is no longer mistaken for a grid square
  (spots would have plotted in the Arctic); uploads are chunked ~50
  spots per datagram so busy-band batches don't fragment and vanish.
- Tuning: marker drags and clicks no longer pan the display out from
  under the cursor during replay; a cancelled flywheel drag can't make
  the next drag jump; digit double-click undoes the correct half-step.
- Stale telemetry clears on disconnect; drive 100% programs 255;
  LNA/VFO-B restores are clamped.

## [1.91] — 2026-07-13

Fine-tuning batch (features ride Z-bumps until 2.00, which stays
reserved for validated transmit):

- Tune-step control in the tuning row: 10/25/50/100/250/500 Hz or Auto
  (follows zoom — finer as you zoom in). Drives waterfall scroll, arrow
  keys, and the flywheel; ⇧ = ÷5 fine, ⌥ = ×10 coarse still apply.
- Drag the red VFO marker directly (grab within ±8 px): continuous
  carrier positioning at the 10 Hz snap — no 100 Hz click quantum, no
  passband offset — with a magnified frequency readout floating at the
  marker while you drag.
- VFO flywheel: a ribbed knob strip under the frequency-readout digits.
  Drag it like spinning a weighted VFO knob (~⅕ tune-step per pixel,
  applied in 10 Hz quanta) — the missing "big knob" for sub-kHz work.
- Reminder of the existing fine controls these compose with: scroll
  over any frequency-readout digit tunes at that digit's place, and the
  audio mini-waterfall (23 Hz/bin) is the high-resolution view for
  parking CW/digital signals on pitch.

## [1.90] — 2026-07-13

- HL2 telemetry decoded from the EP6 control responses: board
  temperature, PA current, forward/reverse power (bridge volts) and SWR,
  metered in the TX Controls window. Temperature and current are live
  in RX (verified on air: 37 °C idle); the power bridge reads during
  transmit — instrumentation ready for the dummy-load session.
- PSKReporter spotting: enter your callsign + grid in the gear popover
  and flip the toggle — received FT8 decodes upload to pskreporter.info
  every ~5 minutes (spec-paced), putting your station on the world map
  as a monitor. Status line shows each upload.

## [1.80] — 2026-07-13

Transmit framework — the complete TX path, built SAFE-first and not yet
keyed on air (2.00 waits for dummy-load validation):

- Pixel-art ACTIVATE TX CONTROLS banner in the header opens the new TX
  Controls window: SAFE/ARMED/ON-AIR state lamp, ARM interlock (starts
  mic capture; nothing persists — every launch is SAFE), a PTT that
  refuses to key unless armed + connected + live + USB/LSB, drive %,
  mic gain and level meter, split/XIT-aware TX frequency readout.
- TX DSP: 48 kHz mic capture → speech bandpass → Hilbert-pair SSB
  modulator (≥40 dB image suppression, regression-tested both sidebands)
  → soft limiter → 10 ms raised-cosine key envelope.
- Protocol: MOX sequencing honors the HL2 NCO-slaving quirk — the real
  TX frequency is delivered to the radio for ~60 ms of frames BEFORE MOX
  rises, keyed frames stream 16-bit IQ, and unkey restores the receiver
  immediately. Keying refuses during replay/disarm; disconnect disarms.

## [1.71] — 2026-07-13

Consolidation release: live hardware verification plus a three-agent bug
sweep over everything added since 1.20 (11 confirmed findings, all fixed).

Live-verified on the radio: **sub-receiver two-RX framing and the RX2
register work on gw v75** (packet rate matched theory, clean second
panadapter on VFO B) — TX's protocol prerequisites are now proven. CW
decoder and WEFAX capture verified mechanically on air.

- FT8: callsign hashtable could spin forever once 256 distinct calls
  accumulated (busy band, ~3 min) — probe-capped. Spot frequencies are
  now stamped with the carrier the slot was captured under, not the one
  at decode time (tuning mid-slot mislabeled a whole cycle). Spots now
  age out even after decoding stops. FT8 pauses while the time machine
  is rewound (slot alignment is wall-clock).
- WEFAX: phasing now anchors to the measured end of the start tone —
  a real-length (5 s+) start tone previously got folded into the phase
  estimate, wrapping the whole chart horizontally. Phase search can no
  longer read future/stale ring data.
- CW: 12× SNR gate (was 6×) — band noise through a 500 Hz filter no
  longer chatters dit-strings at 60 WPM (found live); noise-gated marks
  drop the pending pattern instead of emitting garbage.
- EP2 keepalive pacing now counts received samples, not packets — with
  the sub-RX on it ran 1.75× fast (harmless today, would overrun the TX
  FIFO in phase 2). Receiver-count changes are queue-ordered with the
  stream stop/start.
- Sub-receiver window no longer shows a frozen, fake-live panadapter
  during replay/disconnect; sub waterfall clears on enable, rate change,
  and disconnect; SUB toggles duck the audio.
- WAV recording: timers and disk-failure detection now work during
  replay; a failed mid-recording write patches the RIFF header so the
  audio already on disk stays playable.
- ADIF export is locale-proof (Gregorian dates regardless of system
  calendar). Notch chips remove by value (stale-index crash window).
  Decoder/FT8 panels only auto-scroll when already at the bottom.

## [1.70] — 2026-07-13

Three new decoders (the Black Cat Systems-inspired batch), each with its
own window and a synthesize→decode regression test:

- CW decoder: Morse from the 700 Hz CW pitch — adaptive threshold and
  8–60 WPM speed tracking, live WPM readout, scrolling text window.
- RTTY decoder: 45.45 Bd Baudot (US-TTY), mark/space 2125/2295 Hz,
  LTRS/FIGS shift tracking — tune in LSB so the tones land there.
- Weather fax (FAX): 120 LPM IOC-576 charts — automatic start-tone and
  phasing detection, per-line rendering into a scrollable window,
  auto-save as PNG, plus Start-now/Finish overrides for joining a fax
  mid-transmission. Try 8.682 USB on the NOAA schedule.
- The mode group is now a two-line block: modes on top, all five decoder
  toggles (FT8, SSTV, FAX, CW, RTTY) beneath.

## [1.60] — 2026-07-13

- SSTV decode (SSTV button in the mode group): Martin M1/M2 and Scottie
  S1/S2 — VIS auto-detect, per-line sync tracking (no slant), picture
  paints line-by-line in its own window, completed images auto-save as
  PNG to ~/Documents/SquareDeck Recordings. Works live and during IQ
  replay. Pinned by an encode→decode round-trip test in both layouts.
- Audio (WAV) recording: a second record button in the header captures
  the demodulated audio you hear (16-bit 12 kHz mono WAV, sub-RX mix
  included) — distinct from the raw-IQ record button, and it works
  during replay, so old .sqiq captures can be bounced to WAV.
- FT8 controls moved into the mode group beside the mode picker, with
  SSTV alongside; recenter/zoom moved to the second row.

## [1.51] — 2026-07-13

UI reorganization and resize fixes (verified by scripted resize + screenshots).

- The control bar is now two rows — tuning (frequency readout, mode,
  filter, VFO cluster, band, step, zoom) and DSP/system (NB/DSP/FT8,
  display, palette, ATT/LNA/volume/rate) — each pinned to the leading
  edge. The frequency readout can no longer roll off screen: a narrow
  window clips trailing controls only. Previously the single overflowing
  row was centered, so BOTH edges clipped and the readout slid off left.
- Window minimum is now 1240×760 (was 1700 wide), and everything fits at
  the minimum.
- Waterfall colors get a palette icon in the control bar (was buried in
  the Display popover) — one click, five schemes.
- Fixed: "Band" menu truncating to "Ba…"; Floor/Ref labels in the status
  bar wrapping into vertical letter stacks when squeezed.

## [1.50] — 2026-07-13

- FT8 decode panel (list button by the FT8 toggle): full message history
  beside the panadapter with UTC time, SNR, and audio offset — CQ calls
  highlighted green, click a row to tune to it, auto-scrolls on new
  decodes. Export the session's unique stations heard as an ADIF SWL log
  (grids parsed from CQ messages) to ~/Documents/SquareDeck Recordings.
- Waterfall color schemes (Display popover): Classic, Inferno, Viridis,
  Phosphor (green CRT), and Mono — one 256-entry gradient texture swap,
  so the whole scroll history recolors instantly across the main,
  sub-RX, and audio waterfalls. Persisted.

## [1.40] — 2026-07-13

- 24-hour UTC clock in the header bar, drawn with the same FT-1000MP
  amber seven-segment LCD as the frequency readout — HH:MM:SS, ghost
  segments, and colons blinking at 1 Hz. Handy for FT8 cycle timing.

## [1.30] — 2026-07-13

- FT8 decode with callsign spots on the panadapter — a live band map
  (FT8 button in the control bar; USB mode). Decodes each 15 s UTC cycle
  in-process (vendored ft8_lib, MIT) off the DSP thread; cyan labels sit
  over their signals, age out after ~3 cycles, and click-to-tune. Pinned
  by an encode→decode round-trip regression test.
- Sub-receiver panadapter in its own window: full spectrum/waterfall of
  RX2's span centered on VFO B, with click/scroll tuning of B, a ghost
  "A" marker, and the shared dB scale. Opens automatically with SUB.
- Noise-reduction ear A/B: press N over the panadapter to cycle
  Off → spectral gate → RNNoise. Offline analysis on real 40 m
  recordings (issue #2): the gate measures ~0 dB against this station's
  QRN while RNNoise nets 4–6 dB SNR at zero speech cost.
- Swift 6 strict concurrency (app + test package): internally-
  synchronized classes annotated, zero warnings, no behavior change.

## [1.20] — 2026-07-13

- Sub-receiver + VFO A/B + split + RIT/XIT (VFO cluster in the control
  bar): SUB requests a second hardware receiver over Protocol 1 (RX2 NCO
  on VFO B, interleaved EP6 frames), demodulates it in parallel with the
  main RX (same mode/filter), and sums it into the audio with its own
  level. A⇄B swap / A▸B copy / direct B entry; SPLIT armed for phase-2
  TX; RIT shifts the received passband off the dial (panadapter shading
  and notches follow), XIT stored until TX ships. VFO B drawn in green
  on the panadapter.
- Audio passband mini-waterfall (Display popover toggle): a 0–6 kHz strip
  under the panadapter showing the demodulated audio spectrum — precise
  CW/digital tuning, passband edges, CW pitch line, and manual-notch
  markers on the audio axis. Right-click a tone there to notch it.
- Time machine click-to-scrub: ⌥-click (or ⌥-drag) a row in the waterfall
  history to jump the time machine to that moment — the past is now
  navigable visually, not just by slider. Rows are timestamped with their
  data's true age (scrubbing while already shifted stays accurate);
  clicking the newest rows snaps back to live.
- RX audio EQ (DSP popover): two shelving bands ±12 dB — bass at 300 Hz,
  treble at 2.5 kHz — to warm thin SSB voice or brighten a muffled one.
  Runs ahead of the AGC so the limiter absorbs boosted peaks; pinned by a
  shelf-sense regression test.
- Display popover (magnifier icon by the zoom controls): spectrum averaging
  modes — Fast/Med/Slow EMA or Peak detect (per-bin max between rows, so
  brief CW/FT8 bursts can't slip between FFTs) — and waterfall speed
  (10/20/30/60 rows/s). Both persisted.

## [1.11] — 2026-07-13

Bugfix batch from a full-codebase sweep (13 findings, none critical).

- Recording no longer crashes the app if the disk fills mid-recording: all
  file writes use the throwing FileHandle API, and a failed write stops the
  recording with an error message instead of raising.
- Per-mode-group filter bandwidth memory now restores unconditionally on a
  mode change — AM→SSB→AM comes back at your AM width, not the SSB one.
- Reconnecting while muted stays muted (the mute icon no longer lies).
- Replaying a .sqiq no longer leaks the file's sample rate into the saved
  preference (even quitting mid-replay); live connects come back at your rate.
- The audio "duck" retriggers continuously: dragging filter/shift/time-machine
  sliders no longer snaps the envelope from silent to full in one sample
  (the zipper-click the duck existed to hide).
- Manual notches survive a sample-rate change (they silently vanished from
  the filter while their markers stayed).
- Double-clicking a frequency digit no longer steps the frequency before
  opening the editor.
- Connecting to an unresolvable hostname now fails with an error instead of
  a silent blank waterfall.
- The waterfall clears on an NCO retune — old rows were drawn misaligned
  under the relabeled scale (peak-hold already cleared for the same reason).
- Replay clamping the VFO into the recorded span now goes through the normal
  tuning path (CAT/WSJT-X sees the real frequency; 10 Hz snap applies).
- A queued ADC-overflow callback can no longer strand a stale OVF badge
  after disconnect.
- The audio-output device menu re-reads the device list when opened —
  plugging in BlackHole no longer needs the manual refresh.
- The SQUAREDECK_MIX_TAP diagnostic can no longer double-install its tap
  (which raised) when the engine restarts after a failed file open.

## [1.10] — 2026-07-13

- Manual notch filters: right-click a tone on the waterfall to notch it
  (right-click again to remove; purple markers; chips in the DSP popover).
  ≥45 dB deep, zero extra DSP cost — shaped into the FFT channel filter.
- Squelch (S-meter-calibrated dBm threshold, 6 dB hysteresis) and overload
  auto-mute above −20 dBm, with click-free 10 ms gate ramps.
- Raised-cosine slew ramps (~60 ms) hide the click when changing
  mode/filter/NB/NR settings or jumping the time machine.
- Time machine "Save buffer": dump the buffered IQ to a replayable .sqiq.
- Band-step controls: ◀/▶ buttons with a 1/5/10/20/50/100 kHz step menu,
  snapping the VFO to the step grid.

## [1.00] — 2026-07-13

First stable release: a complete, high-performance receive-only client for
the Hermes-Lite 2 / SquareSDR over openHPSDR Protocol 1. Apple silicon only,
macOS 15+.

### Receiver
- USB / LSB / CW / AM / SAM demodulation at 48–384 kHz sample rates, verified
  on the air (SSB voice, FT8 via WSJT-X).
- FFT overlap-save channel filter: 513 taps as 1024-point fast convolution —
  −120 dB stopbands, ~100 Hz skirts, measured −123 dB just 100 Hz past the
  passband edge.
- Continuously variable filter width with per-mode ranges and presets;
  click-free live width changes; independent IF-shift / passband tuning.
- Decimation-droop compensation folded into the channel filter (flat wide
  passbands).
- WDSP-lineage WCPAGC (look-ahead, hang, pop recovery) with Fast/Med/Slow/Off;
  fixed makeup gain in Off for digital modes.
- Synchronous AM with carrier-tracking PLL and fade leveler.
- Noise tools: impulse blanker (full-rate, duty-governed), spectral-gate
  noise reduction, RNNoise ML noise reduction (recurrent network, vendored
  BSD-3), LMS auto-notch.
- Digital step attenuator (0/−10/−20/−30 dB) and full-range LNA control
  (−12…+48 dB) with per-band memory and auto-backoff on ADC overload.
- Calibrated S-meter (antenna-referenced through LNA/ATT settings).

### RF time machine
- The last 3 minutes of full-span IQ are always buffered; rewind with a
  slider and re-tune / re-mode / re-filter the past. Live IQ keeps recording
  underneath.

### Panadapter
- Metal waterfall + spectrum with 2048-row history, GPU zoom (×1–×8),
  pan-over-span without retuning the radio, peak hold, adjustable
  floor/reference.
- Tuning UX: per-digit readout scrubbing, click-to-tune that lands the SSB
  passband on the click, momentum-scroll rejection, band memory
  (freq/mode/filter/LNA/ATT per band).

### Integration
- IQ record/replay (.sqiq raw float pairs), replay through the full receiver.
- Hamlib NET rigctl CAT server on TCP 4532 (WSJT-X-compatible), selectable
  audio output device (BlackHole-friendly).
- HL2 discovery via broadcast + unicast probe bursts; stream watchdog;
  sequence-error tracking.

### Under the hood
- Lock-free SPSC audio ring between DSP and the CoreAudio render thread.
- IQ batching (~5 ms blocks): whole RX chain ≈0.7% of one core at 384 kHz.
- GPU-timeline waterfall updates (blit ring, private texture, triple-buffer
  fencing).
- `swift test` DSP regression suite (filter sideband sense, skirt depth,
  AGC dynamics, SAM lock, ML NR, history ring).
- Workaround for HL2 gw v75 slaving RX1's NCO to the TX NCO register.
