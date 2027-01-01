# Meteor Echoes

*Decode ▸ Signal Analysis ▸ Meteor Echoes.* Issue #739. Receive only.

A meteor leaves a trail of ionised air that reflects VHF radio for a
moment. If you leave a receiver on the frequency of a strong transmitter
that is too far away to hear directly, each meteor in the right part of the
sky makes that transmitter audible for a fraction of a second, sometimes
for several seconds. Counting those "pings" by the hour shows the daily
rhythm of meteor activity and makes a shower stand out.

The counter reads the dial and the samples the radio is already delivering.
Only **Tune Carrier** requests a dial change. Opening the window, choosing
a preset, starting the counter and resuming it all leave the dial alone.

**State of testing.** Every rule below has been tested on signals
generated inside the test suite: noise, echoes of known length and
strength, clicks, steady tones, a sliding tone. It has not been tried on a
real meteor echo, and the window has not been looked at on a screen by the
person who wrote it. The generated echoes follow the usual textbook shapes
(an abrupt start and an exponential decay; a longer, fading one), and real
echoes are more varied than that. Until someone has run it on a real
carrier for a few days, read the counts as an instrument still to be
checked.

## What you need

- A transmitter that is on the air all the time, on VHF (roughly 40 to
  150 MHz), some 500 to 2000 km away, so that it is below your horizon.
  People use distant FM broadcast stations on a frequency that is empty
  where they live, the remaining analogue TV carriers, beacons, and in
  Europe a space-surveillance radar near 143 MHz. The editable examples
  below give frequencies to investigate. Check current activity yourself.
- A receiver for that frequency and a simple antenna pointed toward it.
- A channel that is quiet where you are. A local station on the same
  frequency makes the method useless.

## Choosing an illuminator

An illuminator is the distant signal you want the trail to reflect. The
initial list gives three editable examples. **No entry indicates that a
station is on air or usable from your location.**

