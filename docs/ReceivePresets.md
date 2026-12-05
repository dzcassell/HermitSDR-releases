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
- **Switching off** keeps the stored setups; switching on again resumes them.

If the mode changes while the transmitter is keyed or tuning, the new group's
setup is held back and applied at the first settings save after it stops.

Tested with a fixture console: a round trip through all eight groups including
a restart, the option off, first visits, mode changes arriving by band change
and memory recall, the hold during transmission, and bounded reading of
damaged stored data. Not checked on a running console or by ear.
