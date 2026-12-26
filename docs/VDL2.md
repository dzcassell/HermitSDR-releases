# VDL Mode 2

*Decode path for #563. Receive only.*

VHF Digital Link Mode 2 is the D8PSK air interface in ICAO Annex 10
Volume III §6.4.3 (and ETSI EN 301 841-1): 10 500 symbols/s, raised-cosine
α = 0.6, a published unique word, a (25,20) header code, RS(255,249) over
GF(256) with p(x)=x⁸+x⁷+x²+x+1, an octet interleaver, and the X¹⁵+X+1
bit scrambler. The frames inside are AVLC (ICAO Doc 9776), an HDLC variant.

## Using it

Tune the VDL Mode 2 band (for example centered near `136.800` or `136.975 MHz`, or any wideband span covering `136.650–136.975 MHz` — `136.975 MHz` is the common signalling channel) and open
Decode › Aviation & Maritime › VDL Mode 2. The skimmer automatically monitors `136.650`, `136.800`, `136.850`, and `136.975 MHz` simultaneously whenever they fall inside the sampled span (plus the dial centre frequency when tuning inside `136–137 MHz`), using a two-stage complex decimating channelizer so wideband SDR rates run efficiently.

Under the header, **Frequencies** lists the same four channels as the header buttons and moves the dial to the one you pick; the **DIAL** line beside it shows the dial and mode and says whether the dial is on a listed frequency, how far off it is, or that it needs another mode, with **Fix dial** or **Set** *mode* to put it right. The verdict is arithmetic on the dial against the list, not a measurement of the signal. The skimmer reads the sampled span in any receive mode, so no mode is listed and the menu leaves the mode alone (the header buttons also turn Decode on). On a radio that does not tune that high the entries are disabled and say where the radio stops.

Each row is one frame that passed its frame check:

- the time and what the frame is: `ACARS`, an XID name such as `GSIF` or
  `XID_CMD_HO`, an ISO 8208 packet name such as `Call Request` or `Data`,
  or the AVLC frame type (`RR`, `SREJ`, `DM`, …);
- sender → receiver, as 24-bit addresses (aircraft are ICAO addresses);
- the level above the noise floor in dB (the tooltip adds the burst's
  carrier offset and how many octets Reed–Solomon repaired);
- the contents on one line, for example
  `N428YX · YX4389 · label 5Z · /APU /DA KBOS/DS KCMH…`,
  `KBOS · 42.4°N 71.0°W · ACARS over AVLC, no ATN router` or
  `Receive ready · N(R) 2 · poll`.

Click a row to open the detail under the list: every decoded field, then
the frame's octets. **Close** hides it.

The footer counts bursts heard and frames dropped for a failed check. A
burst can carry several frames, and a frame that fails its check is never
listed.

## What the frames carry

### ACARS over AVLC

An INFO frame whose information field starts `FF FF 01` carries one ACARS
block: the same characters as on VHF (mode, registration, acknowledgement,
label, block ID, text), with parity, the two block check octets and a DEL.
The block check must pass as well as the frame check. All 26 INFO frames in
the Boston recording are of this kind.

Each block goes to **ACARS (Aircraft)** (Decode › Text & Messaging), tagged
`VDL2`, while Decode is on in this window:

- A message sent in several blocks is joined and shown once, by the same
  rules as on VHF (`docs/ACARS.md`). Heard live: a two-block position
  history from a 737 (251 and 245 octet frames, 405 characters joined) and
  a two-block engine report (1,039 and 937 octet frames, 1,894 characters).
- A label H1 message starts every block with the same four-character
  origin marker (`#DFB`, `#CFB`, `#T8B`). In the first of those messages
  the second block's marker fell inside a number (`…,05367,0` then
  `#DFB06.0,261,…`). The joined text keeps the marker once, at the start.
- AVLC sends a frame again when its acknowledgement is late. A repeated
  block within 60 seconds is dropped and counted, not listed twice.
- The row also carries the aircraft's 24-bit address and the ground
  station's address from the AVLC frame; both are in the detail pane, the
  JSON export and the MQTT message, and Search finds the aircraft address.
- A VDL2 block may be longer than a VHF block (blocks of about 1,000
  characters were heard); up to 2,048 characters of a block and 4,096 of a
  message are kept.
- A block of a message that is still waiting for its last block is not in
  the log yet; it is listed here as its frame arrives. A message whose last
  block does not come within five minutes is logged as partial.
