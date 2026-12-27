# Radio Astronomy

*Decode ▸ Signal Analysis ▸ Radio Astronomy.* Issue #747. Receive only.

Neutral hydrogen in the Milky Way radiates at 1420.405751768 MHz, the
"21 cm line". A wide-band receiver, a low-noise amplifier, a filter and a
small dish or horn are enough to see it, and its Doppler shift shows how
fast the gas in each spiral arm is moving along your line of sight. The
same equipment, used as a power meter, shows the Sun, the Moon and the
plane of the Milky Way drifting through the antenna's beam.

This window has two instruments that read the samples the radio is already
delivering:

- a **spectrometer**, which averages the power spectrum of the sampled span
  for seconds to hours, removes the receiver's own passband shape with a
  reference spectrum you capture, and shows the result against radial
  velocity;
- a **total-power radiometer**, which charts the power in a band once a
  second or slower, with a hot / cold calibration that gives an estimated
  temperature scale.

It never tunes the radio and never changes its gain. You tune the span to
the line (or wherever you like) and set the gain yourself; the window
measures what arrives.

**State of testing.** Everything below has been tested on signals generated
inside the test suite: noise, tones, a weak line on a sloped passband, two
load levels. No hydrogen has been received with it, the author had no
1420 MHz feed, and the window has not been looked at on a screen by the
person who wrote it. The velocity correction is checked against a published
reference value. Read the first real spectra as an instrument still to be
checked, and compare a known direction (for example galactic longitude 80°
to 90° in the plane, where the line is strong) with a published survey
profile before trusting the numbers.

## What you need

- A receiver that covers 1420 MHz with a span of a megahertz or more: an
  Airspy R2 or Mini, or an RSP. One megahertz is 211 km/s; the hydrogen of
  the Milky Way lies within about ±150 km/s.
- A low-noise amplifier at the feed, a band filter, and a horn or a dish.
  The line is a few per cent to a few tens of per cent of the receiver's
  noise with a small antenna, so the first amplifier decides everything.
- **The receiver's automatic gain switched off.** A receiver that adjusts
  its own gain flattens exactly what these instruments measure. The window
  warns when it can tell that the Airspy's or the SDRplay's own AGC, or
  HermitSDR's Auto attenuation, is on. The audio AGC in the DSP panel does
  not matter: the samples are taken before any filter, demodulator or
  audio AGC.
- A steady gain and a warmed-up receiver. Gain drift between the "on" and
  the reference spectrum shows as a tilt or an offset of the trace.

The window also works on an IQ recording and in Demo Mode, which is how to
try it without a feed. It says when what it reads is a recording, and so do
the files it saves.

## Spectrometer

1. Tune the span so that the line is inside it. Putting the rest frequency
   a little off the centre keeps the line clear of the spike some receivers
   have at the centre of the span.
2. Choose **Integrate for** (10 s to 4 h) and **Bins** (256 to 8192).
3. Press **Integrate**. The trace builds up and the line under the buttons
   shows how much has been integrated, how many spectra that is, the bin
   width and the noise to expect. The integration ends by itself; **Stop**
   ends it early and keeps what there is.

### How the spectrum is made

