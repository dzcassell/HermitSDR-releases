# Radiofax Schedules

HermitSDR bundles a worldwide marine radiofax schedule and uses it in three
places: the **Radiofax Schedules** window (Decode menu) with its timed
capture, the directory and dial check inside the **Weather Fax** window, and
the crab's named-station fax tune ("tune the Northwood fax"). All read the
same table and the same UTC clock. The WEFAX decoder itself is
described in `README.md` (capability table) and the Weather Fax window; this
document covers the schedule, the dial convention and the timed capture.
Satellite APT (137 MHz) is out of scope.

## Schedule data and credit

The table is HermitSDR's own transcription of the **NWS "Worldwide Marine
Radiofacsimile Broadcast Schedules"** (`rfax.pdf`, dated **March 7, 2025**,
https://weather.gov/marine/media/rfax.pdf), a U.S. Government document in the
public domain. Only stations and products that could be transcribed with
confidence from that document are included — 21 stations, 640 scheduled
charts:

| Region | Stations |
| --- | --- |
| Asia | JMH Tokyo, JFX Kagoshima, Pevek (148 kHz), HLL2 Seoul, HSW64 Bangkok, JJC Kyodo News, XSQ Guangzhou |
| South America | CBV Valparaíso, CBM Punta Arenas |
| North America | VCO Sydney NS, NOJ Kodiak, NMC Point Reyes, NMG New Orleans, NMF Boston |
| Pacific | VMC Charleville, VMW Wiluna, KVM70 Honolulu |
| Europe | SVJ4 Athens, RBW Murmansk, DDK Hamburg/Pinneberg, GYA Northwood |

