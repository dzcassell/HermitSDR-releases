# AO-73 FUNcube-1 telemetry decoder

Status: decoder core only (#595). HermitSDR contains a tested receive-only
decoder for the FUNcube-1 telemetry beacon on 145.935 MHz. It is **not yet
in the interface**: there is no window, no receive preset and no
`Decode a Recording` entry for it yet. It has **never decoded a signal from
the satellite** or a recording of it. Every test signal was built by an
encoder written alongside the decoder, by the same author, from the same
documents, so the tests show that the two agree with each other and with
the constants printed in those documents. They do not show agreement with
the spacecraft or with the FUNcube Dashboard.

## What it does

- Takes the sampled span (9.6 kHz or more) and the beacon's expected offset
  in it. A frequency loop pulls in a carrier up to 600 Hz off and follows
  it as it drifts; tested at 230 Hz and 310 Hz off with 12–15 Hz per second
  of drift.
- Recovers symbol timing and carrier, finds the 65-bit sync vector spread
  over the 5200-symbol block, undoes the interleaver, runs the Viterbi
  decoder, removes the scrambler and corrects each of the two Reed–Solomon
  codewords (up to 16 wrong bytes each).
- A block that cannot be corrected is thrown away. It is counted as
  rejected when its sync vector was strong, so the count means "a frame
  was there and was too damaged", not "noise".
- Splits each accepted 256-byte frame into satellite id, frame type
  (WO1–WO12, HR1–HR3, FM1–FM9), the 58 real-time channels and the
  200-byte payload. The payload (whole-orbit data, high-resolution data,
  Fitter messages) is kept but not interpreted.
- Runs off the radio thread. The radio thread hands over a copy of each
  block; when the worker is more than three quarters of a second behind,
  blocks are dropped and counted.

## Where each part comes from

| Part | Value | Document |
| --- | --- | --- |
| Frequency, rate, modulation | 145.935 MHz, 1200 bps BPSK, 5200 symbols in 4.3 s then 0.7 s of unmodulated carrier | *FUNcube-1 Downlink Data*, issue 1.0 "Final as flown", section 1; *FUNcube Handbook* v1.3, "Telemetry" |
| Frame | 2-bit satellite id, 6-bit frame type, 440 bits real-time, 1600 bits payload | *Downlink Data* sections 1–3 |
| Real-time channels | names, order, widths | *Downlink Data* section 4, "Real Time Telemetry" table |
| Frame types | values 1–24 | *Downlink Data* section 5, "Transmission Schedule" |
| Reed–Solomon | two (160,128) codewords, even and odd bytes; CCSDS (255,223) shortened by 95; field x⁸+x⁷+x²+x+1; roots α^(11j), j = 112…143; conventional basis | Phil Karn KA9Q, *Proposed Coded AO-40 Telemetry Format* v1.2, "Reed-Solomon Encoding"; CCSDS 101.0-B-5 section 3 |
| Scrambler | x⁸+x⁷+x⁵+x³+1 from all ones, period 255 | Karn, "Scrambling"; CCSDS 101.0-B-5 section 6 (first 40 bits) |
| Convolutional code | k = 7, rate 1/2, 171 and 133 octal, second symbol inverted, six tail bits | Karn, "Byte Interleaving and Convolutional Coding"; CCSDS 101.0-B-5 section 2 |
| Interleaver | 80 rows × 65 columns, written by rows from row 1, read by columns | Karn, "Block Interleaving and Sync" |
| Sync vector | 65 bits, printed in full | Karn, "Block Interleaving and Sync" |
| Calibration | equations for panel, RF-board temperatures, bus voltages and currents, RF currents, PA power and current; reset cause and power-tracking names | *FUNcube-1 telemetry equations b1* spreadsheet |
| Units | mA for the 3.3 V bus current; mA and mW for PA current and power | the spreadsheet; *Handbook* PA board section |

The tests check the sync vector against its generator polynomial, the
scrambler against the 40 bits printed in the CCSDS standard, and the
Reed–Solomon generator against the 33 coefficients printed in Karn's
paper. No source code of another decoder was read.

## What the documents do not say

These were not guessed. Each is either handled without knowing the answer
or left out.

- **Differential or plain BPSK, and which phase is a 1.** Not stated. The
  decoder looks for the sync vector both ways and with either sign, and
  records which one carried each accepted frame. The first real recording
  will settle it.
- **Bit order inside the real-time channels.** The document says "most
  significant bit first" for the frame type only. The other channels are
  read the same way. This is an inference; a real frame with a plausible
  battery voltage and sequence number is needed to confirm it.
- **Units of most channels.** The spreadsheet says "real values are
  transmitted" for the power-system channels and gives equations without
  units for others. Those readings carry a number and no unit.
- **Signed or unsigned** for the 8-bit temperatures: shown as sent.
- **PA board temperature and antenna temperatures.** The spreadsheet's
  tables for these are extracts of another program's source, and the
  antenna table refers to a manual not among the project documents. Both
  stay raw counts. The sun sensors (a count-to-log-lux list) also stay raw.
- **Whole-orbit, high-resolution and Fitter payload packing** beyond the
  channel lists: not decoded.

## Still to do

- Window under Decode (lock, accepted / rejected, latest readings), a
  receive preset, live hook to the span with Doppler tracking, and
  `Decode a Recording`.
- A check against an independent AO-73 recording and the FUNcube Dashboard,
  then a live pass.
