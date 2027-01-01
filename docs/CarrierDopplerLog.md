# Carrier Doppler Log

Issue #741. A standard-frequency station such as WWV, WWVH or CHU sends a
carrier whose frequency is known to parts in 10¹³. By the time it reaches
you it has been bent through an ionosphere that is rising, falling and
thickening, and it arrives a fraction of a hertz high or low. That shift is
largest at dawn and dusk, during an eclipse and after a solar flare. Logging
it once a second for a day gives a picture of the ionosphere over the path,
and the same measurement is what a frequency-measuring test asks for.

HermitSDR measures the carrier from the samples the receiver already has and
writes one line a second: UTC, the apparent frequency offset in hertz, the
level, and how good the reading is.

Open **Decode ▸ Signal Analysis ▸ Carrier Doppler Log**.

## Receive only, and it never tunes the radio

The log is a spare look at the I/Q the receiver is already sampling. It does
not tune, retune or command the radio, it changes nothing in the receive
chain, and nothing you hear is affected. A carrier is measured while it is
inside the sampled span (the inner 92 % of it; the edges are the radio's
filter skirt). When you tune so that a listed carrier falls outside the span,
that carrier shows **Out of span**, one line saying so is written, and the
log waits for it to come back. You can tune freely inside the span: each
move of the span centre costs that carrier a few seconds of readings (the
averaging time) and nothing else.

Nothing is measured while the transmitter is keyed, while a recording is
being replayed, or while the receiver is stopped. Each of those is one line
in the file and then a gap. "Replayed" covers an IQ recording, Demo Mode
and the time machine when it is half a second or more behind: in all three
the receiver is working on samples from another time, and a reading
stamped now would be wrong. Decode a Recording never feeds the log.

The log is **off** until you press **Start**. Start and Stop are
remembered: if the log is running when HermitSDR closes, it starts again by
itself at the next launch, as soon as a radio is connected and delivering
samples — not before, not on a recording or in Demo Mode, and not while
transmitting. Until then the window says it is waiting and offers **Do Not
Resume**. When it has started, a notice appears on the main window and the
log window shows "Started by itself at HH:MM UTC" until you next press
Start or Stop. A settings backup does not carry Start / Stop, and restoring
one never starts or stops the log.

## What the number means

The offset is the carrier's apparent frequency **against this radio's own
clock**. Two things follow.

- The **shape** over time — the Doppler — does not depend on the radio's
  clock being exact, only on its being steady over the minutes you are
  looking at. Any radio with a decent oscillator shows the dawn and dusk
  swings.
- The **absolute value** is only as good as the radio's frequency reference.
  A radio whose oscillator is 0.2 parts per million fast reads a 10 MHz
  carrier 2 Hz low. For an absolute figure the radio needs a GPS-disciplined
  reference (a GPSDO on its 10 MHz input) or a calibration.

HermitSDR cannot tell whether a radio is locked to an external reference: no
radio reports that to it. For an RFSpace NetSDR the window says whether the
reference-lock option is fitted, which is all the radio reports. The window
states this under the plot.

The radio's tuning also moves in steps (about 0.03 Hz for a 122.88 MHz clock
and a 32-bit tuning word). The offset is measured against the frequency the
app asked for, so a fixed error of up to half a tuning step can be in the
figure. It does not change the shape.

### A local reference to subtract

