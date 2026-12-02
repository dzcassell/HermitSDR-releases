# Background Decoder Jobs

*Decode ▸ Signal Analysis ▸ Background Decoder Jobs.* Issue #599. Receive only.

A background job is a decoder with a name and a frequency of its own. It
listens inside the span the radio is already sampling, so it keeps decoding
while you use the main receiver for something else in that span: tune
around, change mode, listen to a different signal.

This is the first milestone: **two jobs, FT8 or WSPR, each started and
stopped by hand.**

**State of testing.** Everything below was tested on signals generated
inside the test suite at radio levels, from the real FT8 and WSPR
encoders. **It has not yet been tried on a radio.** See
[What has not been checked](#what-has-not-been-checked).

## Using it

1. Connect a radio and look at a span that covers the frequencies you want.
   With a 192 kHz span centred on 14.100 MHz, both 14.074 MHz (FT8) and
   14.0956 MHz (WSPR) are inside it.
2. Open *Decode ▸ Signal Analysis ▸ Background Decoder Jobs*. Two jobs are
   there to begin with, "20 m FT8" on 14.074 MHz and "20 m WSPR" on
   14.0956 MHz. Change the name, the frequency and the mode as you like.
3. Press **Start** on a job. Press **Stop** to end it.

The frequency is the upper-sideband dial frequency in MHz: what the main
dial would read to hear the same signals. A job takes the 3 kHz above it
(100 to 3100 Hz of audio), as a receiver in USB data mode would.

A job's name, frequency and mode can be changed only while it is stopped.
The definitions are remembered between launches. **No job is ever started
at launch**: after a restart every job is stopped until you start it.

## What a job does and does not do

- **It never tunes the radio.** The main dial and the span stay yours. A
  job has no way to change either.
- **It follows the span.** Tuning the main receiver inside the span changes
  nothing for a job. When the span itself is moved and the job's frequency
  is still inside it, the job carries on.
- **It pauses outside the span.** When the span no longer covers the job's
  frequency, the job pauses. When the frequency is back, it resumes by
  itself at the next slot. The usable part of a span is its middle 90 %.
- **It takes live samples only.** While a recording is being played back,
  jobs wait: they time their slots by the clock.
- **It cannot hold up reception.** Each job has a queue one second of span
  long and a worker of its own. If a job falls behind by more than that,
  new blocks are counted and dropped for that job only.

## Status

| Status | Meaning |
| --- | --- |
| Stopped | Not started. |
| Waiting for samples | Started; nothing has arrived from the radio yet. |
| Running | Decoding. |
| Paused: outside the sampled span | The span does not cover the job's frequency. It resumes when it does. |
| Samples were interrupted | The samples had a gap, or the span's sample rate changed. Shown for ten seconds. |
| Overloaded | Blocks were dropped because the job could not keep up. Shown for ten seconds. |
| Samples have stopped | The radio disconnected, a recording is playing, or nothing has arrived for two seconds. |
| Paused: span rate not usable | The span is sampled below 24 kHz or above 20 MHz. |

Under the status line each job counts its decodes, dropped blocks,
interruptions and pauses, and shows where it sits in the span and how much
of one processor core its channel filter is using.

Whenever the samples are not continuous (a pause, a gap, dropped blocks, a
new sample rate, a disconnect) the slot being received is thrown away
whole and the job waits for the next slot boundary: every 15 seconds for
FT8, every even minute for WSPR. A slot that began while the job was away
is not picked up half-way.

## Where the decodes go

- The list in the window: time, job, mode, frequency, signal-to-noise
  ratio, timing and the message.
- **Decoder Activity** shows each running job beside the main receiver's
  decoders, with the job's name as a badge and the job's frequency.
- **Stations Heard**, at the job's frequency.

Job decodes are **not** uploaded to PSK Reporter or wsprnet in this
release. The upload path is written but has only been compiled; it stays
off until a job has been compared with the main decoder on a live radio,
so that a frequency error cannot put wrong spots into public databases.

They are deliberately not added to the main waterfall's labels, the FT8
panel or the FT8 auto-sequencer: they belong to another frequency.

## What was measured

All on generated signals, noise about 90 dB and signals about 110 dB below
full scale, on an Apple M5 Max, in a debug build of the test suite.

- **Two jobs on one span.** An FT8 job on 14.074 MHz and a WSPR job on
  14.0956 MHz ran on one 96 kHz span for two minutes while the centre of
  the span was moved twelve times, each move reaching the jobs about 43 ms
  late. All eight FT8 slots (signal 5 dB under the noise in 2.5 kHz) and
  the WSPR transmission (15 dB under) decoded under the right job name and
  frequency.
- **Against decoding the same signal on its own.** The FT8 job reported
  the same message and frequency as the decoder fed the same signal
  directly, a signal-to-noise figure 2.5 dB lower and a start time 0.08 s
  later. The WSPR job reported the same message, frequency and timing and
  a signal-to-noise figure 0.2 dB lower.
- **Leaving the span.** With the span moved away for 14 seconds, the slot
  that was cut and the slot that began while away gave nothing, and the
  following slots decoded.
- **Sample-rate change** (96 to 192 kHz in mid-slot), **disconnect**
  (20 seconds), **silence** (5 seconds without warning): the slot that was
  cut gave nothing; the next whole slot decoded.
- **Overload.** With a job's worker held for four seconds of span, the
  receive side kept returning at once, one second of span was kept and
  three seconds were counted as dropped, and the cut slot gave nothing.
- **Cost of one job's channel filter**, as a share of one core, over
  three runs while other builds were using the machine: 0.10 to 0.11 % at
  a 48 kHz span, 0.11 to 0.12 % at 96 kHz, 0.12 to 0.14 % at 192 kHz,
  0.16 to 0.19 % at 384 kHz and 0.38 to 0.47 % at 1.536 MHz. On top of
  that the decoder itself took 0.02 to 0.03 s per 15-second FT8 slot and
  0.64 to 0.76 s per two-minute WSPR slot, each slot holding one signal;
  a busy band costs more.

## What has not been checked

- **Nothing here has run on a radio.** The first thing to check is that an
  FT8 job on a busy band decodes about what the main FT8 decoder does on
  the same frequency.
- **Moving the span on a real radio.** A job hears of a move of the span's
  centre a little before or after the samples change. The test allows
  43 ms. If a radio takes much longer, FT8 slots during which the span was
  moved may be lost; WSPR is less sensitive.
- **Frequency accuracy** is the radio's. A job applies no calibration of
  its own.
- **Transverters.** A job's frequency is the frequency at the radio.
  Decodes are reported at the on-air frequency the transverter setting
  gives. An inverting transverter is not supported.
- Only FT8 and WSPR. FT4, more than two jobs, jobs that start by
  themselves, and jobs on a second receiver are not in this milestone.
