# Band plan strip

A thin coloured strip above the panadapter's frequency scale shows what each
part of the band is used for. It is a display aid only. It never changes what
the transmitter may do: your licence and **Settings › TX operating policy**
decide that.

## What you see

| Colour | Meaning |
| --- | --- |
| Light blue | CW |
| Green | Data and narrow modes (RTTY, FT8, PSK …); in the US plan, the CW/data segments |
| Orange | Phone and "all modes" segments |
| Red-orange | Beacons (International Beacon Project and beacon segments) |
| Pink | Satellite |
| Yellow | Broadcast bands (long, medium and short wave) |
| Grey | Guard band |
| White (thin line above the strip) | Your own segments from the local file |

- **Band edges** are dashed vertical lines with the band name. While an edge
  is on screen, the part of the spectrum outside the amateur band has a faint
  grey wash.
- **Pointer readout.** Move the pointer over the panadapter: a line above the
  strip names the segment under it, its limits, the maximum bandwidth the plan
  gives, the US licence classes (US plan), the plan's note, and any local
  segment there. If TX policy enforcement is Warn or Inhibit, the line ends
  with the policy's verdict for that frequency.
- **Contest note.** When the [Contest Calendar](ContestCalendar.md) lists a contest
  running now that matches the band and the kind of segment under the
  pointer — a CW contest over a CW segment, phone over phone, RTTY or other
  digital over a data segment — the readout adds "Contest now: name (until
  hh:mm UTC)". A contest that names no bands is taken to mean 160, 80, 40,
  20, 15 and 10 m. Nothing is shown from a calendar older than 35 days, and
  the calendar is whatever you imported: nothing is fetched for this.
- **Spot frequencies.** Small ticks mark FT8, FT4, WSPR, JS8, SSTV and QRP
  frequencies. Click a tick or its label to tune there in its usual mode (USB for the
  digital modes, LSB or USB for SSTV and QRP SSB, CW for QRP CW). When labels
  would overlap, only the first is shown; the other ticks still tune when
  clicked, and the pointer readout names the one under the pointer.
- **VoiceOver** reads the segment under the VFO as "Band plan at the VFO".
  **Speak full status** adds "in the CW segment" (or data, phone, beacon,
  satellite, a broadcast band) after the frequency.

## Other windows

The same strip is drawn in three more places. Each follows its own window's
frequency span, and all of them obey the one **Band plan strip** switch, the
plan, the licence-class dimming and the broadcast-band option described
below; there is no separate setting per window.

- **Sub Receiver (VFO B)** — just above the frequency scale, with
  spot-frequency ticks and labels.
- **Independent Receiver** windows — along the foot of the spectrum, across
  that receiver's 48 kHz.
- **Bandscope** — above the scale, across the whole 0–61.44 MHz panorama.
  Spot ticks are left out there: at that span they would merge into a bar.

In these windows the strip is a picture only. It never takes a click, so
there is no click-to-tune on the ticks, no pointer readout, and no band-edge
lines or out-of-band shading over the trace. With Differentiate Without
Colour or Increase Contrast on, the segment letters appear here too where a
segment is wide enough to hold them.

## Settings

Open the **Display** button (waveform with magnifying glass) in the control
bar. The strip is **on** by default.

- **Band plan strip** — the whole overlay on or off. The same switch is in
  the menu bar as **View › Band Plan Strip**, and a Control API client can
  read it (state key `bandPlanStrip`) and set it (`setBandPlanStrip`, see
  [ControlAPI.md](ControlAPI.md)). A Stream Deck key or MIDI pad can carry
  it too (**Band plan strip**, Display group; the key lights while the strip
  is shown). The other options below are in the popover only.
- **Plan** — `Auto`, `US`, `R1`, `R2`, `R3`. Auto follows the region in
  Settings › TX operating policy: an IARU region selects that region's plan;
  Unspecified or Custom selects the US licence-class table.
- **My class** (US plan) — `T`, `G`, `A` or `E` dims the segments that class
  may not use. Technician CW-only privileges on 80, 40 and 15 m stay lit; the
  pointer readout carries the "CW only" note.
- **Spot frequencies** and **Shortwave broadcast bands** — each on or off.

The Features window lists it as **Band Plan Strip**.

## Your own segments

Click **Edit…** in the Display popover. HermitSDR creates an example
`BandPlan.json` in its Application Support folder and shows it in Finder. Edit
it with any text editor:

```json
{
  "segments": [
    { "name": "Club net", "lowerKHz": 7185, "upperKHz": 7195,
      "kind": "phone", "note": "Sundays 14:00 UTC", "maxBandwidthHz": 2700 },
    { "name": "60 m channel 3", "lowerKHz": 5357.0, "upperKHz": 5359.8 }
  ],
  "spots": [
    { "label": "NET", "kHz": 3760, "mode": "LSB", "note": "County net" }
  ]
}
```

- A segment needs `name`, `lowerKHz` and `upperKHz`. `kind` is optional: `cw`,
  `data`, `phone`, `beacon`, `satellite`, `broadcast` or `local` (the default).
  `note` and `maxBandwidthHz` are optional.
