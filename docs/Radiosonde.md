# Radiosondes

*Decode ▸ VHF, Space & Utility ▸ Radiosondes.* Issue #565. Receive only.

A radiosonde is the instrument package under a weather balloon. It sends
its position and measurements about once a second on a frequency between
400 and 406 MHz while it climbs to 30 km or so, and for the fall after the
balloon bursts. HermitSDR finds sondes in whatever part of that band the
sampled span covers and lists each one it can read.

It needs a radio that tunes 400–406 MHz (an Airspy R2 or Mini, for
example). On other radios the window says so and the switch is disabled.

## Using it

1. Open **Decode ▸ VHF, Space & Utility ▸ Radiosondes** and turn **Decode** on. The switch is
   remembered.
2. Put some of 400–406 MHz in the span. The **403.000** button centres the
   span on 403 MHz; at 6 MS/s that covers the whole band. A narrow span
   works too and covers less: at 192 kHz, keep the sonde's frequency
   within about 85 kHz of the centre.
3. The line under the switch shows what part of the band is being watched,
   and a button for each carrier the receiver is listening to with its
   level over the noise and how many frames have checked. Click one to put
   the dial on it. Listening by ear is not needed; the mode and filter
   chosen for the speaker do not matter.

Weather services release sondes so that the flight straddles 00:00 and
12:00 UTC. In the United States the release is as close after 11:00 and
23:00 UTC as conditions permit and the flight lasts about two hours. A
sonde is heard when it is above the horizon: one released 200 km away
appears some ten to fifteen minutes after release.

## What the window shows

One row for each sonde, newest first: the time it was last heard (UTC),
its serial number, its type, its frequency, latitude and longitude,
altitude in metres, climb rate, drift (speed and the direction it is
moving toward), satellites in its fix, and how many reports have been
received. **falling** marks a sonde that is past its burst.

Altitude is height above the WGS-84 ellipsoid, as the sonde's satellite
receiver gives it, not height above sea level. The difference is some tens
of metres.

**Export…** writes the table as CSV. **Clear** empties it. Nothing is
written to disk otherwise, and nothing is uploaded.

Sondes with a position also appear on **Stations Heard** as a pin with
the track flown while it was heard (the **Sondes** layer). The pin moves
at most once every five seconds.

The session is listed in **Decoder Activity** as SONDE.

**Decode ▸ Decode a Recording…** offers *Radiosondes (400–406 MHz)* for
an IQ recording that holds some of the band. It writes one line for each
report: type, serial, frame number, frequency, position, altitude, climb
rate, drift and the sonde's clock.

## What is decoded

### Vaisala RS41

4800 bit/s GFSK. Each frame opens with a fixed eight-octet header, and the
rest is XORed with a fixed 64-octet sequence. A frame is 320 octets, or
518 when it carries extra instrument data. Inside are blocks, each with an
identifier, a length and its own 16-bit check (CRC-16, polynomial 0x1021,
start 0xFFFF).

A block whose check fails is left out; the rest of the frame is still
used. The frame's Reed–Solomon parity is **not** used to repair errors, so
a frame with a wrong bit loses the block the bit is in.

Read from the frame: frame number, serial number, battery voltage, the
model name and transmit frequency from the status block's rolling
configuration (these take up to 51 frames to arrive), the satellite time,
and the position and velocity (sent as Earth-centred coordinates and
converted to latitude, longitude, height, speed, heading and climb rate).

**Not decoded:** temperature, humidity and pressure. The public
description gives the raw measurement fields but not a worked conversion
to physical units, and none is invented here.

The **RS41-SGM** used by armed forces enciphers its position block. Such
a sonde is listed with its serial and frame count and the word
*enciphered*; no position is shown.

### Graw DFM (DFM-06, DFM-09, DFM-17, PS-15)

2500 half-symbols a second, Manchester coded (1250 bit/s), sent without a
break. A frame is 280 bits: a 16-bit header (0x45CF), one 56-bit sensor
field and two 104-bit data fields. Every four bits are sent as an eight-bit
Hamming code word, and the words of a field are interleaved bit by bit.
The DFM-09 sends the opposite Manchester polarity to the others; both are
tried.

