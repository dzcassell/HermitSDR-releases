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

Limits, stated plainly: the field order after the sync word and the bit order are assumed, and the test encoder uses the same assumption, so the tests cannot catch a layout error. There is no carrier frequency correction, so beyond roughly ±600 Hz of Doppler the ±90° decision fails. It has never decoded a beacon off the air. It is off by default, in the live window and in Decode a Recording.

## Verification

- **Synthetic tests (`LRPTDecoderTests`):** OQPSK end to end through the engine (span offset, Doppler ramp, noise), QPSK end to end, Reed-Solomon in both bases, Viterbi and the ambiguity search, the JPEG MCU round trip, garbage bytes into the MCU decoder and the deframer, picture retention across an engine rebuild, blank rows for a lost strip, the span gate, the ORBCOMM framing and checksum rejection, and offline `.hiq` decoding. The encoders and decoders are by the same author.
- **One recorded pass decoded offline:** a Meteor-M N2-4 pass recorded on 1 December 2026 decoded offline in a Release build to about 680 frames and about 790 lines of one infrared channel. That is roughly an eighth of the frames a full-rate 72 kbit/s stream should give over the same time; the reason is not yet known.
- **Not yet done:** the live decoder has not produced a picture on a radio, the yield shortfall above is unexplained, there is no off-air recording in the tests, and the ORBCOMM monitor has never decoded a beacon off the air.
