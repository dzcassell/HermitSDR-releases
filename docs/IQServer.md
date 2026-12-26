# I/Q Server: share the radio with other SDR programs (rtl_tcp protocol)

HermitSDR can hand the samples of the radio it is connected to to other SDR
programs. Settings › CAT › **I/Q server** opens a listener that speaks the
rtl_tcp protocol, the plain sample-server protocol that SDR++, GQRX,
SDRangel, CubicSDR and many decoders already understand. Those programs then
see the ANAN, Hermes-Lite, NetSDR, SDRplay or Airspy as if it were an RTL-SDR
dongle on the network. Off by default. Source issue 746.

**Receive only, and one way.** A connected program receives samples. It
cannot retune the radio, change its gain, filters, antenna or sample rate,
and it cannot transmit: the server holds no reference to the radio at all.
What a program may change is its own view (see "What a program can ask
for").

**Not yet tried with outside software.** The server is tested against
HermitSDR's own rtl_tcp receiver and plain sockets on this Mac. No copy of
SDR++, GQRX, SDRangel or any other program has been connected to it yet.
Until one has, treat the recipes below as starting points.

## What is served

The span the receiver is already sampling: the same width and centre as the
panadapter at full zoom-out. A radio running at 192 kHz offers 192 kHz
around its centre frequency and nothing else. To give another program a
different part of the spectrum, tune HermitSDR there; to give it more, raise
the radio's sample rate.

A recording being played back is served the same way. A shared KiwiSDR is
not: the status line says so, and the listener stays closed while one is the
source.

The listener is open only while the switch is on **and** samples are
flowing. When the radio disconnects, connected programs are disconnected
too, and the port closes until a radio streams again.

## Settings

| Field | Default | Meaning |
| --- | --- | --- |
| I/Q server for other SDR programs | off | The listener. |
| Allow I/Q clients from other machines on this LAN | off | Listen on every network interface instead of `127.0.0.1`. |
| Port | `1234` | TCP port, 1024–65535. 1234 is what rtl_tcp programs expect. |
| Output gain | `30` dB | Fixed gain applied before the samples are reduced to 8 bits, 0–100 dB in 3 dB steps. |

### 8 bits and the output gain

rtl_tcp carries unsigned 8-bit samples. Eight bits hold about 48 dB between
the largest and the smallest signal, far less than the radio's own 16 or 24
bits. The output gain decides which 48 dB the other program gets:

- too little gain, and the band noise and weak signals fall below one step
  and vanish;
- too much, and strong signals are held at the limit (clipped), which
  spreads false signals across the other program's display.

There is no automatic level. With a program connected, the status rows show
its **peak level** (the largest sample of the last half second, relative to
full scale) and a count of **clipped samples**. Raise the gain until the
peak sits around −12 to −6 dB and the clipped count stays still. The right
value depends on the radio, the band and the antenna; 30 dB is only a
starting point and has not been tuned on a radio.

The gain is digital and applies only to what the server sends. It does not
change the radio's own gain, attenuator or AGC, or anything HermitSDR
itself shows or plays.

## What a program can ask for

| The program sends | What happens |
| --- | --- |
| Frequency | Its own view ("slice") is centred there, if that frequency is inside the sampled span. Outside the span the slice is held at the nearest edge of the span and the status row says so. The radio is never retuned. |
| Sample rate | It gets that rate, from 48 kS/s to 3.2 MS/s. A rate wider than the sampled span is filled out with nothing: only the middle part, as wide as the span, holds signal. A request outside the range is held at the nearest limit and reported, and the program's frequency scale will then be wrong. |
| Tuner gain, gain mode, RTL AGC, frequency correction, direct sampling, offset tuning, bias tee, anything else | Read, counted as "ignored" and discarded. |

Before a program sends a frequency its slice follows the centre of the
sampled span; before it sends a rate it gets the radio's own rate.

When you retune HermitSDR, each program's slice stays on the frequency that
program asked for as long as it is still inside the span, so its frequency
scale stays right.

Up to four programs can connect at once. Each has its own slice, its own
rate and its own counters. A fifth connection is refused.

**Edges.** Rate conversion needs a filter, so the outer tenth or so of each
side of a slice rolls off, on top of the radio's own roll-off at the edges
of its span.

**Unusual rates.** The usual rtl_tcp rates (250 kS/s, 1.024, 1.536, 1.92,
2.048, 2.4, 2.56, 2.88, 3.2 MS/s) and the 48 kHz family are produced
exactly. For an odd typed-in rate the server uses the closest simple ratio
it has, within one part in ten thousand, and the status row shows the rate
actually sent.

## Slow programs

Samples are never held back for a program that reads too slowly, and the
receiver itself never waits for the server. Each program has a queue of
half a second of its own output. When it is full, blocks for that program
are dropped and counted ("blocks dropped because the program reads too
slowly"); the program hears or sees a gap. The other programs and
HermitSDR's own receiver are not affected. If this Mac is too busy for the
server to keep up at all, the oldest waiting blocks are dropped for
everyone and counted separately.

Interpolating a narrow span up to 2.4 MS/s for several programs costs
processor time. If drops appear, ask for a rate close to the radio's own.

## Other machines on the LAN

With **Allow I/Q clients from other machines on this LAN** on, the server
listens on every interface, and a program on another computer connects to
this Mac's address and the port.

rtl_tcp has no password and no pairing step. Anyone on your network who can
reach the port receives what the radio receives. They cannot change
anything. As a guard against a forwarded port, connections from addresses
that are not this Mac, a private LAN range (10.x, 172.16–31.x, 192.168.x)
or a link-local address are refused and counted. macOS may ask whether to
allow incoming connections the first time.

A 2.4 MS/s stream is about 4.8 megabytes a second per program. Use wired
Ethernet or ask for a lower rate.

## Recipes (from those programs' documentation, not yet tried)

- **SDR++**: Source › RTL-TCP, host `127.0.0.1`, port `1234`. Pick a sample
  rate, press play, then type the frequency HermitSDR is tuned to.
- **GQRX**: device string `rtl_tcp=127.0.0.1:1234`, input rate to taste.
- **SDRangel**: add an RTL-SDR-compatible "Remote TCP Input" / rtl_tcp
  device with the same address.

Whether a given program lets you type an HF frequency into an rtl_tcp
source has not been checked. The server tells programs that the tuner is
the common R820T type so that they show their usual controls; a program
that limits its tuning range to that tuner's 24 MHz lower limit would not
be able to centre its scale on an HF span. If you find one, please report
it.

## Status rows

- **Listening on …** with the port, or why not (waiting for a radio, a
  shared KiwiSDR is the source, the port is taken).
- **Sampled span**: the frequencies the server can serve right now.
- For each program: its address, the centre and rate it is being sent, a
  note if its frequency or rate was held at a limit, the peak level and
  clipped samples, blocks dropped, and settings ignored.

The same rows are shown in **Station → Control Devices → Station Devices**,
in an **I/Q server** panel at the bottom of the window, for as long as the
server's switch is on. The panel has a LISTENING / NOT LISTENING lamp and
the number of programs connected. It is display only: it has no controls,
and it takes no part in the TX interlock strip at the top of that window.
With the switch off the panel is not shown.

## 16-bit samples: looked into, not built

Eight bits waste most of an HPSDR's dynamic range, and a 16-bit option was
the second milestone of issue 746. It has not been built, because no 16-bit
format was found that is both publicly documented and accepted by the
programs this server is for. What was checked on 2026-12-25, from each
project's own documentation and without reading any source code:

- **rtl_tcp** itself has only the 8-bit format.
- **SDRangel** (Remote TCP Input and Remote TCP Sink pages) has its own
  "SDRA" protocol with 8, 16, 24 and 32-bit samples, but those pages name
  the protocol without describing its bytes; they also say that rtl_tcp and
  rsp_tcp servers "always use the RTL0 protocol", which is 8-bit.
- **rsp_tcp** (SDRplay's server) has an "extended mode" with 16-bit samples.
  Its README and user guide name the option and say a matching client is
  needed; neither gives the format, and SDRangel's page says it uses only
  the 8-bit mode with it.
- **SDR++** lists a "network_source" module (beta) beside its rtl_tcp
  source in its README; no document describing what it expects was found.
- **GQRX** takes network samples through gr-osmosdr's rtl_tcp and RFSpace
  device strings. The RFSpace NetSDR protocol is publicly specified and is
  16-bit, but serving it would mean presenting HermitSDR as an RFSpace
  receiver (a control connection, a fixed table of sample rates, UDP
  samples): a different server, and an owner decision, in the same class as
  the SpyServer and SoapyRemote emulation that issue 746 leaves out.

A 16-bit stream that only an unpublished or source-only format could carry
would be guesswork, so none is offered. The Station Devices status panel,
the next item on the issue's list, was built instead.

## Not included

- A 16-bit or floating-point sample format (the second milestone of issue
  746): see "16-bit samples: looked into, not built" above.
- SpyServer and SoapyRemote emulation.
- A separately chosen slice centre and rate in HermitSDR's own settings:
  the default slice is the whole sampled span.
- Mapping a program's gain slider to the output gain.

## Implementation notes

- `HermitSDR/Integration/IQServer/IQServerDSP.swift`: command parser, peer
  rule, `IQServerSlicePlan` (clamping, the ×2 interpolation that stops the
  far edge of the span wrapping into an off-centre slice, the rate ratio)
  and `IQServerSlice` (shift, `RationalResampler` pair, gain, 8-bit
  conversion, clip counter).
- `HermitSDR/Integration/IQServer/IQServer.swift`: the listener actor and
  the main-actor `IQServerCenter`.
- `HermitSDR/App/RadioState+IQServer.swift`: lends the baseband fan-out and
  reports the span centre. Nothing flows the other way.
- `HermitSDR/Views/IQServerSettingsRows.swift`: the settings rows and
  `IQServerStatusRows`; `HermitSDR/Views/IQServerStationPanel.swift`: the
  Station Devices panel, which shows the same `IQServerStatusRows`.
- `Tests/DSPTests/IQServerTests.swift`.
- Settings keys: `iqServerOn`, `iqServerPort`, `iqServerAllowLAN`,
  `iqServerGainDb` (network section of a settings archive).

The wire format is the one described in [rtl_tcp receivers](RtlTcp.md),
served instead of consumed: a 12-byte greeting (`RTL0`, tuner type 5, gain
count 29), then interleaved unsigned 8-bit I, Q where 127.5 is zero.

**Licensing.** rtl-sdr, librtlsdr and rtl_tcp are GPL. Their source was not
read. The server was written from the same public prose descriptions of the
protocol as HermitSDR's rtl_tcp receiver. The tuner type number and gain
count in the greeting are the values a common R820T dongle is publicly
documented to report.
