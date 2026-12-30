# Moon & Sun

Open **Radio → Schedules & Guides → Moon & Sun**. The window shows where the Moon and the Sun are
from your station, when they next rise and set, and, for listening to signals
reflected from the Moon (Earth–Moon–Earth, EME), the Doppler shift and echo
delay for the frequency on the dial.

The sky view uses the grid locator in **Settings → Station** and the dial
frequency. **Sun noise** uses receive channel power and, optionally, the solar
flux already fetched by the app. The window never retunes the receiver,
changes its gain, moves a rotator or transmits.

## Sun noise, Y-factor and antenna G/T

Expand **Sun noise** at the top of the window. The antenna is pointed by
hand. You can take the measurements without a grid locator.

1. Use a live receiver. Choose a wide, interference-free channel inside the
   sampled span. Fix the RF gain and turn off hardware AGC and Auto
   attenuation. Avoid overload. The audio AGC is downstream of this reading.
2. With the Sun preferably above 30°, aim at quiet sky well clear of the
   Sun and ground, at about the same elevation as the Sun. Let the antenna
   settle and press **1. Cold (sky)**. Hold still for one second.
3. Centre the Sun in the beam, let the antenna settle and press **2. Hot
   (Sun)**. Keep the same gain, antenna, tuning and bandwidth. A new Cold
   reading clears Hot. The two powers give the noise rise in dB and the
   linear power ratio Y. If Hot does not exceed Cold, check the pointing,
   interference and gain before repeating.
