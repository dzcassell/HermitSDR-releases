# Time Signal (#421)

The standard time stations send the date and time as a slow code under
their ticks. The Time Signal window decodes that code and compares the
decoded second with this Mac's clock, so a station with no network still
has an independent time reference.

It only compares. Nothing in this feature sets, steps or steers the Mac's
clock.

**Not yet decoded on the air.** Every station below was built from its
operating agency's published format and tested against signals generated
from those formats. The first on-air trial (WWV, 15 MHz, 2026-11-22, a
good signal with both the WWV and WWVH ticks present) decoded nothing in
three minutes: about one second in eight read wrongly, and a WWV minute
was then accepted only if all 60 seconds were right. The decoder now
combines minutes (see *Combining minutes* below); that change, and the
same for JJY, DCF77 and MSF, has been tested on generated signals only and
has not yet been tried on the air. DCF77 and MSF cannot be heard from
North America in normal conditions.
The NRC ended CHU shortwave broadcasts on June 22, 2026. The CHU decoder
is available for recordings and has been tested with published frames and
generated audio. [NRC statement on CHU](https://www.arrl.org/arrlletterissue?issue=2026-06-04)

## Where

- **Decode ▸ VHF, Space & Utility ▸ Time Signal** opens the window (Feature catalog `time-signal`,
  Decode category). Receive only: nothing here can arm or key.
- The decoder runs while **Enable** is on (the dot is green). Pressing a
  frequency button tunes the radio and switches it on.
- Under the header, **Frequencies** lists the selected station's carriers
  (the same list as the frequency buttons) and tunes the one you pick
  without switching the decoder on; the **DIAL** line beside it shows the dial and mode and says whether the dial is on a listed frequency, how far off it is, or that it needs another mode, with **Fix dial** or **Set** *mode* to put it right.
  The verdict is arithmetic on the dial against the list, not a measurement of the signal.
- Its sessions appear in **Decoder Activity** as `TIME`, with a bookmark
  for each confirmed minute.
- **Ask The Crab** can read the window back ("what time does WWV say",
  "is my Mac clock right"): its `time_signal` tool reports the decoded
  time, whether it is confirmed, how many minutes it was read from, the
  signal figures and the clock comparison. It only reports; it cannot
  start the decoder or tune.

## Stations

| Station | Agency | Frequencies | Preset tunes | What is read |
| --- | --- | --- | --- | --- |
| WWV / WWVH | NIST, USA | 2.5, 5, 10, 15, 20, 25 MHz | AM on the carrier | 100 Hz sub-carrier time code; the 5 ms seconds tick (1000 Hz = WWV, 1200 Hz = WWVH) for which station it is and for timing |
| CHU (recordings) | NRC, Canada | 3330, 7850, 14670 kHz | USB on the carrier | The 300 Bd bursts in seconds 31–39 |
| DCF77 | PTB, Germany | 77.5 kHz | USB, dial 1 kHz below | 0.1 s / 0.2 s carrier reductions |
| WWVB | NIST, USA | 60 kHz | USB, dial 1 kHz below | 0.2 / 0.5 / 0.8 s power drops (the amplitude code, not the phase code) |
| MSF | NPL, United Kingdom | 60 kHz | USB, dial 1 kHz below | On-off keyed A and B bits |
| JJY | NICT, Japan | 40 and 60 kHz | USB, dial 1 kHz below | 0.8 / 0.5 / 0.2 s pulses |

BPC (China) and RBU (Russia) are not included.

The four LF stations need a radio and antenna that receive 40–77.5 kHz.
For them the carrier is turned into an audio tone: the preset puts the USB
dial **Tone** hertz (1000 by default) below the carrier, and the decoder
follows the carrier within ±150 Hz of that tone. The window shows how far
off it found it (`carrier +7 Hz`).

WWV and WWVH must be received in **AM** (or SAM): the time code is a
100 Hz tone in the detected audio. In USB or LSB the receive filter
removes it.

### Best frequency now

For WWV / WWVH and CHU one frequency button carries a ★. With the header's
MUF reading available and your grid set, it is the highest frequency under
85 % of an estimate of the path's maximum usable frequency. Without a MUF
reading it is a plain day / night rule from your grid (10–15 MHz by day,
5 MHz by night). For JJY it is the nearer of the two transmitters. It is a
hint: if the suggested frequency is empty, try the next one down.

## Reading the window

- **Date and time** — the UTC minute the last frame was sent in, with
  **CONFIRMED** or **UNCONFIRMED** beside it and the station that sent it.
  For every station but CHU, "from 6 minutes" (or "from this minute
  alone") says how much signal the time was read from.
  DCF77 and MSF broadcast local time for the *following* minute; the window
  converts both to UTC and to the minute the frame was sent in. JJY sends
  Japan Standard Time; it is shown as UTC too.
- **DUT1** — UT1 minus UTC, in tenths of a second, where the station sends
  it (WWV, WWVB, MSF, CHU). **TAI−UTC** on CHU.
- **LEAP SECOND** — the station is announcing a leap second. **DST** and
  **DST CHANGE** — the station's daylight / summer time flags.
- **The strip of 60 cells** — the last minute, second by second, newest on
  the right: green 0, yellow 1, red marker, blue "no pulse", grey
  unreadable. A clean minute has no grey. The legend under the strips
  names the colours.
- **The thin strip under it** (WWV / WWVH and WWVB) — the minute as the
  held minutes decide it, second 0 on the left, in the same colours. Grey
  there is a second the minutes do not yet agree on. Its caption says how
  many minutes are held and how many seconds are still undecided; a time
  is given when none is.
- **depth / quality** — how deep the code's amplitude steps are, and how
  cleanly the last second or minute was read.
- **decoded · refused** — minutes that gave a time, and minutes that ended
  without one (with the reason: parity error, value out of range, position
  markers out of place, "not enough agreeing minutes yet", …). While WWV
  or WWVB minutes are still being collected every minute counts as
  refused; that is expected for the first few minutes on a fading signal.

### Confirmed and unconfirmed

A minute decodes on its own only if every one of its 60 seconds was read
with margin and the frame passed every check its format has: position
markers in the right seconds, fixed bits, digit ranges, a real calendar
date, parity where the station sends it (DCF77, MSF, JJY), the weekday
agreeing with the date (DCF77, MSF, JJY), the leap-year bit agreeing with
the year (WWVB).

A time becomes **confirmed** when an earlier minute gave the time exactly
that many minutes earlier (the minute before, or up to ten minutes before
if minutes in between gave nothing). For CHU, two bursts in the same
minute must agree. A time is never confirmed the first time it appears.

Rely on confirmed times only. An unconfirmed time is shown for
information: it is not compared with the Mac's clock and nothing else in
the app uses it.

JJY, DCF77 and MSF are read one minute at a time when the minute is
clean, and from several minutes when it is not (see *Combining minutes:
JJY* and *Combining minutes: DCF77 and MSF* below). CHU is read one burst
at a time.

### Combining minutes (WWV / WWVH and WWVB)

WWV / WWVH and WWVB send no parity or check bits, and on short wave a
minute with all 60 seconds readable is rare: fading, the second station
on the same frequency and the voice announcements each cost a few
seconds. So for these two the decoder also keeps the last fifteen minutes
of seconds and combines them:

- It finds where the minute starts from the position markers, the missing
  pulse at second 0 (WWV) and the reserved zeros of all the held minutes
  together.
- Successive minutes carry the same frame with one known change: the
  minute counts up, and the hour, day and year roll over with it. Each
  possible minute, hour, day and year is scored against what every held
  minute would have carried if the newest minute had that value, and the
  best must be clearly ahead.
- Every second of the result is then decided by a vote of the minutes
  that read it: the readings for the winning symbol must outnumber the
  readings against it by two (a plain majority is enough for a reserved
  zero). An unreadable second is an abstention, so it does not sink a
  minute when the same second read cleanly in the minutes around it.
- The combined minute must pass every check a single minute must pass,
  and the newest minute must itself have been at least half readable and
  agree with the result. A time is never carried forward through a
  minute that was not heard.

Such a time is **confirmed** only if, in addition, the minute before gave
the time one minute earlier and every second of the time was decided by a
margin of four. The window says how many minutes each time came from.

A clean-looking minute that the held minutes outvote is not shown as it
stands: the combined time is shown instead, or nothing. This catches the
single wrong bit that the format itself cannot (it used to appear as an
unconfirmed wrong time). The first minute after switching on has nothing
to be compared with, so one wrong bit in it can still appear as an
unconfirmed time; it cannot be confirmed.

What to expect, from generated signals (`TimeSignalAccumulationTests`):

| Seconds damaged | Minutes that give a confirmed time, once running | First time shown | First confirmed |
| --- | --- | --- | --- |
| none | all | 1 minute | 2 minutes |
| 10 % | 98 % (WWV), 96 % (WWVB) | 4 to 5 minutes | 7 to 9 minutes |
| 15 % | 93 % (WWV), 88 % (WWVB) | 6 minutes | 9 minutes |
| 20 % | 84 % | 8 minutes | 11 to 12 minutes |

"Damaged" means a mix of unreadable seconds, a 0 read as a 1 or the
reverse, markers cut short, random symbols, and in a quarter of the
minutes a burst over seconds 45 to 59 (where the voice announcements
are). Times are medians over 80 half-hour runs of WWV and 20 of WWVB at
random dates; "once running" is the last twenty minutes of each half
hour. In those runs, and in runs across the top of the hour, midnight,
the end of a 365-day and a 366-day year, no combined time was wrong.
Eight days of randomly classified seconds, two days of bare seconds
pulses and marker lattices, two days each of another station's code on
the wrong decoder, and half an hour of noise as audio gave no time at
all, confirmed or not. A test
that feeds audio (WWV with WWVH on the same channel at half its strength,
damaged seconds and noise, across an hour change) showed its first time
after six minutes and confirmed from the eighth.

Limits of the method:

- The DUT1, daylight-time and leap-second bits are decided by the same
  vote. After they change at 0000 UTC the new day's minutes decide as soon
  as two agree; for a minute or two the time may be withheld.
- A leap second moves the minute boundary by a second. The combiner then
  needs a clean minute, or several minutes, to find the minute again.
- If the audio stream loses samples the seconds lattice moves and the held
  minutes are discarded.
- The damage model in these tests is a guess at what short wave does. The
  rates above are not a prediction for any real path.

### Combining minutes: JJY

JJY's parity covers the hour and the minute only, and a minute still
needs all 60 seconds readable to decode on its own. So JJY's minutes are
combined the same way, with what its code has that WWVB's does not:

- The code is Japan Standard Time. The hour, the day and the year roll
  over nine hours ahead of UTC, and the combining follows them there.
- The two parity seconds are counted as one more reading of that minute's
  own hour and minute, and the combined minute must then pass the parity
  check, the weekday check and every other check a single minute passes.
- In minutes 15 and 45 JJY replaces the year and weekday (seconds 40 to
  48) and the leap-second bits (seconds 50 to 55) with its Morse call
  sign and an interruption notice. Those seconds of those minutes take no
  part in any vote; the year and weekday of such a minute come from the
  minutes around it.

A clean JJY minute is reported exactly as before: from that minute alone,
at once, confirmed when the minute before agreed. (A clean call-sign
minute still needs an earlier confirmed minute to have supplied the
year.) The combined minute is shown only when the minute did not decode
on its own, and is confirmed under the same rule as for WWV and WWVB.

Measured on generated signals (`TimeSignalJJYCombiningTests`); JJY has
not been received off the air:

| Seconds damaged | Minutes that decode alone (as before) | Minutes that give a confirmed time with combining, once running | First confirmed |
| --- | --- | --- | --- |
| 10 % | 8 % | 99 % | 9 minutes |
| 15 % | 0.5 % | 91 % | 10 minutes |
| 20 % | none | 75 % | 14 minutes |

These are 20 half-hour runs at each level at random dates, with the same
damage model as the WWV table above; "once running" is the last twenty
minutes of each half hour. No combined time and no confirmed time was
wrong in those runs, nor in runs across the top of the hour, midnight in
Japan, the end of a 365-day and a 366-day year, and both call-sign
minutes. One minute of ten replaced by a frame for another date did not
turn the vote. Four days of randomly classified seconds and half an hour
of noise as audio gave no time.

As audio in noise (one 14-minute run at each level, 3 dB apart): single
minutes gave confirmed times down to a carrier 12 dB below the noise in
the 6 kHz audio band and none at 15 dB below; with combining, 15 dB below
gave ten of the fourteen minutes, seven of them confirmed, the first
after five minutes; 18 dB below gave one unconfirmed time and 21 dB none.
That is a gain of about 3 dB, measured coarsely. The noise in that test
is steady; fading was not modelled as audio.

The format is the one in NICT's time-code diagram.

### Combining minutes: DCF77 and MSF

DCF77 and MSF carry parity over the whole time and date, so a clean
minute has always decoded on its own. A minute with one unreadable second
did not. Their minutes are now combined the same way as JJY's, with these
differences:

- Both give the minute that *follows*, in civil time (CET / CEST; UK
  time), with the date as day, month and two-digit year. The combining
  advances that time one minute per minute through the hour, midnight,
  the end of the month and the year, and 29 February. The date is decided
  as a whole: every day from 2000 to 2099, with the weekday and the date
  parity it would be sent with, is scored against the minutes held, and
  the day before it against the minutes held from before midnight. The
  summer-time bit is decided by vote and gives the offset from UTC.
- The parity bits take part as readings of the fields they cover (DCF77
  P1, P2, P3: even parity over the minute, the hour and the date; MSF
  54B to 57B: odd parity over the year, month and day, weekday, hour and
  minute), and the combined minute must then pass every check a single
  minute passes.
- DCF77 has no position markers. The start of the minute is found from
  the one second without a carrier reduction (second 59), mark 0 (always
  0) and mark 20 (always 1). Marks 1 to 14 carry third-party weather and
  warning data, which is not decoded, and mark 15 is the call bit; they
  change from minute to minute and take no part. They are the faint
  squares in the thin strip.
- MSF sends two bits a second. Both are held; the strip shows bit A. NPL
  says bits 01A to 16A, 17B to 52B and 59B are "currently set to '0', but
  may be used in the future", so they take no part (the faint squares at
  seconds 1 to 16).
- The newest minute must not show a mark in DCF77's minute gap, or a bit
  where MSF's minute marker belongs.

A clean minute is reported exactly as before: from that minute alone, at
once, confirmed when the minute before agreed. A combined time needs at
least two minutes that agree on every second of the time, and in
practice three or more; it is confirmed under the same rule as for WWV.

Measured on generated seconds (`TimeSignalCalendarCombiningTests`).
Neither station has been received, and neither can be heard from North
America in normal conditions:

| Station | Seconds damaged | Minutes that decode alone (as before) | Minutes that give a confirmed time with combining, once running | First confirmed |
| --- | --- | --- | --- | --- |
| DCF77 | 10 % | 6 % | 91 % | 7 minutes |
| DCF77 | 15 % | 0.4 % | 78 % | 10 minutes |
| DCF77 | 20 % | none | 55 % | 10 minutes (one run of 12 never) |
| MSF | 10 % | 13 % | 97 % | 6 minutes |
| MSF | 15 % | 0.8 % | 92 % | 10 minutes |
| MSF | 20 % | none | 85 % | 9 minutes |

These are 12 half-hour runs at each level at random dates. The damage is
unreadable seconds, bits turned over and bursts, as in the WWV table;
it is a guess, not a model of either station's path. No combined time and
no confirmed time was wrong in those runs, nor across midnight, the end
of a month and of a year, 28 and 29 February, and the top of an hour.
Minutes that repeat, run backwards, skip a minute or come from unrelated
dates gave no time. One minute of twelve replaced by a frame for another
date did not turn the vote. Twelve hours of randomly classified seconds
gave no time. After sixteen minutes with nothing readable, nothing held
from before takes part.

One wrong time was shown in those 2,160 minutes: an MSF minute at 15 %
damage with three bits turned over (two in the year, and the summer-time
bit) passed every parity and weekday check on its own and was shown,
unconfirmed, as a date six years off. That is the single-minute rule
that was already there, not the combining; see *Limits*.

Since 2026-12-19 that minute is no longer shown once a time is confirmed.
Parity cannot see an even number of wrong bits in one group, and MSF's
summer-time bit (58B) is covered by no parity bit at all. So a JJY, DCF77
or MSF minute that decodes on its own but does not continue the confirmed
time (the newest confirmed minute, up to ten minutes back on the same
second grid) is held back: that minute gives no time, with "the minutes
disagree". If the next minute that decodes on its own continues the held
one, the time really changed (another recording) and that second minute is
given, confirmed. On generated minutes
(`TimeSignalCalendarCombiningTests`): of 3,000 minutes with two bits of
one parity group turned over, 494 (MSF) and 1,258 (DCF77) pass every check
of one minute with a wrong time; of 150 such minutes of each station fed
after a confirmed time, none was shown, and the minute after was confirmed
as usual. Before any time is confirmed there is nothing to hold a minute
against: such a first minute is still shown, marked UNCONFIRMED as every
first minute is, is never confirmed, and the right time is confirmed two
minutes later.

As audio in steady noise (one ten-minute run at each level): with the
carrier 3 dB below the noise in the 6 kHz audio band every minute decoded
on its own for both stations; at 12 dB below, DCF77 gave no minute on its
own and seven of ten combined, five of them confirmed, and MSF one
unconfirmed minute on its own and seven combined, four confirmed; at
15 dB and 18 dB below neither gave anything. No time was wrong. Fading
was not modelled as audio.

What is not handled, and gives no time rather than a wrong one:

- **Leap second.** DCF77 inserts it as a sixtieth mark, MSF by shifting
  the code one second. Every later minute then starts one second after
  the place the held seconds say. On a clean signal the next whole minute
  starts the evidence over. On a damaged one, the test gave no time for
  ten minutes and no wrong one.
- **The summer-time change.** The hour jumps, so the minutes held from
  before the change disagree with those after it. Until the old ones are
  outvoted or dropped (up to fifteen minutes) only clean minutes give a
  time. This was not tested.
- The call bit, the weather data and MSF's unused bits are not shown.

## The Mac clock comparison

    Mac clock is +0.12 s (±0.03)

Positive means the Mac is fast. The figure is the median of the last five
confirmed minutes (ten minutes at most).

How it is measured: the decoder notes the Mac's clock as each block of
audio arrives, finds the on-time point of the minute in that audio, and
subtracts the decoded UTC. What is left still contains two delays, which
are then taken off:

1. **The receive chain.** From the code: the decimating filters down to
   12 kHz (1.9–2.6 ms depending on sample rate) plus the 513-tap channel
   filter (21.3 ms; the wide AM path is 13.3 ms instead), plus a 3 ms
   allowance for the radio's own filters and the network, which the app
   cannot see. About 27 ms in total at 384 kHz.
2. **The path from the transmitter.** With your station grid set in
   Settings, the distance to the transmitter gives it: ground wave for LF,
   and for HF the fewest ionospheric hops (300 km virtual height, at most
   3500 km a hop) — 9 ms for a 2600 km path, for example.

The ± figure includes:

- how precisely the second was found: 0.5 ms from the WWV / WWVH tick, 1 ms
  from a CHU burst, 5 ms from an LF carrier edge, 8 ms when the WWV tick is
  too weak and the sub-carrier edge is used instead;
- 4 ms for the receive-chain figure (the radio / network allowance is an
  estimate);
- the path estimate's own doubt (1–2 ms; on HF, the difference to one more
  hop);
