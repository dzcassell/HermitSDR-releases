# JS8 speeds

JS8 has five speeds. HermitSDR's native decoder receives **Normal** only.
**Slow and Fast are not decoded yet**, and this page says exactly why: one
figure each of them needs is not in any published JS8Call document, and
HermitSDR does not take protocol figures from JS8Call's source code or guess
them (#600).

Two rounds of preparation have shipped. Nothing new is received and nothing
new appears on screen after either.

- **2026.1202_002:** every decoded JS8 frame and every message in Decode › Text & Messaging ›
  JS8 Conversations records the speed it was sent at, and frames are only
  ever joined into one message when they share a speed.
- **December 2026, second round:** the decoder itself can now be driven at
  any of the four published symbol rates, capturing each speed on its own
  period clock and decoding them side by side, in the live receive path and
  in Decode a Recording alike. It is tested end to end at Slow, Fast and
  JS8 40 with *stand-in* synchronisation tones that are deliberately not
  JS8's. The app still switches on Normal only, because Normal is the only
  speed whose real tones are known. There is also now a measuring tool that
  reads the missing tones out of a recording (below). The guide was checked
  again on 2026-12-25: it is still version 4.0 and still prints none of the
  missing figures.

## What is published, and where

All figures come from the *JS8Call User Guide*, version 4.0 dated 2026-09-06
(the PDF the JS8Call project links from its downloads page). The older
*JS8Call Guide* by KN4CRD gives the same figures for Slow, Normal, Fast and
Turbo. The Nexus manual linked from the issue repeats the periods and
bandwidths and adds nothing else.

| Figure | Slow | Normal | Fast | JS8 40 (Turbo) | JS8 60 (Ultra) | Guide section |
| --- | --- | --- | --- | --- | --- | --- |
| Period | 30 s | 15 s | 10 s | 6 s | 4 s | Operating JS8Call › Mode Speed |
| Bandwidth | 25 Hz | 50 Hz | 80 Hz | 160 Hz | 250 Hz | Mode Speed |
| Speed | 8 WPM | 16 WPM | 24 WPM | 40 WPM | 60 WPM | Mode Speed |
| Stated sensitivity | −28 dB | −24 dB | −20 dB | −18 dB | −16 dB | Mode Speed |
| Time on the air per frame | 25.28 s | 12.64 s | 7.9 s | 3.95 s | "3-second Tx" | Technical Implementation › Modulation; Duty Cycle for JS8 60 |
| Tones / symbols | 8 / 79 | 8 / 79 | 8 / 79 | 8 / 79 | not published | Modulation |
| Symbol rate | 3.125 Bd | 6.25 Bd | 10 Bd | 20 Bd | not published | Modulation |
| Tone spacing | 3.125 Hz | 6.25 Hz | 10 Hz | 20 Hz | not published | Modulation |
| Samples per symbol at 12 kHz (derived: 12,000 ÷ symbol rate) | 3,840 | 1,920 | 1,200 | 600 | — | derived |
| Synchronisation arrays | **not published** | one array in all three blocks, shared with the first FT8 | **not published** | **not published** | not published | Modulation |
| Where in the period a frame starts | **not published** | not published (the decoder searches for it) | **not published** | **not published** | not published | — |

The published figures agree with one another: 79 symbols at the printed
symbol rate give the printed time on the air for all four speeds, and eight
tones at the printed spacing give the printed bandwidth. A test checks this.

### The missing figure

The guide's Modulation section says:

> Normal speed is the closest relative to FT8. It uses 3 blocks of 7 tones 7x7
> Costas array for synchronization for backwards compatibility.
>
> Fast, JS8 40 (formerly "Turbo"), and Slow speeds use 3 blocks of 7 tones with
> each block transmitting a unique 7x7 Costas array.

A JS8 frame begins, is split in the middle and ends with a block of seven
known tones. A receiver finds a frame, and learns its exact time and
frequency, by looking for those known tones. For Slow, Fast and JS8 40 the
guide says the three blocks differ from Normal's and from each other, but it
does not print the three tone sequences. There are 200 different arrays of
that size, so they cannot be worked out from the description.

The guide is also silent on three things a decoder would take for granted:
that the three blocks sit at the same symbol positions as at Normal, that
the tones carry their bits the same way, and that the error-correcting code
and checksum are the same. The table's "8 / 79" and the remark that the
speeds differ in sensitivity "all else being equal" suggest so; they do not
say so.

The same section adds: "the code is the source of truth for the
implementation." HermitSDR does not read that code.

## State of each speed

| Speed | Received | Evidence |
| --- | --- | --- |
| Normal | Yes, as before | HermitSDR's own encoder in tests; that encoder's Normal frames were decoded by JS8Call 3.0.3 over an audio loopback in September 2026 |
| Slow | **No** — blocked on the three synchronisation arrays | none |
| Fast | **No** — blocked on the three synchronisation arrays | none |
| JS8 40 | No — same blocker; assessed below | none |
| JS8 60 | No — nothing but its period, bandwidth and frame length is published; assessed below | none |

No independently produced recording of any speed was found: the JS8Call
site's downloads, tools and training pages and the user guide offer none.
JS8Call itself was not run to make one. The guide documents no way to run it
without its windows, and this work was done without using the screen.

## How to unblock Slow and Fast

Any one of these would do. They are decisions for the project's owner.

1. **A recording per speed.** A strong recording of one frame at each speed,
   made off the air or from a JS8Call station's audio output, shows the
   seven tones of each block directly in a spectrogram. Measuring a signal
   is not reading source code. Three clean frames per speed, of known text,
   would give the arrays and the start time, confirm or refute the three
   assumptions listed above (a frame whose checksum verifies settles them),
   and then serve as the independent test recording the issue asks for.
   The tool for this is built: see "Measuring a recording" below.
2. **A request to the JS8Call project** to print the arrays and start times
   in the user guide.
3. **A sourcing decision** to accept these constants from the project's
   source as protocol facts, as was done for the message grammar in #324.

## Measuring a recording

`JS8SyncSurvey` (in `HermitSDR/DSP/Digital/JS8SyncSurvey.swift`) reads one
strong frame out of a recording without knowing any synchronisation tones.
Given the speed, it finds the time and frequency at which the strongest of
eight equally spaced tones carries the most power over 79 symbols, and
reports:

- the strongest tone in each of the 79 symbols, and by how many decibels it
  led the next strongest;
- the three blocks at symbols 0 to 6, 36 to 42 and 72 to 78, and whether
  each is a Costas array;
- whether the frame then decodes with Normal's error-correcting code, bit
  order and checksum, and its text if so.

A verified checksum settles the three unstated assumptions at once. The
three measured blocks are then that speed's arrays, obtained from a signal.
The frame's start time in the period needs more than one frame: either a
recording whose own start time is known to a fraction of a second, or a
sender and receiver on the same clock. The survey reports where the frame
starts in the audio, not in the period.

To run it on a WAV file (any sample rate; the first channel is used; keep
it to about a minute with one strong frame, and nothing stronger than the
frame between 200 and 3,000 Hz):

```
HERMITSDR_JS8_SURVEY_WAV=/path/recording.wav HERMITSDR_JS8_SURVEY_SPEED=slow \
  python3 tools/swiftpm.py test --filter JS8SyncSurveyTests/testSurveyARecordingWhenRequested
```

The speed is `slow`, `normal`, `fast` or `js8-40`. The report is printed.

What it has been checked against: Normal frames from HermitSDR's own
transmit modulator, where it returns the published Normal array in all
three blocks and the right text; and Slow, Fast and JS8 40 frames from the
test modulator, where it returns the stand-in tones it was given. It has
not been run on a recording of a real Slow, Fast or JS8 40 signal, because
there is none. It is a strong-signal measurement, not a weak-signal
detector, and a steady carrier stronger than the frame will be found
instead (it shows as the same tone in every symbol).

**Once the three blocks of a speed are known** they go into
`JS8Speed.syncArrays`, with their source. That alone makes the speed
receivable in the live path and in Decode a Recording. The per-speed
switches in the interface, the speed shown beside each decode and the
speed filter are then small additions; they are deliberately not built
now, because a switch for a speed that cannot be received would promise
something the app does not do.

## How the multi-speed receiver works

Built and tested with stand-in tones; switched on for Normal only.

- **Periods.** Each speed keeps its own capture and its own clock: 30, 15,
  10 and 6 s periods counted from the top of the minute, so one audio
  stream feeds up to four captures of different lengths. That periods are
  counted from the top of the minute is published for none of the speeds;
  it is how Normal behaves and is assumed for the others.
- **Transform sizes.** The decoder analyses two symbols at a time: 3,840
  samples at Normal and 7,680 at Slow, which Apple's Accelerate transform
  accepts, and 2,400 at Fast and 1,200 at JS8 40, which it refuses
  (lengths must be a power of two times 1, 3, 5 or 15). Fast and JS8 40
  audio is therefore resampled from 12 kHz to 9.6 kHz first, which gives
  1,920 and 960. The resampler passes 200 to 3,200 Hz within 0.1 dB and
  holds what would fold into that band more than 45 dB down (tested).
- **One back end.** All speeds share the error-correcting decoder, the
  checksum and the frame unpacking. Finished periods of all speeds queue
  for one worker, so the decoder never uses more than one processor core.
- **Switching speeds.** The decoder can switch any speed off and on while
  running; switching one off drops its capture in progress and its
  unfinished messages and leaves the others alone. Nothing in the interface
  uses this yet.
- **Overlap.** A Slow signal 25 Hz wide can sit inside a Normal or Fast
  signal's bandwidth. Messages are kept apart by speed, both in the
  decoder's own text lines and in JS8 Conversations (below). Two signals
  truly on top of each other still interfere, as at any one speed: the
  weaker one is lost.
- **Stale time.** A Slow message with one missed frame already has a 60 s
  hole, which is the time after which an unfinished Normal message is closed.
  Slow therefore waits four periods (120 s). This is HermitSDR's choice, not
  a protocol figure.
- **Reported time.** Normal reports a frame's time against half a second
  into the period, as it always has. No start time is published for the
  other speeds, so theirs would be reported against the period start.

### Limits found while testing

- A frame must lie wholly inside its period to be decoded, and must begin
  at least half a symbol after the period starts and end at least a symbol
  and a half before it ends. This is true at Normal too and has never
  mattered there, because Normal frames start half a second in. Whether it
  matters at the other speeds depends on their start times, which are not
  published. If a speed turns out to start right at the period boundary,
  its capture will need a short lead-in from the previous period.
- A receiving clock that is behind by more than a frame's start time cuts
  the frame's beginning off. JS8Call's guide asks for clocks within 2 s;
  how much of that each speed tolerates here again depends on the start
  time.
- A sender's sound card that runs 500 parts per million fast or slow is
  decoded at every speed (tested at −6 dB).

### JS8 40 (Turbo)

Published as fully as Slow and Fast, and blocked on the same arrays. Its
frame is 3.95 s in a 6 s period, 160 Hz wide, 6 dB less sensitive than
Normal by the guide's own account. The guide says it is "not suitable for
sending MSG's" and takes no part in the heartbeat network. Cost: 2.5 periods
per 15 s, over a wider signal, so fewer fit in a passband. It should follow
Fast, with the same recording method, once Fast is verified.

### JS8 60 (Ultra)

Not ready to implement. The guide gives its period (4 s), bandwidth (250 Hz),
speed and sensitivity, calls it experimental, and prints in place of its
modulation row: "Experimental - specs not published and may change in the
future". The guide says a frame is on the air for 3 s; the Nexus manual says
about 2.6 s. The guide warns it is "more cpu intensive than other modes and
can be unreliable". Recommendation: leave it until the JS8Call project
publishes and settles it.

## Decode cost

Measured on the development Mac (Apple M5 Max), one period of 12 kHz audio
per speed, median of several runs, one thread, while other builds were
running on the same machine. The figures for Slow, Fast and JS8 40 were
measured with the stand-in synchronisation tones; the amount of work does
not depend on which tones are looked for.

| Speed | Period | Noise only, optimised build | Six stations, optimised build | Unoptimised test build (worst of the two) |
| --- | --- | --- | --- | --- |
| Slow | 30 s | 38 ms | 36 ms | 1.9 to 2.5 s |
| Normal | 15 s | 22 ms | 21 ms | 1.4 s |
| Fast | 10 s | 20 ms | 19 ms | 1.3 s |
| JS8 40 | 6 s | 17 ms | 16 ms | 1.3 s |

All four speeds together cost 227 ms of decoding in every 30 s in the
optimised build, which is 0.76 % of one processor core; Normal alone, as
the app runs today, is 0.15 %. Every period is decoded in well under a
hundredth of its own length. A quiet period costs as much as a busy one:
nearly all the time goes into the spectrogram and the search for
synchronisation tones, not into the frames found. The optimised figures
come from a stand-alone benchmark compiled from the decoder's source files,
not from the app; the unoptimised ones from the test suite, where all four
speeds together still keep up with real time (15 to 16 s of decoding per
30 s).

**Switches.** There is no per-speed switch in the interface yet, because
there is only one speed to switch. When Slow and Fast arrive each gets its
own, with Normal on. Recommendation: every received speed on by default. At
under one percent of a core for all four there is no cost reason to leave
any off, and the guide tells operators that others "typically expect" every
speed to be received.

## Speed and timing in message assembly

Decode › Text & Messaging › JS8 Conversations builds messages from frames heard on the same
audio offset. Since this build:

- Frames join only when they have the **same speed**. Two stations on one
  offset at different speeds give two messages, and a new message at one
  speed no longer closes an unfinished one at another.
- A missing frame is counted in the message's **own period** (30, 15 or
  10 s).
- A continuation frame that arrives **after the stale time** of the message
  on its offset, or from before it when a replay rewinds, is no longer
  joined to that message. The old message is closed as STALE and the late
  frame is shown as a fragment with MISSED START. Before, with no clock tick
  in between (an offline decode of a long recording, for example), the tail
  of one transmission could be attached to the head of another and
  attributed to the first sender.
- Each saved message records its speed. History saved by earlier builds has
  none and is read as Normal; it loads unchanged.

These rules are tested with hand-written Slow and Fast frames, and since
the second round with mixed-speed audio decoded through the live capture
path using stand-in tones. They have not met a real Slow or Fast frame,
because none can be decoded yet.

## Owed

- The three synchronisation arrays of Slow, Fast and JS8 40, and each
  speed's start time in the period: an owner decision on how to obtain them
  (above). Until then no speed but Normal is received.
- Then: the arrays in `JS8Speed.syncArrays`, the per-speed switches (saved
  with the settings and in the settings backup), the speed shown beside each
  decode and in JS8 Conversations, and a speed filter.
- An independent recording, or an off-air check, for every speed. Normal
  included: the decoder's tests use HermitSDR's own encoder, and no JS8Call
  recording is kept as a fixture.
