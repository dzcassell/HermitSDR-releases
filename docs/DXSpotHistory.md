# DX Spot History

Open **Log → DX & Activations → DX Spot History**. The window lists every DX cluster spot
HermitSDR has received since it was started, well beyond what the DX Cluster window shows (its
live list keeps the 300 newest spots for 15 minutes and replaces an older spot of the same
station on the same frequency).

Nothing is switched on here. Spots arrive from the nodes enabled in **Log → DX & Activations →
DX Cluster**; a logging program that places spots over TCI is recorded too.

## What is kept, and for how long

- **This session only.** The history lives in memory. Nothing is written to disk, and the
  window starts empty each time HermitSDR is launched. Export a CSV to keep a session.
- **Up to 50,000 spots.** After that the oldest spot is dropped for each new one, and the status
  line under the table says how many have gone. A full history takes about 9 MB of memory
  (25 MB at the very most: over-long text from a node is cut to 120 characters for a comment
  and 24 for a call).
- **Every report is its own row.** If six skimmers hear the same station, there are six rows.
- Switching every cluster off empties the live list but not the history. **Clear History…**
  empties it, after a confirmation; the live list, the waterfall labels and the log are not
  touched.

## Finding spots

| Control | What it does |
|---|---|
| Callsign | Shows only spots whose DX call matches the typed text. Capitals do not matter. |
| Call contains / Call starts with | Whether the text may sit anywhere in the call (`JA1` finds `VK9/JA1XYZ`) or must begin it (a prefix search). |
| Also search spotters | Also shows spots *reported by* a matching station. Off by default. |
| Any time … Last 24 hours | Shows spots received within that time before now. |
| All bands / a band | One amateur band, 160 m to 70 cm. Spots outside the amateur bands appear only under All bands. |
| All modes / CW / Phone / Digital | The same judgement as the DX Cluster window's mode filter: the mode word in the comment, otherwise an FT8 / FT4 channel is digital and the band plan splits CW from phone. |
| Show All | Empties the search and resets the three filters. |

Click a column heading to sort by it; click again to reverse. The table shows at most the 2,000
newest matching spots, and says so when more match. Narrow the filters to see older ones;
the export is not limited.

The window refreshes once a second while it is open. While it is closed, recording a spot costs
one small write and redraws nothing.

## Tuning

Double-click a row, or right-click it and choose **Tune to This Spot**. VFO A goes to the spot's
frequency and the mode its comment or the band plan implies, exactly as for a row in the DX
Cluster window; with a transverter selected the frequency is mapped to the radio's IF and refused
if it is out of range. Nothing transmits.

## CSV export

**Export CSV…** saves every spot that passes the current filters (not only the 2,000 shown), in
the table's sort order. The file is UTF-8 with CRLF line ends and one header row:

```
time_utc,frequency_khz,dx_call,spotter,band,mode,comment,grid,node
2026-11-30T18:23:05Z,14025.0,JA1NUT,W3LPL,20m,CW,CW 25 wpm,PM95,dxc.example.org:7300
```

- `time_utc` is when HermitSDR received the spot, ISO 8601, UTC, whole seconds.
- `frequency_khz` is the spotted frequency in kHz with a decimal point, whatever the Mac's region.
- `mode` is `CW`, `Phone` or `Digital`; `band` is empty outside the amateur bands.
- Fields containing a comma, a quote or a line break are quoted, with quotes doubled (RFC 4180).
- Spot text comes from the network. A field that begins with `=`, `+`, `-` or `@` is written with
  a leading apostrophe (`'-12 dB`) so that a spreadsheet shows it as text instead of running it
  as a formula; control characters are removed.
- The file is written in one step: a failed export leaves an existing file as it was.