- the scatter between the minutes.

It does **not** include, and you should keep in mind:

- **An unknown path.** With no grid set, or when WWV and WWVH are both
  audible and cannot be told apart, the path delay is *not* removed. The
  window says so in orange, the Mac may be slower than shown by up to the
  path delay, and the ± figure grows by the largest plausible delay (70 ms
  on HF, 9 ms on LF) rather than hiding it.
- **Radios other than openHPSDR.** The chain figure is read from the
  filter designs, not measured against a reference. Front ends with their
  own resampling (NetSDR, SDRplay, FlexRadio) add delay that is not
  modelled.
- **The stations' own accuracy** and anything unusual in the ionosphere
  (long path, multi-mode propagation).
- **Leap seconds.** A minute with a leap second in it gives no comparison.

On generated signals with the clock deliberately set 0.5 s fast, 27 ms of
chain delay and 3 ms of delivery jitter, all six stations measured +0.500 s
within 1 ms. That checks the arithmetic, not a radio.

The comparison needs a connected radio. File replay and the RF time
machine decode the time but do not compare clocks.

### Shown only

The figure is a readout. It is not fed to FT8 / FT4 slot timing or to
anything else in the app, and the Mac's clock is not changed. FT8 and FT4
keep their own estimate (the CLOCK line in the FT8 panel). To correct the
Mac itself, use System Settings › General › Date & Time.

