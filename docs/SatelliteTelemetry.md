# Satellite Frames: telemetry framings and the frame log

Status (#738, first milestone): HermitSDR has a receive-only window,
`Decode ▸ VHF, Space & Utility ▸ Satellite Frames`, that listens at the
dial for one telemetry framing and logs every frame that passes its check.
It has been **tested on generated signals only**. It has not decoded a
satellite, live or from a recording, and the window says so.

It shows bytes: hex, text and, for AX.25, the callsigns. It does not work
out any satellite's telemetry values (voltages, temperatures); that is
per-satellite work for a later milestone. Nothing is sent off the Mac:
there is no forwarding to SatNOGS DB or any other network in this build.

## Using it

- Pick the **Framing**, then switch **Listen** on. Listen starts off at
  every launch; the framing and the CCSDS figures are remembered.
- The decoder takes the main receiver's sampled span, so the mode, filter
  and squelch do not matter. It decodes the channel **at the dial**. The
  dial must be far enough inside the span: 7.5 kHz for 1200 Bd in a span
  of 20 kHz or more, 10 kHz for 9600 Bd in a span of 48 kHz or more.
  Otherwise nothing is decoded and the window says why.
- The window never moves the dial. A satellite's signal moves by several
  kilohertz during a pass, so either start **Track** on the pass in the
  Satellite Pass Planner (it retunes the dial for the predicted Doppler
  shift once a second, the existing receive-only path) or keep the dial on
  the signal by hand. A queued pass capture tracks the same way.
- A recording played back in HermitSDR feeds the window like a radio does.
  There is no entry in `Decode a Recording` for it yet.
- Frames accepted by the **AO-73 Telemetry** window join the same log
  whether or not Listen is on here.

### The log

Each line has:

| Column | What it is |
|---|---|
| UTC | When the frame was decoded (the Mac's clock, not a time carried in the frame) |
| Satellite | The satellite of the pass the planner is tracking, or of the queued capture that is recording, when the frame arrived. A dash when no pass was in progress: the frame itself does not say who sent it |
| Framing | How it arrived (see below) |
| Bytes | Length of the frame |
| Check | "CRC good" for a plain AX.25 frame; for an error-corrected frame, how many bytes were repaired before the code's own check passed |
| From | AX.25 source callsign |
| Hex | The frame's bytes |

Selecting a line shows the destination and path, the tracker's Doppler
shift and the dial at that moment, and the bytes as a hex and text dump.

- **Filter** shows only frames containing every word typed, in the
  satellite, framing, callsigns, hex or text.
- **Copy** copies the selected lines (or all shown) as time, satellite,
  framing and hex.
- **Export CSV** and **Export KISS** save the frames shown to the exports
  folder (`Settings ▸ File Save Locations`) as
  `hermitsdr-satellite-frames_<UTC time>.csv` / `.kss`. The CSV columns
  are `time_utc, satellite, norad_id, framing, length_bytes, check,
  corrected_bytes, doppler_hz, dial_hz, source, destination, detail, hex`.
  The KISS file is one KISS data frame (port 0) per logged frame with no
  times: for AX.25 that is the frame without flags or frame check, as any
  KISS program reads it; a CCSDS or FUNcube frame is its bytes in the same
  wrapper.
- The log holds the newest 5,000 frames in memory and is not saved unless
  exported. **Clear** empties it.

## Framings

| Choice | On the air | Check |
|---|---|---|
| AX.25, 1200 Bd AFSK | Bell 202 tones (1200 / 2200 Hz) on an FM carrier. Also FX.25 and IL2P packets at this speed | AX.25 frame check; FX.25 / IL2P Reed–Solomon |
| AX.25, 9600 Bd G3RUH | Two-level FSK with the G3RUH scrambler. Also FX.25 and IL2P at this speed | the same |
| CCSDS Reed–Solomon, 9600 Bd FSK | Two-level FSK, sync marker `1ACFFC1D`, then a Reed–Solomon (255,223) codeblock | Reed–Solomon: up to 16 wrong bytes repaired in each codeword |
| CCSDS Reed–Solomon + convolutional, 9600 Bd FSK | The same stream inside the rate-1/2, constraint-length-7 convolutional code (9600 channel symbols a second, 4800 bit/s of data) | Viterbi decoding, then Reed–Solomon |

The AX.25 choices use the app's existing packet modems unchanged; what is
new is taking the channel from the span at the dial and logging the
frames. The CCSDS choices use the coding layer written for Meteor LRPT
(Viterbi decoder, randomizer, Reed–Solomon), with interleaving depths and
shortened blocks added, behind the 9600 Bd FSK modem.

For CCSDS the codeblock size is fixed by each mission and must be set:

- **Interleaving depth** (1, 2, 3, 4, 5 or 8): how many Reed–Solomon
  codewords share the codeblock.
- **Frame length**: the bytes of transfer frame in the codeblock, without
  the 32 check bytes of each codeword. 223 for each codeword unless the
  block is shortened.

- **Randomized** (on by default, as the standard asks): the codeblock is
  covered by the 255-bit CCSDS pseudo-random sequence. This cannot be
  found from the signal. The sequence is itself a Reed–Solomon codeword,
  so a block passes the check with or without it; with the wrong choice
  frames are logged with scrambled bytes. If the bytes look like noise
  where the satellite's documents promise a fixed header, try the other
  setting.

Found automatically for each codeblock: whether its symbols are in the
dual basis the standard requires or the conventional one many small
satellites send, and the polarity of the FSK. The line's detail says
which.

A marker is accepted with up to two wrong bits. "Sync markers" in the
window counts markers found, including the occasional one that noise
produces; "Not corrected" counts codeblocks behind a marker that had more
errors than the code repairs.

### Not decoded

- **GOMspace AX100 framings** (ASM + Golay length field, and the
  Reed–Solomon mode). The issue lists them. The manufacturer's manual and
  datasheet that describe them could not be opened (the public links
  returned "not found" on 2026-12-25), and the only other descriptions
  found are inside GPL decoders, which are not read for HermitSDR. Left
  out until a readable public description is in hand.
- Speeds other than 1200 Bd AFSK and 9600 Bd FSK (2400, 4800, 19200 Bd
  and so on), and AX.25 over BPSK.
- CCSDS frames on BPSK or QPSK carriers, the (255,239) code, turbo and
  LDPC codes, and the 131071-bit randomizer.
- The FUNcube format on satellites other than those the AO-73 Telemetry
  window already reads.
- An AX.25 frame that fails its frame check is not logged at all.

## How it was tested

Automated tests only (`SatelliteTelemetryTests`), on signals the tests
generate with their own encoders and modulators, written separately from
the receivers from the same documents:

- Published values from CCSDS 131.0-B-5: the first 40 randomizer bits,
  the sync marker, both dual-basis matrices, Annex F examples 1 and 2 and
  thirteen rows of table F-1, every Annex G generator coefficient for both
  codes, and the convolutional connection vectors as an impulse response.
- Reed–Solomon: 1, 7 and 16 wrong bytes corrected and 17 refused, in both
  bases; an 80-byte burst across an interleaved, shortened block; depth 8;
  the randomizer sequence shown to be a codeword.
- Each framing from IQ at a 96 kHz span, noise-free and in white noise.
  Figures are Eb/N0 for the channel bit (for the convolutional choice, the
  channel symbol), three noise seeds each, every frame identical to what
  was sent:

  | Framing | Decoded at |
  |---|---|
  | AX.25 9600 Bd G3RUH | clean, 20 dB and 17 dB |
  | AX.25 1200 Bd AFSK on FM | clean, 30 dB and 26 dB |
  | CCSDS Reed–Solomon | clean, 16 dB and 13 dB |
  | CCSDS Reed–Solomon + convolutional | clean, 13 dB and 11 dB |

  These are the levels the tests pin, not measured limits, and a
  generated signal has no fading, drift or adjacent signals.
- A signal in one framing gives no frame when another is chosen.
- The log, the filter, both export files and the Listen switch.

Not checked: any real satellite signal or recording; the SatNOGS
observation comparison the issue asks for; the window on screen; Doppler
tracking together with this window on a real pass.

## Sources

- CCSDS 131.0-B-5, *TM Synchronization and Channel Coding*, Recommended
  Standard (Blue Book), September 2023, ccsds.org: sections 3.3
  (convolutional code), 4 (Reed–Solomon), 9 (sync marker), 10
  (pseudo-randomizer), Annexes F and G.
- AX.25, FX.25, IL2P, G3RUH and KISS: as cited in the existing packet
  sources (`PacketDecoder.swift`, `FX25.swift`, `IL2P.swift`,
  `G3RUHModem.swift`, `KISSProtocol.swift`).
- No source code of gr-satellites, the SatNOGS decoders, Dire Wolf or any
  other decoder was read for this feature.
