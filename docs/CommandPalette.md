# Command palette and text size

Two interface aids added together. Neither changes radio, decoder, network or
transmit behaviour.

## Command palette (⌘K)

**View › Command Palette…** or **⌘K** from any HermitSDR window opens a small
floating panel in the upper middle of the screen that holds the pointer. Type
a few letters, choose with **↑ ↓**, press **Return**. **Escape**, a choice, or
a click in any other window closes it.

What it finds:

| You type | You get |
| --- | --- |
| part of a tool's name or description (`dx`, `rdf`, `morse`, `ytb`) | matching tools, including a secondary **Hidden in Features · Enable & Open** result when a preset hides the tool |
| a setting or pane name | **Settings** opens to the matching section or decoder log |
| a bookmark name | tunes the receiver to the saved frequency and mode |
| a frequency, optionally with a mode (`27.385 lsb`, `14074`, `7200 khz usb`) | **Tune to …** as the first row |
| `mode` or a mode name | **Mode: USB**, **Mode: LSB**, … for the modes the current radio offers |
| `text` or `size` | **Text Size: Standard / Large / Extra Large** |
| `scale` or `zoom` | **Interface Scale: 100 % / 115 % / 130 % / 150 %**: text and controls together (see [Accessibility.md](Accessibility.md)) |
| `main`, `settings`, `recordings` | Show Main Window, Settings…, Show Recordings Folder |
| `restart`, `resync` or `reconnect` | **Restart Receive Stream**: the same as **Radio › Restart Receive Stream** (see [Menus.md](Menus.md)) |
| `notch` | **Add RF Notch at the Dial** and **Remove Nearest RF Notch**: one RF notch on, or the nearest one off, the tuned receive frequency; a notice says what was done (see [RFNotches.md](RFNotches.md)) |
| `on top`, `pin` or `float` | **Keep *window* on Top** for each open tool window, or **Stop Keeping *window* on Top** when it is already on (see Keep on Top below) |
| `clear peaks` or `peak hold` | **Clear Peak Trace**: restarts the peak-hold line on the spectrum, like the Clear Peaks button |

Use a row's star to pin it. With nothing typed, pinned favorites come first,
followed by your eight recent choices and the remaining commands. Open
windows show **OPEN** and active decoders and jobs show **RUNNING**. Choosing
an open tool focuses its existing window.

**Window → Active Windows** and the dock's window button open the switcher.
Select a window or running decoder to focus it, or bring the rack to the
front. **View → Console Layout Presets** can save open instrument windows and
their positions with a console layout. Recall fits those frames to the
available displays.

### Keep on Top

A tool window (a decoder, Digital Modes, JS8, the DX cluster and so on) can
be kept above the main window, so that clicking the console does not cover
it. The choice is made for each window, is off until you switch it on, and
is remembered for that window the next time it opens and after a restart.
Three ways to set it:

- **Window → Keep on Top** acts on the tool window that has the keyboard and
  shows a tick while it is on. It is greyed out for the main window.
- **Window → Active Windows** has a **Keep on Top** tick box beside each open
  window.
- The command palette lists **Keep *window* on Top** for each open tool
  window.

A window kept on top also stays above the windows of other apps on the same
desktop; it does not follow into another app's full-screen space. The main
window and the command palette are never kept on top by this setting. Receive
Workspaces save the choice with each window ([ReceiveWorkspaces.md](ReceiveWorkspaces.md)),
and a settings backup carries it in the *Workspaces and console layouts*
section ([SettingsBackup.md](SettingsBackup.md)). Console Layout Presets do not
save it.

The stored format and the rule for which windows qualify are in
`HermitSDR/App/ToolWindowOnTop.swift`, tested in
`Tests/DSPTests/ToolWindowOnTopTests.swift`; the window level is set in
`HermitSDR/App/ToolWindowOnTopCenter.swift`. How it looks and behaves on
screen has not been checked yet.

### How a frequency is read

- With a unit (`hz`, `khz`, `mhz`, attached or after a space) the unit decides.
- Without one: a number below 1000 is MHz (`14`, `27.385`, `0.518`); a whole
  number below 1 000 000 is kHz (`14074`, `7200`), as is a larger number with
  a decimal point (`7200.5`); a whole number from 1 000 000 up is Hz.
