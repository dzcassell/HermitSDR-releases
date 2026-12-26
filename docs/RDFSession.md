# RDF session recorder — development

**Radio → External Radios & Field → RDF Session…** records where and how the tuned channel was measured.
It is a local field notebook, measurement map and replay viewer. It does not
identify a transmitter, separate co-channel signals, measure bearings, move the
receiver or propose a route. Bearings you take yourself, or import from a
KrakenSDR log, can be entered and are drawn with a crossing fix (see
[Bearings](#bearings)). Channel activity is not signal identity. An
optional **Transmitter estimate** shades where a path-loss model of the
strength points places the source; it is a model estimate, never a fix (see
[Transmitter estimate](#transmitter-estimate)).

Available from 2026.1120_001. GPS field operation and RF calibration remain
operator acceptance checks; the map displays sampled antenna positions.

Public operator guide: [How To RDF With HermitSDR](https://hermitsdr.com/support.html?article=how-to-rdf-with-hermitsdr).

## Start a session

1. Set the radio, antenna, filter and gain yourself. **Tune target** explicitly
   applies the selected receive frequency/mode through the existing RX controls;
   capture alone never tunes, connects, arms or keys a radio. Its receiver readout
   shows the current reported level and whether a fresh live meter is present.
2. Enter a name, target frequency in Hz and antenna/field notes. The target
   field initially follows the tuned frequency until filled. **Use current
   signal** selects the tuned channel for later snapshots without retuning it;
   each observation keeps a stable signal reference and its actual context.
3. Choose **Manual position**, **iPhone GPS**, **Bluetooth / serial GPS** or **TH-D75 GPS (USB)**, then **New session…** and
   choose a new `.hrdf` file. Existing files are refused rather than overwritten.
   Opening the window alone starts no recording or location sharing.
4. **Manual:** enter signed decimal latitude/longitude (north/east positive)
   and an uncertainty radius in meters. **Place pin** lets a map click fill the
   coordinates. **Sample here** confirms the antenna is at that position and
   saves exactly one observation. A manual pin is never sampled automatically
   while driving. Invalid coordinates cannot be captured. The initial setup
   and each changed setup need one second to settle.
5. **iPhone:** pair using **Radio → External Radios & Field → iPhone Location…** first. **Automatic ·
   signal on the air** is the default capture mode (see the signal hunt below);
   it stays as you chose it when you open a saved session. With **Sample here
   button**, position updates do not create measurements. Press Sample here when the chosen signal/speaker
   is audible. Optional **Continuous 1 Hz GPS** records once per second. It saves explicit quality flags during
   missing/stale GPS or receiver readings, instead of reusing an old position
   or inventing zero power. The phone can be in the car, but an antenna offset
   and GPS uncertainty still limit where a measurement was made.
6. Add a note for the next observation as needed. **Stop** closes the session;
   closing the window leaves an explicitly started session running. Stop ends
   RDF recording only; stop location sharing in the phone app separately when
   finished. Quitting the app stops capture; a pending final write may need prefix recovery,
   and samples still waiting for a slow disk (the window says so) are lost.

Positions and receiver data are written locally only after New session. The
session file contains sensitive location history. No upload or telemetry of
its contents is added. The optional **Apple Maps (online)** checkbox loads
Apple's map tiles for the viewed area; it starts off. The offline measurement
map works without network services or location permission on the Mac.

## What an observation means

Power is the receiver's existing **pre-AGC S-meter value**, including its current
calibration, applied RF gain and digital attenuation. It is channel power, not
the isolated power of a selected transmitter. It can include noise and every
signal sharing the filter. A strong point is not a transmitter location.

The noise floor reuses Signal History's panadapter percentile estimate, scaled
to the actual receive-filter width. It needs several rows to acquire and can
be biased by a crowded span or peak display averaging. Missing floor/SNR stays
unknown, not zero. SNR is reported channel power minus that estimate.

The timestamp is the Mac's **host observation time**, with monotonic elapsed
session time and meter age. The underlying meter integrates about 100 ms and
publishes about ten times a second; this is not sample-clock synchronized IQ
capture. A measurement uses the latest available iPhone fix with its original
capture timestamp and both wall/monotonic age. There is no interpolation or
claim of phase/timing precision suitable for TDOA.

Each observation retains:

- UTC observation time, monotonic elapsed time, sequence number and note;
- position source, coordinates, reported/entered uncertainty, fix capture time
  and age, plus altitude, speed and course when the phone supplies them;
- physical radio identity and calibration-profile provenance, reported dBm and
  raw dBFS, meter age, estimated floor and SNR;
- RF frequency including RIT/transverter mapping, mode, filter width/shift,
  sample rate, receive antenna, applied RF gain, attenuation, meter conversion
  offset and front-end/blanker/manual-notch context;
- setup group, exclusion flags, coarse channel-activity state and burst number.

The antenna field records the selected radio input; put physical antenna
placement/orientation details in field notes. Calibration provenance describes
the receiver profile, not proof that its S-meter was calibrated for this hunt.
Values should be checked against a known source before relying on absolute
power. The recorder does not calibrate the radio. Keep RF-anchored notches and other
unrecorded DSP/hardware settings fixed, or describe those changes in notes;
this first recorder does not capture every receive-chain control.

### Excluded evidence

Transmit/tail, ADC overload, setup settling, receiver replay/time shift, missing
or stale meter (>0.5 s), off-target frequency (>0.5 Hz), missing/stale phone
position (older than the saved policy: 3 s for new sessions, 10 s for legacy journals), uncertainty >50 m and a backwards wall-clock step are flagged.
SDRplay hardware AGC is excluded because it can change front-end gain; use
manual hardware gain for this first version. Reported power can remain in an
excluded row for diagnosis, but it cannot produce a colored usable map symbol.

Every changed receiver context starts a one-second settling period and, as a
rule, a new setup. Three things keep the setup they had, so the points already
on the map stay in view and the direction hint goes on: a change of RF gain or
attenuation that the dBm meter corrects for exactly, the same radio
reconnecting, and returning to settings used earlier in the session. Raw IF
levels are still kept apart when the gain changes. After moving the antenna,
enter a new setup label. The view follows the latest
setup independently for each receiver by default; explicitly choose **All setups** to inspect the combined
history. Filter widths, antennas or calibration changes can make groups
incomparable even when both report dBm.

"Active" uses a coarse 6 dB open / 3 dB close SNR threshold on qualified rows.
A gap/quality failure or a sampling pause over 2.5 seconds breaks the burst.
Unknown floor means unknown activity. One-second sampling can miss short bursts;
a burst number is only an energy grouping, never a transmitter fingerprint.

## Map, playback and export

The offline map fits the observations in a local geographic plot with a north
arrow and coordinate range. It contains no road/building data. Apple Maps adds
street context and normal pan/zoom, plus **Fit**. Turn off **Place pin** to
inspect measurements; the list also supplies accessible selection controls.
A purple draft pin has not been captured. Uncertainty is shown numerically;
the selected point also gets an uncertainty circle in Apple Maps.

With Strength overlay disabled, usable points use a fixed blue (−120 dBm) →
green (−75) → red (−30) scale;
excluded points are gray with ×. Missing/stale positions are not plotted. Route
lines break at gaps, long sampling pauses, source/setup changes and the dateline.
They join observation positions only, not a navigation route. The optional sample-centered strength overlay adds colored halos at measured
positions; it does not interpolate coverage or source probability.

The map draws at most 500 measurement symbols plus 500 overlay samples,
preserving endpoints, selection and each
bucket's strongest usable reading; the journal keeps every observation. The
list shows the newest 100 rows in the current replay/setup view. A selected
observation shows its original setup, power, quality, position and note.

**Open…** reads a stopped or recoverable session without starting a receiver or
GPS link. The slider and **Play history** reveal a prefix of its measurements
(five observations per second, not real-time audio or IQ). Playback changes the
map only; it cannot tune a radio. Setup filtering still applies during playback.

**Export CSV…** writes all recorded observations and flags, not merely the
sampled map symbols or current replay prefix. Unknown numeric fields are blank;
text is quoted and formula-like text is protected for spreadsheet use. The
journal itself and aliases of it cannot be selected as the CSV destination.

## Storage and threading

The `.hrdf` file is a version-1 newline-delimited JSON journal: one header,
ordered observations, then an end marker. One append is fsynced per observation.
If the final line was interrupted, Open recovers the complete prefix and says
so. A malformed complete record, unsupported header, repeated/out-of-order
sequence, invalid coordinate or trailing data after an end marker is rejected.
A missing end marker is reported as unfinished recovery. A failed Open keeps
whatever session was already displayed. This is not automatic append/resume.

Bounds: 36,000 observations, 64 MiB on disk, 16 KiB per record and bounded text
fields. One append is in flight at a time. While it runs, continuous samples and
hunt points wait in order, with the time and position of the moment they were
taken. If the write takes about a second or more the window says in orange how
many samples are waiting and that recording continues. Up to 300 can wait (five
minutes at 1 Hz). Only a full queue ends the recording; the message says so, and
the waiting samples are still written if the disk recovers. Stop also
waits for them. Rows are added to the map only after the append completes. A
disk error stops recording, keeps the complete prefix that was saved and says
how many records were not. Load and export
run on a utility task; append/fsync runs on a dedicated actor. No radio/audio
real-time callback does file IO or map work. Session files are created with
owner read/write permissions and existing symlinks/files are not overwritten.
Imports read one regular descriptor with a size bound and refuse symlinks.

## Acceptance

Generated sessions can check flags, persistence, recovery and rendering. Field
acceptance still needs a passenger-operated laptop and a real supported radio:
verify meter calibration/gain handling, GPS position/age during a drive, manual
position changes and session recovery. Keep the phone and antenna positions in
mind. This feature does not require or authorize an RF transmission. Target
fingerprinting, multi-emitter separation, measured bearings and route guidance are later
features to build on these saved observations. Hand-entered and imported bearings
were added later (see [Bearings](#bearings)). A strength-only estimate of the
transmitter's area was added later (see [Transmitter estimate](#transmitter-estimate)).

## Software verification on 2026-11-19

- Full package regression: 4,883 tests, 26 skipped, no failures. Final focused
  regression: 136 tests passed, including 15 RDF cases and the last replay-pin
  isolation change. Final presentation/privacy-copy changes were checked in the
  subsequent builds and renders.
- Signed Mac Debug and Release builds passed, with strict deep signature checks.
  The iPhone companion also compiled for simulator Debug and unsigned device
  Release; no installation or physical-device test is implied.
- The actual offline map, manual fields and saved evidence were rendered and
  visually inspected at 800×680 and 1120×820 in Dark and Light. The generated
  fixture contains 36 observations, an overload and a missing-position gap.
  The minimum-height layout scrolls instead of clipping the main controls.
- The source-reviewed meter taps use FM IF envelopes and the uncancelled AM
  channel. This is software evidence; physical power calibration remains
  unverified for the new recorder. Street-map interaction and road testing
  remain operator acceptance work.

## TH-D75 USB GPS

The TH-D75 development receiver adds **TH-D75 GPS (USB)** to Position.
It enables RMC/GGA output only for an explicitly started RDF recording and
restores the previous output on Stop/disconnect. Menu 981 must select USB.
NMEA has no measured horizontal accuracy, so those points retain an unknown
accuracy flag and omit the accuracy cell in CSV. The map does not draw a
pretend uncertainty circle. Raw IF levels/configuration are retained with
unknown receiver gain flagged; antenna-power calibration and road trials
remain outstanding. See [TH-D75 setup](KenwoodD75.md).


## Tagged signal surveys and receiver layers (2026-11-20 development)

Select **Use current signal**, enter or reuse a **speaker tag**, and press
**Sample here**. The target is a selected channel, not a fingerprint or a
promise that only that speaker is present. Tags have stable UUIDs and a label
snapshot on each observation. Manual attribution has no confidence score.
Tags can be reused across different signals and batches; the application keeps
a bounded local tag library. Optional per-observation voice-analysis method,
model/version and confidence fields provide future integration plumbing. No
voice classifier, speaker embedding, recording or identity inference is added.

One press creates a host-timestamped capture batch. Each participating receiver
gets a separate observation with its own receiver ID/label, context, meter
age, antenna position/source/age, flags and setup. A batch is a sequence of
durable records, not a synchronized RF measurement: receivers may integrate
power at different times, and no TDOA/phase-coherence claim is made. A partially
written batch remains an explicitly recoverable prefix.

The current console supplies its active receiver. `RDFSessionModel.registerReceiver`
accepts up to seven additional already-published receiver snapshot providers
(eight including the primary). A provider must return its registered ID and
its own antenna position; no secondary receiver inherits the primary GPS.
Missing/stale fixes and stale meters remain flagged gaps. The independent **Radio → External Radios & Field → Uniden SDS100** instrument now supplies one such
live additional receiver feed alongside the primary SDR. Its window can use
its own antenna coordinates or an explicit co-location choice; shared-position
provenance is saved. Other physical receiver engines and bridges from additional
HermitSDR instances still need adapters. This is not a general multi-radio IQ
connection manager or network listener. Two synthetic receiver providers
exercise simultaneous batch capture and save/reopen tests.

Map filters select receiver layers, speaker tags, signals and comparable
setups. Each receiver has a separate, named overlay; **All receiver layers**
shows up to eight. Colors are scaled independently within each receiver's
selected measurements and shown with the actual range in the legend. A layer
refuses mixed speaker tags, targets, units or receiver contexts rather than
silently averaging them. Select a signal/tag/setup when the legend requests it.
Halos are screen-size symbols, not measured coverage areas or GPS uncertainty.
Route lines are grouped per receiver and never join different antennas.

**Reported dBm** uses qualified rows only. **IF dBFS (exploratory)** can display
raw TH-D75 levels with unknown-gain/unknown-position-accuracy flags, but excludes
stale, off-frequency, settling, overload, replay and transmit rows. This is
not calibrated field strength. Each receiver's color scale can differ; use the
numeric evidence/units and calibration provenance rather than comparing hues
between receivers. The D75's measured accuracy stays unknown.

The offline map remains available without services. **Apple Maps (online)**
adds street tiles when explicitly enabled; native MapKit avoids introducing a
Google Maps key/billing dependency. The data model is provider-neutral.
**Export → GeoJSON** writes a FeatureCollection of recorded antenna positions,
with receiver/signal/tag IDs, attribution, batch ID, dBm/dBFS, quality flags and
provenance. Rows without valid positions remain counted in metadata but have
no fabricated geometry. GeoJSON and CSV can be styled/imported by another map
provider or GIS; no Google Maps account/API integration is implemented. Export
protects the authoritative journal and its filesystem aliases.

Version-1 journal compatibility is retained through optional fields. Legacy
records have no invented speaker/signal identity. New multi-receiver headers
explicitly permit different position sources; legacy headers keep their
single-source validation. CSV adds the survey/receiver columns to the right
of the existing columns. The session journal remains the complete evidence.


## Scanner RSSI and mixed-unit overlays

The SDS100 provider adds separately qualified `scannerRSSI` values and receiver
metadata (channel/system/digital/talkgroup/unit-ID fields). Its observed−999
unavailable-RSSI sentinel remains metadata, not plotted power. Filter width,
RF gain and IQ sample rate are explicitly unknown and export blank. The
**Per receiver** map option chooses appropriate units separately for each
layer, allowing D75 IF dBFS and scanner RSSI together without conversion.
Co-located antennas share position only after an explicit operator choice,
recorded as `positionSharedWithReceiverID`; otherwise each feed needs its own
position. CSV/GeoJSON retain all unit/provenance metadata. See
[Uniden SDS100](UnidenSDS100.md). No classifier is added, and scanner RSSI is
left out of the transmitter estimate: its scale is not known to be decibels.


## GPS position read-out

With a GPS as the position source, a strip under the title row, in the full
view and in Field view, shows the antenna's latitude and longitude in large
seven-segment digits (decimal degrees, five decimals, about one metre) and the
number of satellites in use. The digits are green while the position is fresh.
When there is no fix, or it is older than **Maximum GPS age**, they go blank
and the strip says why in orange: an old position is never shown as the
present one. The Bluetooth / serial GPS and the TH-D75 report a satellite
count; an iPhone does not. **Manual position** has no strip.

**Speed and heading** stand beside the position: miles or kilometers per hour,
by the Mac's region setting, and the direction of travel in degrees from true
north. Heading stays blank below 2 m/s (about 4.5 mph), where a GPS course is
noise. It is the way the vehicle moves, never the way an antenna points.

**Fix quality.** Each saved point keeps the GPS's satellite count and HDOP (how
well the satellites are spread; lower is better, and it is not meters). Fewer
than five satellites or an HDOP above 5 is a **weak GPS fix**: the satellite
count turns orange, the point gets a warning sign in the list, and its details say it may
be tens of meters off. Weak points are marked, not thrown away: they still
count in the overlay and the driving hints. A signal-hunt point averages
several positions and keeps the worst of them. Both CSV files end with
`gps_satellites` and `gps_hdop`; GeoJSON adds `gps_fix_weak`. Sessions saved
before this have no figures, and older versions still open new sessions.

**Spoken alerts.** While recording, HermitSDR says **GPS lost** after five seconds
without a fresh position, repeats it once a minute, and says when it is back.
If no position arrives in the first 15 seconds of a recording it says so too.
It is on by default: positions missed on a drive cannot be added later. Switch
it off with **Spoken alerts** beside the compass of a signal hunt in Field view,
or **Say when the GPS or the measuring stops** in the **Session** box of the
full view. During a signal hunt the same switch also covers measuring: after
four seconds HermitSDR says that the receiver is off the target frequency (any
change of the dial counts; **Tune target** puts it back) or lost, and that it
is measuring again; and it says when the signal overloads the receiver, so you
can turn the gain down. It uses
the spoken read-outs' voice and their guard, so it stays silent while you
transmit voice, and whenever the transmitter could pick it up.

## Field controls (next preview after 2026.1120_001)

**Field view** pins target/mode, GPS readiness, reusable speaker tag, physical
antenna/setup label and **Sample here** above the scrolling map/history.
Command-Return saves one on-demand batch. **Target → TH-D75 · 27.385 MHz LSB
setup** fills the configuration without tuning or enabling GPS. Connect the
D75 as the primary receiver, explicitly choose **Tune target**, then start a
new journal with **TH-D75 GPS (USB)** selected. Menu 981 must be USB. The D75
IF screen can show AM while HermitSDR demodulates LSB.

From 2026.1213_001 (#707) Field view is laid out to be the one window shown on
an iPad in a vehicle. It does not scroll as a page; the map takes the room the
pinned controls leave.

- **Guide** (title row, on by default): a strip of six steps, **Radio**,
  **Target**, **Position**, **Record**, **Measure**, **Review**, each ticked
  when done, with one sentence for the next step. While recording, an orange
  line warns when the receiver stops reporting a live level, when a GPS source
  has no fresh position, or when a session on **Manual position** has no
  coordinates or is an automatic hunt (every point then lands on the typed
  spot). The state is `RDFFieldGuide` (`Integration/RDF/RDFFieldGuide.swift`).
- **Help** (title row): a plain-language page in a popover, with a link to the
  public guide. It needs no hover.
- **GPS line**: a status light (`RDFGPSLight`: green ready, orange no fresh
  position, red not connected or failed, gray no GPS), the kind and name of
  the receiver, and its report. Beside it: **Position from**, the serial GPS
  port, **Connect GPS** / **Disconnect GPS**, and for **Manual position** the
  latitude, longitude and **Place pin**. The position source is still fixed
  for the length of a session. The uncertainty radius, maximum GPS age and
  serial speed remain in the setup column (**Target ▸ Edit session setup…**).
- **Map options…** holds the background, overlays, units and filters.
  **Follow GPS** and **Strongest sample** stay beside it. **Details** shows
  the list of points and the selected point's record under the map.
- During a hunt the speaker tag, setup label and note sit behind **Tags and
  notes**.

### Direction coach (2026.1213_001, #709)

During a hunt, Field view shows a north-up compass (`RDFCoachDial`) and one
instruction (`RDFCoachWords.phrase`). `RDFCoach`
(`Integration/RDF/RDFCoach.swift`) derives it from `RDFGuidance`:

- a direction hint gives **Head west.**; with a GPS course at 2 m/s or more it
  becomes **Keep going**, **Turn left**, **Turn right** or **Turn around**
  (within 35° is ahead, beyond 145° is behind);
- no direction but a falling level and a strongest point at least 50 m away
  points back to that point (**The strongest point is behind you** or **ahead
  of you** when the course is known, otherwise **Go back toward the strongest
  point**);
- no direction and a rising level says **Getting stronger. Keep going.**;
- otherwise the compass shows three dots and nothing is said.

**Voice** speaks the instruction through `SpokenStatus.requestText`, so the
spoken-status guard applies (silent while keyed or while App audio is the
armed transmit source). `RDFCoachAnnouncer` speaks on a change of compass
sector or turn, at most every 10 s, and repeats after 60 s. A new direction
within 40° of the spoken one, or losing the GPS course when the vehicle stops,
is not news; with no current GPS position nothing is said. Speech goes to the
Mac's default sound output, not to an iPad shown over Sidecar. The coach
carries the limits of the direction hint: it is not a bearing to the
transmitter, and along one straight road it can only say ahead or behind.

New sessions accept GPS positions up to three seconds old. Setup offers a
10-second policy for slower sources; the chosen policy is saved in the header
and each observation. Missing, clock-mismatched and stale fixes remain flagged
gaps without coordinates. Satellite count and HDOP describe the receiver's
recent report, not measured accuracy. Estimated/manual/simulated NMEA fixes
are refused. Acquisition satellites alone cannot create a location.

**Follow GPS** centers the map on the latest accepted primary-antenna position.
A stale fix removes that live marker. Offline view supplies a local north-up
coordinate plot; Apple Maps adds optional street tiles. Neither fabricates
measurement points between captures.

For D75 surveys, **IF contrast (estimated dB)** compares mean channel-bin
power to the median background inside the same fresh usable IF window (a
mean against a median, so a channel holding only noise reads about +1 to
+1.6 dB, not 0, and the figure is signal-plus-noise over noise), omitting
the filter skirts and a guard around the channel. It avoids treating the
48 kHz stream's rejected spectrum as a noise floor. A uniform digital level
change cancels mathematically; RF AGC behavior and changing interference can
still affect it. It is neither calibrated RF dBm nor physical SNR, and no D75
S-meter strength command has been verified. Unknown gain/position uncertainty
remain saved. Missing/stale/insufficient FFT data produces no contrast.

Use **Lock scales** to retain a separate numeric color range for each receiver
and unit; unlock to rescale. Antenna/setup labels and spectrum-averaging changes
split comparison groups. **Strongest sample** selects the strongest eligible
recorded antenna position in a single comparable layer, not an inferred
transmitter coordinate. CSV/GeoJSON preserve contrast, FFT age/bin counts,
GPS-age policy and quality flags. Existing journals remain readable.

For tonight's rubber-duck test, first establish that the interfering signal is
actually audible at 27.385 MHz LSB. Keep the antenna placement, radio settings
and display averaging fixed. Prefer **Fast** for moving snapshots; **Peak**
retains spectral history and can misrepresent the level at the current position.
Sample the same recognizable transmission and
reuse its manual tag. Field GPS acquisition, relative-level behavior and road
operation remain operator checks. The software does not establish whether a
particular transmission is jamming or identify its speaker.


## Stationary SSB stop measurements — development

For local ground-wave broadcasts, use an on-demand session, select LSB or USB,
confirm the physical antenna/setup label and position, then enable **Field view**.
Select **Fast** spectrum averaging on the D75: peak/slow display history can hold
speech through pauses. Choose 10, 15 or 20 seconds and press **Measure SSB stop**.
The receiver is not tuned or reconnected by this action. Keep the antenna still.

**Target speaking** is your listening confirmation. Leave it checked while you
hear the broadcaster and uncheck during silence or when unsure. A second energy
gate opens at 6 dB and closes below 3 dB against available channel/background
contrast. This is a speech-activity proxy, not speech recognition or transmitter
identification. There is no competing-signal classifier. D75 gating uses the
fresh in-band IF contrast; other supported primary IQ receivers use their
pre-AGC channel/noise estimate. Unknown background is unqualified, not zero.

The recorder attempts one snapshot every 200 ms (5 Hz). Each raw row includes
its stop UUID, monotonic offset and operator Target speaking state, original location/fix age, configuration,
quality flags, power and available background/contrast. One fsynced write is
allowed in flight; slow disk/UI sampling appears as reduced coverage or gaps,
never invented samples. This is host-timed sampling of published meters, not
continuous sample-clock integration, IQ recording or precision RF metrology.

A completed stop needs at least 80% qualified coverage and two seconds of active
speech. Its active median, linear-power mean, P90 and P90–P10 spread exclude
pauses. The median is used for strength overlays; contrast overlays use median
active IF contrast. The background statistic retains the original estimator's
units (D75 background is per-bin IF dB, not an RF noise-floor measurement).
D75 levels remain exploratory IF dBFS because hardware gain is unqualified.
Changing modulation, frequency, bandwidth, gain context or antenna/setup during
a stop invalidates comparison. Sampling gaps over 0.6 seconds, reported speed
over 1.5 m/s or position displacement over 20 meters also prevent a ready result.
GPS jitter can therefore reject a stationary stop. Unknown D75 horizontal
accuracy remains unknown; these checks do not certify positioning or fixed gain.

Only the primary receiver participates in an SSB stop. The SDS100 AM RSSI
remains available through ordinary **Sample here**, in its own units/layer; it
is not substituted for sideband speech power. Calibrated reported dBm, relative
IF dBFS and scanner RSSI are never numerically merged. Raw stop rows remain in
the record list/export but do not crowd the map; only the qualified summary
enters strength overlays. An insufficient, invalid or cancelled summary is
excluded. Cancel preserves already-saved raw samples. Stopping the session first
cancels/finishes the active stop and then writes the session end marker.

**Save audio excerpt** is optional and off by default. It saves processed mono
12 kHz receiver audio beside the journal as `SSB-stop-<UUID>.wav`, owner-only
permissions, without replacing an existing file. It needs live primary receive,
SUB off and TX disarmed at start. The audio follows receive processing/routing;
it is listening evidence, not the source of RF-level measurements. Fixed-size
storage bounds capture; an empty, invalid, dropped or failed excerpt is reported
unavailable without inventing a file reference or invalidating saved power data.
The summary retains the filename; CSV/GeoJSON keep the summary and its provenance.
Keep the WAV beside its journal when copying the evidence. Nothing is uploaded.

Repeat stops with an unchanged antenna/receiver setup to assess repeatability.
This feature makes no source-location, transmitter-power or ground-wave coverage
claim. Live road/GPS/SSB and receiver-gain acceptance remain operator work.


## Signal hunt: automatic points while the signal is on the air

For the common case: you are near a transmitter that comes on the air from
time to time, it is by far the strongest thing in the passband, and you want
to drive around and see where it gets stronger without pressing anything.

1. Tune the receiver to the signal yourself. Choose **Signal hunt setup
   (automatic)** (Session box, or the **Target** menu in Field view). It takes
   the frequency and mode the receiver is on, sets **Capture** to **Automatic ·
   signal on the air**, a 3 second GPS age, switches to Field view and, if a
   Dual XGPS receiver is paired, chooses it as the position source. It does not
   tune the receiver or start recording.
2. Check the GPS line, then **New session…**.
3. Drive. The Field view strip shows **Listening · signal off** or **ON THE
   AIR · averaging** with the live level, and the count of points saved.

**What is saved.** About five times a second the recorder looks at the
channel level and at how far it stands above the noise. When that margin
reaches the **Signal at least** setting (6, 10, 15 or 20 dB; 10 by default),
the signal counts as on the air. While it stays on, the level is averaged
(as power, not as decibels) and saved as one map point every **New point
every** interval (1, 2 or 5 seconds; 2 by default), so a long transmission
leaves a trail. Each point holds the mean antenna position over the samples
it averaged, the mean, peak and lowest level, the margin over the noise, its
length, the count of samples, how far the antenna moved, and, for a receiver
that reports dBm, the S-meter number. Both settings can be changed while
hunting.

**Rules of the gate.** The signal goes off 4 dB below the on threshold.
Pauses shorter than one second (gaps between words in sideband speech) stay
inside one transmission and are left out of the average, so they do not pull
the level down. A burst shorter than 0.6 seconds (a static crash) saves
nothing. A point whose samples had no current GPS position is still saved,
without coordinates, as a flagged gap. Samples taken off the target
frequency, during the one-second settling after a setting change, in ADC
overload, while transmitting or with a stale meter are not measured; the
strip then reads **Not measuring** with the reason.

**What the level is.** For a receiver with a dBm meter (Hermes-Lite 2, ANAN,
SDRplay with manual gain and others) it is the reported pre-AGC channel
power, and the margin is that power over the panadapter noise estimate. The
S number uses the usual scale: S9 is −73 dBm below 30 MHz and −93 dBm above,
6 dB per S unit, and it is only as good as the receiver's calibration. With a
rubber-duck antenna on 27 MHz every reading is far lower than a proper
antenna would give; what matters for a hunt is that the readings rise and
fall together as you move, so keep the antenna, its placement and the gain
unchanged for the whole drive. For the TH-D75 the level is the raw USB IF
figure (IF dBFS, gain unknown), there is no S number, and the map colours
the points by how far the channel stood above the background in the IF
spectrum. Use **Fast** spectrum averaging on the D75.

**What it assumes.** The strongest thing in the passband is the target.
Nothing is identified. If another station of similar strength shares the
channel, its transmissions make points too; use **Sample here** with speaker
tags, or SSB stops, for that case (see above). **Sample here** still works
during a hunt for marking a spot by hand. SSB stops are not available in an
automatic session.

**Map.** Hunt points draw like any other measurement. **Values** (beside
Strength overlay, on by default) writes each point's figure next to it:
"S9+12 · −61" for dBm, "+18 dB" for the D75's margin. Where figures would
overprint, the strongest are kept. **Strongest sample** centres the
strongest recorded point. Colours show strength where you sampled, not
where the transmitter is.

**Export.** **Export ▸ Map points CSV (short)…** writes one line per map
point: point number, UTC time, latitude, longitude, level, units, S-meter
number, peak, dB over noise, duration, transmission number, kind (hunt,
sample or ssb_stop), speed, course, position age, frequency, mode, receiver
and flags. The full **CSV…** keeps every column and adds `s_meter` and the
`hunt_*` columns on the right; **GeoJSON…** adds `s_meter` and a `hunt`
object. The `.hrdf` journal remains the complete record.

**GPX…** and **KML for Google Earth…** save the map points and the roads
driven. Each point is named with its S number and level and describes the rest.
In KML the points are colored from blue (weakest) to red (strongest), each
receiver on its own scale; Google Earth fetches the dot picture from Google. A
very long drive is thinned to 20,000 road points, as on the map. These files
hold the places you drove: look before sharing one.

Covered by automated tests with generated levels and positions, and the
window was rendered from a generated drive. Not yet tried on a radio, on the
road or with a real transmission.

## Bluetooth / serial GPS (Dual XGPS150A)

**Position ▸ Bluetooth / serial GPS** reads a GPS receiver that sends NMEA
0183 text over a serial port. It was added for the Dual XGPS150A; any
receiver that sends RMC sentences, or GLL where it sends no RMC, over a
`/dev/cu.` port should work, including USB GPS receivers. Every satellite system is read, not only GPS:
see [Satellite systems](#satellite-systems).

XGPS150A setup, from its owner's manual:

1. Slide the mode switch **toward the USB socket**. That is the position for
   Mac and Windows computers; the other position is for iPhone and iPad and
   will not give a serial port.
2. Hold the power button about three seconds. The blue light blinks slowly.
3. Pair it in **System Settings › Bluetooth**. It appears as
   `XGPS150-xxxxxx` (the last six characters come from its serial number).
   If a code is asked for, use `0000` or `1234`.
4. In the RDF window choose **Position ▸ Bluetooth / serial GPS**, pick the
   port whose name starts `XGPS150`, and **Connect GPS**. **New session**
   also connects by itself when a port is chosen. The blue light stops
   blinking once the Mac is reading it; the manual notes that macOS shows
   the receiver as "Not Connected" until an application opens it.

The GPS line reports what the receiver is doing: connecting, connected with
no data, searching for satellites (with the number in view, when the receiver
says), or position fix with the satellite count, HDOP and the systems in use,
for example `GPS + GLONASS`. The receiver cannot be connected to two devices at once: if it is
still linked to a phone, switch Bluetooth off there or move away. The USB
socket only charges it.

HermitSDR only reads from the port; it sends the receiver nothing. Sentences
without a valid checksum, with no fix, or marked estimated, manual or
simulated are never a position. A position's age is counted from when this
Mac received it. NMEA gives HDOP, not an accuracy in metres, so each point
carries the note **GPS uncertainty not reported**; for a receiver that
reports dBm that note alone no longer excludes a point from the map. When
the receiver switches off or goes out of range, the last position is dropped
at once and samples become flagged gaps until it returns. The **Speed**
setting matters only for USB receivers.

**Reconnecting.** From **Connect GPS** until **Disconnect GPS**, recording or
not, HermitSDR keeps a paired Bluetooth receiver connected. When the link
ends, or no data comes for 6 seconds, it drops the link and connects again
after 1 second, then at growing intervals up to 10 seconds. A GPS read
through a port (USB, or Bluetooth without permission) is opened again every
10 seconds, and only while a session records.

**Why not the macOS port.** The port name identifies the receiver, but
HermitSDR talks to it directly over Bluetooth. On macOS 27, when the receiver
ends the link or calls the Mac by itself, the `/dev/cu.` port can stop
working: it opens, but no data arrives until the Mac's Bluetooth service
restarts. This is why macOS asks whether HermitSDR may use Bluetooth. If you
refuse, the port is used; change it in **System Settings › Privacy & Security
› Bluetooth**. Other programs that read the `/dev/cu.` port cannot use the
receiver at the same time.

macOS holds back Bluetooth data while a menu is open in HermitSDR. The
position is then not updated, and continues when the menu closes.

Seen with a Dual XGPS150A (2026-12-17): it sends GGA, GSA, GSV, RMC and its
own `$GPPWR` sentences, about once a second.

### Satellite systems

From 2026.1218, GGA and RMC are accepted from every talker: `GP` (GPS), `GL`
(GLONASS), `GA` (Galileo), `GB` and `BD` (BeiDou), `GQ` (QZSS), `GI` (NavIC),
`GN` (several systems combined) and any other two-letter talker that is not
a manufacturer's own (`P…`). Before, only `GP` and `GN` were read, so a
receiver that reported under another talker gave no position.

**GLL and VTG.** From 2026.1219, a receiver that sends GLL (position) and
VTG (course and speed) in place of RMC gives a position as well:

- **RMC stays the position sentence** wherever it is sent. GLL is used only
  when no RMC, valid or void, has arrived for five seconds. A void RMC means
  no fix, and a GLL sent beside it does not bring one back.
- A GLL counts only with status `A`. Status `V`, a mode of `N` (not valid),
  `E` (estimated), `M` (manual) or `S` (simulated), and the old form of the
  sentence that has no status field are no fix; a void GLL clears the
  position at once, as a void RMC does.
- As with RMC, a GGA of the last five seconds that reports no satellite fix
  refuses the position, and a good one adds altitude, satellite count and
  HDOP. A receiver that sends GLL alone gives a position with none of those,
  so its points have no fix quality.
- **VTG** supplies the speed and the true course that the position sentence
  does not carry: always for GLL, and for an RMC whose own speed or course
  field is empty. A number is read only beside its unit letter (`T` true
  course, `N` knots, `K` kilometers per hour; knots first). The magnetic
  course is not used. A VTG older than five seconds is not used.
- GLL has a time of day and no date. Nothing shown or saved depends on it:
  the age of a position is counted on this Mac's clock from the moment the
  sentence arrived, as for RMC.
- One talker at a time is used for GLL, and one for VTG, by the rules below.

A receiver that sends GGA alone, with neither RMC nor GLL, still gives no
position.

**One position each second.** Some receivers report the same fix under
several talkers, for example `$GPGGA`, `$GLGGA` and `$GNGGA`. One talker is
used at a time, separately for GGA, RMC, GLL and VTG:

- the first talker heard, until a better one is found;
- a talker with a valid fix before one without, at once. A system that has
  no fix of its own (`$GLGGA` with quality 0) does not clear the position;
- `GN` before any single system, at once, and it stays as long as it is sent;
- between two single systems, the one with more satellites, or as many and a
  lower HDOP, but only after it has been better for 10 seconds without a
  break, so the choice does not change from second to second;
- when the talker in use has been silent for 2.5 seconds, the one that is
  reporting. Some receivers send `GP` with GPS alone and `GN` otherwise.

**Satellite counts.** The count shown and saved is the one in GGA. When the
receiver's GSA sentences list more satellites from two or more systems (a
GGA may count one system, or stop at 12), that larger number is used. A
satellite is counted once, whether GSA lists it under `GP` and again under
`GN`, with or without the system number of NMEA 4.10. Where GSA follows GGA,
this count and the list of systems are one second behind. The number in
view comes from GSV, counted once for each satellite across talkers and,
with NMEA 4.10, across signals. A receiver that sends neither GSA nor GSV
shows the count from GGA and no systems, as before. The files are unchanged:
`gps_satellites` holds the count described here.

Checked with generated sentences only (each talker, mixed talkers, NMEA
4.10 fields; for GLL and VTG also void fixes, empty fields, receivers that
send only GLL and VTG, and RMC stopping and starting). Not tried with a
receiver that reports more than GPS, nor with one that sends GLL or VTG.


## Map backgrounds, zoom and roads driven

**Map** chooses what is drawn behind the measurements:

- **No background**: a plain plot. Nothing is downloaded.
- **Apple Maps**: Apple's street map, downloaded from the internet as you
  look at it.
- **MassGIS streets** and **MassGIS aerial photos**: the Commonwealth of
  Massachusetts base map and its 2023 aerial photographs, from the MassGIS
  public tile service (`tiles.arcgis.com`). They cover Massachusetts only;
  elsewhere the background stays empty. HermitSDR asks the server only for
  the map pictures of the area on screen. Each picture is kept on this Mac
  (in the Caches folder, up to about 400 MB, oldest removed first), so a
  place you have looked at once still draws with no internet. To prepare
  for a drive without internet, look over the area at the zoom you will
  use while you are still connected.

Google Maps is not offered. Google's map pictures need a paid API key and
its terms do not allow keeping them for offline use.

**Zoom.** Every map has **−** and **+** magnifier buttons beside **Fit**.
Apple Maps also shows its own zoom control, scale and compass. On the other
backgrounds you can drag the map to move it and pinch on a trackpad to zoom.
**Fit** returns to showing everything. Dragging is off while **Follow GPS**
is on.

**Roads driven** highlights, in magenta, every road the antenna has been
along in the session, whether or not the signal was on the air, so you can
see which roads are already covered. A point is added each time the antenna
has moved 8 metres; a GPS loss of more than 15 seconds breaks the line, a
stop at a traffic light does not. It
needs a GPS position source. The line is saved beside the journal as
`<name>.track.csv` (seconds into the session, latitude, longitude, and a 1
where a new stretch starts) and is drawn again when the session is opened.
That file can be loaded into a mapping program as it is. It is not part of
the journal: deleting it loses only the highlight.

The length of the drive is not limited. The file keeps every point; the app
holds at most 20,000 of them for drawing (all of them up to about 160 km) and
beyond that thins the whole road evenly, keeping the ends of every stretch.
Opening a long session reads the file piece by piece in the background and
thins it the same way. If the file cannot be written, the window says that the
roads are not being saved; the measurements are not affected.

## Direction hint

While points accumulate, HermitSDR works out three things from them and
shows them in Field view under the hunt strip:

- **Try heading NE (48°) · about 3.5 dB stronger per 100 m.** The direction
  in which the recent points (the newest 40, within 2 km) have been getting
  stronger, found by fitting a tilted plane to their levels. The same
  direction is drawn on the map as an orange arrow from the antenna
  (**Direction hint**). It needs at least six points spread over some
  distance. "Fair hint" means the points agree well; "weak hint" (a dashed
  arrow) means they agree loosely.
- **Stronger toward W along this road · try a cross street.** When all the
  points lie along one straight road, they can only say whether the signal
  is stronger ahead or behind. Driving a cross street gives the second
  direction.
- **Getting stronger / weaker / holding steady**, comparing the newest
  three points with the three before, and where the **strongest point so
  far** is from here.

This is a suggestion for where to drive next. It is not a bearing to the
transmitter and not a position estimate: buildings, hills, power lines and
the antenna's own pattern bend real signals, and a rubber-duck antenna
inside a vehicle reads differently as the vehicle turns. Treat it as "warmer
this way", confirm it by driving, and expect it to change as points
accumulate. After a change of antenna, filter or signal tag, or a gain change
the dBm meter does not correct for, the hint starts again from the points taken
since, because levels before and after are not comparable. No hint is shown when the levels vary by less than a decibel or
do not follow any slope.

Zoom, the driven-road line, the hint and the tile arithmetic are covered by
automated tests; the window was rendered from a generated drive, once over
real MassGIS tiles. None of it has been tried on the road.

## Transmitter estimate

**Transmitter estimate** (Map options in Field view, beside Follow GPS in the
full view; off until you switch it on, and it stays as you left it) shades
where the transmitter may be, worked out from the strength points alone
(#729). It is a model estimate. It is never a fix, and nothing on the map or
in the export calls it one.

**What is drawn.** A dashed line round the area that holds the transmitter
with 90 % probability under the model, a solid line round the 50 % area, both
lightly shaded and named "90 %" and "50 %" on the map, and, only when the
geometry allows it, a yellow diamond named **Estimate**. The lines and the
diamond differ in shape, not only in colour. A line under the map says how
wide the 90 % area is, how many places the estimate rests on and how far they
reach, or why there is no diamond. **Fit** shows the whole area.

**The model.** Each point's level in dB is taken to be `P − 10·n·log10(distance)`
plus fading. The transmitter's place, its power `P` and the path-loss
exponent `n` are all unknown. For each cell of a grid of candidate places
(96 cells along the longer side, reaching at least 500 m beyond the points)
the probability that the transmitter is there is computed, with `P` removed
exactly and `n` summed over 1.5 to 6. When nearly all of the probability sits
in a small part of that area, that part is computed again with finer cells.
Fading is taken as the scatter the best fit leaves, but never less than 6 dB.
Points within 50 m of each other count as one **place**, because fading at
neighbouring spots is not independent. The transmitter is never taken to be
closer than 10 m to an antenna.

**Which points count.** The rows shown on the map (setup, receiver, tag and
signal filters, and the replay position) with a level the strength overlay
could draw. A point flagged **Hardware gain unknown** counts a quarter (as if
its fading were twice as large). Scanner RSSI is left out. A dBm point less
than 3 dB above the noise is left out. Flagged points (overload, off target,
settling, transmit, stale meter, no position) are left out as everywhere
else. Each receiver, unit and setup has its own unknown offset, so levels of
different receivers or gain settings are never compared with each other, only
how each changes with distance. Points of more than one signal or speaker tag
give no estimate: choose one in the filters.

**When there is no diamond.** The line under the map gives the reason:

- fewer than 8 places, places that span less than 150 m, or levels that differ
  by less than 6 dB: nothing is drawn;
- all points along one straight road (the same test as the direction hint):
  the area is drawn on both sides of the road, without a diamond;
- the 90 % area reaches the edge of the search area ("open"): the transmitter
  may be beyond the roads driven;
- the 50 % area is in two or more pieces;
- the 90 % area is wider than half the distance the places span.

A loop that keeps about the same distance from the transmitter all the way
round usually gives an open area: the levels change too little against 6 dB
of fading. Pass close to it and go round it.

**What it does not know.** One transmitter of constant power that radiates
alike in every direction; one path-loss law everywhere; an antenna that hears
alike in every direction. Hills, buildings, power lines and a rubber-duck
antenna inside a vehicle break all of these, and real fading is often not
bell-shaped. Points are only saved where the signal was heard: "not heard
here" is not used. GPS error and the weak-fix mark are not used. Treat the
area as where to look next and confirm it by driving there.

**Updating.** The work runs on a background task, never on the main thread:
at most one estimate at a time, and while points arrive or a replay runs a new
one starts at most every 2 seconds. Changing a filter or opening another
session drops the estimate under way. The estimate is not saved in the
journal: it is recomputed from the rows, so the same rows give the same
picture, bit for bit, and session files are unchanged and still open in
older versions.

**Direction coach.** **To estimate** (under **Voice** in Field view, off by
default) points the compass and the voice at the diamond instead of along the
strength hint: "The estimate is 420 m away. Turn left, head northwest."
(`RDFCoach.Advice.toEstimate`). The limits are those of the coach: at most
every 10 s, again after 60 s, silent while keyed. Closer than 50 m it says
only that the estimate is close by. With no diamond, or no current GPS
position to measure from, the usual hint is given. The compass arrow is
yellow, not orange, while it points at the estimate.

**Export ▸ Transmitter estimate (GeoJSON)…** writes the estimate for the rows
now on the map: the 90 % and 50 % areas as MultiPolygons, the best estimate
as a Point when there is one, and the probability grid, with
`"model_estimate": true` and a `statement` saying it is a model estimate and
not a fix. With no estimate the file says why (`status`, `reason`). The
measurement **GeoJSON…** export is unchanged and still holds only measured
antenna positions.

**Checked.** With generated drives (a known transmitter, a known path-loss
law, seeded log-normal fading; 56 places on three streets 300 m apart, the
transmitter 60 m from the middle one): the 90 % area held the transmitter in
95 of 100 runs with 6 dB fading and in 93 of 100 with 9 dB; with 6 dB there
was a diamond in 93 runs, half of them within 26 m and all within 96 m. With
the transmitter 280 m outside the streets driven the area held it in 92 of
100 runs and no diamond was given. One straight road gives
both sides and no diamond. The window was rendered from a generated hunt.
**Not checked:** a real drive, a real transmitter, the map on screen and
Apple Maps drawing. Real signals will do worse than the generated ones.

## Bearings

A bearing is the direction a signal was judged to come from, taken at a known
place: with a beam antenna, a loop, a body-shielded hand-held or any other
direction finder. From the release after 2026.1225_003 (#730) RDF Session keeps
bearings, draws them on the map and works out where they cross.

**HermitSDR does not measure bearings.** It records the ones you enter and the
ones in a KrakenSDR log. Phase bearings from a coherent receiver pair (RSPduo
Dual-Tuner, the two ADCs of an ANAN), with their calibration step and vehicle
heading, are part of #730 and are **not built**: they need two matched
antennas on a measured baseline and tests on that hardware.

### Entering a bearing by hand

Switch on **Bearings** (beside **Map options…** in Field view, above the map in
the full view). Bearings are saved in the session's file, so there must be a
session: one that is recording, one that has stopped, or a saved one you
opened (see [Bearings after the session has stopped](#bearings-after-the-session-has-stopped)).
With no session, **New bearings session…** in the panel starts one for
bearings only.

1. Type the bearing in degrees, 0 to 360, in the large field and press
   **Return** (or **Save bearing**). A comma or a point is accepted as the
   decimal mark. Anything else is refused and nothing is saved.
2. **True / Magnetic.** A true bearing is used as typed. HermitSDR has no
   magnetic model of the Earth, so for a compass bearing choose **Magnetic**
   and enter the **declination** for where you are, in degrees, east positive
   (about −14 in Massachusetts). It is added to the bearing. Both the figure
   you typed and the declination are saved with the bearing, and the choice
   and the declination are remembered for next time. Look the declination up
   on a chart or a declination calculator; a wrong one turns every bearing
   the same way.
3. **Width**: ±2°, ±5°, ±10° or ±20°, how far off the bearing may be to
   either side. The fix takes it as the usual error (one standard deviation)
   and a narrow bearing counts for more than a wide one. Be generous:
   reflections often turn a bearing by more than it looks.
4. **Where it was taken.** With a GPS as the position source the bearing is
   saved at the GPS position now, shown beside the field. To give another
   place, type its latitude and longitude, or switch on **Pick on map** and
   click the map; a purple cross marks the place. A typed or picked place is
   used for one bearing and then cleared. In a **Manual position** session
   with those fields empty, the session's typed position is used. With no
   position the bearing is refused.
5. An optional **note** is saved with it.

**Remove last** takes back the newest bearing (or the whole of the newest
imported log); **Remove** in the list of the full view takes back one. A
removed bearing stays in the file, marked as removed, and no longer counts.

### Without the pointer: keys, pads, the palette and the assistant

In a vehicle the bearing is entered without looking at the window. The RDF
Session has these commands, and every one of them **says aloud** what it did
or why it did nothing, through the spoken-alerts path the GPS alerts use (the
Mac's sound output; never the transmitter, and silent while a voice
transmission is keyed):

| Command | What it does |
|---|---|
| **RDF: Sample Here** | saves one strength point, as the **Sample here** button does. Needs a recording session |
| **RDF: Save the Typed Bearing** | saves what is in the bearing field at the GPS position, with the reference, declination and width set in the window, then says "Bearing 3 saved: 275° true ±10°" |
| **RDF: Undo Last Bearing** | **Remove last** |
| **RDF: Start or Stop Session** | stops the recording session; with none recording, starts one with the window's settings |
| **RDF: Start a Bearings Session** | starts a session for bearings only |
| **RDF: Say Fix** | speaks where the lines cross ("Bearing fix 2.4 km northeast of you. Uncertainty 310 m by 120 m. Bearings used: 4."), or why there is no fix; then the strength estimate if it is switched on, and how far apart the two are |
| **RDF: Clear the Typed Bearing** | empties the bearing field |
| **RDF: Digit 0** … **Digit 9** | type into the bearing field and read the entry back ("2 7 5"). At most three digits: a fourth starts a new entry, so a slip never needs clearing |

A session started by a command cannot show a file panel. It is saved in a new
file beside the last session file used since the app started, or else in
`RDF Sessions` inside the HermitSDR Recordings folder in Documents, named by
date and time. An existing file is never replaced. It needs the target
frequency in the window, as **New session…** does.

Where they are:

- **Stream Deck, MIDI and tuning devices.** All of them are in the action
  menus under **RDF Session**: a Stream Deck key (**Station ▸ Control
  Devices ▸ Stream Deck Setup…**), a MIDI pad or foot switch (**Station ▸
  Control Devices ▸ MIDI Controller**), and a key of a tuning device or a
  keypad (**Station ▸ Tuning Device**, where a **New learned device** takes
  any USB or Bluetooth keypad). Ten digit keys, Save and Undo make a
  numeric keypad a bearing pad: press 2, 7, 5, Save. A MIDI mapping file with
  one of these rows is saved as format version 6, which HermitSDR
  2026.1225_003 and earlier refuse by its version instead of misreading it.
- **Command palette (⌘K).** The five session commands are rows (search
  "rdf", "bearing", "say fix"). Typing `bearing 275`, `brg 090 magnetic` or
  `bearing two seven five` offers **RDF: Save Bearing 275°** as the first
  row. The word comes first, so a bare number is still a frequency. The rows
  are hidden with the RDF Session tool.
- **Ask The Crab.** `rdf-sample-here`, `rdf-add-bearing` (value: the bearing,
  optionally followed by `magnetic` or `true`), `rdf-undo-bearing`,
  `rdf-start-stop`, `rdf-start-bearings`, `rdf-say-fix` and `rdf-clear-entry`
  are commands of `control_hermit_app`, listed by capability discovery. The
  receipt is the sentence that was spoken. Like every such command they are
  refused while the transmitter is busy.

A spoken or typed bearing is read as one number from 0 to 360: digits
(`275`, `090`, `7.5`), digits said one by one ("two seven five", "zero nine
zero"), or the usual words ("two seventy five", "two hundred and seventy
five"). `magnetic`, `mag` or `compass` after it makes it a magnetic bearing
and `true` a true one; without either the window's choice is used. Anything
that is not plainly one such number is refused aloud and nothing is saved.

No keyboard shortcut was added or changed.

### Bearings after the session has stopped

Bearings can be added to, and taken back from, a session that is not
recording: one you have just stopped, or a saved file opened with **Open…**.
Take the drive, stop, and enter the bearings from your notebook afterwards.
The first one opens the session's own file again and writes after what is
there; nothing already in the file is changed, the session does not start
recording again, and its end time stays as it was. Measurements cannot be
added this way. If the file was changed by something else since it was opened
(another HermitSDR window, a copy put in its place), the bearing is refused
with "the session file no longer matches the session on screen. Open it
again".

**New bearings session…** (in the Bearings panel when no session is open, and
the command above) starts a session in which nothing is measured by itself:
no signal hunt and no 1 Hz recording, whatever **Capture** says, and that
setting is left as it was. Bearings are saved, **Sample here** still saves a
strength point, and the roads driven are still kept. The status reads
**Bearings session**.

### KrakenSDR log import

**KrakenSDR log…** in the Bearings panel shows the import settings. **Import…**
reads the CSV file that the KrakenSDR software's local data recorder writes
("Kraken App" format, the only one it offers) and **shows a preview; nothing
is saved until you confirm** (see [Preview before importing](#preview-before-importing)).

The layout is the one in KrakenRF's public documentation, **13. Appendix**
(<https://github.com/krakenrf/krakensdr_docs/wiki/13.-Appendix>): 377 values on
a line. The first thirteen are read: UNIX time in milliseconds (13 digits),
strongest direction of arrival (compass convention, 000–359), confidence
(0–99), power in dB, channel frequency in Hz, array type (UCA, ULA or Custom),
latency, station name, latitude, longitude, GPS heading, compass heading and
the heading sensor in use (GPS or Compass). Values 14–17 are reserved and
18–377 are the direction-of-arrival curve; they are counted but not used.
Nothing was taken from KrakenSDR's program code.

- **No other layout is documented.** A file whose lines hold another number of
  values is refused, with the count, and nothing is imported. Within a log, a
  line with the wrong number of values or an unreadable figure is counted as
  skipped. Lines with no position (0, 0 or out of range) are skipped and
  counted, as are lines with no heading when one is needed.
- **Array angle or bearing?** The page does not say whether the angle already
  includes the vehicle's heading. **Angles in the log are** chooses: **From the
  antenna array · add the logged heading** (the default; the heading of the
  sensor the line names is added) or **Bearings from north already** (for a
  fixed station whose array heading was set in the KrakenSDR software).
  **Add °** is added to every bearing: the way the array is turned on the
  vehicle, or the declination when the heading came from a magnetic compass.
  The preview draws the first lines under both readings so you can check
  them against a signal whose direction you know.
- Every imported bearing gets the **Width** chosen in the panel. The log's
  confidence is saved with the bearing but not turned into degrees: the page
  gives it no such meaning.
- A linear array (ULA) cannot tell front from back; its lines are imported as
  logged and counted in the message.
- A log with several frequencies is imported whole and all of it counts toward
  one fix. Split such a log first.
- Limits: 64 MB a file, 10,000 bearings a session. The message after the
  import gives every count.

#### Preview before importing

After **Import…** has read the file, a box under the settings names it and
explains the one thing the documentation leaves open: whether the angle in
the log is measured from the antenna array (so the vehicle's heading must be
added) or is already a bearing from north. It then shows the **first five
usable lines** under both readings, side by side: "Logged 316° + GPS heading
058° = 014° true" in one column and "Logged 316° = 316° true" in the other,
with how many bearings each reading would import and how many lines the
heading reading skips for want of a heading.

The same five bearings are drawn on the map, numbered 1 to 5, from where they
were taken: **thick orange lines** for the reading chosen in **Angles in the
log are**, **thin dotted white lines** for the other one. Change the picker,
**Add °** or **Width** and the lines follow. Choose the reading whose lines
point toward a signal whose direction you know. **Import with the reading
chosen** then saves the whole log; **Cancel** puts it away with nothing
saved. If every heading in those lines is zero the two readings draw the same
lines, and the box says so rather than suggest a choice was checked.

No KrakenSDR was available. The import and the preview are tested against
files built from the documentation page only, never against a real log.

### On the map

**Bearing lines** (Map options, and in the Bearings panel; on by default)
draws each bearing as a line along the great circle from where it was taken,
starting at a small square, with a dotted **wedge** as wide as its width. A
hand bearing is a solid line and a KrakenSDR one is dashed, so neither the
width nor the source rests on colour. Lines reach half as far again as the
farthest origin is from the fix, or 20 km while there is no fix. At most 200
lines are drawn (a longer list is thinned evenly; the line under the map says
so) and wedges are filled only while there are 24 or fewer. Every bearing
still counts toward the fix. **Fit** shows the origins and the fix, not the
far ends of the lines. The replay slider and the setup, receiver, tag and
signal filters do not apply to bearings.

### Bearing fix

Where the lines cross, a cyan **cross-hair** named **Bearing fix** is drawn
with its **95 % ellipse**. It is separate from the **Transmitter estimate**
(the yellow diamond with dashed and solid outlines), which uses the strength
points only. The two are worked out independently, are drawn with different
symbols and names, and may disagree. They are not combined.

When both exist (a bearing fix, and an estimate with its diamond), a line
under the map says how far apart they are: "The two methods differ by
1.2 km: the bearing fix is that far from the strength estimate, outside its
90 % area. They are worked out separately and are not combined." It is a
distance only. No third, blended position is worked out, drawn, spoken or
exported. With no fix, no diamond, or either switched off, the line is not
shown.

**The method.** The fix is the place that makes the sum of squared bearing
errors, each divided by its width, as small as possible (weighted least
squares; with independent bell-shaped errors of those widths, the
maximum-likelihood place). The error of a bearing is the angle between it and
the great circle from its origin to the candidate place, so the work is done
on the sphere (mean Earth radius), not on a flat map: it holds across the
180° meridian and at high latitudes, though not at a pole itself. The Earth's
flattening is left out (under 0.2° in a bearing). The ellipse is the 95 %
area of that model, drawn on a flat map touching the sphere at the fix; an
ellipse longer than 500 km is refused. When three or more bearings disagree
by more than their widths allow, the ellipse is made larger by that factor
and the line under the map says so; agreement never makes it smaller.

**No fix, and why.** The line under the map gives the reason:

- fewer than two bearings;
- all bearings taken within 25 m of each other (one spot);
- the lines cross at less than 10° (nearly parallel), for example several
  bearings along one road toward a distant transmitter;
- the lines do not cross in front of the places they were taken from, or
  would only meet more than 5,000 km away;
- the ellipse would be longer than the usual distance from the origins to
  the fix (the lines cross too loosely).

**What it does not know.** Bearings bent by reflections and terrain are often
wrong by far more than their stated width, and wrong the same way from
neighbouring places, which no width accounts for. The position error of each
origin is not used. One transmitter is assumed. The fix is an estimate, not a
measured position.

### In the session file and the exports

Bearings are records of their own in the `.hrdf` journal (`"kind":"bearing"`,
numbered separately from the observations, and `"kind":"bearingRemoved"`),
written with one fsync for each entry or import. The file version stays 1.
Sessions saved before bearings open unchanged, and a session with no bearing
is written exactly as before, so an older HermitSDR still opens it. **A
session that holds bearings does not open in 2026.1225_003 or earlier**,
which refuse a record kind they do not know. The fix is not saved: it is
worked out again from the bearings, so the same file gives the same fix.

Bearings may now also follow the end marker: a session that stopped, or was
opened later, takes them (see
[Bearings after the session has stopped](#bearings-after-the-session-has-stopped)).
The reader accepts bearing and bearing-removed records after the end, and
nothing else there. The file is opened for appending without replacing it
(`RDFSessionJournal.reopen`): the bytes already in it stay, and only an
unreadable part-line left at the very end by an interrupted write is cut off
first, which the reader ignores. After the end marker the reader takes such
a part-line only when it begins as a bearing record does; any other trailing
bytes still make the file invalid, as before. No second end marker is
written.
What this means for older builds:

- A session **without** bearings is still written byte for byte as before
  and opens everywhere.
- A session **with** bearings already did not open in 2026.1225_003 or
  earlier. Nothing changes for those builds.
- A session that got bearings **after it stopped** does not open in the one
  earlier build that knew bearings but not this (the 2026-12-25 development
  build), which expected nothing after the end marker. It opens in this build
  and later.
- A bearings-only session carries `"bearingsOnly": true` in its header. The
  key is absent from every other session, and older builds skip it.

Files from every earlier build open unchanged in this one.

**GPX…** adds each bearing as a route (`rte`) from its origin along the line,
the fix as a waypoint named `Bearing fix` and the ellipse as a route. **KML
for Google Earth…** adds a **Bearings** folder with the same. Both files say
that the fix is an estimate and separate from any strength-based estimate.
Removed bearings are left out. The CSV and GeoJSON exports are unchanged and
hold no bearings.

### Across the 180° meridian and near the poles

Longitudes are kept from −180 to 180. A line or an outline that straddles the
180° meridian therefore has neighbouring points on both sides of it, and a
program that joins them as they stand draws a line the long way round the
Earth. HermitSDR cuts such geometry at the meridian, as RFC 7946 §3.1.9 asks
of GeoJSON, everywhere it leaves the session (`RDFAntimeridian.swift`):

- **Bearing lines, the fix ellipse and the roads driven** are cut into pieces
  that each end on the meridian, at +180 on one side and −180 on the other,
  at the same latitude. In GPX a cut bearing or ellipse becomes two routes
  named "… (part 1 of 2, cut at the 180° meridian)", and a cut road two track
  segments. In KML it becomes one placemark holding several lines
  (`MultiGeometry`).
- **Areas** (bearing wedges, the filled ellipse, the estimate's 50 % and 90 %
  areas in the transmitter estimate GeoJSON and on the Apple map) are cut
  into closed pieces on each side, each hole staying with the piece it lies
  in, with the winding kept.
- **An area that surrounds a pole** is closed along the pole (an edge at
  latitude ±90, in steps of 120° of longitude so that no step is ambiguous),
  so it covers the cap it means and not a ring round it.
- The estimate's grid is described by its south-west corner and its steps;
  the note in the file says to take 360 off a longitude past 180.

Geometry that does not cross is written exactly as before. The offline map
needed no change: it already measured longitudes from the first point drawn.
The Apple map draws the cut pieces. Two limits remain: the strength estimate
is not worked out for points beyond 89° of latitude, and the bearing fix is
not worked out at a pole itself.

### Checked, and not checked

Generated bearings only: exact bearings from three places cross within half a
metre of the transmitter; with 5° errors from five places the 95 % ellipse
held the transmitter in 93 % to 99.5 % of 400 runs; across the 180° meridian;
at 80° north and south; parallel, nearly parallel, one-spot, diverging and
loose bearings are refused with their reason; KrakenSDR files built from the
documentation; the journal, an interrupted write, old sessions, GPX and KML.
Added with the commands: every command in the Stream Deck, MIDI and tuning
device lists; spoken and typed bearings; bearings added to a stopped and to
an opened session, with the file's earlier bytes compared; a torn last line;
a file exactly as an earlier build wrote it; lines, wedges, ellipses, rings
and estimate areas at 179.9° E and 179.9° W, at 88.5° and round both poles;
GPX, KML and the estimate GeoJSON across the meridian; the import preview.
**Not checked:** a real bearing, a real KrakenSDR log, the panel and the map
on screen, Apple Maps drawing (including the cut pieces at the meridian),
Google Earth or a GPS program opening the exports, a Stream Deck, MIDI
controller or keypad pressing the keys, the spoken prompts by ear, and use in
a vehicle.
