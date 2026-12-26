# Nav Beacon Monitor

*Decode ▸ VHF, Space & Utility ▸ Nav Beacon Monitor.* Issue #592. Receive only.

**The readings are RF measurements for listening and study. They are not
for navigation.** The window says the same. A software receiver with an
unknown antenna, unknown reflections and no calibration cannot stand in
for certified equipment, and nothing here has been checked against it.

**State of testing.** Every figure has been tested on signals generated
inside the test suite, with known radials, depths, noise and tuning
error. It has not been tried against a real VOR or a real localizer. The
generator and the receiver were written from the same reading of the
public signal description (ICAO Annex 10, Volume I), so the tests cannot
catch a mistake in that reading. Until someone compares it with a beacon
whose position is known, treat the radial and the sign of the DDM as
unproven.

## What it measures

A VOR and an ILS localizer are amplitude-modulated carriers between 108
and 118 MHz. The information is in low tones on the carrier, not in
anything you would listen to.

**VOR (108.00–117.95 MHz).** The station sends two 30 Hz signals. One is
30 Hz amplitude modulation of the carrier. The other is 30 Hz frequency
modulation of a 9960 Hz sub-carrier, which swings 480 Hz either way. The
phase between the two depends on the direction from the station to the
receiver. The window shows:

- the **radial**: the magnetic bearing from the station, 000.0° to
  359.9°, as the signal gives it;
- **Scatter**: how much the last few readings differ;
- **Quality**: the weaker of the two 30 Hz signals against the noise
  beside it, in dB (in the 1.5 Hz the one-second measurement resolves);
- the depth of the 30 Hz amplitude modulation and of the sub-carrier (a
  VOR sends about 30 % each), the sub-carrier's frequency and its swing;
- the carrier's offset from the dial and its level.

**Localizer (108.10–111.95 MHz).** The carrier has a 90 Hz tone and a
150 Hz tone. On the runway's extended centre line the two are equally
deep (20 % each); to one side the 90 Hz tone is deeper and to the other
the 150 Hz tone. The window shows:

- **DDM**, the difference in depth of modulation, as a number from 0
  (0.155 is the full-scale deflection of an aircraft indicator);
- which tone is the stronger, or **Balanced** when the difference is
  under 0.005;
- the two depths, their sum and the quality figure.

Annex 10 has the 150 Hz tone the stronger on the right of the course as
seen from an aircraft on approach, and the 90 Hz tone on the left.

**Ident.** Both send a station ident in Morse on a 1020 Hz tone, several
times a minute: three letters for a VOR, four beginning with I for a
localizer. The window shows it once a whole group has been read, and
marks it "read once" until the same group has been read again. A voice
broadcast on the same carrier can stop the ident from being read.

Between 108.00 and 111.95 MHz the two kinds of station share the band:
channels whose 100 kHz digit is odd (108.10, 108.15, 108.30 …) are
localizers and the others are VORs. The line above the reading says what
the dial's channel is assigned to.

## Using it on a live signal

1. Tune a radio that covers 108–118 MHz to the beacon. Only the dial
   frequency matters: the measurement is taken from the sampled span
   itself, before the audio filter, the AGC and the squelch, so the mode
   and filter chosen for the speaker make no difference.
2. The span must be sampled at 48 kHz or more and must hold the dial
   frequency and 20 kHz either side of it. If the dial is near the edge
   of the span, recentre.
3. Open **Decode ▸ VHF, Space & Utility ▸ Nav Beacon Monitor**, choose **VOR** or **Localizer**
   and turn **Measure** on. The switch is off again at the next launch.

A reading appears about a second later and is renewed every half second.
The large figure is the average of up to three seconds of readings.

The tuning does not have to be exact. The measurement works on the
strength of the carrier, not its phase, so an error of a kilohertz or two
does no harm. The carrier's offset from the dial is shown; beyond 5 kHz
no figure is given.

Replaying an IQ recording through the receiver works the same way as a
radio.

## Measuring a recording

**Open Recording…** takes a HermitSDR IQ recording (`.hiq`). Enter the
beacon's frequency in MHz (the box starts at the centre of the
recording) and press **Measure Recording**. The whole file is run through
the measurement chosen at the top of the window and the result is one
summary: the average radial or DDM, its scatter, how many of the readings
were valid, the quality, the carrier offset and the ident. Nothing is
played and the radio is not touched. The same limits apply: 48 kHz or
more, and the beacon's frequency with 20 kHz either side inside the
recorded span.

**Decode a Recording** gives the same summary: choose **Nav Beacon (VOR /
Localizer)** and set the dial to the beacon's carrier at the radio (behind
a transverter, the IF). The channel plan decides whether that frequency is
a VOR or a localizer, so there is nothing else to choose.

## When no figure is shown

The window shows **No valid signal** and the reason, and never a number,
when:

- a needed tone is less than 12 dB above the noise beside it;
- the carrier is more than 5 kHz from the dial;
- VOR: the 30 Hz depth or the sub-carrier depth is outside 5–60 %, the
  sub-carrier is more than 200 Hz from 9960 Hz, or its swing is outside
  300–660 Hz;
- localizer: only one of the two tones is found, or the two depths add
  up to less than 10 % or more than 95 %.

These limits are wide on purpose: they tell a beacon from noise or from
some other signal. They do not say the beacon is within its own
tolerances.

## What the radial is, exactly

The radial shown is the phase of the 30 Hz frequency modulation of the
sub-carrier minus the phase of the 30 Hz amplitude modulation, 0° when
the peak of the amplitude modulation coincides with the highest
sub-carrier frequency. This is how a conventional VOR receiver reads the
signal, and it is the bearing from the station to the receiver.

A Doppler VOR swaps the two signals (its amplitude modulation is the
reference) and turns its pattern the other way, so that the same receiver
reads the same bearing. HermitSDR does nothing different for a Doppler
station and does not tell the two kinds apart.

## Limits

- Not tested on a real beacon (see the top of this page).
- No calibration. Reflections from terrain and buildings move a VOR
  radial by degrees and a localizer's DDM by a great deal; a receiver on
  the ground, where these signals are not meant to be used, sees the
  worst of it.
- A weak signal reads less deep than it is, because the measurement
  works on the carrier's strength with the noise added to it.
- The ident decoder expects machine-sent Morse between about 5 and
  20 words a minute.
- The glide path (329–335 MHz), marker beacons and DME are not measured.
- Through a transverter the dial frequency on the air is used to check
  the band.

For a screen check without the pointer, a Debug build opens the window
with `HERMITSDR_OPEN_WINDOWS=nav-beacon`.
