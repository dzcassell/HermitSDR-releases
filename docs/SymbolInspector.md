# Symbol Inspector

**Decode → Signal Analysis → IQ Analyser → Inspect Selection…** (#743)
takes a signal you have found in a recording from "I can see it" to "here
are its symbol rate and its bits". It shows the selected signal as three
lines against time, lets you measure the length of a symbol with a pair of
cursors, and reads the signal at that rhythm into 0s and 1s that you can
save.

It measures and lists. It does not know what the signal is, does not check
or correct errors, and does not decode any protocol: the bits are simply
the levels your thresholds gave at the places your cursors mark. It works
on recordings only (a `.hiq` file, a Band DVR segment, a WAV I/Q file or a
SigMF pair, opened in the [IQ Analyser](IQAnalyser.md)); it never touches
the live receiver and never changes the recording. No radio is needed.

## Using it

1. **Select the signal.** In the IQ Analyser, drag a rectangle round one
   signal: from just before it starts to just after it ends, and a little
   wider than it looks. The width of the rectangle becomes the filter, so
   a rectangle that is too narrow rounds the symbols off and one that is
   too wide lets the neighbours in. Press **Inspect Selection…**.
2. **Read the traces.** The sheet shows three lines over the same time
   axis, in milliseconds from the start of the selection:
   - **Envelope**: how strong the signal is (1 is full scale). On-off and
     amplitude keying show here.
   - **Frequency**: how far the signal is from the middle of your
     rectangle at each moment, in hertz. Frequency-shift keying shows here
     as steps between two (or four) levels.
   - **Phase**: the signal's phase against the middle of your rectangle,
     −180° to 180°. Phase keying shows here as jumps. A signal that is not
     exactly in the middle of the rectangle shows a steady slope.

   Move the pointer over the traces to read all three at that moment.
   Scroll to move, hold **Option** and scroll (or pinch) to zoom; the
   **−**, **+**, **Earlier**, **Later**, **Fit** and **Show Cursors**
   buttons do the same.
3. **Measure the symbol rate.** There are two cursors (white lines) and a
   count of the symbols between them.
   - Drag across the traces from one symbol edge to another, or type the
     two positions under **First (ms)** and **Second (ms)**; each has a
     stepper that moves it by one trace sample. A click puts the first
     cursor there and moves the whole grid with it.
   - Type how many symbols lie between them under **Symbols between**.
   - The readout gives the **period** in milliseconds and the **rate** in
     baud. The fainter lines are the symbol edges in between.
   - Or type a rate under **Rate (Bd)**: the first cursor and the count
     stay and the second cursor moves to fit.
4. **Let it suggest a rate.** **Estimate Rate** looks at the stretch in
   view, on the trace chosen under *Read*, and reports a rate with how far
   it stands out. **Snap to Estimate** sets the cursors to it. Zoom in on
   the signal first: noise before and after it only dilutes the answer.
   This is an estimate. See [The estimate](#the-estimate) for when it is
   wrong.
5. **Read the bits.** Put the first cursor exactly where the first symbol
   begins, set the rate, and press **Fill to End** to count symbols to the
   end of the selection (or type the count you want).
   - **Read**: *Envelope* or *Frequency*.
   - **Levels**: 2 (one bit a symbol) or 4 (two bits a symbol).
   - **Thresholds**: the dashed red lines on the trace. They start as a
     suggestion taken from the levels between the cursors and follow the
     cursors; type a value to set one yourself, and press **Suggest** to
     go back. They are in the trace's own unit: hertz for frequency, a
     share of full scale for the envelope.
   - **Manchester**: the symbols are read in pairs; high then low is 1,
     low then high is 0. Set the cursors to the half-bit rate. A pair with
     two equal halves is counted as invalid and listed as 0; the pairing
     that gives fewer invalid pairs is used.
   - **NRZI**: a 1 where the level changed from the symbol before, a 0
     where it stayed.
   - **Invert**: swaps 0 and 1 in the list (the other Manchester
     convention; the AX.25 sense of NRZI).

   The bits are listed in groups of eight with the same bits as hex bytes,
   most significant bit first. With the frequency trace the sheet also
   shows the two frequencies the signal sits at, how far apart they are,
   and the deviation (half of that).
6. **Save.** *Bits as Text*, *Symbols as CSV* and *Traces as CSV* write to
   the **Exports** folder (Settings ▸ File Save Locations). A name that is
   taken gets a number; nothing is overwritten. *Show in Finder* reveals
   the last file.

## The estimate

The estimate looks for the strongest regular spacing of the trace's level
changes: it takes the size of the change from sample to sample, and finds
the strongest line in the spectrum of that. Level changes that fall on a
symbol grid put a line at the symbol rate.

- It is offered only when the line stands at least 16 dB above the middle
  level of the spectrum searched. Plain noise does not reach that, so on
  noise there is no estimate rather than a wrong one.
- It needs at least 8 symbols in the stretch in view and at least 3 trace
  samples per symbol. Widen the rectangle in the IQ Analyser if the signal
  is faster than that.
- When the strongest line is a whole multiple (up to 8) of a lower
  frequency that has a line within 6 dB of it, the lower one is offered:
  sharp level changes put lines at every multiple of the symbol rate.
- It can still be a multiple or a fraction of the true rate. A Manchester signal
  changes level at every half bit: the estimate may be the half-bit rate
  or the bit rate. A signal that seldom changes level gives a weak line.
- Phase keying has no steps on the frequency trace, but each phase jump
  is a spike there and a dip in the envelope, so either trace usually
  gives its rate.
- Tested with generated signals: a 4,800 Bd two-level FSK burst reads
  within 0.5 %, a 1,200 Bd BPSK burst within 1 %.

Count a few symbols between the cursors yourself before trusting it.

## Eye and constellation

Set the symbol rate and bracket the burst with the cursors. **Eye & I/Q…**
overlays up to 96 two-symbol windows from the selected trace. An open eye
helps locate a sampling point. The other plot shows up to 1,024 complex
samples, normalized to the peak amplitude. It picks the strongest of 16
sampling phases and estimates residual carrier from fourth-power phase
differences. For BPSK or QPSK, center the selection within one eighth of
the symbol rate. Outside that range the estimate can wrap. Rotation is
arbitrary. The plots leave the cursors and bit decisions unchanged.

## The files

**Filtered IQ…** writes the visible time interval as a complex .hiq
recording. The header keeps the selected centre, UTC of the first sample
and any transverter mapping. If the trace rate is not a native .hiq rate,
the writer interpolates to the next supported rate. Zoom in for a shorter
excerpt if the result exceeds 2,097,152 samples. Open it in IQ Analyser to
inspect it again. Keep the original for the full bandwidth.

The three text exports below use English regardless of interface language, so a
script can read them.

**Bits as Text** (`SymbolInspector-<UTC date>-<UTC time>-bits.txt`, named
by the time of the first symbol). Lines that begin with `#` say where the
bits came from; the bits follow, 64 to a line:

```
# HermitSDR Symbol Inspector: bits read from a recording
# recording: burst.hiq
# middle of selection: 433.932000 MHz, 12000 Hz wide
# first symbol: 2027-01-15T08:00:00.500Z (0.500000 s into the recording)
# symbol rate: 4800.000 Bd, from the operator's cursors
# trace: frequency, levels: 2, thresholds: 12.5
# line decoding: none
# symbols: 400, bits: 400
# hex (most significant bit first): A5 3C …
# These are the levels the thresholds gave at the cursor grid. Nothing was error-checked, identified or decoded.
1010010100111100…
```

**Symbols as CSV** (`…-symbols.csv`): `index,time_s,value,symbol`. One row
per symbol: its number from 0, the time of its middle in seconds into the
recording, the value the trace had there, and the level it was read as
(0 is the lowest).

**Traces as CSV** (`…-traces.csv`): `time_s,envelope,frequency_hz,phase_deg`.
One row per trace sample of the stretch in view, at most 500,000 rows; zoom
in to save part of a long selection.

## How it works

- **Bounded reading.** At most 8,388,608 samples of the recording are read
  for one inspection (87 s at 96 kS/s), in pieces of 65,536, on a
  background queue with a progress bar and **Cancel**. A longer selection
  is cut there and the sheet says so. At most 2,097,152 samples are kept
  per trace. In the test suite 4,194,304 samples are read, filtered and
  traced in under half a second on an M-series Mac (the test allows 10 s).
- **To baseband.** The middle of the rectangle is mixed to 0 Hz and the
  signal is low-pass filtered at half the rectangle's width (a
  Hamming-windowed filter of 31 to 8,191 taps, the same delay at every
  frequency) and thinned to at least four samples per hertz of width. The
  first trace sample is the first selected sample.
- **Traces.** Envelope is the magnitude; frequency is the phase step from
  one sample to the next; phase is the angle.
- **Where there is no signal** the frequency trace is noise. Levels, the
  suggested thresholds and the estimate use it only where the envelope is
  at least a quarter of its 95th-percentile value.
- **Reading a symbol.** The trace is averaged over the middle half of each
  symbol and compared with the thresholds, so ringing at the edges does
  not count.
- **Drawing.** The traces are reduced to one lowest and one highest value
  per column of the plot, off the main thread, so a long selection draws
  as fast as a short one.

## Limits

- One selection at a time; closing the sheet forgets it.
- The eye and I/Q plots are estimates. A small rate error drifts across
  a long burst. Check the last symbols as well as the first.
- Four-level symbols are listed in plain binary order with the lowest
  level as 00. Many signals use another mapping.
- The suggested thresholds for four levels assume the four are used about
  equally and are evenly spaced.
- For a recording made through an inverting transverter the frequency
  trace has the recording's own sense, not the RF one.

## Verification

`SymbolInspectorTests` generates a 96 kS/s recording with a 2-FSK burst
(4,800 Bd, ±2.4 kHz, 400 bits), an on-off keyed Manchester burst (64 bits),
a BPSK burst (1,200 Bd) and a plain carrier, and checks: the plan and its
bounds; cancel before the next read; four million samples inside ten
seconds; the carrier's level, offset and phase
slope; cursor arithmetic; the FSK rate estimate within 0.5 %, its deviation
within 5 % and every generated bit; the Manchester payload; the BPSK rate
within 1 % and its half-turns on the phase trace; no estimate on noise;
slicing, Manchester, NRZI, inversion and hex; the three file formats; and
the model from opening a selection to a saved bits file. Not checked on
screen or with off-air recordings in this cycle.
