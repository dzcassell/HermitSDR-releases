# IQ Analyser

**Decode → Signal Analysis → IQ Analyser** (#596) draws one picture of a
whole IQ recording: frequency across, time down, oldest at the top. Use it
to find a signal that came and went somewhere in a long capture, then
listen to it or decode it from exactly that time and frequency. The window
reads a file and draws; it does not touch the live receiver, and the
recording is never changed.

It opens one recording at a time: a HermitSDR `.hiq` file, a Band DVR
segment, a WAV I/Q file, or a SigMF pair.

## Using it

1. **Recording.** *Choose…* a `.hiq`, WAV I/Q or SigMF file, or pick a
   segment from the *Band DVR* menu. The picture starts building straight away, with a progress
   bar. *Cancel* stops it.
2. **Read the picture.** Move the pointer over it: the status line shows
   the RF frequency, the UTC date and time, and the distance from the
   recorded centre under the pointer. The left edge is labelled in UTC, the
   bottom edge in MHz. For a recording made through a transverter the
   frequencies are the RF ones, as on the main display.
3. **Move and zoom.** Scroll to move through time and across the span.
   Hold **Option** and scroll to zoom time, **Command** and scroll to zoom
   frequency, or pinch to zoom both; the place under the pointer stays
   put. The **−** / **+** buttons do the same in steps of two, and *Fit*
   shows everything again. Zoom goes up to 512×.
4. **Click** a signal. A red cross marks the place. If this recording is
   already replaying, or nothing is connected, replay moves to that time
   and the dial tunes to that frequency. If a radio or another recording
   is in use, the click only marks the place and the status line says so:
   press **Replay Here** to switch to this recording at the mark. *Replay
   Here* ends the session in use, exactly as File → Open IQ Recording does.
5. **Drag** a rectangle round a signal. The status line shows its start
   and end in UTC, its length, its middle frequency and its width.
   **Decode Selection…** opens Decode a Recording with this recording, that
   interval and the dial at the middle of the rectangle; choose the decoder
   there and press Decode. Decode a Recording shows the interval in an
   **INTERVAL** line; *Whole Recording* there removes it. *Zoom to
   Selection* fills the view with the rectangle.

### Finer detail

- **FFT** (512, 1024, 2048, 4096) is the number of frequency columns. More
  columns separate close signals better and smear short bursts over more
  time. It takes effect the next time the picture is built.
- **Whole File** builds the picture again from the whole recording.
  **Visible Time** builds it from only the stretch of time in view, so a
  zoomed view gets up to 1024 rows of its own in place of a few stretched
  ones.
- **Min**, **Max** and *Auto* set which levels map to the darkest and the
  brightest colour. Levels are dB below a full-scale signal in the file,
  not dBm.

## How the picture is made

The recording's time is cut into at most 1024 rows. For each row the
analyser takes up to 256 FFTs spread evenly from the row's first sample to
its last and keeps, for every frequency column, the strongest value seen
(a maximum, not an average), so a burst much shorter than a row still
shows.

A row that needs more than 256 FFTs to be covered end to end is sampled:
the FFTs are spaced out and the samples between them are not read. With
1024-point FFTs that begins at about 268 million samples (about 23 minutes
at 192 kS/s, about 3 minutes at 1536 kS/s). The status line says what
share of the samples was read. Where it is below 100 %, a short burst can
fall between two FFTs and be missed: zoom into the time of interest and
press *Visible Time* to read that stretch completely.

The file is read in pieces of at most 32 FFT lengths (131 072 samples, 1 MB
for a 4096-point FFT) through one buffer that is reused, so memory use does
not grow with the length of the recording. The finished picture holds at
most 1024 × 4096 values (16 MB).

## Limits

- One recording at a time. Several files as one project are not supported.
- A WAV I/Q or SigMF file that does not say its centre or start asks for
  them once, in the same sheet as File → Open IQ Recording (see
  `IQImport.md`). Its samples are read at the file's own rate.
- A `.hiq` file whose header holds no start time shows a *Start (UTC)* line.
  The offered time is when the file was last written, less its length. What
  you set is remembered on this Mac and used for the times in this window;
  the recording is not changed, and replay and Decode a Recording still use
  the header.
- The dial handed to Decode a Recording is the middle of the rectangle.
  Many sound-card modes expect the dial below the signal (for example
  FT8 with the dial at the bottom of the sub-band): correct the dial in
  Decode a Recording when the decoder needs it. Whole-span decoders (ALE
  Skimmer, HFDL Skimmer, AIS, ADS-B and the like) ignore the dial and use
  only the interval.
- Replay loops at the end of the file, as it always has; a click near the
  end plays the last moments and starts again from the beginning.
- The tuned frequency is kept inside the middle 96 % of the recorded span,
  as for any replay, so a click at the very edge tunes just inside it.
- The picture is not saved: opening the recording again builds it again.
- Levels are relative to full scale in the file. They are not calibrated.

## Verification

Package tests (`Tests/DSPTests/IQAnalyserTests.swift`) use a generated
20-second recording with three bursts at known times and offsets, and a
6 GB sparse file of silence. They check that each burst is found at its
time and frequency, that a point of the picture maps to the right UTC and
RF frequency at several zooms and scroll positions, that a dragged
rectangle gives the right sample interval and tuning, that Decode a
Recording's job is fed exactly that interval, that cancelling stops the
worker before its next read, and that every read stays inside the fixed
window.

Not verified: the window has not been looked at or used on screen, and the
click has not been tried against a live replay in the running app. No
recording off the air has been analysed.