The samples are cut into frames of as many samples as there are bins, each
frame starting half a frame after the one before. Each frame is weighted
with a Hann window and transformed, and the squared magnitudes are averaged
(Welch's method). The bins are `sample rate / bins` apart; because of the
window each one hears a band 1.5 bins wide. A bin's value is the power in
it, scaled so that the bins of white noise add up to its mean power. Levels
are in the unit the rest of the app uses for this radio (dBm where the
radio is calibrated, otherwise dB relative to full scale).

### Integration time and noise

For noise, the scatter of each bin about its true level falls with the
number of spectra averaged:

    scatter / level = sqrt(1.056 / N)

where N is the number of frames and 1.056 allows for neighbouring
half-overlapped Hann frames sharing some of their noise. This is the
radiometer equation, ΔT = T_sys / sqrt(B · t), written for one bin. Four
times the integration time halves the noise. The window shows the expected
figure as a percentage of the level; a line much smaller than that needs a
longer integration or fewer, wider bins.

### What stops or marks an integration

- **Overload.** While the radio's ADC overload flag is set, or the
  transmitter is on, the samples are left out. The result says how many
  seconds were left out and is marked, in the window and in the file.
- **A change of gain** (RF gain, attenuator, or a front-end gain the app
  reads) starts the integration again from nothing, and a note says when.
  Spectra taken at two gains cannot be averaged.
- **A change of the span** (its centre or its width) also starts it again.
- If this Mac cannot keep up, blocks of samples are skipped rather than
  delaying the radio; the window counts them. They only shorten the
  integration.

Gain changes are noticed about once a second, so up to a second of samples
at the old gain may be in the integration that is thrown away; none reach
the new one.

### Reference spectrum and baseline

The receiver's filters give the spectrum a shape many times larger than the
line. To remove it, take a second spectrum that has the same shape and no
line, and compare. **Use as Reference** keeps the spectrum on show for that.
You choose how to make it:

- **Pointed away** (position switching): move the antenna to a part of the
  sky with little hydrogen, or cover the feed, and integrate.
- **Span moved** (frequency switching): move the centre of the span by a
  few hundred kilohertz, so the line falls elsewhere in the span or outside
  it, and integrate. The window never moves the span itself.

Take the reference at the same gain, with the same number of bins and the
same span width, and integrate it at least as long as the spectrum it will
be compared with: the noise of the two adds.

The comparison is made bin by bin in the receiver's own passband, bin 1
with bin 1, whatever the span centres were, because the shape belongs to
the receiver and not to the sky. **Baseline** chooses how:

- **Divide by reference**: `on / off − 1`. This removes anything that
  multiplies the signal, which is what a passband shape does. Use this.
- **Subtract reference**: `(on − off) / median(off)`. This removes what is
  added to the signal, such as a spur or a centre spike, and leaves the
  passband's weighting on the line.
- **As received**: the spectrum in dB, shape and all.

Either comparison gives the amount over the reference as a fraction. The
window shows it in per cent with its median set to zero, because a small
change of gain between the two integrations moves the whole trace up or
down and says nothing about the sky. With a hot / cold calibration (below)
it is shown in kelvin instead:

    T = T_sys · (on − off) / off

where T_sys is the system temperature on the cold reference. That is the
standard position-switching equation; it is an estimate, as good as T_sys.

### Velocity

The bottom scale is frequency, or radial velocity by the radio definition

    v = c · (f₀ − f) / f₀

with f₀ the rest frequency (1420.405751768 MHz unless you change it) and
c = 299 792.458 km/s. Positive velocity is motion away from you, so the
velocity scale rises to the right and frequency falls. One kilohertz is
0.211 km/s at the hydrogen line.

**As measured, or in the local standard of rest.** What the antenna
measures includes your own motion: the Earth's rotation (up to 0.47 km/s),
its orbit (up to 30 km/s) and the Sun's motion among the nearby stars
(20 km/s). Published hydrogen profiles are given in the *local standard of
rest* (LSR), with those removed. If you enter where the antenna points
(azimuth and elevation, or galactic longitude and latitude) and the station
has a grid locator, the window adds the correction and says how large it
is:

    v_LSR = v_measured + (v_rotation + v_orbit + v_Sun) · ŝ

- ŝ is the unit vector towards where the antenna points;
- v_rotation = ω × r for the station, ω = 7.292115 × 10⁻⁵ rad/s;
- v_orbit is the Earth's velocity round the Sun, taken as minus the rate
  of change of the Sun's geocentric position (the low-accuracy solar
  theory of Meeus, *Astronomical Algorithms*, chapter 25, the same one
  Moon & Sun uses);
- v_Sun is the standard solar motion, 20 km/s towards right ascension 18 h,
  declination +30° at epoch 1900 (the "kinematic" LSR of radio astronomy),
  precessed to the date with Meeus chapter 21.

Azimuth and elevation are turned into right ascension and declination with
the local sidereal time; galactic coordinates with the J2000 pole
(192.85948°, +27.12825°, longitude of the celestial pole 122.93192°). The
correction is worked out for the middle of the integration. With an azimuth
and elevation the antenna sweeps across the sky as the Earth turns, so in a
long integration the correction changes a little from start to end (the
rotation part by under 0.5 km/s; the direction itself moves 15° an hour).

Left out: the Earth's motion about the centre of mass of the Earth and the
Moon and the Sun's about that of the solar system (about 0.013 km/s each),
nutation in the pointing, and atmospheric refraction. Against the published
reference value used in the tests (below) the result is within 0.01 km/s;
treat it as good to 0.1 km/s, a quarter of a bin at 2 MS/s and 1024 bins.

