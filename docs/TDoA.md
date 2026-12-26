# TDoA Location: where an HF transmitter may be, from GPS-timed recordings (#750)

**Radio ▸ External Radios & Field ▸ TDoA Location…** estimates the position of
a transmitter from the *time difference of arrival* of its signal at several
receivers. This first milestone is **offline**: you supply the recordings.
HermitSDR does not connect to any KiwiSDR, to kiwisdr.com or to any other
service for this, and nothing leaves the Mac. Receive only.

The result is a **model estimate, not a fix**. On HF the signal reaches the
receivers by the ionosphere, and the height it reflected at during that minute
is not known. Read the *Limits* section before trusting a pin.

Status: built and tested on generated recordings only (a synthetic transmitter,
receivers and noise with known geometry). It has not yet been run on recordings
from real receivers. See *What is assumed about the KiwiSDR file*.

## What you need

- **Two to six I/Q recordings of the same signal**, made at the same moment on
  the same centre frequency, by receivers in different places. Three or more
  receivers that are not in a line are needed for a point; two give a band.
- **GPS-timed samples** in each recording. Two kinds of file are accepted:
  1. A **KiwiSDR I/Q WAV file recorded with GPS time stamps** (the browser's
     I/Q recorder with GPS stamps on, or `kiwirecorder` with `--kiwi-wav` in
     I/Q mode). Such a file has a small `kiwi` chunk ahead of every `data`
     chunk, one per network packet.
  2. **Any two-channel WAV I/Q or SigMF recording** whose start time is known:
     the SigMF `core:datetime`, an `auxi` chunk, a start time in the file
     name, or a time you type. Such a file has no proof of its timing, so you
     state how far its clock may be off and the estimate is widened by that.
     A typed time is only useful when the recorder was itself timed by GPS:
     one millisecond is 300 km of path.
- **Each receiver's position**: latitude and longitude in decimal degrees, or
  a Maidenhead locator (a six-character locator is only good to about 5 km).
  A SigMF recording's `core:geolocation` is used when the field is left empty.
  A KiwiSDR WAV file does not carry the receiver's position; type it.

## Using the window

1. **Add Recordings…** and pick the files. Each line shows the file's rate,
   length, centre, start, where its timing comes from, how many packets have a
   stamp, the largest "last GPS solution" value and the sample rate measured
   from the stamps.
2. Type each receiver's position.
3. Set the **Stretch** (2 to 60 s) and, if the transmitter was not on the air
   at the start, **After** (seconds to skip). Set the **Band** to the part of
   the recording the signal occupies, in hertz from the centre (for example
   300 to 2700 for upper-sideband speech); other stations in the recording
   otherwise take part in the comparison.
4. Choose the **Path** model and the **Allowance** (below).
5. **Locate**. The job runs in the background with a progress bar; **Cancel**
   stops it at its next check.
6. Read the **Pairs** list: delay, its standard deviation, peak height over
   the floor, the size of the next peak, and a small picture of the
   correlation. A pair that was not used says why.
7. The map shows the receivers, each used pair's equal-delay curve, the 90 %
   area (dashed) and 50 % area (solid), and a diamond for the estimate when
   one is given. The line under the map says what the result is and, when
   there is no pin, why.
8. **Export** writes `TDoA-<UTC of the stretch>.geojson`, `.kml` and `.csv`
   to the Exports folder (Settings ▸ File Save Locations).

## Method

### 1. Sample times

For a KiwiSDR file, every `data` chunk with a `kiwi` chunk ahead of it gives
one pair (index of the chunk's first sample, GPS time). Consecutive chunks
whose stamps agree with the sample count to within 1.5 sample periods form a
*run*. Inside a run of at least eight chunks and one second, the time of
sample *n* is the least-squares line through the stamps,

    t(n) = t0 + n / fs

which also measures the receiver's real sample rate `fs` (a KiwiSDR's is not
exactly its nominal 12 000 Hz). A shorter run uses the file's nominal rate
from its first stamp. Where packets were dropped the stamps jump and the
samples do not: a new run starts there, and the missing time is left empty.

