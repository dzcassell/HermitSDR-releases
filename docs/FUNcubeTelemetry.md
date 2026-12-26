# AO-73 FUNcube-1 telemetry decoder

Status (#595): HermitSDR has a receive-only decoder for the FUNcube-1
telemetry beacon on 145.935 MHz, with a window under `Decode ▸ VHF, Space & Utility ▸ AO-73
Telemetry` and an entry in `Decode a Recording`. It has been **checked
against recordings of two passes** made by two SatNOGS ground stations:
of the 135 complete frames those stations' own decoders produced,
HermitSDR decoded 134 from the stations' audio, every one identical byte
for byte (see "Checked against the satellite"). It has **not yet decoded a
live pass** through a radio connected to HermitSDR, and the window says
so.

## Using it

- **Decode ▸ VHF, Space & Utility ▸ AO-73 Telemetry** opens the window. **Decode** starts off at
  every launch.
- The decoder takes the main receiver's sampled span, so the mode, filter
  and squelch do not matter. It runs only while 145.935 MHz is inside the
  span (the middle 90 % of it). With a transverter selected, the beacon is
  looked for where the transverter puts it. Otherwise nothing is decoded
  and the window says why: the beacon is outside the span, or the span is
  sampled below 9.6 kHz.
- **Tune to AO-73** puts the dial on 145.935 MHz and centres the span on
  it. It leaves the mode alone. It is refused while the dial is locked,
  and when the radio or the selected transverter does not reach 2 m.
- **Doppler correction.** During a pass the beacon moves up to about
  3.5 kHz either side of 145.935 MHz, and the decoder follows only 600 Hz.
  The stepper (100 Hz steps, ±4 kHz) tells the decoder where the beacon is
  now: above as the satellite approaches, below as it leaves. Doppler is
  **not tracked automatically**; the window is not yet connected to the
  satellite pass tracker.
- The window shows the lock (how cleanly two-phase the signal is), how far
  the carrier loop has moved, the beacon's offset in the span, the
  accepted and rejected frame counts, and how the keying was read. That is
  always "differential" once a frame has arrived: the beacon is keyed no
  other way and the decoder reads it no other way.
- Under that: the satellite id and frame type of the newest frame (WO1–12,
  HR1–3, FM1–9), its sequence number and the 58 real-time readings. A
  reading shows the calibrated value where the equations spreadsheet gives
  an equation, otherwise the count as sent, and a unit only where a
  project document prints one. The two bus voltages read about 3276 and
  4956 (thousandths of a volt, though no document at hand prints the
  unit, so none is shown). Channel names are shown as the downlink
  document prints them, in English.
- **Decode a Recording ▸ AO-73 Telemetry (145.935 MHz)** runs an IQ
  recording (`.hiq`) that holds 145.935 MHz and 3.6 kHz either side of
  it. It needs no Doppler setting: it runs thirteen demodulators 600 Hz
  apart and reports each frame once, with all its readings, then the
  accepted and rejected counts. The dial is not used.

## What it does

- Takes the sampled span (9.6 kHz or more) and the beacon's expected offset
  in it. A frequency loop pulls in a carrier up to 600 Hz off and follows
  it as it drifts; tested at 230 Hz and 310 Hz off with 12–15 Hz per second
  of drift.
- Recovers symbol timing, detects each symbol against the one before it
  (a 1 is no change of phase, a 0 is a reversal), finds the 65-bit sync
  vector spread over the 5200-symbol block, undoes the interleaver, runs
  the Viterbi decoder, removes the scrambler and corrects each of the two
  Reed–Solomon codewords (up to 16 wrong bytes each).
- The timing loop follows the symbol period as well as the symbol instant,
  up to 0.6 % either side of 1200 per second, and takes little from weak
  symbols. The satellite's clock runs about 0.2 % fast, and in the
  recordings the signal falls away for a tenth of a second once a second;
  a loop without those two properties slipped a symbol in the gaps and
  lost 37 of the 91 frames of the first recording.
- A symbol is weighed against the signal level outside a fade, so the
  symbols of a fade count for little in the error correction.
- The frequency loop measures the carrier from a half-symbol average
  rather than from the symbol filter. Between blocks the beacon reverses
  phase on every symbol, which is two tones 600 Hz either side of the
  carrier; the symbol filter favoured the nearer one and the loop followed
  the imbalance up to 500 Hz away. This showed in the generated test
  signal once it was keyed as the satellite keys it.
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
| Frequency, rate, modulation | 145.935 MHz, 1200 bps BPSK, 5200 symbols in 4.3 s then 0.7 s of carrier (on the air: 800 phase reversals, see below) | *FUNcube-1 Downlink Data*, issue 1.0 "Final as flown", section 1; *FUNcube Handbook* v1.3, "Telemetry" |
| Frame | 2-bit satellite id, 6-bit frame type, 440 bits real-time, 1600 bits payload | *Downlink Data* sections 1–3 |
| Real-time channels | names, order, widths | *Downlink Data* section 4, "Real Time Telemetry" table |
| Frame types | 24 frames: WO1–12, HR1, FM1–3, HR2, FM4–6, HR3, FM7–9; sent as 0–23 (off the air, see below) | *Downlink Data* section 5, "Transmission Schedule" |
| Reed–Solomon | two (160,128) codewords, even and odd bytes; CCSDS (255,223) shortened by 95; field x⁸+x⁷+x²+x+1; roots α^(11j), j = 112…143; conventional basis | Phil Karn KA9Q, *Proposed Coded AO-40 Telemetry Format* v1.2, "Reed-Solomon Encoding"; CCSDS 101.0-B-5 section 3 |
| Scrambler | x⁸+x⁷+x⁵+x³+1 from all ones, period 255 | Karn, "Scrambling"; CCSDS 101.0-B-5 section 6 (first 40 bits) |
| Convolutional code | k = 7, rate 1/2, 171 and 133 octal, second symbol inverted, six tail bits | Karn, "Byte Interleaving and Convolutional Coding"; CCSDS 101.0-B-5 section 2 |
| Interleaver | 80 rows × 65 columns, written by rows from row 1, read by columns | Karn, "Block Interleaving and Sync" |
| Sync vector | 65 bits, printed in full | Karn, "Block Interleaving and Sync" |
| Calibration | equations for panel, RF-board temperatures, bus voltages and currents, RF currents, PA power and current; reset cause and power-tracking names. The bus voltages are four and six per count, multiplied (off the air, see below) | *FUNcube-1 telemetry equations b1* spreadsheet |
| Units | mA for the 3.3 V bus current; mA and mW for PA current and power | the spreadsheet; *Handbook* PA board section |

The tests check the sync vector against its generator polynomial, the
scrambler against the 40 bits printed in the CCSDS standard, and the
Reed–Solomon generator against the 33 coefficients printed in Karn's
paper. No source code of another decoder was read.

## Checked against the satellite

Two recordings of the beacon, each with the frames another decoder
produced from the same pass, were run through HermitSDR's demodulator and
error correction on 2026-12-07 (#595). Both are observations on the
SatNOGS Network, whose API documentation says "API access is open to
anyone. All API data are freely distributed under the CC BY-SA license."
The audio is the station's own receiver output, Doppler-corrected by the
station, with the beacon a little under 12 kHz; the frames are what the
station's decoder (gr-satnogs, not written or read by this project) made
of the same pass.

| | Observation 15587824 | Observation 15603379 |
| --- | --- | --- |
| Station | 2202, EU1AEM, RTL-SDR | 2107, JH4XSY-pi, Airspy |
| Pass | 2026-12-06 13:28–13:36 UTC, 89° | 2026-12-07 06:51–06:57 UTC, 28° |
| Audio | 457.5 s | 375.5 s |
| Complete frames from the station | 91 | 44 (and one file of 239 bytes) |
| Accepted by HermitSDR | 91 | 52 |
| Identical byte for byte | 91 of 91 | 43 of 44 |
| Station's frames not decoded here | 0 | 1 (06:51:44, in a deep fade) |
| Decoded here, not written whole by the station | 0 | 9 |
| Rejected by HermitSDR (strong sync, beyond correction) | 0 | 15 |

The nine extra frames of the second pass are not in the station's list to
compare. Each passed both Reed–Solomon codewords and sits where the
satellite's own numbering puts it: three fill gaps in the station's list,
one is the frame the station cut short at 239 bytes (those 239 bytes are
its start), and five follow it, after the station stopped writing.

What the two passes settled:

- **Differential keying.** With all four readings searched (plain,
  inverted, differential, differential inverted), every one of the 143
  frames decoded as differential with a 1 sent as no change of phase, and
  none any other way. The demodulator now reads it only that way.
- **Bit order.** Most significant bit first in every channel. Read that
  way, over the 135 station frames the sequence number steps by exactly
  one each time the frame type returns to 0, the reboot count is 1475
  throughout, the battery reads 7775–7836, the four EPS temperatures
  19–22 and all seven "data valid" flags are set. Read the other way the
  sequence number jumps by millions.
- **Frame type counts from 0.** The field ran 0–23 and never 24. Plain
  text Fitter messages were in types 13–15, 17–19 and 21–22; 12, 16 and
  20 carried binary data with a ten-byte pattern; 0–11 carried 23-byte
  records; 23 was part text, part binary. So type 0 is WO1 and type 23
  is FM9; the decoder had them one place out and showed type 0 as
  unknown.
- **Bus voltages.** The 3.3 V and 5.0 V bus readings were 819–820 and 826
  counts. Multiplied by four and six they are 3276–3280 and 4956; the
  decoder had divided, showing 204.75 and 137.67.
- **Between blocks** the beacon sends 800 phase reversals (a run of
  zeros), not a bare tone: in the first recording all 600 symbols
  checked after a frame were reversals for 46 frames, and nearly all for
  the rest.
- **Symbol rate.** Both recordings hold about 1201.9 symbols per second
  of audio. The sequence number advanced 524 between 13:29:12 on 6
  December and 06:54:39 on 7 December, 119.7 s for each 24 frames rather
  than 120, so the satellite's own clock is fast by about 0.2 % and the
  stations' audio is not to blame.
- **Dropouts.** In both recordings the level sags through each second and
  drops to a third for about a tenth of a second. Symbol timing is
  continuous through the drops. Whether the satellite or the stations'
  software does this is not known; the stations' decoders were not
  troubled by it.

Also run on the real signal, on the middle two minutes of each recording:

- **Doppler.** The stations had removed it. Putting a pass's worth back
  (1.5 kHz either side, 50 Hz per second at closest approach) and giving
  the result to the `Decode a Recording` sweep returned the same frames,
  each once.
- **Damage.** With noise added at three times the recording's own level
  some blocks failed and were counted as rejected; at six and twelve
  times nothing was accepted. No frame was ever accepted that the station
  had not also decoded. Tuned 5 kHz off the beacon nothing was accepted.

Not compared: readings against the FUNcube data warehouse. Its old
addresses now serve another site whose robots file disallows its API and
which states no terms, so nothing was fetched from it. No unit was added
for that reason: no printed source for one was at hand.

To run the check again:

```sh
python3 tools/ao73-validation-fetch.py 15587824 15603379 --into /private/tmp/ao73-recordings
HERMITSDR_AO73_RECORDINGS=/private/tmp/ao73-recordings \
    python3 tools/swiftpm.py test --filter FUNcubeOffAirValidationTests
```

The first command asks the SatNOGS API for each observation and downloads
its audio and frames (about 140 small requests, a second apart) and needs
`ffmpeg`. The recordings are other people's and are not in this
repository; without the variable the test is skipped and says so. One
256-byte frame from observation 15587824 is in `FUNcubeDecoderTests`,
credited, as a fixed check of the field layout.

## What the documents do not say

These were not guessed. Each is left out. (How the beacon is keyed and
the bit order inside the channels were on this list until the recordings
settled them.)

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

- A live pass through a radio connected to HermitSDR. The recordings were
  station audio fed to the demodulator as a real signal; the path from
  the radio's samples through the live engine and the window has only run
  on generated signals. A comparison with the FUNcube Dashboard is also
  still owed.
- Automatic Doppler correction from the satellite pass tracker.
- The whole-orbit, high-resolution and Fitter message payloads.
- A log file of accepted frames.