Discontinued services the document still lists (Iqaluit, Resolute, Inuvik,
Wellington ZKLF) are not included. Each station carries the document's own
"information dated" line (Pevek's is from 1997, Seoul's from 2009), and the
window shows the document date in its footer. A row is a published schedule,
not a measurement: it says nothing about whether the signal is audible at your
antenna, and stations do change outlets without the document catching up
(Murmansk's notes are an example).

The data file is `HermitSDR/Resources/rfax-schedule.json`, written to be
refreshed by hand from a newer edition of the document:

```json
{"callsign": "NMF", "name": "Boston, Massachusetts, U.S.A.", "region": "North America",
 "lat": 42.09, "lon": -70.71, "informationDated": "2020-02-12", "format": "120/576",
 "outlets": [{"kHz": 4235, "times": "0230-1039"}, {"kHz": 6340.5}, {"kHz": 9110}, {"kHz": 12750, "times": "1400-2239"}],
 "products": [
   {"t": "0230/1400", "p": "TEST PATTERN"},
   {"t": "0325/1525", "p": "SURFACE ANALYSIS (PART 1 NE ATLANTIC)", "v": "00/12", "a": "2"},
   {"t": "----/1443", "p": "PRODUCT NOTICE BULLETIN"}
 ]}
```

- `t` is the document's transmission-time column, one `HHMM` per daily
  transmission separated by `/`; dashes mean no transmission in that half of
  the day. `e` gives an explicit end where the document prints a range.
- `p` is the chart title; `v` the valid time; `a` the map area; `d` the days
  (EiBi-style tokens: `TuFr`, `Mo-Sa`, `Su`); `n` a note (seasonal, "in case of
  tropical cyclone"); `k` restricts a product to some of the station's outlets
  (Kagoshima lists products per frequency; the Charleville 11030 kHz Tasmania
  repeats); `f` overrides the station `format` (RPM/IOC) for one product.
- `outlets[].times` is the outlet's on-air window; `carrier: true` marks an
  outlet the document lists as a carrier frequency (Athens).
- `productsSameAs` copies another station's products (Wiluna = Charleville).
- `region` must be one of the five WMO groupings above.

**Refreshing without an app update:** a file at
`~/Library/Application Support/HermitSDR/rfax-schedule.json` (the Debug
build's own support folder for a Dev build) replaces the bundled table when it
parses; the window's footer says when the override is in use and **Reload**
re-reads it. Structural problems (not JSON, no stations, an unknown region)
make the parser throw and the override is ignored with the reason shown in
the footer. A product with an impossible clock (`2560`, `0975`), an outlet
with a non-finite or non-positive frequency, or an unparsable format is
dropped and counted — the same row-level rejection the EiBi store applies to
bad clocks (#231) — and the footer reports the count.

## Product windows

The document lists start times only. A product's window runs until the
station's next product starts, capped at **20 minutes** (the decoder's own
image cap; a 120 LPM / IOC 576 chart is about ten minutes), or until the
explicit end for the few ranges the document prints (Pevek's two-hour ice
broadcasts). Only products that share an outlet shorten each other, so
Kagoshima's per-frequency lists do not interfere. A window that crosses UTC
midnight (Honolulu's 2354 streamline) is on the air on both sides of it and
is judged against the day it started.

## The window (Decode → Images & Fax → Radiofax Schedules)

- **Search** — callsign, place, country, operator or chart title (`boston`,
  `gale warning`), or a number for a frequency in kHz matched within ±5 kHz of
  an outlet. **Region** and **Station** narrow the table.
- **Now / Next / All** — *Now* lists the charts on the air this minute;
  *Next* every chart, soonest start first, on-air rows (bold, `ON AIR`) at
  the top; *All* the whole table by station and time. *Capture only* keeps
  the ticked charts.
- **Outlets kHz** shows the station's outlets that carry the chart and are
  open at its start (not at the current minute — a 1400 row shows the 1400
  outlets); the recommended one is highlighted and **Dial MHz** is its USB
  dial. Click any outlet figure to tune that one instead.
- **km** is the great-circle distance from your station grid (Settings) to
  the transmitter; blank when the document gives no site (Kyodo News) or no
  grid is set.
- **Tune** / double-click / the context menu put the dial on the recommended
  outlet in **USB**. The table is a published document and lists the chart
  as it is, including days-of-week badges and the document's notes (ⓘ).

### Dial convention

The document lists **assigned** (centre) frequencies; a USB receiver dials
**1.9 kHz below** so the fax black/white tones land on 1500/2300 Hz, which is
what the WEFAX decoder expects. That is the same offset the crab's
named-station tune has used since 2026-09-15, pinned by test against the
`UtilityStation` table. Athens (SVJ4) is the one station the document lists
as carrier frequencies; its outlets are flagged and dial on the listed figure.
Bangkok's single outlet *may* be a carrier frequency according to the
document; the station note says so and the row dials the assigned convention.

### Outlet choice

Among the outlets open at the chart's start: a listener within ~700 km of
the transmitter gets the lowest usable outlet (the high ones are inside the
skip zone — measured from FN42 on 2026-09-15: NMF 9110 kHz was noise, 6340.5
kHz painted the chart at S9+27); otherwise night (before 1200 UTC) prefers
the second-lowest and day the second-highest of three or more, the extreme
otherwise. Click another outlet figure when propagation disagrees.

## In the Weather Fax window

The Weather Fax window carries a short form of the same schedule above the
chart, so a station can be found and tuned without leaving the decoder. It
adds no frequency data of its own: every figure comes from the table above
through the same tune path as the schedule window.

- **Stations** shows or hides a list of the charts on the air now (`ON AIR`)
  followed by the ones starting next, with the UTC start, the time until it
  starts, the station, the chart title and the USB dial of the recommended
  outlet. With a station grid set, the nearer transmitter lists first among
  charts that are on the air together or start in the same minute. **Tune**
  on a row sets USB and the dial for that outlet and selects the decoder
  profile matching the chart's RPM/IOC when a preset exists (the profile is
  left alone otherwise). The shown / hidden choice is remembered
  (`wefax.directoryShown`). The list holds up to seven rows before it
  scrolls, three while a chart is on screen.
- **Frequencies** opens a list of all stations with every outlet: the listed
  frequency, its USB dial, and the outlet's on-air window where the document
  gives one. Each station is a heading, marked "on the air now" when one of
  its charts is on the air. Type in the search field to narrow the list by
  station name, callsign or frequency; the arrow keys move through it and
  Return chooses. Choosing an outlet tunes it and selects the station's
  usual profile. (Until 2026-12-25 this was a menu with one submenu per
  station, and the submenus closed as the pointer moved into them: #771.)
- **Radiofax Schedules…** opens the full window described above. The button
  is hidden when that tool is hidden in Features.
- **DIAL** line: the dial in MHz, `USB` or `NOT USB`, and a comparison with
  the schedule. The dial is compared with the outlet last tuned from this
  window while it is within 3 kHz of that outlet's USB dial, otherwise with
  the nearest listed outlet within 3 kHz. Within 20 Hz reads *on frequency*;
  otherwise the line gives the signed difference (a dial left on the listed
  frequency reads `off by +1.90 kHz`) and **Fix dial** retunes. **Set USB**
  appears when the mode is not USB and no listed outlet is near. This is
  arithmetic on the dial against the published table, not a measurement of
  the signal.
- **State line**: the decoder's state in plain words (off, listening for a
  start tone, lining up the chart edge, receiving, chart saved), taken from
  the status line the decoder already publishes. While phasing or receiving,
  **IN BAND** shows the decoder's own figure for how much of the time the
  tone stayed between 1350 and 2450 Hz; a low figure during a chart points
  to the wrong sideband, a dial that is off, or a weak signal.

- **TONES** line (directly under DIAL): a measured tuning check. A strip of
  the audio band from 400 to 3400 Hz carries two grey marks where black
  (1500 Hz) and white (2300 Hz) belong and two coloured marks where the two
  fax tones were measured. Beside it: `on tune`, `tuned 35 Hz high` or
  `tuned 35 Hz low` (the dial, in USB), or `no tone reading`. When the dial
  is off, **Retune −35 Hz** (or `+`) moves the dial once by the measured
  amount, in whole hertz.

### The tuning measurement

Radiofax is frequency-shift facsimile: black is 1500 Hz and white 2300 Hz in
the USB audio, 400 Hz either side of 1900 Hz. A chart of lines on a white
background therefore dwells on two frequencies exactly 800 Hz apart. The
app averages the audio spectrum over about two seconds (1024-point frames
at 12 kHz, 11.7 Hz per bin), finds the peaks, and gives a reading only when
the two strongest are 800 ± 30 Hz apart, the weaker has at least 1 % of the
stronger's power, and no third peak reaches half the weaker one. The
reading is how far that pair sits from 1500 / 2300 Hz, weighted toward the
stronger tone. It does not depend on which of the two is black, and it
does not use the decoder's own discriminator, so it also reads a signal
that is too far off for the decoder to see a start tone (up to 1000 Hz
either way, as far as the receive filter passes the tones).

It gives **no reading** on:

- noise, silence, voice and other signals without two dominant tones;
- a single tone: a carrier, or a stretch of chart that is all white or all
  black. If there was a two-tone reading just before, and the one remaining
  tone is within 20 Hz of where it was measured, the last reading is kept
  (shown dimmed) for up to five minutes; otherwise it is dropped after
  about 1.4 s. A single tone is never used to make a new reading;
- the start and stop tones (black / white alternation at 300, 675 or
  450 Hz spreads the energy into a comb at that spacing, not two tones);
- a grey-scale picture with no solid black and white;
- the first second or so: a first reading needs three agreeing looks, and
  on generated charts took up to 9 s when the black share was small;
- about two seconds after any dial or mode change, and whenever the mode is
  not USB.

It **can be fooled** by any signal with two dominant tones 800 Hz apart;
nothing in the audio tells that from a fax.

`on tune` means within 25 Hz. The decoder maps 1500–2300 Hz onto grey
0–255, so an error of *f* Hz moves every grey level by *f*/800 of the range
and clips the end it moves toward: 25 Hz is 8 of 255 levels (3 %), which
does not show on a line chart, while 100 Hz is 32 levels and visibly greys
the white or lifts the black. Having read `on tune`, the label stays until
the error passes 30 Hz.

**Retune** is one correction per press. The dial move clears the reading,
so a second press does nothing until a new measurement arrives; nothing
follows the signal automatically and there is no hold-tune mode. It goes
through the same path as a click on a dial digit, so a locked dial refuses
it (the button is disabled and says why).

Measured on generated signals (`Tests/DSPTests/WEFAXTuneEstimatorTests.swift`):
offsets of ±20, ±100, ±400 and ±900 Hz at 30 dB and 6 dB signal-to-noise in
3 kHz all read within 4 Hz with the right sign; phasing lines read in
either polarity; noise, silence, single tones, voice-like audio, the three
alternation tones, a grey ramp and 850 Hz shift keying give nothing; a
two-minute chart that is pure white for 22 s of every 30 keeps one steady
reading; and the decoder's images and status lines are byte-for-byte the
same with the estimator on and off. **Not tested on a real transmission**:
the repository has no off-air radiofax recording, so how often a real chart
shows a clear black peak (isobars are thin lines) is unknown, as is the
behaviour under selective fading and multipath. Below about 6 dB the
reading comes and goes.

The estimator is `HermitSDR/DSP/WEFAXTuneEstimator.swift`; the decoder
feeds it the same audio and publishes changes at most 2.9 times a second.

Pure logic is in `HermitSDR/Integration/Radiofax/RFAXDirectory.swift`, pinned
by `Tests/DSPTests/RFAXDirectoryTests.swift` on the bundled file (station
list and dial rule, now / next split, countdown wording, dial comparison
including the two stations that share 17146.4 kHz, profile selection, and
the decoder-state wording against the decoder's own status lines). The view
is `HermitSDR/Views/WEFAXDirectoryPanel.swift`; its layout has not been
pinned by a test.

## Timed capture

Tick **Capture** on any chart (at most 32) and switch on **Timed capture** in
the footer. From then on, with or without the window open, on the chart's
published minute HermitSDR:

1. tunes the recommended outlet in USB;
2. selects the WEFAX profile matching the chart's RPM/IOC when one exists
   (`IOC 576 · 120 LPM`, `IOC 576 · 90 LPM`), remembering the profile it
   replaced;
3. enables the Weather Fax decoder if it was off (the decoder then waits for
   the start tone exactly as it does by hand);
4. at the chart's end calls the decoder's *Finish* (the chart in progress is
   saved as PNG through the normal path, with the usual metadata), disables
   the decoder again only if it was the one that enabled it, and restores the
   profile it replaced.

The toast over the waterfall, a line in the crab's feed and the decoder's
diagnostics (Decoder Activity) record each start and stop.

Rules, all pinned by `RFAXScheduleTests` with an injected clock:

- **Exactly once per occurrence.** Each (chart, UTC start) is recorded in a
  bounded in-memory fired map (entries older than two days pruned, 256 at
  most); ticking twice in the same minute or re-enabling inside the window
  cannot start it again. The map is not persisted: relaunching the app inside
  the three-minute grace is the one way an occurrence can start a second
  time. The next day's occurrence is new.
- **One capture at a time.** The decoder is single; two overlapping charts run
  in start order, the second starting in the tick that ends the first if its
  window is still inside the grace.
- **Late starts.** A start up to three minutes late (app launched late, Mac
  asleep) still happens — phasing is gone but the picture reads; later than
  that the occurrence is skipped.
- **Receive only.** A start is refused — and the occurrence consumed — while
  the transmitter is keyed, RF-hot or owned by any transmit program (native
  programs, CAT, Control API), or when no radio (live, replay or Demo) is
  connected. A refused start posts a toast and a decoder diagnostic; the
  capture never touches ARM, PTT or any TX surface.
- **Operator ownership.** Untick the chart or switch Timed capture off and a
  running capture stops at once (the chart so far is finished and saved). A
  decoder the operator had already enabled stays enabled afterwards.
- **Schedule changes.** Plans survive a schedule override that renames a
  chart only as orphans listed in the footer for removal; an orphan never
  starts.

The clock is a 60 s timer aligned one second past the UTC minute, so a 0325
chart starts at 03:25:01 at the latest. Plans and the master switch persist
in the app's defaults (`rfaxCapturePlans`, `rfaxTimedCapture`); the master
switch is off by default and is also readable by the crab as
`decode.rfaxTimedCapture`.

## The crab

`monitor_mode` with a station name ("Boston Coast Guard fax", "Northwood
fax", "Hamburg fax") resolves against the whole table (stations the document
gives a transmitter site for), picks the outlet for the UTC hour with the
listener-distance rule above, dials 1.9 kHz below in USB and switches the
decoder on — the same behaviour as before, now for every listed station.
The bundled five-station `UtilityStation` table remains the fallback when the
schedule file cannot be read, and the test suite checks it outlet for outlet
against the transcription.

## Tests

`Tests/DSPTests/RFAXScheduleTests.swift`: the bundled file parses with zero
rejected rows, 21 stations across the five regions, unique product ids and
capped windows; the five crab stations agree with the transcription; the
rejection fixture drops impossible clocks, negative frequencies, bad windows
and bad formats row by row while structural problems throw; product ends,
the −1.9 kHz dial, the Athens carrier flag, outlet windows and the outlet
recommendation; now/upcoming across UTC midnight and day tokens; and the
capture engine's exact-once start/stop, grace, handover, master-switch,
plan-removal and schedule-change behaviour with an injected clock.
