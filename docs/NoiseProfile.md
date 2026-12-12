# Captured noise profile (learn the station's noise, then subtract it)

Issue #679. The four noise reducers in the **DSP** popover work out what the
noise is while you listen. This stage is told instead: you capture a few
seconds of your own station's noise on a clear frequency, and from then on
that spectrum is subtracted from the receive audio. It suits steady local
noise with a shape of its own (mains hum and buzz, switching-supply hash, a
plasma screen next door) which the adaptive reducers tend to treat as signal.

It works on the main receiver, on live signals, the time machine and Band
DVR or `.hiq` playback alike (they all run through the same receive chain).

Nothing here has been heard on a radio yet. Every figure on this page was
measured on generated signals at the levels the stage sees in the receiver
(noise around 100 dB below full scale).

## Using it

1. Tune to a frequency with no signal on it, in the mode and with the filter
   you listen with.
2. Open **DSP**. Under **Learn noise** pick 3, 5 or 10 s and press **Learn**.
   A bar shows the capture; **Cancel** stops it and keeps nothing. Do not
   retune or change mode or filter while it runs: the capture is dropped if
   you do.
3. The capture is saved as a profile named after where it was taken
   ("40 m LSB 2.7 kHz") and selected.
4. Switch on **Noise reduction (captured profile)**.

The line of text at the bottom of the section always says what the stage is
doing: which profile it is subtracting, or why it is subtracting nothing.

### Where a profile is used

Each profile remembers the band, the mode, the filter width and shift, and
the date it was learned. **It is used only there.** On another band, in
another mode, or with a filter more than 5 % (or 50 Hz) wider or narrower or
shifted by more than 100 Hz, the stage is bypassed and the status line says
so, for example: *Not applied: "40 m LSB 2.7 kHz" was learned on another
band (now 20 m USB 2.7 kHz). Learn one here.* Selecting a profile by hand
does not override this. A profile is never applied silently on another band.

"Band" is the amateur band by name (160 m to 70 cm). Outside the amateur
bands it is the megahertz the dial is in, so a profile learned on 9.650 MHz
is used from 9.000 to 9.999 MHz.

**Choose profile by band and mode** (on by default): when the band, mode or
filter changes, the newest profile learned there is selected. If there is
none, nothing is subtracted. With it off, the profile you picked stays
selected and is simply bypassed wherever it does not belong.

The switch, the selection and the sliders are saved, so a profile is in use
from launch when the receiver starts where that profile belongs.

### Controls

| Control | Range | Default | Effect |
| --- | --- | --- | --- |
| Noise reduction (captured profile) | on / off | off | The stage. Independent of the four reducers below it: use it alone or with any one of them. |
| Profile | list | — | The profile to subtract. **Rename** and **Delete** act on the selected one; Delete asks first. |
| Learn noise | 3 / 5 / 10 s | 5 s | Capture a new profile. Works with the stage on or off. |
| Choose profile by band and mode | on / off | on | See above. |
| Strength | 0–100 % | 50 % | How many times over the learned noise is subtracted: 1× at 0 %, 2× at 50 %, 3× at 100 %. Higher is quieter between signals and takes more out of the weakest ones. |
| Floor | −30…−6 dB | −15 dB | The most any part of the spectrum is turned down. −6 dB leaves a soft bed of noise; −30 dB is close to silence between signals and lets more warbling residue through. |
| Smoothing | 0–100 % | 50 % | Averaging of the spectrum and of the gain over time and across neighbouring frequencies. This is what suppresses the warbling residue ("musical noise"). Higher is smoother and a little slower to open on a new signal. |

Up to 64 profiles are kept, in `NoiseProfiles.json` in the app's support
folder (about 2 kB each).

### When a capture is turned down

A capture is checked before it is saved:

- **The level moved.** Steady noise varies by 1 to 3 dB from one 43 ms
  stretch to the next (measured, including through a 150 Hz CW filter). If
  the capture varied by more than 8 dB, a voice, Morse or a static crash was
  probably in it, and it is held back with **Keep anyway** and **Discard**.
  Keep it when the band noise itself comes in bursts.
- **Only silence arrived.** Nothing is saved.
- **No audio arrived at all** (after twice the capture length plus 5 s).
  Nothing is captured while transmitting or while playback is paused.

The stage is in the ordinary 12 kHz receive audio. Wide AM, SAM and DSB
(the 24 kHz audio path) and broadcast FM do not pass it: there Learn and the
status line say that it is not available.

A steady carrier or a continuous data signal cannot be told from noise by
this check. Pick a clear spot.

### Things to know

- **The profile holds the level as well as the shape.** The stage sits
  ahead of the AGC, so the noise it sees moves with the antenna, preamp,
  attenuator and RF gain. Change one of those and the profile is too high
  (weak signals are cut) or too low (little is removed). Learn again.
- It is also taken after AM de-emphasis and before the auto-notch. If you
  change **AM de-emphasis**, learn again.
- FM and NFM: the noise from an FM detector depends on how strong the
  signal is, so a profile learned on an empty channel does not describe the
  noise under a signal. The stage runs there but is of little use.
- Decoders (FT8, RTTY, CW and the rest) take their audio ahead of this
  stage and are not affected, like with the other reducers.
- In SAM with stereo sidebands, switching the stage on makes the audio mono,
  as the other reducers do.
- Main receiver only. SUB is not processed.
- Profiles and the stage's settings are not part of receive DSP presets,
  per-mode receive profiles or per-radio profiles.

## How it works

