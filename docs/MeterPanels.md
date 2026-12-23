# Meter Panels

**Station → Meter Panels** (#749) is a window of readings you choose, each
drawn the way you want it, arranged in a grid and saved under a name. Use it
on a second display, or to keep the few figures a session needs side by side
instead of opening the Multimeter, Performance and Network Statistics
windows for one number each.

This is the first milestone. The window is display only: nothing in it keys
the transmitter, changes its power or changes any setting.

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
  Control-clicking (or right-clicking) a reading, with Edit on or off.
  Nothing needs a drag, so the keyboard and VoiceOver can do all of it.
- **Columns** (1 to 6) and **Size** (Small, Medium, Large) set the grid for
  the whole layout. The grid fills row by row. Left and right move a reading
  one place in that order; up and down keep its column.
- Type a name, then **Save as New** keeps a copy of the layout on show,
  **New Empty** starts from nothing and **Rename** renames the one on show.
  **Delete…** asks first. **Restore Built-in Layouts** puts the three
  built-in layouts back as they shipped and keeps the ones you made.

A library holds up to 24 layouts of up to 36 readings each.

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

Every figure is one the app already shows somewhere else. Nothing new is
measured for this window.

| Group | Readings |
| --- | --- |
| Receive | S-meter, Signal dBm, Receive level (dBFS), Noise floor, Signal to noise, ADC overload, Attenuator, AF gain |
| Station health | PA temperature, PA current, Amplifier power, Amplifier SWR, Amplifier temperature, Supply voltage, Supply current, Processor, Graphics, Frame time, Sequence errors, Missing packets, Kp index, Solar flux |
| Transmit monitor (display only) | Forward power, Reflected power, SWR, Forward detector, Reverse detector, Mic level, ALC, Compression, Talk power |

Things to know about them:

- **Noise floor** and **Signal to noise** are estimates from the panadapter
  row, scaled to the receive filter, the same figure as the console's Floor
  dial. They pause while transmitting or while the ADC is overloaded.
- **Supply voltage**, **Supply current** and the **Amplifier** readings come
  from the first enabled amplifier or tuner in Station Devices that reports
  them (the KPA500 reports its supply). No radio reports its own supply
  voltage to the app.
- **Reflected power** needs a radio that reports it in watts (a Flex, the
  IC-7410). A Hermes-Lite 2 or ANAN shows its detector voltages instead.
- **Processor** is this app's use; 100 % is one core.
- The app has no **AGC gain**, **ADC peak** or **speaker level** figure, so
  none is offered. ADC overload shows the radio's own flag.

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

## Saving, backup and restore

Layouts are kept in the app's preferences (`meterPanels.v1`) and are part of
**File → Export Settings** under *Workspaces and console layouts*. On import,
a layout library that is damaged, larger than a library can be, or written
by a later version is not restored and your own layouts stay; a readable one
is cut to the limits above before it is stored. A layout holds reading names
and styles only, so a restore cannot switch anything on.

If the saved layouts cannot be read when the app starts, they are left
exactly as they are, the window shows the built-in layouts and editing is
off, so a newer version's layouts are not overwritten by an older one.

## Cost

One task ticks the whole window 30 times a second while it is open: it
copies published values on the main thread, moves the pointers and redraws
only the tiles whose picture changed. A panel of steady readings redraws
nothing. Nothing is added to the DSP or network threads. Closing the window
stops the tick.

## Not in this milestone

- more than one Meter Panels window, and remembering a panel per display;
- LED (condition) tiles, text and button tiles;
- per-tile ranges, colour zones and receive-only / transmit-only tiles;
- drag to rearrange (the buttons and the context menu do the same);
- layout files to export and import on their own (the settings backup
  carries them);
- sharing one registry of readings with MQTT and the Control API.

## For a screen check

`HERMITSDR_OPEN_WINDOWS=meter-panels` opens the window a few seconds after a
Debug launch; with `HERMITSDR_DEMO=1` the receive readings move, and
`HERMITSDR_FAKE_TELEMETRY="temp=52;current=1.8;model=hl2"` gives the PA
readings a sample.