A recording is **refused, with the reason**, when:

- it has no stamps and no start time;
- its stamps give only the second of the GPS week and nothing gives the date
  (type the start time; the file's modification date is used as a last
  resort and the line says so);
- its stamps do not follow its samples (many short runs, or time going
  backwards);
- the rate measured from the stamps is more than 0.2 % from the file's rate;
- a stamp in the stretch has a "last GPS solution" value above the **GPS
  limit** (default 5; 255 turns the check off);
- it has no position, is tuned more than 1 Hz from the first recording, does
  not share at least 2 s with the others, or has samples for less than 90 %
  of the stretch.

GPS time is converted to UTC with the 18 leap seconds in force since 2017.
The same constant applies to every stamped file, so it cancels between them;
it matters only when a stamped file is compared with one timed in UTC.

### 2. One time grid

The stretch starts when the last recording starts (plus **After**) and is at
most 2^20 samples long. Its sample rate is the lowest file rate among the
recordings. Every recording is interpolated onto that grid with a
Hann-windowed sinc (32 taps, or more when a faster file is being filtered
down), tabulated at 1024 positions between two samples. The timing error of
this step is below 1/2000 of a sample.

### 3. Delay of each pair

Generalised cross-correlation (Knapp and Carter, 1976). The grid is cut into
Hann-windowed segments of about one second (a power of two, at least four
times the longest delay searched), half overlapping. For each segment, with
`A(f)` and `B(f)` the transforms of the two recordings,

    G(f) = W(f) · A(f) · conj(B(f))     for f inside the Band, else 0
    r(τ) = inverse transform of G(f), on a lag grid four times finer than the samples

with the weighting `W`:

- **Plain**: `W = 1`. Frequencies count by their power. The default; right
  for a signal narrower than the recording.
- **Phase only (PHAT)**: `W = 1 / |A · conj(B)|`. Every frequency in the band
  counts alike. Sharper for a signal that fills the band, worse for one that
  does not, because empty frequencies then carry only noise.

The segments' `|r(τ)|²` are added. Adding squared magnitudes, not complex
values, means a tuning difference of a few tenths of a hertz between two
receivers does not cancel the sum. A difference of about 1 Hz or more spoils
the match inside a one-second segment.

Delays are searched out to `1.15 × (distance between the two receivers) / c +
3 ms`. The delay is the peak, refined by a parabola through its neighbours,
and is *arrival at the first receiver minus arrival at the second*.

Quality figures, all shown and exported:

- **Peak over the floor**: (peak − median) / (1.4826 × median absolute
  deviation), over the lags searched.
- **Next peak**: the highest value outside the main lobe, as a share of the
  peak (both above the median).
- **Width**: the peak's width at half height.
- **Standard deviation** taken for the delay:
  `width / 2.355 / sqrt(max(1, peak / minimum peak))`, never less than 0.05
  of a sample. This is deliberately not the theoretical best case.

A pair is **not used** when the peak is under 8 over the floor, when the next
peak is more than 70 % of it (ambiguous, as with a signal that repeats), when
the peak sits at the edge of the delays searched, or when the stretch is too
short for the distance between the receivers.

### 4. From delays to an area

For a candidate place `P` the model predicts, for receivers *i* and *j*,
`T_i(P) − T_j(P)`, where `T` is the path delay:

- **Along the ground**: `T = R·θ / c`, with `θ` the angle between `P` and the
  receiver at the Earth's centre, `R = 6371.0088 km`, `c = 299 792.458 km/s`.
- **Reflected at a height** `h`: the fewest equal hops `n` that reach
  (`n = ceil(θ / θmax)`, `θmax = 2·acos(R / (R + h))`), each hop two straight
  legs to a mirror at height `h` over a spherical Earth:

      leg = sqrt(R² + (R + h)² − 2·R·(R + h)·cos(θ / 2n))
      T   = 2·n·leg / c