A word is not read bit by bit. Each bit is kept as a level, how far the
tone filters leaned to one tone in its first half less how far they
leaned in its second, and each word takes the code word of the sixteen
that fits its eight levels best. A clearly wrong bit
is put right this way, and so are two wrong bits when they were faint
ones, which reading bit by bit cannot do. How far the best code word led
the second best, as a share of the levels' total size, is the word's
margin: 1 for a clean word, 0.5 with one bit clearly wrong, 0 when two
code words fit equally. A field is used when the smallest margin of its
words is 0.25 or more.

A data field carries a 48-bit value and a 4-bit identifier. The position
is spread over several, nine fields to a second: a counter, the seconds,
latitude with speed, longitude with direction, altitude with climb rate,
three fields of satellite detail, and last the date and minute with the
satellite count. The counter is eight bits and starts again every 256
seconds. The minute and the seconds arrive in different fields and either
can be lost, so the receiver carries both forward by its own count of
samples: a fix whose seconds field was lost is given the time of the last
seconds field read plus one second for each fix since, for up to thirty
seconds, and is listed without a time after that. The date and minute are
taken when the field has been read twice the same, or agrees with the
minute already held, so the first fix or two of a sonde are listed without
a time. The latitude, longitude
and altitude of one fix must arrive within 0.6 seconds of each other, so
that one second's position is never listed with the next second's height.

The two tones are 2.4 to 2.5 kHz either side of the carrier (measured).
Each goes through its own filter one half-symbol long and a bit is read
from which tone is the stronger in each half, and by how much. This reads a signal several
decibels weaker than an FM discriminator does: fields begin to check when
the signal is about level with the noise in its own 9 kHz.

Once a header has been found the next is expected exactly one frame
later. If it does not show, the frame is read where it is due anyway, for
up to eight frames: on a weak signal the header's 16 unprotected bits
fail more often than the coded fields behind them.

**A DFM frame has no check sum.** The Hamming code corrects one bit in
eight and detects two; three wrong bits in a word pass it as a different
value. So:

- each data field is used on its own, and only if every one of its
  thirteen words fits its code word with a margin of 0.25 or more;
- the date and minute are used only when read twice the same (with the
  margin at 0.20 and without this rule, one field with a wrong minute got
  through in a recording with noise added; none did at 0.25);
- a position is listed only when it agrees with the fix before it (within
  about 2 km and 600 m of height), when its climb rate and speed are
  not more than 15 m/s above the distance between the two fixes, and when
  its clock is within a minute of that fix's clock. A fix refused for its
  clock is not the one the next fix is compared with;
- a data field of all zeros or all ones is not used: both pass the
  Hamming check;
- a header is trusted only when it is where the one before it says it
  should be or matches nearly perfectly.

The serial number is read from the sensor fields. On the DFM-17 heard off
the air it is in sensor field 0xA, sixteen bits at a time, each half about
every 21 seconds, and each half is wanted twice alike before it is used.
Until then the sonde is listed by its frequency (`DFM 401.01`); the row is
renamed when the number arrives, which took about a minute from the first
frame. Whether other DFM models send their number the same way is
not known: one that does not keeps the frequency name.

**Not decoded:** temperature, humidity and the other sensor channels.
Their assignment differs between models and is not published. The model
(DFM-09, DFM-17) is not told apart either; the type column says DFM.

### Not supported

- **Lockheed Martin LMS6.** No description of its frame was found that
  does not come from a GPL decoder, so nothing was written.
- Meteomodem M10 / M20, Meteolabor, iMet, Meisei, MRZ and other types.
- Temperature, humidity and pressure on any type.

## How carriers are found

The span is divided by a filter bank and its spectrum is summed for a
second. A peak about 9 kHz wide whose power is 1.8 times the median or
more (a signal about 1 dB below the noise in that width), inside
400–406 MHz, gets a listener: its own 48 kHz channel, an FM discriminator
for RS41, the tone filters for DFM, and both frame readers. The carrier's
frequency is taken from the centre of the power above the noise and
followed once a second. Up to six carriers are listened to at once. A
carrier that gives no frame in twenty seconds is set aside for three
minutes so that others get a turn; the band also holds data collection
platforms and other signals that are not sondes. A sonde that fades is let
go after thirty seconds without a frame and taken up again, under the same
serial number, as soon as its carrier is back. That lasts ten minutes from
its last frame: after that, whatever is heard on the frequency is taken
for a new sonde, and a row listed by its frequency starts again. If the
carrier that comes back turns out to carry another serial number, its
reports are moved off the old sonde's row to a row of its own. (Near Boston, carriers
on 401.761 and 401.815 MHz come up for about half a minute at 58 minutes
past each hour. They are listened to and dropped.)

