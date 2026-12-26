# DAB / DAB+ Radio

HermitSDR can read a **DAB** or **DAB+** digital radio ensemble on VHF Band III (`Decode ▸ VHF, Space & Utility ▸ DAB / DAB+ Radio`). It tunes one block, follows the signal and shows what the ensemble carries: its name, identifier and country, every service with its name, and the sub-channel, bit rate and error protection each one uses. For a service you choose, it also decodes the service's sub-channel and checks that the audio data arrives intact.

> **Receive only.** HermitSDR never transmits on a broadcast band.

> **This version does not play audio.** It decodes a chosen service all the way to its coded audio and checks it, but stops there. DAB+ uses a form of AAC with 960-sample frames; the audio decoder that comes with macOS reads only 1,024-sample AAC and refuses the DAB+ form (see [Why There Is No Sound](#why-there-is-no-sound)). HermitSDR includes no third-party audio decoder. Classic DAB (MPEG Layer II) playback is not built yet.

> **Not tested off the air.** DAB is not broadcast in North America, where HermitSDR is written, so this decoder has been checked only against signals generated from the same standard. It is offered for operators in regions with DAB (most of Europe, Australia, parts of Asia and Africa). If you try it on a real ensemble, a report of what it shows is welcome.

---

## What It Needs

- **A receiver that supplies at least `2.048 MS/s` of raw IQ** and tunes 174–240 MHz, directly or through a transverter profile:
  - **RTL-SDR / `rtl_tcp`**, **Airspy R2 / Mini** and **SDRplay** receivers qualify.
  - On an SDRplay with two tuners, the SUB receiver and diversity must be off.
  - **Airspy HF+ / Discovery** and the HF radios have no wideband raw IQ; the window says so and its controls stay disabled.
- **A DAB signal.** One ensemble is about 1.5 MHz wide. Reading the service list needs roughly 5 dB of signal-to-noise ratio or better in generated tests.
- **Processor time:** on an Apple silicon Mac, about 0.4 ms for each 96 ms transmission frame when only the ensemble is read, and 0.9 to 3.3 ms with a service of 64 to 192 kbit/s chosen (measured on generated signals at input rates from 2.048 to 10 MS/s; the higher figures are with an input that has to be resampled).

Turning **Decode DAB** on or off may restart the receiver stream at a new raw rate, so audio and the display pause briefly. ADS-B, UAT and ATSC share the same raw IQ copy.

---

## Using the Window

1. Open `Decode ▸ VHF, Space & Utility ▸ DAB / DAB+ Radio`.
2. Choose a **block** in the picker (5A to 13F).
3. Press **Tune**. The receiver is centred on that block; the receive mode and Listen are left as they are. Tune does not turn the decoder on.
4. Turn on **Decode DAB**. The dot beside the title is yellow while searching, orange when a signal is found but many blocks fail their checksum, and green when it is being read cleanly.

5. To check a service, choose it under **Audio data check**. Choosing **None** goes back to reading the ensemble only.

The decoder reads the ensemble at the **centre of the sampled span**. If the span is centred somewhere else, the window says so and offers a Tune button. The **Frequencies** menu lists the same 38 blocks and moves the dial; use Tune to centre the span.

Decoding carries on when the window is closed. It stops when Decode DAB is turned off, when the radio disconnects, or when the receiver can no longer supply the bandwidth. A retune clears what was read.

### What the window shows

- **Ensemble:** the label, the 16-bit identifier, the country (from the extended country code and the country code in the identifier), the block and the ensemble's local time offset.
- **Services:** each service's label and identifier, whether it is DAB+ (HE-AAC), classic DAB (MPEG Layer II) or data, the sub-channel it uses, the bit rate and the protection level.
- **Sub-channels:** each sub-channel's start and size in capacity units, bit rate, protection level and the services that use it.
- **Status line:**
  - **Blocks passing CRC:** the share of Fast Information Blocks whose checksum passed in about the last ten seconds.
  - **Offset:** how far the ensemble's centre is from the centre of the sampled span, as measured from the signal. It includes the receiver's own frequency error.
  - **SNR about:** an estimate that compares carrier power in the phase reference symbol with the noise in the same carriers during the null symbol. Interference that is present only while the signal is on is not counted.
  - The raw IQ rate, the count of raw IQ blocks dropped because decoding fell behind, and the processor time per frame.

A service or sub-channel that stops being announced is removed after about twelve seconds.

### Audio data check

Choosing a service decodes its sub-channel from the Main Service Channel. Nothing is played; the window shows whether the audio data is arriving intact:

- **For a DAB+ service:**
  - **Audio:** what the service says about itself: AAC-LC, HE-AAC or HE-AAC v2, 32 or 48 kHz, mono or stereo.
  - **Access units passing CRC:** the share of audio access units (each 20 to 60 ms of coded audio) whose 16-bit checksum passed in about the last ten seconds, after error correction.
  - **Good access units per second:** a clean signal gives 16.7, 25, 33.3 or 50, depending on the sampling rate.
  - **Audio data:** the bit rate of the data inside access units that passed.
  - **Bytes corrected** and **Rows not repaired:** what the Reed–Solomon code had to do. A few corrected bytes are normal on a weak signal; rows not repaired mean lost access units.
- **For a classic DAB service:** the share of 24 ms frames that begin with an MPEG Layer II audio header. The audio frame's own checksums are not checked.
- The first data appears after sixteen frames (384 ms), because each sub-channel is spread over that time.
- A scrambled service, a data service, and a sub-channel whose size and protection do not fit the standard's tables are named and not decoded.

The choice is forgotten on a retune and is not kept between launches.

### Why There Is No Sound

DAB+ audio is HE-AAC v2 with a transform of 960 samples (ETSI TS 102 563 clause 5.1), so that a whole number of access units fills 120 ms. The usual AAC frame is 1,024 samples.

HermitSDR plays compressed audio only through the decoders that come with macOS. On macOS 27.2.1 (checked 2026-12-25) the system AAC decoder does not accept the 960-sample form:

- It lists only 1,024-sample input formats.
- Asked for a decoder of 960 samples per packet (1,920 with spectral band replication) it answers "unsupported format".
- Given the stream's configuration with the 960-sample flag set, it answers "bad data", for AAC-LC, HE-AAC and HE-AAC v2 alike. The same configuration without the flag is accepted.
- The system does understand the flag: asked only to describe the format, it reports 960 samples per packet.

So the decoder delivers checked access units and stops. The app repeats the check on the Mac it runs on, and a test reports if a later macOS starts accepting the format; at that point playback is a small step, because the access units, their sampling rate and channel layout are already in hand.

---

## Band III Blocks

| Block | MHz | Block | MHz | Block | MHz | Block | MHz |
|---|---|---|---|---|---|---|---|
| 5A | 174.928 | 7C | 192.352 | 10A | 209.936 | 12C | 227.360 |
| 5B | 176.640 | 7D | 194.064 | 10B | 211.648 | 12D | 229.072 |
| 5C | 178.352 | 8A | 195.936 | 10C | 213.360 | 13A | 230.784 |
| 5D | 180.064 | 8B | 197.648 | 10D | 215.072 | 13B | 232.496 |
| 6A | 181.936 | 8C | 199.360 | 11A | 216.928 | 13C | 234.208 |
| 6B | 183.648 | 8D | 201.072 | 11B | 218.640 | 13D | 235.776 |
| 6C | 185.360 | 9A | 202.928 | 11C | 220.352 | 13E | 237.488 |
| 6D | 187.072 | 9B | 204.640 | 11D | 222.064 | 13F | 239.200 |
| 7A | 188.928 | 9C | 206.352 | 12A | 223.936 | | |
| 7B | 190.640 | 9D | 208.064 | 12B | 225.648 | | |

---

## How It Works

All of this is transmission mode I, the only mode in the current standard.

1. **Resampling.** The raw IQ is resampled to DAB's own 2.048 MS/s.
2. **Frame timing.** Each 96 ms frame starts with a null symbol (about 1.3 ms of silence). The decoder looks for that dip in power, then confirms it with the phase reference symbol that follows: the known symbol is divided out and the channel's impulse response gives the timing to a sample. Noise, an FM station or a steady carrier do not pass this check.
3. **Frequency.** The guard interval of each symbol repeats 1 ms later; the phase between the two gives the offset within ±500 Hz. The whole-carrier part (searched to ±40 kHz) comes from matching the phase reference symbol.
4. **Demodulation.** A 2,048-point transform of each symbol gives 1,536 carriers. Each carrier is compared with the same carrier in the symbol before (differential QPSK), then the carriers are put back in order (frequency de-interleaving).
5. **Fast Information Channel.** The three symbols after the phase reference symbol carry four codewords. Each is de-punctured, decoded with a Viterbi decoder for the constraint-length-7 rate-1/4 code, descrambled (energy dispersal) and split into three 256-bit Fast Information Blocks, each with a 16-bit checksum. Only blocks that pass are read.
6. **Fast Information Groups.** FIG 0/0 (ensemble identifier), 0/1 (sub-channels), 0/2 (services), 0/9 (country and local time offset), 1/0 (ensemble label), 1/1 and 1/5 (service labels).

For a chosen service:

7. **Main Service Channel.** The 72 symbols after the Fast Information Channel carry four Common Interleaved Frames of 55,296 bits, one per 24 ms. A sub-channel is a run of 64-bit capacity units at the same place in each; only the symbols that hold the chosen sub-channel are transformed.
8. **Time de-interleaving.** Each bit was delayed by 0 to 15 frames according to its position (a fixed table of sixteen delays), so a codeword is put back together from sixteen frames. A transmission frame that is lost counts as unknown bits, so what follows still lines up.
9. **Error correction.** The codeword is de-punctured according to the sub-channel's protection profile (equal error protection sets A and B, levels 1 to 4, or one of the 64 unequal protection profiles of classic DAB), decoded with the same Viterbi decoder and descrambled. The result is one logical frame of data per 24 ms.
10. **DAB+ super frames.** Five logical frames make one audio super frame of 120 ms. Its start is found by the 16-bit Fire code over the header. Reed–Solomon (120, 110) rows, spread across the super frame so that a burst of errors is shared between them, each put right up to five wrong bytes. The header gives the sampling rate, whether spectral band replication and parametric stereo are used, and where each access unit starts; every access unit carries its own 16-bit checksum.

The live path never holds up reception: raw IQ is queued for the decoder up to half a second, and a block that does not fit is dropped and counted.

---

## Not Included Yet

- **Sound.** DAB+ access units are checked but cannot be played with the macOS audio decoder (see above). Classic DAB audio frames are found but not checked further or played.
- Programme-associated data inside the audio (dynamic label text, slideshow pictures).
- Announcements, service linking, date and time (FIG 0/10), service component labels (FIG 1/4), extended labels (FIG type 2) and the sub-channel of a packet-mode data component (FIG 0/3).
- A multiplex reconfiguration is followed only by what is announced as current; the "next" configuration is not shown.
- Decode a Recording does not offer DAB yet.
- An ensemble away from the centre of the sampled span.
- L-band DAB, DMB video and transmit are out of scope.

---

## Sources

Written from the published standards, which ETSI makes available free of charge. No DAB receiver source code was read.

- **ETSI EN 300 401 V2.1.1 (2017-01)**, *Radio Broadcasting Systems; Digital Audio Broadcasting (DAB) to mobile, portable and fixed receivers*: transmission mode I parameters (table 22), null and phase reference symbols (clause 14.3, tables 23 and 24), QPSK mapping, frequency interleaving and differential modulation (clauses 14.5 to 14.7), convolutional code and puncturing (clause 11, table 13), energy dispersal (clause 10), Fast Information Blocks and Groups (clauses 5.2, 6.2 to 6.4, 8.1; table 8), checksum (annex E). For the Main Service Channel: capacity units and logical frames (clause 5.3), the Common Interleaved Frame (clause 13), its place on the OFDM symbols (clause 14.4.2.1), time interleaving (clause 12, table 21), unequal and equal error protection profiles (clause 11.3, tables 14, 15 and 17 to 20), energy dispersal of a logical frame (clause 10.3).
- **ETSI TS 102 563 V2.1.1 (2017-01)**, *Digital Audio Broadcasting (DAB); DAB+ audio coding (MPEG HE-AACv2)*: audio coding and the 960-sample transform (clause 5.1), the audio super frame, its Fire code, audio parameters, access unit start positions and checksums (clause 5.2, tables 1 to 8), Reed–Solomon coding and the virtual interleaver (clause 6).
- **ETSI TS 103 466 V1.2.1 (2019-09)**, *Digital Audio Broadcasting (DAB); DAB audio coding (MPEG Layer II)*: how a classic DAB audio frame sits in logical frames (clause 5.1) and its header (clause 5.3.1.3, table 9). Only the header check uses it.
- **ETSI TS 101 756 V2.4.1 (2020-08)**, *Digital Audio Broadcasting (DAB); Registered Tables*: character sets (table 1, annex C), service component types (table 2a), country codes (tables 3, 4, 6 and 7).
- **ETSI TS 103 461 V1.2.1 (2020-08)**, *Digital Audio Broadcasting (DAB); Domestic and in-vehicle digital radio receivers; Minimum requirements and Test specifications*: Band III centre frequencies (annex E, table E.1).

## How It Was Tested

- A test-only DAB transmitter (an OFDM modulator with Fast Information Channel encoding, built from the same standard) generates ensembles; the decoder reads them back at several signal-to-noise ratios, frequency offsets to ±38 kHz, arbitrary start times, a 60 ppm sample-clock error and input rates of 2.048, 2.4, 2.5, 3.2 and 6 MS/s.
- Tables are checked against values worked from the standard: the scrambling sequence (table 12), the frequency interleaver (table 25), the puncturing vectors, the phase reference symbol and the generator polynomials.
- Noise, a wideband FM signal and a steady carrier beside a keyed noise-like signal produce no lock.
- For the Main Service Channel the transmitter carries sub-channels with equal protection (sets A and B) and unequal protection, time-interleaved as the standard's table says, and DAB+ super frames built from TS 102 563. A DAB+ service at 64 kbit/s with protection 3-A came back with every access unit intact from 20 dB down to 7 dB of signal-to-noise ratio, and with 87 % intact at 5 dB (white noise only; no fading or echoes).
- The access units in these tests are filler bytes with correct checksums, not real audio: the macOS AAC encoder makes only 1,024-sample frames, so real DAB+ audio could not be made here either.
- Reed–Solomon correction is checked for one to five wrong bytes in every row and for a burst across rows; the Fire code, the super frame header layouts for all four sampling arrangements, the time interleaver against the standard's table and figure, and all 64 unequal protection profiles against the standard's sub-channel sizes.
- **No off-air recording was decoded.** None was available, and a decoder and a transmitter written from one reading of a standard can share a misreading. Treat off-air reception as unproven until someone in a DAB country reports it.