The measured delay `d_ij` is taken to differ from the prediction by a normal
error with

    s_ij² = (correlation standard deviation)² + (clock uncertainties)² + (Allowance)²

and the log-probability of `P` is

    log L(P) = −(1/2) · (2/N) · Σ_pairs ((d_ij − (T_i − T_j)) / s_ij)²

The factor `2/N` is there because all `N(N−1)/2` pairs are used although only
`N − 1` delays are independent; with equal errors it makes the sum the right
one. Each grid cell's probability is `exp(log L)` times the cell's area
(`cos(latitude)`), normalised to 1. The grid starts as a 160 × 160 box around
the middle of the receivers reaching the **Search** radius, and is refined up
to five times onto the part that holds 99 % of the probability. While the
cells are coarse, the cell size is added to `s_ij` so a narrow peak cannot
fall between cells.

Drawn and exported: the curve `T_i − T_j = d_ij` of each used pair (the
"hyperbola"; with the reflection model it is not drawn across a change in hop
count), the smallest areas holding 50 % and 90 % of the probability, and the
most probable cell as the estimate.

### 5. When there is no pin

The area is still drawn, but **no best estimate is given** when:

- only **two receivers** have a usable delay: the result is a band;
- the receivers lie **nearly in a line** (within 0.5°, or 5 % of their spread,
  of one great circle): the mirror image across the line fits equally;
- the delays **disagree round a triangle** of receivers
  (`d_ij + d_jk + d_ki` should be zero whatever the clocks did): one pair has
  locked to a wrong peak;
- the 90 % area **runs off the search area**;
- the 90 % area is in **separate pieces**;
- the 90 % area is **longer than 1500 km**;
- the delays miss the best place by more than three standard deviations: the
  model does not fit these paths.

## Limits: read before trusting a result

- **The path model is the main error.** A one-hop F-layer path over 1000 km at
  300 km height is about 186 km (0.62 ms) longer than the ground distance.
  Differences between receivers cancel part of this, not all. The real height
  varies with the hour, the season, the frequency and the path, and paths can
  take one hop to one receiver and two to another. The **Allowance** (default
  0.5 ms per pair) is a guess at this error, not a measurement.
- **Ground wave and sky wave together**, or several sky-wave paths, give
  several correlation peaks. The second-peak check refuses the clear cases;
  it cannot tell which peak is the right one.
- **Narrow signals locate poorly.** The peak is about `1 / bandwidth` wide: a
  3 kHz voice signal gives a peak about 0.3 ms (100 km) wide. A bare carrier
  has no peak at all and is refused.
- **Other stations in the recording** correlate too. Set the Band.
- **Receivers must be tuned alike.** More than about 1 Hz apart and the match
  fails.
- **A typed start time** is not GPS timing. Unless the recorder was
  disciplined, the clock uncertainty you would have to enter makes the area
  cover the map, and the window will say so rather than give a pin.
- Nothing here measures the height of the ionosphere, the mode of
  propagation, or the receivers' own delays (antenna cables, filters).
  KiwiSDRs of the same design have nearly equal delays, which cancel.
- Six recordings at most; 60 s at most; lowest file rate among the recordings.

## What is assumed about the KiwiSDR file

The `kiwi` chunk is read with the layout HermitSDR's I/Q import already uses
(`docs/IQImport.md`, `IQImportKiwiStamp`): 10 bytes — UInt8 "last GPS
solution", UInt8 pad, UInt32 GPS seconds, UInt32 GPS nanoseconds — one chunk
ahead of each `data` chunk. The public kiwiclient README says only that the
file "contains non-standard WAV chunks with GNSS timestamps" and points to a
source file for the details. **That source file was not read for this
feature**, so two things are assumed and are flagged for confirmation against
a real recording:

1. The stamp is the time of the **first sample of the `data` chunk that
   follows it**.
2. The first byte is the **age in seconds of the receiver's last GPS
   solution** (so a small number is fresh). The GPS limit is applied to it on
   that reading, and can be turned off.