- A comma is accepted as the decimal separator (`14,074` is 14.074 MHz).
- The mode word must be one the radio offers now. `27.385 wfm` on a radio
  without WFM is not offered as a tune; it falls through to an ordinary search.
- Offered range is 10 kHz to 6 GHz. The radio still decides: if it refuses
  (nothing connected, out of the radio's range), the palette stays open and
  says so.

Tuning behaves like **Radio › Set Frequency…**: it is a deliberate
destination, so the dial lock lets it through, the band's remembered settings
are restored, the display recentres, and a mode you typed is then applied to
the new band.

### RDF Session rows (#730)

**RDF: Sample Here**, **Undo Last Bearing**, **Start or Stop Session**,
**Start a Bearings Session** and **Say Fix** are rows (search "rdf",
"bearing" or "say fix"). Typing `bearing 275`, `brg 090 magnetic` or
`bearing two seven five` puts **RDF: Save Bearing 275°** first; Return saves
that bearing in the RDF session at the GPS position. The word `bearing` or
`brg` must come first, so a bare number is still a frequency. Each row speaks
its result and shows it as a notice. The rows are hidden while the RDF
Session tool is hidden. See
[RDFSession.md](RDFSession.md#without-the-pointer-keys-pads-the-palette-and-the-assistant).

### What it will not do

Nothing in the palette arms, keys, tunes up or changes a transmitter setting.
Transmit tools appear because they are tool windows; choosing one opens the
window and nothing else, the same as its menu item.

Search and ranking are in `HermitSDR/App/CommandPalette.swift` and tested in
`Tests/DSPTests/CommandPaletteTests.swift` (including "every catalog feature
can be found by its title"). The window is
`HermitSDR/Views/CommandPaletteView.swift`.

## Text size

**Settings › Text size**, **View › Appearance › Text size**, or the palette.
Applies to every window immediately and is remembered.

| Setting | Type | Smallest type drawn |
| --- | --- | --- |
| Standard | as designed | as designed (7 pt exists) |
| Large | × 1.12 | 10 pt |
| Extra Large | × 1.25 | 11 pt |

Standard is exactly the layout the app has always had. At the larger sizes,
fixed label and value columns widen by the same factor so labels are not cut
off, the console's receiver and transmitter banks widen, and the Settings
pane widens. Row heights, window sizes, the frequency readout, meters, the
waterfall and its scales, and native menus do not change.

### Limits

- Windows do not grow on their own. A small tool window at Extra Large can
  wrap or truncate a line until you widen it.
- Checked by eye at all three sizes: main console, Settings, TX Controls, RDF
  Session, DX Cluster, Digital Modes, Features, the palette. The other tool
  windows compile against the same mechanism but were not each looked at.
- Text drawn by AppKit or a web view (menus, file panels, the manual's web
  content) follows the system, not this setting.

### How it works (for whoever edits the views next)

`HermitSDR/Views/ScaledFonts.swift` declares `Font.system(size:weight:design:)`
and the text styles (`.caption`, `.headline`, …) with the same signatures as
SwiftUI's. Inside the app the compiler prefers the app's declarations, so
existing and future `.font(.system(size: 10))` call sites scale without being
rewritten. At Standard each returns SwiftUI's own value
(`Font.SwiftUICore::system(…)` is how the file reaches the original).

The same file adds `frame(width:)` and `frame(minWidth:)` overloads that take
a number written in the source (`.frame(width: 62)`); a computed width still
resolves to SwiftUI's `frame` and is not scaled. Widths of 600 points or more
are left alone. For a named width that should follow the text, use
`.textScaled` (`.frame(width: labelWidth.textScaled)`).

Rules that follow from this:

- A font kept in a `static let` is built once and will not follow the
  setting. Use a computed `static var`.
- A smoke fixture that compiles `Views/Instrument.swift` must also compile
  `Views/ScaledFonts.swift` and `App/TextSize.swift`.
- The setting is `interface.textSize.v1` in the app's defaults
  (`standard`, `large`, `extraLarge`).

## Debug hooks

For a pointer-free interface check of a Debug build:

- `HERMITSDR_OPEN_WINDOWS="command-palette,settings,dxcluster"` opens the
  named scenes four seconds after the main window mounts.
- `HERMITSDR_PALETTE_QUERY="dx"` pre-fills the palette;
  `HERMITSDR_PALETTE_RUN=1` runs its first result two seconds later.