- A spot needs `label` (up to 8 characters) and `kHz`. `mode` is optional:
  `USB` (default), `LSB`, `CW`, `AM`, `SAM`, `FM` or `NFM`.
- A saved change appears within two seconds. No restart is needed.
- If the file has a mistake, nothing from it is drawn and the Display popover
  shows the problem with its line number, for example
  `line 5: invalid range: "upperKHz" (7100) must be greater than "lowerKHz" (7200)`.
  Fix the line and save again.
- The file is plain JSON: no comments and no trailing commas. Frequencies are
  the RF you see on the dial.

## Where the bundled plans come from

| Plan | Source | Bands |
| --- | --- | --- |
| US | FCC Part 97 licence-class segments (the same table Ask The Crab uses) | 160 m – 70 cm |
| R1 | IARU Region 1 HF Band Plan, effective 16 October 2020 (plus 2 m and 70 cm) | 160 m – 10 m, 2 m, 70 cm, including 60 m |
| R2 | IARU Region 2 Band Plan, September 2020 (plus 2 m and 70 cm) | 160 m – 10 m, 2 m, 70 cm, including 60 m |
| R3 | IARU Region 3 Band Plan, R3-004 rev. 2, November 2024 (plus 2 m and 70 cm) | 160 m – 10 m, 2 m, 70 cm, including 60 m |
| Broadcast | ITU broadcasting allocations for the plan's region | Long wave (Region 1), medium wave, 120 m – 11 m |
| QO-100 | AMSAT-DL QO-100 NB Transponder Bandplan and Operating Guidelines, read 2026-11-27 (#483; shown in every plan, see `ReferenceBeaconLock.md`) | Narrowband transponder downlink, 10489.500 – 10490.000 MHz |

The IARU plans are voluntary and national rules differ; check your own licence
conditions. Not bundled: the 2200 m and 630 m bands, 6 m for the IARU plans,
bands above 70 cm other than the QO-100 downlink, and national plans other
than the US.

Three places where the published Region 3 tables contradict themselves are
drawn as follows:

- 30 m: the table starts at 10110 kHz, but the allocation starts at 10100 kHz.
  The strip draws CW from 10100 kHz.
- 20 m: the rows 14070–14110 and 14100–14112 kHz overlap. The strip draws
  narrowband modes to 14099.5 kHz, the beacon guard 14099.5–14100.5 kHz, then
  the mixed segment to 14112 kHz.
- 10 m: the rows 29510–29590 and 29520–29620 kHz overlap. The strip draws one
  FM segment 29510–29700 kHz.

Two overlapping rows in the Region 1 and Region 2 80 m tables (the automatic
data station sub-segment at 3600 kHz) are drawn as their own sub-segment with
both notes.

Spot frequencies are the WSJT-X defaults (FT8, FT4, WSPR), the JS8Call
defaults (JS8) and the image and QRP centres of activity each plan lists (ARRL
conventions for the US plan).

## Notes

- A boundary between two segments belongs to the upper one. A band's top edge
  belongs to the band, the same rule the TX operating policy uses for its
  ranges, so the strip, Ask The Crab's band-plan answer and the policy agree
  on every frequency.
- With a transverter, the strip follows the RF on the dial. With an inverting
  transverter the frequency axis runs high to low, and the strip is drawn
  mirrored to match.
- The strip is laid out again only when you tune, zoom, resize or change a
  setting; it adds nothing to the per-frame drawing.
- The US plan shows no maximum bandwidth. Its table is the licence-class
  table Ask The Crab uses, which lists segments, modes and classes but no
  bandwidth, so the readout has nothing to quote; the IARU plans carry the
  figure from their published tables.
- Nothing is downloaded and no service is contacted.

## Verification

- **Tables, lookup and geometry (`BandPlanOverlayTests`):** every plan's segments, the shared lookup, the strip's rectangles, band edges, shading and ticks.
- **Golden images (`BandPlanStripGoldenTests`):** six pictures of the strip in `Tests/DSPTests/Fixtures/BandPlanStrip` — 20 m in the US plan dimmed for a General, the same with Differentiate Without Colour, the bottom edge of 40 m in Region 1, 40 m in Region 1 against Region 2, and 20 m in Region 3 on the Light palette with Increase Contrast, a mirrored axis and an operator-file segment. They pin every rectangle the strip fills (wash, backing, segments, dashed band-edge lines, spot ticks, kind dividers, letter plates), which the overlay takes from the same list the test paints. A pixel may differ from its fixture by one count per channel. Not in the pictures: any text (band names, segment letters, spot labels, the pointer readout), the rounded corners of the letter plates, and SwiftUI's own drawing; the overlay view is compiled only by the app. To regenerate after an intended change, run `HERMITSDR_RECORD_BANDPLAN_GOLDENS=1 python3 tools/swiftpm.py test --filter BandPlanStripGoldenTests`, then look at each changed image before committing it.
