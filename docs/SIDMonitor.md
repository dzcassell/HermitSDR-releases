# SID Monitor

*Decode ▸ Signal Analysis ▸ SID Monitor.* Issue #740. Receive only.

The big military transmitters between about 16 and 60 kHz (VLF) are on the
air around the clock, and their signals travel thousands of kilometres
between the ground and the lowest layer of the ionosphere. When a solar
flare's X-rays reach the daylit side of the Earth, that layer changes
within minutes and the received level of those transmitters steps up or
down, then recovers over the next half hour or so. That is a *sudden
ionospheric disturbance* (SID). Following the level of several stations
through the day, beside the X-ray flux measured by the GOES satellites,
makes a flare's signature recognisable.

This window does the following. It does not tune the radio, change its
mode or send it any command: it reads the samples the radio is already
delivering and the X-ray flux the Space Weather window has already
fetched.

**State of testing.** Everything below has been tested on signals and
days generated inside the test suite: carriers of known level, noise,
steps, drifts, bursts, breaks, flux curves. It has not been run on a real
VLF signal, it has never seen a real flare, and the window has not been
looked at on a screen by the person who wrote it. Read its candidates as
an instrument still to be checked.

## What you need

- **A receiver that samples VLF.** Most radios here do not tune down to
  20 kHz well, or at all. What works: a radio with a direct-sampling input
  that reaches VLF (an ANAN, a Hermes-Lite 2 or a NetSDR, depending on its
  front-end filters), or an upconverter in front of the radio. With an
  upconverter, set up a transverter profile with its offset
  (`docs/Transverters.md`): the monitor then looks for each station where
  the converter puts it.
- **An antenna that hears VLF.** An ordinary HF antenna hears very little
  there. A loop of many turns or a long wire with a preamplifier is what
  people use; that part is yours to build.
- **Your grid square** in the station settings. Sunrise, sunset and the
  daylight test come from it. Without one, nothing is flagged.
- **A span that contains the stations.** For example a 48 kHz span
  centred near 24 kHz holds NAA (24.0), NLK (24.8), NML (25.2) and NPM
  (21.4). The window never moves the span: a station outside it is shown
  as "outside the span" and is not measured.

## Using it

1. Put the span where the stations are, with the radio's own controls.
   Where the dial is inside that span, which mode it is in and what you
   are listening to do not matter.
2. Choose up to eight stations. **Add Station** lists well-known
   transmitters; or type a call sign and a frequency in kHz and press
   **Add**. The four chosen at first are NAA, NLK, NML and NPM.
3. Turn **Measure** on. Each station inside the span shows its level, once
   a second.
4. Leave it running. The chart fills in through the UTC day.

If Measure is on when HermitSDR closes, measuring starts again by itself
the next time a radio is connected and receiving, and the window and a
notice say so (**Do Not Resume** stops that). A settings backup neither
carries nor restores the switch.

## What is measured

- For each station, the samples of the whole span are shifted so the
  station's frequency sits at zero and summed under a Hann window whose
  noise bandwidth is the **Channel** width (25 to 1000 Hz, 100 Hz at
  first). About one second of those sums is averaged, as power, into one
  reading. A steady carrier at full scale reads 0 dB relative to full
  scale.
- A channel is measured only when all of it lies in the middle nine tenths
  of the span, clear of the roll-off at the edges.
- The readings are averaged, again as power, into 15-second slots. A slot
  is kept when at least five seconds of it were measured. The chart, the
  day file and the CSV hold those slots.
- The unit is **dBm** when the radio has a level calibration (the same
  one the S-meter uses) and **dBFS** when it has none. Either way the
  numbers are **relative**: the antenna, the preamplifier and the
  converter are unknown to the app, so a level says how the signal
  changed, not how strong the field is. A transmitter that is keyed
  (most VLF stations send 200-baud MSK) is wider than a narrow channel,
  which then reads it a few dB low, always by the same amount.
- Nothing is measured while the transmitter is keyed.
- A retune, a different sample rate, a change of the level calibration
  (which follows the attenuator and preamp), a change of Channel width or
  of the station list, and a key-down each start a new stretch of the day.
  The detector never compares a level after such a change with a level
  before it.

## The chart

One time axis, 00 to 24 UTC, for the day shown (**‹ ›** steps through the
days kept; **Today** follows the current day past midnight).

- **Upper part:** one line a station, in the colour of its row.
- **Shaded:** night at your grid square, with *sunrise* and *sunset*
  marked. Each station's row also gives the sunrise and sunset at the
  middle of the path between that station and you, because that is roughly
  where the signal meets the ionosphere.
- **Lower part:** the GOES long-channel (0.1 to 0.8 nm) X-ray flux on a
  logarithmic axis from A to X class, and the class of each flare NOAA has
  listed, at its peak.
- **Dashed vertical line:** a candidate.

The strips under the plot show daylight at each known path midpoint on
the same UTC axis. **Stack days** adds available charts from the three
preceding UTC dates. Compare times by lining up the hour marks. Read the
level scale on each chart separately. Candidate markers belong to the
selected day. CSV previews and playback stay separate from stored days.

