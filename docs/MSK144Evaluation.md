# MSK144 receive evaluation (#594)

*Engineering report, 2026-12-02. Nothing here is in the interface: no window,
no live receive, no transmit.*

## Result in short

- An offline MSK144 receive **front end** was built and measured: it finds
  full-length frames in 12 kHz receive audio, reports each one's time and
  audio frequency, and demodulates it to 144 soft bits.
- It **cannot yet decode a message with error correction.** The two published
  documents do not give the (128,90) parity-check matrix or the 13-bit CRC
  polynomial, and the WSJT-X source, where they are defined, is GPL and was
  not read. The work stops at that boundary on purpose.
- Up to that boundary the front end agrees with WSJT-X 3.0.0: on the official
  sample recordings it finds all three pings the reference decodes, at the
  same time and frequency, with 0, 0 and 1 wrong bits among the 77 message
  bits of the best single frame. Audio made by this project's own test
  modulator is decoded by the reference decoder.
- Recommendation: **proceed to live receive only after the owner decides how
  the missing code tables may be obtained** (see "What is missing"). With
  the tables, the remaining decoder work is small; without them there is no
  shippable decoder.

## What was built

| Piece | File | What it does |
|---|---|---|
| Frame constants and tone/bit relation | `HermitSDR/DSP/Digital/MSK144FrontEnd.swift` (`MSK144`) | 144-bit frame {S8, D48, S8, D80}, sync word, codeword positions, conversion between frame bits and the two-tone sequence |
| Streaming front end | same file (`MSK144FrontEnd`) | 1500 Hz mixer and low-pass to complex baseband; sync-word correlation at every sample over a ±200 Hz range; carrier frequency, phase and bit timing from the whole frame; half-sine matched filter; 144 log-likelihood ratios; sync-error count, quality and signal-to-noise estimate per frame |
| Unverified message reader | `HermitSDR/DSP/Digital/MSK144UncodedReader.swift` | Reads the 77 message bits straight off a frame through the existing FT8 77-bit unpacker (`ft8_lib`), and reports a message only when two separate frames carry the same 90 leading bits. No error correction, no CRC |
| Test modulator (test target only) | `Tests/DSPTests/MSK144TestSignal.swift` | The waveform built two independent ways (offset-QPSK pulses; continuous-phase FSK), noise and ping generation |
| Tests | `Tests/DSPTests/MSK144FrontEndTests.swift` | 16 tests; one re-runs the official-recording comparison when the recordings are on disk |

A frame that spans two audio blocks is found when the rest arrives; block
size does not change the output. A ping that starts part-way through a
frame is still used: frames repeat without gaps, so any 72 ms that hold both
sync words hold one whole frame, and the demodulated window slides onto the
ping's energy.

Out of scope and not built: the 20 ms short-form ("Sh") messages, averaging
of several frames, phase equalisation, any interface, any transmit.

## Sources, element by element