Both seconds encodings are accepted (seconds since the GPS epoch, and seconds
within the GPS week). The check that stamps advance with the sample count
needs neither assumption and catches stamps that are not tied to the samples.

If either assumption is wrong for real files, delays between KiwiSDRs would
still be right when every receiver's stamps are offset alike (assumption 1),
and the GPS limit would refuse or accept the wrong files (assumption 2).

## Exports

- **GeoJSON**: receivers (points), each pair's curve (`MultiLineString`), the
  90 % and 50 % areas (`MultiPolygon`), the estimate (point, only when given),
  and at the top level the statement that this is a model estimate, the
  status and reason, the stretch, every assumption (model, height, Earth
  radius, speed of light, allowance, weighting, band, limits), every
  recording (file, position, time source, stamps, measured rate, problem) and
  every pair (delay, standard deviation, quality figures, whether used), and
  the probability grid. Longitudes run on past ±180 where an area crosses the
  date line.
- **KML**: the same shapes for Google Earth and similar. No icon or other
  resource is referenced from the network.
- **CSV**: one line per pair, one per recording, then the status, the
  estimate and the model.

## Bounds

At most 6 recordings · stretch 2 to 60 s and at most 2^20 grid samples per
recording (8 MB each) · at most 2^22 of a file's own samples in memory at once
· at most 2^20 `data` chunks indexed per file and 4096 runs · correlation
segments at most 2^17 samples · likelihood grid 160 × 160, at most six stages ·
curves traced on a 360 × 360 grid. Six 30-second 12 kHz recordings (15 pairs)
complete in a few seconds on an Apple silicon Mac; the test suite allows 60 s
in a debug build on a busy machine. The job checks for Cancel between files,
between correlation segments and between grid rows.

## Not in this milestone

Gathering the recordings inside HermitSDR from other people's receivers. That
needs the owner's decision on etiquette and the shared-receiver rules in
`docs/KiwiSDR.md`, and is a separate piece of work. The kiwisdr.com TDoA
service is not used and will not be.

## Sources

- KiwiSDR TDoA as a public feature, and that it rests on GPS-stamped I/Q:
  <https://www.rtl-sdr.com/kiwisdr-tdoa-direction-finding-now-freely-available-for-public-use/>
  and the GNU Radio Conference paper the issue cites,
  <https://pubs.gnuradio.org/index.php/grcon/article/download/98/62>
  (only its section titles could be read here; nothing in this feature
  depends on its text).
- kiwiclient README (the `--kiwi-wav` option, GNSS-stamped WAV chunks):
  <https://github.com/jks-prv/kiwiclient/blob/master/README.md>. Documentation
  only; no source file of kiwiclient, of the KiwiSDR TDoA extension or of any
  other program was read, and no code was taken from anywhere.
- C. H. Knapp and G. C. Carter, "The generalized correlation method for
  estimation of time delay", IEEE Transactions on Acoustics, Speech, and
  Signal Processing 24(4), 1976 (plain and PHAT weightings).
- Hyperbolic multilateration and the mirror model of a sky-wave hop (virtual
  height, spherical Earth) are textbook material, e.g. K. Davies,
  "Ionospheric Radio" (1990), chapter on oblique propagation.
- SigMF specification, Global Object `core:geolocation` and Captures
  `core:datetime`: <https://github.com/sigmf/SigMF/blob/main/sigmf-spec.md>.
- GPS epoch (1980-01-06T00:00:00Z) and the GPS–UTC offset of 18 s since
  2017-01-01: IS-GPS-200 and IERS Bulletin C.

Code: `HermitSDR/Integration/TDoA/` (recordings and stamps, correlation,
solver, job, export), `HermitSDR/App/TDoAModel.swift`,
`HermitSDR/Views/TDoAView.swift`, `HermitSDR/Views/TDoAMapView.swift`. Tests:
`Tests/DSPTests/TDoATests.swift`.