## Recordings

**Decode ▸ Decode a Recording…** lists **Time Signal** with a station
picker. WWV / WWVH are demodulated in AM and CHU in USB with the dial on
the carrier; for the LF stations set the dial 1 kHz below the carrier.
Each decoded minute prints as one line, ending "(6 minutes combined)"
when it was read from more than one. A recording's start stamp is not a
clock, so no comparison is made.

Replaying an IQ recording in the main window feeds the Time Signal window
like live audio, again without the clock comparison.

## Limits

- CHU tests use reference bytes and generated audio. A broadcast recording has yet to be checked.
- Voice announcements and the 440 / 500 / 600 Hz tones on WWV / WWVH share
  the audio with the 100 Hz code. Seconds under heavy speech may be
  unreadable; combining minutes is meant to cover that, but if the same
  seconds are lost in every minute they cannot be recovered.
- Combining applies to every station but CHU.
- A DCF77 or MSF minute with several bits turned over can still pass all
  of its parity and weekday checks and show a wrong unconfirmed time, as
  it always could. The minutes held are not yet used to veto it.
- How far WWV's 100 Hz sub-carrier drops between pulses is not stated in
  the NIST text that was read; the decoder accepts anything from absent to
  about 70 % of the pulse level.
- WWV has no parity and its reserved seconds must read 0 for a frame to be
  accepted. If NIST starts using a reserved second, every WWV minute will
  be refused until the decoder is updated.