4. For G/T enter a current solar flux density in solar flux units (sfu) at
   the indicated RF. A decimal point or comma works. **Use F10.7** copies
   the app’s [NOAA noon observation](https://www.spaceweather.gov/phenomena/f107-cm-radio-emissions)
   when it is at most 48 hours old. This is the flux at **2800 MHz**.
   There is no scaling to other bands. Using it elsewhere can give a large
   error. Replace it with an observation for your band. A later refresh
   never overwrites the field.

Each button averages fresh, linear FFT powers for one second and uses the
panadapter’s channel-power integral over the filter width, centred on the
receive frequency including RIT. It ignores markers and display averaging.
The levels are in dBm or dBFS, with the same reference for both readings.
Only their difference matters. A completed pair keeps its original RF
even after tuning. **Reset** clears both readings and the flux. These
values are not saved in preferences.

The [2010 ARRL Handbook, chapter 30, “System Evaluation”, equations 12 and 13](https://w4hhh.org/wp-content/uploads/2022/09/EME-2010.pdf#page=18)
gives the single-polarisation estimate for an unpolarised Sun small
compared with the antenna beam. With the hot and cold levels in dB,
`Y = 10^((hot − cold) / 10)`. Antenna gain divided by cold-sky system
temperature in dB/K is `10 log₁₀(8π k (Y − 1) / (λ² S))`, where k is
Boltzmann’s constant, λ is the wavelength in metres at the receive RF
(after transverter conversion) and S is the flux in W m⁻² Hz⁻¹
(1 sfu = 10⁻²² W m⁻² Hz⁻¹). The estimate omits atmospheric loss,
spillover changes and corrections for beams that resolve the solar disc.
Small rises are particularly sensitive to noise and gain drift.

## What the window shows

**Station line.** Your locator, the latitude and longitude at its centre and
the UTC time. A six-character locator (FN20xa) places the station within
about 4 km, which is ample. A four-character locator (FN20) can be 80 km from
where you are, and the directions can then be up to a degree out; the window
says so.

**Moon and Sun cards.** Azimuth (degrees true, 0 = north, 90 = east) and
elevation, updated once a second; right ascension and declination as seen
from your position; distance; and a lamp that says whether the body is above
the horizon. The Moon card also gives the phase name, the lit share of the
disc and a round "day" of the lunar month (from the Moon's angle from the Sun
on a mean month of 29.53 days, so up to half a day from the true age).

The Moon is drawn with its lit part and with the bright edge tilted as you
would see it, the top of the picture toward your zenith. Surface markings are
not drawn.

Under each card: the next **Rises**, **Highest** and **Sets**, in UTC, with
how long from now and the azimuth (or the elevation at the highest point).
These are the almanac's rise and set: the upper edge of the disc on a
sea-level horizon with 34 arc minutes of refraction. Hills, buildings and the
lowest elevation your antenna can use are not known to the app. When there is
no rise or set in the next 24 hours (high latitudes) the card says whether
the body stays up or stays down.

**Add standard optical refraction to the elevations.** Off (the default)
shows elevations with no atmosphere. On adds the standard optical refraction
(Sæmundsson's formula for 1010 hPa and 10 °C): about half a degree at the
horizon, a tenth of a degree at 9° and almost nothing above 20°. The label
changes to "Elevation (refracted)". Radio waves bend by a similar amount that
changes with humidity; this is a convenience, not a measurement.

**Sky.** A map of the sky like the Satellite Pass Planner's: north up, east
right, the horizon on the rim, the zenith in the middle, rings at 30° and
60°. The curves are the Moon's and the Sun's paths above the horizon during
the current UTC day; the filled dots are where they are now. A body below
the horizon is a hollow dot on the rim at its azimuth. The dashed ring is
your minimum elevation.

**Elevation through the UTC day.** Both elevations from 00 to 24 UTC, the
part below the horizon shaded, a vertical line at now and a dashed line at
your minimum elevation.

**Next Moon window.** Choose the lowest elevation at which your antenna sees
the Moon (0–80° in 5° steps, default 10°). The line gives the stretch in
progress or the next one with the Moon at or above that elevation (no
atmosphere), its start and end in UTC and the highest elevation in it. The
search looks 30 days ahead.

## Earth–Moon–Earth on the dial frequency

The figures are for the frequency on the dial (the RF frequency when a
transverter profile is active) and follow it as you tune.

- **Own echo Doppler.** How far your own signal would come back shifted:
  −2 × frequency × (rate of change of the distance from your station to the
  Moon) ÷ the speed of light. It is positive (echo high) while the Moon
  rises, passes through a small value when the Moon is highest, and is
  negative as it sets. At 144 MHz it reaches about ±300 to ±440 Hz depending
  on latitude; it scales with frequency (nine times that at 1296 MHz).
- **Other station's locator → Their signal's Doppler.** Enter the locator of
  a station you are listening for. The shift of their signal here is
  −frequency × (range rate at their end + range rate at yours) ÷ c. The card
  also gives the Moon's azimuth and elevation at their end and a lamp for
  "both stations have the Moon up" (no atmosphere, sea-level horizon).
- **Copy** puts the value in hertz, with its sign, on the clipboard.
- **Echo delay.** Out and back to the nearest point of the Moon's surface,
  2.3 to 2.7 s.
- **Range rate.** In m/s; negative while the Moon approaches.
- **Distance loss.** Extra two-way path loss because the Moon is farther than
  at its closest: 40 × log10(distance between centres ÷ 356 400 km), 0 to
  2.3 dB. This is the distance part only. The usual "degradation" figure in
  EME programs also includes the sky noise behind the Moon, which this
  window does not have.

The Doppler values are for reference and for setting RIT by hand. The
receiver is not retuned.

## How it is computed, and how accurate it is

The sky positions are computed on this Mac from published formulae and tables in
Jean Meeus, *Astronomical Algorithms* (2nd edition, Willmann-Bell, 1998):

| Quantity | Source | Stated accuracy |
|---|---|---|
| Moon's longitude, latitude, distance | Chapter 47: the 60 + 60 largest periodic terms of the ELP-2000/82 lunar theory and the additive terms | about 10″ in longitude, 4″ in latitude |
| Sun's longitude and distance | Chapter 25, low-accuracy method | 0.01° |
| Nutation and obliquity | Chapter 22, short series | 0.5″ and 0.1″ |
| Sidereal time | Chapter 12 | — |
| Parallax | The observer's position on the WGS 84 ellipsoid (chapter 11) is subtracted from the body's | exact for the ellipsoid, sea level |
| Lit fraction, bright limb | Chapter 48 | — |
| Refraction (optional) | Sæmundsson, chapter 16 | standard atmosphere only |

TT − UT comes from a table of 1 January values (IERS / USNO record, 1970 to
2025), held constant after 2025. UT1 is taken to be UTC (under 0.9 s).

Measured against NASA/JPL Horizons (ephemeris DE441, queried 2026-12-22):

- Geocentric, every 10 007 minutes from 1975 to 2049 (3942 instants): the
  Moon's direction is within 12.4″ (0.0034°) and its distance within 12.1 km
  of the geometric value (rms 3.0 km); the Sun's direction is within 35″
  (0.0097°).
- From six sites (Greenwich, Sydney, Tromsø at 69.6° N, Quito on the equator
  at 2850 m, McMurdo at 77.8° S, Arecibo) at six instants from 1985 to 2040:
  Moon azimuth and elevation within 0.004°, Sun within 0.006°; the Moon's
  range rate within 0.04 m/s of the geometric value and 0.16 m/s of the
  light-time-corrected one, which is 1.4 Hz of own-echo Doppler at 1296 MHz.

The package tests hold the Moon to 0.01°, the Sun to 0.02°, the range rate
to 0.3 m/s, and own-echo Doppler to 2, 5 and 15 Hz at 144, 432 and 1296 MHz.
Rise, highest point and set agree with the U.S. Naval Observatory's one-day
tables to the printed minute for eleven site-days, including days with no
rise or set at Tromsø and McMurdo. The series is intended for 1970 to 2050;
outside those years the TT − UT table is held and the error grows slowly.

Rise and set times are found by stepping five minutes at a time, so a rise
and set less than five minutes apart (a grazing pass at a polar latitude)
can be missed.

No code or table from WSJT-X, MoonSked, PyEphem / libastro or any other
program was used.

## Saved preferences and settings backups

The window remembers three things: the minimum elevation, the distant
station's locator and the optical refraction switch (`moonSun.minimumElevation`,
`moonSun.dxGrid`, `moonSun.refraction`). They are part of the **Display and
appearance** section of a settings export or snapshot
([SettingsBackup.md](SettingsBackup.md)), and a backup made by an older
version, which filed them under "Other preferences", restores them with that
section too.

A restore checks them. A minimum elevation outside 0–80° is held to that
range; one that is not a number, a locator that is not a short run of
letters and digits, and a refraction value that is not a plain on or off are
left out, and this Mac keeps the value it had.

## Not included

- **Sky noise temperature behind the Moon.** It needs an all-sky radio map
  (for example the 408 MHz survey) reduced to a coarse table, and none was
  bundled in this version. The distance loss above is therefore not a full
  EME degradation figure.
- **Doppler tracking.** The receiver is not retuned from these values.
- **Rotator pointing.** No "Point at Moon" or "Point at Sun"; the rotator
  link is not used by this window.
- **Echo testing.** That is transmitting and is not part of this window.
- **Libration, spreading and polarisation** (Faraday rotation, spatial
  offset between stations).
- **Station height and a live GPS position.** The locator's centre at sea
  level is used. Height changes the directions by far less than the figures
  above; a moving station should update its locator.
- **Your local horizon.** Rise, set and the Moon window assume a sea-level
  horizon.
