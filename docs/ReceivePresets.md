# Named receive DSP presets

Radio → Receive Presets… (also Receiver → DSP → Receive Presets…) saves and
recalls named DSP setups. This complements automatic per-radio profiles; it
does not replace them or frequency bookmarks.

Enter a unique name (1–80 characters), then Save current DSP as new preset.
Choose a saved preset to see every stored value before Recall…. The confirmation
uses the same preview. Rename uses the entered name; Remove retains the last
removed preset, including across restart, until Undo last removal or another
removal. Up to 64 presets are retained in `rxDSPPresets.v1`; corrupt, oversized
or unknown-schema data is preserved and the library becomes read-only.

Saved: filter width/shift, receive CW pitch, AGC speed/max gain/slope/hang and
Auto threshold intent/margin, NB method/level, SNB switch/level, exclusive NR
choice and controls, automatic notch, seven-band EQ curve/switch, CW APF
shape/width/gain and binaural switch/spread.

Mode and frequency are deliberately excluded. Recall adapts width and shift
to the current mode and reports the applied values. RF gain/attenuation, sample
rate, antennas, sub-receiver/diversity routing, output device, volume/mute,
manual transient notches, calibration, recordings, services and transmitter
settings are also excluded. Recall refuses while armed, keyed, tuning,
two-toning or RF-hot. It cannot initiate any transmission.

Version-1 payloads have validated types, bounded size/count and optional Auto
AGC fields. Fixture coverage proves current-mode adaptation, excluded-domain
preservation, names/duplicates, restart, remove/undo and corrupt-data retention.
Optional import/export is deferred; the first milestone is a local library.

## Receive profile slots

The same window carries eight fixed slots under the named presets:
**Audiophile, Rag Chew, Contest, DX, Digi, User 1, User 2 and User 3**. A
slot holds exactly what a named preset holds (the Saved list above) and
nothing else; it differs only in having a fixed name and place. Slots are
saved and loaded by hand and are independent of each other and of the named
presets. A mode change never loads or saves one.

- **Save current DSP in slot** stores the receive DSP settings in use. It
  asks first when the slot already holds a setup saved by hand.
- **Load…** shows the slot's values, then applies them the way Recall applies
  a preset: width and shift are fitted to the current mode, mode and
  frequency stay, and it is refused while armed, keyed, tuning, two-toning or
  RF-hot. It cannot initiate any transmission.
- **Reset to default…** discards what was saved by hand. The settings in use
  do not change.

A slot that was never saved, or was reset, holds its default setup: the
console's default receive DSP settings with a filter width and AGC speed to
suit the name. Audiophile 4.0 kHz / Slow; Rag Chew 2.7 kHz / Med; Contest
2.1 kHz / Fast; DX 2.4 kHz / Med with spectral noise reduction on; Digi
3.0 kHz / Fast; User 1–3 2.7 kHz / Med. These are HermitSDR's own starting
points, not values taken from another program.

Other ways to load a slot (saving and reset are in the window only):

- **Radio → Load Receive Profile** lists the eight slots and loads the one
  chosen at once, without the preview. A refusal appears as the console's
  notice.
- **Recall Receive Preset** in Shortcuts, AppleScript and `hermitsdr://`
  links ([Automation.md](Automation.md)) and the **Receive preset** field of
  a net ([NetScheduler.md](NetScheduler.md)) accept a slot's English name.
  Named presets come first: a slot is used only when no named preset matches
  the text, so automations written before the slots behave as they did.

Slots are kept with the named presets in `rxDSPPresets.v1`, so they are
shared by every radio, as the presets are. Only slots saved by hand are
stored: a library with none is not rewritten, and one written before the
slots opens with all eight at their defaults. If the library cannot be read
it becomes read-only and the slots cannot be loaded, saved or reset. A copy
of HermitSDR older than the slots does not know them and drops them if it
changes the preset library.

With **Receive settings follow the mode** on (next section), loading a slot
is one more change to the settings in use: it becomes the remembered setup of
the mode group you are in, and of no other group. Changing to another group
brings that group's own setup; coming back returns what the slot set. The
slot itself is a hand-saved copy and is not altered by later changes or by
mode changes. Tune step and squelch follow the mode but are not part of a
slot, so a Load leaves them as they are.

Tested with fixtures: save, load and reset, restart, a library without slots,
bounded reading of stored values, refusal while the transmitter is busy, the
names automation accepts, and the combination with settings that follow the
mode. The real console apply path is exercised by
`tools/radio-operating-profile-smoke.sh`. Not checked on a running console,
on screen or by ear.

## Receive settings that follow the mode

Settings → General → **Receive settings follow the mode** (off by default)
makes each mode group remember its own receive setup. With it off nothing
changes: one receive setup serves every mode, as before.

Mode groups are the ones the filter width memory already uses: USB/LSB, CW,
DIGU/DIGL, AM/SAM, DSB, FM, NFM and WFM. Each keeps:

- tune step (including Auto);
- AGC speed, maximum gain, slope, hang time and hang threshold, the fixed
  gain used with AGC off, and the Auto threshold switch and margin;
- noise blanker switch, method, level and lag, and the SNB switch and level;
- the noise reduction choice (off, spectral, RNNoise, adaptive or DeepFilter)
  with the spectral strength and the adaptive strength, floor, estimator and
  smoothing;
- automatic notch switch and speed;
- squelch switch and level;
- the receive equaliser switch and its seven-band curve.

Changing any of these updates the group you are in. Changing mode by any
route (mode buttons, band buttons and band stacks, bookmarks and memories,
spots, CAT, scanners, automation) files the setup in use under the group you
leave and brings back the setup of the group you enter. A group you have not
visited yet has no setup of its own, so it starts with the settings in use:
switching the option on never changes anything by itself.

Not covered, and never changed by a mode change: volume, mute, the audio
output device, RF gain and attenuation, voice squelch and the FM noise
squelch, overload mute, manual notches, the CW pitch, peak filter and
binaural settings, the SAM sideband, and everything on the transmit side
(transmit profile, microphone, drive, keying). Filter width and shift keep
their own per-mode memory, which works with the option on or off.

How it combines with the other memories:

- **Per-radio settings.** Connecting a radio loads that radio's receive
  settings first, exactly as before; they then count as the setup of the mode
  group the radio opens in. The other groups' setups are shared by all radios.
- **Receive presets.** Recalling a named preset changes the settings now and,
  like any other change, becomes the setup of the current mode group only. The
  next change to another group brings that group's own setup; coming back
  returns what the preset set.
- **Receive profile slots.** Loading one of the eight slots behaves the
  same way as recalling a named preset (see above).
- **Switching off** keeps the stored setups; switching on again resumes them.

If the mode changes while the transmitter is keyed or tuning, the new group's
setup is held back and applied at the first settings save after it stops.

Tested with a fixture console: a round trip through all eight groups including
a restart, the option off, first visits, mode changes arriving by band change
and memory recall, the hold during transmission, and bounded reading of
damaged stored data. Not checked on a running console or by ear.