Without a pointing, or without a station locator, the velocities are **as
measured at the antenna (topocentric)**, and the window and the file say
so. They can then be up to about 50 km/s from the LSR.

**Strongest point** under the trace gives the frequency, velocity and value
of the highest bin on show. It is a reading aid, not a line fit.

## Total power

**Record Total Power** charts the mean power in a band against time. Leave
the antenna still and let the sky drift through the beam: the Sun gives a
hump as wide as the beam, the plane of the Milky Way a broad rise.

- **Every** sets how long each reading averages: 1, 2, 5, 10, 30 or 60 s.
- **Band centre from span centre** and **Band width** choose the part of
  the span that is added up. Width 0 uses the middle four fifths of the
  span, which avoids the roll-off at the edges. To measure the continuum
  and not the line, put the band beside the line.
- The chart holds 86,400 readings (a day at one a second). When it is
  full, recording stops and a note says so: save it and clear it.
- **Add Marker** notes the time with your text (when a source should
  transit, when you moved the antenna). A change of gain or of the span is
  marked by the window itself, and the reading at a gain change is marked.
- A reading that had samples left out for an overload is marked.
- **Scatter over the last minute** is the standard deviation of the last
  minute of readings in dB, a quick check of stability.

### Hot / cold calibration (Y factor)

Two readings on things of known temperature turn the power scale into an
estimated temperature scale.

1. Point the feed at something warm that fills its beam: an absorber over
   the feed, or the ground. Enter its temperature under **Hot, K** (about
   290 K) and press **Capture Hot**.
2. Point at cold sky away from the Milky Way and the Sun. Enter what you
   take the sky and spillover to be under **Cold, K** and press **Capture
   Cold**. This number is yours to choose: the sky itself is about 5 K at
   1420 MHz (the cosmic background plus the atmosphere and a little from
   the Galaxy), and a small dish adds ground spillover, often 10 to 50 K
   in all.

Each capture takes the mean of the last ten readings (marked ones left
out), so wait for ten readings on each reference before capturing. Then

    Y     = P_hot / P_cold
    T_rx  = (T_hot − Y · T_cold) / (Y − 1)        receiver temperature
    T_sys = T_rx + T_cold                         system temperature on the cold reference
    T_A   = T_cold + (P − P_cold) · (T_hot − T_cold) / (P_hot − P_cold)

Worked example: hot 290 K, cold 77 K (a liquid-nitrogen load) and a hot
reading twice the cold one (Y = 2, 3.01 dB) give
T_rx = (290 − 2 · 77) / (2 − 1) = 136 K and T_sys = 213 K.

With both readings the chart shows T_A, the temperature of whatever fills
the beam, and the spectrum shows kelvin. **These are estimates.** They
assume the receiver is linear, its gain did not move between the two
readings, both references filled the beam, and the two temperatures are
right; the cold one usually is not known to better than several kelvin, and
with a low-noise receiver that is most of the error. The window labels the
figures as estimates and refuses a pair that cannot be right (hot not
stronger than cold, or a receiver temperature below zero).

If the receiver's gain changes after the readings were taken they are no
longer used, and the window asks for both again.

With **Galactic coordinates** selected, enter the target longitude and
latitude and set the station grid. **Mark next transit** adds the next
upper meridian crossing in UTC. The estimate uses the grid centre and
mean sidereal time. A target that never rises there has no marker. Future
markers appear on the plot when the readings reach that time. They are
also included in the CSV. This does not point or move the antenna.

## Files

Choose **Save PNG** by the spectrum or total-power plot to save an image
in the exports folder. Use CSV for numerical data and observing metadata.

