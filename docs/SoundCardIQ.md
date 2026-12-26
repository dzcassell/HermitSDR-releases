# Sound-card I/Q receivers

HermitSDR can receive from a radio that delivers its signal as **stereo
audio**: I on one channel, Q on the other. That is how SoftRock-class kits
work, and it is what the I/Q outputs of the QRP Labs QMX / QMX+ and the
Elecraft KX3, and the FUNcube Dongle, give a computer. The Mac's audio input
(built in, or a USB audio interface) does the sampling.

This is the first milestone of sound-card receivers (#735). It is
**receive-only**. No transmitter object exists for this source: ARM, PTT,
TUNE and drive stay closed, and nothing HermitSDR does can key the radio.

> **Not yet checked on a radio.** No sound-card radio was available when
> this was built. The sample handling, I/Q sense, DC removal and balance
> correction are tested on synthetic signals; the Core Audio capture has not
> been run against a real device. Expect differences; please report them.

## What HermitSDR does not do in this version

- **It does not tune the radio.** The radio's own oscillator sets the middle
  of the span. Set it on the radio (or with the radio's own software) and
  type the same frequency into HermitSDR. Tuning the Si570 of a SoftRock
  over USB, following a QMX or KX3 over CAT, and tuning a FUNcube Dongle
  over USB HID are later milestones.
- **It does not set gain, attenuation, preamp, filters or an antenna.**
  Those are on the radio.
- **It does not transmit.** I/Q audio out to a SoftRock RXTX or a QMX is a
  separate, gated milestone.

## Connect

1. Wire the radio's I/Q output to a **stereo** audio input: I on the left
   channel, Q on the right. A mono microphone input will not work.
2. Set the radio's oscillator to the middle of the range you want to hear
   and note its frequency.
3. In HermitSDR open **Connect** and find **Sound-card I/Q receiver**:
   - **Audio input**: the input the radio is wired to. HermitSDR opens
     exactly this device, never the system default input. Inputs with one
     channel, or that offer none of the three sample rates, say so and
     cannot be connected. Press **Rescan** if you plugged the interface in
     after the window opened.
   - **Sample rate**: 48, 96 or 192 kHz, whichever the input offers. The
     rate is also the width of the span: 48 kHz of rate shows 48 kHz of
     band. HermitSDR sets the device to this rate, as Audio MIDI Setup
     would.
   - **Swap I/Q**: leave off to start with.
   - **Centre frequency in MHz**: the radio's oscillator frequency, for
     example `7.1`.
4. Press **Connect**. The first time, macOS asks for **Microphone** access,
   because the radio arrives as an audio input. Without it macOS delivers
   silence. If you refused it earlier, turn HermitSDR on in System Settings →
   Privacy & Security → Microphone.

The settings are remembered for each audio input.

## Using it

- **Tune inside the span** as on any radio: click the waterfall, scroll,
  type a frequency. The dial stops about 2 % short of each edge of the
  span. The band keys, bookmarks and typed frequencies outside the span
  stop at the edge too, because HermitSDR cannot move the radio.
- **After you retune the radio**, open Settings → Hardware → **Sound-card
  I/Q**, type the new centre frequency and press **Set**. The scale and
  dial follow; the dial keeps its place in the span.
- **The sample rate** can be changed from the header as usual. Only the
  rates the input offers are listed.
- **The scanners are off** (Bookmark Scanner, Search Scan, FM DX scan, the
  ALE scan and the band sweep): each of them retunes the radio.
- **Levels are not calibrated.** The S-meter and the dBm scale depend on
  the radio's audio level and the input's gain; treat them as relative.
- **Recording, replay, decoders, noise reduction and the rest of the
  receiver** work as on any other receive-only source.

## Getting a clean picture

Settings → Hardware → **Sound-card I/Q** has the controls. The first line
shows the input in use, its rate and how many samples were dropped.

- **Mirrored spectrum.** If signals move the wrong way when you tune the
  radio and upper and lower sideband are exchanged, turn on **Swap I/Q**.
  A quick check: a station you know is above the centre must show above it.
- **Spike in the middle.** Audio inputs add a small DC offset, which shows
  as a spike exactly at the centre frequency. **Remove DC** (on by default)
  takes it out. It also reduces a carrier that is exactly on the centre, so
  keep the radio's oscillator a few kilohertz away from the station you
  want.
- **Mirror images.** The two channels are never exactly equal in level or
  exactly a quarter cycle apart, so every strong signal has a weaker copy
  the same distance on the other side of the centre. **Balance** reduces
  it:
  - **Automatic** (the default) works the gain and phase error out from the
    signals in the span and corrects them. On a steady signal it settles
    within about three seconds. In the tests a 1 dB and 5° error, which
    leaves images about 23 dB down, is corrected to at least 50 dB down,
    and stays there when the signal moves.
  - **Manual** gives a **Gain trim** and a **Phase trim**. Tune a strong,
    steady carrier, find its image on the other side of the centre, and
    adjust both trims in turn until the image is weakest.
  - **Off** uses the channels as they arrive.

  The line under the controls says what is being corrected and how far down
  the images would be without it. That figure is worked out from the gain
  and phase numbers; it is not a measurement of your radio.

  Limits to know about: one correction serves the whole span, so a radio
  whose error changes across the span (usual near the edges, and at very
  low audio frequencies near the centre) is only corrected on average.
  Automatic assumes that what is on one side of the centre has nothing to
  do with what is on the other. A strong AM station exactly on the centre
  frequency breaks that; the estimate is limited to ±3 dB and ±20° so it
  cannot run away, and Manual is there if it misbehaves. The correction is
  not stored per band: Automatic simply works it out again.
- **INPUT CLIPPING** in the status line means the radio's audio is too
  loud for the input. Turn it down at the radio or the interface. The
  header's overload lamp lights with it.

## When the input goes away

- **Unplugged.** The stream stops and the Connect window says which device
  left. Plug it in and connect again; no relaunch is needed.
- **Sample rate changed by another program** (or in Audio MIDI Setup). The
  stream stops and says what the device changed to. Connect again.
- **No audio arriving.** After two seconds without audio blocks HermitSDR
  restarts the capture, twice if needed, then stops and says so. A silent
  radio is not a fault: only missing audio is.
- The Mac's audio clock and the radio's sample clock are the same device
  here, so there is nothing to drift apart on the receive side.

## It will not listen to itself

HermitSDR never uses its own audio as a radio. The audio devices it builds
inside itself (for the Media Deck and for its own sound output) are not
offered. A loopback device such as BlackHole is refused while HermitSDR is
playing its own sound into it, and a running session ends if you point the
speaker output at the device you are receiving from. (A loopback device fed
by another program is an ordinary source.)

## For the technically curious

- Source: `HermitSDR/Protocol/SoundCardIQ/`. `SoundCardIQ.swift` is the
  tested part (address, settings, sample hand-off, correction);
  `SoundCardIQCapture.swift` and `SoundCardIQLink.swift` are the Core Audio
  half.
- The capture is a Core Audio IOProc on the chosen device that only copies
  the first two channels into a bounded queue (about a third of a second at
  192 kHz). A block that does not fit is dropped whole and counted, so I
  and Q never trade places.
- Balance model: I arrives as it should; Q arrives `g` times too large and
  `φ` away from quadrature. Automatic estimates `g² = E[Q²]/E[I²]` and
  `sin φ = E[IQ]/√(E[I²]·E[Q²])` over about half a second and applies
  `Q' = (Q/g − I·sin φ)/cos φ`. Image rejection for a given error is
  `|1 + g·e^{jφ}|² / |1 − g·e^{−jφ}|²`.
- DC removal is a one-pole tracker with a 2 Hz corner on each channel.
- The connection is `soundcard:<Core Audio device UID>`; typing that into
  Direct IP connection works too.
