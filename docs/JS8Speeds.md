# JS8 speeds

JS8 has five speeds. HermitSDR's native decoder receives **Normal** only.
**Slow and Fast are not decoded yet**, and this page says exactly why: one
figure each of them needs is not in any published JS8Call document, and
HermitSDR does not take protocol figures from JS8Call's source code or guess
them (#600).

What changed in this build is preparation: every decoded JS8 frame and every
message in Decode › JS8 Conversations now records the speed it was sent at,
and frames are only ever joined into one message when they share a speed. No
new speed is received and nothing new appears on screen.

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
2. **A request to the JS8Call project** to print the arrays and start times
   in the user guide.
3. **A sourcing decision** to accept these constants from the project's
   source as protocol facts, as was done for the message grammar in #324.

## What a multi-speed receiver needs beyond the arrays

Assessed on paper. None of this is built.

- **Periods.** Each speed keeps its own clock: 30, 15 and 10 s periods all
  start together at the top of every half minute, so one audio stream feeds
  three captures of different lengths.
- **Transform sizes.** The Normal decoder analyses two symbols at a time
  (3,840 samples). The same design gives 7,680 samples for Slow, which
  Apple's Accelerate transform accepts, and 2,400 for Fast and 1,200 for
  JS8 40, which it refuses (checked: lengths must be a power of two times 1,
  3, 5 or 15). Fast and JS8 40 need the audio resampled first or another
  transform.
- **Overlap.** A Slow signal 25 Hz wide can sit inside a Normal or Fast
  signal's bandwidth. The message assembler already keeps them apart (below).
- **Stale time.** A Slow message with one missed frame already has a 60 s
  hole, which is the time after which an unfinished Normal message is closed.
  Slow therefore waits four periods (120 s). This is HermitSDR's choice, not
  a protocol figure.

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

Measured on the development Mac (Apple M5 Max), one 15 s slot of 12 kHz
audio through the Normal decoder, median of several runs, one thread, while
other builds were running on the same machine:

| Slot content | Optimised build (as released) | Unoptimised test build |
| --- | --- | --- |
| Noise only | 22 ms | 1.3 s |
| Six stations | 20 ms | 1.2 s |

The released app therefore spends about 0.15 % of one processor core on
Normal JS8. A quiet slot costs as much as a busy one: nearly all the time
goes into the spectrogram and the search for synchronisation tones, not
into the frames found. The optimised figure comes from a stand-alone
benchmark compiled from the decoder's source files, not from the app.

The cost with Slow and Fast added could not be measured, because they are
not built. An estimate from the amount of work the same design would do
(transforms, synchronisation search and error correction per 15 s): Slow
about as much again as Normal, Fast about 1.4 times Normal, so all three
about 3.4 times Normal alone, or roughly 70 ms per 15 s. This is an
estimate, not a measurement.

**Switches.** There is no per-speed switch yet, because there is only one
speed to switch. When Slow and Fast arrive each gets its own, with Normal
on. Recommendation: Slow and Fast on as well, unless the measurement then
contradicts the estimate. At well under one percent of a core there is no
cost reason to leave them off, and the guide tells operators that others
"typically expect" every speed to be received.

## Speed and timing in message assembly

Decode › JS8 Conversations builds messages from frames heard on the same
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

These rules are tested with hand-written Slow and Fast frames. They have not
met a decoded Slow or Fast frame, because there is none yet.

## Owed

- Slow and Fast receive, and with them the per-speed switches, the speed
  shown beside each decode, and the mixed-speed audio tests.
- An independent recording, or an off-air check, for every speed. Normal
  included: the decoder's tests use HermitSDR's own encoder, and no JS8Call
  recording is kept as a fixture.