Both **Save CSV** buttons write to the exports folder (by default
`~/Documents/HermitSDR Recordings`, or the folder chosen for exports in
Settings ▸ File Save Locations,
[docs](FileSaveLocations.md#recordings-pictures-and-exports)).
Lines that begin with `#` say how the numbers were made; the first line
that does not is the column header.

`hermitsdr-radio-astronomy-spectrum_<UTC>.csv`, one line per bin:

| Column | Meaning |
|---|---|
| `frequency_hz` | Centre of the bin on the air |
| `velocity_km_s` | Radial velocity from the rest frequency; the header's `velocity_frame` says whether it is topocentric or LSR |
| `power_db` | Mean power in the bin, in the header's `level_unit` |
| `reference_db` | The reference in the same bin (empty without a usable reference) |
| `excess_fraction` | on / off − 1, or (on − off) / median(off), as chosen; not levelled |
| `kelvin_estimate` | `excess_fraction` × T_sys (empty without a calibration) |

The header gives the start and end in UTC, the seconds integrated, the
number of spectra, the seconds left out for an overload, the centre, sample
rate and bin width, the window, the rest frequency, the velocity frame and
correction, whether the source was the radio or a recording, the level unit
and offset, the station locator, the pointing, the Y-factor result and the
baseline method.

`hermitsdr-radio-astronomy-total-power_<UTC>.csv`, one line per reading and
one per marker, in time order: `time_utc`, `power_db`,
`antenna_kelvin_estimate`, `flag` (`flagged` for an overload or a gain
change), `marker`.

Only the settings are kept between launches. Spectra, the reference and the
readings last until HermitSDR closes or you clear them; save what you want
to keep. Nothing starts by itself at launch.

## Limits

- Integration: 10 s to 4 h. Bins: 256 to 8192.
- Chart: 86,400 readings and 200 markers.
- The worker may be at most half a second of samples behind; beyond that,
  blocks are skipped and counted.
- One spectrometer and one radiometer, both on the main receiver's span.

## Not in this version

- No fitted Gaussians, no survey profile overlaid for the pointed
  direction, no sky map.
- No rotator: the pointing is typed, and nothing reads or turns a rotator.
- Use Moon & Sun for moving targets and add a manual marker.
- The integration is not written to disk as it runs.
- No automatic frequency switching: the window never retunes.

## Sources

- Rest frequency: H. Hellwig et al., "Measurement of the unperturbed
  hydrogen hyperfine transition frequency", *IEEE Trans. Instrum. Meas.*
  IM-19 (1970); the value 1420.405751768 MHz as listed by NIST and NRAO.
- Averaged periodograms: P. D. Welch, "The use of fast Fourier transform
  for the estimation of power spectra", *IEEE Trans. Audio Electroacoust.*
  AU-15 (1967). Window noise bandwidth and overlap correlation: F. J.
  Harris, "On the use of windows for harmonic analysis with the discrete
  Fourier transform", *Proc. IEEE* 66 (1978).
- Radiometer equation, position and frequency switching, Y factor: J. D.
  Kraus, *Radio Astronomy*, 2nd ed. (1986), chapters 3 and 7; T. L. Wilson,
  K. Rohlfs, S. Hüttemeister, *Tools of Radio Astronomy*, chapters 4 and 8;
  NRAO, *Essential Radio Astronomy* (J. J. Condon, S. M. Ransom), sections
  3.6 and 7.
- Radio velocity definition and the kinematic local standard of rest
  (20 km/s towards 18 h, +30°, 1900): M. A. Gordon, "Computer programs for
  radio astronomy", in *Methods of Experimental Physics* 12 C (1976),
  section 6.1.5; quoted in the Astropy documentation of its `LSRK` frame.
  Its galactic components (10.27, 15.32, 7.74) km/s: M. J. Reid et al.,
  *Astrophysical Journal* 700 (2009) 137.
- Precession, sidereal time, the Sun's position: J. Meeus, *Astronomical
  Algorithms*, 2nd ed. (1998), chapters 12, 21, 22, 25; example 21.b is a
  test.
- Galactic pole (J2000): ESA, *The Hipparcos and Tycho Catalogues* (1997),
  volume 1, section 1.5.3.
- Earth's rotation rate: IERS Conventions (2010), table 1.1. Orbital speed
  at perihelion and aphelion (30.29 and 29.29 km/s, a test): NASA Earth
  Fact Sheet.
- Reference value for the velocity correction (a test): the Astropy
  documentation, "Radial Velocity Corrections": from Keck (19.8283° N,
  155.4783° W, 4160 m) at 2016-06-04 00:00 UTC towards right ascension
  4.88375°, declination +35.0436389°, heliocentric correction
  20.070039 km/s. HermitSDR's own arithmetic gives 20.065 km/s. Only the
  published number was used; no Astropy code was read or run.

No code from another program was used. The competitor feature named in the
issue was not installed, run or read.