The radio thread only hands its samples over. When the decoder falls more
than three quarters of a second behind, samples are dropped rather than
queued.

## Sources

HermitSDR's code was written from these. No decoder was copied or read.

- **RS41:** the frame documentation in the public repository
  `bazjo/RS41_Decoding` (frame layout, header, XOR sequence, blocks, the
  worked position and time examples used as test vectors, and a
  recording of an RS41-SGM). That documentation says of itself that it is
  for the most part an extended description of what the GPL decoder
  `rs1729/RS` does; the decoder itself was not read.
- **DFM:** J. Frielingsdorf, *Redesign and Performance Evaluation of a
  Narrow-Band FM Demodulator and Decoder for Radiosonde Telemetry*,
  master's thesis, TH Köln, 2021, §3.5 and appendix A (frame, header,
  interleaving, Hamming matrices, field identifiers, and a logged frame
  sequence used as the test vector).
- **Release times:** National Weather Service Manual 10-1402,
  *Rawinsonde Observations*.

While looking for these, a web search printed fragments of `rs1729/RS`
source in its results (RS41 constants, and the DFM sync word and Hamming
matrices). They were not used: every constant in the code is taken from
the two documents above.

Not every constant is pinned by a test against a published example:

- **Pinned by the documents' own examples:** the RS41 header as it is
  sent, which fixes the first eight octets of the 64-octet XOR sequence;
  the RS41 status, time and position blocks (the worked examples); the DFM
  header, interleaving, Hamming code and field values (the thesis's worked
  frame and logged fields).
- **Not pinned by an example:** octets 8 to 63 of the RS41 XOR sequence
  are checked only by round trips through the same sequence, so a wrong
  octet there would pass the tests. The status values 3 and 4 that mark an
  enciphered frame, the position of the model name in the configuration
  (0x218) and the formula for the configured frequency are checked only
  against frames the tests build themselves.
- **The RS41-SGM recording** is not a committed fixture. The check below
  was run by hand through a test that only runs when an environment
  variable names the file.

## What has been checked

- **Generated signals** (package tests): RS41 frames through the whole
  receiver at 192 kHz and 1.536 MS/s, off-centre, two sondes at once, an
  extended frame, a transmit clock 150 ppm slow, a flipped bit on the air
  (only its block is lost) and noise (no sonde is listed). DFM: the
  thesis's worked frame decodes to the published field values, one and two
  wrong bits read bit by bit and from levels (two faint wrong bits in a
  word are put right, two clear ones are refused), a date read once and
  twice, a fix assembled from the thesis's logged fields, a fix that
  disagrees with the one before it or whose climb or speed does not fit
  the distance between them, the clock across a minute when a field is
  lost, a position and a height from different seconds, both polarities through the whole receiver, a signal 3 dB over
  the noise (positions are listed and every one is a true one), a signal
  1 dB over the noise (14 of 40 positions from levels against 2 read bit
  by bit, every one true), and frames whose header is damaged. Over 200
  generated positions at each level, reading from levels listed 18, 101,
  171 and 193 at 0, +1, +2 and +3 dB over the noise in 9 kHz where
  reading bit by bit listed 0, 16, 112 and 182: about 1 dB. No position
  or second was wrong either way. The table (including the row taking its
  serial number), the map feed and Decode a Recording on a generated IQ
  file.
- **A public recording** (run by hand, not part of the package tests):
  the RS41-SGM FM-audio recording in the documentation repository gives
  41 frames out of 41 with every block check passing, the serial number,
  consecutive frame numbers and *enciphered*.

