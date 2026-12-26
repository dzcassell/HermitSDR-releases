# Meter Panels

**Station → Meter Panels** (#749) is a window of readings you choose, each
drawn the way you want it, arranged in a grid and saved under a name. Use it
on a second display, or to keep the few figures a session needs side by side
instead of opening the Multimeter, Performance and Network Statistics
windows for one number each.

The window is display only: nothing in it keys the transmitter, changes its
power or changes any setting. Up to four Meter Panel windows can be open at
once, each with its own layout and its own name.

## Using it

- **Layout** at the top chooses which saved layout the window shows. Three
  are built in: **Receive**, **Station health** and **Transmit monitor**.
- **Edit** switches the editing controls on. Every change is saved as you
  make it; there is no Save button to forget.
- With Edit on, the list at the right adds a reading. Choose **Bar**,
  **Needle**, **Digits** or **Trace** above the list first; the reading is
  added in that style at the end of the grid.
- Each reading then has buttons under it: move left, up, down, right, a
  style menu and remove. The same commands are in the menu you get by
  Control-clicking (or right-clicking) a reading, with Edit on or off. That
  menu also has **Move to**: Start, End, or any numbered position.
- With Edit on you can also drag a reading and drop it on another: it takes
  that place and the readings between move up by one. Nothing needs a drag:
  every move a drag makes is also a button or a menu command, and with
  VoiceOver a reading in Edit mode says its position ("Position 3 of 9") and
  offers Move earlier, Move later, Move to start and Move to end as actions.
- **Columns** (1 to 6) and **Size** (Small, Medium, Large) set the grid for
  the whole layout. The grid fills row by row. Left and right move a reading
  one place in that order; up and down keep its column.
- Type a name, then **Save as New** keeps a copy of the layout on show,
  **New Empty** starts from nothing and **Rename** renames the one on show.
  **Delete…** asks first. **Restore Built-in Layouts** puts the three
  built-in layouts back as they shipped and keeps the ones you made.

A library holds up to 24 layouts of up to 36 readings each.

## Several windows

**Station → More Meter Panels** opens Meter Panel 2, 3 and 4, and **Another
Window** at the top of any Meter Panel window opens the next one. All of
them share the one library of layouts; each remembers which layout it shows
and, if you give it one, its own name:

- Choosing a layout in one window does not change the others. A window that
  has never chosen a layout shows what the first window shows.
- With Edit on, type a name beside **Name Window** and press it; the name
  appears in the title bar and in Active Windows. Clear the field and press
  it again to go back to "Meter Panel 2".
- **Save as New** and **New Empty** show the new layout in the window you
  made it in.
- An edit changes the layout, so two windows showing the same layout change
  together. To have two different arrangements, save a copy first.
- Deleting a layout that another window shows sends that window back to the
  first window's layout.
- The extra windows are saved and reopened with a console layout preset
  that includes auxiliary windows. Like the other Station tools they are not
  part of a Receive Workspace.

## The four styles

| Style | What it shows |
| --- | --- |
| Bar | The LED bar of the Multimeter: segments lit to the reading, the red zone in red, a held peak segment, numbers under it. |
| Needle | A moving-coil meter: numbered divisions with lighter ones between, a red zone, a pointer that rises in about 70 ms and falls back in about 380 ms, and a small marker that stays at the highest point for 1.6 s before falling. |
| Digits | The figure, large, with its unit, over a thin line that shows where it sits on the scale. |
| Trace | The last minute of the reading against its own scale, four samples a second. A break in the line is a time with no reading. |

The bar and the digits use the same pointer movement as the needle, so a
reading looks the same in every style. The red part of a scale is the same
limit the Multimeter uses for that reading. With Differentiate Without
Colour or Increase Contrast on, the red zone also gets a shape.

## Readings

Most figures are ones the app already shows somewhere else. Five are
measured or read for these windows (AGC gain, IQ peak, ADC peak, Audio
output and Radio supply voltage); see "Measured readings" below.

| Group | Readings |
| --- | --- |
| Receive | S-meter, Signal dBm, Receive level (dBFS), Noise floor, Signal to noise, ADC overload, Attenuator, AF gain, AGC gain, IQ peak, ADC peak, Audio output |
| Station health | PA temperature, PA current, Amplifier power, Amplifier SWR, Amplifier temperature, Supply voltage, Supply current, Processor, Graphics, Frame time, Sequence errors, Missing packets, Kp index, Solar flux, Radio supply voltage |
| Transmit monitor (display only) | Forward power, Reflected power, SWR, Forward detector, Reverse detector, Mic level, ALC, Compression, Talk power |

Things to know about them:

- **Noise floor** and **Signal to noise** are estimates from the panadapter
  row, scaled to the receive filter, the same figure as the console's Floor
  dial. They pause while transmitting or while the ADC is overloaded.
- **Supply voltage**, **Supply current** and the **Amplifier** readings come
  from the first enabled amplifier or tuner in Station Devices that reports
  them (the KPA500 reports its supply). The radio's own supply is the
  separate **Radio supply voltage** reading.
- **Reflected power** needs a radio that reports it in watts (a Flex, the
  IC-7410). A Hermes-Lite 2 or ANAN shows its detector voltages instead.
- **Processor** is this app's use; 100 % is one core.

### Measured readings

These are refreshed ten times a second.

- **AGC gain** is the gain, in dB, the main receiver's AGC applied to the
  newest audio it produced: high on a quiet band, falling as a signal comes
  up. With AGC Off it is the fixed gain. FM does not go through the AGC, so
  the tile says "Not used in this mode"; while transmitting it says "Paused
  while transmitting".
- **IQ peak** is the largest sample in the stream the radio sends (or a
  recording replays) in the last tenth of a second, against digital full
  scale (0 dBFS). On a radio that sends a tuned slice of its converter's
  output (a Hermes-Lite 2, an ANAN, a Flex) this is the level in that slice,
  after the radio's own filtering, not the level at the converter: a strong
  signal outside the slice does not show here. Use ADC overload for that.
- **ADC peak** is the largest raw converter sample, against full scale, on
  radios that send the bandscope stream (the Protocol 2 radios whose
  Bandscope window works). The radio sends that stream only while the
  Bandscope window is open, so with it closed the tile says so. It is the
  stream's one converter; a second ADC is not read. On every other radio the
  tile says "Not available on this radio".
- **Audio output** is the level (RMS, over the last tenth of a second) of
  the 12 kHz audio mix the app sends to the speakers and to stream
  listeners, after the volume control, against digital full scale. It is
  the level in the app, not the level your Mac's output or amplifier is set
  to.
- **Radio supply voltage** is shown only where the radio's telemetry
  carries it. Today no radio supplies it, so every radio says "Not
  available on this radio": the Hermes-Lite 2 does not report it, the ANAN's
  status bytes for it have not been checked against a meter, and the
  FlexRadio `+13.8A` meter reading is written but held back until it has
  been tried on a FLEX (branch `stage/749-flex-supply-meter`).

The three dBFS readings use the same scale as the console's level meter
(-100 to 0 dBFS, red from -3).

## When there is no reading

A reading with no source never shows a number. It says why:

| On the tile | Meaning |
| --- | --- |
| Not available on this radio | The connected radio does not report it. No scale is drawn. |
| No station device reports this | No amplifier or tuner is set up in Station Devices. |
| Not reported by this device | The station device is connected but does not report this figure. |
| Not known to this version | The layout came from a later version with a reading this one does not have. The tile is kept so the layout survives a round trip. |
| No radio connected | Connect a radio (or replay a recording, for the receive readings). |
| Shown while transmitting | Forward power, reflected power and SWR read only while the transmitter is keyed. |
| Shown while armed | Mic level, ALC, compression and talk power read only while armed. |
| Too low to trust | PA current below the floor the radio's reading can be trusted at. |
| Measuring / Waiting for a reading | The figure has not arrived yet. |
| Paused while transmitting | AGC gain is a receive figure. |
| Not used in this mode | AGC gain in FM, which does not go through the AGC. |
| Shown while the Bandscope window is open | ADC peak needs the bandscope stream, which the radio sends only then. |

## Saving, backup and restore

Layouts, and each window's layout choice and name, are kept in the app's
preferences (`meterPanels.v1`) and are part of
**File → Export Settings** under *Workspaces and console layouts*. On import,
a layout library that is damaged, larger than a library can be, or written
by a later version is not restored and your own layouts stay; a readable one
is cut to the limits above before it is stored. A layout holds reading names
and styles only, so a restore cannot switch anything on.

If the saved layouts cannot be read when the app starts, they are left
exactly as they are, the window shows the built-in layouts and editing is
off, so a newer version's layouts are not overwritten by an older one.

Layouts saved by 2026.1222_001 are read as they are and, until a second
window chooses a layout or a window is named, written back unchanged. The
format version is still 1: an earlier build opens a library saved by this
one and ignores the window entries.

## Cost

One loop ticks every open Meter Panel window 30 times a second: it copies
the app's values once on the main thread, moves the pointers and redraws
only the tiles whose picture changed. There is no timer per window or per
tile. A panel of steady readings redraws nothing; with four windows of 36
readings each, a tick is measured by a package test
(`testUpdatePathStaysCheapWithEveryWindowFull`) and must stay under a tenth
of its 33 ms period. Closing the last window stops the loop.

The measured readings cost the receive threads this, and no more:

- AGC gain: one value stored after each audio block, always.
- IQ peak: two passes over each IQ block (one per half), only while a tile
  on an open window shows IQ peak.
- Audio output: one pass over each audio block, only while a tile shows it.
- ADC peak: one pass over each 16,384-sample bandscope frame, only while
  the Bandscope window has that stream running.

Each of these hands its figure over through a lock it never waits for: if
the panel is reading at that instant, that block's figure is dropped.

## Not built yet

- more than four windows, and remembering a panel per display;
- LED (condition) tiles, text and button tiles;
- per-tile ranges, colour zones and receive-only / transmit-only tiles;
- ADC peak for a second converter, and supply voltage on radios other than
  a FlexRadio;
- layout files to export and import on their own (the settings backup
  carries them);
- sharing one registry of readings with MQTT and the Control API.

## For a screen check

`HERMITSDR_OPEN_WINDOWS=meter-panels` opens the window a few seconds after a
Debug launch; with `HERMITSDR_DEMO=1` the receive readings move, and
`HERMITSDR_FAKE_TELEMETRY="temp=52;current=1.8;model=hl2"` gives the PA
readings a sample.