| Example | Region | Frequency |
| --- | --- | --- |
| [GRAVES radar](https://www.camras.nl/en/use/astronomy/meteors/observing-meteors-with-radio/) | Europe | 143.050 MHz |
| [FM channel 201](https://www.law.cornell.edu/cfr/text/47/73.501) | North America | 88.100 MHz |
| [Analogue TV channel 2 video carrier](https://fcc.report/IBFS/SES-LIC-20190619-00794/1740895.pdf#page=1) | North America | 55.250 MHz |

Use **Add…** or **Edit…** to enter a short name, optional region and
carrier in MHz. A point or comma works as the decimal separator. Use up
to six decimal places for whole hertz. **Delete** is in the editor. The
list holds 64 entries and remembers the selection, even if you delete
every example. Neither saving nor choosing an entry tunes the radio.

To move the live receiver, select an entry and press **Tune Carrier**.
This uses the active transverter, checks the receiver range and adjusts
**Carrier from dial** for any tuning-grid rounding. It leaves Count Echoes
as it was. Disconnects, replay, a locked dial, an armed or busy transmitter
and out-of-range targets prevent this action. You can always tune manually.

## Using it

1. Tune the dial to the transmitter's carrier. If you like to hear the
   echoes as tones, tune in USB 1000 Hz below the carrier and set
   **Carrier from dial** to +1000 Hz.
2. Open the window and turn **Count Echoes** on. After a second the status
   line reads "Counting." and shows the noise level.
3. Leave it. The radio must stay on that frequency; if you retune, the
   window follows the dial and counts whatever is there.

Counts are kept as long as the app runs with the switch on, with the
window open or closed.

**Across launches.** The switch is remembered. If Count Echoes is on when
HermitSDR closes, counting starts again by itself at the next launch, as
soon as a radio is connected and delivering samples — not before, and not
on a recording or in Demo Mode. Until then the window says it is waiting
and offers **Do Not Resume**. When it has started, a notice appears on the
main window and the Meteor Echoes window shows "Started by itself at
HH:MM UTC" until you next use the switch. It resumes on whatever radio and
frequency you connect: check the dial. A settings backup does not carry
the switch, and restoring one never starts or stops the counting.

**Local transmit pauses counting.** The receiver stops feeding the counter
when the station keys and waits for local RF to end. The next status check
resumes counting if Count Echoes is still on and no recording is playing.
This leaves the saved preference unchanged.

**Recordings are not counted.** While a recording is played back through
the app (an IQ recording, or Demo Mode), counting pauses: the status line
reads "A recording is playing", nothing of it is added to the events, the
hourly counts, the charts, the exports or the event log, and the time it
plays for is not counted as time observed. Counting goes on by itself when
the radio is receiving again, from a fresh warm-up. The time machine
(listening a few seconds or minutes behind) does not pause it: the counter
reads the live samples, not the delayed ones you hear. Decode a Recording
never feeds the counter.

## What is an echo

The window watches a narrow band around the carrier (**Band**, ±500 Hz
unless changed, ±100 to ±1000 Hz) in the samples of the span, before any
audio filter, AGC or squelch. It takes a spectrum about 125 times a second
with bins 22 to 44 Hz wide (31 Hz at most sample rates) and applies these
rules:

- **Noise.** The running noise level is taken from all the bins of a
  channel a few kilohertz wide, in a way that neither an echo nor a click
  moves, and follows slow changes over about five seconds.
- **Threshold.** A bin of the watched band must stand **Threshold** dB
  (10 unless changed) over that noise.
- **Minimum.** It must stay there, on about the same frequency, for the
  **Minimum** time (50 ms unless changed) without a break. Shorter rises
  are forgotten.
- **Hang.** Rises that begin within the **Hang** time (0.5 s unless
  changed) of the end of the one before are one echo. A long echo that
  fades and returns is counted once.

Each event is listed with its start in UTC, its duration, its strongest
moment in dB over the noise, and its frequency offset from the carrier.
An echo shorter than **Overdense from** (1 s unless changed) is listed as
*underdense*, a longer one as *overdense*. That is a label by duration
only; the window does not look at the shape of the echo.

## What is not counted

These are listed, marked, and left out of every count:

- **Aircraft.** A trace five seconds or longer whose frequency slides
  steadily by 20 Hz or more is taken for a reflection from an aircraft. A
  very slow slide (less than that) is not recognised.
- **Broadband noise.** When the whole channel rises at once (a click from
  a switch, lightning, ignition noise) nothing can stand out of it, and the
  burst is listed as broadband noise.
- **A steady carrier.** Now and then the weather lets the transmitter be
  received directly for minutes or hours. A frequency within 100 Hz of the
  carrier that has been occupied for 40 % of the last minute is taken for
  the carrier itself: the status line says so and **counting is suspended**
  until it has been gone for 20 seconds. The suspended time is recorded
  with the hour.
- **Steady interference** elsewhere in the watched band (a "birdie") is
  left out in the same way, bin by bin, and counting goes on around it.
- **Repeats on one frequency.** An event that begins on a frequency that
  was already occupied for 20 % of the last minute is marked as carrier,
  not counted. This is what keeps a carrier that fades in and out from
  being counted over and over while it is being recognised.

## How well it works on generated signals

All figures are from the test suite's generated signals at the settings
above (10 dB, 50 ms, 0.5 s).

- **Noise alone.** Three hours of noise whose level wandered by ±5 dB
  gave no event in the test suite, and a separate 24-hour run gave none.
  That is a measurement, not a guarantee. Lower settings do count noise:
  in six generated hours, 7 dB with 50 ms gave 1 false count and 6 dB gave
  16; with the minimum at 20 ms, 9 dB gave 16, 8 dB gave 445 and 6 dB
  about 14 000. At 10 dB with 20 ms there were none in six hours.
- **An hour with 40 echoes** of mixed length (0.13 to 9.8 s), strength
  (17 to 40 dB over the noise) and offset (±400 Hz) gave 40 counted events
  and nothing else. Start times were within 30 ms, offsets within 8 Hz,
  peaks within 3 dB.
- **Duration** is the time spent over the threshold. It came out within
  60 ms plus a tenth of the duration, plus half the decay time constant for
  an echo that sinks slowly into the noise (where the last crossing is a
  matter of chance).
- **Detection rate**, fifty flat-topped echoes of each kind, by level over
  the noise:

  | Length | 10 dB | 12 dB | 14 dB | 16 dB | 20 dB | 26 dB |
  | --- | --- | --- | --- | --- | --- | --- |
  | 0.05 s | 0 % | 0 % | 2 % | 48 % | 100 % | 100 % |
  | 0.1 s | 6 % | 46 % | 98 % | 100 % | 100 % | 100 % |
  | 0.3 s | 28 % | 96 % | 100 % | 100 % | 100 % | 100 % |
  | 1 s | 58 % | 100 % | 100 % | 100 % | 100 % | 100 % |

  An echo that starts abruptly and decays must stay over the threshold for
  the minimum time, so a fast decay needs a strong echo: with a decay time
  constant of 20 ms, 20 % were found at a peak of 28 dB and 98 % at 34 dB;
  with 50 ms, 95 % at 22 dB; with 150 ms, 95 % at 16 dB. Very short, weak
  echoes are missed. Lowering **Minimum** finds more of them and needs a
  higher **Threshold** to stay clear of noise.
- **Rejections.** A 30-second tone sliding 3 Hz a second was listed as one
  aircraft event. Single clicks, two seconds of ignition-like clicks and a
  weaker burst were listed as broadband noise and never counted. A steady
  tone 310 Hz from the carrier was left out after half a minute and three
  echoes beside it were counted. A carrier present for five minutes
  suspended counting from about half a minute in until 20 seconds after it
  went, and an echo a minute later was counted again. A carrier fading
  right out every three seconds gave 8 counts before it was recognised;
  one fading twice a second gave none.

## Charts and counts

- **Echoes by hour (UTC):** a bar for each hour of one day. The arrows
  step through earlier days; **Today** returns to the present and follows
  it past midnight UTC. An hour with a thin grey line was not observed.
- **Month:** one row a day, one cell an hour, darker for more echoes.
- **Latest events:** the newest 60 since the app was opened, counted or
  not.

The counts are kept by UTC month in
`~/Library/Application Support/HermitSDR/MeteorEchoes/meteor-echoes_YYYY-MM.json`
(`HermitSDR Dev` for a development build). Each file also holds the
seconds observed and suspended in every hour, and a note of the carrier
and settings in force, added whenever counting starts or a setting or the
carrier changes. The file is written every half minute while counting,
when counting is switched off and when the app quits. A count belongs to
the hour in which the echo began.

Changing a setting restarts the detector (one second of warm-up); the
counts already made are kept.

## Optional IQ clips

Turn on **Save echo IQ clips** to save one local `.hiq` for each counted
echo. The switch starts off on every launch and turns off when you stop
counting. A saved counter preference never enables recording. Aircraft,
broadband noise and steady carriers do not produce clips.

The counter keeps a short history of the filtered complex signal around
the carrier. It takes about 40 ms on either side of the echo and keeps
the last three seconds when it is longer. The native IQ recorder saves
this narrow channel at a 12 kHz replay rate with the clip's UTC start,
carrier and any transverter mapping. The available bandwidth is the
detector channel, roughly ±1 kHz in its flat passband. You can replay the
file like any other IQ recording. The main IQ recorder remains independent.

Above 6.144 MS/s, including the Airspy R2 at 10 MS/s, counting continues.
With clip saving enabled, each counted echo adds one to **IQ clips
skipped**. Select a lower sample rate to record clips.

The **Meteor Echoes** subfolder of the Recordings location has 20 slots,
`meteor-01.hiq` through `meteor-20.hiq`. **Show in Finder** reveals the
most recent recording. Existing files are kept. If the slots fill, move
some clips elsewhere and turn recording back on. A write error also
stops recording. No clips are uploaded.

At most two clips can be pending. An event can be counted without a clip
if the writer falls behind, the channel changes, or the event falls
outside the retained samples. The window reports skipped clips separately
from skipped receiver samples. Clips already being written can finish
when you turn the switch off.

## Files

**Export Month** saves the month shown as two files in the exports folder
(Settings ▸ File Save Locations, the folder the FT8 heard list also goes
to; unless changed, `HermitSDR Recordings` in Documents) and shows them in
the Finder. Nothing is sent anywhere.

`meteor-echo-counts_YYYY-MM.csv`, one line per observed hour:

```
date_utc,hour_utc,counted,underdense,overdense,aircraft,broadband,carrier,observed_s,suspended_s
2026-12-13,22,14,12,2,1,0,0,3600,0
```

`counted` is `underdense + overdense`. `observed_s` is the time the
detector analysed in that hour and `suspended_s` the part of it during
which a steady carrier suspended counting; an hour is complete when
`observed_s` is 3600 and `suspended_s` is 0.

`meteor-echo-counts_YYYY-MM.txt`, hour by day:

```
# HermitSDR meteor echo counts by hour, UTC
# Month: 2026-12
# ...
# From 2026-12-13T00:00:00.000Z: carrier 143.050000 MHz, band +/-500 Hz, threshold 10.0 dB, minimum 0.050 s, hang 0.50 s, overdense from 1.00 s
  day    0    1    2 ...   23total
    1    -    -    - ...    -    -
   13    4    7    9 ...   14  212
```

Lines beginning `#` are comments, including one for every change of
carrier or settings in the month. Then a heading line and one line per day
of the month. Every cell is five characters wide, right-aligned: the day,
the 24 hours 0 to 23 UTC, and the day's total. `-` is an hour in which
nothing was observed. A part-observed hour is not marked in this file; the
CSV has the seconds.

**These are HermitSDR's own layouts. Neither is the file the Radio Meteor
Observing Bulletin (RMOB) accepts.** Issue #739 asks for that layout from
RMOB's public submission guide; no public document defining it was found
when this was written, so it has not been guessed. If you submit to RMOB,
build its file from the CSV with the tool RMOB observers use.

**Event log.** The **LOG FILE** chip writes one CSV line per event, counted
or not, through Settings ▸ File Save Locations (log `meteor-echoes`, off
until switched on). Columns are in
[File Save Locations](FileSaveLocations.md#meteor-echo-events-meteor-echoes).

## Limits

- The span must be sampled at 8 kHz or more and must hold the carrier and
  2 kHz either side of it. The window says when it does not.
- If the Mac is too busy to keep up, blocks of samples are skipped rather
  than delaying the receiver; the window shows how many. An echo open at
  that moment ends there.
- Times come from the Mac's clock when each block of samples arrives. Keep
  the clock set from the network if event times matter.
- Two echoes closer together than the hang time are one event.
- An echo on the same frequency as steady interference is not seen.
- The receiver's frequency error moves every offset by the same amount.
  The window does not measure or correct it.
- The RMOB submission layout and automatic uploads remain outside this
  version. Real echoes still need operator verification.