- **A DFM-17 off the air** (2026-11-30, Airspy R2 near Boston, serial
  26040602 on 401.010 MHz, the evening flight from Albany NY by SondeHub's
  record). A ten-minute IQ recording at 192 kHz, in which the signal rose
  from 3 dB below the noise in 9 kHz to 7 dB above it, gives 545 positions
  from its 35th second on (525 when the fields are read bit by bit). For four seconds of it the decoded latitude and
  longitude agree with SondeHub's record from other stations to five
  decimal places, the altitude to 0.1 m, and the climb rate, speed,
  direction, sonde clock and satellite count exactly; the serial number
  read from the sensor fields is SondeHub's. Fields from that recording
  are a package test. Of the 545 positions, 520 have a SondeHub record for
  the same second and agree with it in latitude, longitude and altitude;
  23 fall on seconds SondeHub has no record for and lie between its
  records either side; one has no time; one differs from the single
  record SondeHub has for its second, which is 200 m above that record's
  own neighbours. With noise added to the recording to make the signal
  2 dB and 4 dB weaker, reading from levels gives 476 and 381 positions
  where reading bit by bit gives 445 and 337, and the same comparison
  finds nothing else that disagrees.

  The same sonde was then read live in the window from a 6.144 MS/s span
  over 85 minutes and five runs of the app, about 2,700 positions:
  climbing from 19 km,
  through the burst at 31.8 km, and down to 3.8 km, where it was 94 km
  away and 2° above the horizon. It was never closer than 30 km and its
  signal stayed between 3 and 9 dB over the noise, with fades. The log
  kept one position every five seconds. Before the two rules about a
  fix's time and its fields coming together were added, 29 of 316 logged
  positions that SondeHub has a record for disagreed with it (an old
  time, or a longitude one second old); after, none of 162 did. Samples
  were dropped twice (4 s in all), both while a test build was compiling
  on the same computer at normal priority; none were dropped while the
  package tests ran at low priority.
- **A second DFM-17 flight, read from levels** (2026-12-01, same place
  and radio, serial 26040950 from Albany on 401.010 MHz). Read live in
  the window from a 6.144 MS/s span in three stretches over an hour,
  1,718 positions: from 21.9 km on the way up, after the burst while it
  fell at up to 47 m/s, and down to 183 m, about 24 km away and twenty
  seconds before SondeHub's last record of it. The log kept one position every
  five seconds. Of those 417, 381 agree with a SondeHub record for the
  same second and 36 fall on seconds it has no record for and lie between
  its records either side; none disagrees and none is without a time. No
  samples were dropped in those stretches (1.6 s were dropped in the
  half hour before them, when no sonde was yet strong enough to read).
  The serial number read is SondeHub's.

  A ten-minute recording earlier in that flight, with the signal between
  2 dB under and 2 dB over the noise in 9 kHz, gives 345 positions read
  from levels and 244 read bit by bit, and 125 against 52 with noise
  added to make the signal 2 dB weaker. None of them disagrees with
  SondeHub's record. With the margin lowered, the same recording gives
  371 positions at 0.20 and 389 at 0.15, still none wrong, and at 0.10
  three of 425 with a longitude 0.2 to 1.1 km out; 0.30 gives 309.

  The Upton NY sonde of the same evening (serial 26056176, 405.410 MHz,
  158 km away) gave 8 positions when its signal reached 3 dB over the
  noise for about a minute; the four of them that were logged agree with
  SondeHub's record. A ten-minute recording of it after its burst held it
  5 to 16 dB under the noise and nothing was read from it.
- **Not checked off the air:** an RS41 and any DFM model other than the
  DFM-17. By SondeHub's list the weather-service sites within 250 km (Albany NY,
  Gray ME, Upton NY) all fly the DFM-17, and the nearest RS41s are
  released 570 km and more away. A five-minute recording on 403.800 MHz
  on 2026-12-01, while the RS41 released from Buffalo NY was 450 km away
  and half a degree above the horizon, shows no signal there: the power
  in 10 kHz is within 0.1 dB of the noise either side. On 2026-11-30 two
  other DFM-17s in the band (403.410 and 405.410 MHz, 150 km and more
  away) were too weak to read.
- **The window** was used by the operator during the live reception; no
  screenshot was inspected for layout.

## Limits

- Receive only. Nothing here keys, arms or tunes a transmitter.
- Two sondes closer together than 12 kHz are taken as one carrier.
- A DFM position can be wrong if two noisy fixes in a row agree by chance.
- The frequency shown is the measured centre of the carrier's power, good
  to a few hundred hertz. It follows the radio's reference error.
- A carrier that gives nothing for twenty seconds is not tried again for
  three minutes, so a sonde first seen while far too weak can be picked up
  up to three minutes after it becomes readable.
- Decode a Recording lists reports as text; it does not fill the table
  or the map.