| Element | Source |
|---|---|
| 2000 baud, tones 1000 / 2000 Hz, 1500 Hz audio carrier, half-sine offset-QPSK pulses of 1 ms, 144-bit frame {S8, D48, S8, D80}, 72 ms | Franke and Taylor, "The MSK144 Protocol for Meteor-Scatter Communication", QEX 2017 |
| 77 message bits + 13 CRC bits, (128,90) code, ±200 Hz tolerance, frames repeated without gaps | WSJT-X 3.0 User Guide, section 20.3.2 |
| Sync word `01110010` (in the QEX paper's bit convention) | Read off the channel symbols the User Guide prints for `msk144code "K1ABC W9XYZ EN37"` (section 22): the printed symbols are the tone sequence; both sync positions give the same eight bits |
| Which channel carries even bits | The two documents disagree (the paper: quadrature; the guide: in-phase). The paper's reading was used; with it the demodulated bits match the reference decoder's messages (below) |
| Position of the message in the codeword: bits 0–76, in order | **Observed, not documented.** In three off-air messages of the official sample recordings the first 77 codeword bits are the packed message WSJT-X reports |
| 77-bit message packing | Existing `ft8_lib` (MIT) message codec already in the project |
| Sync search, frequency, phase and timing estimation, matched filter, soft bits | First-principles signal processing; no reference implementation consulted |

The example in the User Guide's utility section is from the earlier 72-bit
protocol: its symbols carry the sync word but not the 77-bit packing of the
message shown.

## What is missing

Three things the decoder needs are in neither document:

1. **The (128,90) parity-check matrix** (38 checks over 128 bits), or the
   generator derived from it. The QEX paper says the definitions "can be
   found in the open source code" and describes only the older (128,80)
   code's row and column weights.
2. **The 13-bit CRC**: polynomial, and how the 77 bits are padded before it
   is computed.
3. Confirmation that codeword bits 77–89 are that CRC and bits 90–127 the
   parity (assumed from the layout; consistent with what was observed).

No attempt was made to guess them. Ways forward, for the owner to choose:

- Ask the protocol's authors whether the two tables may be used as protocol
  constants in a non-GPL program, or find a published, citable statement of
  them.
- Decide whether transcribing the two numeric tables (not code) from the
  GPL source is acceptable. This project's JS8 decoder already carries the
  (174,87) tables on that basis.
- Recover the code from valid codewords: it is linear, so 90 independent
  error-free codewords determine it. WSJT-X ships `msk144code` for exploring
  messages and channel symbols, but in the 3.0.0 Apple-silicon build its
  symbol printout is garbled (digits replaced by `*`), so this was not
  possible today, and it would be a sourcing decision in any case.

One error-free codeword was captured for whoever continues: three
consecutive frames of `181211_120800.wav` agree on all 128 bits, and the
reference decodes that ping as `CQ KD9VV EN71`. It is in the test file as
`offAirCodeword`; a correct parity-check matrix gives zero on it.

## Reference used

- Official WSJT-X sample recordings (12 kHz, 15 s), from the project's
  download area, folder `samples/MSK144/`: `181211_120500.wav`,
  `181211_120800.wav` (current 77-bit protocol) and `160915_113100.wav`,
  `160915_113230.wav` (2016, the earlier 72-bit protocol).
- WSJT-X 3.0.0 for Apple silicon (`wsjtx-3.0.0-ARM-Darwin.dmg`), run only
  from the command line. `jt9 -k -p 15 -f 1500 -F 200 -d 3 <file>` decodes
  MSK144 from a file without the program window. The macOS bundle has no
  MSK144 signal simulator, so test audio with known content was made with
  this project's own modulator instead and checked by feeding it to `jt9`.
- Nothing from WSJT-X is in the repository: no binaries, no recordings.

## Measurements

Signal-to-noise ratios are in a 2500 Hz reference bandwidth, as WSJT-X
quotes them. "Wrong bits" compares hard decisions with the transmitted bits.
Machine: Apple M5 Max, macOS 27.2.1, Swift 6.4.2, optimised build, one core.

### Official recordings

| Recording | Reference decode (`jt9 -k`) | This front end |
|---|---|---|
| `181211_120500.wav` | 8.7 s, 1488 Hz, +8 dB, `K1JT WA4CQG EM72` | Frames at 8.70–8.75 s, 1487 Hz, +7 dB. Best single frame: 76 of 77 message bits right. No repeated-frame read |
| `181211_120800.wav` | 4.6 s, 1453 Hz, +5 dB, `CQ W4IMD EM84` | Frames at 4.42–4.63 s, 1456 Hz, +2 to +4 dB. One frame has all 77 message bits right (unpacks to `CQ W4IMD EM84`); the others have 1–3 wrong. No repeated-frame read |
| same | 12.2 s, 1496 Hz, +7 dB, `CQ KD9VV EN71` | Frames at 12.13–12.24 s, 1497 Hz, +4 dB. Four frames carry identical bits: read as `CQ KD9VV EN71` without error correction |
| `160915_113100.wav`, `160915_113230.wav` | No decode (earlier protocol; 3.0.0 does not decode it) | Frames at 1565–1569 Hz in both files (7.17–7.20 s in the first; 11.34–11.39 s in the second, one with both sync words clean at +1 dB): a station using the earlier protocol, with nothing to compare it against |

So: three of three reference pings found at the reference's time and
frequency (within 0.1 s and 3 Hz); one of three messages readable without
error correction; the other two are one wrong bit away, which any working
(128,90) decoder corrects. The front end reports about 3 dB less signal
than the reference on these off-air pings (it averages over 72 ms; these
recordings also have receiver filter distortion that it does not equalise).

Away from the pings, three more frames in the 30 s of the two 2018
recordings passed the default thresholds, at −3 to −4 dB (one with both sync
words clean), and eight in the 30 s of the 2016 recordings. That is the
rate measured on plain noise (see "Noise"): they are chance alignments. A
frame is not a decode.

### Generated pings, against the reference decoder

700 clips of 15 s, each with one ping carrying the captured off-air codeword,
made by the test modulator: ping length 72–300 ms, random start within the
frame, random offset within ±150 Hz, white noise. Each clip went through
`jt9 -k` and through this front end. 25 clips per cell.

| Ping | SNR | Reference decoded | Front end: frame found | All 77 message bits right | ≤ 4 wrong of 128 | ≤ 9 wrong of 128 | Read by repetition |
|---|---|---|---|---|---|---|---|
| 72 ms | 0 dB | 3 | 12 | 0 | 0 | 2 | 0 |
| 72 ms | +2 dB | 17 | 22 | 0 | 7 | 15 | 0 |
| 72 ms | +4 dB | 23 | 23 | 10 | 15 | 19 | 0 |
| 72 ms | +6 dB | 25 | 25 | 10 | 20 | 24 | 0 |
| 100 ms | −2 dB | 0 | 11 | 0 | 0 | 1 | 0 |
| 100 ms | 0 dB | 8 | 21 | 0 | 3 | 11 | 0 |
| 100 ms | +2 dB | 24 | 22 | 5 | 17 | 21 | 0 |
| 100 ms | +4 dB | 25 | 24 | 18 | 24 | 24 | 0 |
| 100 ms | +6 dB | 25 | 25 | 23 | 24 | 25 | 0 |
| 150 ms | −2 dB | 15 | 12 | 0 | 0 | 1 | 0 |
| 150 ms | 0 dB | 25 | 22 | 0 | 2 | 20 | 0 |
| 150 ms | +2 dB | 25 | 25 | 12 | 22 | 24 | 0 |
| 150 ms | +4 dB | 25 | 25 | 18 | 25 | 25 | 0 |
| 150 ms | +6 dB | 25 | 25 | 24 | 25 | 25 | 11 |
| 300 ms | −4 dB | 11 | 7 | 0 | 0 | 0 | 0 |
| 300 ms | −2 dB | 25 | 19 | 0 | 0 | 2 | 0 |
| 300 ms | 0 dB | 25 | 25 | 0 | 10 | 23 | 0 |
| 300 ms | +2 dB | 25 | 25 | 11 | 25 | 25 | 1 |
| 300 ms | +4 dB | 25 | 25 | 24 | 25 | 25 | 20 |
| 300 ms | +6 dB | 25 | 25 | 25 | 25 | 25 | 25 |

Rows with no decode and no usable frame on either side (−6 dB; 72 ms and
100 ms at −4 dB; 72 ms at −2 dB; 150 ms at −4 dB) are left out.

Reading the table:

- The reference decoded this project's modulator output in every cell where
  the signal allowed, and printed the injected message each time: the
  waveform, sync word, frame layout and bit sense are right. Its frequency
  was within 3.3 Hz of the injected one (0.9 Hz on average) and its
  signal-to-noise figure 0.9 dB above the injected one. It printed no false
  decode in 700 clips; the repetition reader printed no wrong message.
- For pings of one frame or a little more (72–100 ms), the share of clips
  where the front end delivers a frame with at most 9 wrong bits tracks the
  reference's decode count. The QEX paper reports that the earlier
  (128,80) code decoded most frames with fewer than 10 wrong bits; the
  (128,90) code has ten fewer parity bits and will tolerate somewhat fewer.
  How many is unmeasured.
- For longer pings the reference gains 3–5 dB (150 ms at −2 dB, 300 ms at
  −4 dB) by averaging several frames, which is not built here.
- Reading messages without error correction needs about +4 dB on a ping of
  two frames or more. It is an evaluation device, not a receive mode.

### Sensitivity of the front end alone

300 pings per cell, own modulator, random offset within ±150 Hz, random
phase, random position in the frame. "Found" means a frame within 4 Hz of
the true frequency and overlapping the ping passed the default thresholds.

| Ping | SNR | Found | Mean wrong bits of 128 | ≤ 4 wrong | ≤ 9 wrong | ≤ 14 wrong |
|---|---|---|---|---|---|---|
| 72 ms | −2 dB | 24 % | 30.9 | 0 % | 0 % | 3 % |
| 72 ms | 0 dB | 67 % | 18.5 | 3 % | 22 % | 38 % |
| 72 ms | +2 dB | 85 % | 10.7 | 28 % | 53 % | 64 % |
| 72 ms | +4 dB | 93 % | 6.7 | 59 % | 73 % | 84 % |
| 72 ms | +6 dB | 97 % | 4.2 | 69 % | 83 % | 92 % |
| 100 ms | −2 dB | 41 % | 24.2 | 0 % | 3 % | 15 % |
| 100 ms | 0 dB | 77 % | 11.7 | 6 % | 47 % | 65 % |
| 100 ms | +2 dB | 93 % | 5.2 | 65 % | 81 % | 88 % |
| 100 ms | +4 dB | 98 % | 2.8 | 86 % | 92 % | 95 % |
| 150 ms | −2 dB | 58 % | 19.2 | 0 % | 9 % | 31 % |
| 150 ms | 0 dB | 92 % | 7.8 | 15 % | 74 % | 89 % |
| 150 ms | +2 dB | 98 % | 2.4 | 89 % | 97 % | 97 % |
| 300 ms | −4 dB | 33 % | 29.5 | 0 % | 0 % | 2 % |
| 300 ms | −2 dB | 86 % | 14.1 | 0 % | 15 % | 62 % |
| 300 ms | 0 dB | 100 % | 5.7 | 36 % | 95 % | 99 % |
| 300 ms | +2 dB | 100 % | 1.4 | 99 % | 100 % | 100 % |

The default thresholds are strict because here a frame is the end product.
A decoder with parity checks behind it can accept far more candidates. With
the thresholds loosened (sync level 0.16, up to 4 sync-bit errors, quality
0.2) the share of pings that yield a frame with at most 9 wrong bits rises:
72 ms at 0 dB from 22 % to 31 %, 100 ms at 0 dB from 47 % to 61 %, 150 ms at
0 dB from 74 % to 87 %, 300 ms at −2 dB from 15 % to 27 %. The price is on
the order of a hundred candidate frames a second in plain noise, each of
which the code would have to reject.

Pings of 20 ms and 40 ms never gave a frame with 14 or fewer wrong bits at
any level up to +6 dB: under one frame of signal is not enough, as the
protocol's authors say. Those need the short-form messages.

The best frame of a 300 ms ping at 0 dB has 4.5 % of its bits wrong; ideal
coherent detection of this waveform at that level gives 5.7 % on an average
frame. The demodulator itself leaves little to gain; frame averaging is
where the remaining sensitivity is.

### Frequency and time

- Frequency: mean error 0.2–0.5 Hz at +2 dB and above, 0.4–0.7 Hz at 0 dB,
  0.6–0.9 Hz at −2 dB (same runs as the table above), for offsets across
  ±150 Hz; ±200 Hz is exercised in the tests to within 1 Hz.
- Time: the frame start is reported to the sample (1/12000 s) on a clean
  signal; the tests check sample offsets that fall between bit centres.
- Signal-to-noise estimate: within about 1 dB of the injected value from
  −2 to +10 dB on a continuous signal (it reads 1 dB high at −2 dB), and
  unchanged when the same recording is made 76 dB louder.

### Split blocks, invalid frames, noise

- Split blocks: feeding the same audio in blocks of 7, 97, 864 and 1000
  samples gives output identical to one block (test).
- Invalid frames: a signal with the first sync word inverted gives no frame.
  MSK at the right speed carrying random bits and no sync words, at +15 dB,
  gave 4–5 frames in 1.4 s, at most one of them with both "sync words"
  clean by chance, and no message. Sixteen sync bits cannot do better; rejecting these is the job
  of the error-correcting code and CRC.
- Noise: one hour of white noise gave 474 frames past the default
  thresholds (about 8 a minute), 53 of them with no sync-bit error, 32 of
  which unpack to some text if read blindly. None repeated, so the
  repetition reader printed nothing in the hour. This is the load a real
  decoder's parity checks and CRC must reject: with 38 parity checks and 13
  CRC bits behind it, a few hundred candidates an hour is small, but the
  false-decode rate of the real code was not measurable here.

### Processing cost

| Input | Audio seconds per CPU second |
|---|---|
| Noise only | 55 |
| Continuous MSK144 signal at 0 dB (22 frames a second reported) | 28 |
| Official recordings | 28–35 |

Plain Swift loops, no vector library. At the 12 kHz audio rate this is
2–4 % of one core. A belief-propagation pass over 128 bits per frame adds
little. Memory is a few hundred kilobytes.

## Not verified

- Anything after the soft bits: no parity check, no CRC, so no decode in
  the WSJT-X sense and no false-decode rate.
- Off-air evidence is three pings in two recordings from one station on one
  day. No recording from this station's own receivers; no 6 m antenna is on
  record here.
- Performance with transmitter and receiver filter distortion beyond what
  those two recordings contain; frequency drift within a ping; two stations
  overlapping in one ping.
- The first 14 samples of a stream cannot start a frame.
- The 2016 recordings: the earlier protocol appears to use the same sync
  word (one clean frame was found), but there is no reference decode for it
  and it is of no practical use now.

## Recommendation and remaining work

The signal-processing risk the weak-signal audit named — continuous frame
hunting at 2000 baud with no slot clock — is retired: it works, it matches
the reference on real and generated pings, and it costs a few percent of a
core. What remains is, in order:

1. **Owner decision on the two tables** (parity-check matrix, CRC). Nothing
   below can be finished without it.
2. Error correction: a (128,90) belief-propagation decoder fed with
   `MSK144FrameCandidate.codewordLLR`. The JS8 decoder in
   `JS8LDPC.swift` is the same algorithm with fixed table sizes; it needs
   its dimensions made parameters. Then the CRC check, then the existing
   77-bit unpacker (already wired in the reader). Verify with
   `offAirCodeword`, the two official recordings, and `jt9 -k` on generated
   clips as done here.
3. Lower the front end's thresholds once the code can reject false frames
   (they are set high here because a frame was the end product), and
   measure the false-decode rate over hours of noise and of non-MSK144
   signals.
4. Frame averaging over a ping (the reference's 3–5 dB advantage on pings
   of 150 ms and more), then short-form messages for 2 m.
5. Live integration: a decoder in the Digital Modes host fed from SSB
   audio at 12 kHz, decodes with time-in-period and frequency, logging and
   the WSJT-X UDP broadcast. Receive needs a 6 m capable radio and antenna
   for an on-air check.

## Re-running the comparison

1. Download `181211_120500.wav` and `181211_120800.wav` from the WSJT-X
   download area (`samples/MSK144/`) into a folder.
2. Run the focused tests with that folder named:
   `MSK144_SAMPLE_DIR=/path/to/folder python3 tools/swiftpm.py test --filter MSK144FrontEndTests`.
   `testOfficialSampleRecordingsWhenPresent` checks the three pings against
   the reference values in the table above; without the variable it is
   skipped.
3. For the reference side, run a WSJT-X release's command-line decoder on
   the same files: `jt9 -k -p 15 -f 1500 -F 200 -d 3 <file>`.
4. The generated-ping comparison writes 15 s, 12 kHz, 16-bit files with
   `MSK144TestSignal.audio` carrying `offAirCodeword` plus
   `MSK144TestSignal.Generator` noise, and passes each to `jt9 -k`.
