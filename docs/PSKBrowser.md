# PSK signal browser: every PSK31 / PSK63 / PSK125 signal at once

The PSK decoder in the Digital Modes window copies one signal — the one at
its audio centre. The **PSK signal browser** copies all of them: every PSK31,
PSK63 and PSK125 signal — and every QPSK31, QPSK63 and QPSK125 signal —
inside the receive filter gets its own line of text, with its frequency,
strength and callsign, and you click the one you want. Switched to **Wide
span**, it looks across the whole sampled span instead of one passband.

It only listens. Nothing here transmits or keys the radio. In **Passband**
it never moves the VFO; in **Wide span** a click on a line tunes to that
signal, and that is the only thing that does.

## Turning it on

1. Tune to a PSK segment in **USB** or **DATA-U** (for example 14.070 MHz or
   7.040 MHz) with a filter wide enough to take in the activity — 2.4 to
   3 kHz.
2. Open **Decode › Digital Modes** and choose **PSK / QPSK**.
3. Switch **Browser** on (beside the variant picker).
4. Leave the picker in the browser's header on **Passband** (the default,
   and how the browser has always worked), or choose **Wide span** — see
   [Wide span](#wide-span) below.

Both choices are remembered. The browser is separate from the **Decode**
switch: the single decoder above and the browser below run independently.

## What each line shows

| Column | Meaning |
| --- | --- |
| dot | green while the signal is being copied, grey once it has stopped |
| audio Hz | where the signal sits in the passband (Passband only; a wide-span line has no audio offset) |
| kHz | its frequency on the dial (through a transverter if one is set) |
| mode | PSK31, PSK63, PSK125, QPSK31, QPSK63 or QPSK125, worked out from the signal itself; `-R` after a QPSK mode means the other sideband (see [QPSK](#qpsk)) |
| dB | the signal over the noise, measured in the signal's own bandwidth |
| Q | decision quality, the same figure the single decoder shows |
| IMD | the station's intermodulation, when it can be read (see below) |
| age | `now`, or how long ago the signal was last copied |
| callsign | the station on that frequency, once it has identified |
| text | the newest characters; callsigns are coloured and **CQ** is green |

Lines are in frequency order. A line stays for two minutes after its signal
stops, so you can still read what was sent; if the station comes back on the
same frequency it carries on in the same line.

**Click a line** to put the single PSK decoder on that signal: the mode is
set to the line's (QPSK with the phase sense the line was copied in), the
audio centre moves there and Decode turns on. The VFO stays where it is.
A **Wide span** line is somewhere else in the span, so there the click
tunes the VFO to put the signal on the decoder's present audio centre and
leaves the audio centre alone. If the dial is locked the click does
nothing.

The summary above the lines shows how many signals are listed, how many of
the 24 signals allowed have a demodulator (Passband) or how many of the 6
regions are being decoded and where the search is listening (Wide span),
and how much of one processor core the browser is taking.

## QPSK

QPSK31, QPSK63 and QPSK125 signals are browsed like the BPSK ones and need
no setting. The decoder for them is the one the single PSK decoder uses.

- **Which mode a signal is** is decided from what it sends. While a station
  idles, BPSK and QPSK are the same signal, so an idling line reads `PSK31`
  (or keeps the mode it last sent text in). When text starts the browser
  tries the signal three ways at once — BPSK and QPSK in both phase senses —
  and shows nothing until one of them has made its case: a QPSK decoder
  prints only when the phases follow its error-correcting code and include
  quarter turns, which no BPSK signal does, and its second character
  settles it; BPSK is accepted when its
  decoder has printed, the QPSK decoders have not, and forty symbols have
  gone by with hardly a quarter turn among them. The text held meanwhile is
  then shown at once. This costs a delay on the first characters of each
  over — about a second on a 31-baud signal — and the mode is decided again
  for every over, so a station that changes mode is followed.
- **Sidebands.** QPSK is sideband sensitive: the same station turns its
  phase one way heard on USB and the other way heard on LSB. The browser
  decodes both ways whichever sideband the receiver is on. The receiver's
  sideband only decides the name: a QPSK signal sent the usual way (on the
  upper sideband) reads `QPSK31` on either, and one sent the other way
  round reads `QPSK31-R`. BPSK has no sense and is never marked.
- **A QPSK signal joined in mid-over** is found too. (A carrier is found by
  squaring the signal, which removes two-phase modulation; for four-phase
  text the browser also looks at the fourth power.)
- QPSK needs a stronger signal than BPSK here, as it does in the single
  decoder: see [How it was tested](#how-it-was-tested).

## Wide span

**Passband** hears what the receiver hears: the signals inside the receive
filter. **Wide span** takes the whole sampled span — everything on the
panadapter at zoom 1, 48 kHz to 1.5 MHz wide — and lists every PSK and QPSK
signal it finds there, each with its own radio frequency. The receiver's
mode, filter and dial do not matter to it, and tuning inside the span does
not disturb the list.

It cannot afford a decoder on every hertz of a wide span, so it works in
three steps:

1. **Where is anything?** The span is split into ~375 Hz channels by the
   same channelizer the CW skimmer uses (on the GPU), and each channel's
   power is compared with the span's noise floor. This costs the same
   whatever is on the band.
2. **A scout** — one browser — is put on each active 2.4 kHz region in turn
   for 2.4 seconds. Regions whose channels already look like PSK to a quick
   test go first. A region where the scout finds nothing is left alone for
   20 seconds, then 40, up to 160.
3. **Regions with PSK in them are kept and decoded**, up to **6 at a time**
   (about 15 kHz of spectrum), each with up to 16 signals. A region is given
   up when it has had no signal for 20 seconds and its lines have aged out,
   or sooner if all 6 places are taken and another region needs one.

What to expect:

- On a quiet span a PSK segment is found within a few seconds of switching
  on. On a span full of CW, FT8 and SSB the scout has to visit those too,
  2.4 seconds each, so a weak PSK signal can take a minute or two to be
  found the first time. The summary shows where the scout is listening.
- Lines show radio frequency, mode, S/N, quality, IMD, age, callsign and
  text exactly as in Passband. Callsigns go to the waterfall labels, the
  heard map, Needed DX and (if you have it on) PSK Reporter in the same way.
- **The sample rate must be a multiple of 12 kHz** (48, 96, 192, 384, 768,
  1536 kHz all are). At any other rate the panel says so and lists nothing.
- **Live signals only.** Wide span reads the radio's samples as they arrive
  (or a replayed I/Q file); it does not follow the time machine, and
  **Decode a Recording** uses the passband browser.
- Moving the span (a band change, or tuning far enough that the panadapter
  recentres) clears the list: the same offsets are then other stations.
- Signals in the outer 3 % of the span at each edge are not looked for.

## Callsigns

A callsign is shown — and passed on to the features below — only when the
station sent it the way PSK operators identify: a callsign-shaped word that
followed `DE` and has appeared at least twice on that line within two
minutes (`CQ CQ DE K1ABC K1ABC`). The station being called, a callsign-like
word in the chatter (`ANT G5RV`) and a single garbled mention are coloured
in the text but are not treated as the station.

A locator is taken only when it directly follows `LOC`, `LOCATOR`, `GRID` or
`QRA` (`LOC: JN58TD`).

## Where the callsigns go

- **Waterfall labels.** Each identified callsign is labelled at its frequency
  on the main waterfall (pink, below the CW skimmer's labels; `CQ` in front
  when the station is calling). Click a label to put the decoder there.
  **Waterfall labels** in the panel turns them off. At a wide span the
  labels of one passband sit close together — zoom in.
- **Stations Heard map.** A station that sent a locator is pinned under the
  **PSK** layer.
- **Needed DX.** Identified stations from the last half hour are ranked
  against your log like FT8 decodes, as "Heard here", mode PSK.
- **PSK Reporter.** If — and only if — **Settings › Station › PSK Reporter**
  uploads are already on and your callsign and grid are set, identified
  callsigns are reported with mode `PSK31` or `PSK63` and the signal's
  frequency. The browser adds no switch of its own and changes none of the
  upload rules: one report per callsign per five-minute upload, as for FT8.

Signals decoded from a recording or from the time machine are listed but
never put on the map, ranked or uploaded.

## IMD

When a station idles, a PSK signal is two clean tones; an overdriven
transmitter adds a second pair further out. The IMD column is how far down
that second pair is (−30 is clean, −20 is poor). It is read only while the
station is idle, only when the signal is at least 15 dB over the noise, and
it cannot read better than the noise allows: on a weak signal the figure
tells you about the noise, not the transmitter.

## Limits

- **Up to 24 signals at a time.** When more are present, the strongest that
  arrived first keep their demodulators and the rest are counted in the
  summary as "over the limit" until one frees up.
- **Wide signals.** A PSK125 or QPSK125 signal is 250 Hz wide: a 31- or
  63-baud signal within 150 Hz of its carrier overlaps it and is not listed
  separately.
- **QPSK signals close together.** The close-signal search below is for
  BPSK31. Two signals of which one is QPSK31 need to be about 70 Hz apart
  (see the table under [How it was tested](#how-it-was-tested)).
- **PSK31 signals close together.** Two PSK31 signals of about the same
  strength get a line each from 40 Hz apart (35 Hz in the tests; at 30 Hz
  neither was listed). When one is 10 dB weaker than the other it got its
  own line with complete text from 40 Hz apart in the measured run; the
  tests insist on it only from 60 Hz, because between 40 and 50 Hz the
  result changed while the search was being tuned. At 35 Hz the weaker one
  had a line but its text was incomplete, and at 30 Hz only the stronger
  was listed. The second signal of a close
  pair appears a second or two after the first. A second signal that sits
  within 1.5 Hz of 31.25 or 46.9 Hz from the first is not listed: a PSK31
  signal leaves false carriers at exactly those offsets, and a decoder
  tuned there would print the first station's text a second time. PSK63
  and PSK125 signals are not separated this way; they still need to be
  about a signal's width apart. All of this is from generated signals. It
  has not been tried on PSK signals off the air.
- **The receive filter is the search window.** Signals outside the filter,
  or within 40 Hz of its edges, are not looked for.
- **Tuning with the browser on.** A small dial move — a 1 Hz or 10 Hz step,
  a RIT change, anything smaller than the passband — keeps the list: every
  line moves along the audio axis by the same amount, keeps its text and
  callsign and goes on printing. A line is dropped only when the move takes
  its signal out of the filter. A strong signal is back in lock within a
  second or two of a move of a few tens of hertz; a move while a station is
  sending can cost a character or two. New signals are looked for again
  about half a second after the dial stops. Changing the mode, or moving the
  dial by a passband or more (a band change, a click elsewhere on the
  waterfall), clears the list, because the lines would then be different
  stations.
- **Signal strength.** A signal needs to be roughly 10 dB over the noise in
  its own bandwidth to be picked up promptly; weaker ones appear later or
  not at all. A PSK31 signal 100 Hz from one 30 dB stronger is still copied.
- **End of an over.** For up to a second after a signal stops the line can
  gain a few random characters, exactly as the single decoder does. They are
  not callsign-shaped by any realistic chance, and a callsign needs `DE` and
  a repeat, so they do not create stations.
- **Wide span decodes 6 regions at a time.** More than six separate
  2.4 kHz stretches of PSK activity at once is more than it decodes; the
  rest are counted as "over the limit" and tried again every ten seconds.
  Passband is still limited to the receive filter.

## Asking, reading and replaying it

- **Ask The Crab** — "who is on PSK", "what does the PSK browser see". Its
  `psk_browser` tool reads the list back: how many signals, the eight
  strongest with frequency, mode, callsign, S/N and the last of their
  text, and the stations identified this session. It only reports; it
  cannot switch the browser on, tune or transmit.
- **Control API** — three read-only state keys from revision 5:
  `pskBrowser` (the switch), `pskBrowserSignals` (lines listed now) and
  `pskBrowserCalls` (the callsigns on them, strongest first, at most 12).
  There is no message that switches the browser or tunes to a line.
  See [ControlAPI.md](ControlAPI.md).
- **Live captions** — with decoder captions on for a YouTube stream, each
  station the browser identifies off the air adds one cue
  (`14070.512 kHz K1ABC FN42 CQ +18 dB`), under the same rate limit and
  30-second repeat filter as the other decoders. Replays add none.
- **Decode a Recording** — **Decode ▸ Decode a Recording…** lists **PSK
  Signal Browser**. It runs the browser over the file in USB (or LSB with
  the sideband option), prints a line for each callsign as it is confirmed
  (`08:00:21  14071.000 kHz  PSK31  K1ABC  CQ  S/N 37 dB`) and, at the end,
  what each signal still listed last sent. Nothing from a recording goes
  to the heard map or PSK Reporter.
- **Operator Manual** — the *Decode and operate digital modes* chapter
  describes the Browser switch.

## How it was tested

All figures below are from synthetic signals run through the browser faster
than real time (`Tests/DSPTests/PSKBrowserTests.swift`). It has **not** been
checked on the air or against a recording of real PSK activity, and that
goes for QPSK browsing and Wide span too: no off-air QPSK signal and no
real wide span has been through them, and the window has not been looked
at on screen.

QPSK browsing (`Tests/DSPTests/PSKBrowserQPSKTests.swift`; the generated
QPSK signals are built the way the transmit modulator builds them, and
were not checked against another program's QPSK):

- Four BPSK31 and five QPSK31 signals at once, 18 dB apart in strength,
  seven of them drifting 1 to 3 Hz a minute, one QPSK signal in the other
  phase sense: nine lines, each with its own mode, callsign and text and no
  character that was not sent. The same in more noise with four noise
  seeds: 36 lines of 36, no wrong mode, no character that was not sent.
- The same audio as heard on the other sideband: the same lines and names.
  A signal sent in the other sense reads `QPSK31-R`.
- QPSK63 and QPSK125: found and named.
- BPSK text is unchanged by QPSK browsing — the same characters — and the
  first of it appeared about 1.0 s later (2.9 s instead of 1.9 s after the
  signal came up, PSK31).
- A station that sent one over in BPSK and the next in QPSK: one line,
  renamed, both texts whole.
- A QPSK31 signal joined in mid-over (no idle to find it by): found, named,
  its text clean from the first whole character.
- Weak QPSK31 on its own, five noise seeds each: whole text at 20 dB over
  the noise in 31 Hz and above in all five; at 17 dB in four of five, with
  no wrong character and no wrong mode. (BPSK31 is copied further down.)
- Next to another signal, each with different text:

  | Apart | QPSK31 beside PSK31 | Two QPSK31 |
  |---|---|---|
  | 40 Hz | two lines, the QPSK text not whole | two lines, neither text whole |
  | 50, 60 Hz | two lines, the QPSK text incomplete, a few wrong characters | two lines, neither text whole, a few wrong characters |
  | 70, 80, 100 Hz | both whole | both whole |

  A QPSK31 signal 20 dB weaker than a BPSK31 and a QPSK31 signal 100 Hz
  either side of it: three lines, all text whole. (Until 2026-12-22 the
  strong BPSK station's line gained one wrong character in that test when
  it stopped while the weak neighbour was still sending. The character that
  straddled the end of the over was made of the last two symbols of the
  station's filter tail and three symbols of what was left, and passed as
  "weaker than it was but still coherent". That rule now also needs a
  level that held through the character — its weakest symbol within 14 dB
  of its strongest — and such a character is held back and dropped when
  the squelch closes. `Tests/DSPTests/PSKBrowserEndOfOverTests.swift`: the
  recorded case in fourteen runs (eight noise seeds, four more in four
  times the noise, two with QPSK browsing off), 24
  cases of a strong BPSK31 station stopping 70 to 130 Hz from a neighbour
  20 or 26 dB weaker, no character not sent; a station that drops 20 dB in
  mid-over still loses nothing; first BPSK31 text is still 2.9 s after the
  signal comes up.)
- Twenty minutes of noise: no line. A carrier, a keyed carrier, two-tone
  FSK and 8-tone FSK with QPSK browsing on: no line. (The 8-tone signal,
  tones 31.25 Hz apart, got an empty PSK125 line before this change; a
  check on the signal's envelope now refuses it.)

Wide span (`Tests/DSPTests/PSKWideBrowserTests.swift`, generated I/Q):

- Seven PSK31, PSK63 and QPSK31 signals in four places of a 48 kHz span,
  with a carrier, a keyed carrier and an FSK signal elsewhere in it: seven
  lines, each on its own radio frequency (within 3 Hz) with its mode,
  callsign and text; nothing else was ever listed. The scout made 16 visits.
- A signal where two regions overlap: one line. More active places than the
  limit: never more than the limit decoded. A region whose station stopped:
  given up. Six minutes of noise on a 48 kHz span: no line and no scout
  visit.
- **Cost, 192 kHz span, PSK in six places (the limit), 24 signals, all 24
  identified.** Optimised (release) test build on a Mac with an M5 Max,
  other builds running: 0.70 s of processing for 60 s of span — **about
  1.2 % of one processor core** — with the channelizer on the CPU, 2.1 %
  with it on the GPU (at this span the GPU round trip costs more than it
  saves; the app uses the GPU, as the skimmer does); an empty span 0.3 %
  and 1.3 %. The unoptimised test build: 40 % (CPU) and 16 % (GPU). One
  run each. Wider spans cost more in the channelizer and were not measured.
- **Cost of QPSK browsing in the passband:** the 24-signal test below took
  0.45 % of a core in the optimised build and 4.3 % in the unoptimised one
  (it was about 1.7 % unoptimised before, on the same machine): while a
  signal's mode is undecided it runs three demodulators, not one.

Passband, BPSK:

- Eight simultaneous PSK31 signals inside 2 kHz, 30 dB apart in strength
  (the weakest 15 dB over the noise in its own bandwidth), at a realistic
  receive level (−70 to −100 dBFS) and again near full scale: eight lines,
  each with the right text and callsign. A ninth signal switched on mid-test
  had its line 0.9 s later.
- PSK125: a strong and a weak PSK125 station beside a PSK31 and a PSK63 one
  gave four lines, each with its own rate, carrier (within 3 Hz) and
  callsign, and no extra line on the wide signals; an idling PSK125 station
  gave one line on its carrier; a PSK125 signal about 10 dB over the noise
  in 125 Hz was found and identified.
- Ten minutes of noise: no line, no demodulator started, no callsign.
- Five minutes of noise bands 60, 130 and 260 Hz wide, 12 dB over the floor
  (which the detector does look at, about 1,100 times): every look rejected,
  no line.
- Carriers, a keyed carrier and an FSK signal: looked at and rejected, no
  line.
- A dial move in mid-over (30 Hz at once, and ten 1 Hz steps): the line
  kept its number, text and callsign, moved to the new offset and carried on
  printing clean text; a move that took one of two signals out of the filter
  dropped that line only. The splice in these fixtures is a generated
  frequency step, not a recording of a radio being tuned.
- The report for the crab, the Control API keys, the caption text and the
  Decode a Recording output are unit-tested on generated signals. The
  caption hook into a live stream and the Control API keys in the running
  app are compiled, not exercised.
- Close PSK31 signals (`Tests/DSPTests/PSKBrowserCloseSignalsTests.swift`,
  generated signals with different text on each, 45 s, at 37 dB and at
  25 dB over the noise). "Two" means each signal had its own line on its
  own carrier with its own text complete; "before" is the same audio with
  the new search switched off.

  | Apart | Equal strength, before | Equal strength, now | One 10 dB weaker, before | One 10 dB weaker, now |
  |---|---|---|---|---|
  | 30 Hz | none or one line | no line at all | one line | one line (the stronger) |
  | 35 Hz | one line | two | one line | two lines, the weaker's text incomplete |
  | 40 Hz | none or one line | two | one line | two |
  | 45 Hz | none | two | one line | two |
  | 50 Hz | one line | two | one line | two |
  | 60 Hz | one line | two | one line | two |
  | 70 Hz | two | two | one line | two |
  | 80 Hz | two | two | two | two |

  The equal-strength results from 40 Hz are asserted with two noise seeds
  each; the 10 dB results are asserted from 60 Hz and are one run each
  below that. In no case did two signals give a third line. Three signals 40 Hz apart
  gave three lines. One signal alone gave exactly one line while idling for
  40 s and while sending, at 51, 37, 25 and 17 dB over the noise. Two
  idling signals (40, 50 and 60 Hz apart, equal and 10 dB apart) gave lines
  only on the two carriers. When one station of a pair 40, 50 or 60 Hz
  apart stopped and the other carried on, the line of the one that stopped
  gained no characters and kept its frequency. Twelve pairs 45 Hz apart
  (24 signals) gave 24 lines.
- **Cost of 24 simultaneous signals: 1.07 to 1.16 s of processing for 60 s
  of audio — about 1.9 % of one processor core** (five runs, 1.78 to
  1.93 %), measured on a Mac mini (M4 Pro) in the unoptimised test build,
  while other builds were running. The released app is compiled with
  optimisation and has not been measured separately; the panel shows the
  live figure. With no PSK signal present the browser costs one small
  spectrum four times a second. The close-signal search (#573) left the
  channel filter the same length; on a Mac with an M5 Max, with other
  builds running, the 24-signal test above took 1.62 to 1.70 % of a core
  in three runs after the change (it was not measured on that machine
  before it) and 24 signals in twelve close pairs took 1.63 %.
