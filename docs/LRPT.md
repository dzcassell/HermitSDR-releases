# Meteor-M LRPT (137 MHz) & experimental ORBCOMM beacon monitor

`Images & Fax ▸ Meteor-M LRPT (137 MHz)` decodes the digital picture broadcast (LRPT, Low Rate Picture Transmission) of the Meteor-M N2-3 and N2-4 weather satellites. Receive only: it never keys or arms the transmitter and never writes the TX frequency or split state.

## Sources

- **Coding and framing:** CCSDS 131.0-B (TM synchronization and channel coding: K=7 rate-1/2 convolutional code, attached sync marker, pseudo-randomizer, RS(255,223) with interleave 4 and the Annex F dual basis), CCSDS 732.0-B (AOS space data link) and CCSDS 133.0-B (space packets).
- **Image coefficients:** ISO/IEC 10918-1 Annex K (Table K.1 luminance quantization, K.3 DC and K.5 AC Huffman tables), with the IJG quality scaling (integer arithmetic, as in libjpeg).
- **Meteor-specific details** — the 137.9 / 137.1 MHz channels, 72 ksym/s OQPSK (QPSK on the earlier N2), APIDs 64–69 for the six imager channels and APID 70 for telemetry, the MSU-MR packet layout (day and millisecond time stamp, MCU number at byte 8, quality byte at 13, 14 MCUs per packet, 196 MCUs and 1,568 pixels per line): taken from community documentation of the Meteor-M downlink. No published Roscosmos specification is cited for them.
- **ORBCOMM constants** (channel list, sync word, field order, Fletcher-16 check): taken from community descriptions; not confirmed by an off-air decode (see below).

## Signal path

- **Channel conditioner (`LRPTChannelConditioner`):** shifts the target carrier (137.900 MHz, or 137.100 MHz when the dial is within 60 kHz of it; transverter-aware) to baseband, decimates with an anti-alias FIR whose length grows with the decimation ratio (Accelerate decimating FIR), and resamples to 288 kHz (4 samples per symbol). It runs only when the target lies inside the sampled span; otherwise the window says so and no work is done.
- **Demodulator (`LRPTOQPSKDemodulator`):** coarse FFT frequency acquisition, 33-tap root-raised-cosine filter (α = 0.6), Costas carrier tracking, OQPSK half-symbol stagger, Gardner timing, EVM-based SNR.
- **CCSDS chain (`LRPTCCSDS`):** Viterbi decoding, sync-marker search over the phase, swap and differential (NRZ-M) ambiguities, derandomizer, interleaved Reed-Solomon (conventional basis first, dual basis as fallback), 892-byte VCDUs with a frame-counter continuity check and the M_PDU first-header pointer, then space packets.
- **Picture (`LRPTImageDecoder`):** 14 × (8×8) MCUs per packet on APIDs 64–69, up to 4,096 lines (about 10.5 minutes). A strip lost in a fade leaves blank rows, so the picture does not close up across the gap. Single channels or a colour composite (falling back to thermal IR when the visible channels are dark), optional IR inversion. Rendering happens on the decoder's worker queue; the picture survives a retune, rate or mode change and a reconnect, and is only cleared by **Clear**.
- **Time:** the time of day from APID 70 is shown as *on-board time*. Whether the satellite keeps UTC or Moscow time is not verified, so no "Z" is shown.

## Controls

- **137.900 / 137.100 / 137.550** buttons move the dial (through any receive transverter). They do not change the receive mode or the sample rate; the window tells you when the rate or span does not allow decoding.
- **Decode** is remembered. The decoder attaches and detaches by itself as you change radio, sample rate or frequency.
- **Save PNG** writes the shown channel to Received Images. **Decode a Recording** offers Meteor-M LRPT for IQ recordings, in OQPSK or QPSK.

## ORBCOMM beacon monitor (experimental, off by default)

An optional monitor looks for unencrypted 4800 bps SDPSK link-layer sync headers (`0x65A8F9`, Fletcher-16 checked) on the 137.2–137.8 MHz ORBCOMM channels inside the span. Only a 12-byte block that starts with the sync word and passes the check is kept, four fields from it, in memory only; subscriber traffic is never decoded or stored.

