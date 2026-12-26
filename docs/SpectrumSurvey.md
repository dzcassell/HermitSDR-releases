# Spectrum survey

**Radio → Scanning & Recording → Spectrum Survey…** draws a frequency range
as one trace, again and again, and keeps the sweeps: a heat map with
frequency across and time down, and a CSV file other plotting tools read.
Use it to see where the activity or the interference is, and when.

It is receive only, and in this first version **it retunes nothing**. It
reads the spectrum the receiver is already producing, so it also works in
Demo Mode and on a replayed IQ recording, and it can run beside your own
listening.

## What it can survey

| Source | Range | Level |
| --- | --- | --- |
| Sampled span | The span the panadapter shows, less its edges | dBm at the antenna on a calibrated radio, dBFS otherwise |
| Bandscope | 0–61.44 MHz in 30 kHz steps, on radios that have a bandscope (ANAN) | dBFS, not calibrated |

The bandscope sends data only while the **Bandscope** window is open; keep
it open for a bandscope survey.

**Stepping across a range wider than the sampled span is not offered yet.**
The stitching for it is built and tested (each step's trusted middle part
is used, its edges are dropped, and a signal on the join between two steps
is drawn once), but every way the app has today to move the sampled span
also moves the dial, and the dial is what the transmit frequency, CAT and
the band data sent to amplifiers and antenna switches follow. A survey
must never touch those, so it waits for a span move that leaves the dial
alone. To see more spectrum now, raise the sample rate or use the
bandscope.

## Setting it up

- **Start MHz / Stop MHz**: the range. **Use sampled span** fills in the
  trusted part of what the receiver is sampling now.
- **Resolution kHz**: the width of one point of the trace. Each point shows
  the strongest part of the spectrum inside it, so a carrier keeps the
  level the panadapter shows for it. A survey holds up to 8,192 points.
- **Rows averaged** (1–200, default 8): how many spectrum rows are averaged,
  in power, for each sweep. The display's own averaging setting (Fast,
  Slow, Peak) applies first.
- **Sweep every s**: start one sweep this often, for a long record. 0 takes
  one sweep after another.
- **Trusted span %** (50–95, default 80): the middle part of the sampled
  span that is used. The rest is in the receiver's filter skirts.
- **Remove the centre spike**: replaces the three spectrum bins at the
  centre of the sampled span with their neighbours, for receivers that show
  a spike there (RTL-SDR, Airspy, SDRplay). A real signal exactly on the
  centre is hidden with it. Off by default.

Under the settings the window says how many points and how long one sweep
will take. **A signal shorter than one sweep can be missed**, and with
*Sweep every* set, so can anything between two sweeps.

## Reading it

The upper plot is the stitched trace: the latest sweep (white), the average
of every sweep (cyan) and the peak hold (orange). The lower plot is the
heat map, oldest sweep at the top. Move the pointer over it to read the
frequency, the level and the UTC time of that sweep. **Click to end the
survey and tune there**; **Tune to strongest** does the same for the
strongest point of the peak hold without the pointer.

## What is kept

The newest 1,000 sweeps, and fewer for a long trace: at most 4,000,000
stored points, about 16 MB. At 8,192 points that is 488 sweeps. Older
sweeps leave the heat map and the CSV file; the average and the peak hold
still include them. Nothing is saved until you export, and the sweeps are
gone when HermitSDR quits or you start another survey.

With *Sweep every* at 60 s, 1,000 sweeps is about 16 hours.

## CSV

**Export CSV…** writes the stored sweeps in the column layout of
`rtl_power`, one line per sweep, oldest first, with no header line:

```
date, time, low Hz, high Hz, step Hz, rows averaged, level, level, …
2026-12-25, 14:03:22, 14152000, 14248000, 1000.00, 8, -118.42, -117.90, …
```

Date and time are **UTC**, at the end of the sweep. The sixth column is the
number of spectrum rows averaged (in `rtl_power` it is a sample count;
plotting tools do not use it). Levels are in the unit the window shows,
which is also in the suggested file name (`…-dBm.csv` or `…-dBFS.csv`).

## When it will not start, and what stops it

Start is refused — and a running survey ends — while the transmitter is
armed, keyed, tuning or owned by a program, while the time machine is not
live, with a transverter active, and on a shared public receiver (KiwiSDR).
It is also refused when the range is not inside the trusted part of the
sampled span.

Tuning by hand does not stop it. If the sampled span moves so that it no
longer holds the whole range, the survey waits and carries on when the
range is covered again. A disconnect or quit ends it.

## Not established without a radio

The stitching, the join between steps, edge and centre-spike handling, the
store's limit, the CSV layout and the start and stop rules are tested
against a synthetic receiver (`SpectrumSurveyTests`). Still to be checked
on a radio and on screen: levels against the S-meter, the bandscope
source, the window's layout, and the time a sweep really takes.