- With MQTT publishing on, each message is published once on
  `<base>/decode/vdl2_acars` (`docs/MQTT.md`).

### XID

XID frames set up and move the link. The frame is named from its
command/response bit, its poll/final bit and its connection management
parameter (Doc 9776 Table II-5-13): `GSIF` (the ground station's broadcast
about itself), `XID_CMD_LE` / `XID_RSP_LE` (link establishment),
`XID_CMD_HO` / `XID_RSP_HO` (handoff), `XID_CMD_LCR` / `XID_RSP_LCR`
(connection refused), `XID_CMD_LPM` / `XID_RSP_LPM` (parameter change).

Its parameters are decoded, both the HDLC public group and the VDL private
group: procedure classes and HDLC options, the largest frame (N1) each way,
window size, timers T1–T4, TG3–TG5 and TM2, retry count N2, MAC persistence;
connection management, XID sequencing, AVLC options, signal quality,
modulation support, destination airport, aircraft position and altitude,
ground station position, airport coverage and nearest airport, autotune and
replacement frequencies with their ground stations, the frequency support
list, the ATN router addresses, the ground system mask, the refusal cause
and the broadcast connection list. A parameter that is not in the tables is
shown with its number and octets.

From the recording, a ground station's GSIF reads: airport KBOS, 42.4°N
71.0°W, N1 2008 bits each way, N2 5, ACARS over AVLC, no ATN router. A
handoff response from an aircraft bound for Seattle reads: destination
KSEA, 43.2°N 71.9°W, FL230, sequence 7, link established, ACARS over AVLC.
The position has a tenth of a degree per step and the altitude 1,000 ft
(`FL10`–`FL600`; high-bit sentinel octets above `60` are reported as altitude
unavailable). Validated `0x84` aircraft locations, `0x83` destinations, and
`GSIF` / `0xC8` ground stations also feed the **ACARS / VDL2** layer on
*Stations Heard*, coalesced by 24-bit ICAO address with decoded ACARS
registrations.

### ISO 8208 and ATN

An INFO frame that is not ACARS is read as an ISO 8208 packet (modulo 8):
the logical channel and the packet type, with sequence numbers for Data,
Receive Ready, Receive Not Ready and Reject, and cause and diagnostic for
Clear, Reset and Restart, including the ATN diagnostics (for example 133,
network entity title refused).

Call Request and Call Confirmation packets are taken apart: the calling and
called DTE addresses (an aircraft's is its 24-bit address written as eight
octal digits, and is shown both ways), the facilities (fast select, packet
and window sizes, the address extensions that carry the ground router's ADM
and ARS fields), and the ATN mobile SNDCF's call user data: version,
connection reference, the compression offered or accepted, the directory
size. The same decoder reads the expedited subnetwork connection parameter
of an XID.

User data that begins with an uncompressed header is decoded further: an
ES-IS hello with its holding time and network entity title, a CLNP header
(type, source and destination NSAP, lifetime, segmentation, priority and
the other options), and, in an unsegmented CLNP data unit, the transport
header type and references or the IDRP message type. ATN addresses are
written `470027+…` with their version (fixed or mobile, AINSC or ATSC), ADM,
and the aircraft address for a mobile.

## How it receives

1. A polyphase filter (8 kHz cutoff) takes the channel from any input rate
   of 40 kHz or more to 84 kHz, eight samples per symbol.
2. The unique word is matched on symbol-spaced phase steps. A carrier
   offset turns every step by the same angle, so one match gives the symbol
   timing and the burst's carrier offset together. A match must reach 0.8
   and stand 4 dB above the tracked noise floor.
3. Each burst gets its own carrier tracker, trained through the unique
   word: a phase-locked reference first, plain differential detection as
   the fallback. Symbol timing is re-estimated every 64 symbols.
4. The header gives the length in bits. One wrong header bit is repaired
   only when the unique word matched at 0.9 or better.
5. The body is descrambled, de-interleaved and Reed–Solomon decoded row by
   row, with the untransmitted check octets as erasures. Zero-bit insertion
   is removed and every frame must pass the CRC-CCITT frame check.

## Details fixed against a recording

The first version followed the specification text alone and decoded only
its own test signal. These points were settled on 100 seconds of Airspy R2
IQ from 136.975 MHz (Boston, 30 November 2026), where the header code,
Reed–Solomon syndromes and frame check each confirm a choice independently:

- Bursts arrived −620…+230 Hz off the dial. 600 Hz is 21° a symbol, against
  a 22.5° decision margin, so the offset has to be removed for each burst.
- The first bit of each symbol's three is X, the high bit of the Table 6-1
  index.
- The scrambler output is stage 1 XOR stage 15, fed back into stage 1. It
  starts at the reserved symbol, so it covers the header as well as the
  body.
- The header is 25 bits (3 reserved, 17 length, 5 parity). The ninth symbol
  after the unique word carries the last parity bit and two data bits.
- The transmission length counts the bits of the bit-stuffed HDLC stream
  (flag, frames, flags), so it is rarely a multiple of eight.
- The first bit on the air is the low bit of its Reed–Solomon symbol.

`Tests/DSPTests/VDL2OffAirFixture.swift` holds one recorded burst; the
tests decode it, and re-encoding its frame reproduces the heard symbols.

## Measured

- The recording: 118 bursts heard, 58 frames passed the frame check, 14
  failed it. That includes bursts with several frames, frames repaired by
  Reed–Solomon and a two-row 467-octet frame.
- Live in the app on the same radio and channel, 30 November 2026, two
  minutes: 120 bursts heard, 74 frames passed the frame check, 9 failed
  it. They were ACARS position reports and engine data from aircraft,
  acknowledgements, and XID frames.
- The recording through the message log: 26 ACARS blocks, 24 messages
  logged, 2 retransmitted frames dropped.
- Live with the message log, same day, three listens of five minutes:

  | Bursts | Frames checked | Failed | Messages logged | Of several blocks | Repeats dropped |
  |---|---|---|---|---|---|
  | 142 | 56 | 10 | 22 | 2 (two blocks each) | 4 |
  | 153 | 99 | 8 | 31 | 1 (seven blocks, start missed, logged as partial) | 10 |
  | 158 | 96 | 12 | 36 | 0 | 3 |

- XID frames heard in those listens and one of three minutes: 1 GSIF, 11
  handoff commands and 6 handoff responses from aircraft, 1 link
  establishment request, 1 link connection refused (cause 03), two with a
  list of eight alternate ground stations. Destinations and positions fit
  the traffic: arrivals for KBOS at FL110–170 south and south-west of the
  field, flights from Europe for KJFK at FL320–400. One handoff command gave
  FL530 for an aircraft bound for KBOS; its octets were not kept, so
  whether the aircraft sent that or the decoder misread a longer frame is
  not known.
- No ISO 8208 packet was heard in the recording or in 18 minutes live.

## Limits

- The ISO 8208 and ATN decoding has not been heard off the air. The Boston
  recording has no such packet (aircraft there use ACARS over AVLC), so the
  tests use packets built from the specifications. Expect corrections when
  it meets real traffic.
- Each packet is decoded on its own. ATN data normally travels with its
  CLNP header compressed against a directory set up earlier on the
  connection, often with stream compression on top, and a long unit is
  split across packets. Such a packet is listed as "compressed or continued
  data" with its octets; it is not decompressed or rejoined.
- Nothing above the transport header is decoded: no CPDLC, CM or ADS-C
  message contents. ACARS text is shown as sent; FANS messages inside it
  (labels AA, BA, B6, …) are not decoded either.
- Multi-block joining has been heard on two two-block messages and on the
  last seven blocks of a longer one; a whole message of three or more
  blocks is tested with built frames. When a block is repeated after a
  later block has arrived (a selective reject), the message is logged as
  partial and starts again.
- One aircraft sent modulation support with reserved bit 1 set as well as
  Mode 2; the row says so rather than guessing a meaning.
- Extended (modulo 128) ISO 8208 numbering is not decoded.
- One channel at a time: the dial frequency.
- Only the Airspy R2 has been tried. Carrier offsets are tested to
  ±700 Hz; larger ones have not been measured.

## Sources

ICAO Annex 10 Volume III and ETSI EN 301 841-1 (air interface); ICAO Doc
9776, Manual on VDL Mode 2 (AVLC, XID parameters, the subnetwork layer);
ICAO Doc 9705 Sub-Volume V (ATN mobile SNDCF, NSAP format); RFC 994 (CLNP),
RFC 995 (ES-IS), RFC 905 (transport), RFC 1629 (NSAP allocation), and
public descriptions of ISO 8208 packet formats. The ACARS block format is
the one already used for VHF.

No dumpvdl2, libacars or other GPL source was read.
