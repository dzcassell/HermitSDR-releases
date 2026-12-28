# TCI server

HermitSDR can act as a TCI server, the WebSocket control protocol Expert
Electronics publishes for ExpertSDR. One connection gives a digital-mode
program, logger or skimmer frequency and mode control, the receiver's
audio, the receiver's IQ, and spots painted on the panadapter — no virtual
audio cable and no separate CAT port. Issue #125 tracks it.

**Receive-only unless you switch transmit on.** As installed, nothing a TCI
client sends can key or tune the transmitter, change drive, or supply
transmit audio. The server says so at connect (`receive_only:true;`,
`tx_enable:0,false;`) and refuses every transmit-side command. A separate
switch, off by default, lets programs on this Mac transmit: see
[Transmit](#transmit-off-by-default) (#693). No TCI client can ever arm the
transmitter.

## Turning it on

Settings ▸ CAT ▸ **TCI server**. Off by default; an idle launch opens no
socket. The port defaults to 50001. The listener binds 127.0.0.1 by default,
so the client must run on this Mac; up to eight clients may connect. **Allow
TCI clients from other machines on this LAN** (same section, off by default)
binds every interface instead, for WSJT-X or a logger on another computer:
point it at `ws://<this Mac's LAN address>:50001`. TCI has no pairing step,
so with that switch on anyone on the LAN who can reach the port can tune the
receiver and hear its audio. A client on another machine is always
receive-only, whatever the transmit switch says.

In the client, choose TCI as the rig or audio interface and point it at
`ws://127.0.0.1:50001` (host `127.0.0.1` or `localhost`, port `50001`).
For receive, select the TCI audio input in the client. Unless the transmit
switch is on, leave the client's transmit disabled or expect it to be
refused.

The Settings row shows the listener state, the number of clients, how many
of them take audio and how many take IQ, the last refused transmit request,
and audio and IQ frames dropped for slow clients.

## What a client is told at connect

In this order, one command per WebSocket message:

`protocol:ExpertSDR3,2.0;` `device:HermitSDR;` `receive_only:true;`
(`false` for a client that may transmit, which is also told `drive`,
`tune_drive`, the keyer speed and the transmit buffering)
`trx_count:1;` `channels_count:2;` (VFO A and B) `vfo_limits:0,<max>;`
`if_limits:<−half span>,<+half span>;` `modulations_list:…;`, then the
whole state (`dds`, `if`, `vfo`, `modulation`, `rx_filter_band`, RIT, XIT,
split, volume, mute, `rx_enable`, `tx_enable:0,false`, `trx`, `tune`, the
IQ and audio stream settings), then `start;` when a radio or replay is delivering
samples (`stop;` when not), and last `ready;`.

Afterwards every client is told of changes — made by any client or at the
panel — within 100 ms.

## Supported commands

| Command | Read | Set | Notes |
| --- | --- | --- | --- |
| `vfo:0,<ch>[,Hz]` | yes | yes | The dial. Channel 0 = VFO A, 1 = VFO B. Goes through the same gate as CAT, so the dial lock and transverter ranges apply; a refused tune reads back the dial. |
| `dds:0[,Hz]` | yes | yes | The centre of the sampled span. A set moves the dial by the same amount and the span recentres as for any tune, so the value read back may differ from the one sent. |
| `if:0,<ch>[,Hz]` | yes | yes | Offset of the VFO from the centre: `vfo = dds + if`. |
| `modulation:0[,name]` | yes | yes | AM, SAM, DSB, LSB, USB, CW, NFM, FM, sent in upper case and accepted in any case. DIGU and DIGL select USB and LSB; the client that asked reads its own name back. WFM is taken as FM. |
| `rx_filter_band:0[,low,high]` | yes | width | Hz relative to the carrier; LSB edges are negative. A set changes the filter width (high − low, clamped to the mode's range); the passband's placement stays the mode's own. |
| `rit_enable:0[,bool]`, `rit_offset:0[,Hz]` | yes | yes | Offset clamps to ±2000 Hz. |
| `split_enable:0[,bool]` | yes | yes | |
| `volume[:dB]` | yes | yes | −60…0 dB; −60 is silence. |
| `mute[:bool]`, `rx_mute:0[,bool]` | yes | yes | Both are the one speaker mute. |
| `rx_enable:0` | yes | no | The receiver is always on. |
| `rx_sensors_enable:<bool>[,ms]` | — | yes | Starts or stops the signal-level reports; interval 30…1000 ms (default 200), served in 100 ms steps. Answered with both arguments. |
| `rx_smeter:0,0` | yes | — | The older form, answered when asked: `rx_smeter:0,0,<whole dBm>;`. |
| `tx_sensors_enable` | — | — | Answered `tx_sensors_enable:false,200;`. |
| `start`, `stop` | yes | no | Answered with the truth; connecting the radio stays with the operator. |
| `audio_samplerate:<Hz>` | yes | yes | 8000, 12000, 24000 or 48000 (default 48000). |
| `audio_stream_sample_type:<type>` | yes | yes | `int16`, `int24`, `int32` or `float32` (default). |
| `audio_stream_channels:<n>` | yes | yes | 1 or 2 (default 2). |
| `audio_stream_samples:<n>` | yes | yes | 100…2048. Until set it follows the rate: 2048 at 48 kHz, 1024 at 24, 512 at 12, 256 at 8. |
| `audio_start:0`, `audio_stop:0` | — | yes | Echoed. |
| `iq_samplerate[:<Hz>]` | yes | yes | 48000, 96000, 192000 or 384000 (default 48000); per client. An unsupported value is ignored and the current rate read back. A change while streaming restarts the stream at the new rate. |
| `iq_start:0`, `iq_stop:0` | — | yes | Echoed. Starts and stops this client's receiver IQ stream (below). |
| `spot:call,mode,Hz,argb,text` | — | yes | Shown with the DX cluster spots, source "TCI". The colour (a decimal ARGB integer) is accepted and not used. |
| `spot_delete:call`, `spot_clear` | — | yes | Remove only spots that arrived over TCI. |

Signal-level reports, once enabled, are `rx_channel_sensors:0,0,<dBm>;`
and `rx_sensors:0,<dBm>;` with one decimal, antenna-referenced like the
panel meter, sent every interval whether or not the level moved.

`xit_enable:0` and `xit_offset:0` can be read; setting them is refused
(they move the transmit frequency).

Names are case-insensitive. A client may put several commands in one
message. Commands for a second transceiver or a channel other than 0 and 1
are ignored. TCI has no error reply: an invalid command is ignored, as the
protocol document says, and a command that names something readable is
answered with the current value.

Ignored in this build (receive side, not implemented): every `line_out_*`
command, `lock`, `sql_*`,
`agc_*`, `rx_nb_enable` and the other receiver DSP switches,
`rx_channel_enable`, `rx_volume`, `rx_balance`, `digl_offset`,
`digu_offset`.

## Transmit (off by default)

Available from 2026.1228_001. The [bench record](TCIBench.md) separates
virtual checks from measurements with real clients and radios.

Settings ▸ CAT ▸ **Allow TCI clients on this Mac to transmit**. This
permission is separate from **TCI server** and the LAN switch. It defaults
to off and persists until you turn it off. A change restarts the listener
and disconnects existing clients. Disarm TX before enabling it.
With it off everything in this section is refused exactly as in earlier
versions, reply for reply; a test holds the two against each other.

**Who may transmit.** Only a client whose connection comes from this Mac
(127.0.0.1 or ::1). TCI has no password and no pairing step, and the
pairing HermitSDR uses for rigctl is a text challenge that a TCI program
cannot answer, so a client on another machine stays receive-only even with
both switches on. With the switch on, every program running on this Mac
that connects to the port can request transmit while TX is armed.
When local transmit is enabled, the listener rejects WebSocket upgrades
with browser Origin or Sec-Fetch headers. Use a native client. This
check does not authenticate local software.

**What it can never do.** Arm the transmitter. A TCI client keys only
while you have armed TX in the app, as rigctl and the Control API do, and
there is no TCI command that arms. `tx_enable:0,<bool>;` tells the client
whether a key request would be accepted now (armed, and the TX policy
allows this frequency, mode and radio); a client cannot set it. The TX
policy — band limits, protection, TX inhibit, the mode check — applies to
every request unchanged, and a policy that turns to refusal in mid-over
ends the over.

**One key owner.** A TCI key is owned by the `tci` source in the transmit
state machine. It cannot take over a transmission started at the panel, by
a foot switch, CAT, the Control API or a built-in mode, and none of those
can key over it. MOX or STOP TX in the app ends a TCI transmission. One
TCI client holds the key at a time; another client can neither key nor
unkey. A second client cannot edit drive, TUNE drive or keyer speed during
that transmission. The same protection applies while the operator is keyed.
Settings shows which client holds the key and how. A new key request
must wait for the previous TCI transmission to finish its release tail.
A drive reduction can be undone only by the same connected client in
the same operating context. Disarming or editing drive in the app clears
that allowance. Stop or disarm clears queued CW. Change CW speed while idle.

| Command | What it does |
| --- | --- |
| `trx:0,true,tci;` | Keys, and transmits the audio the client sends (below). Not in CW mode. |
| `trx:0,true;` | **Uses the app input, which may be a live microphone.** It does not select the client’s TCI audio. Refused in CW. |
| `trx:0,true,mic1;` and other sources | Refused: the server has no such inputs to select. |
| `trx:0,false;` | Unkeys at once. Audio still in the buffer is not sent. |
| `tune:0,true;` / `tune:0,false;` | The app's TUNE carrier, at the app's TUNE drive. |
| `drive:0,<0–100>;` | Sets the drive, never above the value last set at the panel. Reading (`drive:0;`) is always answered. |
| `tune_drive:0,<0–100>;` | Bounded by both the operator’s TUNE setting and normal drive ceiling. |
| `tx_enable:0;` | Read only; answered with the truth. |
| `tx_sensors_enable:<bool>[,<ms>];` | While transmitting with real readings from the radio: `tx_sensors:0,<mic dB>,<forward W>,<forward W>,<SWR>;` at the interval (30–1000 ms). |
| `tx_stream_audio_buffering:<ms>;` | 50–500 ms, default 50. |
| `cw_macros:0,<text>;` | Sends the text with the app's keyer, in CW mode. |
| `cw_msg:0,<before>,<callsign>,<after>;` | The same, assembled; `_` for nothing before, `CALL$2` repeats the callsign. |
| `cw_macros_stop;` | Stops the text. |
| `cw_macros_speed:<wpm>;` `cw_keyer_speed:<wpm>;` `cw_macros_speed_up:<n>;` `cw_macros_speed_down:<n>;` | The app's keyer speed, 5–60 WPM. The two speeds are one setting here. |

**Transmit audio.** After `trx:0,true,tci;` the server sends `TX_CHRONO`
frames (stream type 3, header only), each asking for one packet of
`audio_stream_samples` samples in the audio format the client chose; it
asks for the buffering depth at once and then one packet per packet's worth
of time. The client answers each with a `TX_AUDIO_STREAM` frame (type 2).
Sample rates 8, 12, 24 and 48 kHz, one or two channels (channel 0 is the
signal), int16, int24, int32 or float32. The audio is converted to 48 kHz
and enters the transmit chain where the built-in digital modes enter it,
through the TX profile you have selected; nothing is switched for you.
This source excludes the microphone. A request can still key the radio
before audio arrives. The no-audio watchdog applies even to empty packets.

**What takes the key away**, without waiting for the client:

| Event | Bound |
| --- | --- |
| The client disconnects, the socket fails, the server stops, the switch is turned off | at once |
| A malformed TX audio frame, wrong receiver number or oversized packet from the key holder | at once |
| No audio samples from the `tci` source, including a stream of empty packets | 500 ms |
| Transmit audio that is all zeros (`tci` source) | 2 s |
| The app's audio worker falls behind | 60 ms |
| The app stops renewing the TCI audio lease on the radio link | 0.5 s, enforced on the radio's packet thread for TCI audio only |
| One transmission | 120 s (`trx`), 30 s (`tune`), 120 s (one CW text) |
| TX disarmed, TX policy refuses, MOX or STOP TX in the app | at once |

There is no general time-out timer in the app yet, so the 120 s and 30 s
limits belong to TCI and are fixed. FT8, FT4 and most contest exchanges
and a 110.6 s WSPR frame fit; a mode that transmits for longer in one go
(the 300 s sub-modes of Q65 and FST4, for example) is cut at 120 s. The reason for a forced stop is shown
in Settings and written to the unified log under `cat-audit`.

**CW.** CW text is keyed by the same keyer text interface as rigctl's
`send_morse`, so it follows the keyer's speed, weight and break-in
settings and its own refusals (CW mode only, armed, policy). CAT and TCI
use separate key owners. Neither can stop the other’s message. Speed marks
(`<`, `>`) and prosign bars (`|`) inside a text are dropped: the text is
sent at one speed and `|SK|` goes out as the letters S K. Up to eight
texts wait in line. `callsign_send` and `cw_macros_empty` are not sent.

### WS 3.2.1 on macOS

For the ARM build 261010, use TCI Client RX1 with TCI audio and CAT
PTT. Restart WS after changing the audio selection. Its **Tune** button
requests `trx:0,true,tci;` and supplies its own tone. This exercises the
digital audio path. The local HermitSDR TUNE control generates a different
signal and cannot calibrate WS power.

1. Disarm the transmitter. Keep LAN access off and enable local TCI
   transmit only for the bench session.
2. Connect WS alone and start receiving TCI audio. In Settings → CAT,
   select **WS 3.2.1 TX audio compatibility for this connection**.
   The option does not identify or authenticate WS. Verify the client
   before selecting it. A reconnect requires a fresh selection.
3. Leave **Enable Tx** and **Auto Seq** off for a tone test. Follow
   the [hardware gate](TCIBench.md#hardware-gate) before arming.
   After the check, disarm and disable local TCI transmit.

In two isolated WS runs the channel field was unreliable. In a measured
run all 119 packets had invalid channel counts. This option uses an explicit
layout for the selected connection only. It requires receiver zero,
48 kHz float32, no codec, zero CRC, TX audio type, 2,048 declared values
and a 16,448-byte packet. It ignores the header words after the type
and the padding beyond the declared audio. Each of the 1,024 pairs must
match bit for bit, be finite and fit within ±1. A mismatch or switching
the option off during WS audio immediately stops the transmission. A bare
`trx:0,true;` from this connection is refused. The standard decoder,
transmit permission, ARM, policy, lease and watchdogs still apply to
their usual paths. No packet can enable compatibility mode.

## Still refused

Whatever the switch says: `keyer`, `cw_terminal`, `cw_macros_delay`,
`cw_msg` with one argument (callsign correction), `xit_enable` and
`xit_offset` (set), `mon_enable`, `mon_volume`, `tx_footswitch`,
`tx_frequency`, `tx_power` and `tx_swr` as commands. With the switch off,
and for clients on other machines, also `trx`, `tune`, `drive`,
`tune_drive`, every other command beginning `tx_` except
`tx_sensors_enable`, every command beginning `cw_`, and any binary frame
sent by a client (transmit audio).

A refused `trx` is answered `trx:0,false;` and a refused `tune`
`tune:0,false;`. A WSJT-X-class client that asked for transmit waits about
a second for `trx:0,true;`, sees `false`, and reports that it failed to set
PTT — it does not hang. Each refusal is counted in Settings and written to
the unified log under category `cat-audit`. If the operator keys by hand
while a client is connected, the client is told the truth (`trx:0,true;`).

## Receiver audio

The stream is the same speaker mix that Discord and the streaming encoders
take (`audioFanout`): what you hear, after the receiver's filters, noise
reduction and AGC, 12 kHz mono, resampled to the client's rate. The speaker
volume is applied after this tap, so it does not change the stream's level.
While the operator transmits, the mix carries what the other listeners of
that tap get (the transmit monitor, not the receiver).

With two channels both carry that one signal. ExpertSDR3 sends a complex
(I/Q) pair on two channels in DIGL and DIGU; this server does not, so a
client that wants the real signal in those modes should ask for one
channel or take the left.

Each binary frame is a 64-byte little-endian header followed by the
samples:

| Bytes | Field | Value |
| --- | --- | --- |
| 0–3 | receiver | 0 |
| 4–7 | sample rate | as negotiated (IQ: the rate actually sent, below) |
| 8–11 | format | 0 = int16, 1 = int24, 2 = int32, 3 = float32 |
| 12–15 | codec | 0 |
| 16–19 | crc | 0 |
| 20–23 | length | real samples in the payload (frames × channels) |
| 24–27 | type | 0 = receiver IQ, 1 = receiver audio |
| 28–31 | channels | audio 1 or 2; IQ 2 |
| 32–35 | count | IQ: packet counter from 0 (TCI 2.1); audio: 0 |
| 36–63 | reserved | 0 |

The stream types are 0 IQ, 1 receiver audio, 2 transmit audio, 3 transmit
timing marker, 4 line out; this server sends types 0 and 1.

Each client has a queue of 16 packets per stream. A client that reads too
slowly loses the oldest packets first (counted in Settings); one that stops
reading text is disconnected.

## Receiver IQ

`iq_start:0;` streams the receiver's complex baseband: the whole sampled
span, centred on the `dds` frequency, as the radio (or a file replay)
delivers it — before the receiver's filters, noise reduction and AGC, and
before the time machine, so a client always gets the present even while the
operator listens to the past. It is what a skimmer or a recorder wants, and
it is independent of the audio stream: either, both or neither may run, and
each client has its own IQ rate.

Samples are always float32, interleaved I then Q (`channels` 2, `length`
4096, so 2048 complex samples and 16 KiB of data per packet, the data field
of the document's `Stream` struct). Full scale is the radio's own: a
digital full-scale sine from the ADC is magnitude 1. The frame's `count`
word runs from 0 at `iq_start` and increments per packet, so a client can
see where frames were dropped.

The rate is negotiated with `iq_samplerate` from the document's set (48,
96, 192 or 384 kHz) and reached from the radio's rate by the same /2
decimator cascade the receiver uses, so every HPSDR rate (48 kHz × 2ⁿ) can
serve every rate at or below it. The decimation filter attenuates the outer
few percent of the client's span. If the radio runs slower than the client
asked (a 48 kHz radio and a 96 kHz request), the stream runs at the radio's
rate and the header's `sample rate` says so — read the header, not the
`iq_samplerate` reply. Changing the radio's sample rate mid-stream rebuilds
the cascade and drops the partial packet, so no frame mixes two rates.

Each IQ client has its own queue of 16 packets. Blocks cross from the DSP
thread through a 64-block mailbox that never blocks the receiver; a client
that reads too slowly loses the oldest blocks and packets first (counted in
Settings as IQ frames dropped). The stream stops with `iq_stop:0;` or when
the client disconnects; the baseband tap exists only while at least one
client streams.

At 384 kHz the stream is about 3 MB/s per client; on the LAN setting, keep
that in mind for Wi-Fi clients.

## What this was checked against

Read on 2026-09-29 (and the 2.1 document on 2026-11-02 for the IQ stream)
for protocol facts only; no code was copied.

| Source | Used for |
| --- | --- |
| TCI Protocol v2.0, Expert Electronics, 12 January 2024 (github.com/ExpertSDR3/TCI, commit b081213) | Grammar, command names and arguments, the stream header and its enumerations, audio defaults, sensors |
| TCI Protocol v2.1, Expert Electronics, September 2026 (github.com/ExpertSDR3/TCI) | `IQ_SAMPLERATE` rates (48/96/192/384 kHz) and its ignore-and-read-back rule, `IQ_START`/`IQ_STOP`, the `count` word in the stream header, `length` as real samples (complex = length / channels) |
| The handshake of a SunSDR2 PRO running ExpertSDR3, recorded as comments in the Thetis TCI server (ramdor/Thetis, `TCIServer.cs`) | The real order and spelling of the connect burst |
| Thetis `TCIServer.cs` and wfview `tciserver.cpp` | How two other servers answer |
| JTDX `TCITransceiver.cpp` (the WSJT-X family's TCI client) and the eesdr-tci Python library | What clients accept and how they fail |

Where they settle a detail:

- **`channels_count`**, plural. The document says `CHANNEL_COUNT`; the
  recorded ExpertSDR3 handshake, both clients and both servers use the
  plural, and eesdr-tci stops on a name it does not know.
- **`start;` before `ready;`**, with `ready;` last, as in the recorded
  handshake. WSJT-X-class clients learn that the radio is on from `start;`.
- **`protocol:ExpertSDR3,…`**. JTDX compares the program name exactly to
  choose the current argument forms (it then lower-cases mode names itself
  and sends `rx_sensors_enable`). The version is 2.0 because the 1.9 audio
  settings and the 2.0 per-channel sensors are implemented.
- **Upper-case modulation names** from the server (the document's
  examples, the recorded handshake, Thetis, wfview); clients send lower
  case.
- **One command per WebSocket message** from the server. eesdr-tci parses
  each message as a single command; Thetis and wfview send that way.
- **The header is little-endian** and `length` counts real samples: the
  document gives the struct and says complex samples are
  `length / channels`; both clients read it that way.
- **Sensors only after `rx_sensors_enable`**, answered with two arguments
  (eesdr-tci checks the count). `rx_smeter` with three arguments is the
  form clients parse.
- **`vfo = dds + if`**: Thetis applies a client's `if` as centre plus
  offset.
- **A refused `trx` must be answered `trx:0,false;`**: JTDX waits one
  second for the state it asked for and then reports the failure.

## Compatibility and limits

WSJT-X Improved 3.2.1 for macOS received FT8 with an ANAN 7000.
On an earlier Dev build with the per-connection option, WS Tune supplied
audio to a virtual Protocol 1 radio and to an ANAN 7000 on a 40 m dummy
load. The operator observed about 4–5 W on that particular setup. Later
Halt Tx traces showed the client releasing PTT and the radio completing
its transmit tail before disarm. A power meter does not establish symbol
integrity or precise timing. The release build has had no new RF test.

A complete digital exchange, CW with a client, JTDX and MSHV still need
separate checks. Do not infer compatibility from a successful Tune.

Details on which the sources disagree or are silent:

- "FM" in `modulations_list`. The document's example and Thetis list it;
  the recorded SunSDR list has NFM and WFM but no FM. JTDX asks for `wfm`
  or `nfm`, both of which are accepted.
- `rx_smeter` has two arguments in one server (AetherSDR) and three in the
  clients; the document no longer describes it. Three is used.
- Whether ExpertSDR3 itself answers `rx_sensors_enable`; Thetis does not.
  The answer is sent because a client can wait for it.
- The document does not say whether a client may send several commands in
  one message. They are accepted.
- `if` is treated as a RIT equivalent by one server (AetherSDR); here it
  is the dial's offset from the centre, as the document describes it.

Open questions for other clients include

- whether the client waits for a different `device:` name before it
  transmits (the name is unchanged: `HermitSDR`);
- whether header-only `TX_CHRONO` frames are accepted (the document shows
  one structure for every stream; the samples in a request carry nothing);
- whether a client expects its last buffered audio to be sent after
  `trx:0,false;` (here it is not);
- whether a client depends on `callsign_send` or `cw_macros_empty`;
- the level a client's audio arrives at and what the selected TX profile
  does to it.

Also not done: a per-spot colour, the complex audio pair in DIGL/DIGU, the
`count` word on the audio stream, a second transceiver. The IQ
stream has been verified with the loopback client only — not yet with a
skimmer.

Reconfiguring the DX cluster list so that no cluster remains clears the
spot list, TCI spots included.
