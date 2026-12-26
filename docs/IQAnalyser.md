# IQ Analyser

**Decode → Signal Analysis → IQ Analyser** (#596) draws one picture of a
whole IQ recording: frequency across, time down, oldest at the top. Use it
to find a signal that came and went somewhere in a long capture, then
listen to it or decode it from exactly that time and frequency. The window
reads a file and draws; it does not touch the live receiver, and the
recording is never changed.

It opens a HermitSDR `.hiq` file, a Band DVR segment, a WAV I/Q file, a
SigMF pair, or one recording that is split over several such files.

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
6. **Inspect Selection…** opens the [Symbol Inspector](SymbolInspector.md)
   on the rectangle: the signal's envelope, frequency and phase against
   time, cursors that measure its symbol rate, and thresholds that read
   its bits out for saving.

### A recording split over several files

Files can be put together in four ways:

- **Choose…** takes several files at once, in any order. This works for every
  format, SigMF pairs included.
- The **Band DVR** menu lists *runs* above the single segments: segments that
  follow each other on the same centre and sample rate with at most 15 minutes
  between them. The DVR starts a new file every 5 minutes.
- **Open All Parts** appears when a scheduled recording with *Split files at*
  is opened. The app names those parts `…_<label>.hiq`, `…_<label>-p2.hiq`,
  `…_<label>-p3.hiq` in one folder.
- **Open All Parts** also appears for a WAV file whose `auxi` chunk names the
  next file, as the RFSpace layout defines it (see `IQImport.md`). The chain is
  followed from the file you opened to the end, in its folder only. When the
  next file is not there, the status line says so.

File names of other programs are not interpreted. SigMF defines no way to say
that several pairs are one recording in time (a collection groups recordings
without ordering them), so select the pairs under *Choose…*.

Each file is placed on the time axis by the start time it carries, to the
sample. What the axis then shows:

- **A gap**, including a missing middle part, is a grey band as long as the
  missing time.
- **An overlap** is a yellow band. The earlier file is drawn until it ends.
- Lengths from half a second up are written beside the band. Shorter ones
  (Band DVR files change over within a fraction of a second) keep a thin line.
  The **Files** menu gives the gap or overlap before every file to the
  millisecond; picking a file brings it into view.

A start time is only as good as the recorder's clock. Some names carry whole
seconds, so a small gap or overlap can be a rounding of the start time rather
than missing signal.

Files must share sample rate, centre, sample format, I/Q order and transverter
setting. A file that differs from most of the others is left out, and the red
line says which and why. A `.hiq` file without a start time is left out too:
open it alone once and set its start. At most 2,048 files and 7 days are shown
together.

A click replays the file that was recording at that time, and replay loops at
the end of that file. A click in a gap says that nothing was recorded.
*Decode Selection…* needs a selection inside one file.

### Finer detail

- **FFT** (512, 1024, 2048, 4096) is the number of frequency columns. More
  columns separate close signals better and smear short bursts over more
  time. It takes effect the next time the picture is built.
- **Whole File** shows the picture of the whole recording again.
  **Visible Time** builds it from only the stretch of time in view, so a
  zoomed view gets up to 1024 rows of its own in place of a few stretched
  ones.
- **Rescan** reads the whole recording again and replaces the saved picture
  (see below).
- **Min**, **Max** and *Auto* set which levels map to the darkest and the
  brightest colour. Levels are dB below a full-scale signal in the file,
  not dBm.

### The saved picture

The picture of a whole recording is saved when it is finished. *Whole File*
after *Visible Time*, choosing the same recording again, and opening it on
another day then show the picture at once, without reading the samples. The
status line ends in *saved picture* in place of the time the build took.

- A saved picture is used only while every file of the recording has the
  path, size and modification time it had when the picture was made, and the
  FFT size is the same. A recording that was moved, renamed, written again
  or lengthened is read again. For a split recording that holds for each
  file, and for a SigMF pair for both files.
- Changing **Min**, **Max** or the size of the window never reads the file:
  the picture is coloured again from the levels in memory.
- A *Visible Time* picture is not saved.
- Pictures are kept in `~/Library/Caches/HermitSDR/IQAnalyser`
  (`HermitSDR Dev` for a development build), never beside the recording. A
  picture is 4 MB at 1024 columns and at most 16 MB. The folder holds at
  most 256 MB; beyond that the picture used longest ago is removed. macOS
  may empty a Caches folder when the disk is full, and the folder can be
  deleted at any time: the pictures are then built again.
- A saved file that is damaged, cut short or not a picture is removed and
  the recording is read again.
- A recording that changed while it was being read (one still being
  written) is drawn but not saved.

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
most 1024 × 4096 values (16 MB). Of a split recording one file is open at a
time. No FFT runs over the edge of a file, which would draw a false burst
across the whole span: it is taken on each side of the edge instead. A file
shorter than one FFT is therefore listed but not drawn.

## Limits

- One recording at a time, in one file or split over several.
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
- The saved picture holds the levels only. Zoom, the mark, the selection and
  the Min and Max settings are not saved with it.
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

`Tests/DSPTests/IQAnalyserPartsTests.swift` does the same for split
recordings with generated files: tones on both sides of a gap and an overlap,
a missing middle part, each reason for leaving a file out, files written by the
Band DVR store itself, the app's part names over two days, an `auxi` chain that
loops, 22 GB of sparse files read in pieces of at most 32 FFT lengths, and
clicks and selections handed to the file they fall in. No split recording of
another program has been opened.

`Tests/DSPTests/IQAnalyserCacheTests.swift` covers the saved picture with
generated recordings: a picture read back from its file equals a fresh build
cell for cell; a change of size, date, path, FFT size, rows or sample rate,
or of any one file of a split recording or SigMF pair, gives another key; 16
kinds of damaged, cut-short and foreign files are refused and removed; the
folder stays inside its budget and loses the picture used longest ago first;
and the window's model shows a saved picture after *Visible Time*, after
choosing the file again and in a new model, while *Rescan* reads the file.
Measured in the package tests (debug build) with a 6 GB
recording of silence at 1536 kS/s: the first picture took 0.92 s to build at
1024 columns and 1.42 s at 4096; the saved picture came back in 0.003 s and
0.011 s from its file, and in under a millisecond from memory. That file is
sparse, so its reads cost almost nothing: a real recording of that size on a
disk takes longer to build, and gains more. No real recording was timed.

Not verified: the window has not been looked at or used on screen, and the
click has not been tried against a live replay in the running app. No
recording off the air has been analysed.