- Two-digit years are read as 2000–2099.
- WWVB's phase-modulated code and DCF77's phase noise code are not decoded.
- CHU carries its four-digit year in second 31, including in recordings
  from before 2000. If that burst is missed and no recent metadata is
  available, the decoder assumes the year and labels the reading accordingly.

## Sources

The frame decoders follow these references:

- **WWV / WWVH, WWVB** — NIST Special Publication 432, *NIST Time and
  Frequency Services* (Table 3.13 and Figure 3.10 for WWV / WWVH; chapter 2
  for WWVB), and the NIST "WWV and WWVH Digital Time Code and Broadcast
  Format" and "WWVB Time Code Format" pages.
- **DCF77** — PTB, ["DCF77 time code"](https://www.ptb.de/cms/en/ptb/fachabteilungen/abt4/fb-44/ag-442/dissemination-of-legal-time/dcf77/dcf77-time-code.html)
  (text and coding diagram) and ["DCF77 amplitude modulation"](https://www.ptb.de/cms/en/ptb/fachabteilungen/abt4/fb-44/ag-442/dissemination-of-legal-time/dcf77/dcf77-amplitude-modulation.html).
- **MSF** — NPL Time & Frequency Services, ["MSF 60 kHz Time and Date Code"](https://npl.co.uk/products-services/time-frequency/msf-radio-time-signal/msf_time_date_code)
  (March 2019).
- **JJY** — NICT Japan Standard Time Group, "Time code" diagrams and the
  standard-frequency transmission specification.
- **CHU** — Figure 10 verifies the Bell 103 tones, character timing,
  field order, redundancy and status bits. The two example bursts from
  January 1993 are regression fixtures. [ITU-R TF.583-4](https://www.itu.int/dms_pubrec/itu-r/rec/tf/R-REC-TF.583-4-199706-S%21%21PDF-E.pdf)