The stage is the first of the cleanup stages on the demodulated audio
(12 kHz, after the detector and AM de-emphasis, before the auto-notch, the
four reducers, Audio Unit inserts, the equaliser and the AGC). This is not
where the feature this was modelled on does it (that one subtracts ahead of
the demodulator); after the detector is the one place that works the same
way in every mode.

It is classic power spectral subtraction with over-subtraction and a
spectral floor (Boll 1979; Berouti, Schwartz and Makhoul 1979), written from
the published method. No third-party source was consulted or copied.

Framing is the same as the spectral gate and adaptive NR: 256-point Hann
analysis, 50 % overlap, overlap-add synthesis. Per frame and per bin
(0 to 6 kHz in 129 bins of 46.9 Hz):

1. The power spectrum is smoothed across three bins (¼ ½ ¼) and averaged
   over time: each hop keeps 40 % to 90 % of the previous average
   (Smoothing 0 % to 100 %; 65 % at the default).
2. Gain² = 1 − α · N / P, where P is that average, N the profile (smoothed
   across the same three bins) and α the over-subtraction factor from
   Strength (1 to 3). It is floored at the Floor setting.
3. The gain is smoothed over time: a gain that has to rise moves 80 % of the
   way each hop, one that has to fall 60 % to 15 % of the way (Smoothing 0 %
   to 100 %).
4. The gain is smoothed across neighbouring bins (each neighbour weighted 0
   to 25 %; the full 25 % from Smoothing 50 % up).

**Learn** averages the unsmoothed power spectrum of the audio at the stage's
input over the capture (281, 469 or 938 frames), in the same framing.

**Delay.** One hop: 128 samples, 10.7 ms, only while the stage is on with a
profile that applies. Off, or on with nothing to subtract, the audio passes
through untouched (bit for bit, checked) with no delay. Switching it in or
out is covered by the chain's usual short duck. Used with one of the other
reducers the two delays add (10.7 ms more for the gate, RNNoise or adaptive,
about 31 ms more for DeepFilter).

**Real-time behaviour.** The reducer and the capture allocate their storage
once; neither allocates, locks or waits while processing (the storage
capacity is pinned across a 12 s run with irregular block sizes). Sliders
reach the stage at the next block boundary. Silence decays to exact zeros,
not denormals, and a block of NaN or infinity is gone from the stage's state
two frames later.

A profile is tied to the framing it was captured with. One whose sample rate
is not 12 kHz or whose analysis size is not 256 points, or whose data is
damaged, is refused by the receive chain itself: the stage stays bypassed
and the status line gives the reason.

## What was measured

Generated signals: hiss tilted toward the low end plus a 120 Hz buzz with
six harmonics, at −100 dBFS; a 5 s capture; a different stretch of the same
kind of noise to process.

| Case | Result |
| --- | --- |
| Noise alone, defaults (Strength 50 %, Floor −15 dB, Smoothing 50 %) | **14.4 dB lower** |
| Noise alone, Strength 100 %, Floor −30 dB | 28.8 dB lower |
| Noise alone, Strength 0 %, Floor −6 dB | 5.2 dB lower |
| 1 kHz tone as strong as all the noise in the audio band, defaults | tone level changes by −0.19 dB; noise around it 11.6 dB lower |
| The same tone 20 dB stronger | +0.02 dB; noise around it 10.1 dB lower |
| Through the whole receive chain, USB 2.7 kHz, AGC off, profile learned through the chain | noise 14.5 dB lower; a tone at the noise level changes by −0.07 dB |
| With the spectral gate on as well | 14.9 dB lower in total |
| Stage off, or on without a profile, or with a refused profile, or while learning | speaker audio identical to a build without the stage, sample for sample |
| Decoder audio tap, stage on | identical, sample for sample |

"Noise around it" counts the bins next to the tone, which are left open with
it; that is why it is less than the noise-alone figure.

The issue asked for a measurement on the real 40 m recording used for DSP
checks. That recording is not in the repository, so this has not been done;
the figures above are from generated signals only.

Processing cost on an Apple M4 Pro, optimised build, from the benchmark
smoke (`tools/benchmark-smoke.sh`, case `noise-profile-reducer-12k-10ms`,
one 10 ms block of audio per call, with other builds running on the
machine): 3.2 µs typical, 3.5 µs at the 99th percentile, 4.0 µs at worst,
which is 0.03 % of one core, with no allocation. The spectral gate measured
4.9 µs in the same run. See `docs/PerformanceBudget.md`.

## Limits

- Not heard on a radio. Whether the defaults suit real hum and hash, and how
  the residue sounds, is for the operator's ears.
- A profile is a still picture. Noise that changes (a neighbour's appliance
  switching on, the band opening) needs a new capture; the adaptive reducers
  follow such changes by themselves and can be used after this stage.
- No level tracking: see "The profile holds the level" above.
- Over-subtraction lowers a signal that is only a little above the learned
  noise in its own 47 Hz bin. At the default a component 6 dB above the
  noise in its bin loses about 2 dB.
- Higher Smoothing softens the first 10 to 30 ms of a signal that starts
  suddenly, which rounds the leading edge of Morse elements.

## Not included

- Subtraction ahead of the demodulator.
- Profiles for SUB.
- A profile chosen in a receive DSP preset or per-mode receive profile.
- Export and import of single profiles (the file can be copied as a whole).

## Tests

```sh
python3 tools/swiftpm.py test --filter NoiseProfile
```

`NoiseProfileTests` covers the reducer, the capture and the saved formats;
`NoiseProfileChainTests` the receive chain and the operator's model.
