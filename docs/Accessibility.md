# Accessibility

What HermitSDR does for operators who use VoiceOver or who cannot rely on
colour (issue #560). **None of it has been tried with VoiceOver running or
checked by a blind or low-vision operator yet**: it is built from Apple's
accessibility documentation and unit tests. For a step-by-step guide to
operating by ear, see [HermitSDR with VoiceOver](VoiceOver.md).

Already in the app before this: four spoken-status commands (Radio ▸ Speak:
frequency, mode and filter, S-meter, full status), optional band-change
announcements, labels on controls, hover tips exposed as VoiceOver hints, a
text size setting, the command palette (⌘K) and custom key mapping.

## VoiceOver announcements

**Settings ▸ General ▸ Accessibility ▸ VoiceOver announcements** chooses what
HermitSDR tells VoiceOver without being asked:

| Choice | What is announced |
|---|---|
| **Off** | Nothing. |
| **Important** (default) | "Radio connected", "Connection lost: no data from the radio", "Connection restored", "Radio disconnected"; watch alerts, such as a wanted station being spotted or a Needed DX opportunity, in the words of the on-screen banner. |
| **All** | The above, plus the notices that appear over the panadapter, finished lines from the CW and RTTY decoders ("CW: …", "RTTY: …") and one sentence for each FT8 or FT4 period. |

macOS speaks an announcement only while VoiceOver is running, so the default
costs nothing when it is off. The line "Last announcement" under the setting
shows the most recent sentence, which lets a sighted operator check the
choice without VoiceOver.

Limits, so a busy band cannot talk without end:

- Decoded text: at most one line every 3 seconds and ten lines and notices a
  minute. Lines over the limit are dropped, not queued, because a late line
  is no longer news.
- An FT8 or FT4 period is one sentence: the number of decodes, then up to
  three messages, those naming your callsign first and CQ calls after.
- The same sentence is not repeated within 30 seconds. Link changes are the
  exception, so "restored" is never left as the last word on a dead link.
- Text is cut at 200 characters and the pictographs some notices start with
  are left out.

The link announcements follow the same state as the Link status pill. A
recording being replayed is not a radio link and is not announced.

### Transmit

Nothing about the transmitter is announced: not transmit on or off, not
power, not SWR. Announcing transmit on and off would mean adding a hook in
the transmit code, which this slice leaves alone; it is still on the list in
#560. The spoken-status commands already read power and SWR on request.

Announcements wait while speaking aloud could reach the transmitter (a keyed
voice transmission, or the App audio transmit source armed), the same rule
the spoken status uses. Important ones are said when it is safe again if
they are less than a minute old; routine ones are dropped.

## Hearing the band

Three commands turn the panadapter into something you can step through by
ear. They speak on the Mac's own voice, like the four spoken-status
commands, whether or not VoiceOver is running.

| Command | What it does |
|---|---|
| **Next signal** | Tunes to the next signal above the dial and says the dial frequency, the strength and, when the band plan strip is on, the kind of segment ("in the CW segment"). |
| **Previous signal** | The same, downwards. |
| **Read the band** | Says how many signals are in view, then the strongest five with frequency (to 100 Hz) and strength, strongest first. Run it again while it is talking to stop it. |

Where to find them: **Radio ▸ Speak**, the command palette (⌘K, type "next
signal" or "read the band"), the **Keyboard
shortcuts** button in the main window (no keys are assigned until you choose
some), the Tuning Device action list, and the Stream Deck and
MIDI button choices under "Spoken status".

How it decides:

- A signal is a stretch of the spectrum at least 12 dB above the band noise,
  with about 1 kHz of quiet on either side; its strongest point is where it
  "is". This is the same finder as **Seek** on the ◀ ▶ step buttons, so the
  two agree. Only the part of the band shown on the panadapter is read, so
  zoom and pan choose what is in view.
- Two signals closer together than the receive filter is wide are heard
  together, so they count as one, the stronger. Narrow the filter to
  step through a CW pile-up one station at a time.
- The signal the dial is already on is stepped over. Past the highest signal
  **Next** starts again at the lowest and says "Back to the lowest signal";
  **Previous** does the reverse. With one signal in view and the dial on it,
  it says "Only one signal in view" and does not move. An empty span is "No
  signals in view".
- At most 24 signals are counted. A span with that many reads "At least
  twenty four signals".
- Strength is in S-units. A source without a level calibration (an audio or
  IF feed) gives "decibels above the noise" instead.
- In CW, AM, FM and the data modes the dial lands on the peak, to 10 Hz. In
  USB and LSB it lands where a click on the peak would (Display ▸ click
  choice), which is the strongest part of the voice, not its carrier: expect
  to fine-tune by ear.

The step moves the dial the way a click on the panadapter does, so the dial
lock holds it and the voice says "The dial is locked". Nothing is read or
tuned while transmitting. The speech follows the spoken-status rule: silent
during a keyed voice transmission and while the App audio transmit source is
armed.

Limits: the signals come from one moment of the spectrum, so a station
between words can be missed and a burst of noise can be counted. The mode is
not guessed from the signal; the segment named is what the band plan lists
at that frequency. With an inverting transverter "next" is still the next
higher frequency on the air. **None of this has been heard on a speaker or
tried by a blind operator yet.**

## Custom controls

The controls HermitSDR draws itself have a name, a value that reads as words
and, where they can be turned or dragged, VoiceOver's up and down:

- **Frequency** is one element ("7.074 megahertz") and not a row of single
  digits. Up and down move by the tuning step; its actions move by 1 or 10
  kilohertz or open the entry field. The flywheel in the classic layout is
  adjustable too.
- **Panadapter and waterfall**: up and down tune; actions for next and
  previous signal, reading the band and zoom.
- Receive filter width, RF notches (up and down move one by 10 Hz; Wider and
  Narrower are actions), the diversity weight, the AGC line, the filter edges
  and the pane dividers.
- Meters are one element with their reading. A reading in the danger zone
  adds "in the red". A meter with nothing to show says "no reading".
- Rows you click (spots, decodes, devices, packets, threads) are buttons, and
  the chosen one is "selected". An FT8 decode and its Reply button are
  separate, so pressing the decode only tunes.
- Picture buttons and unlabelled menus on the receive side have names.

`AccessibleControlsRatchetTests` fails when a new view adds a bare click, a
drag with no up and down, an unnamed drawn surface or an unnamed picture
button. It reads the source; it cannot hear VoiceOver. Transmit views are on
its exception list.

## Audible tuning aids

**Radio ▸ Speak**, ⌘K, assignable keys, or **Settings ▸ General ▸
Accessibility ▸ Tuning aid**. One at a time, receive only, and off at every
launch. [HermitSDR with VoiceOver](VoiceOver.md) says how to use them.

- **S-meter peaking tone**: a 70 ms beep every quarter second, one semitone
  for each decibel over a 36 dB window (220 to 1,760 Hz) that slides with the
  signal. It rises at once and falls by at most 12 dB a second, so it holds
  between syllables and CW elements.
- **Zero-beat cue** (CW, AM, SAM, DSB): the strongest carrier at least 10 dB
  above the noise within half the filter width of the receive frequency (at
  least 250 Hz), measured on the spectrum and placed between bins. On
  frequency means within 10 Hz or a quarter of a spectrum bin, whichever is
  larger. RIT and transverters are allowed for.

The app opens the sound output at the first beep, keeps it while the aid is
on, follows a change of the Mac's default output device and closes it when the
aid is switched off.

The cues are short sounds the app plays on the Mac's default output, like the
spoken status, and have no connection to the receive audio. They cannot
appear in a recording, a stream, the remote-listener feed or a transmission.
They are silent in every transmission (TUNE, two-tone and CW included), while
App audio is the armed transmit source, and while VOX is on with the
transmitter armed; a beep that is sounding is cut when you arm or key into one
of those.

## Morse read-outs

**Settings ▸ General ▸ Accessibility ▸ Status read-outs ▸ Morse** gives the
four status items and the band-change announcement in Morse, 10 to 45 words a
minute, 300 to 1,200 Hz. The text is short: `7.074 USB 2.7K S9 +10 SAFE`
(SAFE or ARMED is the transmitter; SQL SHUT is a closed voice squelch). Below
1 MHz the frequency is in kilohertz, `475K`. Sentences with no short form,
such as Read the band, are still spoken. The rules for when a read-out is
refused are the same as for the voice, with one more below, and the CW keyer is
not involved.

Morse is refused, with a message, while VOX is on with the transmitter armed:
an open microphone could hear it and key the radio. A spoken read-out is not
refused then, so use headphones with VOX.

## Large Readout

**Radio ▸ Multi-Receiver & Displays ▸ Large Readout** shows the frequency, mode, filter and S-meter in
figures that fill the window (the frequency to the nearest 10 Hz, so the figures
stay large), white on black or black on white whatever the
palette is, with the level as a solid bar in an outline. **Keep in front**
holds it above other windows. It shows "Transmitting" in place of the level
while you transmit.

## Display settings

With **Differentiate Without Colour** or **Increase Contrast** switched on in
System Settings ▸ Accessibility ▸ Display:

- **Band plan strip.** Each run of segments wide enough carries letters on a
  dark plate above it: CW, DATA, PH (phone), BCN (beacons), SAT, BC
  (broadcast), GRD (guard band). A white divider marks every place where the
  kind of segment changes. Narrow segments get the divider but no letters.
- **Bar meters.** The danger zone, which was told apart only by red, is
  notched: every other division is half height.
- **Status pills.** The coloured dot becomes a symbol: a tick for OK, a
  warning triangle for caution, a stop sign for a fault, a dash for idle.
- **Band, mode and filter keys.** The lit key is underlined as well as tinted.
- **Console display lamps** (LOCK, SPL, SUB, RIT, ATT, ADC OVF, AUTO ATT,
  ON AIR and the band lamps of the propagation display). Each gets a mark
  that is filled while the lamp is lit and hollow while it is not: a circle,
  or a triangle on the two amber lamps that are a prediction from the MUF
  estimate and not an observed opening.
- **Console meters.** A reading in the red zone gets a warning triangle
  beside its figures. The PA temperature gets a hollow triangle above the
  warning temperature and a filled one at the reported cut-off.
- **Oscilloscope display.** A mark beside RX LIVE or TX MOD is filled while
  a trace is drawn and hollow while there is none.

In decoder windows, the Start control uses a play triangle while ready and a
radio-wave icon while active. Its accessible state is announced as well.
Light-mode checkboxes have a visible outline and a checkmark when selected.

Increase Contrast also makes text full black or white, strengthens quiet text,
disabled text and borders in every palette, draws the band plan strip at full
strength on a near-black backing and makes the unlit divisions of bar meters easier to see.
On the console display it also draws the dividers, the grid of the passband
and oscilloscope displays and the small legends at full strength.

Still colour-only, among others: the red scale numbers of bar meters, the
waterfall and panadapter themselves, and spot colours on the maps.

**Reduce Motion** stops what moves by itself on the console display: the
colons of both clocks stay lit and do not blink, a meter's peak mark holds and
then drops in one step where it would slide down, and the strength gradient
behind the frequency follows the signal without easing. Readings that are
measurements (meter bars, the audio spectrum, the oscilloscope trace, the
seconds of the clocks) keep updating.

**Reduce Transparency** makes the plates behind text over the panadapter and
waterfall solid: the filter and level readouts, the station label, the AGC
label, the band plan letters and the health text. It also removes the sheen on
VFD glass. Panels the Mac draws follow the setting by themselves.

**Text size** (Settings ▸ General) scales the app's text to 112 or 125 %.

**Interface scale** (Settings ▸ General ▸ Accessibility, View ▸ Appearance,
⌘K) enlarges the console to 115, 130 or 150 %: text, control heights, gaps,
label columns, meter rows, the frequency dial and the panadapter's scale and
labels. It multiplies with Text size. The main window's minimum size does not
change. The spectrum action bar wraps onto two rows at larger scales. Tuning
controls scroll sideways when a row is full. The side banks scroll vertically
and leave room for the panadapter. Controls the Mac draws
(pop-up menus, checkboxes, slider knobs) and fixed heights of 400 points or
more (window and pane sizes) keep their size. Text written with a named
style and a design (`.system(.caption, design: .monospaced)`: scanner rows,
contest entry, tuner memory, preset summaries) follows both settings from
2026-12-25; before that it stayed at its designed size. [VoiceOver](VoiceOver.md) has the operator's description. For
developers: `InterfaceSizing` in `App/TextSize.swift` holds the arithmetic;
`InstrumentMetrics` gaps and heights and literal `.frame(height:)` values
under 400 points follow it (`Views/ScaledFonts.swift`); a computed height
uses `.interfaceScaled`. The setting is `interface.scale.v1` (a whole
percentage).

## Not done yet

See #560: the focus order of the main window, names for the transmit views,
announcing transmit on and off, and a check of all of this by blind and
low-vision operators.
