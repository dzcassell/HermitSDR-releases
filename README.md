<p align="center">
  <img src="assets/hermitsdr-logo.png" width="440"
       alt="HermitSDR — a hermit crab wearing headphones, its shell pouring a waterfall of spectrum. ARM UKRAINE! 🇺🇦 86 47">
</p>

# HermitSDR

A native macOS client for openHPSDR software-defined radios —
**Hermes-Lite 2 / SquareSDR** (Protocol 1) and **Apache Labs ANAN**
Orion-class radios (Protocol 2) — plus the receive-only **RFSpace
NetSDR**. Built for Apple silicon: SwiftUI +
Metal on the outside, Accelerate/vDSP DSP and a lock-free audio path on
the inside.

This is the **download home** for HermitSDR. Grab the latest signed,
notarized build from the [**Releases**](../../releases/latest) page.

For the complete release history, read the [**CHANGELOG**](CHANGELOG.md).

The **console layout** is the default since 2026.0927_001: dense
instrument-style receiver and transmitter banks beside a dominant waterfall,
a choice of interface palettes, and a bottom workspace. Aether Dark is now the
default for fresh settings; existing palette preferences are preserved. The classic layout is still
there under View → Appearance → Console Layout (untick it).
The [UI design brief](docs/UI_DESIGN.md) and
[implementation roadmap](docs/UI_IMPLEMENTATION_ROADMAP.md) describe the goal.

Receive *and transmit* are live-proven on **both protocols**, and the first
on-air QSOs are in the log (WU1T ↔ KA3MAJ, W8NGA, KN1B and KJ5DZV, FT8, 40 m, 2026-09-14/15): the Hermes-Lite 2 and the
ANAN-7000DLE MK2 — correct sideband both ways on each, clean key/unkey,
hardware PA interlocks, keyboard **CW keying**, and a complete
**WSJT-X FT8 cycle** validated end to end through CAT PTT.

Current version: **2027.0101_001** (see [CHANGELOG.md](CHANGELOG.md)).

## New in 2027.0101_001

- **Carrier Doppler Log (#741).** Mark a UTC interval for a frequency measuring test to see the mean offset, sample standard deviation and reading count with the recorded reference correction. The daily plot marks sunrise and sunset at your station. Open compressed `.csv.gz` logs directly, up to 64 MB after expansion.
- **Meteor Echoes presets and IQ clips (#739).** Save up to 64 illuminator presets. The editable examples are starting points. Check local transmitter activity before counting. Only **Tune Carrier** moves the dial. **Save echo IQ clips** records up to three seconds per counted echo in 20 slots without replacing earlier recordings. Counting left on can resume with live reception. Clip recording starts off every launch. Above 6.144 MS/s, including 10 MS/s on the Airspy R2, echoes still count and the window reports skipped clips. See [Meteor Echoes](docs/MeteorEchoes.md).
- **Console AF spectrum (#820, part of #809).** Choose from five spectrum palettes in the bay gear menu. Classic Hi-Fi VFD is the default. Frequency labels stay turquoise when you change colors. Falling bars fade for 300 ms. You can turn off Phosphor Afterglow independently of Peak Hold, and Reduce Motion skips the fade. The gear disappears at rest and returns on hover or keyboard focus.
- **Release checks.** A commit that only bumps the version no longer repeats the full test run when its base commit already passed it on main. Any other change, and any doubt, still runs everything. The hosted test job may now run for up to two hours before it is stopped.
- **Pull request checks.** A pull request now gets a short check: the package build, the smoke checks and the Debug app. The package test suite and the Release compile run on main after the merge, and a release still needs that run to pass. A release branch, any change to the CI workflow or its decision tools, and any change the decision tools cannot rule ordinary keep the whole job.
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/74 detections for the DMG, SHA-256 `ae0819522b0439e7aa075083144e0098ee02324a8e308a80ed90bf8e35c6e900`.

## New in 2026.1231_001

- **Console clocks (#809).** UTC and local dates now stay turquoise in both clock layouts. With Futaba Mint-Teal time digits, the dates switch to ice blue to keep them distinct.
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/74 detections for the DMG, SHA-256 `c263d4ce622adb95d3d8f0b9e8b16005ee158c7c75f526872270f07a44dd49b0`.

## New in 2026.1230_001

- **Sun noise in Moon & Sun (#748).** Measure a quiet patch of sky and the Sun to see the noise rise and Y-factor. Enter solar flux at the receive frequency to estimate antenna G/T. You can also copy the latest 2800 MHz reading without frequency scaling. See the [measurement guide](docs/MoonSun.md).
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/74 detections for the DMG, SHA-256 `058cf7bd7ba9022496ed26a1e7cea98629029de2193d12130e82d76b3a000c26`.

## New in 2026.1229_002

- Added Ulanzi D100H setup and troubleshooting to the [tuning guide](docs/Tuning.md#ulanzi-d100h-setup-and-troubleshooting), including what to report if the dial stays silent (#782).
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/74 detections for the DMG, SHA-256 `a2740066b76077700b60e2fa3f03747e80751569d177a3f4d8c04920d2feb854`.

## New in 2026.1229_001

- **FSQCall conversations and heard stations (#742).** With FSQ / FSQCall selected in Digital Modes, the HEARD list has two more views. **Conversations** groups the verified sentences by the stations talking to each other, with `allcall` and `cqcqcq` traffic and each station's soundings apart, and tags each row MESSAGE, QUERY, REPORT, REPLY, RELAY, NET or SOUNDING. **Stations** lists each station once with its last time (UTC), signal-to-noise, the frequency its tones were on (sideband and transverter included, the same number as its map pin) and band, and its Maidenhead locator if it sent one in text. Those stations also appear on Stations Heard, on a new **FSQ** layer. These two lists last for the session, until **Clear Conversations & Stations**, and are not saved; the Sentences list is emptied by **Clear** at the top of the window and by a change of mode. Receive only: nothing is answered, relayed or sounded, and there is nothing to type. A REPLY tag is inferred from who asked whom within the ten minutes after a question, with live reception and replays kept apart and an `snr=` report answering only a signal-report request, and a locator is read only from the answer to a location or station-message question or after the word grid, loc, locator, QRA or QTH, because FSQ publishes no layout for either. Translated into German, Spanish and Japanese. Tested on generated sentences only; not seen in the running app or heard off the air.
- **RX EQ profiles on the console (#792).** Click the profile name or **Custom** in the Receiver bank to switch curves. The checkmark shows the current match. Choose **CW Sidetone**, **Voice Rumble Cut** or **Gentle Speech** in either menu. A compact heading keeps the profile visible in narrow banks. Clicking the graph still opens the seven-band editor, where you can save and delete curves.
- **Tune Back and Tune Forward (#781).** Use ⌘[ and ⌘] or the arrows beside the tuning step to revisit settled frequencies. The clock menu lists recent stops. The console restores the dial, available mode and filter width while preserving RIT and linked tuning. A refused move leaves history intact. A band, bookmark or speaker replay jump preserves the mode and width of the stop you left. Speaker replay and history recall are blocked while the transmitter is busy, including the release tail.
- **RAW receive comparison (#781).** Hold RAW beside RX EQ to hear the receiver without blankers, noise reduction, auto-notch, Audio Units, the CW peak filter or RX EQ. Option-click or Shift-click to latch it. Click again to release. The channel filter, AGC settings and squelch stay in place.
- **Streaming lamp in the main header (#793).** A lamp to the right of the antenna chips reads STREAMING LIVE in red while a Live Streaming broadcast is up and STREAMING OFF, dimmed, when nothing is being sent. While a broadcast starts or stops it reads STREAMING STARTING or STREAMING STOPPING in amber, because video and audio may already, or still, be leaving the Mac. It stays lit while a dropped connection is being restored, because the broadcast is still up. The lamp keeps one width in every state and language, so the chips beside it never move. A click opens the Live Streaming window and never starts or stops a broadcast. VoiceOver reads the state (Off, Starting, Live, Reconnecting, Stopping or Failed). Differentiate Without Color and Increase Contrast add a filled, half-filled or hollow mark, and Increase Contrast replaces the glow with a solid border. With Live Streaming hidden in Features the lamp stays in place and shows the state, but is not a button. Translated into German, Spanish and Japanese.
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/74 detections for the DMG, SHA-256 `d8d34b23673ce55b561f3548ba0ceca9e3a6551b90f81e39fcd437a442c0f2cb`.

## New in 2026.1228_001

- **Local TCI transmit is off by default.** Settings → CAT has a separate permission for PTT, audio, CW and TUNE. It stays enabled until you turn it off. While TX is armed in HermitSDR, any local program connected to TCI can request transmit. Clients cannot arm TX. Remote clients remain receive-only.
- **Check the audio source.** A standard key request that omits its source can use the microphone. The [TCI guide](docs/TCI.md) explains client ownership, drive limits, audio timeouts and how to stop a transmission.
- **WSJT-X Improved 3.2.1 on macOS.** A separate audio option applies to one connection. Select it while disarmed with LAN access off and WS alone receiving audio. Reconnecting clears the selection. The [bench record](docs/TCIBench.md) covers Tune and Halt Tx on an earlier Dev build. Full digital exchanges and other clients remain unverified.
- **Station devices and TCI.** Station and TCI callbacks now run in order on their respective queues. Stop and disarm clear queued Morse text. A new TCI transmission must wait for the previous release tail to finish.
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/74 detections for the DMG, SHA-256 `63d86889cd1f328b7b3c8cd3e1e12c15a3be3180a85ebadba9c350147ddcc5b7`.

## New in 2026.1227_001

- **Console panels.** Follow the receive signal through RF, DSP, audio, recording and the live EQ preview. Click NR or NB to restore its previous method. Use the arrow to change it.
- **Transmitter controls.** Keying, status and drive remain visible while you switch between Input, Data, Proc and Keyer. A red tick marks the saved data drive cap. If the current drive exceeds it, lower RF Drive before keying.
- **SID Monitor.** Stack up to four UTC days, compare path daylight and use quiet-day measurements to filter recurring changes.
- **Symbol Inspector.** See an eye diagram and I/Q constellation, then save a filtered, time-stamped IQ excerpt.
- **Radio Astronomy.** Save spectrum and total-power plots as PNGs and mark the next transit of a galactic target.
- **Responsiveness.** Mode changes write fewer preferences. The Console fits the window again after a resize. Spoken weather alerts stop when the transmitter is armed.
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/74 detections for the DMG, SHA-256 `0906ad496d4250938b74adda5777c12e9c4bb8c3384be3080a4a81b3a52fb689`.

## New in 2026.1226_001

- **Console instruments.** Choose what each bay shows and which phosphor color it uses. Hover over the glass to reveal the gear, or right-click it. Try the curved S-meter or turn on peak hold in the audio analyzer. Your choices persist when you reopen the app.
- **A clearer dial.** UTC and local time each show their own calendar date. The Console fits four to six bays across the window and keeps the AGC and noise reduction indicators visible at narrow widths. The 11 m key tunes VFO A to 27.385 MHz in LSB. Transmit permissions are unchanged.
- **Meteor Echoes.** Counting pauses during local transmission and resumes after RF stops. Your saved Count Echoes setting stays in place.
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/74 detections for the DMG, SHA-256 `04d62113a9d83c8c294c933b1eb3f0eac082c2ea969a37a2bc2d25ade788d5d8`.

## New in 2026.1225_004

- **New receive source:** sound-card I/Q receivers (SoftRock-class kits, QMX / KX3 I/Q outputs, FUNcube Dongle).
- **New receive tools:** Spectrum Survey, FSQ / IFKP, P25 Monitor (no voice), DAB / DAB+ ensemble and service reading (no audio), Satellite Frames, SID Monitor, Radio Astronomy, Symbol Inspector, TDoA Location (offline).
- **RDF Session:** bearings with a crossing fix, KrakenSDR import with a preview, hands-free commands from a Stream Deck, MIDI controller, keypad or the command palette, and bearings added to a stopped session.
- **Follow WSJT-X, JTDX or MSHV:** their decodes appear in the decode panel, Decoder Activity and Stations Heard.
- **Interface:** Keep on Top for tool windows, more Meter Panels readings, MIDI performance features, and the VOX sliders reachable from TX Controls.
- **Fixes:** decoder Frequencies menus that could not be picked from, false sequence-error counts, logbook upload receipts and LoTW confirmations, an ADS-B position decode that could hang, and many more in the changelog.
- **How it was tested:** automated tests and generated signals. Most of the new tools have not yet been tried on a radio; each changelog entry says what it does not do.
- Japanese, German and Spanish cover 987 more strings.
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/74 detections for the DMG, SHA-256 `fef9e4fa19752da22e47d177ec0aa108094f41fa9d6d4cf86a58f3f9243ce503`.

## New in 2026.1225_003

- **Console VFD and controls.** The AF spectrum, signal meter and clocks keep stable widths. Wider windows can add a live passband, an audio or modulation scope, propagation readings or a VFO B display. The three control rows bring receive profiles alongside tuning and decoding.
- **Navigation and Settings.** Find settings in the resizable sidebar, recall station presets and bookmarks from the console, and use Shack Layouts to restore tool windows and their positions.
- **Decoder windows and Light mode.** Decoder start states and telemetry use consistent displays, log and image shortcuts go to the associated folder settings, and Light mode improves contrast across status labels and controls.
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/74 detections for the DMG, SHA-256 `858d7633ec9a16f91e784b0c4c93f46913ce1bc6994ab73322708d5d2b3aabed`.

## New in 2026.1225_001

- **VFD display components.** Added smoked glass, fine-slat meters, annunciators and a segmented band analyzer for the console redesign. The VFD Phosphor setting is available in View ▸ Appearance, General Settings and ⌘K.
- **Console Layout A.** Grouped both VFOs, audio spectrum, calibrated receive and RF meters, and both clocks under smoked glass. The tuning deck has a Quick Decode row and the panadapter has its own action bar that wraps at larger interface sizes. Panel switches and telemetry share one bottom dock. Receiver DSP settings use tabs, and the Transmitter bank uses a matching display bezel.
- **TX Meters.** Paired the fine-slat gain and RF meters with the modulation scope and the eight-band pre-limiter analyzer. The TX status stays visible while scrolling, and Processing Detail expands on demand. The window follows the active palette.
- **Sister instruments.** Added recessed VFD displays to Multimeter, TX Controls, Sub Receiver, Input Mixer, RX EQ, and Media Deck. TX Audio Chain now shows stage activity and readable device names with one native horizontal scrollbar. Large Readout adds an optional VFD face alongside its two high-contrast faces.
- **PTT turnaround.** Protocol 1 cancels a press released before the first MOX frame. Fixed-size program sources use their own startup buffer after a switch from a large-block microphone. Flex releases the host receive mute after the radio confirms receive and the existing 20 ms guard elapses. A fresh press after RF drop discards any residual I/Q from the previous over.
- **Wave Editor.** Microphone and TX Monitor recordings follow the configured Recordings folder. Closing the window cancels a pending microphone start. A disconnected receiver or disarmed TX Monitor shows why recording cannot start, and STOP rejects late audio from the old take. Takes started in the same second get separate filenames.
- **Moon & Sun.** The minimum elevation, distant grid and optical refraction settings are restored with Display and appearance, including when imported from an older backup.
- **Regression tests.** Audio output tests wait for the fallback start notification. HermitLink tests check the reconnect refusal when the goodbye is lost, including when the connection closes before it arrives.
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/74 detections for the DMG, SHA-256 `74ba42015d8ae3f4d588cef44c29e71d93328046a8279f5d39a84d8f5b126c6e`.

## New in 2026.1224_001

- **TX voice effects.** Off and 0% both remove the voice effect and its additional filter. The FX BYPASS latch fades out the filtered effect and clears its delay and reverb history, so re-enabling it starts with fresh audio.
- **AM stereo and Digital.** C-QUAM keeps both channels in the same processing block. A bypassed voice effect preserves the matched difference channel. Digital uses the mono mix and skips the saved roger beep.
- **Transmit protection.** The ANAN Protocol 2 link checks hardware TX INHIBIT again before keying and accepts pacing credit only from complete microphone datagrams with an active TX intent. The drive control checks calibration and transverter limits independently, and IQ history rebuilds wait for the transmit tail to finish.
- **Station control.** A refused serial footswitch request releases its pre-keyed output. During an accepted transmission, the serial TX output follows the coordinator through the RF tail. TCP keepalives let rigctl detect a vanished LAN client and release its TX request.
- **Program sources and Flex.** The TX file player discards stale reads and end-of-file notifications when playback changes. Flex reports a cancelled TX preparation to the coordinator and clears the request if its radio session fails.
- **TX processing cost.** AM, FM, DSB and idle processing keep Hilbert history without calculating unused quadrature samples. Deferred data-mode changes wait for audio ownership to clear before enumerating devices.
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/74 detections for the DMG, SHA-256 `178925843d2003854abf1199cca0c21880b02022654b81a1d86912d428029f4c`.

## New in 2026.1222_001

- **I/Q server for other SDR programs (#746).** Settings › CAT › I/Q server opens an rtl_tcp-compatible listener (port 1234, off by default) so SDR++, GQRX, SDRangel and similar programs can take samples from the radio HermitSDR is connected to. They receive the span the receiver is already sampling as 8-bit I/Q; each program can move its own view inside that span and choose its own sample rate (48 kS/s – 3.2 MS/s), and cannot retune the radio, change its settings or transmit. A fixed output gain sets which 48 dB of the signal the 8-bit samples carry, with peak-level and clipped-sample readouts. 127.0.0.1 unless other machines are allowed, then private-network addresses only; up to four programs, and a slow one loses counted blocks without delaying the receiver. Listens only while a radio streams or a recording plays, never while a shared KiwiSDR is the source. Tested against HermitSDR's own rtl_tcp receiver over loopback; not yet tried with any outside program, and the 30 dB default gain is a first guess.
- **ADS-B network output for map programs (#733).** `Network Output…` in the ADS-B window serves every Mode S frame that passed its check to map programs such as tar1090 / readsb and Virtual Radar Server, in Beast binary (default) or AVR text, from a TCP server on this Mac (port 30005, configurable). Off by default; this Mac only unless Allow LAN is on, and then only callers on a private network are accepted. Up to 8 programs; a program that reads too slowly misses frames, which are counted, and never holds up the decoder. The window shows programs connected, frames sent and frames missed. The Beast timestamp follows the frame's place in the sample stream on this Mac's clock and the signal level is relative to the receiver's full scale: neither is calibrated, so the output is not suitable for multilateration. Nothing is uploaded; there is no feed to any outside service. Tested over loopback; not yet checked with a map program.
- **Follow WSJT-X, JTDX or MSHV (#731).** Settings ▸ Station ▸ Logger broadcasts has a new, off-by-default listener for the UDP messages an outside digital-mode program sends (127.0.0.1:2237, or a multicast group shared with GridTracker or JTAlert). That program's Rx and Tx offsets are drawn on the panadapter at its dial frequency plus the offset, with the mode's width, its name, and whether Tx is enabled or sending; they disappear 45 seconds after its heartbeats stop. Its decodes become yellow callsign labels, Stations Heard entries and Needed DX sightings (not while HermitSDR decodes the same mode itself, and never forwarded to PSK Reporter). Behind a separate switch, the contacts it logs are added to the QSO log through the ADIF importer, once each. Listen only: HermitSDR never sends that program anything, and nothing received can tune or key. Shorter JTDX / MSHV messages, truncated datagrams, newer schemas and unknown message types are tolerated. Not yet run against WSJT-X, JTDX or MSHV themselves.
- **Meter Panels (#749, Station menu).** A window of readings you choose from 31 the app already measures (S-meter, noise floor, SNR, ADC overload, PA temperature and current, station amplifier power and SWR, processor, frame time, packet counts, Kp and more), each shown as an LED bar, an analog needle with peak hold, big digits or a one-minute trace. Arrange them in a grid with Move and Remove buttons, and save named layouts; Receive, Station health and Transmit monitor are built in. Transmit readings are display only, and a reading the connected radio does not provide says so instead of showing a number. Layouts are included in the Workspaces section of settings backup and restore. The four meter styles were drawn off screen in five palettes; the window itself has not been opened on screen or run against a radio.
- **Moon & Sun (#748, first milestone, `Radio ▸ Moon & Sun`).** Azimuth, elevation, right ascension, declination and distance of the Moon and the Sun from the station's grid locator, once a second; the Moon drawn with its phase and the tilt of its bright edge as it stands in your sky; a sky plot and elevation curves for the UTC day; the next rise, highest point and set; and the next stretch with the Moon above an elevation you choose. For Earth–Moon–Earth listening it gives, for the frequency on the dial, the Doppler shift of your own echo and of another station's signal (from its locator) with Copy buttons, the echo delay, the range rate and the extra path loss from the Moon's distance. Computed on this Mac from Meeus, *Astronomical Algorithms*; checked against JPL Horizons (Moon within 0.01°, Sun within 0.02°, own-echo Doppler within 1.4 Hz at 1296 MHz) and U.S. Naval Observatory rise and set tables (to the printed minute). It reads the dial and never tunes the receiver, turns a rotator or transmits. Not included yet: sky noise behind the Moon, Doppler tracking, rotator pointing and the Sun-noise helper. Not yet seen on screen.
- **FT8 / FT4 decodes: the list follows the newest decode again (#758, reported by N4EAC).** When a whole cycle of decodes arrived at once, or the first cycle was taller than the panel, the list stopped following and had to be scrolled by hand. It now stays on the newest decode until you scroll away from it, and follows again when you scroll back to the end. The same rule now serves the CW, RTTY and other decoder text windows. Checked with package tests on the scroll positions SwiftUI was measured to report, and with a test harness; not checked in the running app.
- **Audio device menus no longer list HermitSDR's own internal devices (#759).** A `CADefaultDeviceAggregate-…` entry, which Core Audio makes inside the app and Audio MIDI Setup never shows, appeared as an output with the aggregate warning. Such devices, and the Media Deck's private capture device, are left out of every output and input menu. A saved output that pointed at one goes back to System default. Tested with device descriptions only; not checked against a live device of that kind.
- **Web console: the operator's Kick stays final even when the goodbye never reaches the browser (#573).** The page saw only a lost connection and reconnected by itself. The Mac now refuses that one return, saying it was kicked, as it already did for the iPad companion; pressing Connect still gets back in with one press. Checked against the real server on loopback with the goodbye thrown away on purpose, and the page's decision run in the package tests; not checked in a browser over a real network.
- **Clips window: clips stay listed after the Clips folder is changed (#573).** Clips saved in a folder you chose and later left dropped off the list at the next start. The window now keeps its own list with each clip's full path. A clip whose file is deleted, moved or on a disk that is not connected stays listed as "File not found" and can be removed from the list. Clips an earlier version saved in a folder already left before this update are not found again by themselves. Not checked on screen.
- **ORBCOMM beacon rows count each packet once (#573).** A row's frame count ran three to four times high because each of the monitor's four sample phases reported the same packet. The row now also shows the frame type, channel number and minor-frame number of the newest packet instead of the first one heard. The frame layout is still assumed and has not been confirmed off the air.
- **PSK browser: a line no longer gains a character when its station stops (#573).** The character that straddled the end of an over could pass as "weaker but still coherent" and was printed (seen as one stray letter on a strong BPSK31 line beside a weak neighbour). Such a character is now held back and dropped. First text is no later than before. Generated signals only.
- **Meteor Echoes and Carrier Doppler Log start again after a relaunch (#739, #741).** If either is on when HermitSDR closes, it starts by itself at the next launch as soon as a radio is connected and receiving, shows a notice, and says so in its window; "Do Not Resume" declines. A settings backup never starts or stops either one.
- **Meteor Echoes does not count a recording (#739).** While an IQ recording or Demo Mode plays, counting pauses: nothing is added to the events, hourly counts, charts, exports or the event log, and the time is not counted as observed.
- **Carrier Doppler Log pauses while the time machine is behind (#741)**, as it already did during a file replay: one "replay" line, then a gap.
- New guides `docs/IQServer.md`, `docs/MeterPanels.md` and `docs/MoonSun.md`; `docs/ADSB.md` has a "Network output" section and `docs/LoggerBroadcasts.md` a "Following WSJT-X, JTDX or MSHV" section; `docs/RtlTcp.md` links to the I/Q server guide.
- `docs/ControlAPI.md` § 5.5 (the one refusal after a Kick includes web console sessions), `docs/WebConsole.md`, `docs/Clips.md`, `docs/FileSaveLocations.md`, `docs/LRPT.md`, `docs/PSKBrowser.md`, `docs/MeteorEchoes.md` and `docs/CarrierDopplerLog.md` describe the fixes above, including what was and was not tested.
- The interface text added in this release is translated into Japanese, German and Spanish.
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/74 detections for the DMG, SHA-256 `22aa25a2269cc3fe5be82a16a4a3b3a81db9fbfdcdb51ddeab2b2a31fb3e4c77`.

## New in 2026.1219_001

- **RDF Session: an estimated transmitter location ([docs](docs/RDFSession.md)).** Switch on **Transmitter estimate** above the map and a path-loss model of your strength points shades the 50 % and 90 % areas and, when the drive's geometry allows, marks a best estimate. It is a model estimate, never a fix: it draws nothing below 8 places and withholds the pin on one straight road. Optional voice guidance toward the estimate, and a GeoJSON export. Off by default. Checked on generated drives only.
- **Heard by: your worked stations on the globe ([docs](docs/HeardBy.md)).** A Heard by / Worked / Both switch adds the stations in your logbook as squares beside the round reception reports, by locator or by the callsign's country.
- **PSK browser: QPSK, and a wide span ([docs](docs/PSKBrowser.md)).** QPSK31 / 63 / 125 signals are listed and copied beside BPSK. **Wide span** decodes PSK across the sampled span, not only the audio passband (sample rates that are a multiple of 12 kHz). First BPSK text on a new signal appears about a second later than before.
- **New: Carrier Doppler Log ([docs](docs/CarrierDopplerLog.md)).** Decode ▸ Signal Analysis. Logs the apparent frequency offset and level of WWV / WWVH, CHU or any steady carrier once a second, with plots against UTC and a CSV. Never tunes the radio. The absolute figure is only as good as the radio's frequency reference.
- **New: Meteor Echoes counter ([docs](docs/MeteorEchoes.md)).** Decode ▸ Signal Analysis. With the receiver parked on a distant carrier it counts short reflections per hour, with a day chart, a month grid and CSV export. Aircraft reflections, clicks and steady carriers are listed, not counted.
- **Interface scale for low vision.** Settings ▸ General ▸ Accessibility: 100 / 115 / 130 / 150 %. Enlarges text, controls, the frequency dial and panadapter labels in every window. Not yet looked at on screen above 100 %.
- **NAVDAT.** Reads 16-QAM and 64-QAM head frames and joins packets across head frames that follow one another. The ITU text does not define the frames in between, so a normal broadcast is still read only in part.
- **ORBCOMM: Doppler correction** for the channel of the pass you Track in the Satellite Pass Planner.
- **File Save Locations:** Clips and Signal History can be given a folder; tips no longer name a fixed recordings folder. **GPS:** GLL and VTG sentences are read.
- **Ask the Crab** knows the next signal / previous signal / read the band commands.
- **Fixes.** Soniox, Discord voice and OBS connections: a cancelled connection is always closed, a server that never answers is given up on, and an OBS that vanishes shows as disconnected. Time signals (MSF, DCF77, JJY): a minute that decodes with a wrong time is no longer shown once a time is confirmed. A companion app that was kicked no longer comes back by itself. The spectrum stage is about 6 % cheaper.
- Everything here was checked with automated tests, generated signals and off-screen pictures. None of it has yet been tried on a radio or looked at in the running app.
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/73 detections for the DMG, SHA-256 `52676b7546f133d810f2d074b1e3636792c749e78b7f881011346a9ab652d478`.

## New in 2026.1218_002

- **After an in-app update, the new version reopens itself the normal way.** Right after an update, macOS could refuse permissions you had already given: Go Live failed with "The user declined TCCs for application, window, display capture", or the microphone was silent. Quitting and reopening the app cured it. Now, about three seconds after an update starts the new version, it quits and macOS opens it again as it would from the Dock, so you will see the window appear, close and appear again. The fix is in the version being installed, so it first acts on the update **to** this release. Not yet checked with a real in-app update followed by Go Live or a microphone test.
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/73 detections for the DMG, SHA-256 `10bc5f33e146711e480d1ccc1c6b9fb0d76108a51ec121928c6eb4ba99e8fc8a`.

## New in 2026.1218_001

- **Heard by: a globe of where you were heard.** The Heard-by panel has a new Summary / Globe switch. Globe shows the stations that reported receiving you on a globe centred on your own station, each with a great-circle path from you, coloured by band or by signal report, with the night side shaded and the land outline the app already carries. Drag to turn it, pinch or use the magnifier buttons to zoom, point at a station for its callsign, band, report, age, distance and locator, and click to keep that box. It shows the same reports as the list (the "Show the last" time window) and makes no request of its own. Checked by: 22 package tests of the geometry (projection and its inverse, far-side hiding, paths cut at the edge of the globe, land and night outlines, city-pair distances), and the drawing itself rendered off-screen with 33 made-up reports and looked at as pictures from eight viewpoints. NOT checked: the globe has not been seen inside the running app, so dragging, the coasting after a flick, pinch zoom, the hover box, the layout in the panel and VoiceOver are compiled but untried; no real PSK Reporter data was used. The panel has only a time-window filter today, so there is no band or source filter for the globe to follow.
- **NAVDAT: the LDPC error correction is applied to a locked head frame (#573).** After Listen locks, the 4-QAM data of that frame goes through the LDPC code printed for its mode and bandwidth in ITU-R M.2058-2 (with the printed zero padding and puncturing), the energy dispersal is removed, and in mode A at 10 kHz the packet CRC is checked. The status line says how far it got: not read for this mode, LDPC did not converge, LDPC decoded, packet check failed, or message received. A general-broadcast message is listed and its text shown only when every packet passed its CRC and none is missing; data that fails a check is never shown as text. The code rate is not read from the signal's own header (MIS): 0.5 is tried, then 0.75. Checked against generated signals only, not against an off-air transmission: the test transmitter was written from the same reading of the recommendation as the receiver, so the tests prove the two agree with each other and survive noise (6 dB SNR in 12 kHz at rate 0.5, 10 dB at 0.75) and a frequency offset, not that a real station decodes. Four things the recommendation does not print are assumptions (the order coded bits fill the cells, when the energy-dispersal register restarts, bit order in a byte, the CRC preset); if one is wrong a real signal will show "LDPC did not converge" or "packet check failed", not wrong text. Limits: only head frames are read, so a message must fit one packet in a head frame; a configuration whose packet spans several frames (everything but mode A at 10 kHz) gives "LDPC decoded" and no text; mode C at 3, 5 and 10 kHz, mode B at 5 kHz rate 0.75, 16-QAM and 64-QAM are not read. The window itself was compiled, NOT looked at. ([NAVDAT](docs/DigitalModes-Window.md))
- **IQ Analyser: the picture of a recording is saved.** Opening the same recording again, on the same day or another, shows its picture at once without reading the samples; so does *Whole File* after *Visible Time*. The status line then ends in "saved picture". A saved picture is used only while every file of the recording (each part of a split recording, both files of a SigMF pair) keeps its path, size and modification time and the FFT size is the same; otherwise the recording is read again. Pictures live in `~/Library/Caches/HermitSDR/IQAnalyser` (never beside the recording), 4 to 16 MB each, 256 MB at most, the one used longest ago removed first; a damaged saved file is discarded and rebuilt. Checked with package tests on generated recordings: a saved picture equals a fresh build cell for cell, and 16 kinds of damaged or foreign files are refused. With a 6 GB test file of silence the first picture took 0.9 s to build and 0.003 s to bring back; that file is sparse, so a real recording builds slower and gains more. Not checked: the window on screen, and any real recording.
- **IQ Analyser: Rescan.** A new button beside *Whole File* reads the whole recording again and replaces the saved picture. Checked through the window's model in package tests, not on screen.
- **Performance window: display frame time.** Station ▸ Performance now shows, for the main panadapter, the frames per second, the average and worst time between drawn frames over the last second, and the average and worst processor time of the draw call. The counters cost about 0.025 µs per frame (measured in a test) and add no allocation or lock to the draw path. Checked with package tests on a made-up clock; the readout itself has not been seen in the running app.
- **RDF Session: the GPS line names the satellite systems in use.** With a fix it ends with, for example, `GPS + GLONASS`; while searching it says how many satellites are in view. Both come from the receiver's GSA and GSV sentences; a receiver that sends neither shows the line as before. Checked with generated sentences only.
- **File Save Locations: a Super Skimmer log.** The Super Skimmer window has a LOG FILE chip, and Settings ▸ File Save Locations a block for it. Off until you switch it on. Each FT8 decode from a monitor receiver is one CSV line: time, monitor number, band, frequency, S/N, call, grid and the message, in `Super Skimmer` under the master folder, with the same new-file, keep, size and compress choices as the other logs. The file follows the window: a station heard again in a later slot is a new line; only a message handed over twice for the same slot of the same monitor is written once. Checked by automated tests of the columns and of the repeat rule; not yet written from a live ANAN. See `docs/FileSaveLocations.md` (#573).
- **File Save Locations: choose where recordings, received images, waterfall captures and the FT8 heard list are saved.** Settings ▸ File Save Locations has a new part, "Recordings, pictures and exports". Each kind shows its folder and offers Usual folder (where it has always gone, and still the default for everybody), Master folder (its own subfolder of the master folder, which it follows if you change that later), and Choose… for a folder of your own, plus Show in Finder. Only new files are affected: nothing already saved is moved, renamed or deleted, and these files are never pruned, compressed or capped. Recordings covers IQ and audio recordings, gated and scheduled recordings, the saved IQ buffer and excerpts, the Wave Editor's receive recordings and the second receiver's. If a folder you chose is missing or cannot be written to, the save fails with a message naming the folder and the pane shows it in red; the file is not quietly saved somewhere else. Checked by automated tests on a temporary folder; the pane was compiled but not looked at on screen, and the running app has not yet saved a file into a folder chosen there (#573).
- **IQ Analyser: Whole File no longer reads the file when nothing changed.** It used to build the picture again every time; it now shows the saved one. Use *Rescan* to force a new read. *Visible Time* pictures are built each time and are not saved.
- **Waterfall: less display-thread work per spectrum row.** Packing a row for the GPU fell from 4.45 µs to 0.87 µs, and the peak-hold and ghost traces from 13.6 µs to 0.76 µs, per 8192-bin row on an M-series Mac. Measured in a release-build test, not in the running app; the picture is unchanged (the new code matches the old loops bit for bit in a test, including NaN and out-of-range bins).
- **Receive: cheaper decimation.** The filter-and-halve stages between the radio's sample rate and the 12 kHz audio rate copy each sample once instead of twice. The whole cascade for one 5 ms block fell from 1.82 µs to 1.59 µs at 96 kHz, 7.58 µs to 6.71 µs at 384 kHz and 30.2 µs to 27.7 µs at 1536 kHz, measured in a release-build test, not in the running app. The filter output is bit-identical to the previous code in a test.
- **Receive: cheaper spectrum framing.** Each FFT frame is windowed straight out of the input queue instead of being copied out first, and each waterfall row is built once instead of copied and overwritten. One 5 ms block of spectrum work fell from 2.49 µs to 2.26 µs at 96 kHz and from 7.57 µs to 7.13 µs at 384 kHz (measured in a release-build test, not in the running app); at 1536 kHz the difference was inside the run-to-run noise and is not claimed. Spectrum rows and the measurement power frames are bit-identical to the previous code in a test.
- **Receive: what the two receive changes add up to.** The whole receive chain for one 5 ms block fell from 24.0 µs to 22.8 µs at 384 kHz, 46.0 µs to 43.6 µs at 768 kHz and 88.8 µs to 84.7 µs at 1536 kHz (about 5 %; mean processor time in the existing real-time benchmark, old and new builds run alternately six times). That is already well under 2 % of one processor core, so do not expect a visible change in Activity Monitor. Nothing was measured in the running app.
- **RDF Session: the satellite count covers all systems.** When the receiver lists more satellites in use across two or more systems than its GGA sentence counts (some count GPS only, or stop at 12), the larger number is shown and saved in `gps_satellites`. A satellite is counted once however often it is listed. A GPS-only receiver gives the same numbers as before. Checked with generated sentences, with and without the NMEA 4.10 system and signal numbers; not tried with a receiver that reports more than GPS.
- **Show Recordings Folder and the panels that open a recording start in the recordings folder chosen in Settings.** With no choice made they open where they always did. Compiled, not tried in the app.
- **Gated Recordings lists sessions from the chosen recordings folder and the usual one.** Sessions recorded before a change of folder stay in the list. Compiled, not tried in the app.
- **Received Images keeps the rows of pictures whose whole folder is missing.** A picture's row was dropped at launch when its file could not be found; that now happens only when the folder is there and the file is not, so an unplugged disk no longer empties the list. The existing library tests pass; not tried with a real unplugged disk.
- **A settings file from another Mac does not change where this Mac saves recordings, pictures and exports.** Covered by an automated test.
- **File Save Locations: what keeps its present folder.** Clips, the Signal History log, QRSS captures, the Wave Editor's microphone and transmit-monitor recordings, Airchecks and TX Telemetry keep their present folders. Tips and captions elsewhere still name `~/Documents/HermitSDR Recordings`. Satellite pass captures are IQ recordings and follow the Recordings choice.
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/73 detections for the DMG, SHA-256 `5ed057a7a460d26fc7a6985463e0685940009fafc9c586c7873505b7f65b8f42`.

## New in 2026.1217_001

- **RDF Session: spoken alerts for measuring.** During a signal hunt a voice says when the signal is too strong for the receiver, when the receiver is off the target frequency or lost, and when it is measuring again. One switch, **Spoken alerts**, covers these and the GPS alerts.
- **RDF Session: new sessions record automatically.** Capture starts as **Automatic · signal on the air**. Before, it was **Sample here button**, which saves nothing until you press it.
- **RDF Session: gain changes keep the map together.** Points stay in view and the direction hint goes on after a change of RF gain or attenuation that the dBm meter corrects for, after the radio reconnects, and after you return to earlier settings.
- **RDF Session: file names.** A new session is named with its date and time, and ends in one `.hrdf` instead of two.
- **RDF Session: a Bluetooth GPS reconnects by itself ([docs](docs/RDFSession.md#bluetooth--serial-gps-dual-xgps150a)).** HermitSDR now talks to a paired receiver directly instead of through the serial port macOS makes for it, and keeps it connected from **Connect GPS** until **Disconnect GPS**, whether or not a session is recording. macOS asks once whether HermitSDR may use Bluetooth; if you refuse, the old way is used.
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/73 detections for the DMG, SHA-256 `c30f89fc6f91fc8a54251e6782dc93c30fdf75d0bf278c628e8b4383bb972a5d`.

## New in 2026.1216_002

- **RDF Session: GPS position in large digits ([docs](docs/RDFSession.md#gps-position-read-out)).** With a GPS as the position source, the top of the window shows latitude, longitude and the number of satellites in seven-segment digits, in the full view and in Field view. The digits go blank, with the reason, when there is no fresh fix.
- **RDF Session: speed and heading.** They stand beside the position, in mph or km/h by the Mac's region. Heading is blank when you are not moving.
- **RDF Session: GPS fix quality.** Each point keeps the satellite count and HDOP. Points with a weak fix are marked in the list, in the details and in the exports. They still count on the map.
- **RDF Session: GPX and KML export.** **Export…** saves the map points and the roads driven for GPS programs and Google Earth.
- **RDF Session: GPS alerts.** While recording, a spoken warning says when the GPS is lost and when it is back. On by default; switch it off with **GPS alerts** in Field view, or in the **Session** box. Silent while you transmit voice.
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/73 detections for the DMG, SHA-256 `888d17c14601aef5b46878b446ce437a67fc19f4fdc3522d24c7f5f59ec08827`.

## New in 2026.1216_001

- **Help button in tool windows.** Tool and decoder windows have a **?** in the title bar that opens the manual at that tool's section.
- **Panadapter ruler.** Shift-drag across the spectrum or waterfall to measure a signal's width. It never tunes, and the figure stays for a few seconds.
- **Waterfall scroll-back length.** Choose how far back the waterfall goes, with the time and memory each choice needs, in **View ▸ Waterfall** and the Performance window. The default is unchanged.
- **DCS code readout.** The FM controls show the last DCS code heard and its equivalent codes, and **Use for DCS Squelch** sets the receiver's squelch to it. Transmit settings are not touched.
- **IQ Analyser opens recordings split over several files ([docs](docs/IQAnalyser.md)).** Gaps and overlaps are marked, and files that do not belong together are refused with the reason.
- **Packet: IL2P at 9600 Bd (#591, [docs](docs/DigitalModes-Window.md)).** IL2P packets are decoded beside ordinary 9600 Bd packet, in either polarity, in Digital Modes, recordings and the KISS port. Receive only; checked with generated signals.
- **Custom contest.** Set your own serial or fixed-text exchange, bands, modes, duplicate rule, points and multiplier for a contest HermitSDR does not know.
- **Decoder logs: compression and a size limit.** Older decoder logs can be compressed, and the total size can be capped so the oldest are deleted first. Both are off by default, and a preview shows what would change before you agree.
- **Bookmarks: up to four on-air times each**, with text saying whether the station is on now or when it is next on. The CSV export includes the schedule. If an older version of HermitSDR edits the bookmark, it keeps only the first time.
- **Bookmark Scanner: hit table.** The activity list can be shown as a sortable table with count, highest and lowest level and when each was last heard. Search Scan's table now sorts too. Both copy as CSV, and a double-click tunes.
- **Airspy HF+: coverage notice.** The spectrum says so when you tune between 31 and 64 MHz, where the receiver has no coverage.
- **Receiver Compare: the radio's own audio output matches the Mac.** It plays the selected receiver with the same delay; before, it played the local receiver undelayed.
- Bookmark labels no longer work out their schedules again on every redraw while you pan.
- Shift-click close to the VFO line now snaps to the channel raster, as it does elsewhere on the spectrum.
- Japanese, German and Spanish text for the new strings. Not reviewed by native speakers.
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/73 detections for the DMG, SHA-256 `01ee011637d93313175d6144a9edf236d08cd9e56f60aca2bee4fbfec3e7f425`.

## New in 2026.1215_001

- **VoiceOver on the receive console (#560, [guide](docs/VoiceOver.md)).** The dial, panadapter, filter, notches, meters and lists have names, spoken values and up/down control, and picture buttons on the receive side are named. The guide says what works and what still needs a pointer. It has not been tried by a blind operator yet; reports are very welcome.
- **Tuning aids by ear (#560).** Two tones for receiving: an S-meter peaking tone and a zero-beat cue for CW, AM, SAM and DSB. Switch them on in **Radio ▸ Speak**, ⌘K, Settings or with a key you assign. They are off at every launch, play on this Mac's output only, and are silent while transmitting.
- **Status read-outs in Morse (#560).** Settings offers voice or Morse for the spoken status, with speed and pitch.
- **Large Readout (#560).** **Radio ▸ Large Readout** shows the frequency, mode, filter and S-meter in figures that fill the window.
- **Display settings (#560, [docs](docs/Accessibility.md)).** HermitSDR follows Increase Contrast and Reduce Transparency, and underlines the lit band, mode and filter keys when colour alone is not enough.
- **Ask the Crab by mesh (#156, [docs](docs/Meshtastic.md)).** Meshtastic nodes you list can send the crab a direct question and get a one-text answer from receiver reports. It cannot tune, transmit, change settings or give your location. Off by default.
- **Meshtastic inbox (#156).** The last 500 texts for up to 30 days, with the choice to keep monitoring after the window closes and to save the inbox on this Mac.
- **Meshtastic on the map, waterfall and OBS overlay (#156).** Nodes that report a position can be shown on Stations Heard, and texts sent to everyone on the primary channel can run on the waterfall and the overlay. All are off by default; direct messages and other channels are never shown.
- **Station grid from a Meshtastic node (#156)**, after you confirm it.
- **Station Devices: 4O3A Antenna Genius (#478, [docs](docs/AntennaGenius.md)).** Shows both radio ports, antenna names and AUTO, and selects an antenna with a click. It can also pick the antenna for each band when the radio changes band, with a separate receive antenna if you want one; that is off by default, and HermitSDR does not switch while it is transmitting. A demo switch lets you try the panel without hardware.
- **IQ Analyser opens WAV I/Q and SigMF files ([docs](docs/IQAnalyser.md))** as well as `.hiq`, and a recording without a start time can be given one. The file is not changed.
- **MIDI: multi-function encoder.** One encoder can tune, or set AF volume, filter width, RIT, RF gain, squelch or sub-receiver volume, and a button moves to the next job. A mapping file that uses this cannot be opened by older versions.
- **Contest Calendar says why an event was left out.** Click the count to see each event and the reason.
- **Ask the Crab** can set the DSC profile: automatic, HF or VHF.
- **Decoder windows: one prominent start control.** The control that starts a decoder is now a filled button, amber until it is decoding and green while it is, drawn the same way in every decoder window. The symbol changes too, so colour is not the only cue.
- **PSK signal browser: PSK31 signals close together get a line each (#573, [docs](docs/PSKBrowser.md#limits)).** Two signals nearer than about 60 Hz used to be listed as one, or not at all. On generated signals, equal pairs now separate from 40 Hz apart. Not tried on real signals yet.
- **Value pop-up for more settings.** When a controller changes a receive setting whose control is not on screen, the new value shows for two seconds.
- **Stations Heard:** point at an aircraft to see its route; click to keep it.
- **Receiver Compare** follows the RF frequency through a transverter.
- Japanese, German and Spanish text for 435 new strings, including Cloud Router, Receiver Compare, NAVTEX and NAVDAT status text that was English only. Not reviewed by native speakers.
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/73 detections for the DMG, SHA-256 `27523b145d8d200c72e84c7f6bd999d88088e0f43e3b109636d2503e82a9c89c`.

## New in 2026.1213_001

- **RDF Session: step-by-step guide in Field view (#707, `docs/RDFSession.md`).** A strip at the top shows the six steps of a session (**Radio**, **Target**, **Position**, **Record**, **Measure**, **Review**) with a tick on each one done, and one sentence saying what to do next. While recording it warns in orange when the radio stops reporting a level, when the GPS has no fresh position, or when a hunt is running with no GPS, so points saved with no place on the map are no longer a surprise found in the list. **Guide** in the title row hides it.
- **RDF Session: Help (#707).** A **Help** button opens a page in plain words: what the session does, what you need, the steps, how to read the screen and the map, what to check when something looks wrong, what the map cannot tell you, and where the files go, with a link to the public guide. It is ordinary text, so it can be read by touch where hover text cannot.
- **RDF Session: GPS line in Field view (#707).** A status light (green ready, orange no fresh position, red not connected or failed, gray no GPS), the kind of receiver and its name (for example "Dual XGPS (Bluetooth) · XGPS150-1A2B3C"), and what it reports (satellites, fix). Beside it are the controls that used to need the setup column: **Position from**, the GPS receiver's port, **Connect GPS** / **Disconnect GPS**, and for a typed position the latitude, longitude and **Place pin**.
- **RDF Session: direction coach (#709, `docs/RDFSession.md`).** During a hunt, Field view shows a north-up compass with an orange arrow pointing where the saved points have been getting stronger, and one large instruction beside it such as **Head west.** When the GPS reports a direction of travel (moving faster than about 7 km/h) the instruction says which way to turn: **Keep going west.**, **Turn left, head west.**, **Turn right, head west.** or **Turn around, head west.**, and a small marker on the compass rim shows the way you are driving. When the level is falling and no direction is known, it points back to the strongest point so far. The arrow is pale and the instruction starts **Weak hint.** when the evidence is thin. It is the same estimate as the existing direction hint: a suggestion for where to drive next, not a bearing to the transmitter.
- **RDF Session: Voice (#709).** A **Voice** checkbox under the compass speaks the instruction when it changes, no more often than every ten seconds, and again once a minute while it stays the same. Off by default; the choice is remembered. It uses the Mac's system voice on the Mac's sound output and goes through the spoken-status guard, so it stays silent while transmitting or while App audio is the armed transmit source.
- **RDF Session: Field view no longer scrolls as a page (#707).** The map takes all the room under the pinned controls. The map settings moved behind **Map options…**, with **Follow GPS** and **Strongest sample** kept beside it; the list of points and the details of the selected one are behind **Details**. **Play history** shows when a session is open and not recording.
- **RDF Session: during a hunt the speaker tag, antenna setup label and note are folded behind Tags and notes (#707).** The note for the next observation can now be typed in Field view.
- Japanese, German and Spanish text for the 111 new strings. Not reviewed by a native speaker.
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/73 detections for the DMG, SHA-256 `7655c1e189b7cb077c0e7dd69a86836a342680ec692fd8b32b7f16054bab8d27`.

## New in 2026.1212_002

- **RDF Session: direction hint.** Field view says which way the signal has been getting stronger, and the map draws it as an arrow. A suggestion for where to drive next, not a bearing to the transmitter.
- **RDF Session: roads driven.** Every road already covered in the session is highlighted, and saved beside the journal as `<name>.track.csv`.
- **RDF Session: MassGIS streets and aerial photos** as map backgrounds (Massachusetts only), kept for use without internet once seen.
- **RDF Session: zoom buttons on every map**; the plain and MassGIS maps can be dragged.
- Japanese, German and Spanish text for the signal hunt.
- Checked with automated tests and a rendered window; not yet tried on the road.
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/73 detections for the DMG, SHA-256 `b498c8cbdc8340601d098087920dcedbdcf125fb9e2b48caa9e894f84275e039`.

## New in 2026.1212_001

- **RDF Session: Signal hunt.** Tune to a nearby signal, choose **Signal hunt setup (automatic)**, start a session and drive: while the signal is on the air its level is averaged and saved by itself as a map point with the GPS position, dB, dB over noise and S-meter number.
- **RDF Session: Bluetooth / serial GPS**, for the Dual XGPS150A and other NMEA receivers.
- **RDF Session: levels written on the map**, and **Export ▸ Map points CSV (short)**.
- A GPS that gives no accuracy figure no longer hides dBm points.
- Checked with automated tests only; not yet tried on a radio, on the road or with the XGPS150A.
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/73 detections for the DMG, SHA-256 `428c7d082a24dc7213774b94f21a84599de19a4ab78a0ba367e7c57fbbf1d210`.

## New in 2026.1211_002

- **Main and SUB receiver one in each ear (#690, `docs/SubReceiverDSP.md`).** The VFO popover (split / RIT / XIT, in the main VFO cluster) has two new rows under **Sub vol**. **Stereo** chooses **Mix** (both receivers in both ears, as before, and the default), **Main L · SUB R** or **SUB L · Main R**. **Balance** turns one ear down and never turns anything up; **0** centres it. Each receiver plays in its ear at the level it has in the mix, so a split is never louder than the mix. Sidetone and the transmit monitor stay in the middle. This is for the speakers and headphones only: the recorder, streams, Hermit Remote, TCI and every other audio output keep the mono mix of both receivers. The speakers get the ordinary mix when SUB is off, when SUB has its own output device, on a mono output device, and while broadcast FM plays in stereo or wide audio. While a split is in effect it takes the place of Binaural CW and stereo sidebands, which come back when SUB is turned off or Stereo is set to Mix. Remembered per radio; a profile from an earlier version opens in Mix. Covered by generated tones; not listened to on a radio or headphones and not looked at on screen.
- **Diversity gain and phase remembered per band (#691, `docs/ConcurrentDiversitySUB.md`).** Each amateur band now keeps its own diversity gain and phase in the radio's receive profile, and frequencies outside the bands share one entry. Changing band moves the pad to that band's pair. The pad, **Reset** and **Find null** write the pair of the band you are on. A band never set uses the pair the radio had before, so a profile from an earlier version behaves as it did until you change a band. The gain range is unchanged. A band change made while transmitting does not move the steering; the pair is recalled when the over ends. Covered by tests of the profile and the band logic; not tried on a radio and not looked at on screen.
- **11 m channel keys in the band grid (#692, `docs/BookmarksAndBands.md`).** The grid button beside the Bookmarks star has a new group, **CB 11 m (receive)**, with a key for each of the forty citizens band channels from 26.965 to 27.405 MHz, numbered as the FCC numbers them (so channel 23 is 27.255 MHz, 24 is 27.235 MHz and 25 is 27.245 MHz). Above the keys, channel down and channel up arrows step by channel number and a readout shows the channel the dial is on. A key tunes in AM when you come from another band and keeps your mode inside 11 m. This is for listening only: 11 m was not added to the ham band table, so the band keys, band memory, open-collector outputs, amplifier band follow and transmit policy treat 27 MHz as they did before. The channel table, the stepper and the unchanged band and transmit tables are covered by automated tests; the keys were not looked at on screen or tried on a radio.
- **NCDXF Beacons: Follow one beacon (#692, `docs/NCDXFBeacons.md`).** In **Log ▸ Propagation ▸ NCDXF Beacons**, each beacon's row in the S/N history has a **Follow** button. The receiver is then tuned in CW to the frequency that beacon sends on next: it moves with the beacon through 14.100, 18.110, 21.150, 24.930 and 28.200 MHz at each ten-second slot change and waits on 14.100 MHz between its turns. A strip at the top of the panel shows which beacon is followed and has **Stop**. Following ends when you press Stop, move the dial or change mode, the receiver disconnects, a scanner starts, or the transmitter is armed or keyed; nothing is retuned while transmitting. One beacon is followed at a time. Band-following station outputs switch with each hop, as they do on any band change. The schedule and the stop rules are covered by automated tests with a simulated clock; Follow was not tried on a radio or looked at on screen.
- **Weather Alerts: severe-weather warnings for your location (#688, `docs/WeatherAlerts.md`).** United States only, and off by default. Turn on **Settings › Station › Severe-weather alerts for my location (US only)**; the first time, HermitSDR explains what is sent and asks you to confirm. While it is on, a badge with the event name ("Tornado Warning") appears in the bottom status bar whenever a US National Weather Service alert at or above the severity you chose (Severe unless changed) is running for your station's location. Click it, or open **Log ▸ Propagation ▸ Weather Alerts**, for the list: event, severity, headline, area, and start and end in this Mac's time. A Severe Thunderstorm or Tornado warning adds a reminder to consider disconnecting antennas. What leaves the Mac: the centre of your station grid, rounded to two decimal places (about 1 km), sent to `api.weather.gov` at most every five minutes while the app runs, with the app's name and version; no call sign, frequency or audio. Nothing is sent while the switch is off, without a station grid, or from a location outside the United States, which reads "No coverage for this location". Use a six-character grid: with four characters the position is the centre of a large square. There is no lightning distance (no lightning source has been chosen yet) and no chime. Covered by automated tests on hand-written sample answers; not exercised against a live warning or the live service, and not looked at on screen. It is a convenience, not a warning system.
- **Settings Backup: export, import and snapshots (#686, [docs](docs/SettingsBackup.md)).** **File ▸ Export Settings…** writes one `.hermitsettings` file with your preferences, per-radio profiles, bookmarks, scan banks, workspaces, transmit audio profiles and keyboard, knob, MIDI and Stream Deck mappings. **File ▸ Import Settings…** opens such a file, lists the sections found with a tick box each, the version that wrote it and its date, and restores the ticked sections the next time HermitSDR starts, after saving a snapshot of the settings in use. **File ▸ Settings Snapshots…** keeps named snapshots in the app's support folder, where they survive a reinstall, with Create, Rename, Delete, Restore and Reveal in Finder; the ten newest automatic snapshots are kept. Not in the file, and never restored: passwords, stream keys and tokens (they stay in the Keychain; enter them again on a new Mac), armed state, the transmit policy, SWR protection, amplifier, transverter, serial-line, OC output and calibration settings. Also never restored: Companion Apps, the script run after a contact, the meeting link and stream destinations. A restore never raises the drive, never unmutes the receiver, and can switch opt-ins such as usage reports, weather alerts, spot uploads and Meshtastic confirmations off but never on. Three sections start unticked and are restored only if you tick them: server addresses and remote control (your saved passwords are sent to those addresses), controller mappings (they can bind transmit keys), and settings this version does not know. Transmit audio settings that this version cannot read are left out whole. If HermitSDR does not reach its main window after a restore, the next launch puts the previous settings back. A file from a newer version is refused with the reason. Covered by automated tests on test preferences; the window was not looked at on screen and a file was not carried between two Macs.
- **Tuner Memory: a notebook for a manual antenna tuner (#684, [docs](docs/TunerMemory.md)).** **Station ▸ Control Devices ▸ Tuner Memory** keeps the settings you found for a hand-tuned tuner, per antenna and frequency. Choose an antenna, type what the tuner's three controls read (Input, Output and Inductor, or your own names), add a note and press **Store Current Frequency**. As you tune, the window shows the stored point you are on, or the nearest one and how many kHz it is above or below the dial. **Exact within** sets how close counts as the same point (100 Hz to 10 kHz, 1 kHz to begin with). There are three antennas to begin with; you can rename them, add up to 16 and remove them. Entries can be edited, deleted, exported to CSV and imported from CSV. While you transmit, on a radio that reports SWR, the window shows the same SWR as the header. It controls nothing: no value is sent to a tuner or to the radio, and it never keys. Each station instance keeps its own notebook. The lookup, storing, CSV and saved format are covered by automated tests; the window was not looked at on screen, was not tried beside a real tuner, and the SWR readout was not watched during a transmission.
- **Companion Apps: open your other radio programs from HermitSDR (#689, [docs](docs/CompanionApps.md)).** **Station ▸ Companion Apps ▸ Manage Companion Apps…** keeps a list of applications you run beside HermitSDR, such as a digital-mode program or a logger. Add one with **Add Application…**; it then appears under **Station ▸ Companion Apps**, where choosing it opens it or brings it forward. Tick **Open when HermitSDR starts** to have it opened at launch, in the background and in list order. The arrows change the order. HermitSDR asks macOS to open the application and passes it nothing; it runs no shell command. An application that has been deleted or is on a disk that is not connected is marked missing and is not opened. Nothing is opened that you did not add, and opening at start is skipped after an update restarts the app and in Dev builds. Opening an application together with a receive workspace is not included. Covered by automated tests with a stand-in launcher; no real application was opened during development and the window and menu were not looked at on screen.
- **Captured noise profile: learn your station's noise, then subtract it (#679, `docs/NoiseProfile.md`).** In the **DSP** popover, tune to a clear frequency, choose 3, 5 or 10 s beside **Learn noise** and press **Learn**; the capture is saved as a named profile with its band, mode, filter and date. **Noise reduction (captured profile)** then subtracts that spectrum from the receive audio, with **Strength**, **Floor** and **Smoothing** sliders, and **Rename** and **Delete** for the list. It is a stage of its own ahead of the four existing reducers and can be used with any one of them; it adds 10.7 ms of delay and leaves decoders alone. A profile is used only on the band, in the mode and with the filter it was learned with: anywhere else the stage is bypassed and a status line says why, so a profile from one band is never applied silently on another. **Choose profile by band and mode** selects the newest matching profile when you change band, mode or filter. A capture whose level moves the way a voice, Morse or a static crash does is held back, with **Keep anyway**; a steady carrier cannot be told from noise, so pick a clear spot. The profile holds the noise level as well as its shape, so learn again after changing antenna, preamp, attenuator or RF gain. Works on live signals, the time machine, Band DVR and `.hiq` playback; main receiver only. On generated signals the noise drops 14 dB at the default settings (29 dB at the strongest) while a tone as strong as the noise changes by 0.2 dB. Covered by generated signals; not tried on a radio, not heard, and not looked at on screen. The measurement on the real 40 m recording that the request asked for has not been made.
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/73 detections for the DMG, SHA-256 `b981e71c2b92ae007318c1bd0c257b6ecc878d3470ebb5103811b94e102fec12`.

## New in 2026.1211_001

- **ATSC 1.0 TV: see what a digital TV station carries (#601, [docs](docs/ATSC.md)).** **Decode ▸ ATSC 1.0 TV (8-VSB)** opens a window for North American over-the-air digital television. Pick an RF channel from 2 to 36, press **Tune**, and turn on **Decode ATSC**. The window lists the virtual channels the station carries (for example 4.1 to 4.5), the programs and the video and audio streams in each, a packet count for every PID, and signal diagnostics. **Export CSV** and **Export JSON** save the lists. **Record .ts…** writes the station's transport stream to a file, about 145 MB a minute, and shows the size as it grows; if a write fails the recording stops and the window says why. **Watch** on a channel row, or **Stream UDP** for the whole station, sends the stream to `udp://127.0.0.1:1234` on this Mac only and opens VLC if it is installed; without VLC the window shows the address to open in another player. HermitSDR does not decode the picture or sound itself. It needs a receiver that supplies at least 6 MS/s of raw IQ: an Airspy R2 at 10 MS/s is what it was tried on, the Airspy Mini at 6 MS/s is untested, and SDRplay and RTL-SDR receivers cannot supply enough bandwidth, which the window says when one is connected. Turning Decode ATSC on or off restarts the receiver at the new rate, so audio pauses briefly. Decoding takes roughly one processor core and carries on with the window closed until Decode ATSC is turned off. Receive only. Contributed by rezolytics, who checked it off the air on two Boston stations with an Airspy R2. Not verified by the maintainers: it has not been tried on a radio or looked at on screen here, and the Japanese, German and Spanish text of the window has not been seen in place. The names of stream and service types stay in English.
- **Bookmark Scanner: banks (`docs/BookmarkScanner.md`).** **Radio ▸ Bookmark Scanner** now scans banks of memories. Up to 32 named banks can be saved and ticked on or off together, up to 512 channels in one scan; the window shows which bank's threshold, timing and priority settings are in use (the first ticked bank's). A live deck at the top shows the scan state, the current channel and a signal bar with the threshold marked, with **Stop & Keep** and **Stop & Restore**. **Threshold**, **Hang** and the scan options can be changed while scanning. Locked-out channels are listed behind the lockouts badge and can be released one at a time. The Activity list sorts by **Recent** or **Most active**, counts hits per channel, and has **Tune** when the scan is paused or stopped. Bank editing moved to its own **Edit Banks** tab.
- **Bookmark Scanner: CTCSS and DCS.** An FM or NFM memory can hold a receive DCS code (104 standard codes, normal or inverted) as well as a CTCSS tone. With **Require CTCSS / DCS match** on, which is the default, a carrier without the memory's tone or code does not stop the scan. **Search tone** shows and logs the tone or code heard on channels with open squelch, and **Save tone** stores it in the memory. Save is refused when the memory has transmit encode on with a different tone, and a memory with no encode setting is saved with encode off, so a tone that was only heard is never transmitted by a later recall. DCS is receive only.
- **Bookmark Scanner: FFT pre-screen and priority channel.** On a span of 96 kHz or wider the scanner reads the live spectrum and skips quiet channels inside the span without retuning to them. When the ticked banks fit in 80% of the span, the centre is parked once and only the tuning marker moves; if every channel is quiet the scan waits on the spectrum. The pre-screen is on by default, including for lists saved by earlier versions, and it passes over a channel less than 5 dB above the noise floor of the span whatever the list's threshold is; untick **Use wideband FFT to skip quiet in-span channels** if weak stations are being missed. One memory can be the priority channel, checked every 1 to 60 seconds during dwells and holds.
- **Bookmark Scanner keeps your RF gain.** Scan hops and Restore no longer apply the gain and attenuation saved in each memory, and changing gain during a scan no longer pauses it.
- **CHIRP CSV: receive DCS (`docs/CHIRP.md`).** Import and export carry receive DCS codes and polarity (`DTCS`, and the `Cross` modes `->DTCS`, `Tone->DTCS`, `DTCS->DTCS`). A code outside the standard set is reported and imported with squelch off.
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/73 detections for the DMG, SHA-256 `26a53414b33f8d9811b8a9035826b73029f1593bcb06b6e34946be5fec743f14`.

## New in 2026.1210_001

- **FM: live CTCSS / DCS pills.** With **Detect received CTCSS** or **Detect received DCS** on in **DSP ▸ FM**, a **PL** or **DCS** pill appears beside the decoder row in FM and NFM, in the Console and Classic layouts. It is bright while the tone or code is on the carrier and stays dimmed for 3 seconds after the station unkeys.
- **Paging: VHF presets and Center VFO (`docs/POCSAG.md`).** The Paging window adds buttons for 157.710, 157.740 and 157.890 MHz beside 152.600 and the 929 MHz channels, and the Frequencies menu lists the same seven. **Center VFO** puts the frequency you are already on in the middle of the sampled span, sets NFM and turns Decode on.
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/73 detections for the DMG, SHA-256 `35925adad465db60e44acfe7ec4a2a5c487b76ec4e59bbd4d73102b74d9614e5`.

## New in 2026.1208_001

- **Live Streaming: Privacy in stream-key mode (#449).** The Privacy picker (Public / Unlisted / Private) now appears in stream-key mode too. Its first choice, **As set in YouTube Studio**, is the default and changes nothing. With a level chosen and a Google sign-in saved from account mode, HermitSDR finds the broadcast your key feeds and sets its privacy, and nothing else about it. If the key feeds several scheduled broadcasts and none is live, they are left alone and the log says so. Without a sign-in the page says the choice needs one. A privacy call that fails is a warning in the log and never stops a stream.
- **Live Streaming: change Privacy while live (#449).** In both modes, changing the picker during a stream changes the running broadcast.
- **Public listening (#484, [docs](docs/WebConsole.md)).** Visitors can listen from a browser, each with a receiver of their own (frequency, mode, filter, AGC, volume) inside the span the radio is sampling, with one shared waterfall. Off by default; Settings ▸ Public listening. Visitors are listen-only: they cannot reach the dial, the transmitter, the shack audio or any setting, and anything outside their own receiver is refused and logged. They hear silence while the station transmits. Limits: number of visitors, time per visit, allowed modes and range, an optional access code, a per-visitor processor budget with a "receiver full" refusal, a list of who is connected with Disconnect, and one switch that closes it for everyone. Measured: eight visitors on a 192 kHz span cost 5.4 % of one core on an M5 Max. Not verified: the page has not been opened in a browser, and the placement of visitors' receivers within the span has not been checked on a radio or with a transverter. Receivers on a spare hardware DDC are not built.
- **Cloud Router: a station can enroll itself (#570, [docs](docs/CloudRouter.md)).** Ask the router's administrator to open enrollment, press **Enroll this station** in Station ▸ Cloud Router, and send them the Station ID shown. The station token field still works for older routers and for tokens the administrator issues. Needs a router with enrollment support.
- **Cloud Router: Station menu for operators (#570).** **Check stations** lists the stations you have been given access to; each keeps its own pairing code and pinned certificate.
- **Cloud Router: replacement credentials (#570).** When the administrator replaces or revokes the station's credential, the window says so and offers a Replacement field; paste the new token and sharing resumes.
- **Live Streaming: encrypted ingest for YouTube (#449).** New YouTube destinations use YouTube's RTMPS address, and account mode publishes over it; existing destinations keep their address.
- **Live Streaming: reconnects fit inside YouTube's minute (#449).** The reconnect attempts now span 56 s (was 113 s), inside the time YouTube allows before it ends a broadcast; in account mode a reconnected stream stops if YouTube has already ended the broadcast.
- **Live Streaming: viewer chat is read at a pace the daily quota can carry (#449).** Every 10 s, slower when quiet; replies arrive up to 10 s later than before.
- **Live Streaming: the backup ingest is described as what it is (#449).** A fallback used on reconnect, not a second simultaneous copy.
- **Cloud Router: credentials are kept per router address (#570)** and are never sent to another address, including through a redirect. A credential saved by an earlier version moves once to the router configured when it is first read.
- **Cloud Router: refusals in plain words (#570).** Closed enrollment, a conflict, a full router, an older router and a lost answer each say what to do next.
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/73 detections for the DMG, SHA-256 `3322e09eb5ad384de9add3ff6f4f8eda4c6ff9fd773dc67b0124f096bb7f8967`.

## New in 2026.1207_001

- **Frequencies menu and DIAL line in seven more decoder windows (#573).** NAVTEX / SITOR, NAVDAT, GMDSS DSC (in Digital Modes), ALE Monitor, Time Signal, Paging and VDL Mode 2 now carry the shared line under the header: the dial and mode, whether the dial is on a listed frequency, how far off it is or which mode it needs, and **Fix dial** / **Set** *mode* to put it right. Each list is the one the window's own buttons already use, at the dial those buttons tune: NAVTEX and the HF teletype frequencies the Centre setting below the assigned frequency in DATA-U; the NAVDAT channel centres; the DSC channels 1.7 kHz low in USB and Channel 70 in NFM; the ALE net channels in USB; the selected time station's carriers (LF stations the Tone setting below the carrier); the four paging and four VDL2 frequencies, with no mode listed because those decoders read the sampled span. The preset buttons stay and still start the decoder; the Frequencies menu sets the mode and dial only. VHF and UHF entries are disabled on a radio that does not tune that high, with the reason. The verdict is arithmetic on the dial, not a measurement of the signal; not checked on a radio. ([NAVTEX, NAVDAT, DSC](docs/DigitalModes-Window.md), [Time Signal](docs/TimeSignal.md), [Paging](docs/POCSAG.md), [VDL2](docs/VDL2.md), [ALE](docs/ALE.md))
- **Tuning Device: FlexRadio FlexControl (#479, [docs](docs/Tuning.md#flexcontrol)).** A new template reads the FlexControl over its USB serial port: the knob tunes, a fast spin tunes the number of clicks the knob reports, and each of the three buttons and the knob press has a press, a double press and a long press, twelve assignable rows in all. With the new **Lights** switch on, the three lamps show dial lock, receive mute and RIT; it is off by default and then nothing is written to the knob. Written from two public write-ups of the knob's messages (M0LTE's note and AA6E's 2015 article) and FlexRadio's Quick Start Guide; no other program's source was read. Tested: unit tests feed the write-up's own example line, split and damaged input and every button message through the parser and on to the template's actions. Not verified: no FlexControl was available, the serial port code has only been compiled, and the window has not been seen on screen.
- **Tuning Device: Learn a knob that has no template (#479, [docs](docs/Tuning.md#a-device-with-no-template-learn)).** **New learned device** makes a template of your own: pick the device, press **Learn a knob** and turn it, or **Learn a key** and press it, and give each control found an action. HermitSDR reads the device's own report description; nothing about any model is built in. A learned knob can be read as movement, as a running count or as a sprung ring; a learned key has a press and a held action and acts when let go. Learned templates are saved with the settings. A keyboard, keypad, mouse or trackpad is never claimed exclusively by a learned template. Tested: unit tests learn a count, a movement and a key from constructed reports, save the template, and drive actions from the same reports. Not verified: Learn has not been run against a real device, and the window has not been seen on screen.
- **Tuning Device: no Icom RC-28 template (#479).** No public document gives the layout of the RC-28's reports, so none is built in rather than guess one. The docs say so and point to Learn. Its TRANSMIT bar is not wired to anything and no tuning-device row can hold a transmit action.
- **Tuning Device: Faster when spun fast (#479).** A new switch, off by default: a knob turned at 8 clicks a second or more tunes 4 steps per click, and at 20 or more 10 steps, the same rule MIDI wheels use (now one shared rate window). It applies to every template; a held shuttle ring and actions other than tuning are not sped up. Tested: unit tests at slow and fast click rates, with the switch off and on. Not verified: not felt on a knob.
- **Tuning Device: a wider action list (#479, [docs](docs/Tuning.md#what-a-control-can-do)).** Each row's action menu now also offers the receive-side actions of the Stream Deck and MIDI list: filter wider / narrower, RIT, RF gain, bands (with their band stack), modes, saved bookmarks, tune by a fixed amount, tuning step, noise blanker, noise reduction, notches, sub receiver, RX antenna and more. It is one list, not a copy. PTT, TUNE, MOX, split, the TX antenna and the Media Deck's play keys are left out, and a saved row that names one does nothing. Tested: unit tests of what is offered and what is refused. Not verified: the menu has not been opened on screen.
- **Stream Deck and MIDI: filter, RIT, RF gain and volume keys (#479, [docs](docs/StreamDeck.md)).** New actions in the Receiver group: Filter wider / narrower, RIT on / off, RIT up / down 10 Hz, RIT offset to zero, RF gain up / down 1 dB, Volume up / down. RIT moves the received frequency only. Tested: the app compiles and the preset list is unit-tested. Not verified: no key was pressed on a panel or controller.
- **Receive profile slots ([docs](docs/ReceivePresets.md)).** Radio ▸ Receive Presets now has eight fixed slots under the named presets: Audiophile, Rag Chew, Contest, DX, Digi, User 1, User 2 and User 3. Each holds the same receive DSP settings as a named preset (filter width and shift, CW pitch, AGC, noise blanker, noise reduction, automatic notch, receive equaliser, CW peak filter) and is saved, loaded and reset to its default by hand; a slot never saved holds a default setup suited to its name. Radio ▸ Load Receive Profile loads a slot from the menu bar, and Recall Receive Preset in Shortcuts, AppleScript and links, and a net's Receive preset field, accept a slot's name. Loading is refused while the transmitter is armed or active, and nothing here touches a transmit setting. With "Receive settings follow the mode" on, a loaded slot becomes the remembered setup of the mode group in use only. This completes the receive side of mode-linked settings (#533). Tested with fixtures (save, load, reset, restart, a library without slots, the mode-linked combination) and the receive-profile smoke; the window, the menu and the behaviour were not seen or tried on a running console.
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/73 detections for the DMG, SHA-256 `893e7e1f0db72708fcd82e772aa7cc35aa673cbeaea65e64f461a65ad653ca67`.

## New in 2026.1206_001

- Local MCP: Share RX Snapshot now also carries the last hour of the Signal History chart when that history holds any readings: the lowest, mean and highest S-meter level, the noise floor estimate and the SUB level in 30-second steps, in dBm with UTC times, at most 120 points ([fields](docs/LocalMCP.md)). Levels and times only; the frequency, band, antenna, markers and notes that Signal History keeps are not shared. A new box under the button, "Include Signal History levels in the RX snapshot" (ticked to begin with), turns it off. Independent receiver windows are still not traces in the Signal History chart: the history has no per-window level, and those windows read uncalibrated dBFS. Tested: unit tests of the series (one hour, bucket sizes, rounding, what is left out, invalid shapes refused) and of the tool's reply. Not verified: the Settings box has not been seen on screen and no MCP client has read a live snapshot.
- RF notch bars on the panadapter and waterfall: a drag that starts within 5 points of either edge of a bar (when the bar is at least 24 points wide on screen) now changes the notch's width, with the centre staying put; a drag from anywhere else on the bar moves the notch and never changes its width, as before. The pointer shows which it will be: an open hand over the body, left-right arrows over an edge ([docs](docs/RFNotches.md)). Tested: unit tests of the grab and drag rules, including overlapping notches, a notch at the edge of the span, several zoom levels and USB / LSB / CW. Not verified: no notch has been dragged with a real pointer, and the pointer shapes have not been seen on screen.
- Frequencies menu and DIAL line in more decoder windows: SSTV, CW Decoder, RTTY Decoder, Contestia Decoder, Digital Modes (PSK, Olivia, MFSK, THOR, DominoEX, Hellschreiber, JS8, WSPR and single-channel ACARS), JS8 Conversations and the VHF strip of ACARS (Aircraft). The menu lists where that signal is found and tunes the one you pick, setting the mode; the DIAL line shows the dial and mode, says whether you are on a listed frequency ("on frequency", "off by 1.20 kHz", "needs LSB", or "Not on a listed frequency") and has one button to put it right (Fix dial or Set mode). A frequency the connected radio cannot reach is shown greyed with the reason. The empty-window hints now point at the menu. No new frequency list was added: SSTV uses the image centres of activity of the band plan selected for the panadapter strip; CW the five NCDXF / IARU beacon frequencies, the QRP CW centres and the CW part of each band; RTTY the five amateur RTTY windows SignalFind already used; PSK, Olivia, Contestia and the other keyboard modes the data part of each HF band in the IARU plan (Region 2 when the US licence-class table is selected); JS8 and WSPR the default dial frequencies already on the band-plan strip; ACARS the regional VHF channel lists already in that window. JT65, JT9 and Q65 have no menu because the app carries no list for them. Tested: unit tests of the dial check and of every list against the bundled tables. Not verified: nothing was looked at on screen or clicked, and no radio was tuned; the row widths at each window's minimum size are unchecked.
- HFDL window: a Frequencies menu in the top row lists every ground station and its frequencies and tunes the one you pick; the Stations tab is now Frequencies, can be sorted by station or by frequency, outlines the frequency the dial is on, and says the list is the baseline table that ships with the app and can be out of date. The empty Messages, Aircraft and Bursts lists now say where the frequencies are and have a button that goes there. No frequencies were added. Tested: the grouping, ordering, active and tuned marks in unit tests, and the app compiles. Not verified: nothing was looked at on screen, and no radio was tuned from the menu.
- An Open Map button in the top row of every decoder window whose decodes are plotted on Stations Heard: HFDL, ACARS, VDL Mode 2, ADS-B, UAT, AIS Vessels, Radiosondes, Background Decoder Jobs, Super Skimmer, and Digital Modes when WSPR, Packet / APRS, PSK, DSC or ACARS is selected. It only opens the map and leaves the layer switches as they are; it is hidden when Stations Heard is hidden in Features. Tested: the app compiles. Not verified: nothing was looked at on screen, including whether each top row still fits at the window's smallest width.
- **Weather Fax: station directory and tuning aids ([docs](docs/Radiofax.md)).** The Weather Fax window now shows the charts on the air now and starting next (station, chart, UTC time, time until start) with a Tune button on each row, a Frequencies menu of every station and frequency in the bundled NWS radiofax schedule, and a button that opens Radiofax Schedules. Tune sets USB and the right dial (1.9 kHz below the listed frequency) and picks the matching decoder profile. A DIAL line says whether the dial matches a listed station and how far off it is, with a Fix dial button, and a state line says in plain words what the decoder is waiting for; while a chart arrives it also shows how much of the signal is inside the fax tone range. The list can be hidden and stays hidden. No new frequency data: it uses the schedule the app already carried (NWS "Worldwide Marine Radiofacsimile Broadcast Schedules", https://weather.gov/marine/media/rfax.pdf). Tested: the list, countdown, dial comparison and profile choice by unit tests on the bundled schedule, and the app compiles. Not verified: the window has not been looked at on screen, nothing was tuned on a radio and no chart was received. The measured tone readout is the next entry.
- **Weather Fax: measured tuning readout ([docs](docs/Radiofax.md)).** A new TONES line under DIAL measures the fax signal itself and says `on tune` (within 25 Hz), `tuned 35 Hz high` or `tuned 35 Hz low`, with a small strip showing where the black and white tones sit against 1500 and 2300 Hz and a Retune button that moves the dial once by the measured amount (it does not track afterwards, and a locked dial refuses it). It works from the two tones a line chart dwells on, 800 Hz apart, and says `no tone reading` rather than guess on noise, voice, a single tone, an all-white stretch with no earlier reading, the start and stop tones, or a grey-scale picture. Tone frequencies are the ones the decoder and the NWS schedule document already use. Tested on generated signals: offsets from 20 to 900 Hz either way read within 4 Hz at good and poor signal-to-noise, the refusals above, a steady reading through long white stretches, and charts decode byte-for-byte the same with it running; the app compiles. Not verified: no real fax transmission (the repository has no off-air recording), nothing was looked at on screen, and the Retune button was not pressed on a radio.
- **Input Mixer: two app strips with a dropdown.** APP 1 and APP 2 now sit in
  the same row as the microphone, Media Deck and remote guests. Pick a running
  app from the dropdown at the top of a strip (or None to empty it); the strip
  then shows that app's meter, fader, mute, status and Start / Stop as before.
  Replacing or emptying one strip leaves the other where it is, and "Add
  another app" still gives up to eight channels as extra strips. Tested: unit
  tests of the strip mapping, and an offscreen render of the real window at
  640 and 720 points, light and dark, with fixture apps. Not verified: the
  dropdown has not been clicked in the running app, and no real app's sound
  was captured.
- Input Mixer: the window now opens wide enough (1,200 pt) to show all five strips — MICROPHONE, MEDIA DECK, REMOTE GUESTS, APP 1 and APP 2 — without sideways scrolling. Strips are narrower (220 pt, was 260) and the upright EQ faders stand 28 pt apart (was 34); the value above each fader drops a trailing ".0" ("+12", "0", "-11.5"). Narrower windows still scroll sideways down to 640 pt. Tested: offscreen render at 640, 720 and 1,200 pt in Light and Dark, with a check that the APP 2 fader is on screen at the default width. Not verified: the live window. A narrower size macOS had remembered for this window is forgotten once, so it opens at the new width; resizing after that is kept.
- Decode ▸ FAX hover tip now points at the Weather Fax window's station list instead of one fixed frequency. Not verified on screen.
- HF teletype schedule: the blue "ice" tag beside the Boston broadcasts now has a hover tip and a VoiceOver label saying the broadcast also carries ice reports. Not seen on screen.
- **Input Mixer: channel EQ as a graphic equaliser.** The seven EQ bands of
  each channel now stand side by side as upright faders, close together, with
  the dB value above and the frequency below each. Range, 0.5 dB step and what
  the faders control are unchanged. Tested: the offscreen render, and an EQ
  fader moved through the real control changes only its own band and channel.
  Not verified: dragging with the mouse, arrow keys and VoiceOver on screen.
- **App Audio route: click the SOURCE tile to choose the app.** The tile at
  the left of the route diagram is now the app menu (with Refresh running
  apps); the separate App row beneath is gone. In System Audio mode the tile
  shows the system source and explains why there is no app list. Tested: an
  offscreen render in both modes, light and dark. Not verified: opening the
  menu, hover highlight and VoiceOver in the running app.
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/73 detections for the DMG, SHA-256 `a974493fca2943c17d71a12a58ba2a1c176b076a97ba00fabe131fb7b38892c9`.

## New in 2026.1205_003

- **LoRa window (`Decode ▸ LoRa`, [docs](docs/LoRa.md)).** Receives LoRa packets (spreading factors 7 to 12, 62.5 to 500 kHz wide) anywhere in the sampled span on a radio that tunes 433 MHz or higher, and lists them in Devices, Networks and Packets tabs with CSV export. It reads the unencrypted headers and adverts of Meshtastic, LoRaWAN, MeshCore and Reticulum; it never decrypts and never transmits. Node IDs, device addresses, advertised names and positions, and payload hex are shown and exported; untick **Show node IDs and positions** (on by default, kept between launches) to hide them, and the tabs and CSV then carry only the network, packet type and radio parameters. *Decode a Recording* can run it over a file. Built from the Semtech SX1272/76 datasheets and AN1200.22 and the published papers named in the docs. Contributed by rezolytics.
- **ISM Sensors: more of the span, a Signal Analysis tab, and Itron IDM meters ([docs](docs/ISM.md)).** The detector now watches the whole sampled span on wide spans, recognises LoRa bursts so they no longer flood the log, and drops the echoes a strong signal leaves in neighbouring channels. A new **Signal Analysis** tab groups unknown bursts by frequency and shape and shows how often they repeat and which bytes change. Itron ERT IDM utility-meter frames are decoded, following US patent 7,830,874 Table 2. Eleven more sensor formats are decoded as well: Oregon Scientific v3.0, Ecowitt WH51 and WH40, a 40-bit 433 MHz weather format, Nexus and Prologue 36-bit weather sensors, Efergy e2, Davis Vantage Pro2 / Vue, and Schrader, Toyota / Pacific and Ford / Continental tyre sensors. These eleven were tested on generated signals and the contributor's recordings only. Contributed by rezolytics.
- **Show full sensor data (`ISM Sensors`).** A checkbox, on by default and kept between launches. On, utility-meter, tyre-sensor and energy-monitor bursts keep their payload hex, summaries, changing bytes and repeat interval in the Burst Log, Signal Analysis and CSV export. Untick it to hide them: those bursts then show only their name, frequency and counts, as before. It applies to bursts heard after you change it.
- **Hearing the band** (#560, `docs/Accessibility.md`). Three new spoken commands in Radio ▸ Speak, the command palette, key mapping, tuning devices, Stream Deck and MIDI: **Next signal** and **Previous signal** tune to the neighbouring signal in the displayed span and speak its frequency and strength; **Read the band** speaks how many signals are in view and the strongest five, and stops if run again. No keys are assigned by default.
- **Receiver Compare: Estimate.** A button that measures the delay between your receiver and the remote one from the last ten seconds of audio and applies it when the match is clear; otherwise it says so and leaves your setting alone. The remote now also follows RIT, and turning a hardware tuning knob counts as activity for the remote's idle clock.
- **Heard-by: compare two time windows.** A new switch in the Heard-by panel compares, per band, how many stations heard you, median and best signal report and farthest distance between two time windows (presets from 15 minutes to 3 hours, or custom), and lists reporters gained and lost. To do this the app now keeps up to six hours of already-received reports in memory; nothing extra is fetched and nothing is written to disk.
- **RF notches: two new commands.** "Add RF notch at the pointer or the dial" and "Remove the nearest RF notch" for key mapping, the command palette, Stream Deck, MIDI and tuning devices.
- **Contest Calendar reads more repeat rules.** Calendars that repeat on forms such as "Saturday of the last full weekend", a numbered week or day of the year, or that change a series "from this date on", are now expanded instead of skipped (`docs/ContestCalendar.md` lists what is still skipped).
- **RF notches: grabbing overlapping notches.** Where notch bars overlap, the narrowest one is picked, so a narrow notch inside a wide one can be dragged. A dragged notch stops at the edge of the visible span.
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/73 detections for the DMG, SHA-256 `866657244cb214247cf2dad644e4abc3e79c520b90d3f5e6f1cc6998ecd01c64`.

## New in 2026.1205_002

- **Receiver Compare** (Radio menu, #602). Listen to your own receiver and one KiwiSDR or Web-888 on the same signal, to tell local noise from band conditions. An A/B switch chooses which one the speakers carry, each has its own signal and audio level readout, the remote can follow your dial and mode, and a manual delay of up to 3 seconds lines the two up by ear. The remote is connected only when you press Connect. While a comparison runs the main speaker output is held silent and the local receiver plays through the comparison's own output; your mute and volume still apply, and the comparison pauses while you transmit.
- **Receive settings can follow the mode** (#533, receive half). A new switch in Settings ▸ General, off by default, lets each mode group (USB/LSB, CW, DIGU/DIGL, AM/SAM, DSB, FM, NFM, WFM) keep its own tune step, AGC, noise blanker, noise reduction, automatic notch, squelch and receive equaliser. Volume, mute, the output device and everything on the transmit side are left alone.
- **VoiceOver announcements and cues without colour** (#560, first slice). HermitSDR tells VoiceOver when the radio connects, when the connection is lost or restored, and when a watch alert fires. Settings ▸ General ▸ Accessibility sets how much is said: Off, Important (the default) or All, which adds on-screen notices, finished CW and RTTY lines and one summary per FT8 or FT4 period, rate-limited. With Differentiate Without Colour or Increase Contrast on in System Settings, band plan segments are lettered, the red zone of bar meters is notched and status pills show a symbol. Transmit on and off are not announced yet (`docs/Accessibility.md`).
- **Stations Heard: an aircraft's route.** Click an ACARS / VDL2 aircraft, or open an HFDL aircraft's card, and the map draws a thin dashed great-circle line from its origin airport to its destination. One aircraft at a time; a new "Routes" switch turns the lines off. A line is drawn only when a message gave both airports and both are in the bundled airport list.
- **Saved KiwiSDR receivers** (#604, offline half). The Connect sheet keeps your own list of KiwiSDR and Web-888 receivers: add the typed address, paste a list or open a text file, filter it, and connect to a row with one click. Passwords are never stored in the list. HermitSDR still does not browse public receivers: no directory operator has published permission for an app to read its list, so nothing is fetched.
- **Engine housekeeping** (#60). Recording, time-shift, diversity and sub-receiver controls moved out of the main engine file into their own file, with no change in behaviour. The engine file's size limit drops from 2,750 to 2,600 lines.
- **Aircraft routes keep the code the message sent.** A route can arrive as ICAO codes (`KBOS → LPPT`) or IATA codes (`BOS → LIS`); the app's own record is now named for what it holds. Nothing changes on screen.
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/73 detections for the DMG, SHA-256 `b64030c66899976cfbdca3d046dfe6496a736b196671abae7820c6de0f12abf9`.

## New in 2026.1205_001

- **Aircraft message routes are checked against a real airport list.** The
  app now carries 5,770 airports from the public-domain OurAirports data set
  (airports.csv, downloaded 2026-12-05: large and medium airports, and small
  ones with scheduled service). A route in an ACARS or VDL2 message is shown
  only when both codes are airports in that list, so three-letter pairs such
  as `BOS-LIS` are shown again while `NON-REV`, `FWD-AFT`, `EDIT/SAVE` and
  `KEEP/SEAT` still show nothing. The HFDL flight card shows an origin or
  destination only for a code in the list, so "ARR LATE" and "DEP SLOT" give
  nothing without relying on a word list alone. Message details, the
  aircraft tip on Stations Heard and the HFDL flight card add the airport's
  name, city and country. Tested with unit tests on the table and on the
  existing message fixtures; NOT checked on screen or against live traffic,
  and a flight to an airfield outside the list (small fields without
  scheduled service) now shows no route.
- **Tuning Device: Contour ShuttleXpress and ShuttlePRO v2, Griffin PowerMate (USB) and standard HID dials (#479).** Four new templates under Station ▸ Tuning Device. The jog wheel or knob tunes one step per click; the Contour shuttle ring keeps tuning while it is held, faster the further it is turned, and stops at centre, on unplugging and when the feature is switched off. Keys carry receive-side actions only (band, mode, tune step, A ⇄ B, mute, lock, notch, speech). The byte layout is not built in: it is read from each device's own HID report description when it connects (USB-IF HID 1.11 and HID Usage Tables; Microsoft's radial controller documents; the PowerMate's published report description; public write-ups of the Contour jog wheel). Tested with unit tests on that published description and on descriptions written for the tests: roll-over from 255 to 0, no movement on the first report, direction, ring rates, stop on centre and removal, short and damaged reports. NOT verified: none of the four was tried on a device; which Contour key sends which button number is not documented (read Live input and reassign); the PowerMate's turn direction is assumed. Icom RC-28 and FlexControl are not built (no public report layout; serial device).
- Time Signal: DCF77 and MSF now combine the last fifteen minutes second by second, as WWV / WWVH, WWVB and JJY already did, so a signal that never delivers a whole clean minute can still give a time. The combining follows each station's civil time through the hour, midnight, the end of the month and the year, uses the parity bits as a check, and ignores DCF77's weather seconds. A clean minute is reported exactly as before. Formats from PTB's "DCF77 time code" page and NPL's "MSF 60 kHz Time and Date Code" sheet. Tested on generated pulses only: neither station can be heard from North America in normal conditions, and neither has been received. Not tested: the summer-time change; after a leap second a damaged signal gives no time for about ten minutes.
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/73 detections for the DMG, SHA-256 `55c8d357d3873bbb58551a11fc7c8bf0815a0c9cd54d095ccf763492cc5e617f`.

## New in 2026.1204_003

- **Structured ACARS and VDL Mode 2 decoding.** ACARS (Aircraft) and VDL Mode 2 now extract validated positions, altitudes, speeds, wind, outside air temperature, origin-to-destination routes, ETAs, fuel on board, OOOI phases, FANS-1/A ADS-C positions, Digital ATIS, media advisories, and VHF ground-station squitters into message badges, inspector fields, aircraft columns, and an ACARS / VDL2 aircraft-and-track layer with size sliders on Stations Heard; VDL Mode 2 also monitors 136.650, 136.800, 136.850, and 136.975 MHz at once when covered by the sampled span and flags unavailable XID altitude octets. A route is shown only when both airport codes pass validation and the message format marks them, so some real routes are not shown. Every parser was fed truncated copies of its test messages without a crash. The multi-channel receiver has not been verified on a real signal (#476, #563).
- **HFDL history and aircraft tracks.** The HFDL window keeps 10,000 messages and 10,000 bursts, and 500 aircraft with a position. Stations Heard can draw each aircraft's reported positions as a track, off until switched on, name the flight once, and turn the icon along the last leg of that track. Icons and Tracks sliders scale the aircraft icons and the track and path lines, and the choice is saved. Clicking an aircraft opens a card of what its messages say and can save that flight's messages or positions as a CSV. A Debug build can fill the window with made-up flights. The longer description is in [docs/HFDL.md](docs/HFDL.md). The contributor looked at the tracks on a live build on 2026-12-02; a full log from a radio has not been run, and this release was not looked at on screen.
- **Meteor-M LRPT weather-satellite pictures (#567).** A receive-only window, `Images & Fax ▸ Meteor-M LRPT (137 MHz)`, decodes the digital picture broadcast by the Meteor-M N2-3 and N2-4 satellites on 137.9 MHz (137.1 MHz backup) from the sampled span, in the 72k OQPSK or QPSK mode. It shows each imager channel or a colour composite as the pass comes in, can save the picture to Received Images, and also works in Decode a Recording. An optional, experimental monitor for the unencrypted ORBCOMM sync beacons at 137.2–137.8 MHz is off by default; its frame layout has not been confirmed off the air. Tested on generated signals and one recorded pass decoded offline; the live decoder has not yet produced a picture on a radio. See [docs/LRPT.md](docs/LRPT.md).
- **Coast Guard HF teletype and NAVDAT.** The NAVTEX window lists the US Coast Guard HF teletype broadcasts from the National Weather Service table — Boston NMF, Point Reyes NMC, Honolulu NMO and Guam NRV — and a click tunes the assigned frequency with the same SITOR-B decoder. A bulletin that is not wrapped in ZCZC … NNNN is kept when one of those frequencies is selected. NAVDAT is its own window: the published 500 kHz and HF channels, and a reader for a general-broadcast message file (text, and pictures or charts stored uncompressed in a zip). Listen searches the 12 kHz signal around the dial for a mode A, B or C head frame and reports the mode, bandwidth, sync and frequency offset. The synchronization sequence and the pilot maps were read from the printed figures in ITU-R M.2058-2. The LDPC code is not applied, so a lock is not message text, and an addressed message is not shown. The round trip was measured on a generated frame. Nothing has been heard off the air.
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/73 detections for the DMG, SHA-256 `8d86ddee804ad71268c6270d1cdd290460858887ce5ab728fd97267105ae374f`.

## New in 2026.1204_002

- **DCS on FM / NFM receive.** Settings ▸ RX Audio now has "Detect received
  DCS", which shows the digital squelch code (DTCS / DPL) a station is sending,
  and "DCS squelch", which keeps the audio shut until the code and polarity you
  pick are on the carrier and closes on the sender's turn-off code. The readout
  shows the code as normal polarity with its inverted twin in brackets, because
  the two are the same signal. DCS squelch and tone squelch are one choice:
  turning one on turns the other off. Gated Recordings follows the DCS squelch
  as it follows tone squelch. Receive only: HermitSDR does not send DCS.
  **Not yet heard off the air**: it was checked against generated signals
  only, the 104-code list was written from memory and should be compared with
  a radio's menu, and normal / inverted may be swapped on a real signal.
  Channel lists imported from CHIRP still do not carry DCS codes.
- Time Signal: JJY now combines the last fifteen minutes second by second, as WWV / WWVH and WWVB already did, so a weak or fading signal that never delivers a whole clean minute can still give a time. It follows Japan Standard Time through the hour, the day and the year, and leaves the call-sign seconds of minutes 15 and 45 out. A clean minute is reported exactly as before. On generated signals this gave confirmed times about 3 dB further into the noise, after five to ten minutes. JJY has not been received off the air. DCF77 and MSF are still read one minute at a time (#573).
- **File Save Locations: a radiosonde log.** Each checked frame from a
  weather-balloon sonde can be written to a CSV file, with a LOG FILE chip
  in the Radiosondes window. Off until switched on. The row format is
  covered by an automated test; it has not written a file from a live
  sonde. (#573)
- **File Save Locations: HFDL messages that are not ACARS.** Squitters,
  log-ons, performance data and the rest of the HFDL window's list can be
  logged; ACARS over HFDL stays in the Aircraft Messages log and is not
  written twice. Tested on made-up messages only.
  (#573)
- **File Save Locations: packet frames that are not APRS.** Connected-mode
  and other AX.25 frames from the Digital Modes packet decoder can be
  logged with their frame type; APRS packets stay in the APRS log.
  Tested on made-up frames only. (#573)
- **File Save Locations: ADS-B and UAT aircraft positions.** One line when
  an aircraft's position changes, at most every ten seconds an aircraft, so
  the file does not grow at the message rate. The
  pacing is covered by an automated test; neither log has been run on a
  live radio. (#573)
- **File Save Locations: Background Decoder Jobs.** Every FT8 and WSPR
  decode from a background job can be logged under the job's name, with a
  LOG FILE chip in that window. Not yet run with a live job. (#573)
- Tuning Device: a second template, **12-Key Macro Keypad with Two Knobs** (the USB keypad that identifies as 1189:8840). In the mapping it ships with, the top knob tunes and its press cycles the tune step, the bottom knob is volume and its press mutes, and the twelve keys are band down / up, mode previous / next, A ⇄ B swap, VFO B down / up, zero the last three digits, RF notch, dial lock, speak frequency and speak status. Every control can be reassigned in the Tuning Device window. The keypad is recognised by its USB vendor and product, because its name is only "USB Composite Device". The keys and knob turns were read from the hardware; the two knob presses and which way each knob turns were not confirmed, and the template has not yet been tried in the app.
- **AO-73 Telemetry window (#595, [docs](docs/FUNcubeTelemetry.md)).** `Decode ▸ AO-73 Telemetry` decodes the FUNcube-1 telemetry beacon on 145.935 MHz from the sampled span whenever the beacon is inside it (through a transverter too), and says why when it is not. It shows the lock, the accepted and rejected frame counts, how the keying was read, the satellite and frame type, and the newest real-time readings; a reading with no printed unit is shown as a plain number. `Tune to AO-73` puts the dial and the span on the beacon and is refused while the dial is locked. Doppler shift is set by hand with a stepper, not tracked. Built from the published FUNcube documents. Tested on generated signals only: it has not been checked against the satellite, a recording of it or the FUNcube Dashboard, and has not been looked at on screen.
- **Decode a Recording: AO-73 Telemetry (#595).** An IQ recording that holds 145.935 MHz can be run through the same decoder. It searches the whole Doppler range by itself and lists each frame once with its readings. Tested on generated recordings only.
- New View option **Time-Shift Buttons Beside the Time Machine** (off by default): two small buttons next to the RF time machine button step 15 seconds back into the buffered RF and 15 seconds towards live, and a green LIVE pill appears while you are listening behind live; click it to return to live. They use the time machine's own rewind, so stepping back is unavailable while the sub-receiver is on. Not yet tried on screen or by ear. (#573)
- The receive filter popover now shows a small drawing of the passband: a shaded block for what the filter lets through, a dashed line for the carrier, and the low and high edges as offsets from the carrier, following the mode, width, shift and SAM sideband. Display only; not yet looked at on screen. (#573)
- New frequency-display option **Signal strength behind the frequency** (off by default, in the tuning step options beside "Frequency turns red on ADC overload"): the received signal strength shows as a soft gradient behind the frequency digits, growing from the left: green up to S9, amber to S9+20, red above. Nothing is drawn while disconnected or transmitting. Not yet looked at on screen. (#573)
- File logs: every decoder with a log now has its LOG FILE chip in its own window. New in the HFDL, ADS-B and UAT windows, the OmniSkimmer panel, the FM broadcast controls (RDS) and, as **LOG AX.25**, the Packet / APRS controls. The chip's menu item is now **Log File Settings…** and opens Settings ▸ File Save Locations scrolled to that decoder's block, which is marked.
- Stations Heard: the map opens centred on your station's grid square (it frames what has been heard when no valid grid is set), and has zoom in / out buttons on the map.
- The **Aircraft Messages** window and menu item are now **ACARS (Aircraft)**, to sit beside HFDL (Aircraft). The log folder keeps its name.
- Japanese, German and Spanish: about 125 more readouts now follow the interface language (#557), among them the short status lines in the decoder, skimmer, scan, satellite, direction-finding and signal-history windows, the Contest state chip, exchange field names and call-history hint, the Space Weather chips and chart legend, the Decode a Recording kinds with the two Nav Beacon messages, and the peak-hold and waterfall time-span choices. Two DX Spot History sentences now use the right singular and plural. Not checked on screen; no native speaker has reviewed the wording.
- The **S-Meter Average and Peak Marks** option now also marks the console's LED signal bar and the Multimeter's receive signal rows, not only the header S-meter. With the option on, each of these bars shows one peak mark (the new orange tick); the bar's own shorter peak marker is hidden. The console's needle meter and its Floor and SNR dials are not bars and are unchanged; transmit meters are untouched. Not yet looked at on screen. (#573)
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/73 detections for the DMG, SHA-256 `9312529d16fe339e1e29b9e9603badbde2653d08174022a3de07e5a12c081aba`.

## New in 2026.1204_001

- File Save Locations: six more decoder logs, each a CSV file that is off until you switch it on: NAVTEX messages, RTTY text, the WSPR / JS8 / JT65 / JT9 / Q65 decodes of Digital Modes, ALE words heard, CW Skimmer text and FM broadcast RDS. The first four have a LOG FILE chip in their window; the CW Skimmer and RDS logs are switched on in Settings. Checked by automated tests of each file's columns; none has yet been written by a decoder on a live radio. See `docs/FileSaveLocations.md` (#619).
- Groundwork for AO-73 FUNcube-1 telemetry (#595): a receive-only decoder for the 145.935 MHz beacon, built from the published FUNcube downlink document, Phil Karn's AO-40 coded telemetry paper and the CCSDS coding standard ([docs](docs/FUNcubeTelemetry.md)). It is not in the interface yet — no window, preset or recording support — and it has only been tested on signals made by its own test encoder, never on the satellite or a recording of it.
- **S-meter average and peak marks (#495).** `View ▸ Spectrum ▸ S-Meter Average
  and Peak Marks` adds a thin tick at the average level and a thicker tick at
  the highest level of the last few seconds to the header S-meter. Off by
  default; transmit meters are unchanged. The arithmetic is unit-tested; the
  marks have not been looked at on screen.
- **Status pills (#495).** `View ▸ Spectrum ▸ Status Pills in the Status Bar`
  shows three small labels for the radio link, the speaker audio and the ADC.
  They read "Link OK", "Audio OK", "ADC OK" while all is well and change name
  and colour on trouble ("Sequence errors", "Packet loss", "No data from
  radio", "Audio underrun", "ADC overload"), clearing by themselves about ten
  seconds after the trouble stops. Off by default. The decisions are
  unit-tested; not seen on screen or against a live radio, and whether the
  audio pill stays quiet with the squelch closed is unchecked.
- **Network Statistics window (#495).** `Station ▸ Network Statistics` says in
  plain words how the radio link is doing ("No problems found.", or what is
  wrong and what to try) above the packet rate, sequence errors, missing and
  late packets and speaker shortfalls, with Reset Counts, Copy and Share. The
  copied text holds no addresses or serial numbers. Jitter is not measured, so
  it is not shown. Hint wording is unit-tested; the window has not been seen
  on screen.
- Decode a Recording can now measure a VOR or an ILS localizer: choose "Nav Beacon (VOR / Localizer)", set the dial to the beacon's carrier inside an IQ recording, and it prints the same radial or depth figures, ident and reading counts as the Nav Beacon Monitor's own recording section. The channel plan decides whether the frequency is a VOR or a localizer. Checked on a generated recording only; not on an off-air one. Not for navigation. (#573)
- Band plan strip in more windows: the coloured band-plan segments now also appear in the Sub Receiver window (with spot-frequency ticks), in each Independent Receiver window and along the bottom of the Bandscope. They follow the same Band Plan Strip switch, plan and licence-class setting as the main panadapter and never take a click. The geometry is unit-tested; the windows were compiled but not looked at on screen (#573).
- Contest chip in the compact console header: with "Show in header" on in the Contest Calendar, the compact header now shows the contest running now (a short name, or a count when there are several) and opens the Contest Calendar on a click. It appears only while there is free room in the header. The caption is unit-tested; the header was compiled but not looked at on screen (#573).
- The LOG FILE chip now has an outline when it is off, so it reads as a button beside the others. Not yet looked at on screen (#619).
- Reference Beacon Lock (#483): while a correction is in force the main panadapter and waterfall are now drawn where the dial has the signals, so the frequency scale, the passband marker and click- or drag-to-tune agree with what you hear, and a station stays a straight line down the waterfall while the converter drifts. With no correction the picture is unchanged. Receive and display only; the transmit frequency is untouched. Tested on generated signals; not yet looked at on a screen or tried on a real converter. The sub-receiver and independent receiver windows are still uncorrected.
- Nav Beacon Monitor: the reading counts in a recording's result ("1 reading", "24 readings") now have singular and plural forms in English, German, Spanish and Japanese. (#573)
- Contest Calendar: recurring events that use `BYSETPOS` on a weekly, monthly or yearly rule ("the last weekday of the month", "the first weekend day") are now listed instead of skipped. Rules by week number, day of the year or hour, and "this and all later" replacements, are still skipped and counted. (#573)
- RF notch: drag anywhere on a notch's bar on the panadapter or waterfall to move it; its width, depth and Remember setting stay as they were. A click on the bar without dragging still tunes there, and a drag that starts off a notch still pans the display. The handle and edge grips work as before. The move logic is unit-tested; the drag itself was compiled but not tried with a pointer (#573).
- Japanese, German and Spanish: about 185 more strings per language. Now translated: the Space Weather tabs and reading cards, the Station Devices panels and rows, the Contest panels and score cards, the command palette's mode, text-size and tune entries, the SDS100 scanner status lines, the Media Deck pad status and VoiceOver text, the field names in the contact editor, the FT8 status line, and about 40 measurement readouts in other windows. None of this was checked on screen in any language; the narrow Station Devices row labels are the ones most likely to be cut short. Status text built by models, chart legends and upper-case state words are still English (#557).
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/73 detections for the DMG, SHA-256 `9fe40a14079f759080355530d024b22e33d5fbf944f52f776503e82a6f43a22a`.

## New in 2026.1202_003

- **File Save Locations: decoder log files (#619, first version).** A new
  Settings pane, **File Save Locations**, and a **LOG FILE** chip in the
  FT8 / FT4 decode panel, Aircraft Messages, AIS Vessels, the DSC panel and
  the Packet / APRS controls write each decode heard off the air to a CSV
  file (header line, UTC ISO 8601 times). Every log is off until you switch
  it on, and no folder is created before that. The master folder defaults to
  `HermitSDR Logs` in your Documents folder (`HermitSDR Dev Logs` for the Debug build); each
  log has its own subfolder or a folder you choose. Per log you set how
  often a new file starts (hour, day, week, month on UTC boundaries, or
  never, plus an optional size limit) and how long files are kept (days, or
  for ever). Pruning runs at launch, at each new file and from **Prune
  Now…**, which lists what it would remove first; it removes only files
  that carry exactly that log's own name pattern, directly in its folder,
  never a link, a folder, the file being written, or anything of yours. A
  missing, read-only or full folder turns the chip red; lines are dropped
  and counted, logging resumes when the folder is back, and nothing is
  written anywhere else. Covered by automated tests on temporary folders
  with a controlled clock. The pane and two of the chips were looked at on screen with every log off;
  not yet verified: switching a log on in the app, a live decoder across a
  real rollover, an unplugged volume. Other
  decoders, and moving recordings and images under the master folder, are
  not covered yet. See `docs/FileSaveLocations.md`.
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/73 detections for the DMG, SHA-256 `dca3a4820e81571cef46cd4129ac07432b8172af002e7b20d5a275e19fba8b55`.

## New in 2026.1202_002

- **Receive Workspaces** (#597, View → Receive Workspaces…,
  [docs](docs/ReceiveWorkspaces.md)). Save a whole receive setup under a
  name and switch between setups: which Radio, Decode, Log and Display tool
  windows are open and where, the main receiver's frequency, mode, DSP
  settings and audio output, and which decoders were switched on. Selecting
  a workspace shows a preview of what a recall would restore and what it
  cannot, each with its own line: a display that is not attached, an audio
  output that is not connected, a different radio or none, a frequency the
  radio cannot tune, a hidden or unknown window, a Receive Preset deleted or
  edited since. Recall opens and places the windows and sets the receiver;
  it starts no recording and no decoder (a separate Switch On Saved Decoders
  button does that when you ask). Transmitter settings, passwords, network
  connections and the per-radio hardware settings are never part of a
  workspace, and recall is refused while the transmitter is armed or keyed.
  Each workspace is also a command-palette row that opens its preview. The
  format, the exclusions and every fallback are covered by automated tests;
  window placement, a restart, and recalls with a display, audio device or
  radio changed were not checked on screen by the author of this change.
- **Background Decoder Jobs** (#599, [docs](docs/BackgroundJobs.md)). *Decode ▸ Signal Analysis ▸ Background Decoder Jobs* runs up to two named FT8 or WSPR decoders on fixed frequencies inside the span the radio is already sampling, so they keep decoding while you tune the main receiver elsewhere in that span. Each job has a name, an upper-sideband dial frequency, a mode, Start and Stop, and a status line: running, paused because the frequency is outside the span, samples interrupted, overloaded, or waiting for the radio. A job never tunes the radio and is never started at launch. When its samples are interrupted in any way the slot in progress is dropped whole and decoding resumes at the next slot. Decodes carry the job's name and frequency and go to Decoder Activity and Stations Heard. They are not uploaded to PSK Reporter or wsprnet in this release: that path stays off until a job has been compared with the main decoder on a live radio. Measured on generated signals at radio levels on an Apple M5 Max: an FT8 job and a WSPR job on one 96 kHz span decoded every slot while the span's centre was moved twelve times, and agreed with decoding the same signals directly (same message and frequency; signal-to-noise within 2.5 dB); one job's channel filter takes 0.12 to 0.14 % of one core at a 192 kHz span and 0.38 to 0.47 % at 1.536 MHz, in a debug build. Not yet tried on a radio. Receive only.
- **Satellite Pass Planner: queue a pass for unattended IQ capture** (#598, [docs](docs/SatellitePassPlanner.md#queued-pass-capture)). Select a pass that has not started and press **Queue Capture…**. Before anything is saved the window shows AOS and LOS, the source radio, the downlink, the orbital element source and epoch, and what to offer afterwards (record only, 9600 Bd G3RUH packet, or CW beacon). Thirty seconds before AOS the dial follows the predicted downlink the same way Track does and the IQ recorder runs until LOS; then the dial is put back. It is receive only. If the receiver is in use (a recording, a scheduled recording, a scan, live tracking, a locked dial), the transmitter is armed or keyed, the radio cannot tune the downlink, the elements are more than 14 days old or another queued pass is already recording, the session is skipped with the reason listed and nothing is changed. Stopping it, a disconnect, arming the transmitter, tuning away or quitting the app mid-pass leaves a closed recording labelled partial. A `.pass.json` file beside each recording holds the pass, the element source and epoch and how the capture ended; it leaves out the observer's coordinates. Finished captures open in Decode a Recording from the list, which shows the capture result and the decode result separately. Checked on a simulated pass with a virtual radio: the corrected frequency agreed within 2 Hz with an independent calculation at five points. Not yet tried on a real pass; the offline decoder is opened at the nominal downlink and does not follow the Doppler curve inside the recording; rotator control is not included.
- **MSK144 receive evaluation** (developers; #594, [report](docs/MSK144Evaluation.md)). An offline front end finds full-length MSK144 meteor-scatter frames in receive audio, reports their time and audio frequency, and demodulates them to soft bits. On the official WSJT-X sample recordings it finds all three pings the reference decodes, at the same time and frequency, and audio from the project's test modulator is decoded by WSJT-X. It does not decode messages yet: the error-correcting code's tables are not in the published protocol documents, and the report says what is missing. Nothing changes in the app.
- **JS8 speeds: groundwork only** (#600, [docs](docs/JS8Speeds.md)). The native JS8 decoder still receives Normal only. Slow and Fast were to be added, but each needs three synchronisation tone sequences that no published JS8Call document prints (the user guide says only that they exist), and HermitSDR does not take such figures from JS8Call's source code or guess them. The new page lists every published figure for all five speeds with the guide section it came from, names the missing ones, and sets out three ways to get them; a recording of each speed is the simplest and would also be the independent test the decoder needs. What did change: every JS8 frame and every saved message in Decode › JS8 Conversations now records its speed, and frames are joined into one message only when they share a speed. History saved by earlier builds loads unchanged and reads as Normal. Measured: Normal JS8 costs about 21 ms of processor time per 15 s. Not verified: anything about Slow or Fast on real audio, since none is decoded.
- **Satellite tracking wording corrected.** The README and the Pass Planner page said live Doppler tracking never touches the transmit frequency. It sets no split and no transverter offset and never keys, but with split off the radio's transmit frequency setting follows VFO A, as it does for any dial move. Behaviour is unchanged.
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/73 detections for the DMG, SHA-256 `054996e5b6016ff686d11a2f437f375b63fcd2ec3b6a696f2f152101cf56bedb`.

## New in 2026.1202_001

- **Radiosondes: a weaker Graw DFM is read** (#565, [docs](docs/Radiosonde.md)). The words of a DFM field were read bit by bit; each word now takes the Hamming code word that best fits the measured levels of its eight bits, and a field is used when every word fits by a clear margin. This puts right two wrong bits in a word when they were faint ones. On generated signals it lists positions from a signal about 1 dB weaker (101 of 200 at 1 dB over the noise in 9 kHz, against 16), with no wrong position or second. On a ten-minute recording of a weak DFM-17 it gives 345 positions against 244 read bit by bit, and every position that SondeHub has a record for agrees with it. The date and minute of a DFM are now taken only when the field has been read twice the same, so the first fix or two of a sonde are listed without a time, and a fix refused because its clock jumped is no longer the one the next fix is compared with. No other DFM model and no RS41 has been heard off the air yet.
- **CI trial** (developers): `parallel-test-trial.yml` runs the Swift package tests with `--parallel` on both self-hosted Macs (4 workers unless a dispatch chooses 2 or 8) and reports the test run's own exit code. The required `ci.yml` suite stays serial; the trial is not a required check.
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/73 detections for the DMG, SHA-256 `88eefc53b0e16443f42ca9fa5f99ad564aa2e0d3a847809ca526760072569123`.

## New in 2026.1201_002

- **IQ Analyser** (#596, [docs](docs/IQAnalyser.md)): **Decode → Signal Analysis → IQ Analyser** draws a whole `.hiq` recording or Band DVR segment as one picture, frequency across and time down, so a signal that came and went in a long capture can be found by eye. The pointer reads RF frequency and UTC. Click to move replay to that time and tune to that frequency; drag a rectangle and press **Decode Selection…** to open Decode a Recording with that interval and the dial at the middle of the rectangle (Decode a Recording now shows an **INTERVAL** line and decodes only that stretch). The file is read in small pieces in the background with progress and Cancel, so multi-gigabyte recordings work; long files are sampled and the window says what share of the samples was read. First milestone: one file at a time, no WAV I/Q or SigMF, and the dial handed to the decoder is the middle of the rectangle, which some modes need corrected. Tested on generated recordings only (bursts at known times and offsets, and a 6 GB sparse file); on screen the picture, the selection, the click (replay started and tuned) and the hand-off to Decode a Recording were checked on the demo recording through a debug probe, but real pointer gestures in the picture (hover, drag, scroll, pinch) have not been tried by hand.
- **Clear Peak Trace in the command palette** (#495): press ⌘K and type "clear peaks" to restart the peak-hold line on the spectrum from the current signal levels, the same as the **Clear Peaks** button at the top of the spectrum. The button now shows its help in the same bubble as the controls beside it.
- **Restart Receive Stream** (#573, [docs](docs/Menus.md)): a new command in the **Radio** menu and the command palette (⌘K, type "restart"). It stops the stream and starts it again without quitting: the same radio at the same address, or the same recording from its beginning, with your settings kept. It is refused, with a notice saying why, while the transmitter is on or armed, while a recording is running, during a band sweep and for a Hermit Remote session. A NetSDR is reconnected after a four-second wait. Not yet tried on a radio: only its decision rules are tested.
- **One key for one RF notch** (#573, [docs](docs/RFNotches.md)): a new Stream Deck / MIDI action, **Add or remove an RF notch**, also offered for tuning-device buttons. It points at the frequency under the mouse pointer while the pointer is over the panadapter or waterfall, and otherwise at the tuned receive frequency. If a notch is there (its bar covers the frequency, or its centre is within 50 Hz) the nearest one is deleted; if not, a session notch is added. Receive filtering only.
- **Action names translated** (#573, [docs](docs/Localization.md)): the action names and group headings in the Stream Deck Setup, MIDI Controller and Tuning Device action menus now come from the string catalog. They are translated into Japanese, German and Spanish in this release (no native-speaker review yet). Band and mode names, and the suggested text for a Stream Deck key, stay as they are.
- Decoder tables now show a small coloured dot beside each aircraft, ship,
  pager address or sensor. The same identity always gets the same colour,
  so repeats are easy to spot: in ADS-B, UAT, Aircraft Messages, HFDL,
  VDL Mode 2, AIS, DSC, Paging and ISM Sensors. The text itself is
  unchanged, and nothing changes what is received or transmitted (#495).
- **9600 Bd G3RUH packet receive** (#589): the Packet / APRS decoder in the Digital Modes window, Decode a Recording and the receive-only KISS TNC (new port 8003) gain a 9600 Bd speed beside 300 and 1200 Bd. 9600 Bd is scrambled FSK that the receive audio cannot carry, so HermitSDR reads it from the radio's IQ at the dial: put the station's carrier on the dial, at least 10 kHz inside a sampled span of 48 kHz or more. Decode a Recording takes an IQ recording, or a WAV of FM discriminator output at 38.4 kHz or more. Either discriminator polarity decodes. 300 and 1200 Bd and their KISS ports are unchanged. Checked against audio written by another program's generator (frame bytes and addresses match), including that audio FM-modulated into IQ; **not checked off the air** (no capture was available) and the live path has not been run against a radio. Receive only.
- **DSC on VHF Channel 70** (#590, [docs](docs/DigitalModes-Window.md)): the GMDSS DSC panel in Digital Modes can now read the 1200 Bd calls on 156.525 MHz with a receiver that tunes there. **Channel ▸ Channel 70 — 156.525 MHz NFM** tunes it, and a new **Profile** menu chooses MF/HF, VHF or Automatic (VHF above 30 MHz); the profile in use is shown beside it. Calls list with their category, MMSIs, position and working channel like the HF ones, and Decode a Recording has the same MF/HF / VHF choice. The decoder listens to the NFM detector ahead of squelch, so a closed squelch does not stop it. Receive only. **Tested on generated signals only:** it has not been checked against an off-air or independently produced Channel 70 recording, so treat what it reports as unconfirmed.
- **Nav Beacon Monitor** (#592, [docs](docs/NavBeacons.md)): Decode › Nav Beacon Monitor measures what a VOR or an ILS localizer on the dial is sending. For a VOR (108.00–117.95 MHz) it shows the magnetic radial from the station, taken from the phase between the station's two 30 Hz signals, with the modulation depths, the 9960 Hz sub-carrier's frequency and swing, and a quality figure. For a localizer (108.10–111.95 MHz) it shows the depths of the 90 Hz and 150 Hz tones, their difference (DDM) and which tone is the stronger. Both read the 1020 Hz Morse ident. The samples come from the span itself, before the audio filter, AGC and squelch, so the receiver's mode does not matter; the span must be sampled at 48 kHz or more and hold the dial and 20 kHz either side of it. **Open Recording…** runs the same measurement over a `.hiq` recording. When a needed part of the signal is under the quality gate the window shows "No valid signal" and no number. A conventional and a Doppler VOR are read the same way, as any VOR receiver reads them; the two are not told apart. This has been tested on generated signals only and has not been tried against a real beacon. The readings are RF measurements for listening and study, not for navigation. Receive only.
- **Packet: IL2P packets are decoded (#591).** IL2P is the packet format of
  the NinoTNC and of TARPN networks, and an option in Dire Wolf; an ordinary
  AX.25 receiver hears nothing in it. The packet decoder (Digital Modes, the
  KISS TNC ports and Decode a Recording, at 1200 and 300 Bd) now receives
  it beside AX.25 and FX.25, with nothing to switch on: the sync word in
  normal or inverted polarity, the error-corrected header in both types
  (AX.25 header translated, or the whole frame carried), payloads of up to
  1,023 bytes with 16 check bytes a block, and the 2 to 8 check bytes of
  earlier drafts. The frame is listed with an **IL2P** mark whose hover text
  gives the header type, check bytes and bytes repaired (**INV** beside it
  for inverted tones), counted on the meter line, and passed to KISS clients
  as the AX.25 frame it carried. Receive only. Written from the IL2P
  Specification Draft v0.6. Verified against that document's three example
  packets and against recordings made by Dire Wolf 1.8.1's packet generator,
  run as a separate program (16 check bytes with each header type, the
  weaker level, inverted, and 300 Bd): each decodes to the frame given to
  the generator, is repaired after dropouts cut into it, and is dropped when
  truncated or damaged beyond repair; AX.25, FX.25 and IL2P in one recording
  are each listed once. Not verified: anything off the air, a NinoTNC, and
  multi-block or connected-mode (I / S / U) packets from another program,
  which rest on this project's own test encoder. The optional trailing CRC
  is recognised but not required; a frame whose callsigns contain anything
  but letters and digits is not listed. See `docs/DigitalModes-Window.md` ›
  IL2P packet.
- **Packet: FX.25 error-corrected frames are decoded (#593).** Some packet
  and APRS stations wrap each frame in FX.25, which adds check bytes so a
  receiver can repair a damaged frame instead of discarding it. The packet
  decoder (Digital Modes, the KISS TNC ports and Decode a Recording, at 1200
  and 300 Bd) now reads the eleven FX.25 formats in the Stensat FX.25
  specification (tags 0x01 to 0x0B: 16, 32 or 64 check bytes, repairing up
  to 8, 16 or 32 bytes of a block). A frame that only the error correction
  could recover is listed with an **FX.25** mark whose hover text says how
  many bytes were repaired; a frame the ordinary decoder also read is
  listed once. The meter line counts FX.25 frames and how many needed
  repair. Receive only. The specification does not state the Reed–Solomon
  field, generator or shortened-block layout; they were settled against
  recordings made by Dire Wolf 1.8.1's packet generator, run as a separate
  program. Those recordings (16, 32 and 64 check bytes at 1200 Bd, 16 at
  300 Bd) decode, and with dropouts cut into the frame they are repaired
  to the same bytes. Not yet heard off the air or checked against a
  hardware TNC. See `docs/DigitalModes-Window.md` › FX.25.
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/73 detections for the DMG, SHA-256 `f97ef57000a586df3bee7f5696e2112d8deb0f9fb48cf74543fd6d2dd45de50c`.

## New in 2026.1201_001

- **POCSAG and FLEX paging** (#566, [docs](docs/POCSAG.md)): Decode › Text & Messaging › Paging reads the pager channel at the centre of the span. POCSAG at 512, 1200 and 2400 bit/s and FLEX at 1600, 3200 and 6400 bit/s (2- and 4-level, every phase) are looked for at the same time. FLEX pages show the capcode (short and long addresses) with text, numeric, binary and tone messages; long messages are joined across frames and group calls are followed. POCSAG pages show the address and text, digits or, for a message that is neither, its codewords in hex. Decoded from off-air recordings made with an Airspy R2 on 152.600, 157.740, 929.6125, 929.9375 and 930.675 MHz. Pages stay in the window: they are not saved, published or uploaded. Needs a radio that tunes above 148 MHz. Receive only.
- **VDL Mode 2** (#563, [docs](docs/VDL2.md)): Decode › Text & Messaging › VDL Mode 2. D8PSK receive from ICAO Annex 10 on the tuned carrier: a channel filter, per-burst carrier and symbol-timing recovery from the unique word, the (25,20) header code, the scrambler, RS(255,249) with the octet interleaver, HDLC zero-bit removal and the AVLC frame check. Each checked frame is listed with its sender and receiver addresses, level, carrier offset and what it carries, in words; select a row to see every field and the octets. ACARS over AVLC goes to Aircraft Messages as a third link, VDL2, with the aircraft's 24-bit address and the ground station: multi-block messages are joined, retransmitted frames are dropped, and each message is published on MQTT as `decode/vdl2_acars`. XID frames are named (GSIF, handoff, link establishment, …) and their public and VDL parameters are decoded: airports, positions, timers, frame sizes, AVLC options, frequencies, ground stations, ATN router addresses. ISO 8208 packets are decoded from the public texts: packet type and channel, call addresses and facilities, the ATN mobile SNDCF call data, and uncompressed ES-IS, CLNP and transport headers; compressed ATN data is named as such and not decoded. The window also counts bursts heard and frames dropped for a failed check. Heard live on an Airspy R2 on 136.975 MHz in Boston on 30 November 2026: 74 checked frames from 120 bursts in two minutes. The first version decoded nothing off the air: it did not correct the carrier offset of each burst (up to 620 Hz here), and its bit order, scrambler, header length and length rule matched only its own test signal. A recorded burst is now a test fixture. In the same recording 24 ACARS messages reach the log and 2 retransmissions are dropped. Live on the same radio and channel, three five-minute listens gave 22, 31 and 36 messages: two joined from two blocks (one of 1,894 characters), the last seven blocks of a longer one (logged as partial, its start was missed) and 17 retransmissions dropped; one of the two-block messages is a test fixture. A label H1 message repeats its four-character origin marker (`#DFB`, `#T8B`) at the start of every block, heard in the middle of a number; a joined message, on any link, now keeps the marker once. No ISO 8208 packet has been heard (aircraft here use ACARS over AVLC), so the ATN decoding is tested with packets built from the specifications.
- **Radiosondes** (#565, [docs](docs/Radiosonde.md)): Decode › Radiosondes finds weather-balloon sondes in whatever part of 400–406 MHz the sampled span covers and reads up to six at once. Vaisala RS41 (4800 bit/s GFSK): frame number, serial, battery, model and frequency from the rolling configuration, satellite time, position and velocity; every block is checked by its CRC-16 and a block that fails is left out. Graw DFM-06 / 09 / 17 (2500 Bd Manchester, (8,4) Hamming code, both polarities, each tone through its own filter so that a signal level with the noise is still read): position, altitude, speed, direction, climb rate, satellites, the sonde clock and, as the DFM-17 sends it, the serial number; a DFM frame has no check sum, so a fix is listed only when it agrees with the one before it. The window lists each sonde with its last position, altitude, climb rate and drift, marks one that is falling, and exports CSV; sondes with a position are drawn with their track on Stations Heard; the session shows in Decoder Activity, and Decode a Recording reads sondes from an IQ recording of the band. Temperature, humidity and pressure are not decoded, RS41 frames are not repaired with their Reed–Solomon parity, an enciphered RS41-SGM is listed without a position, and the LMS6 is not supported (no description of its frame was found that does not come from a GPL decoder). A DFM-17 was decoded off the air on 2026-11-30 with an Airspy R2, and its position, altitude, climb rate, speed, direction, clock, satellite count and serial number agree with SondeHub's record of the same sonde from other stations; the RS41 has been checked on generated signals and a public recording only, and no other DFM model has been heard. Receive only.
- **978 MHz UAT receive decoder (ADS-B, TIS-B, and FIS-B)** (#564). Decodes 1.0417 Mbps CPFSK frames (`RS(30,18)` Basic ADS-B, `RS(48,34)` Long ADS-B, and 6×92 column-interleaved `RS(92,72)` Ground Uplink) over the shared `>= 2.0 MS/s` `WidebandRawIQSource` tap (Airspy R2 / Mini, `rtl_tcp`, single-tuner SDRplay) without changing host panadapter/audio rates. Parses DO-282B State Vector + Base-40 Mode Status (keeping TIS-B/ADS-R tracks distinct from own-ship UAT and 1090 MHz ADS-B) and Ground Uplink FIS-B APDUs (including 6-bit DLAC text METAR / SPECI / TAF / PIREP / WINDS / NOTAM reports and graphical product summaries). Adds `Decode ▸ Text & Messaging ▸ UAT (978 MHz)`, UAT/TIS-B Stations Heard map markers/trails, and `.uat` offline recording decode. Receive only. See [docs/UAT.md](docs/UAT.md). No 978 MHz signal was in range during testing, so this decoder has not yet read a real broadcast. Decode a Recording needs a file of 2.0 MS/s or more centred on 978 MHz.
- **ISM 433.92 and 915 MHz OOK/FSK sensor receive** (#568). Receive-only OOK envelope and 2-FSK burst demodulator fed from the sampled IQ span (`>= 48 kHz`), with an energy-gated whole-span multi-channel skimmer (up to 9 overlapping `160 kHz` slices + `15 ms` circular pre-roll ring buffer for spans `> 420 kHz`) and decoders for **AcuRite 592TXR**, **AcuRite 5-in-1 / Iris (`0x31` & `0x38`)**, **Oregon Scientific v2.1** (`THGR122N` / `WGR800` / `PCR800`), **La Crosse `TX141TH-Bv2`**, **Fine Offset `WH31` / `WH1080` / `WH65` (`0x24`)** (`433.92 MHz` OOK and `915 MHz` 2-FSK), **Itron ERT SCM & SCM+ (`0x16A3`)** utility meters (`902–928 MHz`), and public CRC-8 (`0x07`) **TPMS** broadcasts. Adds `Decode ▸ ISM Sensors` with quick-tune presets (`433.92`, `915.00`, `912.60`, `315.00 MHz`), active slice readout, a latest-reading-only Sensors view, an encoding-hint **Burst Log** (`OOK · PWM`, `OOK · Manchester`, `OOK · PPM`, `OOK · Pulsed`, `2-FSK · NRZ`) for unknown OOK/2-FSK transmissions, CSV export (including `encoding`), and **Decode a Recording** support (`.ism`). No vehicle history, no map plotting, no MQTT forwarding, no decryption, and no transmit; live wideband Airspy R2 streaming (`1.536 MS/s`, 9 slices across `433.92 MHz` and `912–918 MHz`, `0` dropped USB transfers across `> 150M` samples) verified clean burst detection and off-air Unknown `OOK · PPM` (~`670 bps` at `433.938 MHz`) / `915 MHz` Burst Log capture, while supported sensor protocols are verified on synthetic IQ and `.hiq` fixtures only (no known supported sensor broadcast heard during short live captures). See [docs/ISM.md](docs/ISM.md). No vendor specification is cited for these sensor formats, and no supported sensor has yet been decoded off the air: the decoders are checked against generated signals only. Utility-meter and tyre-pressure bursts are logged without their contents, and the decoder status line names the protocol and counts only.
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/72 detections for the DMG, SHA-256 `fd8b64f6e637c9f93e5eeecea0627361509b4c972af46dd55c01a222ce315571`.

## New in 2026.1130_003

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
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/72 detections for the DMG, SHA-256 `2c5746d6650a01047100b18ef5f4ae3a1944d1b5ee9f490fd43dde46ea9a9eaa`.

## New in 2026.1130_002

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
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/72 detections for the DMG, SHA-256 `9e50e7241eed7cc3aa034fcd5cb3dd30c32f04483db178460a332efb6df9d099`.

## New in 2026.1130_001

- **Cloud Router address** (#181): the Router field under `Station ▸ Cloud Router` starts with the HermitSDR pilot router, `router-p1.hermitsdr.com`, when no address has been saved. A saved address is kept, and a field you cleared stays empty. Nothing is contacted until sharing is on or you press Connect, and each still needs its credential.
- **Labels that stayed in English in Japanese, German and Spanish** (#557, [docs](docs/Localization.md)): the Feedback window's category choices and its details prompt, the first-run bandwidth choices and the header's Full / VPN help, the receive filter's sideband and phase names, and the Receiver Transcription command and window are now translated. So are the labels, panel titles and spoken VoiceOver names of the console's shared sliders, rows, pop-up menus and segmented controls, including the receive filter sliders, AGC speed, averaging and the workspace tabs, plus the Settings and transmit chain help added since the first translation. About 350 strings were added in each language. They are machine-produced against the same ham-radio glossary and have not yet been read by an operator who speaks the language. Help for individual choices inside some segmented controls and menus, and several labels in the transmit settings panels, are still in English.
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/72 detections for the DMG, SHA-256 `0fa09a04343761e2179615a1cd896f489f24b7e0e5a2331b51326079d41b9748`.

## New in 2026.1129_003

- **Japanese, German and Spanish interface** (#557, [docs](docs/Localization.md)): menus, window titles, buttons, switches, status lines, alerts, the macOS privacy prompts and the hover help are translated, about 7,500 strings in each language. Choose the language under **System Settings → General → Language & Region → Applications**. The translations are machine-produced against a ham-radio glossary and have not yet been read by an operator who speaks the language; front-panel names, mode names and Q-codes stay as they are. Text supplied by decoders, radios and services, some assembled status lines, the spoken status and the operator guides are still English. The main menus and minimum-size Feedback window were checked in Demo Mode in all three languages.
- **Hover help is available to VoiceOver.** In windows that draw the app's own help bubble, the text was shown on pointer hover only; it is now also the control's accessibility hint. German Demo Mode checks covered frequency entry, mode selection, filter adjustment and the S-meter.
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/72 detections for the DMG, SHA-256 `31ec91c23aa4d0cb9e395ac6334b7add5457aeae9ff36216a1d64afe48f43b63`.

## New in 2026.1129_002

- **Receiver Transcription** (`Decode ▸ Text & Messaging`): capture 15 seconds of main receiver audio and transcribe it in the original language. Ask The Crab can open the window on request. OpenAI and Gemini use their saved keys. With Claude selected, language identification runs on the Mac, and macOS 26 or later can transcribe languages supported by Apple’s on-device speech models. Soniox and ElevenLabs Scribe are optional speech-only providers with separate Keychain keys.
- **Airspy R2 native 10 MHz receive** and **Airspy R2 / Mini ADS-B** (rezolytics, #555): full-width spectrum, vectorized conversion and a pre-decimation 1090 MHz raw IQ feed. R2 10 MHz receive was checked on hardware. The Airspy ADS-B feed has been checked with synthetic frames.
- **TX Audio Chain and window scrolling** (#548, #549): every chain tile opens its editor, with inline controls and an always-visible position strip. App-wide scroll-bar visibility and shared scroll containers help keep controls reachable in small windows.
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/72 detections for the DMG, SHA-256 `457f3a24a80fee0aa9df4277b3f33933c4e2a9f0e3359457c746a70a629099ff`.

## New in 2026.1129_001

- **Cloud Router client, pilot** (`Station ▸ Cloud Router…`, #181, [docs](docs/CloudRouter.md)): register this station with a HermitSDR Cloud Router and share it without port forwarding, dynamic DNS or a public address. While a radio is connected the Mac reports to the router over an outbound connection; an admitted remote HermitSDR is relayed to the Hermit Remote server on this Mac. From another network, the same window connects to a shared station and listens with its own waterfall, DSP and decoders. The router forwards encrypted bytes only: the shack's pairing code and pinned certificate still authenticate every session, and the path is receive only. One station and one session per pilot router, relayed TCP only, admitted by a station credential on the shack Mac and a separate operator credential on the remote Mac (never the router administrator's sign-in). Off by default. Tested against an in-process router and a local build of the router service; not yet between two Macs on separate networks or with a radio.
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/72 detections for the DMG, SHA-256 `2e249e22dd34e0a325f1578ea19b986b17317b5e951c3f224e01635f0f175de8`.

## New in 2026.1128_001

- **1090 MHz Mode S / ADS-B receive decoder** (`Decode ▸ Text & Messaging ▸ ADS-B (1090 MHz)`, [docs](docs/ADSB.md), PR #542 by rezolytics, part of #472): decodes aircraft address, callsign, altitude, speed, track, vertical rate, squawk and position from an rtl_tcp dongle (2.0 MS/s) or a single-tuner SDRplay (3.072 MS/s), without changing the panadapter or audio rate. Aircraft table and message list with CSV and JSON export, an ADS-B layer with trails on Stations Heard, and ADS-B in Decode a Recording for IQ files of 1.9 MS/s or more. A position is plotted only after an even and an odd message within 10 s; a single message is resolved against that aircraft's own fix only while the fix is under 300 s old. Receive only. The contributor heard live aircraft once with an RTL2838 / R820T dongle on the first version; everything changed since, the SDRplay path and recording decode are tested on generated signals only. Check plotted positions against a known source before relying on them.
- **KiwiSDR / Web-888 network receiver** (#472, [docs](docs/KiwiSDR.md), PR #544 by rezolytics): type `kiwi://host:port` in Connect for a receive-only channel of about 12 kHz, resampled to 48 kHz. A password is typed once as `kiwi://:password@host:port` and kept in the Keychain; the saved address never contains it. A KiwiSDR is treated as a shared public receiver: tuning is sent at most eight times a second, the scanners, Recording Schedule and Receive Watch refuse to run on it, and a session nobody is using ends after 60 minutes (Settings ▸ Hardware ▸ KiwiSDR, 10 minutes to 8 hours). A kick, a time limit, a lost connection or audio HermitSDR cannot use disconnects with the reason shown. The contributor connected to one public receiver once; everything since is tested against a loopback server only.
- **Hover help everywhere** (owner request): every view file was audited and about 1,900 tips were added or rewritten, so each button, switch, slider, field and menu explains what it does, with its units, range and side effects. Fixed-choice menus and segmented controls explain each option when the pointer rests on it in the open menu, for example Shared processing / Follow mode, noise blanker, AGC speed, noise reduction, receive mode keys, SAM sideband, filter board, TX source, voice profile, compressor topology and keyer mode. Transmit tips state exactly when RF is sent and when a control does not arm or key.
- **Reference Beacon Lock** (Radio menu, #483, [docs](docs/ReferenceBeaconLock.md)): follow a drifting converter. A beacon of known frequency attached to a transverter profile is measured from the span the radio is already sampling and the receiver is shifted by its offset, continuously. Lock state, correction, drift rate, a 24-hour chart with CSV export; holds on loss and glides back on relock; a change larger than the jump limit waits for you to confirm it. QO-100 preset with the three beacons (frequencies taken from the AMSAT-DL band plan), the narrowband band plan on the strip and a receive-only 9750 MHz LNB profile. Receive only: it never changes a profile's stored offset, the transmit frequency or the TX policy, and it is off while a transmit-enabled profile is armed or the transmitter is keyed. Off by default. The panadapter scale is not yet shifted by the correction, and only the main receiver is corrected. Tested on generated signals only.
- Duwalami: the guide and the message detail panel say that Verified means the text was signed by a key you marked verified, and that the time, recipient and mode are not signed, so a recorded message can be replayed and still show Verified.
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/72 detections for the DMG, SHA-256 `fe716856865ec9bb0de695883148331e193cd6721c39a945f2402f3a831216e9`.

## New in 2026.1127_003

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
- Web Console: muting the shack speaker does not silence remote listeners, and never did; the page and its guide said the opposite and are corrected. The Control API guide is corrected the same way.
- FM DX Catalog CSV export: two new columns, `best_level_dbm` and `last_level_dbm`, after `tag`.
- The app registers the `hermitsdr://` link scheme (receive tune links only).
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/72 detections for the DMG, SHA-256 `f105834c6b346daa1d52ea35807d0e338c2b97a29c65370b3fda687ca4503801`.

## New in 2026.1127_002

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
- TX Audio Chain: click anywhere in a stage tile to open its editor (User EQ, Gate, Compressor, De-esser, FX, Limiter), not only the small sliders icon. The latch on each tile now reads BYPASS and keeps its own click.
- Drag a receive filter edge in AM, SAM, DSB, FM or NFM to move both edges about the centre. Option-drag moves one edge, as a plain drag did before, and Shift-drag slides the passband in any mode (#495).
- Reference-data downloads each have a size cap applied while downloading and a total time limit, including the NOAA Kp and solar-flux fetches, the KC2G MUF list, the space-weather products, PSK Reporter retrieval and the LoTW confirmation report (#401).
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/72 detections for the DMG, SHA-256 `6c37ed2619924f406532951926653339fd3cce67f4a337a191431751dc143d8b`.

## New in 2026.1127_001

- **HFDL (High Frequency Data Link) receive decoder (#410)** (`Decode ▸ Text & Messaging ▸ HFDL (Aircraft)`, [docs](docs/HFDL.md)): clean-room ICAO AMCP/5-WP/72 Appendix C & D physical, link, and subnetwork decoder across all eight waveforms (`300 / 600 / 1200 / 1800` bps × `1.8 s / 4.2 s`), dual `A`/`M1` differential sync (`±250 Hz` CFO tolerant), `T/2` adaptive NLMS equalizer with probe tracking, 120-symbol descrambler, soft `K=7` Viterbi FEC, ITU-T X.25 FCS-16, SPDUs (active-frequency masks with bit-0-highest mapping & UTC TDMA frame), UL/DL MPDUs, multi-BDU segment reassembly, live System Table (`FF D0`), aircraft positions/performance (`FF D1`/`D2`/`D5`), and enveloped ACARS (`FF FF`). Includes the multi-channel `HFDLSkimmerCore` / `HFDLSkimmerEngine` IQ passband skimmer (`Sendable`, zero new `@unchecked Sendable`), Stations Heard map layers (active/idle ground stations and 2-hour aircraft tracks), and `Decode a Recording` support for both single-channel (`.hfdl`) and whole-span IQ (`.hfdlSkim`). Verified against 14 real off-air SigIDWiki bursts (300/600/1200 bps) and published ICAO hex dumps; receive-only.
- Reset voice processing to recommended settings and remember separate SSB, DSB, AM, and FM/NFM settings in Follow mode. Shared processing retains existing setups.
- Open User EQ, Gate, Compressor, De-esser, FX, or Limiter controls from TX Audio Chain. The editor shows the stage input spectrum, overlays the EQ response, and offers speech presets for adjustable stages.
- Pool PR and `main` CI (`ci.yml`) across available self-hosted Apple-silicon macOS runners (`damon-m5-studio` and Waimea) unless pinned with `HERMITSDR_MACOS_RUNNER`, while keeping release and extended workflows Studio-first by default.
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/72 detections for the DMG, SHA-256 `0a8708a1b4fd82794de67488eccf227362fec041b3cbbb72a0da3849ed036ddd`.

## New in 2026.1126_001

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
- Renamed YouTube Streaming to Live Streaming in the Station menu, window and feature catalog to reflect its YouTube, Twitch, Kick, Facebook Live and custom RTMP(S) destinations.
- Find radios in separate Network and USB / Serial sections with independent Rescan controls. The chooser lists detected radios and scans attached devices on startup.
- Group Decode and Log commands in native submenus. Decoder tool windows can be moved independently, and Contest Logger and Contest Calendar have distinct names.
- Skip Core Audio input enumeration on USB scans with no Kenwood TH-D75 serial interface.
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/74 detections for the DMG, SHA-256 `2f6445ce0eaf9aa1ee49a23f5ef50ecb1d17c5fba04a5cb96f8d1e92ed3e5b01`.

## New in 2026.1125_001

- Drag the spectrum and waterfall divider, dB scale, and frequency ruler to adjust the display. Switch between split, spectrum-only, and waterfall-only views. See frequency and signal level at the pointer, filter cutoffs while dragging, and a one-click return to an off-screen VFO.
- The segmented S-meter is back under VFO A. The Phosphor Rail needle meter shows signal, estimated noise, and SNR, with LED afterglow. The Thanksgiving riverbank responds to pointer movement. Signal Inspector and Signal Notebook open in a movable panel.
- Open .hiq recordings from Finder, see available recording time, press ? for current shortcuts, and optionally control receive audio from macOS Now Playing.
- Adds receive-only SDRplay RSPduo single- and dual-tuner operation, with VFO B SUB and coherent diversity, plus more SDRplay RSP models. Bias-T needs fresh confirmation after the helper restarts. See the [SDRplay guide](docs/SDRplay.md) for models, rates, and hardware coverage.
- Adds FM noise squelch, improved CTCSS filtering, 2 m and 70 cm receive controls, and wider sample rates on supported SDRplay and Airspy receivers. See the [Airspy guide](docs/Airspy.md) for model-specific limits.
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/74 detections for the DMG, SHA-256 `cd56da9fa4c63dc6dff4b968c66d0490d731390283b4d6c060d6ec667a43bf2e`.

## New in 2026.1124_001

- Native macOS `IOUSBHost` receive-only support for **Airspy HF+ / HF+ Discovery** (`0x03EB:0x800C`, HF and VHF up to 260 MHz, 48–768 kS/s; live-validated on firmware `R3.0.2-BB`) and **Airspy R2 / Mini** (`0x1D50:0x60A1`, 24 MHz – 1.7 GHz, 48–1536 kS/s, physical R2/Mini hardware validation pending) with no external helper or third-party driver libraries. Includes automatic USB discovery, per-radio settings persistence, HF AGC/preamp/attenuator/Zero-IF DSP shift, R2/Mini linearity/sensitivity/manual gain + confirmed bias-T controls, and clean-room `Fs/4` real-to-IQ conversion ([docs](docs/Airspy.md)).
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/73 detections for the DMG, SHA-256 `bd6c7bd59d4ee2b4097e1011b243c4280338472c10e4071320a50b62e96da372`.

## New in 2026.1123_001

- Receive conventional VHF AM ACARS in Digital Modes or decode a recording offline. HermitSDR lists checksum-validated text blocks with aircraft registration, label, mode and block ID.
- Ask the Crab can diagnose silent or misrouted receive audio locally and show the relevant Mute, Volume, Squelch, DSP, Output, or Connect control.
- Inspect Signal selects a time and frequency range directly on the waterfall, shows any overlapping RF Vision measurements, and can explain them with Apple Intelligence. Save notes and IQ to the local Signal Notebook, open an offline decoder, or audition two receive filters on the same clip.
- Gemini and OpenRouter backends for Ask the Crab, with separate Keychain credentials, setup links, model selection, and session usage reporting.
- Settings moves to the far left. The radio dropdown groups pinned and discovered radios, open receivers and available slots, and named stations that can be launched or brought forward.
- Console clocks sit side by side at the right edge of the header next to TX status, with bright blue seven-segment dates beneath their respective times and fainter unlit segments.
- The local clock setup gear sits below the seconds display. A glowing cyan Settings button opens the app settings.
- The compact console gives the waterfall more height. Zoom, Auto range, Floor and Ref share a single row at the waterfall’s lower edge.
- A configurable Meter Bay uses spare tuning-strip width for an analog S-meter and PA health by default. Meter choices are saved with Console Layout Presets.
- Settings opens in a larger, two-column window with General, Station, Hardware, CAT, Remote, AI & APIs, Logging, and Automation tabs.
- AI & APIs groups Ask the Crab providers, Control API and Local MCP. The Crab's gear links to the tab. Provider setup links and the public AI guide are available alongside a local, per-session model and token usage summary.
- Updated the shared-program and header smoke fixtures to exercise station-window dependencies and radio-switch safety.
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/73 detections for the DMG, SHA-256 `63eb12379deba3f080c56146d4bbcfddb1bf7a6abb08357eabcfe4195c07d469`.

## New in 2026.1122_001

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
- **Time Signal now decodes WWV / WWVH on a fading signal.** It used to need a minute in which all 60 seconds read perfectly, which short wave rarely gives (operator test, 2026-11-22: a strong 15 MHz signal, no decode). It now combines the last fifteen minutes second by second, so a second that was unreadable in one minute is taken from the minutes where it read cleanly. Expect a first time after about five minutes and a confirmed one a few minutes later; a clean signal still confirms in two. WWVB works the same way. A time is confirmed only when the minute before gave the time one minute earlier, and an unconfirmed time is never compared with the Mac's clock. The window says how many minutes each time was read from and shows a colour legend under the seconds strip. Tested on generated signals only; not yet confirmed on the air.
- **Streaming: keyframes every 2 seconds, whatever the frame rate (#449).** A window delivering 10 frames a second used to get a keyframe every 6 seconds, past YouTube's 4-second limit. A still window, which used to send no video at all, now repeats its last frame five times a second.
- **Streaming: you can see when the upload falls behind.** Each destination shows kbit/s sent, how much is waiting (in seconds of stream) and what was dropped. Video is dropped once about 1.5 seconds is waiting (it was about 7), the log says when that starts and stops, and the picture resumes on a keyframe requested for the purpose. A stalled connection is reconnected after 10 seconds instead of about a minute; a stopped capture or encoder is reported, not reconnected.
- **Streaming: audio never stops.** With the radio disconnected the stream carries silence, and audio no longer comes back behind the picture.
- **Stream-key mode says SENDING, not LIVE**, until a service confirms it. With a Google sign-in saved from account mode, HermitSDR asks YouTube (read-only, switchable) whether the key belongs to your channel and whether it is receiving, and shows KEY NOT FOUND, NO DATA or LIVE with YouTube's Stream Health. Not yet seen on a real YouTube stream: every streaming check ran on loopback, generated frames and constructed API responses.
- TH-D75: after the first connection to a USB endpoint, connecting restores the frequency and mode last used in HermitSDR and tunes the handheld to it, instead of adopting the handheld's knob frequency every time. Receive-only.
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/74 detections for the DMG, SHA-256 `74c42b8b55ce78148dacc3e6db30028f82b6bee2b23ae697c835645646c22393`.

## New in 2026.1120_001

- **TH-D75 USB receiver.** Native 12 kHz IF reception with a 15 kHz RF window, software FM/SSB/AM/CW reception, fine tuning, session backlight and optional GPS output. [Setup](docs/KenwoodD75.md).
- **Uniden SDS100 controls and RDF.** Independent USB receive control, live frequency/channel metadata and a separately qualified RSSI layer; audio plays on the scanner. [Setup](docs/UnidenSDS100.md).
- **Tagged RDF surveys.** On-demand Sample here, reusable manual speaker tags, per-receiver GPS/position snapshots, offline or optional Apple Maps strength overlays, and CSV/GeoJSON export. Colors show sampled antenna positions, not an emitter-location estimate. [Guide](docs/RDFSession.md).
- **Native TH-D75 packet/APRS console.** Separate USB KISS session for readable AX.25/APRS receive data and one explicitly operator-confirmed ARM/Send. Queued RF and delivery remain unconfirmed; live packet RF has not been validated. [Details](docs/KenwoodD75.md).
- **iPhone location link.** The Mac receiver accepts explicit local GPS sharing; the companion requires separate developer installation, with no App Store/TestFlight distribution. [Setup](docs/iPhoneLocation.md).
- **Validation limits.** D75 weather tuning/audio and SDS100 control were exercised on hardware. Satellite fixes, road surveys, IF gain calibration, packet RF and physical iPhone background operation remain operator acceptance checks.
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/74 detections for the DMG, SHA-256 `2cce50b893a972dab0e413a29b9b82d2a5f17b45909b50f36ef358c36fbb4d6b`.

## New in 2026.1117_001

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
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/74 detections for the DMG, SHA-256 `78d57bd9f7ec8c5d2e5af581b72c11c9481e5fd5ae4fe40284f2de099e77c130`.

## New in 2026.1116_001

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
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/74 detections for the DMG, SHA-256 `f56efacf58f23451954b243d6d31f506ef4a76f5d834583f37c7c8fdb7c0358a`.

## New in 2026.1115_001

- Band plan strip on the panadapter. A thin coloured strip above the
  frequency scale shows CW, data, phone, beacon, satellite and broadcast
  segments, with band edges and clickable FT8 / FT4 / WSPR / JS8 / SSTV /
  QRP labels. US licence classes, IARU Region 1, 2 and 3 (160–10 m) and
  the broadcast bands are included; your own segments go in a
  `BandPlan.json` file. On by default; switch it off in the Display popover.
- RF notches that stay on their frequency. Right-click a carrier on the
  panadapter: the notch follows that radio frequency while you tune, change
  mode, use RIT or change CW pitch. Depth, width and "Remember for this
  radio" are in the notch's menu. The narrowest effective notch is about
  130 Hz. Digital decoders do not hear these notches unless you ask.
- Voice squelch for SSB and AM. Squelch is now Off / Level / Voice: Voice
  opens on speech rhythm, not signal level, so band noise stays quiet on a
  net or calling frequency. Decoders are never gated by it.
- Record only when open (Radio › Gated Recordings). Audio recordings can
  keep just the transmissions: one file per transmission named by UTC,
  frequency and mode, or one compacted file with a cue list. Half a second
  before each opening is kept. Off by default.
- Signal History (Radio menu). A chart of the tuned signal's level, noise
  floor and SNR from one minute to 48 hours, with automatic markers for
  frequency, band, mode and antenna changes, A/B interval statistics, and
  CSV / PNG export.
- Auto RF gain now comes back. With Auto on, attenuation is added while the
  ADC overloads and is taken off again in steps after 30 quiet seconds; your
  RF gain setting is never rewritten. An AUTO ATT chip shows what it is
  doing, and the value is remembered per band.
- Contests window (Log › Contests). Contests on now and in the next four
  weeks from a calendar file you import (.ics or JSON), with reminders, an
  optional "On now" chip and "Open in Contest Logger" for the supported
  rule sets. No contest list is bundled and none is fetched by default.
- Heard by. An opt-in layer on the Stations Heard map shows who reported
  your callsign, from PSK Reporter and from RBN / cluster nodes you already
  have connected, with a per-band summary, a bearing plot and CSV export.
  Off by default; a PSK Reporter request carries only your public callsign.
- Independent receiver windows now say when Diversity RX is pausing them,
  instead of showing "Waiting for IQ". They were validated live on an
  ANAN-7000DLE (two windows, separate outputs, rate change, reconnect).
- No transmit behaviour changed.
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/75 detections for the DMG, SHA-256 `46c17994fa2af12c69f4a9c232f27ecf873b15f0ca02ffbd0edacd2a4c8a61bd`.

## New in 2026.1114_001

- A new CW decoder. Morse is now copied by a neural network (hermitCW) that
  replaces the old decoder: same CW toggle, same window (Decode › CW
  Decoder), CW mode only, receive only. The station no longer has to be
  zero-beat: the decoder follows the keyed signal within ±150 Hz of the
  receive pitch, and the window shows the sending speed and the pitch it is
  following. It copies hand-sent, fading and weak code that the old decoder
  turned into noise.
- OmniSkimmer copies every CW signal with the same network. Rows now read
  as text you can follow: callsigns, exchanges and ragchews across the whole
  span at once. A channel of noise or of RTTY tones stays empty. Up to 64
  rows.
- Characters the decoder is unsure of are left out, so noise in a narrow
  filter no longer prints a trickle of stray letters.
- MUF for your location. A MUF chip sits beside Kp and SFI: the maximum
  usable frequency over your station grid from ionosonde soundings of the
  past hour. Hover for the highest band below it and the ionosondes used.
  It needs the Grid in Settings › Station; "Show MUF for my grid" there
  switches it off. The public ionosonde list is downloaded from
  prop.kc2g.com every 15 minutes and your grid is not sent.
- Click the "seq err" counter in the status bar to reset it to zero, so the
  next change you make has a fresh reference point.
- The seq-err tooltip now says what was lost: packets that never arrived,
  packets that arrived late or twice, and how long the stream was silent
  before the most recent break.
- The tooltip also warns when the stream needs gigabit Ethernet. An ANAN at
  1536 kHz with the skimmer monitors is about 88 Mbit/s on the wire; adding
  SUB asks for more than a 100 Mbit/s cable or switch port can carry, and
  the count then climbs continuously.
- CW decoder fixes: text from a signal you had already left is no longer
  printed after switching CW off or retuning; Decode a Recording no longer
  loses the last character of a file that ends right after it.
- No transmit behaviour changed.
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/75 detections for the DMG, SHA-256 `f5a486317d7eda1f658dd1328d58e696648f70add5d0b827d9b9269cb2464860`.

## New in 2026.1111_001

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
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/75 detections for the DMG, SHA-256 `5384441aa0499e01da4014aac0caeb237be03c4e5b7946878023b56f080fe27a`.

## New in 2026.1110_001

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
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/75 detections for the DMG, SHA-256 `f15ea028cda0d2b347436719931c29b1457297a8222ca15214cb074f2ffde267`.

## New in 2026.1109_002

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
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/75 detections for the DMG, SHA-256 `71c3ede8bd7b18ca297c27acc2df9efaf180bda3cd98d92419cd8eb8f8b3737f`.

## New in 2026.1109_001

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
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/75 detections for the DMG, SHA-256 `c2b6f97ed651cf5ad93550c58228c722251d169b61c44dbf76a2a7222c9dea0d`.

## New in 2026.1108_004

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
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/75 detections for the DMG, SHA-256 `803035236ccf296a74b8945ed8a9b2396dfe48153ea469afa3add5dc95ec5b7a`.

## New in 2026.1108_003

- Offer the FLEX-8400 transmit path on every supported FlexRadio model (FLEX-6300, 6400/6400M, 6500, 6600/6600M, 6700, 8400M, 8600/8600M) running SmartSDR 3 or later: USB, LSB, AM, FM, NFM and DAX digital modes with microphone or Input Mixer audio, ANT 1/2, radio-limited drive, native TUNE and two-tone. These radios follow the FLEX-8400 contract on assumption and are labelled TX ASSUMED until a dummy-load session confirms them; the radio's reported power ceiling, antenna, mode, slice rate, interlock owner and a finite TX timeout are still verified before and during every over.
- Follow the DAX TX slice rate the radio reports: 24 kHz slices are decimated as before and 48 kHz slices are fed directly, with the matching packet class and pacing.
- Add CW transmit on FlexRadio: the radio keys its own carrier from HermitSDR's keyer, paddles, keyboard and CAT `send_morse`, with the radio's break-in turned off for the over, its pitch and speed set from the keyer, MOX held by the transmit coordinator and HermitSDR's own sidetone kept. Assumed from the SmartSDR API documentation, not yet bench-validated.
- Add live FlexRadio transmitter telemetry: forward and reflected power, SWR and PA temperature from the SmartSDR meter stream drive the console power/SWR meters, the TX window cells, the PA temperature cell and SWR protection during a Flex over, with no calibration required.
- Add FlexRadio TX relay control: the OC output matrix's transmit row drives the radio's TX1/TX2/TX3/ACC TX relay enables (OC1–OC4), written only on change, read back, and restored on disconnect.
- Add FlexRadio antenna tuner support: ATU TUNE and ATU BYPASS in the TX controls with the radio's tuner status, shown only when the radio reports an internal tuner and gated like TUNE.
- Add FlexRadio transmit filter programming: voice and data overs set the radio's TX filter from the selected TX profile passband, verify the read-back and restore the previous edges on release.
- Bench 2026-11-08 on the FLEX-8400: write the TX relay enables after the transmit slice is on its band (SmartSDR stores them per band) and restore that band's values before the slice is removed; stop waiting for a `break_in` status echo the radio never sends, which delayed every CW over by 1.5 s; keep per-band `interlock band` tables apart from the live interlock; give status read-backs 1.5 s instead of 300 ms and name the read-back that failed.
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/75 detections for the DMG, SHA-256 `1989c0af6295dae4c5e8fceb0be6ec5583e2e445a8edb33044dc05773c8028d9`.

## New in 2026.1108_002

- Add a receive-only FlexRadio preview for the FLEX-6300, 6400/6400M, 6500, 6600/6600M, 6700, 8400M, and 8600/8600M. The preview uses SmartSDR LAN discovery and one DAX IQ receiver on ANT 1 at 48, 96, or 192 kHz. Physical validation on the additional radios is pending.
- Require the SmartSDR control connection to confirm the discovered model before opening an IQ stream. Transmit still requires a FLEX-8400 with SmartSDR 4.3.16.42034.
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/75 detections for the DMG, SHA-256 `99da4557822e37ba7253f109bb3bd444885e24d8646717f4fe5a94fb3c37776e`.

## New in 2026.1108_001

- Add FLEX-8400 transmit controls for USB, LSB, AM, FM, NFM and DAX digital modes on SmartSDR 4.3.16.42034. Supports microphone and Input Mixer, ANT 1/2, radio-limited drive, native TUNE, and an SSB two-tone test.
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/75 detections for the DMG, SHA-256 `79c14a3d07dadca7fe4e6283d6ce81a66a2f42a96226f2090bd777000b1eeb1a`.

## New in 2026.1107_006

- Mix up to eight running apps with separate input meters, faders and mutes. Blend them with the microphone using its own fader and mute.
- Start and route selected app audio with one button in TX Controls.
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/75 detections for the DMG, SHA-256 `9dd5163f3fe56d1ca94a00b04e5f8457a39a5f3e2953b1637d03611bd50232c8`.

## New in 2026.1106_002

- Open independent receive windows on supported Protocol 2 receivers.
- Preview IC-7610 LAN receive, including audio and scope, and monitor Meshtastic
  nodes over TCP or USB. These integrations still need broader hardware checks.
- Preview satellite Doppler and transponder mappings, and add explicit Hamlib
  rotator point and stop controls.
- Inspect recorded RDS and stereo FM, channelize offline RX-888 captures, and
  inspect Ozy, RX-888 and Saturn hardware or firmware data offline.
- Check Metis application gateware size, checksum and block layout, and
  simulate its bootloader exchange offline.
- Bound video and RTMP buffering, tighten camera shutdown, and reject oversized
  offline transmit-latency imports.
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/75 detections for the DMG, SHA-256 `811fb2ddb87c7b25d0b602bceecf583914ef207127187185504286aa96beec73`.

## New in 2026.1106_001

- **First FlexRadio support:** discover a FLEX-8400 on the same LAN and receive on ANT 1 at 48, 96, or 192 kHz. The SmartSDR DAX IQ stream powers the live waterfall, Mac audio, decoders, and IQ recording. See the [FLEX-8400 setup guide](docs/FlexRadioBringUp.md).
- Hardware tested on an 80 m dipole with SmartSDR 4.3.16.42034. This first release supports one local receive stream. Transmit, SmartLink, and other FlexRadio models are outside this release.
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/75 detections for the DMG, SHA-256 `1de636ca4e7755b0181607f3fd75473559a3d9717ae29f60b4225a5b57b063fc`.

## New in 2026.1105_002

- English is the default. Menu titles, connection labels and frequency entry are translated into 40 locales. Frequency entry accepts regional decimal separators and Unicode digits. See [language and regional input](docs/Localization.md).
- Use multiple MIDI controllers together. Learn separate mappings and route feedback to the matching device. See [MIDI Controller](docs/MIDIController.md).
- Ask The Crab gives a read-only review of the configured SSB voice chain. Local MCP clients can review opt-in, expiring snapshots, run offline SSB experiments and inspect receive diagnostics. See [Local MCP](docs/LocalMCP.md) and the [SSB Profile Laboratory](docs/SSBProfileLaboratory.md).
- The waterfall skips a busy GPU submission and catches up on queued rows. History resizing frees obsolete shift storage, and CPU/GPU monitoring does less work per poll.
- Plan a [DXpedition](docs/DXpeditionCalendar.md), generate an [HF path outlook](docs/HFPathOutlook.md), sync [Club Field Day](docs/Contest.md) journals over a private LAN, and decode [RDS/RBDS](docs/RDSOffline.md) from recorded FM.
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/75 detections for the DMG, SHA-256 `f26ba65594cc8079aa613561f3e6aa235d238224d1f4d0f7725ff0d9fec30d27`.

## New in 2026.1105_001

- Show whole seconds in the console clock and avoid recursive native slider
  sizing. Use one scrollable tuning bank at a time to reduce console layout work.
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/75 detections for the DMG, SHA-256 `389bab587750edb7332c3062b1e1b2162a6a15b96f26b5c3bf90f98605468b42`.

## New in 2026.1103_001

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
- Tab capture rejects delayed end/start callbacks from previous captures, so
  an old stream cannot stop its replacement after a manual reconnect.
- Control API client disconnects now remove their session TX approval and
  notify the remote TX owner immediately, matching server-initiated closure.
  The wire lease remains the independent fallback for a stalled UI.
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/75 detections for the DMG, SHA-256 `79179a255d8b779bb8c37f621f4dc39109e44ba2c4dce99d5e75a398a8b6914e`.

## New in 2026.1102_002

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
- `docs/QSLSync.md` (mirrored): sources and the exact documented queries,
  the per-account ledger and cursor rule, matching rules, what Apply writes,
  where confirmations show, and the fixture validation. (#323)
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
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/75 detections for the DMG, SHA-256 `aa79b7c3f93b85cd08868153a2fc102d9617f5ab24b0156e7a195cfe3740f6d3`.

## New in 2026.1102_001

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
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/75 detections for the DMG, SHA-256 `a85ddf4b81e6608f3b0fbb2d70e86831ff9be6879fa882292bcbd325b0fe5461`.

## New in 2026.1101_001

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
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/75 detections for the DMG, SHA-256 `452be153481f92264f5c544d6af993661814e88f2f532cef8793e3987409567a`.

## New in 2026.1031_001

- Slim, square meter divisions with denser spacing and crisp pixel-aligned edges.
- Read-only TX processing detail: expander/de-esser reduction, signed AGC gain, per-band compression, SSB CESSB clipping and pre-limiter band energy, with explicit unavailable/stale states.
- Matching Zoom/Floor/Ref controls, inline Width/Shift/reset with full filter options, left-side clock labels, bottom Space weather and blue/red Chakra Petch dial defaults that preserve saved choices.
- Correct ANAN drive/sensor descriptions and unavailable temperature readings; keep meters and latency maps current after state changes. Give filter options an opaque palette background for readable Light/Dark controls.
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/75 detections for the DMG, SHA-256 `f33e0331b200dd5de382550302c5b029c9acd4d9fae4ded424fc6dbcce3f4eac`.

## New in 2026.1030_001

- Add a detailed Claude handoff for the multi-radio/DJ mixer, Korg controller,
  shared audio and call-in work, with commit/release boundaries, portable
  validation evidence, an illustrative UI preview and remaining acceptance.
  The new transmit audit remains on stage/309-shared-program for review;
  no new public DMG or transmitter implementation is promoted by this sync.
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/75 detections for the DMG, SHA-256 `4731fe9d4fd029a5e2bd61656efa16b5b19a353dd3c078d9419a568543f1e0e7`.

## New in 2026.1029_001

- **Remote Guests.** Connect Zoom or a SIP calling app to Input Mixer through two separate virtual audio routes and physical headphones. The calling app handles telephone numbers, answering, holding and hanging up. All callers share one guest channel in this first prototype.
- **Private monitoring and caller return.** Preview guests before admitting them, use private host talkback, and select microphone, Media Deck and receiver sends for the mix-minus return. A persistent banner shows admission/talkback and provides Stop.
- **Several radios on one Mac.** Create separate station instances and share the master's admitted mixer program with followers. Each radio retains its own mode, final processing and ARM/PTT controls; LAN followers and linked group PTT are future work.
- **Mixer and controller controls.** Three strips have faders, mute, EQ, optional voice compression and effects. The nanoKONTROL2 Call-in Mixer layout adds three faders, three FX-amount knobs and three momentary mutes; MIDI Learn exposes 33 strip targets.
- **Setup help.** Guided windows, tooltips and offline help are included. See [Remote Guests](docs/RemoteGuests.md), [Shared Program](docs/SharedProgram.md) and [MIDI Controller](docs/MIDIController.md).
- **Validation scope.** Software tests, lifecycle/sanitizer checks, signed builds and isolated startup/update recovery gates passed. Actual calls, physical audio routes/controllers and multi-radio RF remain operator-assisted acceptance.
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/75 detections for the DMG, SHA-256 `e7cb1100e944130d2a8dd09a2c6162844c96d14e9b0f201d78f4ed33eb5de611`.

## New in 2026.1028_001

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
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/75 detections for the DMG, SHA-256 `96237ba7fa4bb8a3b2eaf91d600144a4cc8664e996dd4eb5f9a8b4d880b41910`.

## New in 2026.1027_001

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
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/75 detections for the DMG, SHA-256 `663d009ee2be3dd8ec86feab1be1457817b8d74bc93cb564a455d400bb7bd794`.

## New in 2026.1026_002

- DVR and SigMF exports keep the sample selection shown in the save preview, even if the recording grows while the panel is open. Replaced, shortened or changed-header recordings are refused before saving.
- Automatic uploads wait for the current complete local contact save, so a late older save cannot publish superseded report or location fields. Wavelog boolean counts cannot falsely claim acceptance, and busy replies now understand HTTP-date retry delays within the existing bounds.
- Linked or nonregular QSO outboxes are preserved as unavailable, with reads capped at 32 MiB. Local contacts remain available for deliberate recovery.
- Fix five newly reproduced software bugs (#301–#305). Existing hardware, peer-CAT and real-account acceptance remains separate. No transmitter behavior changes.
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/75 detections for the DMG, SHA-256 `f674ae7b0b69c5d89c41cac14be9d65ca207ce9d6267d7a725035ff1f1e2de80`.

## New in 2026.1026_001

- Scan named lists of existing bookmarks with per-memory receive settings, bounded dwell and receive-power activity hold, hysteresis/hang, Skip and temporary lockout.
- Pause on manual tuning, changed receiver/session or another owner; explicitly Resume, Keep current or safely Restore. Start refuses replay, linked SUB, manual recording and armed or active transmission. Scanning never starts automatically after relaunch or reconnect.
- Prefer in-span tunes and show unavoidable center retunes and their history/DVR consequences. Native controls and a bounded UTC activity list support Dark/Light layouts and keyboard access. [Read the scanner guide](docs/BookmarkScanner.md).
- Live radio settling and listening remain separate operator verification. This release does not merge staged transmit changes.
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/75 detections for the DMG, SHA-256 `28d44291b82afd917d2b21009badcd8675fcb336a3a4f232b9cba475eee48d7a`.

## New in 2026.1025_001

- **Choose the cleaner SAM sideband.** Main-receiver Both / Upper / Lower RF selection, a visible U/L status and selected passband, saved receive presets, and preserved C-QUAM preferences. Single-sideband audio is mono and adds 10.7 ms. Bench-tested limits and remaining live listening acceptance are in the [SAM guide](https://github.com/dzcassell/HermitSDR-releases/blob/main/docs/SAMSideband.md).
- **Exchange IQ recordings through SigMF.** Import local fixed-rate `cf32_le` / `ci16_le` sibling pairs for replay or offline decoding, and export a selected native recording/DVR interval as `cf32_le`, with RF/UTC/size preview and personal metadata omitted. Native `.hiq` capture stays the same. See the [interchange guide](https://github.com/dzcassell/HermitSDR-releases/blob/main/docs/IQImport.md).
- **Clearer filter controls.** Signed audio-notch handling follows the selected SAM side while retaining the opposite RF notch; selected passband paint respects the IF edge. The 20 kHz readout and Filter phase label fit the native popover in Dark and Light.
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/75 detections for the DMG, SHA-256 `d665aae6987d0b5482e101a179ee9a31f7d3b6d514c2b0ac671d4275cdc494a5`.

## New in 2026.1024_001

- Rebuild Harvest Vortex and Midnight Noel as moonlit woodland dioramas with
  four fog-separated forest planes, a rippling stream, warm cabin windows,
  shaded harvest objects and a volumetric evergreen with individual lights.
  Leaves tumble through different depth planes; snowfall mixes fine distant
  crystals with soft near flakes. Add occasional waving crab visitors,
  Christmas sleigh/reindeer and meteors, with an independent saved toggle.
  Keep signal overlays, high contrast, Freeze and Reduce Motion independent
  of the scenery; expand actual GPU checks to exercise the cameos (#227).
- Publish a [DSP comparison page](https://hermitsdr.com/dsp-comparison.html)
  covering HermitSDR and Warren Pratt's WDSP
  2.11, verified adoption, measured inference limits and the optional NNR
  roadmap. Mark NNR as coming soon, not included in this release (#299).
- Mirror the comparison page with the public release documentation and link
  it from the website and README; deploy the tagged page atomically with
  the release card. This installer also includes the recording
  memory, Carrier Sleuth and optional QSO upload changes in 2026.1023_002/003.
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/75 detections for the DMG, SHA-256 `163d9614743b250321058a53435eebbcf3de87de621089d47c5a41e7146be3e6`.

## New in 2026.1023_001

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
- Record the verified 2026.1022_001 publication (release run 39793481845, DMG
  sha256 0ace24c7…1c06, VirusTotal 0/75, mirror e0391f9/0451ad9, website
  14:42Z) and mirror the two new operator guides (receive filter phase, logger
  broadcasts) to the public repository.
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/75 detections for the DMG, SHA-256 `9f5385daaee059e1def9eaab499edf063238986bfbfec3cc526adc5bfe74e7d6`.

## New in 2026.1022_001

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
- Quick repeated clicks on a dial digit no longer have to open the MHz entry:
  the step menu gains **Double-click a digit types a frequency** (on by
  default). Off, every click on a digit steps, and a double-click on the
  decimal point or the MHz label still types a frequency (#259).
- Record verified 2026.1020_001 publication, exact-source CI/Extended recovery,
  fresh clean notarized DMG, independent public startup/full rollback, public
  guides/HTTPS synchronization and nine scoped software issue closures.
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/75 detections for the DMG, SHA-256 `0ace24c75282ac5d767488cf78beacbe44da7a6354f250210b88f0a3733a1c06`.

## New in 2026.1020_001

- Add observed NOAA noon F10.7 solar flux (SFI) beside Kp, with UTC observation
  time, units, hourly refresh and a 48-hour freshness limit (#251). Crab can
  read both observations through its existing band-conditions tool.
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
- Synchronize menu maps, operator/Crab directions and feature guides with the
  Transmit navigation; LUMEN now links directly to its local setup controls.
- Record verified autonomous 2026.1018_002 publication, exact-source CI and clean
  signed/notarized DMG, independent native rollback, three scoped issue closures,
  production-chain research, public guide/mirror and HTTPS website verification.
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/75 detections for the DMG, SHA-256 `85424593694765732e7c9ba62382c3f68777ce0a5e5bb5b9000ef88f4e4e541b`.

## New in 2026.1018_002

- Add the Web Console's installable PWA/offline shell (#248, part of #91): local
  manifest/icons, a single marked static-shell cache, explicit update/disconnect and
  removable browser-local offline copy. Configuration, pairing responses and
  receiver/audio/spectrum data are never cached. Secure-origin install/offline
  requirements remain explicit; ordinary LAN HTTP continues to work online.
- Disable browser receive editors while disconnected/read-only and until a new
  full snapshot arrives; offline views clear receiver imagery and indications.
- Cancel queued Web Audio on Listen-off, disconnect/offline and stream gaps;
  bound pending sources and cancel old nodes before backlog rescheduling (#249).
  Reject zero-length, oversized and unsupported-rate audio frames before Web Audio.
- Measure the native updater smoke's health deadline from a monotonic child-
  launch timestamp (#247), including deliberately delayed exec. Preserve the
  production helper, frozen handshake, timing thresholds and all recovery cases.
- Document browser install/offline/update/removal boundaries and production-pipeline
  latency qualifications; mark the native TX guide as available since 001 while
  retaining all operator acceptance requirements.
- Record verified combined 2026.1018_001 publication, exact-source CI, signed/
  notarized clean-scanned DMG, independent downloads and updater rollback,
  issue disposition, public guides/mirror and HTTPS website verification.
  Preserve published release notes and remaining hardware acceptance.
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/75 detections for the DMG, SHA-256 `e1f765b19b7b0d24072b3f397c80504969747b9f9c8e65a6915971bf871d8c53`.

## New in 2026.1018_001

- Pin optional UTC time lines to acquired 2D waterfall rows: Off, 15/30 seconds,
  1/5/10/15 minutes. Labels follow the history and captured Metal scene;
  file replay uses the recording's original start time and playhead.
- Save up to 30 named console layouts, including panel visibility, dimensions
  and workspace tabs. Recall, replace and delete from View → Console Layout
  Presets; radio settings and decoder enable states remain independent.
- Add one-hour, in-memory performance history with 1/5/15/60-minute charts
  for process CPU, resident memory and main-actor tick delay. Missing samples
  and pauses remain visible as gaps; no telemetry service or dependency added.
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
- Add session-approved Control API TX with local ARM, bounded PTT/TUNE leases,
  microphone jitter buffering and protocol-queue MOX expiry (#122).
- Add native Feld Hell text/raster TX, live ALE caller integration and finite
  UTC WSPR schedules in Transmit → Native Transmit (#223, #72, #174).
  Preserve coordinator/protection gates, exclusive input through RF tails,
  generation-scoped audio cancellation and amplifier limits. Software checks
  are separate from still-required operator-approved dummy-load acceptance.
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
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/75 detections for the DMG, SHA-256 `b5950a3d519dab363d5b8d1b26dcfdb597f285e8cdb6006722f1e9f75d9731b0`.

## New in 2026.1016_002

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
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/75 detections for the DMG, SHA-256 `8694e521ef0b1b5bf08749ac9152cb5a7086690613da5b0b14c5a27cfe5ee738`.

## New in 2026.1015_002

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
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/75 detections for the DMG, SHA-256 `ba1ba63d20b62812d191a9f071e36ec986bbc92f4fbf03d2ba252de8715a6317`.

## New in 2026.1015_001

- Add **Harvest Vortex — Thanksgiving** and **Midnight Noel — Christmas**
  dynamic waterfall underlays (#227): copper feather mandalas, sculpted
  pumpkins, an emerald spiral tree, orbiting glass ornaments, wrapped gifts,
  kaleidoscopic auroras and drifting leaves/snow crystals. Both are opt-in,
  dark by default and independently configurable, with foreground signal and
  scenery brightness controls, High contrast, Freeze and macOS Reduce Motion.
  Procedural Metal uses fixed instance budgets and the existing signal overlay.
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
- Recorded verified 2026.1014_003 publication, exact-source CI, public hashes,
  notarization/scan, mirror/website receipts and the paused operator-testing
  state. Runtime release notes and assets remain unchanged.
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/75 detections for the DMG, SHA-256 `d0f78c366a94a1a32ad83eec1b1f80da4620193d2ace0a5bc1666d8af7992507`.

## New in 2026.1014_003

- Added named receive DSP presets with full preview, current-mode filter
  adaptation, persistent rename/remove/undo and preserved hardware/TX domains
  (#218). Corrupt libraries remain intact and read-only.
- Added optional automatic AGC threshold from post-EQ/pre-AGC noise with
  bounded slew, manual takeover and remembered manual gain; per-radio intent
  persists, unsafe/replay states pause and independent SUB stays manual (#217).
- Added 300–1000 Hz CW receive pitch shared by filter, APF, decoder, binaural
  center and markers; RF dial and keyer sidetone remain independent (#219).
- Replaced the small waterfall zoom buttons with a prominent full-width slider
  above the waterfall, logarithmic ×1–×32 travel and a large readout. It stays
  visible at narrow window widths; existing zoom/menu/pinch commands remain.
  Native slider focus owns arrow adjustments instead of retuning the VFO;
  held-action release continues to precede all focus gates.
- UTC and local clocks share a single red seconds/hundredths group (`SS.hh`),
  with smaller fractional digits; separate hour/minute rows retain zone/DST.
- Migrated package/CI/smoke tooling to Swift Build with products outside synced
  source trees, automatic app-only exclusions and a smoke-probe linking adapter
  for aggregate objects/modules. Source/fixture xattrs and app signing retained.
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
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/75 detections for the DMG, SHA-256 `a296672f025e7f008ccabe348ff96bb82d6bb58431c435f3f8e7e105d142d15d`.

## New in 2026.1014_002

- **Software updates preserve failed recovery points.** If the previous app cannot be put back, its recovery folder survives the next launch and the replacement reports the failure once. The safeguard also covers folders left by older installed helpers; the startup handshake stays compatible.
- **Serial adapters reopen in order.** Port-path changes, rapid disable/enable and demo transitions wait for the previous exclusive descriptor to close. Quit also drains a close that was already queued.
- **JT65 receive uses circular FIR history.** Decoder output remains bit-identical across irregular input blocks. On the development Mac, the downconverter's median cost fell from 0.215 to 0.114 ms per second of input (46.9% lower stage cost; not a whole-app CPU claim).
- **Xcode 27 verification expanded.** The serial actors use their existing queues through an explicit executor bridge that clears the reproduced sanitizer ordering reports without suppressions. The build retains the native SwiftPM workaround while the broader toolchain migration remains open.

Validation: 2,662 regression tests, 7 optional skips, zero failures; signed Debug/Release builds, all 56 smoke scripts, native update rollback/recovery, benchmarks and sanitizer checks. This cycle did not operate a radio or perform RF validation.
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/75 detections for the DMG, SHA-256 `8fd4d43bf9bbaec8840655fbf02e64811f8ed10ed2f46894e23c12acc01b5fc6`.

## New in 2026.1014_001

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
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/75 detections for the DMG, SHA-256 `7c1b4cf05032b28b4ec96bf11b46f38eaf0507056437fc48a7f4970d8f60e84a`.

## New in 2026.1013_002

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
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/75 detections for the DMG, SHA-256 `7861747780a848435ecf77415d87df2a813d12b99d716561932909b9df8e8eb7`.

## New in 2026.1013_001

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
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/75 detections for the DMG, SHA-256 `bb46bdb7cafb0bbd4297b7a36841ba880c24cddbad5e408afb452fd12dfb6565`.

## New in 2026.1011_003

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
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/75 detections for the DMG, SHA-256 `16828bc029b7a2be91cfdaa88577750fb1e41c48625044945e7375948e3c2f76`.

## New in 2026.1011_002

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
- The Release workflow was changed to run `tools/release-launch-smoke.sh` and the #180 `tools/update-rollback-smoke.sh` gate on the self-hosted runner before notarization; the first attempt (run 38155595855) failed because the runner's launch-agent session cannot see the candidate's window, so the hosted job skips them again with that reason recorded, the local release path cannot skip them, and the exact published app is launch-smoked after publication as before. `DocsConsistencyTests` pins that the skip carries the documented reason.
- Record October 11 operator receive validation: close #171/#136, retain #192
  USB pitch-error measurements, and document NetSDR #140 rate-transition failure
  and reconnect recovery with a Claude handoff; no new binary release.
- Document repair of invalid duplicate local Git refs with backed-up contents
  and preserved recovery pointers; verified fetch and object integrity.
- Record independently verified 2026.1010_002 publication, issue closures,
  public mirror/website hashes and preserved working-tree limits for agents.
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/75 detections for the DMG, SHA-256 `456d1ecf00cb74e13963e4d764b8a25cf7fceabfbba06356b68e4cca10586dba`.

## New in 2026.1010_002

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
- Correct amplifier bridge 1.1 documentation: monitoring is the default;
  explicit control enables verified Operate/Standby, and Tune/Set band remain
  refused. Document the unauthenticated control exposure and fixture-only
  validation accurately. Retain physical acceptance and optional native SPE
  work in #207 when closing the delivered #190 protocol/bridge alternative.
- Correct release/agent guidance to match the existing strict VirusTotal gate:
  missing keys and unscanned verdicts stop publication.
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/75 detections for the DMG, SHA-256 `0eb6a5fc88485f53092e1c3aa80791ff7337f73be4e45344a3142a36d43b15c1`.

## New in 2026.1009_003

- **Media Deck audio reaches the transmitter.** Auto PTT sends YouTube and local pads directly to TX, including when speaker output is muted or the pad uses the stream route. Pad effects and gain remain active, and your previous input returns afterward. ARM and transmit interlocks remain in place.
- **The latest YouTube typing fix is included.** Embedded website input keeps its keyboard focus, so typing no longer triggers radio shortcuts.
- **Routing guidance is updated.** The [Media Deck guide](docs/MediaDeck.md) explains the direct transmit route and macOS audio permissions.
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/75 detections for the DMG, SHA-256 `e906fdfc3309c25237370eb3c1fa158f5c1e00a3e37797e98c6c007f3eb7fb2f`.

## New in 2026.1009_002

- **Typing in embedded websites no longer triggers radio shortcuts** (#203). YouTube sign-in could lose the letter A to the Arcade FX shortcut, along with other configured shortcut letters. The keyboard manager now recognizes WebKit's internal editor through its view/responder ancestry and lets the website handle its keys. Native text editing stays protected, radio controls retain their shortcuts, and release of an already-held key still takes precedence over focus changes.
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/75 detections for the DMG, SHA-256 `fa4365668f5d2516490fdcd4d2b36e30cbe4cd41f8eb826f81b1e1a0b7eb20f9`.

## New in 2026.1009_001

- **Roger beeps now work in FM and NFM** (#199). The beep uses the configured FM deviation and pre-emphasis, retains the CTCSS tone when enabled, and keeps the carrier continuous from voice into beep before unkeying. Existing SSB/AM behavior and transmit protections remain unchanged.
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/75 detections for the DMG, SHA-256 `4693852f384ad55bc6f6b4dcea866ead987a107403d4467fc1efee5484736905`.

## New in 2026.1008_001

- **Bookmarks stay reachable in every Console Layout** (#198). The full and compact console banks now carry the Bookmarks star, and Radio → Bookmarks… (⌘⇧B) opens the saved list in any layout. Switching layouts never deleted saved frequencies; it hid their entry point. The shared control exposes the bookmark count to accessibility.
- **Warning toasts remain readable in the Light palette.** PA thermal notices and Crab watch alerts use white text on their fixed dark overlay, instead of inheriting dark primary text from Light appearance. Bookmarks and the thermal threshold popover use the shared palette and their own colour scheme, so their text remains readable beside the dark instrument header. The PA temperature chip keeps its single-line width beside the classic TX banner rather than collapsing into a narrow vertical strip.
- **PA temperature and current on the main panel** (#200). A Hermes-Lite 2 shows its PA temperature and drain current under RF Pwr / SWR, live during receive; an ANAN Orion MkII shows current only because its status packet has no temperature sensor. Missing samples and current below the conversion's trust floor show “—”.
- **Configurable HL2 thermal warning** (#200). Temperature turns amber at an adjustable threshold (default 50 °C) and red at 55 °C, with a one-time session warning and a temperature chip beside the TX banner while warm or hot. The warning labels 55 °C as an operator-reported cut-off that has not been verified. These readouts only inform the operator; they do not key, unkey, inhibit or throttle the transmitter.
- Clarify the source and limits of the thermal thresholds, and update the engineering handoff with release validation and the remaining operator acceptance checks.
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/75 detections for the DMG, SHA-256 `07e88fe4ad5b0799d70af69f0300559986a473a8e6c4c9f7e8a35068b3156bca`.

## New in 2026.1007_003

- **Every ANAN on Protocol 2 is now recognised by name and receives through its Alex relays** (after #197, for #196). ANAN-10/100 (Hermes, board 1), ANAN-10E/100B (board 2), ANAN-G2 (Saturn, board 10) and an Atlas/Metis backplane (board 0) no longer fall to "Unknown P2 Board", whose fallback never sent an Alex word — the likely cause of K6AVP's "band active, no decodes" on his ANAN-100B (#196). Hermes-class boards get the single classic Alex word with their receivers on DDC0/1; the G2 gets the Orion MkII's two-filter-board words. Transmit stays closed on all of them until a dummy-load session validates it.
- **The reduced-firmware ANAN-10E/100B keeps everything optional off**: one receiver, no sub-RX, monitors, dither or random, and no mid-stream configuration resends.
- **Protocol 1 Hermes, Griffin, Angelia, Orion and Orion MkII boards are named in the connect sheet** with their ADC count, still receive-only: the Protocol 1 stack sends no Alex bytes, so their filters and antennas are not driven yet, and the row's hover says so.
- **Byte-identical guarantee for the validated and reviewed boards.** Full-packet hashes of the Orion MkII, Orion and Angelia General, DDC-specific and High-priority packets are pinned by test, recorded on the previous release's tree with a settle wait (the first recording captured whichever of the General or the High-priority packet landed first and flapped between boards from run to run) and reproduced on this one; the loopback virtual radio now streams a second receiver from DDC1 for DDC0/1 boards.
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/75 detections for the DMG, SHA-256 `1ec853c2de8f46f455391bf5f81286173e07fb7fd39043064efca71c07995bee`.

## New in 2026.1007_002

- **YouTube clips play in the Media Deck mix, alongside wav pads.** A YouTube pad's audio is now tapped from WebKit's media process (a Core Audio process tap, muted at the source so nothing is heard twice) into the deck's own graph, so pad gain, the FX rack, the output device, "Send to stream mix", the deck meter and the TX App-audio source treat it exactly like a local pad — and a wav pad plays at the same time in the same mix. macOS asks once for System Audio Recording on the first YouTube play; refuse it and the clip plays to the speakers as before, and the pad, the player panel and the pad editor say "speakers only" with the reason. The tap exists only while a YouTube pad is active and is never created at launch. Nothing is downloaded or cached.
- **The YouTube player is a panel, not a sheet.** It sits under the pad grid, serves every YouTube pad (pressing another swaps the clip) and leaves the grid fully usable while a clip plays.
- **YouTube pads play again.** The embedded player had started refusing every clip with error 152 (embed origin); the deck now embeds from its own page origin, and every public clip tried plays.
- **ANAN-200D (Orion) and ANAN-100D (Angelia) are recognised and receive through their Alex relays** (#197). An operator's ANAN-200D on Protocol 2 firmware 1.9 showed up as "Unknown P2 Board (receive only)" and connected to white noise with no relay clicks on a band change: only the Orion MkII (board 5) had a profile, and the unknown-board fallback never sends an Alex word, so the Alex RX input and filter relays never closed. Boards 4 and 3 now take a reviewed receive profile with the single Alex board's word — RX high-pass and low-pass filter for the band, ANT1/2/3, EXT1, XVTR and bypass inputs — and one General latches each change, so band changes click relays as in Thetis. Transmit stays closed on both boards until a dummy-load session validates it; the connect sheet now reads "RECEIVE ONLY (transmit not validated on this board yet)" and hovering the row shows the resolver's reasoning. The loopback virtual radio now advertises a board type and firmware, and a new suite pins board resolution, the Alex bytes for every topology across seven bands and three inputs, an end-to-end connect against a virtual ANAN-200D, and byte-identical Orion MkII packets.
- **NetSDR clock calibration no longer refuses a fading WWV carrier, and no longer mistakes the receiver's own clock for WWV** (#142). Measured live on MC000359 on 2026-10-07: WWV 20 MHz arrived 45 dB over the noise but faded 6–16 dB between the halves of the 8 s capture, so the amplitude-steadiness gate refused it although its frequency held to 0.16 Hz across fifteen windows. The gate now asks whether the two halves of the capture agree in frequency (within 0.5 Hz; the real 20 MHz capture differed by up to 0.42 Hz between halves) and each still shows a carrier; the amplitude ratio is only the fallback for a capture too short to split. The same session found the NetSDR hears its own 80 MHz clock at 10 and 20 MHz (80 MHz ÷ 8 and ÷ 4) at 26–35 dB over the noise, exactly on the dial with no fading, and the 10 MHz "measurement" had locked onto that spur rather than the real WWV 62 Hz away. Those references are labelled "(clock spur)" in the picker, a measurement that lands on one is refused with the reason, and the default reference is WWV 15 MHz. The refusal text now names what fell short (dB over the noise, half-capture disagreement, a missing half). The measurement also recentres the span on the dial first: with the span centred on the reference, the NetSDR's DC spike sat at exactly 1 kHz in the audio, where the WWV tone is expected, and the two halves of a capture flipped between the spike and WWV ("disagree by 94.25 Hz"). **Validated end to end on MC000359 the same day:** WWV 15 MHz read +94.5 and +94.8 Hz (+6.3 ppm) on two runs, the write stored 79,999,494 Hz and read it back, and afterwards WWV 15 MHz read +0.29 Hz and WWV 25 MHz +0.79 Hz (0.02–0.03 ppm). The write stays behind its confirmation and the hidden unlock key for this release.
- **CHU is no longer offered as a frequency reference.** Canada's CHU time signal left the air for good in 2026, so the NetSDR clock-calibration picker lists WWV only (WWVH shares those frequencies) and the Settings button reads "Measure against WWV". Operator fact from Damon, 2026-10-07.
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/75 detections for the DMG, SHA-256 `99088ad79ffbaa6370d6abf18f79ac307df81b6776886ff313a0647071b652c4`.

## New in 2026.1007_001

- **Light palette reaches every auxiliary window** (#160). Yesterday's Light palette was only seen on the main console. All 58 catalogued windows were opened and captured in Light, and one defect explained dozens of symptoms: the shared window chrome and seven views still pinned a dark colour scheme from before Light existed, so secondary labels, placeholders, native pickers and text editors came out near-white on paper in TX Controls, Performance, Digital Mode Check, MAGNET, RX EQ, Multimeter, Speaker Tracker, Discord, Viewer Chat, About, Provide Feedback, QSO Log and others. Windows now take their colour scheme from the palette; unlit LED segments, image borders, hover washes and Media Deck page tabs use a palette-aware lift instead of white-on-dark alpha. TX Meters and the console tuning strip stay black-face instruments by design.
- **RTMPS: a refused certificate now reads as a TLS failure, not a missing route** (#157). Network.framework reports a rejected server certificate as a *waiting* state; HermitSDR logged "No network path … Still trying…" and then timed out twenty seconds later blaming TCP, so a wrong `rtmps://` host, a proxy or VPN intercepting TLS, or a bad edge certificate on Kick or Facebook Live would have been chased as a firewall problem. The log now says "TLS connection failed" at once with a certificate hint, and the reconnect ladder still re-dials. Found by the new loopback RTMPS fixture; the real Kick/Facebook edges remain a live check.
- **Vendored RNNoise contracts made explicit, analyzer clean** (#164). The built-in model's dimension and activation contract and the pitch/LPC helpers' argument contracts are now stated in the vendored sources (`rnn_model_is_supported`, an `rnnoise_init` that refuses an unsupported model, `celt_assert`s that are live for the static analyzer and in the invariant fixture, call-site `_Static_assert`s). The deliberate null writes for unsupported activations, which clang silently deleted as undefined behaviour, are now real traps. Clang analyzer reports in the vendored DSP went from ten to zero, and the noise reducer's output is bit-identical before and after (2,000 frames fingerprinted). The shipped app compiles the assertions out exactly as before.
- **A port collision no longer takes the whole DSP test bundle down.** `KenwoodCATTransportTests` now retries its random loopback port, listens for the server's failure event, and fails the one test instead of trapping on an empty peer list (CI run 37520009662 on a docs-only commit crashed xctest with signal 5).
- **MIDI controllers light their pads** (#127). A pad mapped to a band, mode, NB/NR/ANF, mute, split, dial lock, antenna, tuning step, bookmark or Media Deck clip can now echo the radio's state to the controller's LED: switch **Lamp** on in the row (Station ▸ Control Devices ▸ MIDI Controller) and set the velocity the controller reads as colour. Only changes are sent, nothing goes out while MIDI is off or at an idle launch, every lit lamp is darkened on disable, quit or unplug, and a re-plugged controller is relit. PTT, TUNE and MOX never light — a pad is not an ON AIR indicator. Seen with a virtual controller only; no physical LED panel yet.
- **MIDI 2.0 controllers decode to the same controls** (#127). CoreMIDI already converts them for the input port; a 2.0 channel-voice word that arrives anyway now decodes to the same note/CC/wheel events, scaled to 7 bits, so Learn and the mappings behave identically.
- **Lamp output goes only to the controller it came from** (#127). Lamp messages are paired by name to a connected source (or the source filter); a synth on the same Mac never hears the radio, and a controller whose input vanished is not relit through its lingering output.
- **Spectrum averaging and waterfall speed now follow the radio** (#171). The per-radio receive profile gains the averaging mode (Fast/Med/Slow/Peak) and waterfall rows/s, so an HL2 at 48 kHz and an ANAN at 1.5 MHz each keep the display dynamics you tuned for them. A profile saved before this release keeps your current setting on first reconnect rather than resetting it, and fills in from there.
- **NetSDR front-end choices are remembered per receiver** (#171). RF 1/RF 2 jack, preselector, A/D dither and the +1.5 dB gain step now live in that NetSDR's profile instead of one shared setting; a second NetSDR no longer inherits the first one's jack. The radio still only receives these in the connect sequence, and RF 2 still waits for the X2 confirmation.
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/75 detections for the DMG, SHA-256 `d975e3ad94aa309ead790eaa9c3c0a4d2f40512c1675f1d8c26ff4d38c66dcb6`.

## New in 2026.1006_004

- **"Configure ANAN Network" no longer leaves you staring at "Command sent"** (#196, K6AVP's first-run report on an ANAN-100B). Protocol 2's set-address command has no acknowledgement, and the sheet said so only by sitting there with a Cancel button. It now watches the rescan for the same board answering discovery again — at the requested address for a static write — and says so with a Close button; after 25 seconds without an answer it says plainly that no acknowledgement is expected, suggests Rescan, and names the case where the radio's firmware does not implement address changes (some reduced Protocol 2 builds, the ANAN-100B among them), so the operator knows to use the manufacturer's tool instead of waiting.
- **FT8 / FT4 say when they are paused** (#196). The decoders only run in USB — the tooltip said so, but a lit FT8 key in another mode decoded nothing in silence. The decoder row now shows "paused · needs USB" beside the keys whenever FT8 or FT4 is on and the receiver is not in USB. (The operator's "band active, no decodes" has not been reproduced; this is the one thing the app could have told him at the time.)
- **TCI server can accept clients from other machines** (#196). Settings ▸ CAT ▸ "Allow TCI clients from other machines on this LAN" binds every interface instead of loopback, so WSJT-X or a logger on another computer can connect to ws://<this Mac>:port. TCI has no pairing step, so the setting's note says what that means: anyone on the LAN who can reach the port can tune the receiver and hear its audio. Transmit commands stay refused whatever the source. Off by default; the status line names the binding.
- **A Light palette** (#196, "dark mode too hard on eyes — need a normal lite mode"). "Light" joins the palette menu beside the dark skins: paper-grey surfaces, ink text, one blue selection accent, meter and state colours darkened to read on light ground, and the native appearance switched to Aqua for that skin only so menus and popovers follow. Dark remains the default and nothing about the existing palettes changed. Instrument faces that are black by design (the header strip with the dial, S-meter, clocks and power meters; the waterfall; the branded About and update panels) stay black. Seen on screen in Demo Mode: light sidebar, control bank and status bars around the black instruments. Debug builds take `HERMITSDR_SKIN=<palette name>` for screen checks.
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/75 detections for the DMG, SHA-256 `4c991665cd6c288d579f0e4e23d5782a5c44d061d2bad53d7d5249363ee14d00`.

## New in 2026.1006_003

- **SPE Expert: Operate and Standby from HermitSDR** (#190). `tools/expert-amp-bridge.py` 1.1 gains `--allow-control`. Expert Amp Server only offers the amplifier's OPERATE key, which toggles, so the bridge turns the protocol's absolute OPER and STBY into a verified toggle: it reads the amplifier's state fresh, presses the key only if the state differs, waits a second (`--control-settle`), reads back, and answers OK only when the amplifier reports the requested state; one retry if nothing moved, never more than two presses, and any other outcome is an `ERR STATE` naming what the amplifier reports. OPER is refused while the amplifier reports an alarm; TUNE and BAND stay refused. The Operate and Standby buttons in Station Devices then work; keying is unchanged (the radio's PTT line keys the amplifier, never the bridge). Checked against the bridge's built-in fake server only (self-test 65 checks); not yet run against Expert Amp Server or a 2K-FA.
- **After an unexpected quit, HermitSDR offers to send the crash report** (#195). If the previous run never reached the quit path and macOS wrote a crash report for this app since, the next launch shows a sheet: the exact text that would go to the feedback inbox (app and macOS versions, the fault, the crashed thread's stack, other threads' HermitSDR frames, and the app's binary image; register state, instruction bytes, the VM summary, code-signing details and the crash-reporter key are left out, and the home folder and user name are replaced wherever they appear), an optional note and email, and Send or Don't send. Nothing is sent automatically, a report is offered once whatever the choice, reports older than two weeks are never offered, and "Don't offer to send crash reports again" is remembered. A force quit or a power loss leaves no crash report and so no prompt. Sending goes through the same delivery centre as Provide Feedback, so the retry outbox applies. The digest is built by a pure function with package tests against a sanitised real report; the sheet and the launch check have been compiled only. Debug builds accept `HERMITSDR_CRASH_FIXTURE=<file.ips>` to show the sheet from a file.
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/75 detections for the DMG, SHA-256 `c9d3e6e07e6f84297119f82dbc3c32d5ff6fbb66a210a6e25ca8baa88129ae8b`.

## New in 2026.1006_002

- **NFM receive: the CTCSS tone is no longer heard as hum** (#193, reported through the website inbox: "can you fix HUM come with CTCSS in receive NFM mode?"). A repeater's sub-audible access tone (67–254.1 Hz) rode the discriminator output under every over, and nothing after the detector removed it. Worse, the de-emphasis is flat below its 300 Hz corner and unity at 1 kHz, so the tone left the speaker about 10 dB louder relative to speech than it was sent — in the loopback fixture a tone at the usual 15 % of deviation came out at twice the amplitude of a 1 kHz program, loud enough to push the AGC-off limiter into compressing the voice. The FM and NFM speaker audio now passes a sub-audio filter: a sixth-order Butterworth high-pass cornered at 300 Hz (flat to ±0.2 dB from 500 Hz up, −3 dB at the corner, 67 Hz down 75 dB, 100 Hz down 55 dB, 150 Hz down 34 dB, 203.5 Hz down 18 dB) plus a 12 Hz-wide notch that follows whichever tone the CTCSS detector has locked onto, which takes care of the 203–254 Hz tones that sit just under the corner where the high-pass alone only manages 8–12 dB. The detector keeps hearing the unfiltered audio, so the Detected tone readout is unchanged; every non-FM mode is byte-identical. The toggle "Filter sub-audible tones" sits with the FM controls in the DSP popover, on by default and saved with the other FM preferences (a configuration saved before this release decodes with it on and keeps its deviation and tone choices). Checked through the production transmitter and receiver chains: NFM with a 100 Hz tone and a 1 kHz program — tone down more than 40 dB, program within 3 %, detector still reports 100.0 Hz. **Not yet heard on a repeater.**
- **Stream Deck: Bookmarks on keys, fixed-amount tuning and a tuning-step key** (#194, asked for through the website inbox: "Please add/mapping frequencies from MEMORY to a Stream Deck pad. Too please add tunning step 1kHz (there is only 5/10 kHz)"). The key editor's action list gains three groups. *Bookmarks* lists the operator's saved Bookmarks (the app's memories) by name, frequency and mode; the key recalls one with its stored filter and RF settings, shows its frequency, lights when the dial is within 50 Hz of it in the same mode, and reads "missing" if the bookmark was deleted (the press is refused with a receipt rather than tuning somewhere else). *Tune by a fixed amount* moves the dial by ±100 Hz, ±1 kHz, ±5 kHz, ±10 kHz, ±12.5 kHz or ±25 kHz regardless of the console's tuning step — until now the deck's UP/DOWN keys only moved by whatever step the console had selected, Auto by default, which follows the zoom and can land on 5 or 10 kHz at wide spans. *Tuning step* sets the console step itself (Auto, 100 Hz, 1 kHz, 5 kHz, 10 kHz, 12.5 kHz, 25 kHz) and lights when that step is selected, so the existing UP/DOWN and ×10 keys can be put on 1 kHz from the deck. Both tuning actions honour the dial lock like the existing step keys. Existing layouts decode unchanged. The editor still owns no radio: the bookmark list reaches it through the live-state snapshot the radio installs on the device controller, and without one the group is simply empty.
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/75 detections for the DMG, SHA-256 `bd058cb77714e487087cfa47e9a2d36fd6ef91a708583635be1019a4aa49b929`.

## New in 2026.1006_001

- **Binaural CW** (#136, the half left open when the audio peak filter shipped). A "Binaural CW" toggle and a Spread slider sit under the CW peak filter in the DSP popover, CW mode only. With headphones on, each tone's place between the ears follows its pitch: a station on the 700 Hz pitch sits in the middle, one above it toward the right, one below toward the left, and band noise spreads out instead of piling up in the centre. The model is an interaural phase that is linear in frequency and zero at the pitch (−2π·τ·(f − 700), τ = 1/(4·spread)); Spread is how far off the pitch a tone must be to reach the edge of the field (±90°), 50–400 Hz, 150 Hz by default, and twice that far it wraps round to the other side, so set it near a quarter of the filter width. Each ear is one 255-tap FIR with the closed-form response of a fractional delay plus a Hilbert phase rotation; both ears are flat to ±0.3 dB from 300 Hz to 3 kHz, the phase law holds to ±1.5° across the field, L + R at the pitch is the mono signal to −40 dB, and nothing adds DC — all pinned by `BinauralCWTests`. It runs on the final speaker mix only (sidetone and sub-receiver audio included), so the CW decoder, skimmer, recorder, Discord and YouTube keep the mono audio exactly as before; off, the speaker path is the mono ring and node it always was, byte for byte. Saved with the other settings and in the per-radio receive profile (older catalogs decode with it off). **Not yet listened to:** this was built and pinned on synthetic tones and noise only — the stereo image, how it sits with the peak filter, and the hand-over when switching it on (the mono ring plays out what it holds while the stereo ring primes, as the wide AM path already does, with the usual 60 ms duck over the edge) all want a headphone session on a CW band.
- **PA Linearity reads IMD7 beside IMD3 and IMD5, and says which figures are real** (#182). Each product is checked against the noise around its own bin; one that clears it by 6 dB shows as a measurement, one that does not shows as a bound such as `≥ 63.4 dBc` with an orange "floor limited" note, and one the capture cannot resolve (clipped feedback, no two-tone, products outside the captured bandwidth) shows a dash and the reason. The `≥` stays with the number in a fixed-width cell, so a bound can never be mistaken for a measurement and the rows do not shift as readings change. A short line under the table explains the dBc convention (suppression below one fundamental, from the PA-feedback ADC). Nothing about correction changed: a floor-limited IMD3 still cannot fit or judge a candidate, and IMD5/IMD7 are diagnostics only. Checked on synthetic two-tones with a known third/fifth/seventh-order polynomial (within 0.1 dB of the analytic 25.7 / 45.3 / 71.2 dBc) and on clean pairs, which read as bounds at every noise level tried; no radio was keyed and no live IMD accuracy is claimed.
- **Control API smoke: the CI stall was the smoke waiting for a Python client that had already exited** (#141). The only Control API failure since the 2026-09-29 close-ordering fix was the 2026-10-04 run that the wrapper killed at its 180 s limit having printed nothing. The step's own timestamps (killed 183 s after the step began, when the plain pass starts 4 s in and the sanitizer pass only 33 s in) show it was the **plain** pass that stalled, not the Thread Sanitizer pass the issue blamed, and nothing in the fixture can wait that long on its own — every reply budget is 3 s (12 s under the sanitizer) and a failed check exits at once — so the process itself had stopped. The smoke now arms a stall watchdog: after 120 s it names the last stage, samples every thread of its own process with `/usr/bin/sample` and exits with status 3. On its first outing it caught the stall on the runner Mac (plain pass, TLS phase, 111 s with no progress): the main thread idle, and the one busy thread inside `Process.waitUntilExit` for the Python reference client, whose output pipe had already reached end of file and whose process was already gone. The smoke reads the client's pipe to EOF and only then waits for exit, so the child dies in the same instant the wait begins, and `waitUntilExit` — which spins the calling thread's run loop until Foundation's termination source wakes it — never returns. The wait is now two steps that cannot miss an exit that has already happened: poll Foundation's `isRunning` for up to 2 s after EOF, then reap the child directly with `waitpid`. Every deadline in the fixture is also measured on the monotonic clock instead of `Date()`. No threshold, timeout or check was loosened. Counts on the runner Mac while another worker's `swift test` was running (load average 9–35): before the change 41 runs of the two passes (both run the same client wait) produced 1 stall — the Thread Sanitizer pass itself went 10/10; after it the sanitizer pass went 15/15 through the script and the bare plain binary 120/120, with the `waitpid` fallback never needed and no run slower than 12 s. The bare wait pattern alone did not stall in 6,000 rounds on a trivial child, so the exact lost step is not pinned; the new wait depends on neither the run loop nor the termination event. Along the way the issue's other suspects were ruled out again: 300 consecutive refusals under 16 CPU spinners lost none, the strike book saw `127.0.0.1` on every connection, and the plain pass survived a file-descriptor limit of 32 (a launchd service such as the runner starts with 256).
- **Header, record bank and status bar labels hold their width.** The same fault as the ADC OVF lamp in 2026.1005_006, found by reading every state-changing label in the console: the header's TX button grew from "TX SAFE" to "TX ON AIR" on every over and moved the antenna chips, Kp and the gear button both times; the Record bank's REC latches became "STOP 0:00" when recording started and pushed the folder button sideways; the legacy header's recording timers grew at ten minutes; and the status bar's CPU, GPU, frame-time, packet-rate, throughput and sequence-error readouts each moved everything left of them whenever a number gained a digit. Each of these is now a `HeldWidthText`: sized for its widest value, so the control around it never changes size. The TX window's telemetry cells, clip timer and status lamp already had fixed widths and are unchanged.
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/75 detections for the DMG, SHA-256 `b8f94bff0a807608d804b8c87146b3073034f06a422887091d665e4ad18aa462`.

## New in 2026.1005_006

- **The ADC OVF indicator no longer shoves the header controls around** (reported by Damon with a screenshot of the strip "glitching like crazy"). The chip was added to the header row only while the radio's overflow flag was set, and a radio near clipping reports that flag on and off many times a second, so every edge inserted or removed about 60 points and moved the bandwidth toggle, Ask the Crab and Provide Feedback sideways. ADC OVF is now a lamp with a permanent slot between the connection button and the bandwidth toggle: dark and dim while the converter is clear, red while it clips. Lit, it pulses twice a second with a soft halo and throws small yellow and orange sparks from its edges; the pulse and sparks are drawn in an overlay that takes no layout space and stays inside the header row. The lamp stays lit for 0.6 s after the last overflow report, so packet-rate flicker reads as one steady burst instead of a strobe. With Reduce Motion on it lights without the pulse or sparks. It has a hover tip and an accessibility label and value. The overflow flag itself (Auto gain back-off, the Control API's `overload` field) is unchanged.
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/75 detections for the DMG, SHA-256 `52fd6f822119404797387f77d4d57cab82c5c57a5e834b9a44632a7696a3ae52`.

## New in 2026.1005_005

- **Haunted Hollow, second pass.** The moon is now a proper lunar disc — seas
  with ragged shores, rayed craters, cloud lit from behind — and it moves:
  it rises behind the firs, crosses the sky in about 28 minutes and sets,
  twice an hour, with the witch still finding it wherever it is. Look closely
  and it has a face, with eyes that follow the zombie, the goblin and the
  horned monster as they pass, wander when nobody is about, and blink.
  (Settings → *Face in the moon* turns it off.) The walkers themselves are
  now jointed figures posed every frame: the zombie shambles with a dragged
  foot and a lolling head, the goblin scuttles and stops to look behind it,
  the monster rolls its shoulders — no more ghosted limbs mid-stride.

  ![The moon watches](docs/ui-reference/haunted-hollow-moon-eyes-stage.png)
- **Signal-aware click and Snap.** With *Snap to step grid* on and a step of
  500 Hz or more, the experimental "find the voice signal's carrier" click
  lands exactly on a round frequency when its estimate is close to one.
- **QSO Log.** The Saved filters menu no longer hides its remove entries in a
  submenu.
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/75 detections for the DMG, SHA-256 `e34fa8ac6f5ae62412cbf58dd5f176850db758afb35f335def747826fb5e8211`.

## New in 2026.1005_004

- **Haunted Hollow, a Halloween Dynamic Underlay.** Palette icon → Dynamic
  Underlays → *Haunted Hollow 🎃 — Halloween* (or Receiver → Display → FX).
  Aurora curtains, stars and a low moon hang over a hollow of dead trees,
  gravestones and up to nine carved jack-o'-lanterns, each lit by a candle
  that flickers on its own. Now and then a shadow crosses — a witch on her
  broom against the moon, a shambling zombie, a goblin, a horned monster —
  and pale, smoke-like ghosts drift through and fade. Your signals stay on
  top, with the same contrast controls as the other scenes. Everything is
  drawn by the GPU from code; no image files are loaded. Settings: lantern
  count, ghosts, candle flicker, motion, and switches for the aurora, moon,
  shadows, fog and bats.

  ![Haunted Hollow](docs/ui-reference/haunted-hollow-witch-and-ghosts.png)
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/75 detections for the DMG, SHA-256 `bbb3a32d7949653626eecb31606a9db81ae295536dea633f53efd7fd7ed10226`.

## New in 2026.1005_003

- **Experimental: click a voice, land on its carrier.** A third choice in the
  tuning-step menu's *A click on the panadapter*: *Find the voice signal's
  carrier*. Click anywhere in a USB or LSB voice signal and HermitSDR looks at
  the last second or two of spectrum, finds the sharp low-frequency edge of
  that voice and puts the dial on its carrier. The preview band beside the
  pointer turns green when it has found one; where there is no clear voice
  signal the dial simply lands on the click. On a 15-minute recording of 11 m
  LSB traffic it was within 100 Hz three times in four and within 200 Hz 96%
  of the time. It has not been measured on amateur SSB or weak fading signals
  yet, so fine-tune by ear, and tell us how it does for you. The default
  click is unchanged.
- **Every in-window menu is one level.** The Waterfall appearance menu had the
  same fault as the Peaks menu fixed in the last release: its submenus closed
  as the pointer moved into them. Waterfall view, History, Skin and Dynamic
  Underlays are now sections of one menu, the antenna chips list their jacks
  directly, and the RX EQ Profiles menu lists its delete entries in place.
- **Tooltips stay out of the way.** A hover tip no longer appears underneath
  an open menu.
- **Verified download.** Developer ID signed, notarized and stapled. VirusTotal reported 0/75 detections for the DMG, SHA-256 `194204e5c531af1cdbc2c4648ebe51d1c186e443854356a78433679f5ca7f5fe`.

## New in 2026.1005_002

- **Click-tuning lands where you click.** In USB and LSB a click on the
  panadapter now puts the dial (the carrier) on the clicked frequency, as in
  other SDR consoles. Before, the click centred the receive filter, so the
  dial ended up about 2 kHz away with a wide filter. Click the carrier edge of
  a voice signal: the upper edge in LSB, the lower in USB. Prefer the old way?
  Open the tuning-step menu in the bottom strip and choose **Filter centres on
  the click**. Thanks to Dave, GW4GTE, for the report.
- **See before you click.** A faint band beside the pointer shows where the
  receive filter will sit if you click there, in either click mode.
- **One-click band keys.** 160 through 10 m (and 6 m on radios that tune it)
  sit under the mode keys. Each band returns to its own frequency, mode,
  filter and RF gain; press the lit band again to step its band stack.
- **Peaks menu fixed.** "How many" and "Level in" are now inline in one menu;
  as submenus they closed as soon as the pointer moved into them.
- **Connect an amplifier through the reference driver.** The line protocol
  behind Station → Control Devices → Station Devices is now documented in
  [docs/ReferenceAmplifierProtocol.md](docs/ReferenceAmplifierProtocol.md),
  with [tools/expert-amp-bridge.py](tools/expert-amp-bridge.py), a small
  monitor-only bridge for SPE Expert amplifiers running behind Expert Amp
  Server. The bridge has been tested only against simulators so far; reports
  from real stations are welcome. Thanks to Justin, AI5OS, for the request.
- **Verified download.** Developer ID signed, notarized and stapled; the public ZIP and DMG were downloaded again and checked independently (checksums, strict signatures, Gatekeeper, matching app trees). VirusTotal reported 0/75 detections for the DMG, SHA-256 `4699f9499382eeb150e0d9589ac2c85fb96727ea6904ab8e9cada0768f2d24c7`.
- **Validation.** 2,249 tests, five intentional skips, zero failures; Debug and
  Release builds, the repository audit and the benchmark passed. The new
  behaviour was checked in Demo Mode with networking denied; no radio was
  connected and nothing was transmitted.

## New in 2026.1004_002 – 2026.1005_001

Ten releases in two days; the full notes are in [CHANGELOG.md](CHANGELOG.md).

- **Console.** Tuning arrows and the step picker moved to the bottom strip;
  the Receiver bank pairs its controls to save height; the clocks and RF
  power/SWR meters stay pinned at the right of the header while the control
  bank chooses a full or compact layout to fit the window; a local-time clock
  sits under UTC; a Black Hole palette; a direct FX menu for the animated
  waterfall backgrounds.
- **Second receiver (SUB).** Its own mode, filter, AGC, noise reduction,
  seven-band EQ, notch, signal meter and WAV recorder, each able to follow the
  main receiver or stand alone. On capable Protocol 2 radios diversity
  reception and an independently tuned SUB now run together.
- **Receive DSP.** An NB2 impulse blanker that predicts across short
  impulses, and a separate spectral impulse blanker (SNB), both off by default.
- **Per-radio receive profiles.** Tuning, rate, gain, antenna, band stacks,
  filters and DSP choices are restored for each physical radio before it
  connects.
- **Built-in manual.** Sixteen searchable offline chapters under Help, with
  context help from each tool.
- **MIDI.** Import Thetis Midi2Cat controller mappings with a preview,
  skipped-row reasons and undo.
- **PureSignal diagnostics.** Measured IMD5 and floor-qualified IMD3/IMD5
  readings.
- **Provide Feedback.** The form beside Ask the Crab now delivers to the
  HermitSDR inbox; only what you type is sent (and your e-mail address if
  you choose to give one), plus the app and macOS versions if you leave that
  box ticked.
- **Releases.** Every download is VirusTotal-scanned before publication, and
  publication now refuses to proceed without a clean, matching scan.

## New in 2026.1004_001

- **Verified download.** Developer ID signed, notarized and stapled; independent
  public hash, Gatekeeper and matching ZIP/DMG app checks passed. VirusTotal
  reported 0/75 detections. The exact signed app passed an eight-second launch
  with scratch preferences and networking denied.

- **Black console face.** The tuning strip and top toolbar now use solid black,
  with meters and controls overlaid and section labels on the same face.
- **Prominent UTC clock.** Large amber hours/minutes and smaller red seconds
  sit immediately left of the RF power/SWR meters.
- **Control state glows.** Yellow marks available/off controls, green marks
  enabled or open tools, and red marks stop/transmit/fault states. Disabled
  controls remain dim; existing safety wording and native behavior stay intact.
- **Validation.** 2,170 tests, five intentional skips, zero failures; complete
  Debug/Release builds, native-control and feedback-view checks, repository
  audit and a ten-second optimized benchmark against the 30-second limit.
  The new clock and black strips were inspected in synthetic Demo; no live
  radio/RF test or real feedback submission. Feedback delivery still awaits
  server setup.

## New in 2026.1003_002

- **Verified download.** Developer ID signed, notarized and stapled. Public
  hashes, Gatekeeper and matching ZIP/DMG app contents independently checked;
  VirusTotal reported 0/75 detections. The exact signed app passed an
  eight-second launch with scratch preferences and networking denied.

- **Visible update shortcut.** When an update is offered, the status-bar version
  pulses yellow with a hovering “Update Available!” sticker. Click it to open
  Software Update; the standard app-menu command stays available.
- **Feedback button glow.** A gentle theme-colored pulse draws attention to
  Provide Feedback. Both animations stay steady with Reduce Motion.
- **Full-width RF meters.** Power and SWR scales reach the panel's right edge,
  with readings beside the centered labels and end labels kept within bounds.
- **Clear connection checks.** Checking progress, completion time and specific
  HTTP/network/service status replace the unchanged generic feedback message.
  Feedback delivery is still awaiting server setup; drafts remain available.
- **Validation.** 2,170 tests, five intentional skips, zero failures; clean
  Debug/Release builds, focused checks, repository audit and a nine-second
  optimized performance check against the 30-second limit. Offscreen production
  UI renders inspected; no live radio/RF test or real feedback submission.

## New in 2026.1003_001

- **Black instrument faces.** Solid black backgrounds for the frequency
  readout and RF power/SWR meters keep the digits and scales clear.
- **S-meter under the frequency.** A calibrated ruled LED bar matches the
  power/SWR style and shows S-units plus dBm. It replaces the console tuning
  ribs and header meter; digit click/scroll, typed entry and step buttons remain.
- **Direct mode buttons.** USB, LSB, CW, AM, SAM, FM, NFM and DSB are exposed
  beside the filter presets, with the current mode highlighted.
- **Clearer UTC clock.** Larger amber digital numerals across interface palettes.
- **Verified download.** Signed, notarized and stapled; public hashes,
  Gatekeeper, signatures and matching ZIP/DMG app contents independently checked.
  VirusTotal: 0/75 engines flagged. The exact signed app passed an eight-second
  launch with scratch preferences and networking denied.
- **Validation.** 2,170 regression tests, five intentional skips, zero failures;
  complete Debug/Release builds, native Demo checks and a 10-second optimized
  performance smoke against a 30-second gate. No live radio/RF session.

## New in 2026.1002_001

- **Customizable digital frequency display.** Choose among 30 styles, including
  native and slanted supplied fonts; pick separate colors for the main digits
  and final three digits, or import your own `.ttf`. Choices persist.
- **Redesigned upper console strip.** Digital numerals, mode-specific filter
  presets and calibrated power/SWR scales; narrow windows can scroll the strip.
- **Provide Feedback.** A form beside Ask the Crab accepts complaints, issues,
  praise, feature requests and other feedback, with optional contact email and
  app versions. Save a local JSON draft. Delivery and the private dashboard
  inbox are implemented but remain unavailable until the server is configured
  and deployed; reports do not send automatically.
- **Verified download.** Signed, notarized and stapled; downloaded checksums,
  Gatekeeper, signatures and matching ZIP/DMG app contents independently checked.
  VirusTotal: 0/75 engines flagged. The exact signed app passed an isolated
  launch with networking denied; all 30 font styles and custom-font checks pass.
- **Validation.** 2,170 regression tests, five intentional skips, zero failures;
  complete Debug/Release builds and a 9-second benchmark against a 30-second gate.

## New in 2026.0930_002

- **GPT-6.1 Sol codebase audit.** Repository-wide builds, static analysis,
  audit and regression checks, plus focused source review. This is a software
  sweep; physical radio/RF and live external services were not exercised.
- **Recording and streaming fixes.** Serialize Wave Editor recording saves
  and retain failures; discard stale TCI/Kenwood listener callbacks; resume
  queued overlay AAC after its HTTP header; handle joined and fragmented
  Icecast response headers.
- **Reduced audio contention.** Coalesce TCI burst scheduling into one pending
  drain and move recording interpolation outside the producer FIFO lock.
- **Validation.** 2,170 tests, five intentional skips, zero failures;
  focused AddressSanitizer/ThreadSanitizer, Debug/Release builds, 37 smoke
  checks and a 10-second optimized benchmark against a 30-second gate.
- **Verified download.** Signed and notarized; public checksums, signatures,
  Gatekeeper, stapled tickets and matching ZIP/DMG app contents independently
  checked. VirusTotal: 0/75 engines flagged. The exact signed app passed a
  20-second launch with isolated preferences and networking denied.

## New in 2026.0930_001

- **Fix for the crash shortly after connecting.** With paired LAN CAT enabled,
  the previous version's idle-client timer triggered a Swift thread-isolation
  assertion after ten seconds. The callback now runs correctly on the CAT queue;
  pairing, idle cleanup and transmitter interlocks keep their existing behavior.
- **Regression coverage.** A test runs the production timer through four ticks
  and checks that unpaired idle peers expire while paired/local peers survive.
  It reproduces the crash with the old code. All 2,165 tests (five intentional
  skips), Debug/Release builds, 50 optimized CAT tests and the performance
  benchmark passed. Physical radio reception remains an operator check;
  reproducing and fixing this fault requires no RF.
- **Verified download.** Signed and notarized; checksums, Gatekeeper and
  stapled tickets independently checked. VirusTotal: 0/75 engines flagged.
  The exact signed app also passed a 20-second isolated launch check.

## New in 2026.0929_001

- **AM, SAM and DSB filters to 20 kHz (#158).** The filter slider runs to
  20 kHz with 12/16/20 k presets; above 11 kHz the receiver keeps a 24 kHz
  path through the detector and audio stages, so the speakers get audio to
  half the filter width. Verified on a 41 m broadcaster with the SquareSDR 2.
- **TCI server, receive-only (#125).** Digital-mode programs and loggers that
  speak Expert Electronics' TCI connect to `ws://127.0.0.1:50001` for
  frequency, mode, filter, RIT, split, volume, signal reports, receiver audio
  and spots. Every transmit command is refused. Settings ▸ CAT.
- **Kenwood CAT over a serial port and the LAN (#126).** A pseudo-terminal
  port for loggers that only speak serial, an optional real serial device,
  and a LAN reach with pairing. Still receive-only.
- **Control API revision 1 (#122)**: VFO B and filter presets; tuning is
  refused while the shack is keyed, RF-hot or between native FT8 frames.
- **NetSDR**: 2 MHz span in 16-bit mode (#140) and a receive-only frequency
  calibration measurement against WWV/CHU (#142; writing to the radio stays
  locked until validated on hardware). Test-verified only — the unit was
  offline.
- **Speaker Tracker**: jump to an over from its row via the RF time machine
  (#119); event times now follow the clock.
- **Bug sweep**: about fifty fixes across the radio link, decoders, remote
  control and viewer chat, streaming, settings, files and station tools —
  including a crash when drag-panning toward 0 Hz, a stack-overflow class in
  callbacks held inside locks (which would have crashed the app after a few
  minutes with audio listeners on), FT8 spots stamped with the wrong band
  after a mid-slot retune, LoTW reports that could never be parsed, portable
  callsigns resolving to the home country, and viewer-chat commands accepted
  while the transmitter was armed. Full list in CHANGELOG.md.
- **Validation.** 2,164 tests (five intentional skips) passed, every smoke,
  audit and benchmark; live receive checks on the SquareSDR 2 (drag-to-pan
  with NCO retune, zoom-out rate stepping, wide AM/SAM, TCI and Kenwood over
  scripted clients). No RF was transmitted; transmit-side fixes from the
  sweep are staged for review, not shipped.

## New in 2026.0928_006

- **Compact TX Controls.** Status, ARM/PTT/Tune/two-tone and shortcuts share
  one pinned row. Fixed-width buttons and normal UI fonts replace the oversized
  pixel-lettered controls; timing fields fit together with their safety guidance.
- **YouTube Streaming.** Restored this name in the Station menu, window and
  feature catalog. Existing settings and other streaming destinations are retained.
- **Validation.** Debug/Release builds and 2,021 tests (five intentional skips)
  passed; the compact header was inspected in Demo at multiple widths. No RF
  was transmitted and existing TX interlocks are unchanged.

## New in 2026.0928_005

- **Horizontal TX Audio Chain.** Upright stage cards, left-to-right arrows,
  inset values and section navigation; rack units follow the same direction.
- **Compact transmitter fixes.** Effect choices open directly, and Roger beep
  appears immediately below Effect. Digital-profile forced bypasses display correctly.
- **Consistent auxiliary styling.** Shared console typography, compact measurement
  headings and themed update notes. Existing TX interlocks and DSP remain intact.
- **Validation.** Debug/Release builds, 2,021 tests (five intentional skips),
  presentation/control smokes and Demo UI checks passed. No RF was transmitted.

## New in 2026.0928_004

- **Aether-inspired native UI.** Blue-gray panels, cyan accents, narrow headings,
  inset values and compact controls extend through the console and auxiliary
  windows. Native macOS menus, radio behavior and TX interlocks are retained.
- **UI fixes.** EQ keyboard adjustment, stable Audio Unit fallback controls,
  readable TX policy rows, horizontally scrollable Speaker Tracker events, and
  scrollable long configuration forms.
- **Validation.** 2,021 regression tests, five intentional skips, zero failures;
  native-control and presentation checks passed. Some integration/device windows
  still need manual visual checks; no new live-radio validation is claimed.

## New in 2026.0928_003

- **Report an Issue and the other GitHub links now open this public repository.** They pointed at the private source repository, which showed a GitHub 404 to everyone else. Issues are open here.

## New in 2026.0928_002

- **Drag-to-pan keeps the waterfall.** Swiping the waterfall or spectrum past the edge of the sampled span (every swipe at ×1 zoom) retunes the radio's centre, and that used to clear the waterfall to black. The history now slides sideways by exactly the move, so every row stays under the relabelled scale and keeps scrolling; peak-hold and the ghost slide with it. The pan also keeps the whole receive passband inside the span.

## New in 2026.0928_001

- **Tuning controls.** A step cluster sits right of the frequency readout: ◀ ▶ move one step, ◀◀ ▶▶ ten, ⌥ ×10, ⇧ a fifth, and press-and-hold repeats (×10 after two seconds). The step menu runs 1 Hz to 1 MHz including the 9/10 kHz broadcast and 12.5/25 kHz channel rasters, or Auto; *Snap to step grid* makes each press land on the grid. The same step drives the wheel, the arrow keys and the flywheel.
- **Drag to pan.** Press, hold and swipe the waterfall or spectrum sideways to move the display window; at the edge of the sampled span the radio's centre follows on a live session, never so far that the tuned signal leaves it. A click still tunes, the red marker still drags, ⌘-drag keeps the old drag-tune.

## New in 2026.0927_010

- **Kenwood CAT emulation (receive-only).** Settings ▸ CAT ▸ *Kenwood CAT* serves the TS-2000 command set (FA/FB/MD/IF/AI/FT/SM/PC/ID…) and the PowerSDR ZZ equivalents on TCP 127.0.0.1:19090, for loggers and band decoders that speak Kenwood rather than hamlib — pick rig "Kenwood TS-2000" in the client. Tuning, mode, split and drive use the same paths as rigctl; auto-information sends a status after every change. Every keying command is refused in this build. Off by default; loopback only. See docs/KenwoodCAT.md in the source repository.

## New in 2026.0927_009

- **AGC threshold line on the panadapter.** DSP ▸ AGC ▸ *Threshold line on the panadapter* draws the AGC threshold — the level below which the AGC has no gain left (about −88 dBFS at the defaults) — as a dashed line labelled with its level and the max gain. Drag the line to set max gain; only the line's grab strip takes the pointer, so click and wheel tuning are untouched. Off by default; nothing is drawn with AGC Off.

## New in 2026.0927_008

- **Console header on one instrument row.** In the console layout every header control now sits on the same 24 pt row with the same rectangular face — Connect/Disconnect, the Full/VPN latch, Ask the Crab, the TX button, the UTC clock and the Settings gear. The legacy header is unchanged.
- **TX fault face.** A protection trip (SWR guard, rear-panel inhibit) that force-unkeyed the radio now shows as a red FAULT chip in the Transmitter bank with a Clear button and the reason as its tooltip, and the header's TX button reads TX FAULT until it is cleared.

## New in 2026.0927_007

- **Audio-only listeners: HLS, a live AAC stream and Icecast.** The OBS Studio window's new *Audio listeners* section serves the receiver audio from the built-in overlay server: `/listen` is a phone-sized page with a play button, `/stream.aac` a live AAC stream any player opens, and `/hls/live.m3u8` an HLS playlist for Safari, VLC and car radios that take a URL — same port and LAN switch as the overlay. *Voice only* mutes the audio between overs using the Speaker Tracker's gate, so a phone across the house hears voices, not hiss. The same audio can feed an Icecast 2 server (HTTP PUT or the legacy SOURCE verb, TLS optional, password in the Keychain) with automatic reconnects and plain-English refusals. Off by default; nothing here can arm, key or tune. Not yet exercised against a real Icecast server.

## New in 2026.0927_006

- **Shack cam picture-in-picture on the stream.** Live Streaming gains a *Shack cam* section: pick a camera (built-in, USB, Continuity or Desk View), a corner, a size (10–50 % of the frame) and Mirror, and the newest camera frame is composited onto every outgoing video frame before encoding — so YouTube, Twitch, Kick, Facebook and custom RTMP all carry the picture. Camera permission is asked the first time you switch it on; the camera runs only while you are live. The window itself, local monitoring and Meeting Share are untouched, and a camera that cannot be opened leaves the stream running without the picture.

## New in 2026.0927_005

- **Usage ping, round two.** With the anonymous usage ping on, heartbeats now also carry the radio firmware, audio output class, display size, console panel widths, hidden-feature count, update state, the install's first-run date, whether the previous exit was clean, and per-interval counts — FT8/FT4 decodes, completed decoder sessions, QSOs logged, seconds streaming, seconds keyed (with band/mode), average CPU %, average renderer frame time and dropped packets. Counts only: never decoded text, callsigns or frequencies, and the whole thing switches off in Settings ▸ Privacy. The public dashboard at hermitsdr.com/dashboard gains Activity and Performance tabs, and its store is now a documented SQLite database with an export tool for long-term analytics.

## New in 2026.0927_004

The streaming wave. Everything below is new in Station ▸ Audio & Streaming, off by default, and none of it can arm or key the radio.

- **Live Streaming to several destinations at once.** The YouTube Live window is now *Live Streaming*: one capture of the HermitSDR window plus receiver/TX audio is encoded once and published to every enabled destination — YouTube (stream key or account), Twitch, Kick, Facebook Live and custom `rtmp://` / `rtmps://` servers — each with its own Keychain key, reconnect ladder, lamp and log rows. A dropped destination is rebuilt alone while the others keep streaming. RTMPS is implemented but not yet verified against a real Kick or Facebook edge.
- **Decoder text as live captions.** In YouTube account mode, FT8/FT4 spots, CW skimmer copy and the CW/RTTY/Contestia/Digital Modes transcripts become `DEC:`-prefixed closed captions beside (or instead of) the spoken transcript, capped at six lines per ten seconds so speech always wins.
- **OBS Studio.** A built-in HTTP server serves a transparent browser-source overlay (callsign, dial, mode, S-meter, TX state, latest decodes, last QSO, stream state) with live updates, and an obs-websocket 5 client switches OBS scenes by band or mode and can start or stop OBS's own stream.
- **Viewer chat commands.** YouTube and Twitch viewers can tune the receiver with `!freq`, `!mode`, `!band` and `!zoom` inside the bands, windows, cooldowns and allow-lists you set. Receive-only by construction: the vocabulary has no transmit verb.
- **Social announcements.** "Now live" and per-QSO posts to Mastodon and Bluesky with the waterfall snapshot; nothing posts without a trigger you enabled, and the first post is always previewed.
- **Auto-Clips.** After each logged QSO or completed decoder session, a short MP4 — title card, then the scrolling waterfall with the receive audio from 20 s before the event to 5 s after — lands in `~/Documents/HermitSDR Recordings/Clips`, with Reveal, Post to Discord and an activity log.
- **Usage ping heartbeat.** With the anonymous usage ping on, HermitSDR now reports every 15 minutes while running (it was once a day) with coarse operating facts — radio family, mode, band, layout, feature flags, uptime — so the public dashboard at hermitsdr.com/dashboard can show installs running right now, by country and state or province. A separate switch, off by default, adds your 4-character grid square.

Full suite green; the streaming services were verified on loopback fixtures and fake ingest servers, not against live Twitch, Kick, Facebook, OBS, Mastodon or Bluesky accounts yet.

## New in 2026.0927_003

- **Meeting Share** (Station ▸ Audio & Streaming ▸ Meeting Share) puts the HermitSDR window and its audio into a **Zoom, Google Meet or Webex** meeting through the meeting client you already run. Paste the invitation link, a bare Zoom meeting ID with its passcode, or a Meet code; **Join** opens the meeting in the Zoom or Webex app when installed (Zoom deep link, passcode included) or in your browser. A per-provider checklist walks the window-share step: Zoom and Webex carry the Mac's sound inside the share, so the radio stays on your speakers; Google Meet's browser share carries no audio on macOS, so the window routes the radio audio to any virtual loopback device it finds (BlackHole and friends) for use as the meeting's microphone, with one click back to your speakers afterwards. Any other https meeting link (Teams, Jitsi, …) works as "Other". HermitSDR never joins a meeting itself and embeds no meeting SDK.

Full suite: 1,863 tests, zero failures.

## New in 2026.0927_002

- **Zoom in to ×32.** The panadapter zoom ceiling rises from ×8 to ×32; the 8192-bin analyzer still puts 256 bins across the window at ×32, so a single SSB or CW signal fills the display without turning blocky (a 12 kHz window at 384 kHz, 3 kHz at 96 kHz). Ask the Crab's zoom accepts 1–32.
- **Zoom out past the sampled span.** At ×1, the zoom-out button, the View menu and the Crab step the radio to its next higher sample rate when it offers one on a live session; at the radio's top rate, or during replay, the button disables as before.
- **Fixes found on the way:** a quick second zoom click no longer lands on an in-between value (steps compound from the animation's target), the frequency scale prints as many decimals as its tick step needs, and a long-standing scale bug is gone — whenever the visible span was narrower than the RX passband or TX footprint (a 9.5 kHz AM profile at ×16 on 96 kHz), those fills grew the overlay past the window and every tick was drawn stretched while the cursor readout stayed right.

Verified in a synthetic session at 96 kHz: cursor readout and scale agree at ×16 and ×32. Zoom-out rate stepping awaits a live radio. Full suite: 1,857 tests, zero failures.

## New in 2026.0927_001

- **The console layout is now the default.** Receiver bank, transmitter bank and workspace around a full-height spectrum, six palettes and the compact header greet every launch. The original layout stays available: untick **View → Appearance → Console Layout**. A choice you already saved either way is respected.
- **A nodding hand beside the footer's Receiver / Transmitter / Workspace buttons** keeps pointing at the panel toggles so they are never overlooked. It holds still under Reduce Motion; its tooltip names the ⌘⌥1 / ⌘⌥2 / ⌘⌥3 shortcuts.

Full suite: 1,857 tests, zero failures.

## New in 2026.0926_004

- **Console Preview: the transmitter bank joins the receiver bank in the instrument style.** View → Appearance → Console Preview is an opt-in layout under review, not the default. Its right bank is now a narrow 240–400-point column: a lit "Transmitter" tab with the fixed-color SAFE / ARMED / ON AIR chip, a boxed TX frequency readout, a two-row rectangular ARM/PTT and TUNE/2 TONE cluster, Drive and Mic gain as aligned label / thin track / boxed-value rows, and adjoining Source / Processing / Keyer tabs with boxed popups, lamp-style toggles and the same value tracks. Every transmit gate, refusal, label and tooltip is the same code as the full TX Controls window, which keeps its original row.
- **Receiver and transmitter banks run the full window height**, with the bottom Activity / Decoders / Log / Media workspace sitting under the spectrum only.
- **The receiver bank gained AGC speed and noise-reduction popups, an auto-notch latch and a Record group** — IQ (.hiq) and audio (WAV) start/stop latches with elapsed time, a recordings-folder button and the RF time machine. While Console Preview is on, the header's recording buttons and the File menu's start/stop recording items step aside because the bank owns them; the original layout is unchanged.

Software-only release: no radio protocol, DSP or transmit interlock code changed. Checked in a synthetic Demo session; the armed and keyed faces of the new cluster still await a live-radio look. Full suite: 1,857 tests, zero failures.

## New in 2026.0926_001

- **NetSDR header chip names the real jacks.** On an RFSpace NetSDR session the RX chip reads **RX RF 1** (or RF 2) instead of a single-input placeholder, and its tooltip names all three rear-panel connectors: RF 1 (main A/D), RF 2 (the X2 option board's input, inactive when the radio reports no X2 board) and REF (the reflock board's 10 MHz reference). With an X2 board the chip becomes the RF 1 / RF 2 switch.

## New in 2026.0925_004

- **RFSpace NetSDR front end in Settings.** A new *RFSpace NetSDR* section appears while a NetSDR is connected: RF input selector (RF 1 / RF 2 — RF 2 stays greyed out until the radio reports an X2 board, so a unit without one can never be switched onto a dead jack), the four hardware RF gain steps (0 / −10 / −20 / −30 dB), a preselector menu (Automatic, the ten fixed bandpass filters, Bypass, Mute and the down-converter path when fitted), and A/D dither / A/D gain 1.5× toggles. Choices persist and re-apply on connect. The link asks the radio for its installed options on every connect and shows them; discovery rows badge X2 / REF LOCK / DOWN CONV / UP CONV.
- **NetSDR link hardening.** Control writes keep their order under backpressure, missing control replies or I/Q for five seconds return you to the connection screen with the reason shown, late and duplicate I/Q packets are dropped instead of blended, and static-IP assignment validates the actual subnet mask, network/broadcast addresses and gateway. Live-checked on a NetSDR (firmware 1.13): 40 minutes without a watchdog trip, zero sequence errors, and an Ethernet pull recovered on the next Connect.
- **The Dev build keeps its own secrets.** Debug builds use a separate Keychain service, so a test sign-in can never overwrite the installed app's YouTube stream key, Discord token or pairing tokens.

## New in 2026.0925_001

- **A dropped YouTube link no longer ends the stream.** When the RTMP connection to YouTube dies mid-broadcast (uplink hiccup, an ingest-edge restart), HermitSDR now reconnects on its own — up to eight attempts over about two minutes, alternating between YouTube's primary and backup ingest — rebuilding the window capture and encoders on a fresh session while the broadcast stays up on YouTube's side. The window shows **RECONNECTING**, the diagnostics log narrates every attempt, and a resumed link reports "Reconnected — media is flowing again". Live captions and the VOD transcript survive the gap. A refused connection is now retried immediately instead of waiting out a 20-second watchdog, and the coaching says "TCP never connected" when that is what happened.
- **Account mode watches the broadcast while live.** Once a minute HermitSDR asks YouTube for Stream Health and the broadcast state: BAD/no-data transitions land in the log with the fix (bitrate first), and a broadcast ended from YouTube Studio stops the local capture cleanly instead of streaming into a finished event.
- **Automatic broadcast title.** Leave the Title field blank and account mode names the broadcast after the moment you press Go Live — today's date, the dial frequency and the mode, e.g. "2026-09-25 · 7.074 MHz USB". A typed title still wins. Stream-key mode cannot name a broadcast (YouTube Studio's stream settings do); the log now says so.

Verified end to end on a loopback fake ingest (three server-side drops resumed within a second each with media flowing; a dead listener climbed all eight attempts to the final failure), not yet against a live YouTube broadcast. Full suite: 1,832 tests, zero failures.

## New in 2026.0924_001

- **RFSpace NetSDR receive support.** The connect sheet now finds an RFSpace NetSDR beside the openHPSDR radios (its own LAN discovery), shows firmware, serial and MAC with a **RECEIVE ONLY** tag, and connects over the NetSDR's TCP control + UDP I/Q protocol in 24-bit mode. Spans of 48–768 kHz are offered; the radio streams 50–800 kHz and is resampled 24/25 onto the receiver's grid. RF gain maps onto the hardware's four steps (0/−10/−20/−30 dB), the preselector stays automatic, and an A/D overload lights the OVF badge.
- **A NetSDR with no address gets one from the app.** A unit whose DHCP request went unanswered answers discovery from 0.0.0.0; its row offers **Assign IP…**, which writes a static address, mask and gateway (or DHCP mode) into the receiver — applied within seconds, no reboot.
- **Receive-only means receive-only.** On a NetSDR session the TX banner, ARM, PTT, TUNE, drive, TX antenna chip, panadapter TX footprint and the FT8 panel's transmit row are absent, and every keying source (UI, CAT, hardware key, Stream Deck, MIDI) is refused — the same way a Hermit Remote relay is treated.

Live-validated on an RFSpace NetSDR (firmware 1.13) with a 40 m dipole: discovery, static-IP assignment, a clean 400 kHz stream, correct sideband sense, and 40 m FT8 decodes. Nothing was keyed. Full suite: 1,823 tests, zero failures.

## New in 2026.0921_002

- **Any MIDI controller becomes a radio panel.** Station ▸ Control Devices ▸ MIDI Controller reads every CoreMIDI source on the Mac — DJ decks, X-Touch-style knob boxes, CTR2-MIDI, Arduino encoders, a pedal, a Bluetooth keyboard's pads — with no permission prompt, filtered by name and channel so a music keyboard cannot tune the radio. Press **Learn**, move one control, assign it: an endless encoder tunes the VFO one step per detent with speed acceleration (and honours the dial lock); a knob or pitch wheel sets AF volume without jumping (it waits to pass through the current level, then follows); a pad fires any of the Stream Deck's actions — bands, modes, NB/NR/ANF, mute, memories, antennas, spoken status, media pads — through the same executor, so the two panels can never disagree. Three encoder conventions are supported and guessed at Learn time. Unplugging the controller releases anything it was holding.
- **It cannot key the radio in this build.** PTT, TUNE, MOX and CW-paddle assignments are accepted by the editor but refused at press time with a receipt naming why; the keying wiring is staged for review.

Verified on this Mac with a virtual MIDI source (tuning, acceleration, volume pickup, band pad, PTT refusal, unplug/re-plug); no physical controller yet. Full suite: 1,798 tests, zero failures.

## New in 2026.0921_001

- **Your shack microphone no longer leaks to Discord or a live stream between overs.** With ARM and TX Monitor on, the mic check you hear in the speakers used to ride along with the receiver audio to every remote listener. Remote listeners now hear the monitor voice only while the transmitter is actually keyed — and they hear your transmission even with TX Monitor off.
- **Control API for lightweight remote clients (receive-only first milestone).** A documented, versioned WebSocket-over-TLS endpoint (`docs/ControlAPI.md` in the source tree) lets a thin client on another computer mirror the radio's state, tune, change mode/filter/gain, and receive the audio and a spectrum stream — the Mac does all the DSP. Same pairing and certificate pinning model as Hermit Remote, off by default, and it cannot transmit: transmit messages are reserved and refused.
- **The panadapter trims itself and labels peaks.** An Auto latch parks the display floor just under the band noise and follows band changes; a Peaks menu labels the strongest signals in dBm or S-units.
- **AGC you can tame.** A Max gain slider stops a quiet band roaring up between overs; slope and hang are adjustable and there is a Long speed. CW gets an audio peak filter that only the speaker hears.
- **Dial lock, a four-register band stack, and spoken status** (frequency, mode, S-meter, power/SWR) for eyes-free operating.
- **Media Deck Auto PTT.** A header latch keys the transmitter while a pad plays — behind ARM and every existing interlock, off at every launch, with a three-minute time-out.
- **Speaker Tracker learns the channel.** A channel-normalized voiceprint is the new default, with a tag-and-report tool so a real net can show whether it tells operators apart. Still unproven on real voices.
- **ANAN: sub-receiver on the RX2 input**, with its own filters — a second antenna or a second band at once.
- **Every release DMG is now checked with VirusTotal before publication**, and the website shows its SHA-256 with the verdict. This first release predates the API key, so it is marked "not scanned"; the hash and lookup link are published.

The release completed the full software suite (1,784 tests) with zero failures and clean Debug/Release builds. No radio was connected and nothing was transmitted: every feature above is verified by tests and builds only, and the on-air and by-ear checks are still to come.

## New in 2026.0920_001

- **Discord is now a practical remote front panel.** In your chosen control channel, direct mentions such as `@HermitSDR status`, `help`, `frequency`, `mode`, `signal`, `uptime`, `recording`, `decoders` and `waterfall` answer immediately without being trapped behind the conversational cooldown. Open-ended mentions still go to the isolated AI co-host. The voice connection now implements Discord's required DAVE end-to-end encryption, so live receiver audio reaches the voice channel again.
- **Two receive-side regressions fixed.** Switching Protocol 2 Diversity on or off can no longer strand the DSP and freeze the waterfall, and stale time-machine bookmark errors no longer compare buffer depths from different connection generations.

The release completed the full clean software suite with zero failures and clean Debug/Release builds. Direct mentions, slash status, waterfall posting, notification suppression and DAVE voice audio were exercised live with the ANAN; no transmission was involved.

## New in 2026.0916_003

- **Speaker Tracker works on a real band now.** Its first on-air outing on a 40 m phone net showed it could not tell one over from the next: the transmission detector listened to the AGC-levelled audio, which never goes quiet between overs, so every "transmission" ran to the 60 s limit and the analysis fell a minute behind. The tracker now watches the receiver's own signal-strength reading (the same one the squelch uses) to decide when someone is transmitting, learns the band's noise floor in the first half second, and analyses each over in about a tenth of a second on a queue that can never stall the audio. On the same net after the fix it cut 13 overs of 2 to 60 s cleanly. Whether the built-in voiceprint can tell speakers apart on SSB is still an open question that needs an operator's ears on a net with known voices.
- **Under the hood:** FM polarity and wide-FM occupancy tests, CAT `FM`/`FMN` round trip, FM settings persistence tests, the CW keyer and operator TX policy in the capability table, and documentation for audio device changes, latency and the sidetone-vs-RF timing bound.

The release completed the full software suite (1,630 tests) with zero failures. The Speaker Tracker was exercised receive-only on a SquareSDR 2; no transmission was involved.

## New in 2026.0916_002

- **Stream Deck, for real.** Station › Control Devices › Stream Deck Setup gains a **Connect** switch that opens an Elgato Stream Deck (MK.2 or the 2019 15-key model) over USB and drives it from your layout. Band, mode, tune-step, NB/NR/ANF/split/sub-RX/mute/record/skimmer toggles, palette, antenna and Media Deck pads all work from the keys, and the faces show live state: the current band lights and shows the dial, the current mode lights, toggles light when on, and PTT/TUNE keys read SAFE, ARMED, ON AIR or CARRIER. PTT on the panel is hold-to-transmit and goes through the same ARM interlocks as the on-screen button; TUNE toggles. A first run gets a ready-made starter page; the setup window mirrors the panel while it shows the page you are editing. macOS asks for Input Monitoring the first time. Quit the Elgato app first — it holds the device.
- **Fixed:** the Stream Deck editor's key previews had never rendered (a bitmap-format mistake), so they were blank in every earlier build.

The release completed the full software suite (1,618 tests) with zero failures. The panel was exercised on the bench (tiles, brightness, serial and firmware readback); no transmission was involved.

## New in 2026.0916_001

- **Ask the Crab knows the nets.** "Monitor the MAGNET HF net on 40m" now tunes 7.115 MHz USB, starts the Contestia 4/250 decoder at the published 900 Hz offset and tells you which regional net is on or next; "listen for MAGNET JS8" goes to the JS8Call watch channel. The app resolves the request from its own MAGNET HF schedule before the language model answers, so the assistant can no longer invent a frequency for it.
- **"40m" is a band, not a frequency.** A band word in a request switches band instead of being tuned as 40 MHz, and a frequency the assistant narrates that the radio's own receipts do not support is replaced by the receipt.

The release completed the full software suite (1,609 tests) with zero failures. No transmission was involved.

## New in 2026.0915_008

- **YouTube on the air.** TX Controls › Source now offers **App audio**: HermitSDR captures its own audio output (the Media Deck's YouTube and web pads) and feeds it to the transmitter behind the usual ARM and PTT. Only this app is captured; macOS asks for Screen Recording permission the first time.
- **Sign in to YouTube.** The Media Deck's YouTube pads run in a persistent web session. Sign in with your Google account from the pad editor or the player sheet; a YouTube Premium account then plays without ads. Sign out wipes the session.

The release completed the full software suite (1,600 tests) with zero failures. No transmission was involved.

## New in 2026.0915_007

- **Twelve new digital decoders in one window.** Decode › Digital Modes hosts PSK31/63, Olivia, MFSK16, THOR, DominoEX, Hellschreiber, 300-baud HF packet/APRS, JS8 receive, WSPR, JT65, JT9 and Q65 — one mode at a time, receive only. Text modes print, weak-signal and packet modes list decodes with S/N and offset, Hellschreiber paints. Ask the Crab can start any of them ("decode WSPR here"). Built from the published protocols; loopback thresholds and every known limitation are listed in the docs. None has been checked on the air yet.

The release completed the full software suite (1,597 tests) with zero failures. No transmission was involved.

## New in 2026.0915_006

- **Coast Guard fax tuning, checked on the air.** "Take me to a WEFAX frequency for Boston Coast Guard and begin decoding" now lands on NMF's right outlet even when the on-device model invents a frequency or leaves the station blank, and the outlet choice considers how far you are from the transmitter: near Boston the 6340.5 kHz outlet painted the 1538Z surface analysis at S9+27 while 9110 kHz was noise. Verified live on a SquareSDR 2.
- **The crab no longer apologizes after doing the job.** If Apple's on-device model fails to write its sentence after a tool has already run, the crab answers with the tool's own result.

The release completed the full software suite (1,498 tests) with zero failures. Receive only; no transmission was involved.

## New in 2026.0915_005

- **Ask the Crab can look things up.** Ask "what is MAGNET HF?" and the crab checks HermitSDR's own features first, then — only if you turn on **Web search for unfamiliar terms** under its gear (off by default) — searches the web. On-device it uses DuckDuckGo and Wikipedia; with the Claude API it uses Anthropic's hosted web search and cites its sources. Only the search terms leave your Mac.
- **The crab knows the Coast Guard radiofax stations.** "Take me to a WEFAX frequency for Boston Coast Guard and begin decoding" tunes NMF's scheduled outlet for the current hour, 1.9 kHz below the assigned frequency in USB, and starts the decoder. New Orleans, Point Reyes, Kodiak and Honolulu are covered too. It no longer calls a ham frequency a Coast Guard one.

The release completed the full software suite (1,498 tests) with zero failures. No transmission was involved.

## New in 2026.0915_004

- **Contestia decoder.** Decode › Contestia Decoder receives Pawel Jalocha's MFSK mode natively — 4 to 64 tones, 125 to 2000 Hz, Walsh-coded FEC blocks with sync and S/N gating, LOCK / S/N / offset readouts. Written from the published protocol; no on-air reception yet.
- **Ask the Crab starts decoders.** "Monitor Contestia on 7.115" now tunes 7.115 USB and starts the decoder; the same works for FT8/FT4, CW, RTTY, SSTV, weather fax and ALE. Modes without a native decoder get an honest answer and the audio route to fldigi.
- **Speaker Tracker (2026.0915_003).** Decode › Speaker Tracker, off by default: received voice transmissions are grouped by voice as `UNKNOWN n`, and once you name a voice later transmissions are matched with a visible similarity score. Everything stays in a local file; no audio is kept.
- **Transverter profiles (2026.0915_002).** Settings › Transverters: named IF→RF paths with an explicit drive ceiling. The dial, CAT, logbook, spots and TX policy read RF; the radio stays on its IF; TX is refused for receive-only profiles.
- **CAT over the LAN now requires pairing (2026.0915_001).** With Allow LAN on, other machines may read but must send `\pair` with the code shown in Settings before they can tune, change mode or key. A legacy toggle keeps raw rigctl for Hamlib clients on another machine, behind a warning.

The release completed the full software suite (1,491 tests) with zero failures and the repository audit. No transmission was involved.

## New in 2026.0914_004

- **Replayed decodes are labeled.** FT8 and FT4 rows that came from the time machine or a file replay now carry an orange REPLAY badge in the panel, the same marker Decoder Activity already used. Those rows were never fed to the sequencer or PSKReporter; only the label was missing.

The release completed the full software suite with zero failures and the repository audit. Two more on-air QSOs (KN1B and KJ5DZV, FT8, 40 m, 2026-09-15) were worked with the previous release on the way to this one.

## New in 2026.0914_003

- **Skimmer stops reading FT8 as Morse.** A tone that never keys off during the probe is now labeled DATA rather than CW, and a candidate that follows FT8's 12.6-second-on, 2.4-second-off cadence twice stays DATA until the pattern breaks. DATA rows carry no text and are re-examined every ten seconds, so a station that opened with a tune-up gets its decoder back.
- **About window diagnostics reachable by automation.** The Copy System Information button now carries an accessibility label and identifier.

The release completed the full software suite with zero failures and the repository audit. No transmission was involved.

## New in 2026.0914_002

- **Second on-air QSO, and the sequencer learned from the first.** WU1T ↔ W8NGA (EM89), FT8, 7.074 MHz, 15:53 UTC at 20 % drive: report, R-report, one RR73, their 73, done. The morning's contact had kept repeating RR73 after the other station moved on; the cause was a retry counter that any message addressed to us could reset. RR73 now has a hard two-frame allowance, an exchange closes the moment the partner is heard working someone else, and a new caller is answered straight away once the first RR73 has gone out. Clicking a decode row no longer moves the dial while a contact is running.
- **Skimmer keeps the fast senders.** The chatter blanker introduced this morning had silenced a genuine 52 WPM station; it now judges by what a row prints (noise makes only E/T/I/S/H) rather than by speed alone. The RTTY verdict also demands two clean tones, so FT8 signals sharing a channel stop appearing as RTTY.
- **RF Vision stops calling flicker CW.** Narrow keyed-looking tracks that only poke 8 or 9 dB above the mask stay "?" instead of "CW"; real CW runs far stronger.

The release completed the full software suite with zero failures, the repository audit, and a live re-check of the rebuilt receive-analysis coordinators on the SquareSDR 2. The on-air work was owner-authorized for this session at 20 % on 40 m only; 1.7 to 1.8 W into the amplifier input at SWR 1.16, no external meter, no IMD claim.

## New in 2026.0914_001

- **First on-air QSO.** HermitSDR's native FT8 sequencer worked its first contact: **WU1T ↔ KA3MAJ, FT8, 7.074 MHz, 2026-09-14 14:06 UTC**, on a SquareSDR 2 driving a Mercury Lite amplifier into a 40 m dipole at 30 % drive. KA3MAJ answered the first CQ; the exchange ran and logged itself. Six frames keyed 12.6–12.7 s with 17.3–17.5 s receive gaps under the Mercury Lite timing preset, whose "Amp RX wait" state was seen live.
- **OmniSkimmer copies real CW.** Skimmer rows on a live band used to read 90–150 WPM strings of E and T. The per-signal decoder seeded its dit length from the very first 8 ms envelope blip and could never speed back down, so one glitch pinned a signal at maximum speed for good. It now seeds from three marks, ignores glitches, re-seeds in both directions, stays quiet between overs and blanks chatter. On 40 m it copied `CQ … DE N3CU K` and `73 DE N3CU` at 17–18 WPM within a minute, and a replayed capture reads a full ragchew verbatim.
- **Spaced JS8 confirmed.** A six-frame native JS8 message sent one frame per alternate 15-second slot — the cadence the Mercury Lite preset produces — was decoded and reassembled in order by JS8Call 3.0.3, closing the last open item on the amplifier timing controls.

The release completed 1,439 software tests with zero failures and four optional
skips, the repository audit and a receive-only decoder pass on 40 m (FT8, FT4,
time machine bookmarks, buffer export). The on-air work was owner-authorized
for this session at 30 % drive on 40 m only; app telemetry read 2.0 W into the
amplifier input at SWR 1.16, with no external meter and no IMD claim.

## New in 2026.0913_001

- **JS8 timing and handoffs.** Native JS8 keeps its normal 15-second clock and full-frame watchdog when FT4 receive mode is selected. Starting CQ or replying cleanly replaces a pending or completed JS8 program; callbacks from an old transmission cannot take over a new one.
- **Native digital amplifier timing.** TX Controls has optional maximum-TX and minimum-RX settings, including a Mercury Lite preset of 60 seconds TX / 15 seconds RX. Frames must fit with the transmit tail, and the receive interval survives STOP and mode changes. These controls apply to native FT8/FT4/JS8; manual PTT, TUNE and external CAT applications have separate operating limits.
- **Calibration panel repaired.** CAL PROFILE now displays its fields and Guided measurement fit correctly. JSON profile actions are labeled separately from CSV point imports, and imported measurement evidence is retained when saving.

The full software suite passed 1,413 tests with zero failures and three optional
skips. A SquareSDR 2 / Mercury Lite dummy-load session demonstrated amplifier
output and a per-radio calibration repeat: HermitSDR and the Bird meter agreed
at approximately 4.6 W input, with 343 W on the Mercury output display. Those
carrier checks do not validate the native digital timing controls or JS8
reassembly with inserted receive intervals; those checks remain pending.

## New in 2026.0911_002

- **Native JS8 transmit.** HermitSDR now has its own JS8 (normal submode) modulator — a clean-room port of JS8Call's transmit path (varicode frames, CRC-12, LDPC 174/87, Costas sync, FT8-parameter GFSK). It was checked against a real JS8Call 3.0.3 decoder: a six-frame @MAGNET distress message rendered by the encoder decoded frame for frame and came back reassembled as `WU1T: @MAGNET FLASH EMERGENCY TEST FROM HERMITSDR GRID FN42`.
- **MAGNET HF Emergency → SEND NATIVE JS8.** The window shows the exact frame plan (how many 15 s slots) and sends the message itself, one frame per slot, behind the same ENABLE TX, ARM, USB and transmitter-interlock checks as native FT8; STOP releases the frame on the air. The JS8Call-app hand-off, CW auto-key and voice script remain as alternatives.

The release completed 1,398 software tests with zero failures and three intentional
skips, a clean Debug build and the repository audit. No RF was transmitted: the
decoder check played the encoder's audio into a virtual sound device feeding
JS8Call, not the radio. The first keyed native JS8 frame into a dummy load is a
separately approved step, as native FT8 was.

## New in 2026.0911_001

- **MAGNET HF Emergency Broadcast.** Transmit ▸ MAGNET HF Emergency… (⌘⌥⇧E) is a distress instrument for the MAGNET HF mutual-assistance network (magnethf.com). It shows live whether a regional Contestia 4/250 net is on the air or only the round-the-clock JS8Call watch (7.115 / 14.115 MHz USB) is available, with the next net in UTC and local time and a receive-only Tune button per channel. Set your callsign, grid, state and region once; pick a precedence (FLASH / IMMEDIATE / PRIORITY / ROUTINE), type the message, and the window composes it three ways — a JS8Call directed text to @MAGNET, a spoken MAYDAY / PAN PAN script with phonetics, and a keyer-ready CW string.
- **JS8Call bridge.** HermitSDR has no JS8 modulator, so the window drives a running JS8Call over its local API (Settings ▸ Reporting ▸ API, port 2242): probe it, point it at a watch channel, stage the text, or send it. JS8Call keys the rig itself — normally through HermitSDR's rigctl server, so ARM and every interlock still apply. A CW auto-key option uses the same gated keyer path as CAT `send_morse`.

The release completed 1,384 software tests with zero failures and two intentional
skips, a clean Debug build, the repository audit, and a hands-on pass through the
window in the development app. No radio was involved, nothing was transmitted, and
no transmitter interlock behavior changed. JS8Call was not installed on the build
Mac, so the bridge's socket path awaits a live check.

## New in 2026.0909_001

- **Media Deck crash fixed.** Playing a Media Deck pad on 2026.0908_003 could abort the app the moment audio started (a Swift 6 actor-isolation trap on the audio engine's tap callback, not a DSP or radio fault). The pad-level meter and stream taps, and the crab's voice-dictation microphone tap, no longer inherit the window's main-actor isolation. Nothing about routing, levels, fades, streaming or transmit changed.

The release completed 1,376 software tests with zero failures and two intentional
skips, clean unsigned Debug/Release builds, and the CI smokes — including a new
one that drives the exact production tap code through an offline audio engine
and proves the old closure shape still traps. No radio was involved and no
transmitter interlock behavior changed.

## New in 2026.0908_005

- **Audio Unit hosting.** Station ▸ Audio & Streaming ▸ Audio Units hosts the effect Audio Units installed on your Mac as independent RX and TX insert chains. Units load out-of-process where the component allows (AUv3 and Apple's remote-hosted effects); in-process-only units are badged. Each chain starts with **master bypass on** until you audition it; a unit that errors or overruns its time budget is bypassed on that block and quarantined, and the chain keeps flowing. Latency per insert is shown. RF stays behind the same interlocks and the limiter runs after every insert; the Digital profile bypasses the block. VST3 is not hosted.
- **PureSignal memory terms (2026.0908_004).** PA Linearity gains a LUT / Memory candidate picker. The memory corrector composes the memoryless table with a bounded memory polynomial and inherits every safety clamp; it is session-only, default off, and behind the same ≥1 dB trial gate. On the ANAN dummy load it was accepted at 30 % (+21.5 dB, versus +20.3 dB for the table alone) and correctly rejected at 50 % by the no-agreement fail-safe. Bench notes record that both correctors bottom at an SFDR of about 52 dBc, pointing at the feedback measurement path as the next thing to check.

The release completed 1,376 software tests with zero failures and two intentional
skips, signed and clean unsigned Debug/Release builds, and the CI smokes. All
transmissions were bounded two-tone or file pulses into a 1500 W dummy load at
≤50 % drive with the SWR guard on; the radio finished disarmed. No transmitter
interlock behavior changed.

## New in 2026.0908_003

- **FT8 free-text beacon.** The FT8 panel gains a BEACON row: up to 13 free-text characters, an interval in seconds (default 30 — every other 15 s slot), and a repeat limit (default 5; 0 runs until stopped). It uses the same interlocked native-TX path as CQ — ARM, ENABLE TX, USB and the coordinator are re-checked on every frame — and, being unattended, stops itself with a reason on any refusal. Identification and band-plan compliance remain the operator's responsibility.

The release completed 1,346 software tests with zero failures and two intentional
skips, signed and clean unsigned Debug/Release builds, and the CI smokes. A
two-frame, 30 s beacon was verified into a dummy load at 3 % drive; the radio
finished disarmed. No transmitter interlock behavior changed.

## New in 2026.0908_002

- **PureSignal works.** A synthetic loopback fixture found why every earlier predistortion trial was a no-op (the correction table was indexed on the wrong amplitude scale) and two smaller flaws. With the fix, the first level-matched trial on the ANAN-7000DLE MK2 dummy load at 10 % drive was **accepted: IMD3 32.1 → 68.8 dBc (+36.7 dB)**, correlation 1.000, agreeing steady banks. The correction stays session-only, attenuation-only (peak power unchanged) and behind Capture → Trial LUT → the ≥1 dB gate → hard bypass by default.
- **Trustworthy trial verdicts.** Analysis windows that span an unkey or contain ramp/silence are labeled SETTLING / TAIL and never set the reference or judge a trial; trials skip 0.75 s of settling, need two agreeing steady banks, and fail safe. The PA Linearity window shows window levels, wire mapping and the reference/trial levels side by side.

The release completed 1,325 software tests with zero failures and two intentional
skips, signed and clean unsigned Debug/Release builds, and the CI smokes. All
transmissions were 5.5 s two-tone pulses into a 1500 W dummy load at 3–10 %
drive with the SWR guard on; the radio finished disarmed. No transmitter
interlock behavior changed.

## New in 2026.0907_008
## New in 2026.0907_008

Seven releases since 001, all landed on the same day:

- **Media Deck FX rack** — pitch, speed, echo, reverb, drive and tone sliders live on every playing pad, eighteen one-click profiles (Stadium, Underwater, Chipmunk, Demon, Gum Mouth and more), per-pad FX pins, hold-to-play pads, waveform thumbnails, and click-an-empty-pad-to-add-files.
- **FT8/FT4 station clock drift** — the panel's CLOCK row learns your slot-clock offset from the stations heard and applies a bounded correction to decode capture and native TX slots; live-converged on 40 m.
- **CW send_morse fix** — CAT Morse messages no longer release the key at the first word gap, and every refused key request (UI, CAT, paddle, hardware key) now shows in the TX Controls banner.
- **Ten-band parametric TX EQ** with per-block bypass in the TX Chain Map and gain-matched A/B; the eight-band graphic EQ remains the default.
- **Wave Editor** (Station ▸ Audio & Streaming) — record RX, microphone or the processed TX monitor to 48 kHz WAV, edit non-destructively with undo/redo, export atomically, and hand the result to the TX file player or a Media Deck pad. Editing never keys.
- **Adaptive noise reduction** — a clean-room NR2/EMNR-class reducer beside the spectral gate and RNNoise, with strength and artifact controls and a level-matched A/B latch.
- **Station devices** (Station ▸ Control Devices) — a framework for amplifiers, tuners and band directors over TCP or serial, with a demo amplifier; device faults can only add a TX inhibit, never key the radio.

The release completed 1,305 software tests with zero failures and two intentional
skips, signed and clean unsigned Debug/Release builds, and the CI smokes. Bench
work on the ANAN dummy load at 3 % drive confirmed the two-tone and limiter
scopes, the CW fix and the parametric EQ keying cleanly; audible A/B checks
remain the operator's. No transmitter interlock behavior was weakened.

## Recent feature additions

- **Features catalog:** Station → Features… (⌘⇧F) searches 53 tools and lets
  you show or hide entry points. Requirements and dependencies are explained;
  settings, saved data and ongoing activity are preserved. Reset restores
  visibility without enabling services, AI, decoders or transmit.
- **Logbook workspace:** Log → QSO Log adds ADIF import/edit/export, bulk
  changes, saved filters and automatic backups, tested with 100,000 contacts.
  Its **Awards…** and **World & radar…** buttons open DXCC/WAS/grid analysis,
  an interactive globe, UTC gray line, paths and local DX radar.
- **Waterfall visibility:** palette icon → Dynamic Underlays offers Aquarium,
  Night Garden and Deep Space. Deep Space and Night Garden now have separate
  **Signals over scenery** and **Underlay brightness** sliders, signal colors
  and a **High contrast** shortcut. Scene and marquee settings also open from
  View and the Features catalog. SKIM continues to start off each launch.

## Download & install

1. Open the [latest release](../../releases/latest) and download
   **`HermitSDR-<version>.dmg`** (or the `.zip`).
2. Open the `.dmg` and drag **HermitSDR** to your Applications folder.
3. Launch it. The build is signed with an Apple Developer ID and
   notarized by Apple — the disk image itself is signed and stapled too —
   so it opens without any "unidentified developer" warning.
4. On first launch, grant the **Local Network** permission when macOS
   asks — discovery and streaming need it.

**Staying current is automatic.** HermitSDR checks for its own updates
(**HermitSDR ▸ Check for Updates…**, plus a quiet daily background check
you can turn off) and, when a newer signed build exists, shows you the
release notes and offers a one-click **Install & Relaunch** — it verifies
the download's Apple notarization and developer signature before
replacing itself. You can always come back here and grab a build by hand.

Every release ships with a `SHA256SUMS` file; verify a download with
`shasum -a 256 -c SHA256SUMS`.

## Requirements

- Apple silicon Mac (M1 or newer)
- macOS 15 (Sequoia) or newer
- An openHPSDR radio on your LAN (Ethernet recommended at 384 kHz and
  above): **Hermes-Lite 2 / SquareSDR**, or an **Apache Labs ANAN /
  Orion-class** radio on Protocol 2 firmware (an ANAN-7000DLE MK2 on
  fw 2.2.10 is the reference — fw ≤2.1.18 receives but is not recommended
  for transmit)

## Capabilities

<!-- Mirrors the app's built-in capability table (DSP/Capabilities.swift). -->
| Capability | Support |
| --- | --- |
| Radios | Hermes-Lite 2 / SquareSDR (openHPSDR Protocol 1) · Apache Labs ANAN Orion-class, e.g. 7000DLE MK2 (Protocol 2) · every other ANAN on Protocol 2 — ANAN-10/100 (Hermes), ANAN-10E/100B, ANAN-100D (Angelia), ANAN-200D (Orion), ANAN-G2 (Saturn) and an Atlas/Metis backplane — is recognised by name and receives through its Alex filter and antenna relays, transmit closed until validated on the hardware · Protocol 1 Hermes, Griffin, Angelia, Orion and Orion MkII boards are named and receive-only · RFSpace NetSDR (receive-only direct-sampling HF receiver: TCP control + UDP I/Q on port 50000, its own LAN discovery, in-app static-IP/DHCP assignment) · SDRplay over USB through SDRplay's API 3.15 loaded by a signed helper process (receive-only): **RSPduo** (1 kHz – 2 GHz, Single-Tuner up to 1.536 MS/s ZIF + Dual-Tuner 6 MHz LIF 1.62 MHz resampled 96/125 for independent VFO B SUB or coherent ADC0 + ADC1 Diversity RX, Tuner 1 50 Ω / Hi-Z & Tuner 2 50 Ω, notches, 24 MHz ref out, Tuner 2 bias-T; live-validated), **RSPdx / RSPdx-R2** (antenna A/B/C, HDR mode, bias-T, notches; RSPdx API-run, RSPdx-R2 hardware validation pending), and **RSP1 / RSP1A / RSP1B / RSP2** (model-specific API §5 LNA tables and front-end controls; physical hardware validation pending; [guide](docs/SDRplay.md)) · Airspy HF+ / HF+ Discovery (native macOS IOUSBHost USB, receive-only, HF and VHF up to 260 MHz, 48–768 kHz, HF AGC/LNA/step attenuator, Zero-IF DSP shift; live-validated on firmware R3.0.2-BB) and Airspy R2 / Mini (native macOS IOUSBHost USB, receive-only, 24 MHz – 1.7 GHz, linearity/sensitivity/manual gain + confirmed bias-T; R2 orientation and native 10 MHz receive tested on hardware; Mini hardware and Airspy ADS-B reception checks pending; [guide](docs/Airspy.md)) · an rtl_tcp server on the network (receive-only: type `rtl_tcp://host:port` in Connect; 8-bit I/Q at 1.536 MS/s decimated to 48–1536 kHz, tuner gain, frequency correction, direct sampling and a confirmed bias tee; tested against a loopback server only, not yet against a real server or dongle; [guide](docs/RtlTcp.md)) · a KiwiSDR or Web-888 on the network (receive-only: type `kiwi://host:port` in Connect; one ~12 kHz I/Q channel resampled to 48 kHz, S-meter from the receiver, password kept in the Keychain; handled as a shared public receiver: tuning commands are rate-limited, scanners, scheduled recording and Receive Watch stay off, and a session nobody is using ends after 60 minutes by default; tested against a loopback server, and connected once to one public receiver by its contributor; [guide](docs/KiwiSDR.md)) · a sound-card I/Q receiver (receive-only: a SoftRock-class kit, a QMX or KX3 I/Q output, a FUNcube Dongle or any radio that delivers I and Q as stereo audio; choose the audio input in Connect, 48, 96 or 192 kHz as the input offers, centre frequency typed by hand because HermitSDR does not tune the radio in this version, I/Q swap, DC removal, automatic or manual gain and phase balance; tested on synthetic samples only, not yet on a sound-card radio; [guide](docs/SoundCardIQ.md)) · FlexRadio over SmartSDR LAN (FLEX-8400 receive and transmit, bench-validated; FLEX-6300, 6400/M, 6500, 6600/M, 6700, 8400M and 8600/M receive the same way and transmit on the assumed 8400 contract) |
| RX / TX | Receive + transmit live-validated on both openHPSDR protocols (dummy load; on-air QSOs user-gated) · the NetSDR, SDRplay RSP family, Airspy receivers and the rtl_tcp and KiwiSDR network receivers are receive-only, and so is a sound-card I/Q receiver · FLEX-8400 on SmartSDR 4.3.16.42034 has a DAX TX path for USB, LSB, AM, FM, NFM and digital modes with dummy-load bench validation · radio-keyed CW and live forward/reflected power, SWR and PA-temperature meters on every Flex (from the SmartSDR API, not yet bench-validated) · the other supported FLEX-6000/8000 models on SmartSDR 3+ get the same transmit path on the assumption that they follow the 8400 contract (labelled TX ASSUMED; not hardware-validated) |
| TH-D75 USB receiver | Kenwood TH-D75 receive-only USB serial + mono IF audio; 0.1–524 MHz tuning, 12 kHz IF with approximately 15 kHz RF bandwidth, host AM/SSB/CW/FM demodulation, 20 Hz fine tuning, waterfall and recordings; session backlight; optional TH-D75 NMEA GPS input to RDF journals/maps/CSV, with unknown accuracy and gain flagged; [guide](docs/KenwoodD75.md) |
| TH-D75 packet / APRS (development) | Separate native USB KISS session using the radio-selected 1200/9600 bps TNC; operator-confirmed one-packet ARM/Send through TXCoordinator, AX.25 UI/APRS status text, bounded readable receive log and JSON/CSV export. No automatic retries or external-client TX; firmware queue and delivery unconfirmed. RF hardware validation pending. |
| Uniden SDS100 (development) | Independent USB receive-control/status instrument and additional RDF feed alongside the primary receiver: tune/hold, speaker volume/squelch, frequency/channel/digital metadata and unqualified scanner RSSI. Audio stays on the scanner; no host USB IQ/audio or software DMR/P25 decoder is implied. |
| TDoA location (offline) | Where an HF transmitter may be, from recordings of it made at the same time by two to six receivers at known places (#750, `Radio ▸ External Radios & Field ▸ TDoA Location`, [docs](docs/TDoA.md)): KiwiSDR I/Q WAV files with per-packet GPS stamps (`kiwi` chunks), or any WAV I/Q or SigMF recording with a known start time and a stated clock uncertainty · receiver positions typed as latitude/longitude or grid locator, or read from SigMF `core:geolocation` · sample times from a least-squares line through the stamps, which also measures each receiver's real sample rate; dropped packets split the timeline; stamps that are stale, unsteady or disagree with the file's rate are refused with the reason · windowed-sinc resampling of every recording onto one time grid (up to 2^20 samples, 2 to 60 s) · generalised cross-correlation of every pair in about one-second Hann segments, plain or phase-only (PHAT) weighting inside a chosen band, four lag points per sample, squared magnitudes summed so a small tuning difference does not cancel; delay, peak height over the floor, next-peak share and peak width per pair; weak, ambiguous and edge-of-range peaks refused · likelihood over a latitude/longitude grid refined in up to six stages, for ground distance at c or reflection at a fixed height in the fewest hops, with a stated allowance for what the model leaves out · each pair's equal-delay curve, 50 % and 90 % areas and, only when three or more receivers not in a line agree, a best-estimate pin; two receivers give a band; delays that do not close round a triangle, an area that runs off the search area, separate areas and a long area are shown without a pin · GeoJSON, KML and CSV export with inputs and assumptions · background job with progress and cancel · the operator supplies the recordings, nothing is fetched · tested on generated recordings only; the meaning of the stamp's "last GPS solution" byte is assumed |
| RDF signal surveys (development) | On-demand Sample here, optional continuous GPS recording, or an automatic signal hunt that saves an averaged point with dB and S number while the channel is above the noise, with a direction hint and the roads already driven; Apple Maps or MassGIS backgrounds; manual, iPhone, TH-D75 or Bluetooth/serial NMEA GPS positions (Dual XGPS150A); reusable manual speaker tags, signal references, future analysis provenance, per-receiver snapshot batches and independent native/offline strength overlays. Explicit antenna positions or co-location; signal/tag/setup/receiver filters, recoverable local journal, CSV/GeoJSON export. Optional transmitter estimate: a path-loss model of the strength points shades the 50 % and 90 % areas and, when the geometry allows, marks a best estimate (a model estimate, never a fix; GeoJSON export). Bearings entered by hand (true, or magnetic with an operator-entered declination; ±2° to ±20° width) or imported from a KrakenSDR log in the documented Kraken App layout (fixture-tested only, no KrakenSDR was available) are drawn as lines with wedges, and a weighted least-squares crossing on the sphere gives a bearing fix with a 95 % ellipse, refused with the reason when the lines are too few, from one spot, nearly parallel, diverging or too loose; saved in the journal and in GPX/KML. Bearings can be added while the session records, after it has stopped or in an opened file (appended; nothing already in the file is changed), and a bearings-only session measures nothing by itself. Without the pointer: Sample Here, Save the Typed Bearing, Undo Last Bearing, Start or Stop Session, Start a Bearings Session, Say Fix and digit keys are Stream Deck, MIDI and tuning-device or keypad actions, command palette rows (`bearing 275`) and Ask The Crab commands, each spoken on the Mac's output; no keyboard shortcut. A KrakenSDR import first draws its first five bearings under both readings of the logged angle and saves nothing until confirmed. Lines, wedges, the ellipse, the estimate's areas and the GPX, KML and estimate GeoJSON exports are cut at the 180° meridian (RFC 7946 §3.1.9) and closed through a pole they surround. With both a bearing fix and a strength estimate, a line says how far apart they are; they are never combined. HermitSDR does not measure bearings itself (phase bearings from a coherent receiver pair are not built). Unknown IF gain, scanner RSSI scale and GPS accuracy stay qualified; no automatic speaker identity. |
| Sample rates | 48–384 kHz (P1) · up to 1536 kHz (P2) · 48–768 kHz on the NetSDR (the radio streams 50–800 kHz, resampled 24/25 to the chain rate) · 48–1536 kHz across SDRplay RSP receivers (Single-Tuner decimations of 3.072 MHz; RSPduo Dual-Tuner decimates 2.0 MHz at 6 MHz LIF 1.62 MHz and resamples 96/125) · 48–768 kHz on Airspy HF+ / Discovery, up to 10 MHz native on Airspy R2 and up to 3.072 MHz on Airspy Mini · 48–1536 kHz from an rtl_tcp server · 48 kHz from a KiwiSDR (its ~12 kHz channel ×4) · 48, 96 or 192 kHz from a sound-card I/Q receiver, as its audio input offers · 48, 96 and 192 kHz on FlexRadio |
| Demod modes | USB, LSB, CW, AM, SAM, FM, NFM, WFM, DSB, DATA-U, DATA-L (USB / LSB for sound-card digital modes: 3 kHz filter from 100 Hz by default, own filter memory, selected by CAT PKTUSB / PKTLSB, TCI DIGU / DIGL and Kenwood MD 9 / 6) · separate wide/narrow FM deviation · CTCSS encode/decode · CTCSS tone squelch (TSQL: FM / NFM audio opens only on the selected tone, ~¼ s to open, 250 ms hang) · DCS code readout and DCS squelch on FM / NFM receive (104 standard codes, normal / inverted, closes on the turn-off code; receive only, checked on generated signals, not yet heard off the air) · FM sub-audio filter (the repeater's CTCSS tone leaves the speaker audio; on by default) · AM, SAM and DSB filters to 20 kHz, with 10 kHz audio at the speakers above 11 kHz of width · main SAM Both / Upper / Lower RF sidebands (single-sideband mono; SUB stays Both) · SAM stereo sidebands (lower sideband in the left ear, upper in the right, with swap and a 0–100 % width; this Mac's speakers only, channels to 11 kHz; recordings, streams and decoders keep the Both mix) |
| FT8 / FT4 | Receive: waterfall spots, decode panel, stations-heard ADIF (FT4 exported as MFSK/FT4), PSKReporter uploads, 15 s / 7.5 s UTC slots, automatic station clock-drift estimation with bounded slot correction, time-machine replay. Transmit: native slot-clocked modulator + auto-sequencer behind ARM/TXCoordinator (native FT8 dummy-load validated; on-air validation pending), or WSJT-X via CAT PTT + audio routing · **native JS8 (normal) encoder** — clean-room port of JS8Call's varicode/CRC-12/LDPC(174,87) path, frame programs one slot at a time, decoded by JS8Call 3.0.3 |
| SSTV | Martin M1, Martin M2, Martin M3, Martin M4, Scottie S1, Scottie S2, Scottie S3, Scottie S4, Scottie DX, Robot 36, Robot 72, PD50, PD90, PD120, PD160, PD180, PD240, PD290, Robot 8 B/W, Robot 12 B/W, Robot 24 B/W, Wraase SC2-60, Wraase SC2-120, Wraase SC2-180, Pasokon P3, Pasokon P5, Pasokon P7, MP73, MP115, MP140, MP175, MR73, MR90, MR115, MR140, MR175, ML180, ML240, ML280, ML320, FAX480 — auto VIS + manual mode/start, slant/phase correction, PNG export |
| WEFAX | IOC 576 · 120 LPM, IOC 576 · 90 LPM, IOC 576 · 60 LPM, IOC 288 · 120 LPM — polarity, slant/phase, crop/rotate, PNG with metadata |
| Meteor-M LRPT (137 MHz) | Receive-only **Meteor-M N2-3 / N2-4 LRPT** weather pictures (`Images & Fax ▸ Meteor-M LRPT (137 MHz)`, `#567`, [docs](docs/LRPT.md)) on radios at ≥ 192 kS/s whose span contains the carrier: 72 ksym/s OQPSK/QPSK demodulator, CCSDS rate-1/2 K=7 Viterbi, frame sync with phase/swap ambiguity resolution, derandomizer and 4-way interleaved RS(255,223) from the CCSDS blue books, MSU-MR JPEG-MCU image decoder (ISO/IEC 10918-1 tables; packet layout from community documentation), single-channel or colour composite pictures saved to Received Images, and Decode a Recording (OQPSK or QPSK) · optional, experimental ORBCOMM sync-beacon monitor at 137.2–137.8 MHz, off by default, frame layout not confirmed off the air · tested on generated signals and one recorded pass decoded offline; the live decoder has not yet produced a picture on a radio · receive only |
| Radiofax schedules | Worldwide marine radiofax schedule (bundled JSON transcribed from the public-domain NWS rfax.pdf, operator override file honoured) · Radiofax Schedules window (Decode menu): now / upcoming by station and region, search by station, place, chart or kHz, outlets open at the start with the recommended one, RPM/IOC, distance from the station grid, double-click to tune in USB at assigned − 1.9 kHz · timed capture: ticked charts tune, start the WEFAX decoder on the published minute and stop at the chart's end, exactly once per occurrence, skipped while the transmitter is keyed, RF-hot or owned · the crab's named-station fax tune knows every listed station |
| QRSS Grabber | Sub-hertz waterfall of the demodulated audio for QRSS / DFCW / FSKCW (Decode menu): 0.73–0.046 Hz bins (12 kHz-equivalent FFT 2^14–2^18 after power-of-two decimation), Hann / Blackman-Harris / flat-top windows, ×1–×8 overlap speed-up, 100–500 Hz span around a chosen audio centre, 2–30 min per screen, left / right / down scroll, dB range, UTC minute ticks and a Hz / MHz / UTC cursor readout · band presets from the public QRSS frequency table (160 m to 10 m, USB dial 1.5 kHz below the window) · stamped PNG snapshots (call, grid, UTC, dial, window, bin width; PNG Description metadata) · optional timed capture every 2–30 min on the UTC grid with a bounded file count, off by default · own bounded worker queue, receive only |
| RTTY | 45.45/50/75/100 Bd · 170/200/425/850 Hz shifts · normal/reverse polarity · bounded AFC · one-click parameter auto-detect (tone pair, shift, baud, polarity, confidence) |
| Contestia | 4–64 tones · 125–2000 Hz · Walsh-FEC block sync with S/N gating · normal/reverse · receive only |
| NAVTEX / SITOR | 518 / 490 / 4209.5 kHz presets (USB, tone pair at the configured audio centre) · 100 Bd 170 Hz FSK with bit sync and bounded AFC · CCIR 476 4-of-7 · SITOR-B FEC (DX/RX time diversity, phasing, error marking) · SITOR-A ARQ listener (both sides of a simplex exchange, repeat suppression) · ZCZC … NNNN messages with station, subject and serial, the 4 % error criterion and 72 h duplicate suppression · now / next NAVAREA schedule · US Coast Guard HF SITOR teletype (Boston NMF, Point Reyes NMC, Honolulu NMO, Guam NRV) from the National Weather Service table, USB dial at the tone-centre offset, plain bulletins as well as ZCZC messages · plain-text export · receive only |
| NAVDAT | ITU-R M.2058-2 / M.2010 shore-to-ship broadcast (`Decode ▸ Aviation & Maritime ▸ NAVDAT`): 500 kHz and HF channels 4226, 6337.5, 8443, 12663.5, 16909.5 and 22450.5 kHz, dial on the channel centre · Listen searches the 12 kHz signal around the dial for a mode A, B or C head frame at 1, 3, 5 or 10 kHz and reports the mode, bandwidth, sync and frequency offset · the LDPC code is applied to locked head frames at 4-, 16- or 64-QAM (modulation and code rate found by trial, not from the MIS), packets are joined across head frames that follow one another, and text is shown only when every packet check passes · the standard frames between head frames, the MIS/TIS and mode C at 3, 5 and 10 kHz are not read (not defined in the recommendation) · general-broadcast message files (text, and PNG or JPEG pictures and charts stored uncompressed in a zip) · addressed messages are not shown · measured on a generated frame, not heard off the air · receive only |
| HFDL | ICAO AMCP/5-WP/72 High Frequency Data Link receive decoder (`Decode ▸ Aviation & Maritime ▸ HFDL (Aircraft)`, [docs](docs/HFDL.md)): all eight waveforms (300 / 600 / 1200 / 1800 bps BPSK/QPSK/8-PSK across 1.8 s and 4.2 s interleavers), differential A/M1 preamble acquisition, T/2 adaptive LMS equalizer with known probe tracking, symbol descrambler, soft K=7 Viterbi FEC, ITU-T X.25 FCS-16, SPDUs (active-frequency masks & UTC TDMA frame), UL/DL MPDUs, BDU segment reassembly, live System Table (`FF D0`), aircraft positions/performance (`FF D1`/`D2`/`D5`), and enveloped ACARS (`FF FF`) · multi-channel IQ passband skimmer (`HFDLSkimmerCore` / `HFDLSkimmerEngine`) monitoring every nominal ground-station dial inside the span at once · Stations Heard map layers for active ground stations and 2-hour aircraft tracks · Decode a Recording (`.hfdl` audio/IQ and `.hfdlSkim` whole-span IQ) · verified against 14 real off-air SigIDWiki bursts (300/600/1200 bps) and published ICAO hex dumps; receive only |
| AIS | Marine AIS ship tracking (#475, `Decode ▸ Aviation & Maritime ▸ AIS Vessels`, [docs](docs/AIS.md)) on a radio that tunes 162 MHz: AIS 1 (161.975 MHz) and AIS 2 (162.025 MHz) decoded at once from the sampled span at any rate from 38.4 kHz (one channel when the span holds only one) · 9600 Bd GMSK, NRZI, HDLC flags and bit de-stuffing, CCITT frame check, carrier offsets to about ±2.5 kHz · messages 1–3, 18, 19 and 27 (position), 5 and 24 (static and voyage), 4 (base station), 21 (aid to navigation), 9 (SAR aircraft) and 14 (safety text) parsed with their "not available" values, every other type logged and counted · sortable tables of vessels, base stations, aids to navigation and SAR aircraft with flag, distance and bearing, search and CSV export · positions and short tracks on the Stations Heard map with stale ageing · optional `!AIVDM` output over UDP or TCP to this Mac (LAN only when allowed) · Decode a Recording · MQTT `decode/ais` · measured on generated signals only: 91 % of messages at 13 dB Eb/N0 · receive only, no upload |
| ADS-B (1090 MHz) | ICAO Annex 10 Vol IV / DO-260B 1090 MHz Extended Squitter receive decoder (`Decode ▸ Aviation & Maritime ▸ ADS-B (1090 MHz)`, [docs](docs/ADSB.md)): raw >= 2.0 MS/s IQ tap from `rtl_tcp` (2.0 MS/s), SDRplay single-tuner (3.072 MS/s), and Airspy R2 (2.5 / 10.0 MS/s) / Airspy Mini (3.0 / 6.0 MS/s) while keeping the normal host rate on the panadapter and audio chain · DF11 & DF17/DF18 (callsign/category, baro/GNSS altitude, global CPR and aircraft-local CPR, velocity/track/vertical rate), DF4/5/20/21 gated to recent DF11/17 ICAOs, + CRC-24 and 1-bit syndrome correction · ADS-B layer and flight trails on Stations Heard · Decode a Recording (`.adsb` over >= 2.0 MS/s IQ) · CSV and JSON export · optional network output of every frame that passed its check (#733), Beast binary, AVR text or SBS-1 / BaseStation text lines (`MSG,1`–`6` and `8` with callsign, altitude, speed, track, resolved position, squawk and flags; port 30003), as a TCP server for map programs such as tar1090 / readsb and Virtual Radar Server on this Mac (port 30005; LAN only when allowed, private addresses only; off by default; timestamp and signal level uncalibrated, not for multilateration) · optional Beast client mode: connects out to one program that listens for Beast input (readsb `--net-bi-port`, usually 30004) at a typed IP address on this Mac or a private network, never a host name or a public address, reconnecting by itself; off by default; no feed to any outside service · both tested over loopback against byte-exact fixtures, not yet with a map program · pre-review build live-verified on RTL-SDR (`rtl_tcp://127.0.0.1:1234`, Realtek RTL2838UHIDIR / R820T) at 1.536 MS/s RX and 2.0 MS/s 1090 MHz decodes; post-review changes, SDRplay 3.072 MS/s, Airspy R2 / Mini raw IQ tap, and offline `.hiq` ADS-B tested on synthetic fixtures only; receive only |
| VDL Mode 2 | ICAO Annex 10 / ETSI EN 301 841-1 D8PSK receive on the tuned VHF carrier or skimmed across 136.650, 136.800, 136.850 and 136.975 MHz inside the sampled span (`Decode ▸ Aviation & Maritime ▸ VDL Mode 2`, [docs](docs/VDL2.md)): per-burst carrier and timing recovery, (25,20) header code, RS(255,249) with the octet interleaver, scrambler, AVLC frame check · frame log with sender and receiver addresses, level and the contents in words: ACARS over AVLC (also sent to ACARS (Aircraft) with structured detail extraction, multi-block messages joined), XID parameters (`0x84` aircraft position + `0x83` destination + `GSIF`/`0xC8` ground station plotted on Stations Heard, implausible sentinel altitudes flagged unavailable), ISO 8208 / ATN packet headers · heard live on an Airspy R2 (136.975 MHz, Boston, 30 November 2026) · ATN decoding built from the specifications, not heard off the air · receive only |
| Paging | POCSAG 512 / 1200 / 2400 and FLEX 1600 / 3200 / 6400 (2- and 4-level, every phase) on the channel at the centre of the span (`Decode ▸ Text & Messaging ▸ Paging`, [docs](docs/POCSAG.md)): address or capcode with text, numeric, binary and tone pages · long FLEX messages joined across frames, group calls followed · POCSAG and FLEX decoded from off-air recordings on 152, 157 and 929–930 MHz · needs a radio above 148 MHz · receive only |
| DAB / DAB+ radio | European-style digital radio ensemble reader and audio data check (#737, `Decode ▸ VHF, Space & Utility ▸ DAB / DAB+ Radio`, [docs](docs/DAB.md)), receive only: needs at least `2.048 MS/s` of raw IQ on a VHF Band III block (`174–240 MHz`, blocks 5A to 13F), which RTL-SDR, Airspy R2 / Mini and SDRplay receivers supply; the window says why when a receiver cannot · turning Decode DAB on or off may restart the receiver at a new rate, so audio pauses briefly · transmission mode I: null-symbol frame timing, guard-interval and phase-reference frequency correction (±40 kHz), 1,536-carrier differential QPSK, frequency de-interleaving, punctured rate-1/4 Viterbi, energy dispersal and checksum of the Fast Information Channel · shows the ensemble's name, identifier and country and each service with its sub-channel, bit rate, protection level and DAB or DAB+ type · share of blocks passing their checksum, frequency offset, a signal-to-noise estimate · **Audio data check** for a chosen service: its sub-channel from the Main Service Channel, time de-interleaving over sixteen frames, equal error protection sets A and B and the 64 unequal protection profiles, then for DAB+ the 120 ms audio super frame found by its Fire code, Reed–Solomon (120, 110) correction and the checksum of every access unit · shows AAC-LC / HE-AAC / HE-AAC v2, sampling rate, mono or stereo, share of access units passing, good access units per second, bytes corrected and rows not repaired; for classic DAB the share of frames starting with an MPEG Layer II header · about 0.4 ms of processor time per 96 ms frame for the ensemble alone and 0.9 to 3.3 ms with a 64 to 192 kbit/s service · **no sound**: DAB+ audio is AAC with 960-sample frames, which the macOS audio decoder refuses (checked on macOS 27.2.1), and no third-party decoder is included; classic DAB playback is not built · the dynamic label, slideshow, date and time, packet-data routing, announcements and service linking are not read · built from ETSI EN 300 401, TS 102 563, TS 103 466, TS 101 756 and TS 103 461 with no receiver source read · tested on generated signals only: no off-air signal or recording has been decoded, and DAB is not broadcast in North America |
| P25 (identification) | Project 25 Phase 1 (C4FM, 4800 symbols/s) on the dial frequency, read from the sampled span (#734, `Decode ▸ VHF, Space & Utility ▸ P25 Monitor`, [docs](docs/P25.md)): frame sync, network access code and data unit type with the (63,16,23) BCH code · on a control channel, trunking blocks (rate 1/2 trellis code, CRC): WACN, system, RFSS, site, neighbouring sites, channel plans, and group voice grants listed as talkgroup, frequency and unit with an encrypted / clear flag from the grant · operator-imported talkgroup names (CSV) · no voice (IMBE is not included), no decryption, no following of calls · tested on generated signals and a published test-set capture, not off the air · receive only |
| Satellite frames | Satellite telemetry framings and a frame log (#738, `Decode ▸ VHF, Space & Utility ▸ Satellite Frames`, [docs](docs/SatelliteTelemetry.md)): listens at the dial, from the sampled span, for one framing · AX.25 over 1200 Bd Bell 202 AFSK on FM or 9600 Bd G3RUH FSK, with FX.25 and IL2P, through the existing packet modems · CCSDS frames over 9600 Bd FSK from CCSDS 131.0-B-5: sync marker 1ACFFC1D (two wrong bits allowed), Reed–Solomon (255,223) at interleaving depth 1, 2, 3, 4, 5 or 8, shortened codeblocks, randomized or not (a setting: the check cannot tell), dual or conventional basis found for each block, with or without the rate-1/2 constraint-length-7 convolutional code · each frame logged with UTC time, the satellite of the pass the Pass Planner is tracking or capturing (blank when none), framing, length, check and corrected bytes, AX.25 callsigns, the tracker's Doppler shift, hex and text · frames from AO-73 Telemetry join the log · filter, copy, CSV and KISS-file export to the exports folder; the newest 5,000 frames are kept in memory · the dial is never moved by this window (the planner's Track follows Doppler) · not decoded: the GOMspace AX100 framings (no readable public description), other speeds, BPSK, the FUNcube format on other satellites; no satellite's telemetry values are worked out, and nothing is forwarded to SatNOGS DB or any network · tested on generated signals only, never on a satellite or a recording of one · receive only |
| Radiosondes | Weather-balloon sondes in whatever part of 400–406 MHz the span covers (`Decode ▸ VHF, Space & Utility ▸ Radiosondes`, [docs](docs/Radiosonde.md)): carriers found in the span, up to six read at once · Vaisala RS41 (4800 bit/s GFSK, every block checked by its CRC) and Graw DFM-06 / 09 / 17 (Manchester, Hamming code, fixes must agree) · serial, position, altitude, climb rate, drift, sonde clock · table with CSV export and a track on Stations Heard · temperature and humidity not decoded, LMS6 not supported · a DFM-17 decoded off the air and checked against SondeHub; RS41 on generated signals and a public recording only · needs a radio that tunes 400–406 MHz · receive only |
| Nav beacons | VOR and ILS localizer signal measurements on the dial frequency (#592, `Decode ▸ VHF, Space & Utility ▸ Nav Beacon Monitor`, [docs](docs/NavBeacons.md)), taken from the sampled span (48 kHz or more, the dial and ±20 kHz inside it) before any audio filter, AGC or squelch · VOR 108.00–117.95 MHz: magnetic radial from the station as the phase between the 30 Hz amplitude modulation and the 30 Hz frequency modulation of the 9960 Hz sub-carrier (the standard receiver convention, read the same way for conventional and Doppler stations), depths, sub-carrier frequency and swing, 30 Hz signal-to-noise as the quality figure · localizer 108.10–111.95 MHz: 90 Hz and 150 Hz depths, their difference (DDM) and the stronger side · 1020 Hz Morse ident · no figure under the quality gate · the same measurement over a `.hiq` recording · tested on generated signals only, never against a real beacon · RF measurements for listening and study, not for navigation · receive only |
| AO-73 telemetry | FUNcube-1 (AO-73) telemetry beacon decoder (#595, `Decode ▸ VHF, Space & Utility ▸ AO-73 Telemetry`, [docs](docs/FUNcubeTelemetry.md)) · 145.935 MHz, 1200 bps differential BPSK with the AO-40 error correction (convolutional code, interleaver, two Reed–Solomon codewords) · decodes from the sampled span while the beacon is inside it, through a transverter too, and says why when it is not · lock, accepted and rejected frame counts, satellite id and frame type, 58 real-time readings with a unit only where a project document prints one · Tune to AO-73 · Doppler correction set by hand, not tracked · `Decode a Recording` searches the Doppler range by itself · built from the published FUNcube documents, Karn's AO-40 telemetry paper and CCSDS 101.0-B-5 · checked against recordings of two passes from two SatNOGS stations (134 of the stations' 135 frames decoded identically), not yet on a live pass · receive only |
| UAT (978 MHz) | ICAO Annex 10 Vol III §12.4 / DO-282B 978 MHz Universal Access Transceiver receive decoder (#564, `Decode ▸ Aviation & Maritime ▸ UAT (978 MHz)`, [docs](docs/UAT.md)): raw >= 2.0 MS/s IQ tap shared with 1090 MHz ADS-B on `rtl_tcp`, SDRplay single-tuner, and Airspy R2 / Mini · 1.0417 Mbps CPFSK with Blackman channel filtering, 0.25-sample timing recovery, per-packet CFO removal, erasure-assisted `RS(30,18)` / `RS(48,34)` / 6×92 `RS(92,72)` FEC (`GF(256)` `0x187`) · own-ship ADS-B, TIS-B, and ADS-R kept distinct (State Vector + Base-40 Mode Status) · Ground Uplink Information Frames & FIS-B APDUs with 6-bit DLAC text (METAR, SPECI, TAF, PIREP, WINDS, NOTAM) and NEXRAD/AIRMET/SIGMET/TFR summaries · Stations Heard overlay, Decode a Recording (`.uat`), CSV/JSON export · synthetic multi-rate (`2.0`/`2.5`/`3.072`/`10.0 MS/s`) tests pass and live Airspy R2 streaming ran zero-drop at `2.5` / `10.0 MS/s`; live off-air 978 MHz burst decoding still needs an outdoor L-band signal; receive only |
| ISM sensors | Receive-only OOK and 2-FSK burst detector (`Decode ▸ VHF, Space & Utility ▸ ISM Sensors`, [docs](docs/ISM.md)) on radios reaching 315+ MHz across any >= 48 kHz IQ span: one channel on narrow spans, the whole span watched on wide ones, LoRa bursts recognised and counted with their parameters only, echoes of a strong signal in neighbouring channels dropped and counted · decoders: AcuRite 592TXR, AcuRite 5-in-1 / Iris, Oregon Scientific v2.1 and v3.0, La Crosse TX141TH-Bv2, Fine Offset / Ecowitt WH31 / WH1080 / WH65 / WH51 / WH40, 40-bit OOK-PPM weather, Nexus and Prologue 36-bit weather, Davis Vantage Pro2 / Vue, Itron ERT SCM / SCM+ / IDM (IDM per US patent 7,830,874 Table 2), Efergy e2, CRC-8 TPMS frames and Schrader, Toyota / Pacific and Ford / Continental tyre sensors · Sensors + **Signal Analysis** (grouping, repeat interval and changing bytes of unknown bursts) + Burst Log + CSV export · utility-meter, tyre-sensor and energy-monitor payloads are shown in the Burst Log and Signal Analysis unless **Show full sensor data** is unticked (on by default) · Scan Hop is in the source but not offered in this build · Decode a Recording · latest reading per sensor only: no vehicle history, no map plotting, no MQTT forwarding, no decryption, no transmit · tested on generated signals and the contributor's off-air recordings; the additions in this build have not been tried on a radio here |
| LoRa | Receive-only LoRa decoder (`Decode ▸ VHF, Space & Utility ▸ LoRa`, [docs](docs/LoRa.md)) across any `>= 250 kS/s` IQ stream (`SF7–SF12`, `62.5 / 125 / 250 / 500 kHz`, `CR 4/5–4/8`, low-data-rate optimization, explicit header checksum & payload `CRC-16`, symbol timing, airtime, sync word, preamble count): unencrypted headers and cleartext adverts of **Meshtastic**, **LoRaWAN**, **MeshCore** and **Reticulum / RNode**, never decrypting · 3-tab window (**Devices**, **Networks** per-stack totals, **Packets** log + Inspector) + CSV export · node IDs, device addresses, advertised names and positions, and payload hex are shown and exported unless **Show node IDs and positions** is unticked (on by default); unticked, transmitters are grouped by radio signature · quick presets · Decode a Recording · Scan Hop is in the source but not offered in this build · tested on generated signals and the contributor's off-air recordings; not tried on a radio here; receive only |
| ATSC 1.0 TV (8-VSB) | North American over-the-air digital TV station inspector (#601, `Decode ▸ VHF, Space & Utility ▸ ATSC 1.0 TV (8-VSB)`, [docs](docs/ATSC.md)), receive only: needs at least `6 MS/s` of raw IQ, which an Airspy R2 supplies at `10 MS/s` (Airspy Mini at `6 MS/s` untested; SDRplay and RTL-SDR receivers cannot supply it, and the window says so) · turning Decode ATSC on or off restarts the receiver at the new rate, so audio pauses briefly · 8-VSB demodulator (matched RRC resampler, pilot FPLL, Gardner timing, NLMS DFE equalizer), 12-way Viterbi trellis, Forney deinterleaver, RS(207,187), and CRC-checked PAT/PMT/MGT/TVCT/CVCT/STT parsing · Channels (virtual channels with their streams), Streams (PAT/PMT and per-PID packet counts) and Diagnostics tabs, RF Ch 2–36 tuning, CSV/JSON export · **Record .ts** writes the transport stream to a file (about 145 MB a minute) · **Watch** / **Stream UDP** send it to `udp://127.0.0.1:1234` on this Mac only and open VLC if installed; HermitSDR does not decode picture or sound · tested on generated 10 MS/s 8-VSB signals; the contributor decoded two Boston stations off the air with an Airspy R2 (Ch 19 `503 MHz`, Ch 20 `509 MHz`: virtual channels `27.1–27.4`, `4.1–4.5`) and played them in VLC; not tried on a radio here |
| Time Signal | Standard time stations (#421, Decode menu): WWV / WWVH (100 Hz sub-carrier BCD code, 1000 / 1200 Hz seconds tick tells the two apart), CHU (Bell 103 300 Bd bursts), DCF77, WWVB (amplitude code), MSF and JJY · UTC date and time, DUT1, leap-second and daylight-time flags · every second read with margin, markers / fixed bits / ranges / calendar / parity / weekday checked · WWV / WWVH, WWVB, JJY, DCF77 and MSF combine the last fifteen minutes second by second, allowing for the minute, hour, day and year counting up, so an unreadable second does not sink a minute that its neighbours read cleanly · confirmed only when the minute before gave the time one minute earlier; noise gives no decode and an unconfirmed time is used for nothing · frequency presets with a "best now" hint from the MUF reading · Mac clock compared with the decoded second after removing the receive-chain delay and, with a grid, the path delay ("Mac clock is +0.12 s (±0.03)"); the clock is never set and the offset is shown only · Decode a Recording · read back by the crab's `time_signal` tool · tested on generated signals only: no off-air decode yet, CHU untestable off the air here · BPC and RBU not included · receive only |
| Digital Modes | PSK31/63/125 · QPSK31/63/125 (upper/lower phase sense, receive only) · **PSK signal browser**: every PSK31 / PSK63 / PSK125 and QPSK31 / QPSK63 / QPSK125 signal in the receive passband decoded at once, or with **Wide span** across the sampled span (at most six 2.4 kHz regions at a time; sample rates that are a multiple of 12 kHz) (up to 24 in the passband, one line each with frequency, S/N, quality, IMD, age and callsign; click a line to put the decoder on it; callsign labels on the waterfall; identified stations feed the heard map, Needed DX, live captions and the opt-in PSK Reporter upload; read back by the crab's `psk_browser` tool and three read-only Control API state keys; Decode a Recording runs it over a file; [docs](docs/PSKBrowser.md)) · Olivia · MFSK16/32/64/128 (+ MFSK8/4) with fldigi picture reception — Shortwave Radiogram images paint in the window, auto-save as PNG and re-render with slant/shift · THOR · DominoEX · FSQ at any of its four speeds with no speed setting (33-tone IFK+, within about ±70 Hz of the centre) with FSQCall sentences read out and the stations whose call-sign checksum verified listed with signal-to-noise, and IFKP at its three speeds; queries, relays and soundings are shown, never answered, and FSQ / IFKP pictures are not received ([docs](docs/FSQ.md)) · Hellschreiber · packet/APRS at 300 Bd (HF, 1600/1800 Hz), 1200 Bd Bell 202 (1200/2200 Hz — 6 m APRS inside the radio's range, 2 m through a transverter profile), FX.25 error-corrected frames decoded as well (correlation tags 0x01 to 0x0B, Reed–Solomon with 16, 32 or 64 check bytes) and IL2P packets (the NinoTNC format: both header types, normal or inverted tones, 16 check bytes a block or the earlier drafts' 2 to 8); both checked against audio generated by Dire Wolf 1.8.1, neither heard off the air, and 9600 Bd G3RUH scrambled FSK (#589: read from the IQ at the dial, not the receive audio; checked against another program's generated audio only, never off the air) with the APRS fields parsed per the Protocol Reference 1.0.1 (uncompressed, compressed and Mic-E positions, timestamps, PHG, symbols, weather, messages/acks, objects/items, status, raw telemetry), a summary column in the panel and APRS stations with symbol and age on the heard map, plus an opt-in read-only APRS-IS Internet feed (passcode −1, login line only, never uploads) whose stations are labelled apart from the ones heard off the air · GMDSS DSC (ITU-R M.493: 100 Bd FSK on the six HF distress channels, and 1200 Bd on VHF Channel 70 from the NFM detector with an MF/HF / VHF profile selector — the VHF profile is tested on generated signals only; DX/RX time diversity, every format specifier field-parsed with MMSI → country, per-radio searchable message database, coast-station summary, stations and reported positions on the heard map) · JS8 (normal speed; the JS8 Conversations window assembles directed / multi-frame messages, relays, @groups, MSG / MSG TO:, queries, ACK and HEARING into threads, an inbox with unread badge and a heard roster, kept across launches, read-only) · WSPR · JT65 · JT9 · Q65 — one hosted decoder at a time, receive only |
| Broadcast FM / RDS | Live **WFM** receive mode (#121) on any radio that tunes above 64 MHz (or through a receive transverter profile) at a 384 kHz or higher sample rate — today the SDRplay RSPdx: 200 kHz channel (100–300 kHz) on a 384 kHz IF, ±75 kHz discriminator, 19 kHz pilot PLL with 38 kHz L−R decode and stereo blend on a weak pilot, 75 / 50 µs de-emphasis (default by region), L+R mono at about 10 kHz to the speakers by default, with opt-in true stereo and a 48 kHz / 15 kHz output on this Mac's audio device (#397; recording, streams and the sub-receiver stay mono) · the sub-receiver follows the de-emphasis choice · live RDS / RBDS from the 57 kHz subcarrier: PS, PI (RBDS call sign), PTY by RDS or RBDS table, RadioText, TP/TA, music/speech and the station clock as chips beside the decoder row and in the DSP popover, cleared on every retune · sound-card decoders are not fed WFM audio and say so · [operator guide](docs/BroadcastFM.md) · Offline RDS / RBDS: read station name, RadioText, traffic flags and broadcast clock from a mono FM multiplex WAV or HermitSDR IQ recording, JSON output with synchronization and correction counts · [recording requirements](docs/RDSOffline.md) · **FM DX Catalog** (Radio menu): every RDS station heard logged by (channel, PI) — PS and its variants, call sign, PTY, RadioText history, TP/TA, first / last seen, times seen, last / best level, BLER, tag — most recent first, 5,000-entry JSON store, CSV export · **FM DX Scan**: the RSPdx parked on 1536 kHz spans with seven 200 kHz channels (thirteen on the 100 kHz raster) channelized and RDS-decoded in parallel per 1.5 s hop, the whole band in ~25 s, hops through the normal tuning path, speakers muted and the receiver restored on stop · locals by persistence (≥ 80 % of the last 20 passes) and by distance from a US ZIP (bundled public-domain Census ZCTA centroids) or grid against an operator-imported FM station CSV (FCC FM Query layouts read; nothing downloaded), hide-within-N-miles filter · new or returning (6 h) stations highlighted, toast + Meshtastic **FM DX** alert · [operator guide](docs/FMDXScanner.md) |
| VHF ACARS | Conventional airband ACARS: AM, 2400 bit/s MSK, odd parity on every character and the 16-bit block check ([docs](docs/ACARS.md)). One channel from the receiver's audio in `Decode ▸ Digital Modes ▸ ACARS (VHF)` (AM, 8 kHz filter), or **every listed channel inside the sampled span at once** from the IQ with the switch in `Decode ▸ Aviation & Maritime ▸ ACARS (Aircraft)`: editable channel list with regional presets (default 131.550, 130.025, 129.125, 131.725, 131.825 MHz), up to 16 channels, any sample rate from 24 kHz to 12.5 MHz through a two-stage channelizer whose filter grows with the decimation ratio, on a worker thread behind a bounded queue · mode, registration, flight, label with a plain name, block ID, message number, full text, and structured detail extraction from ARINC 618 / 620 / 622 and RTCA DO-258A (`POSRPT` `80`, `2P`, `83`, `QQ`, `34`/`46`, `15`, `H1` `#M1BPOS`/`#DFB`/`#DFBA321`/`#T8BR`/`#M1FPN`/`#M1PWI`, FANS-1/A `B6`/`A6`/`BA`/`AA`/`AFN` ADS-C & CPDLC, `B1`/`A4`, `A9` ATIS, `SA` media advisory, `SQ` ground squitter); multi-block messages reassembled and shown once, repeats dropped, missing blocks marked partial; failed-checksum and failed-parity frames counted, never shown · **ACARS (Aircraft)** window shared with HFDL and VDL2: one log of ACARS from all three links with structured row badges, detail inspector grid, enriched aircraft table (route, altitude, position), search, filters, per-channel counts, CSV/JSON export, and **Stations Heard** map overlay (aircraft pins, trails, and ground stations); newest 2,000 messages and 500 aircraft · Decode a Recording: one channel from AM IQ or audio, or all channels from IQ · MQTT `decode/acars` and `decode/hfdl_acars`, one message each; nothing is sent to any aggregator · the VHF mode and controls are shown only while the connected radio tunes 129–137 MHz · the multi-channel path is not verified on a real signal (synthetic tests only); receive only |
| Tone signalling | DTMF (ITU-T Q.23 pairs, Q.24 timing and twist limits: ≥ 40 ms accepted, ≤ 23 ms rejected, ≤ 10 ms interruption bridged, −8 … +4 dB twist) · ICAO SELCAL (Annex 10 Vol III Table 3-1, all 32 tones incl. SELCAL 32, two 1 s pulses with a 0.2 s gap → "AB-CD", crab / window watch alert) · EAS/SAME (47 CFR 11.31: 520.83 Bd AFSK 2083.3 / 1562.5 Hz, 0xAB preamble, ZCZC header voted over its three bursts, event / originator / state tables, NNNN end of message, 853 + 960 Hz and 1050 Hz attention signals) — Goertzel bank on the hosted-decoder thread, Decoder Activity sessions, waterfall marker per detection, bounded persisted log · receive only |
| Decoder Activity | Live decoder status plus local recent-history search by mode, frequency and stored text, decoder/outcome filters, result counts and Reset; live sessions remain unfiltered |
| Background decoder jobs | Up to two named FT8 or WSPR decoders on fixed frequencies inside the span the radio is already sampling (#599, `Decode ▸ Signal Analysis ▸ Background Decoder Jobs`, [docs](docs/BackgroundJobs.md)), each started and stopped by hand while the main receiver is used for something else · each job cuts its own 3 kHz slice out of the span (any span rate from 24 kHz to 20 MHz) and feeds the existing FT8 or WSPR decoder core · status per job: running, paused outside the span, samples interrupted, overloaded, waiting for the radio · a job never tunes the radio and is never started at launch; an interrupted slot is dropped whole and decoding resumes at the next slot · decodes carry the job name and frequency into Decoder Activity, Stations Heard, PSK Reporter and wsprnet · bounded one-second queue per job, drops are counted and never hold up reception · tested on generated signals only, not yet on a radio · receive only |
| Received images | Library of every SSTV / Weather Fax / MFSK picture the decoders save (#268): persisted metadata index (mode, submode, UTC, dial, receiver mode, radio, editable callsign, size), existing PNGs indexed on first launch, thumbnail grid with mode / date / text filters and sort, detail pane, Reveal in Finder, Delete to the Trash, Export selection · optional auto-export folder with a `{date}-{time}-{mode}-{freq}` filename template (UTC tokens, collision-safe suffixes), remembered per physical radio · receive only, no upload |
| NBEMS traffic | flmsg forms and flamp file transfers assembled from the text the Digital Modes, Contestia and RTTY decoders already print (#426, Decode ▸ Text & Messaging ▸ NBEMS Messages, [docs](docs/NBEMS.md)) · wrap envelopes (`[WRAP:beg]` … `[WRAP:chksum XXXX][WRAP:end]`) found in the running text, checksum verified, list with UTC, frequency, mode, form type and PASS / FAIL · rendered field view for ICS-213, ARRL Radiogram and plain-text forms, labelled raw fields for the other flmsg forms · flamp blocks collected per file identifier across repeat broadcasts and across modes, each block checked, block map and missing-block list, base-64 and LZMA-compressed content expanded · verified traffic saved to `~/Documents/HermitSDR NBEMS` under a sanitised name, failed or incomplete copies kept in a `Failed` subfolder and never shown as a form · export as the original data file or PDF · every size and count bounded, files only ever created (never overwritten, opened or run) · receive only · the flamp line format and its check value are confirmed against the published FLAMP manual's worked example; the range the flmsg wrap checksum covers is not documented, so six candidate ranges are accepted · tested with constructed messages and the manuals' examples only: nothing has been received off the air or exchanged with the real flmsg / flamp programs |
| Duwalami | Signed (not encrypted) amateur digital messaging (Decode ▸ Text & Messaging ▸ Duwalami, [docs](docs/Duwalami.md)): **MODEM73** (OFDM, ROBUST, MFSK at 1500 Hz audio via vendored MODEM73 v2.5.0 PHY headers, Unlicense / 0BSD; Mercury GPL-3.0 excluded) and **Olivia** (`Digital Modes`) · local Ed25519 signature verification via Apple `CryptoKit`, green / orange / red verification badges, multipart `{P:id.i.n}` reassembly, `{M:}` / `{K:}` / `{PK:}` handling, and Key Manager with isolated named keyrings (multiple ham or authorized non-ham station IDs per keyring, private keys in macOS Keychain only, Duwalami `keystore.json` and `CALL.key` import/export) · encrypted payloads (`<ENC1:…>`, frame encrypted flag) shown as unreadable, never decrypted · receive only · verified against `Duwalami-swift` fixtures and 26-mode clean-channel loopback; no live off-air exchange yet |
| Receive health | Explains why a decoder shows nothing (#311): disconnected / Local Network denied, no IQ, unsteady IQ stream, ADC overload, decoder paused, wrong mode or band, clock offset, muted, squelched, quiet-but-healthy or healthy — one sentence of evidence plus one suggested action, shown under the Digital Modes header, as a cue beside the FT8/FT4 toggles and in full with its evidence line in About › Copy System Information · pure, fixture-tested, never fixes anything automatically |
| Voice squelch | Syllabic squelch for USB / LSB / AM / SAM (#412): DSP popover Squelch = Off / Level / Voice with a threshold and a 0.2–5 s tail · opens on the dominant audio frequency swinging at speech rate, not on level, so band noise, static crashes and steady carriers stay muted · speech 6 dB over the noise opens in under 300 ms · decoders tap ahead of it and are never gated · off by default (`docs/VoiceSquelch.md`) |
| AM co-channel canceller | Removes one AM station from a shared channel so the other can be heard (#413): AM and SAM, main receiver, DSP popover, off at every launch · locks to the strongest carrier within 100 Hz of the dial, or to the carrier at an offset you set or click in the carrier list · rebuilds that station from its carrier phase and subtracts it ahead of the detector, then rebuilds the next strongest carrier's station at the input's level (level-matched On / Off) · lock lamp, depth meter in dB, cancelled-bandwidth choice, self-bypass with a stated reason when there is no carrier · works on live signals, the time machine and recording playback · generated two-station test (3 Hz apart, stronger +20 dB, carriers −60 … −100 dBFS): kept-station audio 47 dB better against the removed one; one station alone drops 53 dB · 0.34 % of one core · not yet heard on real stations |
| Automatic attenuation | **Auto** beside the RF gain slider (#429, off by default): while the ADC overload flag persists it adds front-end attenuation in 3 dB steps (6 dB after the third), holds, and after 30 s without overload steps back 3 dB every 10 s to the operator's RF gain, which stays the sensitivity ceiling and is never rewritten · a failed step back doubles the next quiet time (to 10 min), at most six steps back per minute · a manual gain change wins at once · learned value remembered per band · frozen while keyed · S-meter, squelch, overload mute and panadapter dBm follow each step · `AUTO ATT +N dB` chip beside the ADC OVF lamp and a Receive Health line · ANAN step attenuator (both ADCs in diversity), Hermes-Lite 2 LNA, NetSDR 10 dB steps · [operator guide](docs/AutoAttenuation.md) |
| Carrier Sleuth | Sub-hertz carrier waterfalls of a Band DVR segment or `.hiq` recording (#282): every 9 kHz (ITU R1/R3, LW + MW) or 10 kHz (R2) channel inside the recorded span, or a custom kHz list · ±50/±100/±150/±200 Hz per channel · one streamed pass channelises the file (1.46 Hz FFT bins, tapered bin selection, ~140–560 Hz per channel on disk), then Hann-windowed 2^14–2^24-point FFTs with ⅛×–8× speed-up give rows at 0.5 mHz–34 mHz resolution, max-pooled into 4096 columns (≤ 0.1 Hz) · hour / ten-minute / minute UTC markers from the recording clock, cursor Hz + UTC readout, Min/Max dB, detail view, per-channel notes, carrier-offset table (TSV), annotated PNG export and clipboard with the facts in the PNG Description · results cached under Application Support (512 MB, oldest-touched evicted, Clear Cache) keyed by file fingerprint + parameters · one private queue, bounded memory (≤ 256 MB of spectrogram rows, spill files for the decimated streams), cancel and progress; never touches the live chain |
| Carrier Doppler Log | Live log of a steady carrier's apparent frequency and level (#741; Decode › Signal Analysis › Carrier Doppler Log, [docs](docs/CarrierDopplerLog.md)): up to four carriers inside the sampled span — WWV / WWVH 2.5–25 MHz and CHU presets or any typed frequency — each mixed to a narrow channel (±2 to ±40 Hz, default ±5) off the I/Q the receiver already has and read once a second by a Hann-windowed phase-slope fit over 1–8 s (default 4) · offset in Hz, level in dBm, carrier over noise in 1 Hz and the expected 1σ on every line, stamped UTC · on generated signals: a ±1 Hz swing over ten minutes at 20 dB in 1 Hz followed within 10 mHz RMS, under 1.2 mHz at 40 dB, bias under 0.5 mHz · a second with no reading is empty cells, never a zero: too weak (13 dB to take up, 11 dB to follow), a fade with a phase reversal, out of span, transmitting, stopped · a 1 Hz gate so a neighbour is not jumped to, 30 s hold, track numbers mark a re-acquisition · optional second in-span carrier as a local reference, scaled by frequency ratio and subtracted · offset and level plots against UTC (10 min to the UTC day) with mean and spread, 24 h kept in memory · CSV through File Save Locations (daily files, keep / size / compress), reloadable into the plot · **the figure is against this radio's own clock**: the Doppler shape needs only a steady oscillator, the absolute value is only as good as the radio's reference (GPSDO); no radio reports a lock state to the app · never tunes or commands the radio, off until started; a log left running resumes by itself at the next launch once a live radio is receiving, with a notice; paused with one line during a replayed recording, Demo Mode or the time machine; a settings backup never starts it · verified on generated I/Q only; not yet on an off-air WWV / CHU carrier, and the window has not been seen on screen |
| IQ Analyser | One picture of a whole `.hiq` recording or Band DVR segment (#596, [docs](docs/IQAnalyser.md)): frequency across, time down, at most 1024 rows × 512–4096 columns · each row is the maximum of up to 256 Hann-windowed FFTs spread across it, so short bursts still show; longer files are sampled and the window says what share of the samples was read · bounded reads (≤ 32 FFT lengths through one reused buffer) on a private queue, with progress and cancel · pointer readout of RF frequency and UTC · scroll, Option-/Command-scroll or pinch to zoom up to 512×, rebuild from the visible time for finer rows · click moves replay to that time and tunes to that frequency · drag a rectangle to send its interval and middle frequency to Decode a Recording · first milestone: one file at a time, no WAV I/Q or SigMF, picture not saved; never touches the live chain |
| Symbol Inspector | From a rectangle in the IQ Analyser to symbol rate and bits (#743, `Inspect Selection…`, [docs](docs/SymbolInspector.md)): the selection is mixed to 0 Hz, filtered to its width and shown as three traces against time — envelope, instantaneous frequency, phase · a cursor pair with a symbol count reads period and baud; every cursor has a number field and a stepper · **Estimate Rate** proposes a symbol rate from the strongest regular spacing of the level changes (offered only when its spectral line stands ≥ 16 dB out; an estimate, sometimes twice or half the true rate) · frequency readout of the two levels, their separation and the deviation · reads the envelope or frequency trace at the cursor grid with 2 or 4 levels and adjustable thresholds, with optional Manchester, NRZI and inversion, listed as bits and hex · saves bits as text, symbols as CSV and traces as CSV to the Exports folder · bounded: ≤ 8,388,608 samples read in 65,536-sample pieces on a background queue with cancel, ≤ 2,097,152 samples per trace · recordings only; identifies and decodes nothing; no eye diagram, constellation or IQ excerpt yet |
| Meteor echoes | Meteor echo counter (#739, `Decode ▸ Signal Analysis ▸ Meteor Echoes`, [docs](docs/MeteorEchoes.md)): with the receiver left on a distant VHF carrier that is normally below the horizon, counts the short forward-scatter reflections in a band of ±100 to ±1000 Hz around it (default ±500 Hz) · reads the sampled span (8 kHz or more, the carrier and ±2 kHz inside it) before any audio filter, AGC or squelch · editable illuminator examples, with a separate Tune Carrier button for a live receiver · optional IQ clips of counted echoes (off at launch, 20 slots of up to 3 seconds each) · an echo is a rise of 6–30 dB (default 10) over the running noise in one 22–44 Hz analysis bin, held for a minimum time (default 50 ms) and closed by a hang (default 0.5 s) · each event: UTC start to the millisecond, duration, peak over the noise, frequency offset, drift, and a class (underdense or overdense by duration) · listed and not counted: aircraft reflections (5 s or longer with a steady slide of 20 Hz or more), broadband noise (clicks, ignition), and a steady carrier, which suspends counting while it lasts; steady interference elsewhere in the band is left out and counting goes on · hourly counts in UTC kept by month with the settings they were made with, bar chart for the day, hour-by-day grid for the month · export: hourly CSV and a plain hour-by-day text table (HermitSDR's own layouts; the RMOB file layout is not implemented) and an optional event CSV log (Settings ▸ File Save Locations), nothing is uploaded · own bounded worker queue with a drop counter · counting left on resumes by itself at the next launch once a live radio is receiving, with a notice; a replayed recording or Demo Mode pauses it and is never counted; a settings backup never starts it · tested on generated signals only, never on a real echo · receive only |
| Radio astronomy | Hydrogen-line spectrometer and total-power radiometer (#747, `Decode ▸ Signal Analysis ▸ Radio Astronomy`, [docs](docs/RadioAstronomy.md)): **Spectrometer**: Hann-windowed, half-overlapped power spectra of the sampled span (256 to 8192 bins) averaged for 10 s to 4 h, with the integration time, the bin width and the noise expected from the number of spectra averaged on show · a reference spectrum the operator captures (antenna pointed away, or the span centre moved) is divided out or subtracted, bin by bin in the receiver's own passband, to flatten the baseline · scale in frequency or in radial velocity from a rest frequency (1420.405751768 MHz by default), as measured at the antenna or corrected to the kinematic local standard of rest from the station locator, UTC and an entered azimuth / elevation or galactic longitude / latitude (Earth rotation, Earth orbit, 20 km/s standard solar motion; within 0.1 km/s of a published reference value) · **Radiometer**: mean power in a chosen part of the span every 1 to 60 s on a strip chart, up to 86,400 readings, with markers · hot and cold reference readings and their entered temperatures give the Y factor, an estimated receiver and system temperature and a kelvin scale for both displays · samples taken while the ADC overload flag is set or the transmitter is on are left out and the result is marked; a change of receiver gain or span starts the integration again and is marked on the chart · warns when the receiver's own AGC or Auto attenuation is on · CSV export of the spectrum (frequency, velocity, power, reference, excess, kelvin) and of the readings, each with a header saying how it was made · works on a recording and in Demo Mode, and the files say so · never tunes the radio or changes its gain · tested on generated signals only: no hydrogen has been received with it · receive only |
| SID monitor | VLF sudden-ionospheric-disturbance monitor (#740, `Decode ▸ Signal Analysis ▸ SID Monitor`, [docs](docs/SIDMonitor.md)): the received level of up to eight VLF transmitters through the UTC day · each station that lies inside the sampled span is measured straight from the I/Q in a narrow channel (25–1000 Hz, default 100 Hz, Hann-windowed) once a second, wherever the dial is, and kept as 15-second averages; a station outside the span is shown as not measurable and the radio is never tuned · built-in list of well-known transmitters (NAA, NLK, NML, NPM, NWC, DHO38, GQD and others, from Wikipedia's list of VLF transmitters) plus any typed call sign and frequency · one chart on a UTC axis: the levels, night at the station's grid square with sunrise and sunset, the path-midpoint sunrise and sunset per station, and the GOES long-channel X-ray flux and flare classes the Space Weather window already fetched (no request of its own) · candidates, never confirmed events: a sustained step (default 3 dB, twenty minutes before against five after) on a path wholly in daylight together with an X-ray rise to C1 or more, or on two stations within ten minutes while the flux is not known; none when the flux is known and flat · a retune, gain change or key-down starts a new stretch that is not compared with the last · 60 days kept, CSV export and re-open · a recording or Demo Mode is drawn and never kept · needs a receiver and antenna that reach VLF (a direct-sampling input or an upconverter with a transverter profile); levels are relative · tested on generated signals only; first milestone: no multi-day stack, no quiet-day curve |
| Receive workspaces | Named local snapshots of a whole receive setup (#597, View ▸ Receive Workspaces, [docs](docs/ReceiveWorkspaces.md)): which tool windows are open and their frames · main receiver frequency, mode, receive DSP (by preset name when one matches) and audio output · which decoders were switched on · preview before recall lists every item and every fallback (display not attached, audio output not connected, different or no radio, hidden or unknown window) · recall refused while armed or transmitting · no transmitter setting, credential or connection is stored, and recall starts no recording or decoder · up to 32 workspaces; a damaged or newer-format library is left untouched and read-only · each tool window's Keep on Top choice is saved and recalled (#772) |
| CW | Neural-network decoder (hermitCW, 1.3 M weights, on this Mac's CPU): copies hand-sent and weak code, follows the keyed signal within ±150 Hz of the selectable 300–1000 Hz receive pitch (700 Hz default) so the station need not be zero-beat, speed readout, clean code copied from 5 to 55 WPM · **OmniSkimmer**: GPU polyphase channelizer skims every CW signal across the whole span at once (~375 Hz bins, the same network on every signal, waterfall labels + panel) · [hermitCW notes](docs/HermitCW.md) — error rates measured on synthetic clips; Scott reports very good copy on real signals (2026-11-12) |
| Receive DSP | Optional automatic AGC threshold from post-EQ noise, bounded slew and manual takeover · named receive DSP presets with preview and recoverable removal · single/double-pole CW audio peak filter and binaural CW |
| Noise reduction | Four exclusive post-detector reducers on main and SUB: spectral gate · RNNoise ("ML", vendored BSD) · adaptive statistical NR2/EMNR class with Minimum/MMSE trackers and level-matched A/B · **DeepFilter** (#299): DeepFilterNet3 (MIT/Apache-2.0) on Core ML — 32 ERB gains plus a five-tap complex deep filter per bin at 100 frames/s through a bounded worker (the DSP thread never waits on inference), strength = attenuation limit, optional perceptual post-filter, model status and identity bypass when the model is unavailable, ≈31 ms added delay · [DeepFilterNet notes](docs/DeepFilterNet.md) — synthetic-fixture metrics only, no listening acceptance yet |
| Captured noise profile | Learn the station's own noise and subtract it (#679): **DSP ▸ Learn noise** captures 3, 5 or 10 s on a clear frequency and saves a named profile with band, mode, filter and date · power spectral subtraction on the demodulated audio with Strength (1× to 3× over-subtraction), Floor (−30 to −6 dB) and Smoothing, 10.7 ms added delay, its own stage ahead of the four reducers and usable with any one of them · a profile is used only on the band, in the mode and with the filter it was learned with, optional automatic choice of the newest matching profile, and a profile of another sample rate or analysis size is refused · a capture whose level moves like a signal is held back · live, time machine, Band DVR and `.hiq` playback; main receiver · [notes](docs/NoiseProfile.md) — generated-signal figures only (noise 14 dB lower at the defaults, a tone at the noise level within 0.2 dB), not heard on a radio |
| Tuning & memories | Receive-only bookmark & bank scanner (`docs/BookmarkScanner.md`): up to 32 named banks of 128 memories (multi-bank scanning up to 512 deduplicated channels), power hold/hysteresis/hang, CTCSS / DCS squelch gating (and optional live Tone/DCS search on open FM channels), priority channel checks, wideband FFT pre-screening (>= 96 kHz span skips quiet in-span channels with zero retune), Skip/lockout, fresh tagged meters, guarded restore and explicit restart after interruption · [Search scan](docs/SearchScan.md) (#473): steps the sampled span through frequency ranges and judges every channel in it from the spectrum at once, stops on activity over the local noise floor (hysteresis, hang, maximum dwell) or logs without stopping, presets for airband, marine VHF, 11 m, 10 m / 6 m FM, 2 m, 70 cm, PMR446 and FRS where the radio tunes, temporary and permanent lock-outs, hit log with CSV export, bookmark / scan-list / waterfall markers and optional gated recording of each hit · Seek in the tuning-step menu: ◀ ▶ jump to the next signal · Session-only SAT / reverse-SAT linked VFO tuning in displayed RF units, either dial leading, atomic range refusal and TX-active hold; portable validated whole/displayed bookmark JSON import/export and CSV spreadsheet export with duplicate-safe merge and local name/mode/frequency search with display-only sorting and in-place renaming; [CHIRP generic CSV](docs/CHIRP.md) import with a pre-import preview (counts, keep / replace / add-both conflicts, lossy report, receive DCS + polarity) and whole/displayed export in CHIRP's own formatting — offsets, tones and DCS codes stored, never used to transmit; Band DVR segment/interval duration-size preview and export to standalone .hiq recordings outside the rolling shelf |
| I/Q import | Third-party I/Q recordings open in replay, the time machine and Decode a Recording (#280): RIFF/WAVE with the RFSpace `auxi` chunk (SpectraVue, SdrDx, HDSDR, SDRuno, Elad SW2), SDR# and SDR++ file names, Perseus (`rcvr` chunk / name), KiwiSDR browser captures (`kiwi` GPS stamps / name) and any stereo WAV with an operator-entered centre and start kept in a `.hiqmeta` sidecar · 8/16/24/32-bit PCM and 32-bit float, WAVE_FORMAT_EXTENSIBLE accepted, RIFX/RF64 refused with a reason · streamed in 20 ms blocks, never loaded; resampled to the nearest 48 kHz × 2ⁿ chain rate · local SigMF sibling-pair interchange (#296): one fixed-rate complex channel, cf32_le / ci16_le, exact resampling, capture offsets and fractional UTC; selected .hiq / DVR interval export to cf32_le with RF-normalized transverter geometry, metadata preview and no personal metadata · `.hiq` stays the native format, unchanged |
| CW keyer | Sample-clock keyer, straight / iambic A / iambic B · 5–80 WPM · 25–75 % weighting · paddle swap · 0–2000 ms TX hang · 200–1200 Hz sidetone riding the exact RF envelope · stuck-key watchdog (≤300 s, physical release to rearm) · keyboard paddles or hamlib CAT b / send_morse (≤256 bytes, CW mode only) — every key request goes through ARM + TXCoordinator |
| ALE | 2G-ALE monitor (MIL-STD-188-141 8-FSK word decode, Golay FEC, self-sync), channel scanner with park-on-signal and a persisted heard log with link-quality scores · **ALE Skimmer** (#281): one decoder on every 500 Hz / 1 kHz channel across the whole sampled span (vDSP oversampled polyphase bank → 12 kHz USB audio per channel, energy + 8-tone-signature pre-gate, operator-bounded channel count and active decoders, CPU figure in the window), live from the radio or offline through Decode a Recording on any `.hiq` / Band DVR segment, every address group logged with its channel and UTC · folder watch: new IQ recordings in a chosen folder are skimmed one at a time with a text log per file; processed files kept, moved or deleted (off by default, confirmed once per session) · ALE Nets window: caller → called pairs, sounding counts, who-calls-whom nets and a per-address table from the heard log, CSV export · receive only |
| Native transmit tools | Feld Hell text/raster preview and TX · live ALE caller/handshake · finite UTC WSPR schedules · session-approved Control API PTT/TUNE and 48 kHz microphone uplink · local ARM, coordinator ownership, dead-man leases and STOP · hardware acceptance pending |
| TX policy | Operator policy checked in TXCoordinator for every request source (UI, CAT, hardware PTT, keyboard, system, native program, Control API) and kind (voice, CW, TUNE, two-tone, digital): IARU Region 1/2/3 or Custom tag as context only, one or more confirmed allowed ranges (inclusive bounds), Off / Warn / Inhibit enforcement, confirmation reset whenever region or ranges change, judged on the actual TX frequency (split/XIT, transverter RF) |
| Spotting | DX cluster telnet client (multiple nodes at once, RBN-ready, waterfall labels + Times Square ticker) · [DX Spot History](docs/DXSpotHistory.md) window (every spot of the session, up to 50,000 in memory: call search, time / band / mode filters, sortable table, double-click to tune, CSV export) · POTA / SOTA activator spots from the public api.pota.app and SOTAwatch feeds (opt-in, 90 s polling, worked-before badges from the log, click to tune + stage a hunt that writes POTA_REF / SOTA_REF on the next contact; [docs](docs/ParksAndSummits.md)) · [Needed DX](docs/NeededDX.md) board ranking live spots and local decodes against the log's award coverage, with reasons · LoTW user badges + TQSL sign-and-upload · PSKReporter uploads · live planetary K-index · local 6 m / VHF opening detector (header chips for 10 m, 6 m, 2 m, 70 cm judged from the last 15 min of own decodes + cluster spots: distinct paths, stations, Es/tropo distance buckets, directions, hysteresis, feed-dead vs quiet; evidence popover, optional toast, [how it judges](docs/BandOpenings.md)) · NCDXF/IARU beacon tracker (18 beacons × 5 bands on the published 3-minute cycle: NOW label on the waterfall, countdown panel with click-to-listen, Follow that retunes with one beacon through its five frequencies, 24 h per-beacon S/N history from the spectrum, read by the band scout) |
| Shortwave schedules | EiBi broadcast database (bundled season, weekly refresh) · Shortwave Schedules window: search by station / kHz / UTC hour / ITU country / language / target, Now · Next · All, on-air rows in bold, utility rows tagged, favourites with a reminder five minutes before air (toast + crab line), double-click to tune in AM · on-air broadcaster labels on the panadapter (View menu; at most 24 in the visible span, favourites first, click to tune) · Crab `shortwave_schedule` answers "what is on the dial" and time-of-day questions |
| Signal history | Signal History window (Radio menu, #427): strip chart of the tuned receiver's S-meter level in dBm, the in-filter noise floor (from the panadapter rows, scaled to the receive filter) and SNR · spans 1 min – 48 h: every 20 Hz sample for 15 min, then minimum / mean / maximum per 1 s (4 h) and per 15 s (48 h) in a fixed 1.7 MB store · SUB as a second trace · automatic markers on frequency, band, mode, antenna and filter-width changes plus operator notes · transmit and overload samples flagged and excluded from statistics · interval statistics (median, 10–90 % spread, minimum, maximum, main − SUB) for two selectable intervals with the A − B difference · optional continuous CSV log (UTC, frequency, mode, filter, dBm min/mean/max, floor, SNR, SUB, attenuator, preamp, antenna, flags, marker; a row per sample, 1 s, 10 s or 1 min; forced to disk every 5 s) · CSV and PNG export · sampled from published meter values on the main thread, nothing added to the receive chain · receive only |
| Spectrum survey | Spectrum Survey window (Radio menu ▸ Scanning & Recording, #736, [docs](docs/SpectrumSurvey.md)): a frequency range drawn as one stitched trace, sweep after sweep — latest, average and peak hold — with a heat map of the sweeps over time (pointer readout in MHz, level and UTC; click to tune) and CSV export in the `rtl_power` column layout. First milestone: it surveys the span the receiver is sampling, or the 0–61.44 MHz bandscope on a radio that has one, and retunes nothing, so it runs in Demo Mode and on a replayed recording; stepping across a range wider than the sampled span is not offered yet. Antenna dBm on a calibrated radio, dBFS otherwise · newest 1,000 sweeps kept (at most 4,000,000 points) · refused while the transmitter is armed, keyed or owned and on a shared public receiver |
| Meter panels | Meter Panels window (Station menu, #749, [docs](docs/MeterPanels.md)): a grid of readings the operator chooses from 36 — S-meter, signal dBm, receive level in dBFS, estimated noise floor and signal to noise, ADC overload, attenuator, AF gain · measured for the panel at 10 Hz: AGC gain (the gain the receive AGC applied, or the fixed gain with AGC off), IQ peak (largest sample of the radio's stream in dBFS; the tuned slice, not the converter, on DDC radios), ADC peak (raw converter samples of the Protocol 2 bandscope stream, while the Bandscope window is open), audio output level (RMS of the speaker mix in dBFS), radio supply voltage (no radio supplies it yet, so the tile says not available) · PA temperature and current, station amplifier power / SWR / temperature / supply voltage / supply current, processor, graphics, frame time, link sequence errors and missing packets, Kp and solar flux · forward and reflected power, SWR, detector volts, mic level, ALC, compression and talk power as displays only · four styles per reading: LED bar, moving-coil needle (70 ms rise, 380 ms fall, numbered major and minor divisions, red zone, peak marker held 1.6 s), large digits, one-minute trace · 1–6 columns, three tile sizes, arrangement by Move Left / Right / Up / Down buttons, a Move to menu (Start, End, any position) and VoiceOver actions, or by dragging a reading onto another in Edit mode (no drag needed) · up to four Meter Panel windows at once (Station ▸ More Meter Panels), each with its own layout choice and name over one shared library, saved with console layout presets · named layouts saved as they are edited, up to 24 layouts of 36 readings, three built in (Receive, Station health, Transmit monitor), included in the settings backup; a damaged or newer-format library is left untouched and read-only · a reading with no source says so (not available on this radio, no station device reports this, shown while transmitting) and never shows a figure · one 30 Hz loop for every open window and no timer per window or tile (4 windows × 36 readings measured by a package test) · the measured readings cost the receive threads one stored value per audio block (AGC gain) and one or two vDSP passes per block only while a tile shows them · a first-milestone library is read and written back unchanged · not included: ADC peak for a second converter, supply voltage on Hermes-Lite / ANAN radios (not reported, or not verified), LED and text tiles, layout file export · model package-tested; the second-milestone windows, and drag have not been seen on screen or on a radio |
| Waterfall display | Waterfall Display window (Radio menu, #455): fills a chosen external display — a field monitor on HDMI or an Apple TV used as a separate AirPlay display — with the main waterfall only, borderless, no controls and no pointer or keyboard input · follows the console's zoom, pan, dB range and palette, optional frequency scale · the display is remembered by display UUID, then vendor / model / serial, then vendor / model / name; optional automatic opening when it is connected (off by default) · never covers the main or built-in display, closes on unplug, resizes on a mode change, idle screen when nothing is received · second renderer fed by the main one, drawn at up to 30 fps only while visible; no second connection, FFT or audio route · Copy Display Report lists what each screen reports · no Feelworld or Apple TV identifiers are built in (unmeasured); lifecycle tested on simulated displays only · [guide](docs/WaterfallDisplay.md) |
| Scheduled recording | Recording Schedule window (Radio menu): timed audio (WAV) / IQ (.hiq) / both captures by UTC time — daily, weekday set or one date — optional receive preset (dial + mode) applied at start and restored afterwards, file-size roll-over into numbered parts, next-run column, scheduler log, per-radio persistence · exact-once per occurrence from the 60 s clock; refused while the transmitter is armed, keyed or owned by a program or while a recorder is in use; a start missed while asleep is logged, never back-filled · crab `recording_schedule` ("record 9.420 MHz AM at 0300Z for 30 minutes", list / toggle / stop) |
| Gated recording | Record only when open (Radio menu ▸ Scanning & Recording ▸ Gated Recordings, off by default): the audio recorder follows the receiver's gate — level squelch, CTCSS tone squelch or DCS squelch — with a 0.5 s pre-roll taken ahead of the gate, a 2 s hang and a minimum-length filter · one compacted WAV with a `.cues.json` cue list (UTC start, length, frequency, mode, peak per transmission) or one WAV per transmission named by UTC, frequency and mode · session list with play, delete and export · optional oldest-first storage limit by count or size · applies to header, File-menu, crab and scheduled audio recordings; continuous recording unchanged when off |
| MW stations | FCC AM Query extract (US Government public domain; fetched only on Refresh or by opt-in weekly refresh, cached under Application Support, never bundled) plus an optional operator CSV (MWList-style column names) · MW Stations window (Radio menu): fuzzy call-letter search (WBZZ finds WBZ), every station on a channel nearest the station grid first, city / state / licensee search, day / night power and directional flag, class, licence status, distance and bearing, Tune in AM, Plot on the Stations Heard map (at most 200 pins) · 9 / 10 kHz channel labels on the panadapter naming the likely station per channel (View menu; at most 24 in the visible span, nearest the display centre) · Crab `mw_station` answers "what's on 1030 kHz" and resolves misheard call letters |
| Band plan strip | Coloured segment strip above the panadapter frequency scale (#431): CW · data / narrow modes · phone · beacons · satellite · broadcast, band-edge lines, pointer readout (segment, limits, maximum bandwidth, US licence classes), FT8 / FT4 / WSPR / JS8 / SSTV / QRP spot ticks that tune on click · bundled US licence-class table and IARU Region 1 / 2 / 3 HF plans (160–10 m) plus ITU broadcast bands, selected by the TX-policy region or by hand · operator `BandPlan.json` for local segments with line-numbered validation and live reload · display only, shares one lookup with the assistant's band-plan answer and the TX policy verdict · see `docs/BandPlanOverlay.md` |
| Space weather | Header Kp + SFI chips · header MUF chip: MUF(3000) over the station grid from ionosonde soundings of the past hour (public prop.kc2g.com list, blended on this Mac; the grid is not sent) · Space Weather window (Log menu) with NOAA SWPC public products: 3-hourly Kp, daily A-index and sunspot number, GOES X-ray flux + flare list, solar wind speed/density/Bz, proton and electron flux, R/S/G scales with three-day outlook, 27-day outlook, 45-day AP forecast, SWPC alert/watch/warning feed · one-month and one-day plots · twelve fixed HTTPS GETs hourly with per-product freshness limits (2 h minute products, 48 h daily, 10 d outlooks), stale or unreadable products show a dash · crab watches that fire once per event (flare ≥ class, Kp ≥ n, R/S/G ≥ n, proton event) with optional spoken alerts, off by default · the crab's `band_conditions` tool reads the same values |
| Weather alerts | Opt-in severe-weather alerts for the station's location from the US National Weather Service public API (#688, Settings › Station, off by default, [docs](docs/WeatherAlerts.md)) · status-bar badge with the event name while an alert at or above a chosen severity (default Severe) is running · Weather Alerts window (Log ▸ Propagation): event, severity, headline, area, start and end in local time · "consider disconnecting antennas" reminder during a Severe Thunderstorm or Tornado warning · one HTTPS GET to api.weather.gov at most every five minutes carrying the station grid's centre rounded to two decimals (about 1 km) and the app name and version, with backoff to an hour on failures · no request when off, without a grid, outside the United States or in test and demo launches · US only; no lightning data and no chime; tested on hand-written sample answers, not exercised against a live warning |
| Satellite passes | Satellite Pass Planner window (Radio menu): a native near-Earth SGP4 propagator (WGS72, Vallado et al. 2006, verified against the published Spacetrack Report #3 set) reads a local two-line element file — up to 16 low-Earth satellites with 70–150 min periods and eccentricity ≤ 0.2, 1–72 h ahead at the operator's minimum elevation — and predicts rise, peak and set with true azimuth, range and modeled range rate from the station grid center or entered WGS84 coordinates; the same window imports JSON plans from the optional Skyfield converter · element-epoch age warning, sky plot, favorites, downlink Doppler preview and a local transponder catalog · **live Doppler receive tracking**: Track on a pass (from two minutes before AOS) follows the predicted downlink on VFO A about once a second from the propagated elements (20 Hz hysteresis, operator nudge kept as an offset, transverter-aware dial mapping with range refusals), stops by itself at LOS, on disconnect, on ARM, when the dial is tuned outside the passband or when the elements pass 14 days · **queued pass capture** (#598): Queue Capture on a pass shows the AOS/LOS window, source radio, downlink and decoder before saving, then records IQ unattended from 30 s before AOS to LOS on the same tracking path; it is skipped, with the reason listed, when the receiver is in use, the transmitter is armed or keyed, the radio cannot tune the downlink or the elements are older than 14 days; the dial is put back afterwards, the pass and the element source and epoch are written beside the recording, and the finished file opens in Decode a Recording (9600 Bd G3RUH packet or CW) with capture and decode outcomes listed separately · receive only: never keys and sets no split or transverter TX offset (the transmit frequency setting follows VFO A, as with any dial move); the window is otherwise passive and never moves an antenna |
| Moon and Sun | **Moon & Sun** window (#748, Radio menu, [docs](docs/MoonSun.md)): azimuth, elevation, right ascension, declination and distance of both from the station's grid locator, once a second · computed on this Mac from Meeus, *Astronomical Algorithms* (truncated lunar theory of chapter 47 with parallax for the observer's own position; solar position of chapter 25), checked against JPL Horizons at six sites from 78° S to 70° N, 1985–2040: Moon within 0.01°, Sun within 0.02° · next rise, highest point and set by the almanac convention (within a minute of the USNO tables) · Moon drawn with its lit fraction and bright-limb tilt as it stands in the sky · sky plot and elevation curves for the UTC day with a now-line · next Moon window above a chosen minimum elevation (0–80°) · for Earth–Moon–Earth listening on the dial frequency (through the active transverter): own-echo Doppler and the Doppler of another station's signal from its locator, each with a Copy button, echo delay, range rate, common-Moon lamp and the extra two-way path loss from the Moon's distance · optional standard optical refraction, labelled · its three preferences travel in the Display and appearance section of a settings backup and are checked on restore · Sun-noise Y-factor from cold-sky and Sun channel powers, with an antenna G/T estimate from entered solar flux or unscaled 2800 MHz F10.7 · no retuning, rotator commands or transmit · excludes sky noise behind the Moon, Doppler tracking, rotator pointing and echo testing |
| Reference beacon lock | Follows a drifting converter (#483; Radio › Multi-Receiver & Displays › Reference Beacon Lock, [docs](docs/ReferenceBeaconLock.md)): a beacon of known frequency attached to a transverter profile is measured from a spare slice of the already-sampled span (no retune, IQ history untouched) — a CW / unmodulated carrier, or 400 Bd BPSK recovered by squaring — and its offset from nominal shifts the receive mixer with the phase kept. Search width, loop bandwidth and jump limit per beacon; locked / holding / searching / unavailable states; hold on loss and a glide, not a step, on relock; a jump above the limit waits for the operator; drift rate; 24 h correction chart with CSV export. QO-100 preset: lower (CW), middle (400 bit/s BPSK) and upper (CW) beacons, the AMSAT-DL narrowband band plan on the band-plan strip, a receive-only 9750 MHz LNB profile so the dial reads the downlink. **Receive only**: the profile's stored offset, the transmit frequency and the TX policy are unchanged, and the lock is off while a transmit-enabled profile is armed or the transmitter is keyed. Verified on synthetic I/Q through the receive chain (2 kHz drift in 10 min, a signal 100 kHz away held within 5 Hz); not yet on a satellite downlink |
| Logbook | ADIF import/export with preserved fields · Cabrillo 3.0 contest export (persisted per-contest header, UTC day / saved-filter selection, flagged missing exchanges) · editing, bulk changes, saved filters and backups · precise LoTW contact matching · [LoTW / eQSL / QRZ Logbook confirmation sync](docs/QSLSync.md) (dry-run reconciliation with tolerant call/band/mode/time matching, explained unmatched records and conflicts, per-source ADIF fields, incremental LoTW download, per-source coverage summary) · optional QRZ Logbook / eQSL / Club Log / Wavelog uploads (Keychain, durable bounded queue, per-contact receipts, manual selected/failed upload; off by default) · DXCC/WAS/WAZ/grid coverage · interactive worked-world globe, gray line and local DX radar · QRZ.com / HamQTH callsign lookup that fills empty station fields on commit and from the editor (Keychain credentials, off by default) · 100,000-contact performance fixture · statistics window (contacts per UTC day / month / year, band, mode, DXCC entity, CQ zone and continent, worked versus confirmed, charts + tables, CSV) · 100,000-contact performance fixture · **Contest** window (log only): ARRL Field Day and CQ WW DX SSB / CW rule sets (versioned, data-driven), sent / received exchange fields that follow the rules with section, zone, class and RST validation, live DUPE indicator with the earlier contact's time, QSO points, multipliers, total, rate and a per-band table over the logbook's `CONTEST_ID` contacts (edits and deletions in the QSO Log change the score), serial allocation, optional MASTER.SCP Super Check Partial suggestions, optional N1MM-format call-history file per contest (local import, expected exchange pre-filled as unconfirmed, typed data never replaced, review mark when the log differs), End contest → Cabrillo export with the header prepared; no CW / voice message sending (`docs/Contest.md`) |
| Local MCP | Opt-in read-only RX and TX snapshots, offline SSB experiments, waterfall timing and receive-watch evidence over stdio · per-share expiry and revocation · [setup](docs/LocalMCP.md) |
| Club Field Day | Merge local position journals or sync them with an authenticated private LAN host · score contacts and duplicates · read-only browser scoreboard export · [setup](docs/Contest.md) |
| Feature catalog | Searchable inventory of 170 tools and surfaces · station presets · dependency-aware menu and control visibility · Settings search and bookmarks in ⌘K · pinned commands · active window and decoder switcher |
| Extras | Sub-RX (VFO B; mixed with main, or main and SUB one in each ear with a balance control, on the speakers only) · diversity RX (P2 and SDRplay RSPduo Dual-Tuner, gain and phase remembered per band, with a one-shot Find-null estimator: preview, Apply, Restore) · radio audio output — the receiver through the radio's own headphone / speaker jacks (ANAN Orion MkII on P2; HL2 / SquareSDR with the AK4951 audio codec companion board announced to the gateware on P1; both off by default and not yet verified on a radio) · N2ADR IO Board band-follow (HL2: the TX frequency written to the IO Board over the Protocol 1 I2C bridge so a serial- or band-data-wired amplifier follows the dial; off by default, never keys or changes drive; [setup](docs/HL2IOBoard.md)) · RF time machine (180 s IQ) with decoder-event replay + excerpt export · IQ record/replay (.hiq) · 3D waterfall + ×2–×8 history compression (~9 min of band activity) · analog multimeter + GPU TX meters · lightning-static watch · hamlib NET rigctl CAT (LAN peers pair before tuning or keying) · Kenwood TS-2000 / PowerSDR-Thetis `ZZ` CAT emulation for loggers and digital programs (TCP, pseudo-terminal or serial adapter; receive-side command set, every keying or transmit-side command refused) · transverter profiles (IF→RF dial/CAT/log mapping with per-profile drive ceiling) · Speaker Tracker (local voiceprint clustering and naming of received voices, off by default) · tuning-device knobs (Ulanzi D100H template, user-remappable with per-control tune steps, off by default) · named multi-radio instances + local Master/Follower microphone/Deck audio (independent ARM/PTT; hardware acceptance pending; [setup](docs/SharedProgram.md)) · MIDI controllers (multiple CoreMIDI sources: device-specific mappings and lamp routes, learn-mapped encoders with speed acceleration, pickup knobs, Input Mixer faders/mutes/EQ/effect controls, nanoKONTROL2 profiles with mute/ducking strip-LED feedback (off by default), pads on the Stream Deck action model, program changes as buttons; Performance box, each part off by default and none tried with a controller yet: incoming MIDI clock tempo, beat-synced waterfall glow under Arcade FX, a band sequencer that sends decodes, spots and signal peaks as notes to a MIDI output, pitch wheel as RIT or a speaker-only pitch shift, velocity pads, notes that tune or recall bookmarks, a 30-second off-air audio sampler to an audio output or WAV, and built-in siren and horn sounds for Media Deck pads; off by default, keying assignments work behind ARM and every interlock; [guide](docs/MIDIController.md)) · optional Discord integration (status bot + Opus voice streaming + /waterfall snapshots, off by default) · **MAGNET HF Emergency** (magnethf.com watch/net availability, native JS8 transmit verified against JS8Call 3.0.3, JS8Call API hand-off, CW auto-key, voice script) |
| OC outputs | Per-band open-collector matrix for the accessory connector (OC1–OC7 × band for receive, transmit and TUNE, tune pulse timers), stored per physical radio · the receive row drives Protocol 1 register 0 C2 and Protocol 2 high-priority byte 1401 while receiving · keyed transmit and TUNE rows follow the coordinator, with tune pulse timers and filter-board pin merging · all-zero default is byte-identical to the previous wire |
| Band data to station devices | HermitSDR plays the radio side of a CAT or logger link so an amplifier or tuner follows the dial (Station › Control Devices › Station Devices): VK-Amps "CAT Yaesu" (`FA…;` on a serial port, polls answered) and "CAT Icom" (CI-V transceive frames) band switching, a Kenwood TS-2000 stream, and the Palstar HF-AUTO through W1TR's HF Auto app as N1MM `RadioInfo` or `USERDOC` XML over UDP · RF-side (transverter-mapped) frequency, pushed on change and repeated each poll interval · no device feedback is interpreted, nothing keys the radio · fixture-verified against virtual devices; not yet tried on the hardware |
| Amplifier drivers | Elecraft KPA500 over its rear RS232 PC port (38400 8N1, straight 9-pin cable or Elecraft's KUSB): firmware and serial identity, Operate / Standby, forward power and SWR, PA temperature and supply, band, and the `^FL` fault number with the owner's-manual meaning · a fault adds a TX inhibit until the amplifier clears it; the band command follows the radio's TX band once per band change, Set band holds until then · never keys, never clears a fault · simulator-verified; not yet tried on a KPA500 — RF2K-S and SPE native drivers still open (`docs/KPA500.md`) |
| Antenna rotator | hamlib `rotctld` over TCP 4533 as a station device (`docs/Rotator.md`): `dump_caps` model and az/el range, `get_pos` readback at 1–2 Hz with stale marking, and three explicit commands — Point to (swings beyond a per-device threshold, or an unknown position, ask first), STOP (always enabled while connected, preempts queued moves) and Park · "Point rotator" short/long-path menu on the Worked World / DX radar map and in the QSO editor (contact grid, else DXCC centroid) · off by default, nothing moves without a click, never tracks, never an interlock inhibit · simulator-verified; physical motion still needs on-site validation |
| Antenna switch | 4O3A Antenna Genius over TCP 9007 as a station device (`docs/AntennaGenius.md`), written from 4O3A's published API: both radio ports with band, receive and transmit antenna, AUTO, transmitting and inhibited state · click to select, receive-only antennas marked · optional band follow picks the antenna chosen for each band (off by default), with a separate receive antenna per band · nothing is switched while the radio or the port transmits, or when the antenna is in use on the other port · listens for switches only while the device form is open · access code in the Keychain, sent only when the switch asks · adds warnings only, never an inhibit · demo switch built in · simulator-verified only, not verified on hardware; Power Genius XL and Tuner Genius XL are not supported because their protocols are not published in enough detail |
| External transceiver | HermitSDR as the panadapter for a conventional rig (Station › Control Devices › Station Devices, `docs/StationDevices.md`): the rig is a followed station device over hamlib `rigctld` (TCP, a port other than 4532), Icom CI-V, Kenwood / Elecraft CAT or Yaesu CAT on a serial port · follow modes Rig leads / SDR leads / Both with loop suppression (own changes never echoed, settle time after a set, the rig is the truth) · mode follows by family · SDR audio muted while the rig reports transmit · RIG / RIG TX / RIG STALE badge on the frequency scale, SDR left where it was when the link drops · IF-tap arrangement with IF frequency, per-mode offsets and inversion, panadapter scale relabelled in RF · read-only plus set-frequency / set-mode: no PTT or key command exists in any codec, DTR / RTS lowered on open, nothing reaches the TX interlock · off by default · simulator-verified only; with an IF tap the main dial and log still read the IF, split has no waterfall marker, the Yaesu driver has no transmit awareness |
| Logger broadcasts | WSJT-X UDP protocol output for GridTracker2, JT-Bridge, MacLoggerDX, RUMlogNG and any WSJT-X-aware logger — Heartbeat, Status, Decode (FT8 / FT4 only), Clear, QSO Logged, Logged ADIF, Close to a unicast host or a multicast group (127.0.0.1:2237 by default, multicast TTL 1), with optional inbound Reply (selects the decoded station exactly like a click on its row) and Halt Tx (the panel's STOP) · N1MM Logger+ `contactinfo` / `contactreplace` / `contactdelete` XML for every logged, edited or deleted contact (port 12060 by default; imports and restores excluded) · panadapter spectrum to N1MM Logger+'s Spectrum Display as `<Spectrum>` XML datagrams (UDP 13064, 1–10 a second, the panadapter window, the whole span or a fixed segment, up to 2048 points, SUB as a second source; written from N1MM's manual, not yet checked against N1MM+) · all off by default, bounded send queues off the DSP thread, nothing here can key or arm the radio (docs/LoggerBroadcasts.md) |
| Following WSJT-X / JTDX / MSHV | Opt-in, listen-only reader of the WSJT-X UDP messages an outside digital-mode program sends (Heartbeat, Status, Decode, Clear, QSO Logged, Logged ADIF, Close; 127.0.0.1:2237 by default, or a multicast group shared with GridTracker / JTAlert; this Mac only unless other computers are allowed) · that program's Rx and Tx offsets as labelled markers on the panadapter at dial + offset with the mode's width, Tx enabled / sending shown, gone 45 s after its heartbeats stop · its decodes as callsign labels and Needed DX sightings (left out while HermitSDR decodes the same mode itself), as rows in the FT8 / FT4 decode panel marked with the program's name, filterable by decoder, with a message HermitSDR also decoded in the same period kept as one row naming both (listed only: no Reply, no click-to-tune, never seen by the sequencer), as a row under the program's name in Decoder Activity, and on a Stations Heard layer of their own placed by the locator in the message; never forwarded to PSK Reporter, loggers, MQTT or the decode file log · its logged contacts into the QSO log through the ADIF importer with duplicate protection, behind a separate switch · shorter JTDX / MSHV messages, truncated datagrams, newer schemas and unknown message types are tolerated · refuses the port HermitSDR's own WSJT-X broadcast sends to · never sends anything and nothing received can tune or key; written from the message layout and the WSJT-X User Guide, not yet run against those programs (docs/LoggerBroadcasts.md) |
| MQTT publishing | Publish-only MQTT 3.1.1 client for Home Assistant, Node-RED and Grafana (Settings › Station › MQTT publishing, off by default, [docs](docs/MQTT.md)): TCP or TLS, user name with the password in the Keychain, client ID, base topic, QoS 0 / 1, retained `status` with an "offline" last will · topics `status` (radio, dial, mode, band, read-only TX state), `decode/<mode>` (FT8, FT4, JS8, WSPR, JT65, JT9, Q65, DSC, NAVTEX, SELCAL, DTMF, SAME, APRS, ALE, RTTY lines, CW skimmer rows, broadcast-FM RDS), `spot/needed`, `qso/logged` (ADIF fields, off until asked for), `telemetry` (S-meter, noise floor, PA temperature / current, forward power, SWR), `spaceweather`, `alert` — each with its own switch, JSON with a schema version · rate cap (logged QSOs have an allowance of their own, so a decode flood cannot drop one) and a 512-message send queue that drops the oldest and never makes the receiver wait · optional Home Assistant discovery for the telemetry sensors · never subscribes and ignores anything the broker sends, so nothing on the broker can tune, arm or key the radio · tested against a built-in broker simulator only, not yet against Mosquitto or Home Assistant |
| File Save Locations | Decoder log files on disk (Settings › File Save Locations, off by default, [docs](docs/FileSaveLocations.md)): a master folder (`~/Documents/HermitSDR Logs`; `HermitSDR Dev Logs` for the Debug build) with a subfolder per log, or a folder chosen per log · a LOG FILE chip in the FT8 / FT4, ACARS (Aircraft), AIS, DSC, APRS, NAVTEX, RTTY, WSPR / JS8 / JT65 / JT9 / Q65 and ALE windows switches that log on or off; the CW Skimmer and RDS logs are switched on in Settings · CSV with a header line and UTC ISO 8601 times, one line per decode heard off the air, named `hermitsdr-<log>_<UTC period>_<number>.csv` · a new file every hour, day, week or month on UTC boundaries, or never, with an optional size limit that starts the next number · retention in days or for ever; pruning at launch, at each new file and on request (with a preview) removes only files that carry exactly that log's own name pattern, directly in its folder, never a link, a folder or the file being written · a missing, read-only or full folder is reported, its lines are dropped and counted behind a 2,048-line queue, and nothing is written elsewhere · covered by automated tests on temporary folders; not yet run against a live decoder across a real rollover, and the pane and chips have not been checked on screen |
| Settings backup | **File ▸ Export Settings…** writes one inspectable `.hermitsettings` property-list file ([docs](docs/SettingsBackup.md)): preferences, per-radio profiles, bookmarks, scan banks, workspaces, transmit audio profiles and keyboard / knob / MIDI / Stream Deck mappings, in thirteen sections with a manifest · **Import Settings…** lists the sections found with tick boxes and restores the ticked ones at the next launch, after an automatic snapshot · named snapshots in the support folder with Create, Rename, Delete, Restore and Reveal in Finder, the ten newest automatic ones kept · never in the file and never restored: Keychain secrets, armed state, transmit policy, SWR protection, amplifier, transverter, serial-line, OC output and calibration settings · a restore never raises the drive and never unmutes · opt-ins are only ever switched off · the server-address, controller-mapping and unknown-setting sections start unticked · a newer format is refused with the reason · not yet carried between two Macs |
| KISS TNC | Receive-only KISS-over-TCP TNC for APRS and packet programs (Settings › Station › KISS TNC, off by default, [docs](docs/KISS.md)): every AX.25 frame with a good checksum from a 1200 Bd Bell 202 demodulator (port 8001), a 300 Bd 200 Hz-shift HF demodulator (port 8002) and a 9600 Bd G3RUH modem on the IQ at the dial (port 8003, not yet tried off the air), any of them at once, each on its own port, bytes passed through exactly as received, a frame recovered from an FX.25 error-corrected block included and sent once, and the AX.25 frame carried by an IL2P packet · 127.0.0.1 unless other machines are allowed · up to 8 clients a port, a 256-frame queue each, a client that stops reading is closed without holding up the rest · monitor of clients, frames decoded and sent · frames a program sends are counted as "ignored: transmit not available" and discarded — there is no packet transmit, so APRS displays work and Winlink / BBS sessions cannot complete · tested on generated AFSK and loopback clients only; the YAAC, Xastir and Pat recipes are from those programs' documentation and not yet tried |
| I/Q server (rtl_tcp protocol) | Opt-in sample server for other SDR programs (#746, Settings › CAT › I/Q server, off by default, [docs](docs/IQServer.md)): speaks the rtl_tcp wire protocol (12-byte `RTL0` greeting, unsigned 8-bit I/Q, 5-byte commands) so SDR++, GQRX, SDRangel and similar programs can take samples from the radio HermitSDR holds · serves the span the receiver is already sampling; each program's frequency command moves only its own slice inside that span (held at the span's edge and reported when outside) and its sample-rate command sets its own rate, 48 kS/s – 3.2 MS/s, the usual rtl_tcp rates produced exactly · gain, AGC, correction, direct-sampling and bias-tee commands are counted and ignored — a client cannot retune the radio, change its front end or transmit · fixed operator-set output gain ahead of the 8-bit conversion (about 48 dB of dynamic range) with peak-level and clipped-sample readouts · 127.0.0.1 unless other machines are allowed, then private and link-local peers only (rtl_tcp has no login) · up to 4 clients, half a second of queue each, a slow client loses counted blocks without delaying the receiver or the others · the same status (listening, sampled span, each program's slice, level, drops and ignored settings) in a display-only panel in Station Devices while the switch is on · no 16-bit format: none was found that is publicly documented and accepted by those programs · listens only while a radio streams or a recording plays, never while a shared KiwiSDR is the source · tested over loopback against HermitSDR's own rtl_tcp receiver and raw sockets only; not yet tried with any outside SDR program |
| macOS automation | App Intents for Shortcuts, Siri and Spotlight and an AppleScript dictionary (#415, [docs](docs/Automation.md)) · receive actions: tune, mode, filter, mute, recall bookmark, recall receive preset, start / stop audio and IQ recording, start / stop a decoder (FT8, FT4, CW, RTTY, skimmer, NAVTEX, SSTV, weather fax, ALE), save waterfall snapshot · queries that return values: frequency, mode, S-meter, last decodes, last logged QSO, next satellite pass, space weather · ten Spotlight / Siri phrases · AppleScript `receiver`, `radio`, `bookmark` and `QSO` objects with the same verbs · every request goes through the Control API's receive command layer, so the dial lock, replay limits and connection state hold and a refusal is a readable sentence · optional `qso_logged` script run on each logged contact (Settings › Station › Automation, off by default) · receive and read-only: no transmit action exists · unit-tested against a stand-in radio only; no Shortcut or `osascript` command has been run against the app yet |
| Command palette and text size | ⌘K opens a search panel from any window: type a few letters to open any tool window, switch mode, or type a frequency with an optional mode to tune (`27.385 lsb`); recent choices come first; it never arms or keys ([docs](docs/CommandPalette.md)) · Keep on Top (#772): any tool window can be kept above the main window, chosen per window from Window ▸ Keep on Top, the Active Windows list or the palette, off by default and remembered; not yet checked on screen · Settings › Text size: Standard, Large or Extra Large for every window, with label columns and the console banks widening to match |
| Web console | Browser receiver and remote console (#154, first slice of #91): one static page served by the overlay HTTP server at `/console`, pairing with the Control API over `wss://` with the same code, certificate and grants — panadapter + WebGL2 waterfall in the shack's palette (2D-canvas fallback), S-meter, dial, 12 kHz receiver audio through Web Audio, click-to-tune, step / arrow keys, mode, filter presets and custom width/shift in Hz, bands, AGC, VFO A⇄B, phone-width layout · installable secure-origin PWA with a removable static offline shell (no cached receiver or pairing data) · browser-session cap (1–4) and optional time limit · no transmit control anywhere; off by default |
| Public listening | A receiver for each visitor (#484): a listen-only page at `/visitor` on which every visitor tunes a software receiver of their own (frequency, mode, filter, AGC, volume) inside the span the radio is sampling, with one shared waterfall · a separate visitor role with its own optional access code, no grant and a six-command allow-list enforced on the Mac; everything else is refused and logged · silent while the station transmits · operator limits: 1–16 visitors, time limit, modes, range, processor budget, Disconnect and an immediate close; off by default |
| Serial lines | USB-serial adapter modem-control lines as station I/O (#128): footswitch PTT and TX-inhibit inputs on CTS/DSR/DCD/RI, TX and TUNE outputs on DTR/RTS, 20 ms TIOCMGET poll with debounce, invert, lead/tail and pulse settings, reopen on loss, demo adapter · footswitch keys through the hardware-PTT path (ARM + coordinator, released on port loss / remap / quit) · inhibit input and lost port fold into the station interlock · TX line follows the coordinator with lead/tail, TUNE line pulses |
| Meshtastic | Receive-only client of a local Meshtastic node over TCP 4403 or USB (Station › Control Devices › Meshtastic Receive, [docs](docs/Meshtastic.md)): node snapshot with names, positions, battery, SNR, hops and telemetry, live monitor with a node map and an inbox of the last 500 texts that can keep filling with the window closed, Copy to MAGNET Draft, a Mesh layer on Stations Heard, and opt-in mesh chat on the waterfall and the OBS overlay · opt-in **alerts to the mesh** (#156 phase 1): the lightning-static warning, crab watch fires, Receive Watch recipe detections, SignalFind spots matching an operator watch list and Needed DX alerts become one-line UTC-stamped texts (≤ 200 bytes, TEXT_MESSAGE_APP) that the node transmits on its LoRa channel to every node or one chosen node — off by default behind a one-time confirmation, only while a monitor session is open, 1 message / 30 s with a burst of 3 and a 200-per-session cap, sent / dropped counters · opt-in **commands from the mesh** (#156 phase 2): `!`-texts from allowlisted nodes run through the viewer-chat gate and the receive-only `.remoteClient` tuning source (`!freq` `!mode` `!band` `!zoom` plus read-only `!smeter` `!status` `!decodes` `!help`), every transmit word refused with a reply, nothing while armed or keyed, broadcast texts ignored unless opted in, replies on the alerts token bucket, counted and logged · opt-in **Ask the Crab by mesh**: direct questions from listed nodes answered in one text from nine receiver reports, with no tuning, transmit, settings, files or station location, rate-limited · **mesh nodes as station devices**: battery, voltage, temperature, humidity, pressure, rain, SNR, hops and last-heard with per-reading age and a STALE chip under Station Devices, display only (no interlock coupling) · nothing reaches the HF transmitter |
| Virtual camera | **HermitSDR Camera** (#147): an embedded macOS Camera Extension that OBS, Zoom, Meet, FaceTime and QuickTime select like a webcam · any HermitSDR window or a percentage crop of it (waterfall only), 1280 × 720 or 1920 × 1080 at 30 fps, letterboxed · activated only on the operator's click with the one-time System Settings approval, status and frame/drop counters in Station › Audio & Streaming › Virtual Camera · "No signal" card when nothing is published · video only ([guide](docs/VirtualCamera.md)) |
| Platform | macOS 15+, Apple silicon only |

## The story so far

**Transmit era.** The full TX audio rack, the complete ANAN feature set
— antenna matrix, ADC dither/random, 768/1536 kHz rates, a 0–61.44 MHz
wideband bandscope, **dual-ADC diversity receive** — a 16-sound
roger-beep portfolio (sorry), a 19-effect voice-FX shelf from plate
reverb to a true Bode frequency shifter (also sorry), the TX diagnostics
window, and the broadcast-processing generation: true-peak lookahead
limiter, phase rotator, gate/de-esser, CESSB, multiband compression, an
Optimod-style AM profile with +125% positive peaks, a two-tone IMD
source, and a live audio-chain map with snap-in rack units.

**Decoder era.** A shared decoder-session layer with an activity window,
fourteen SSTV modes with slant/phase correction, configurable RTTY with
bounded AFC, WEFAX profiles with image recovery, 2G-ALE monitoring,
decoder-event replay through the RF time machine with IQ excerpt export,
the optional Discord integration, and uninstall-proof settings.

**AM broadcast arc.** A TX program file player, the NRSC air chain
(pre-emphasis, RX de-emphasis, platform AGC, 5-band compression,
adjustable positive peaks), **C-QUAM AM stereo** — receive with a
pilot-driven STEREO lamp, and a transmit encoder whose matched
difference chain holds real channel separation through the full
broadcast processing stack (hardware-validated at 35/32 dB L/R) — a
7-band RX graphic EQ, tuning-knob support, and repeated full-codebase
performance sweeps.

**The GPU generation.** An 8192-bin fluid waterfall with a Metal post
chain — phosphor persistence, dual-scale bloom, EDR output brighter than
SDR white on XDR panels, seventeen palettes including two that evolve
with wall time, a 3D heightfield mode with a live-aurora sky driven by
the real planetary K-index, CRT glass, a liquid boundary ribbon, and an
arcade sprite layer (fireworks, achievements, a koi that swims through
the data, and friends). Plus **OmniSkimmer**: a Metal polyphase
channelizer that decodes every CW signal across the whole sampled span
at once.

**Instruments & integrations.** A finely-detailed analog taut-band
multimeter, the GPU TX meters with a phosphor modulation scope, a
lightning-static watch that reads storms off the noise blanker's impulse
detector, DX cluster spotting (multiple nodes at once, waterfall labels,
a Times Square ticker), LoTW user badges + TQSL sign-and-upload, two
visual **skins** (the warm analog "Hermit" look and a flat SmartSDR-style
"Flux Radio"), and a notarized self-updating distribution.

**The operator era** *(current)*. Everything a transmitter control app
owes its operator: a single authoritative **TX coordinator** every key
source passes through (UI, CAT, keyboard, hardware — typed policy,
ownership, latched protection trips), per-radio **calibration catalogs**
with guided power/PA-current fitting against external DC ground truth,
board/firmware **radio profiles** that keep unknown hardware
receive-only, **keyboard CW** and Hamlib CAT Morse through a
sample-clock keyer (live-validated), FM/NFM/DSB with CTCSS, ANAN
**PureSignal** feedback capture and PA characterization with a gated
predistortion trial, a validated end-to-end **WSJT-X FT8** contract,
the **Media Deck** soundboard, **Stream Deck** setup, a software **TX
latency map**, a **Digital Mode Check** doctor, the **Hi-Fi SSB profile
laboratory**, the **Band DVR**, and the **Super Skimmer**.

## Highlights

- **Two radio families, one app**: dual-protocol discovery lists P1
  (HL2/SquareSDR) and P2 (ANAN/Orion-class) radios side by side. The P2
  stack does discovery, streaming at up to **1536 kHz**, NCO phase-word
  tuning, Alex band-pass/low-pass control, an RX antenna matrix
  (ANT1/2/3, EXT1, XVTR, bypass — per-band memory), ADC dither/random,
  the hardware step attenuator, persistent **radio network
  configuration** (static IP or DHCP, written to the radio from the
  connect sheet), and **transmit** — validated live: TX to a
  **selectable ANT1/2/3** jack (the RX routing can never steer the PA),
  drive mapped to the measured PA compression knee, calibrated power/SWR
  metering, and hardware protections (SWR trip, rear-panel TX INHIBIT)
  riding the ANAN's 1 ms TX telemetry.
- **TX safety as architecture**: every key request — click, CAT, CW
  paddle, hardware — flows through one pure, exhaustively-tested
  coordinator with typed refusals, per-source ownership, and protection
  trips that latch until you disarm. Radio profiles resolve board +
  firmware before any PA command is allowed; unknown hardware is
  receive-only. Nothing keys without an explicit ARM, ever.
- **Wideband bandscope** (P2): the entire 0–61.44 MHz raw-ADC spectrum
  in its own window — click to tune, band shading, doubles as a live
  view of the Alex preselector relays.
- **Demodulation**: USB / LSB / CW / AM / SAM (synchronous AM with a
  carrier-tracking PLL) / **FM and narrow FM** (with CTCSS encode and
  decode) / **DSB**, 48–384 kHz spans on P1 and up to 1536 kHz on P2.
- **Sub-receiver**: a second hardware NCO slice (RX2) on VFO B with its
  own panadapter window — split/pileup listening, audio summed with its
  own level. VFO A/B swap, SPLIT, RIT/XIT.
- **Diversity receive** (P2): both of the Orion's phase-synchronous ADCs
  on one frequency, combined as A + w·B with a Thetis-style polar
  steering pad (drag radius = gain, angle = phase) — null local noise
  with a second antenna.
- **Super Skimmer** (P2): the Orion's four spare DDC receivers parked on
  the FT8 sub-bands of **four different bands at once**, each with its
  own decode chain — an all-band spot firehose from your own antenna,
  feeding PSKReporter and the heard map with each monitor's true
  frequency. Receive-only by construction, suspended automatically while
  diversity or PureSignal needs the hardware.
- **Band DVR**: continuous, disk-backed recording of the *entire sampled
  span* with a hard byte budget (2/8/32 GiB by resource preset, oldest
  segments pruned first). A wall-clock timeline in Radio ▸ Band DVR shows
  everything on the shelf — click any moment and it replays through the
  production chain exactly as live: re-tune, re-mode, re-decode the past.
- **RF time machine**: the last 3 minutes of the whole span buffered in
  RAM. Rewind by slider or **⌥-click a waterfall row**, re-tune/re-filter
  the past, replay decoder events from their bookmarks, and export any
  window as a replayable IQ excerpt.
- **Decoders**: in-process **FT8 and FT4** (callsign spots on the
  waterfall + decode panel + ADIF stations-heard export + PSKReporter
  uploads), **SSTV** (14 modes across Martin/Scottie/Robot/PD with
  slant-phase correction), **weather fax** (four IOC/LPM profiles with
  image recovery), **CW**, **configurable RTTY**, and a **2G-ALE
  monitor**. All report through a shared session layer (Decoder Activity
  window) and bookmark themselves into the time machine.
- **CW transmit**: keyboard paddles or Hamlib CAT `send_morse` drive a
  deterministic sample-clock keyer through the TX coordinator — shared
  RF/sidetone envelope, watchdog-guarded, live-validated on the air side
  of a dummy load.
- **Channel filter**: 513-tap complex bandpass run as 1024-point FFT
  overlap-save convolution — −120 dB stopbands, ~100 Hz skirts,
  continuously variable width, independent IF-shift, all click-free while
  you drag.
- **Noise tools**: impulse blanker, spectral-gate NR, **RNNoise ML noise
  reduction** (recurrent network, <1% CPU; press **N** to A/B by ear),
  manual + LMS auto-notch, calibrated squelch, overload auto-mute,
  two-band RX EQ.
- **Panadapter**: Metal waterfall + spectrum, GPU zoom ×1–×8,
  pan-over-span without retuning, averaging modes, adjustable speed, peak
  hold, and an audio-passband mini-waterfall (23 Hz/bin) for precise
  CW/digital placement.
- **Transmit**: 48 kHz mic → profile bandpass → 3-band EQ → compressor →
  voice FX → Hilbert-pair SSB modulator (≥40 dB image suppression) or
  full-carrier AM → per-protocol IQ. Pixel-art TX console with ARM/PTT
  interlocks, TUNE tone, drive, mic meter, live telemetry (PA current,
  watts, FWD/REV, SWR), and a **roger beep** picker — classic plus 14
  deliberately weird ones. CAT PTT keys it from WSJT-X, still behind ARM.
  It never keys without an explicit ARM.
- **Digital modes, properly plumbed**: a processor-enforced **Digital
  TX profile** (voice processing hard-bypassed, channel filters and the
  safety limiter always in charge), a **Digital Mode Check** doctor that
  names exactly what's misconfigured before you key, a validated
  **WSJT-X** CAT + PTT + audio contract, and a read-only **TX Latency
  Map** that itemizes every software delay from microphone to
  packetizer with provenance labels.
- **Per-radio calibration**: a versioned catalog keyed to the physical
  radio + firmware. **PWR CAL** promotes your wattmeter's reading to
  operator-measured truth; **CAL PROFILE** fits the full power and
  PA-current models from guided measurement points (the reference ANAN's
  current detector is fitted against external DC clamp measurements) and
  exports the evidence as CSV/JSON.
- **PureSignal** (ANAN): synchronous PA-feedback capture, delay/gain/
  AM–AM/AM–PM characterization with credible two-tone IMD readings, and
  a strictly-gated memoryless predistortion trial that hard-bypasses
  itself unless the feedback actually improves.
- **TX program source**: Microphone, **Audio file**, or the **Media
  Deck** — a soundboard of local clips and web audio with groups,
  fades, keyboard shortcuts, VoiceOver support, and interlocked routing;
  the file player streams any WAV/AIFF/MP3/AAC/FLAC into the TX chain at
  real-time pace.
- **TX audio rack**: any input device (hot-swaps while armed, with a
  channel picker for multichannel interfaces); fourteen voicing profiles
  from DX SSB and Contest to ESSB Wide, Hi-Fi AM, and the Optimod/NRSC AM
  air chains; an eight-band ±12 dB transmit EQ; **custom profiles** that
  snapshot voicing + EQ + FX under your own name; and the **Hi-Fi SSB
  Profile Laboratory** — record one voice passage, hear two candidate
  profiles loudness-matched A/B through the real chain, with objective
  spectrum/dynamics measurements.
- **Voice effects**: nineteen with an intensity slider — the classic
  shelf (doubler, slap, echo, chorus, room/hall/plate reverb) plus the
  weird ones (Jet Flanger, Phaser, Space Echo, Dalek, Chipmunk, a true
  Bode frequency-shifter Alien, 8-Bit). All causal, zero added latency,
  with an automatic post-FX bandpass so nothing leaves the channel.
- **TX Meters**: a floating diagnostics window — a scrolling
  **modulation scope** with a target zone and a mic-technique coach
  (two-tone tests trace the actual wire IQ); MIC CLIP / FLAT TOP /
  OVERDRIVE / UNDERRUN lamps; the full gain-staging meter rack plus
  PWR / SWR bars and PA temperature/current.
- **Broadcast-grade TX processing**: true-peak lookahead limiter + phase
  rotator + post-limiter band cleanup (always on); optional noise gate,
  de-esser, multiband compression, and **CESSB** controlled-envelope SSB;
  an **Optimod AM Broadcast** profile with +125% positive peaks; a
  **2 TONE** IMD test source; and a live **TX Audio Chain** stage map
  hosting snap-in rack units (Tilt / Warmth / Exciter / Leveler /
  Density).
- **The GPU display**: an 8192-bin FFT waterfall with buttery sub-row
  scrolling and a full Metal post chain — phosphor persistence,
  dual-scale bloom, chromatic aberration, vignette, film-grain **CRT
  Glass** — plus true EDR (hot carriers render *brighter than SDR white*
  on XDR panels), seventeen palettes (two computed live in the shader), a
  **3D heightfield mode** with a draggable camera and a starfield-aurora
  sky that follows the **real planetary K-index**, and an optional
  **Arcade FX** layer (S-meter floaters, prefix fireworks, achievements
  with a trophy case, a koi that swims *through* the data, a rotating
  cast of critters — press **A** to toggle it). Two **skins** restyle the
  chrome and metering: the warm analog **Hermit** look, or a flat,
  SmartSDR-inspired **Flux Radio**.
- **OmniSkimmer**: a Metal compute polyphase filter bank splits the whole
  sampled span into ~375 Hz channels (4096 at 1536 kHz) and a per-signal
  decoder fleet tracks and reads every CW — and probe-qualified RTTY —
  signal at once: per-signal WPM and confidence, green labels with SNR
  health bars, click to tune.
- **RF Vision**: a resource-budgeted signal classifier watches the
  waterfall for CW / FSK / FT8-shaped activity — click a detection to
  tune it, route it to the right decoder, rewind to its first
  appearance, or pin and export it.
- **Ask The Crab**: an optional assistant with on-device and explicitly configured
  provider options, plus radio tools: tune, set
  modes and filters, identify signals, look up schedules and DXCC
  standings, watch for band openings, run an active multi-band **Band
  Scout** sweep and offer ranked tune-tos, and — in OAuth YouTube Live
  sessions — answer viewer questions from chat behind a strict
  reporting-only boundary (viewers can ask what's on the waterfall; they
  can never tune, change settings, or reach TX).
- **Streaming**: optional built-in **YouTube Live** integration — RTMP
  session management, live captions from the decoder fleet, and the
  co-host above — plus Discord voice streaming of the speaker mix.
- **Instruments**: the header S-meter is a Metal shader (LED segments,
  analog ballistics, EDR comet head, boost flames past S9);
  Transmit ▸ Measurements & Checks ▸ **Analog Multimeter** is a finely-drawn taut-band meter with a
  spring-physics needle, peak-drag pointer, and six functions on a rotary
  knob; a **Performance Budget** window shows the app's live memory/GPU
  plan and lets you pick Conservative / Balanced / Maximum.
- **Spotting**: a telnet **DX cluster** client that monitors multiple
  nodes at once (human clusters and RBN skimmer feeds), merges and
  dedupes spots, labels them on the waterfall, and optionally crawls them
  across the bottom as a **Times Square ticker**. **LoTW** integration
  badges spotted calls that upload to Logbook of The World and
  sign-and-uploads any ADIF log through TrustedQSL. A live **Kp chip**
  calls the propagation weather.
- **Advisories**: a lightning-static watch counts broadband impulse
  crashes off the noise blanker's always-on detector — sustained storm
  rates raise a dismissable warning (and an airplane towing a banner,
  because this app is what it is).
- **Integration**: hamlib NET rigctl CAT server on TCP 4532
  (WSJT-X-ready), selectable audio output (BlackHole-friendly),
  PSKReporter uploads, **Stream Deck** offline setup with a rendered
  MK.2 tile preview, tuning-knob devices, and a seven-segment UTC clock.
- **Performance**: the whole RX chain costs ≈0.7% of one core at 384 kHz;
  audio crosses to CoreAudio through a lock-free ring; the GPU owns
  everything per-pixel; and the app holds a formal real-time contract —
  per-boundary cadences, deadlines, and overload behavior, verified by a
  30-scenario benchmark on Apple M4 Pro.

## Technology

For the technically curious — what's actually under the shell:

- **Native everything.** Swift 6 (strict concurrency), SwiftUI chrome,
  Metal for every per-pixel and per-channel job (waterfall, post chain,
  3D mode, polyphase channelizers, S-meter), Accelerate/vDSP for the
  per-sample DSP. No Electron, no Python, no runtime downloads.
- **Two wire protocols, implemented from the spec.** openHPSDR
  Protocol 1 (EP2/EP6 framing, register rotation, sample-count-paced
  pacing) and Protocol 2 (per-DDC UDP streams, NCO phase words,
  high-priority C&C at 10 Hz, DUC IQ at 800 packets/s) — both written
  against the published specs and cross-checked against reference
  implementations, with the firmware quirks documented and pinned by
  tests.
- **A real DSP chain.** Complex mixing, FIR decimation cascades, a
  513-tap FFT overlap-save channel filter with −120 dB stopbands,
  WCPAGC-style AGC, spectral-gate and RNNoise neural noise reduction
  (vendored, BSD-3), carrier-PLL synchronous AM, C-QUAM stereo
  matrix decode/encode, CTCSS, and Hilbert-pair SSB with CESSB envelope
  control on transmit.
- **FT8 the honest way.** The vendored ft8_lib (MIT) provides LDPC(174,91)
  + CRC-14 decode; slot scheduling is wall-clock disciplined; spots ride
  IPFIX to PSKReporter.
- **Deterministic transmit.** One pure TX coordinator state machine
  (11 events × 6 states, exhaustively tested), a sample-clock CW keyer,
  fixed-capacity lock-free queues on every real-time boundary, and a
  release benchmark that fails the build if percentile timings or
  allocator growth regress.
- **Memory that behaves.** The 180 s IQ history lives in one page-backed
  mmap that degrades gracefully under memory pressure; the Band DVR
  prunes itself to a byte budget; Metal textures resize on allocation
  failure. The Performance Budget window shows you the plan.
- **Tested like it matters.** 1,090 package tests (two intentional fixture skips)
  run on every push — DSP math, protocol framing against a deterministic virtual radio
  (drop/duplicate/reorder/truncate/stall faults), decoder fixtures for
  every supported mode, concurrency stress under sanitizers, and a
  docs-consistency gate that fails the build if this capability table
  drifts from the code.
- **Distribution you can verify.** Developer ID signed, Apple-notarized,
  stapled (app inside the ZIP, and disk image), SHA-256 manifests on every
  release, and a self-updater that re-verifies signature + notarization
  before replacing anything.
- **Privacy-respecting by design.** On-device AI and explicitly configured
  providers, opt-in integrations, secrets in the Keychain, and an anonymous daily ping you can turn off (see Privacy below).

## Using it

| Action | How |
|---|---|
| Tune | Click the waterfall (SSB lands the passband on the click), scroll, arrows, drag the red VFO marker (10 Hz), spin the flywheel under the dial, or scrub the readout digits |
| Tune step | Step menu in the tuning row (10–500 Hz or Auto); ⇧ = ÷5 fine, ⌥ = ×10 coarse |
| Decoders | FT8 / SSTV / FAX / CW / RTTY toggles under the mode picker — each opens its window |
| VFO B / split / sub-RX | VFO cluster: A⇄B, SPL, SUB (own panadapter window), RIT popover |
| Enter frequency | Double-click the VFO readout, type MHz |
| Notch a tone | Right-click it on the waterfall or the audio mini-waterfall |
| Rewind time | Clock button (slider) or ⌥-click a waterfall history row |
| Record | Header buttons: raw IQ (`.hiq`) and demod audio (WAV); replay from the connect sheet |
| Band DVR | **Radio ▸ Band DVR**: record toggle, wall-clock timeline (click = replay that moment), budget + shelf accounting |
| Super Skimmer | **Decode ▸ Super Skimmer** (ANAN): pick up to four bands, watch the per-band decode rates and spot feed |
| Band jump / step | Band menu (per-band memory), ◀/▶ 1–100 kHz grid steps |
| Noise / squelch / AGC / EQ | DSP popover; press **N** over the panadapter to cycle NR off/gate/ML |
| FM / CTCSS | DSP popover in FM/NFM: deviation, tone squelch, CTCSS encode |
| Display & skins | Palette icon: color schemes, Dynamic Underlays and their settings, marquee, 3D Waterfall, CRT Glass, Arcade FX (**A**), and skins |
| Transmit console | Pixel-art ACTIVATE TX CONTROLS banner (top center) |
| CW keying | TX Controls ▸ CW setup (keyboard paddles, WPM, sidetone); CAT `send_morse` works too |
| TX meters / mod scope | Gauge button in the TX Controls header |
| Media Deck | **Station ▸ Audio & Streaming ▸ Media Deck**: pads, groups, shortcuts; route behind the interlocks |
| Diversity RX | Gear popover (P2 only): enable + polar steering pad |
| CAT / audio / station | **HermitSDR ▸ Settings… (⌘,)** or gear button; output device stays in the control bar |
| CW skimmer | **SKIM** toggle in the decoder row; panel button beside it |
| RF Vision | **VISION** toggle: classified detections with click-to-tune/decode/rewind/pin |
| DX cluster / LoTW | **Log** menu (clusters, ticker toggle, LoTW badges + TQSL upload) |
| YouTube / Discord | **Station ▸ Audio & Streaming** menu (stream setup, captions, co-host; Discord bot + voice) |
| Instruments | **Radio**, **Transmit**, **Decode**, **Log** and **Station** menus; Multimeter retains ⌘⇧M |
| Feature visibility | **Station ▸ Features… (⌘⇧F)** or Settings → Features… |
| Logbook / awards / globe | **Log ▸ QSO Log**, then Awards… or World & radar… |
| Antennas (ANAN) | RX/TX chips in the header — glance for the live jacks, click to switch |
| Ask The Crab | Crab button in the header — or just ask it to find you something to listen to |
| Check for updates | **HermitSDR** menu ▸ Check for Updates… |

## Keyboard shortcuts

Bindings are remappable under the ⌨ mapping table in Settings. Defaults
include **Space** (push-to-talk hold), **N** (cycle noise reduction),
**A** (toggle the Arcade FX animations), **V** (swap VFO A/B),
**= / −** (zoom), **B** (bookmark the current frequency), and **Esc**
(mute). CW paddles ride the keyboard from the CW setup panel.

## Troubleshooting

- **No radios found** — check the **Local Network** permission, or an
  access point blocking broadcast: use the manual IP field in the connect
  sheet.
- **Choppy audio at 384 kHz** — watch `seq err` in the status bar; busy
  Wi-Fi drops UDP packets. Use Ethernet or a lower sample rate.
- **FT8 decodes but no PSKReporter spots** — set your callsign + grid in
  the gear popover; uploads go out every ~5 minutes.
- **S-meter reads high or low** — it's antenna-referenced via LNA/ATT;
  trim it against a known source with
  `defaults write com.hermitsdr.app sMeterCalOffsetDb <dB>`.
- **ANAN watts look wrong** — run PWR CAL against a real wattmeter, or a
  full CAL PROFILE fitting session; calibration is stored per physical
  radio + firmware.
- **No TX mic level on a multichannel interface** — check the **Ch**
  picker next to the mic device (XLR 1 = Ch 1). macOS offers no safe
  automatic downmix for layout-less multichannel devices, so HermitSDR
  captures exactly one channel by design.
- **Hermes-Lite 2 shows as receive-only** — update to gateware 68 or
  newer; older gateware (and unrecognized boards generally) are kept
  receive-only on purpose.

## Build lifecycle

Development builds expire: 30 days after its release date a build stops
**transmitting** and runs receive-only, asking you to download the
current one; at 90 days it stops entirely. This is a transmitter control
app under active development, and stale builds can carry known TX
defects onto the air — but a stale build should never take your
*receiver* away mid-net, so it doesn't. Your settings, logs, and
recordings are never touched by an update.

## Privacy

HermitSDR sends one anonymous usage ping per day (turn it off in
**Settings ▸ Privacy**): a random install ID, the app version, the macOS
version, and the CPU type — nothing else, ever. The receiving server
additionally records the connection's IP address, as every web server
does, and derives a coarse country from it locally; no third-party
analytics are involved. No callsigns, frequencies, audio, or radio data
ever leave your Mac unless you enable an integration that exists to send
them (PSKReporter spotting, DX cluster posting, LoTW upload, Discord,
YouTube Live) — each is off by default and scoped to exactly its job.
Ask The Crab can use on-device or explicitly configured providers; selected
cloud providers receive submitted prompts/audio. The "Check for Updates" feature
contacts GitHub to read the public releases list — the same data this
page shows.

**Provide Feedback** sends only after an explicit Send action when server
availability is enabled. The report contains the category, subject and message,
plus optional contact email and app/macOS versions. It carries no telemetry
identifier, radio data, callsign, frequency, audio or logs. Failed sends retain
one private local outbox copy for manual retry or discard; there are no automatic
background retries. Delivery remains unavailable until server deployment.

## What's next

On-air work is operator-gated, not code-gated: the first on-air QSO,
with the **native FT8 transmit engine** implemented, live multi-band validation
of the Super Skimmer, a two-antenna diversity null test, and ear/eye acceptance for the newest decoders. On
the feature side: PureSignal predistortion beyond the gated trial,
physical Stream Deck hardware, the experimental lab modes on the CASCADE
modem, and whatever GPU eye-candy strikes the mood.

---

Built by **WU1T**. Questions and bug reports are welcome on the
[issue tracker](../../issues).

> **A note on the "Source code" links under each release:** GitHub adds
> those automatically and provides no way to remove them. Here they are
> **intentionally empty** — every release tag points at an empty commit.
> HermitSDR's source code is not published; the real downloads are the
> notarized `.dmg` / `.zip` app assets above them.