**Where the X-ray flux comes from.** The Space Weather window
(`docs/SpaceWeather.md`) fetches NOAA's public GOES products at launch and
then once an hour. The SID Monitor reuses what that fetch brought and
makes no request of its own. The flux for the last hour is therefore
usually missing until the next fetch, and a day measured while the Mac was
offline has none. Each day file keeps the flux as it was when the day was
measured, so an old day still shows it.

## Candidates

The list under the chart is deliberately hard to get onto, and everything
on it is a *candidate*, never a confirmed event.

A **step** is a station whose level moved by at least the **Step** size
(2 to 12 dB, 3 dB at first), and by at least four times its own recent
scatter, from the median of the twenty minutes before to the median of the
five minutes after, with four fifths of those five minutes clearly on the
new side; with no new stretch (see above) anywhere in those twenty-five
minutes; and with the sun at least 5° up at your grid square, at the
transmitter and at the middle of the path, both at the start of the twenty
minutes and at the end of the five. A station you typed in has no known
site, so only your own daylight is tested for it.

A **candidate** is:

- one step or more, with a rise of the X-ray flux at about the same time
  (within ten minutes before to twenty minutes after) to at least twice
  the median of the half hour before, and to class C1 or more; or
- while the flux for that time is not known yet: steps on two stations or
  more within ten minutes of each other. The line says "X-ray flux not
  known for this time".

When the flux is known and did not rise, there is no candidate, however
many stations stepped. A candidate raised before the flux arrived is taken
back when the flux turns out flat. The time given is good to a minute or
two.

With **Notify** on, a new candidate in what a live radio received in the
last hour shows one notice in the main window. Space Weather reads it
aloud if spoken alerts are enabled and the transmitter is disarmed.
Arming stops an announcement in progress.

For each potential step, the detector compares the same station, units
and UTC interval on the previous three days. Each comparison uses the
change between the 20-minute baseline and the next five minutes to cancel
fixed gain offsets. It ignores gaps with insufficient measurements,
changes of setup in that interval and days without adequate quiet GOES
coverage below C1. The step must differ from the median quiet change by
at least the selected threshold. Without a usable comparison, the ordinary
daylight, step and flux tests still apply.

What also makes steps, and will sometimes get through: a transmitter
switching off, on or to another frequency, local interference that starts
and stays, a preamplifier or converter that changes gain by itself, and an
antenna that moved. Two transmitters going off at the same moment while
the flux is not known yet is a candidate by these rules; it goes when the
flux arrives.

## A recording or Demo Mode

A recording played back through the app is measured and drawn like a live
radio, so the window can be tried without an antenna (in Demo Mode, add a
station by hand at a frequency inside the demo span). It is not the
antenna, though: its levels go to a day that exists only in memory, are
time-stamped with the clock of the moment they were played, are never
written to the day files, and never raise a notice.

## Files

- **Day files.** `sid_YYYY-MM-DD.json` in the app's support folder
  (`SIDMonitor`), written once a minute while measuring and when the app
  quits. The newest 60 days are kept; older ones are deleted. A file that
  cannot be read is set aside as `….json.unreadable` and the day starts
  empty.
- **Export CSV** writes the day shown to the exports folder (Settings ▸
  File Save Locations, `docs/FileSaveLocations.md`) as
  `sid-monitor_YYYY-MM-DD.csv`: a heading line, then one line per station
  for every measured 15-second slot, oldest first, lines ended CR LF:

  ```
  time_utc,station,khz,level,unit,xray_w_m2
  2026-06-21T17:00:00Z,NAA,24.000,-84.7,dBm,3.981e-07
  ```

  `time_utc` is the start of the slot. `xray_w_m2` is the flux of that
  minute as the chart shows it, empty when there is none.
- **Open CSV…** shows such a file as a day. It is only looked at: nothing
  is added to the days kept. The file does not carry the stations' sites,
  the flare list or the breaks, so a day opened this way can show
  different candidates from the day it was exported from.

Nothing is sent anywhere.

## The built-in stations

Call signs, frequencies, sites and coordinates are as given in Wikipedia's
"List of VLF transmitters" (read 2026-12-25): NAA 24.0, NLK 24.8, NML
25.2, NPM 21.4, NAU 40.75, NWC 19.8, GQD 22.1 and 19.58, DHO38 23.4, HWU
18.3 and 21.75, FTA 20.9, ICV 20.27, NSY 45.9, TBB 26.7, TFK 37.5, JXN
16.4, JJI 22.2 and VTX 17.0 kHz. These are military stations: they change
frequency, go off the air for maintenance (often weekly, for some hours)
and are not obliged to tell anyone. Treat the list as a starting point.

## What this first version does not do

- The short-channel X-ray flux and the proton flux are not drawn.
- No great-circle paths on a map.
- No automatic daily CSV: Export CSV writes the day you are looking at.
- Candidates do not add an entry to the crab watch list.
- Sunrise and sunset are for a level horizon with standard refraction
  (the textbook solar position of Meeus, "Astronomical Algorithms"),
  checked within two minutes against the US Naval Observatory's figures
  at four places and dates. Hills and buildings are not known to the app.
