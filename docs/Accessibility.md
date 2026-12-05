# Accessibility

What HermitSDR does for operators who use VoiceOver or who cannot rely on
colour. This is a first slice of issue #560. **None of it has been tried
with VoiceOver running or checked by a blind or low-vision operator yet**:
it is built from Apple's accessibility documentation and unit tests.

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

## Without colour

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

Increase Contrast also draws the band plan strip at full strength on a
near-black backing and makes the unlit divisions of bar meters easier to see.

Still colour-only, among others: the red scale numbers of bar meters, the
waterfall and panadapter themselves, and spot colours on the maps.

## Not done yet

See #560: adjustable custom controls and focus order, "next signal" and
"read the band" commands, more audible meters, a Morse option for readouts,
an interface scale and a high-contrast palette, and a guide written with
blind testers.