If a second carrier that you know to be on frequency is inside the same span
— a GPS-disciplined signal generator or a GPSDO harmonic in the shack — list
it too and pick it under **Reference**. A clock that is off by a fraction ε
moves every reading by ε times that carrier's frequency, so the reference's
offset is scaled by the ratio of the two frequencies and taken away from the
others. The window and the plot then show the corrected figure, and the file
has both: `offset_hz` (against the radio's clock) and `corrected_hz`. A
second with no reading of the reference has no corrected figure.

This assumes the reference really is on frequency and reaches the radio
without Doppler of its own. Another distant station is not a reference.

## Carriers

Up to four carriers are measured at once, each in its own narrow channel off
the same samples. The station list is the Time Signal decoder's HF carriers:
WWV / WWVH on 2.5, 5, 10, 15, 20 and 25 MHz and CHU on 3.330, 7.850 and
14.670 MHz. Any other steady carrier can be typed in MHz with a label of
your own. Frequencies are as the dial shows them, so a transverter profile
is taken into account, and through an inverting converter the offset is
reported in the antenna's sense (high is high).

WWV and WWVH share 2.5, 5, 10 and 15 MHz. Where both are heard, the reading
is of the stronger, or a blend if they are within half a hertz of each
other: the log cannot tell them apart.

## Settings

- **Channel** (±2, 5, 10, 20 or 40 Hz; default ±5): how far either side of
  nominal a carrier is looked for. It must be wide enough for the radio's own
  frequency error plus the Doppler. Narrower keeps neighbours out.
- **Averaging** (1, 2, 4 or 8 s; default 4): the stretch of signal each
  reading is fitted over. There is a reading every second whatever this is,
  so with four seconds consecutive readings share three quarters of their
  signal. Longer is finer on a weak carrier and slower to follow a quick
  change.
- **Reference**: the radio's clock, or one of the listed carriers.

## How it measures

Each carrier's nominal position is mixed to 0 Hz and decimated in two
filtered stages to about 800 Hz. Once a second, the last *averaging time* of
that channel is Hann-windowed and Fourier transformed (zero-padded at least
four times), the strongest line inside the channel is found, and its
frequency is refined on the transform itself. That is the frequency that
best fits the carrier's phase advance over the window — the phase-slope
estimate, done in a way that does not need the phase of a noisy signal
unwrapped. The level is the power of that line, corrected for the channel
filter and read through the same calibration as the S-meter (dBm, or dBFS on
a feed with no level calibration). The quality figure is the carrier's power
over the noise power in 1 Hz, with the noise taken as the median over ±40 Hz.

Every carrier is read at the same instants (whole seconds of the sample
count), and a reading is stamped with the UTC of the middle of the stretch it
was fitted over.

### When it gives no reading

A second with no reading is a line with **empty cells**. It is never a zero
and never the last value repeated.

- **Too weak.** A line must stand 13 dB above the noise in the analysis
  bandwidth to be taken up, and 11 dB to go on being followed. With four
  seconds of averaging that is a carrier about 9 dB above the noise in 1 Hz.
- **A fade with a phase reversal.** When a carrier's amplitude passes through
  zero and its phase flips inside the window, its spectrum splits into two
  lines about 0.2 Hz apart and there is no single frequency to report. A
  reading is dropped when a second line of similar strength stands within
  1 Hz of the first, or when the line has lost 7 dB in two readings (a
  phase reversal does both), and readings resume when it has passed. A
  fast, deep fade without a reversal is dropped by the same rule.
- **A neighbour.** Once a carrier is being followed, only a line within 1 Hz
  of its last reading is accepted. A second carrier elsewhere in the channel
  is not jumped to while the first fades. If the first stays away for more
  than 30 seconds the whole channel is searched again, and whatever is found
  gets a new **track** number in the file, so a step in the plot can be told
  from a drift.

### Resolution and bias

These are pinned by `CarrierDopplerEstimatorTests` on generated signals.
"dB in 1 Hz" is carrier power over the noise power in a 1 Hz bandwidth.

| Carrier over noise in 1 Hz | Averaging | Error of one reading (RMS) |
| --- | --- | --- |
| 20 dB | 4 s | under 10 mHz (theory 7.5 mHz) |
| 40 dB | 4 s | under 1.2 mHz (theory 0.75 mHz) |
| 40 dB | 1 s | under 9 mHz (theory 6 mHz) |

The error falls as the averaging time to the power 3/2 and as the square
root of the carrier-to-noise ratio. Each reading carries the error the noise
alone would give at its own signal-to-noise ratio (`sigma_hz`), and the test
checks that figure against the measured scatter.

- **Bias**: under 0.5 mHz anywhere in the channel on a strong carrier, and no
  measurable bias while the carrier swings ±1 Hz over ten minutes.
- **The issue's acceptance signal** — a ±1 Hz sinusoidal drift over ten
  minutes at 20 dB in 1 Hz — is followed within 10 mHz RMS with no gaps. At
  0 dB in 1 Hz fewer than one reading in fifty carries a frequency, and none
  of them is wrong by more than 0.3 Hz.
- **Two carriers closer than about 2 / averaging time** (0.5 Hz at four
  seconds) are one line to it. A carrier 3 Hz away and 6 dB weaker moves the
  reading by less than 4 mHz.
- **Level**: within 0.1 dB of a generated carrier's, including at the edge of
  the ±40 Hz channel.

What can still spoil a reading: a dropped network packet from the radio is a
step in phase and can put one averaging time of readings off by a few tenths
of a hertz; and a noise blanker that is switched on rewrites the samples the
log sees.

## The plot

Choose one carrier and a span of 10 minutes, 1 hour, 6 hours or a UTC day.
The plots show offset in hertz and level against UTC. Each column shows the
mean and the lowest-to-highest range of its readings. A break in the line
is time with no reading.

On **UTC day**, dashed lines and sun symbols mark sunrise and sunset at the
centre of your current station grid. Both times are in UTC, so sunset can
come first. The calculation uses the same horizon as [Moon & Sun](MoonSun.md).
An unset or invalid grid leaves the marks off. At high latitudes a day can
have just one crossing or none. These are times at the receiver. The log
cannot always tell which transmitter you heard to find a path midpoint.

The live plot holds the last 24 hours (86,400 lines a carrier) and starts
empty after a restart. **Open Log File…** reads a `.csv` or the single
gzip stream in a `.csv.gz` directly, leaving the file alone. Both the file
and the expanded text must fit within 64 MB (67,108,864 bytes). A truncated
stream, bad checksum or trailing data rejects the whole file. For a file
spanning several days the day plot uses the first day for that carrier.
Shorter spans end at the last reading. **Back to Live** returns to the
current history.

### Measuring a frequency test

1. Select the test carrier under **Plot**. If using a local **Reference**,
   set it before the test so the log records the correction.
2. Turn on **Measure interval (FMT)**. The fields start with up to a minute
   ending at the latest visible line. Type the start and end in UTC, for
   example `2026-12-19 23:59:30` to `2026-12-20 00:00:30`. The first instant
   counts and the last is excluded. The visible part of that interval is
   shaded on both plots. Changing the plot span leaves the marks fixed.
3. Read the mean offset, sample standard deviation (1σ) and count. Add the
   signed mean to the nominal frequency for the measured frequency. Turn
   off **Measure interval (FMT)** to return to the whole span.

The helper counts individual tracked readings whose centre timestamps fall
inside the marks, including those outside the visible span if still in
memory. A gap contributes nothing. One reading has no sample standard
deviation. Adjacent readings can share samples, so the spread describes the
scatter and does not measure the accuracy of the mean.

Live measurements use only readings made with the selected reference.
The reference carrier itself is measured against the radio's clock. An
opened file uses its recorded reference regardless of the current settings.
Where a reference was in use the helper takes `corrected_hz` once and
skips missing corrections. If the file contains a change of reference,
mark a shorter interval that uses just one.

## The file

Press the **LOG FILE** chip in the window, or switch on **Carrier Doppler
readings** in Settings ▸ File Save Locations. The file is written like every
other decoder log (`docs/FileSaveLocations.md`): the default folder is
`Carrier Doppler` in the master log folder, a new file starts each UTC day
unless you choose otherwise, and the keep, size and compress choices apply.
Lines are written only while the log is running. One day of one carrier is
about 9 MB before compression.

`hermitsdr-carrier-doppler_2026-12-19_001.csv`:

| Column | Meaning |
| --- | --- |
| `time_utc` | Middle of the stretch the reading was fitted over, to a millisecond |
| `nominal_hz` | The carrier's nominal frequency, as the dial shows it |
| `label` | Your name for it |
| `status` | `tracked`, `weak`, `out-of-span`, `no-samples`, `transmitting` or `replay` |
| `offset_hz` | Apparent offset from nominal against this radio's clock; empty when not measured |
| `corrected_hz` | The same with the reference carrier taken out; empty with no reference |
| `level`, `level_unit` | Carrier level, and `dBm` or `dBFS` |
| `snr_db_hz` | Carrier over noise in 1 Hz, dB. On a `weak` line, that of the best line that was rejected |
| `sigma_hz` | The 1σ error the noise alone gives a reading at that signal-to-noise ratio |
| `track` | Goes up by one each time the carrier is found afresh |
| `average_s` | The averaging time |
| `reference_hz` | The reference carrier's nominal frequency; empty = the radio's clock |

## Not yet done

Issue #741 also discusses path-midpoint marks, recording the radio's
reference state in the file and automatically reloading today's file after
a restart. These remain open.

## What has and has not been checked

Checked: the estimator, the tap, the model, the reference subtraction, the
CSV and the plot, by package tests on generated I/Q (drift, fading, noise
down to 0 dB in 1 Hz, a weaker and a much stronger neighbour, loss of signal,
retuning inside the span, a carrier leaving the span, transmit and stop), and
a three-day run of the history for bounded memory. The interval tests cover
UTC midnight, missing corrections and changes of reference. Other fixtures
cover station horizon crossings and bounded gzip import.

Not checked: an off-air WWV or CHU carrier; the window on screen; a 24-hour
run in the app; any radio's actual clock.