### Doppler

An ORBCOMM downlink near 137 MHz moves about ±3 kHz over a pass, at up to about 30 Hz per second at closest approach. The monitor's detector compares each symbol with the one before and has no carrier loop: a frequency error of *f* Hz turns every decision by 360° × *f* / 4800. Measured with generated signals, it decodes to ±350 Hz of error and nothing at ±400 Hz. (There is a second window of the same width around ±2.4 kHz, half the symbol rate, where the bits arrive inverted and are still accepted.) Uncorrected, a satellite therefore decodes only for the short time around closest approach and briefly near ±2.4 kHz.

**Correction from a tracked pass.** When you press **Track** on a pass in the Satellite Pass Planner and that pass's downlink is one of the ORBCOMM channels (within 6 kHz of it), the monitor takes the predicted Doppler shift and its rate for that satellite, computed from the imported elements and the plan's observer position, and mixes that one channel at the shifted frequency. The prediction is refreshed every second and extrapolated in between; the other channels stay at their nominal frequencies. The correction is a number inside the decoder: it sends nothing to the radio. (Track itself moves VFO A, as it always has; the monitor does not depend on where the dial is.) The status line shows `Doppler +1234 Hz on 137.4400 MHz` while a channel is being corrected. The planner's nudge is included, so it can be used to trim out a receiver frequency error.

What the detector still has to absorb is the prediction error plus the receiver's reference error. Elements that run one second late leave up to about 30 Hz at closest approach (one second of the Doppler rate) and less elsewhere; the rest is the reference: 137 Hz per part per million at 137 MHz. A receiver more than about 2 ppm off needs the nudge.

**Without a tracked pass** — no elements, no plan, Track not pressed, or the tracked downlink is not an ORBCOMM channel — every channel is mixed at its nominal frequency exactly as before. The correction lapses by itself five seconds after tracking stops. There is no blind carrier search: the detector has no loop to widen. The app does not know which satellite uses which channel; you say so by choosing the downlink for the pass you track, and only one pass is tracked at a time.

### Limits, stated plainly

The field order after the sync word and the bit order are assumed, and the test encoder uses the same assumption, so the tests cannot catch a layout error. No public specification of the layout was found. It has never decoded a beacon off the air, and the Doppler correction has not been tried on a real pass. A row counts each packet once and shows the frame type, channel number and minor-frame number of the newest one (until 2026-12-22 the count ran three to four times high, once for each sample phase that decoded the packet, and the row kept the first packet's numbers). It is off by default, in the live window and in Decode a Recording (where there is no Doppler correction).

## Verification

- **Synthetic tests (`LRPTDecoderTests`):** OQPSK end to end through the engine (span offset, Doppler ramp, noise), QPSK end to end, Reed-Solomon in both bases, Viterbi and the ambiguity search, the JPEG MCU round trip, garbage bytes into the MCU decoder and the deframer, picture retention across an engine rebuild, blank rows for a lost strip, the span gate, the ORBCOMM framing and checksum rejection, and offline `.hiq` decoding. `ORBCOMMDopplerTests`: a generated ORBCOMM-format signal following the propagated Doppler curve of a synthetic 47° orbit (a 79.8° pass, ±2,939 Hz, up to 29.4 Hz/s, plus a 120 Hz reference error), one burst of ten packets every 15 s: 490 of 490 packets with the correction, 200 of 490 without; also the detector's tolerance, the sign behind an inverting transverter, and the fall back when the prediction lapses. The encoders and decoders are by the same author.
- **One recorded pass decoded offline:** a Meteor-M N2-4 pass recorded on 1 December 2026 decoded offline in a Release build to about 680 frames and about 790 lines of one infrared channel. That is roughly an eighth of the frames a full-rate 72 kbit/s stream should give over the same time; the reason is not yet known.
- **Not yet done:** the live decoder has not produced a picture on a radio, the yield shortfall above is unexplained, there is no off-air recording in the tests, and the ORBCOMM monitor has never decoded a beacon off the air.
