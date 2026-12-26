# KiwiSDR / Web-888 network receiver

HermitSDR can receive from a **KiwiSDR** (or a Web-888 that speaks the same
control surface): a small networked HF receiver that exposes one ~12 kHz
channel over a WebSocket. The radio does not have to be on your desk.

This is the second part of "network receivers" (#472). rtl_tcp shipped
earlier. A KiwiSDR beside a local radio is the **Receiver Compare** window,
described below (#602). SpyServer is not built; it is carried on #573.

It is **receive-only**. No transmitter object exists for a KiwiSDR: ARM,
PTT, TUNE and drive stay closed.

> **How far this has been tested.** Every automated test runs against a
> loopback server inside HermitSDR's own test suite. The contributor
> connected the first build to one public KiwiSDR, once, on 2026-11-27:
> the WebSocket upgraded, the server sent `MSG` (including `sample_rate`)
> as a **binary** frame whose payload starts with `MSG`, then IQ `SND`
> frames about every 43 ms, with gaps up to roughly 120 ms and an
> occasional pair of frames in one instant; sequence numbers were
> continuous, and audio and the waterfall stuttered until playout was
> paced. Everything added since then (Keychain passwords, the idle limit,
> tuning rate limit, the messages for a kick or a time limit, the handling
> of odd sample rates and frames) has been run against the loopback server
> only, never against a real receiver.

## Connect

1. Open **Connect** and type the address into **Direct IP connection**:

   | You type | Meaning |
   | --- | --- |
   | `kiwi://192.168.1.50` | port 8073, the usual default |
   | `kiwi://kiwi.example:8074` | a name and another port |
   | `kiwi://[2001:db8::10]:8073` | an IPv6 address, in square brackets |
   | `kiwi://:secret@host` | password `secret`, saved in the Keychain (see below) |
   | `kiwisdr://host` / `web888://host` | the same scheme under another name |

2. Press Return. The address is remembered.

**Passwords.** Type a password once, as `kiwi://:password@host:port`. It is
stored in the macOS Keychain for that host and port, and the field then
shows `kiwi://host:port`: the password is not kept in the remembered
address, in settings files or anywhere on screen. Later, `kiwi://host:port`
alone uses the saved password. `kiwi://:@host:port` removes it. A password
containing a space, tab or line break is refused, because it cannot be sent
to the receiver in one piece.

HermitSDR connects to the SND WebSocket, asks for **IQ** mode (not the
server's own demodulator), and resamples the ~12 kHz channel to 48 kHz for
the normal receive chain, waterfall and decoders. The S-meter comes from
the SND header. The session opens on the frequency the dial shows.

Connecting takes at most ten seconds: four for the connection and six for
the receiver to answer. A receiver that refuses the connection is reported
at once.

## Saved receivers

Under the address field, **Saved KiwiSDR receivers** keeps your own list on
this Mac, so an address you use often does not have to be typed again.

- **Add Typed Address** saves the address now in the Direct IP connection
  field.
- **Paste List** and **Open List…** add many at once, from the clipboard or
  from a text or CSV file. One receiver per line: an address, then
  optionally a name, a location and notes, separated by commas or tabs.

  ```
  # lines starting with # are ignored
  kiwi://harbour.example:8073, Harbour Loop, North coast, quiet at night
  192.0.2.44, Hilltop
  http://ridge.example.net:8074/?f=7100lsb
  ```

  A bare `host` or `host:port` and a browser address are accepted as well as
  `kiwi://`. Lines that are not an address and receivers already in the list
  are skipped, and the line under the buttons says how many of each. The
  list holds 500 receivers.
- The **filter** (shown once the list has more than four entries) keeps the
  rows whose name, location, notes or address contain every word you type.
- **Connect** on a row does exactly what typing that address and pressing
  Connect does. **Remove** takes the row off the list.
- **Copy List** puts the whole list on the clipboard as tab-separated text,
  which Paste List reads back.

**Passwords are never part of the list.** A password inside a pasted address
is dropped and counted; type it once in the address field as
`kiwi://:password@host:port` to save it in the Keychain.

**There is no browser of public receivers, on purpose.** HermitSDR reads no
public receiver directory. When this was looked into (2026-12-05) no
directory operator had published permission for an app to read its list:
the KiwiSDR project's site states that its pages "may not be used elsewhere
without permission" (<http://kiwisdr.com/>, <http://kiwisdr.com/quickstart/>)
and documents no interface for reading the list, and Receiverbook
(<https://www.receiverbook.de/impressum>) publishes no terms for reuse. Find a receiver in your web
browser, on the project's own list, and copy its address here. Listing and
filtering have been tested with invented entries; the panel itself has been
compiled but not yet looked at on screen.

## A shared receiver

Most KiwiSDRs belong to someone else, have only a few channels, and are
shared with whoever else is listening. HermitSDR treats every KiwiSDR that
way:

- **Tuning is paced.** However fast you turn the dial, the receiver is
  sent at most eight retunes a second, and always the frequency you
  stopped on.
- **Nothing scans it.** The Bookmark Scanner, Search Scan and Seek, the FM
  DX scan, the ALE channel scan and the band scout sweep refuse to start,
  and say why.
- **Nothing runs unattended.** Recording Schedule entries are skipped and
  Receive Watch will not arm while a KiwiSDR is the connected radio. You
  can still record by hand.
- **An idle session ends.** If nobody clicks, types, scrolls or tunes in
  HermitSDR for a set time, the session is ended with a message, so an app
  left running does not hold a channel indefinitely. The time is in
  **Settings ▸ Hardware ▸ KiwiSDR ▸ End when idle for**: 60 minutes unless
  you change it, from 10 minutes to 8 hours. Tuning from a logging program
  over CAT, the Control API or a remote client does not count as someone
  being there.
- HermitSDR identifies itself to the receiver as `HermitSDR`. It sends no
  callsign or location, has no directory of public receivers, and does not
  reconnect by itself.

## When the session ends

HermitSDR disconnects and shows the reason; it never sits "connected" to a
stream that has stopped. The messages:

| What happened | What you read |
| --- | --- |
| Every channel is taken | The KiwiSDR is busy (all *n* channels taken). |
| Wrong or missing password | The KiwiSDR password was refused. To save a new one, type the address once as kiwi://:password@host:port. |
| The owner's time limit ran out | The KiwiSDR ended the session (time limit). |
| The owner ended it | The KiwiSDR administrator ended the session. |
| The receiver says it is down | The KiwiSDR reports it is down. |
| The receiver points elsewhere | The KiwiSDR redirected this client. (HermitSDR does not follow it.) |
| The connection dropped | The connection to the KiwiSDR was lost: *reason*. |
| Samples stopped arriving | The KiwiSDR stopped sending samples. |
| It sent compressed audio | The KiwiSDR is sending compressed audio, which HermitSDR cannot use, so the session was ended. |
| It sent audio, not IQ | The KiwiSDR is sending its own demodulated audio instead of IQ samples, which HermitSDR cannot use, so the session was ended. |
| It named an impossible sample rate | The KiwiSDR reported a sample rate HermitSDR cannot use (*value*). It accepts 8 to 48 kHz, so the session was ended. |
| Nobody used the app | The KiwiSDR session was ended after 1 hour with nobody using HermitSDR, so the channel on the shared receiver is free for another listener. Connect again to go on listening. The time is set in Settings ▸ Hardware ▸ KiwiSDR. |

## What to expect

- **One channel, about 12 kHz wide.** This is not a wide IQ tap like
  rtl_tcp; the dial moves the Kiwi's channel, and HermitSDR demodulates
  inside it.
- **Sample rate** is fixed at 48 kHz on the Mac (×4 from the Kiwi's
  ~12 kHz). The server sends that audio in ~43 ms frames, sometimes two
  at once. HermitSDR holds about 200 ms and plays it out steadily, so
  those bursts do not overrun the receiver.
- **Tuning range** in the UI is 10 kHz–30 MHz; the server decides what is
  open.
- **Settings ▸ Hardware ▸ KiwiSDR** shows the receiver's address and
  version, the two sample rates, and how much was lost: frames dropped,
  samples discarded to catch up, and gaps in the receiver's frame numbers.

## Receiver Compare: a KiwiSDR beside your own radio

**Radio ▸ Multi-Receiver & Displays ▸ Receiver Compare** plays your local receiver and one KiwiSDR or
Web-888 on the same signal, so you can tell local noise from band
conditions. It is the first part of #602.

> **How far this has been tested.** The delay, the A/B switch, the
> follow rule and the delay measurement are covered by automated tests,
> and the whole path was run against the loopback server inside
> HermitSDR's test suite. **It has not been tried with a real KiwiSDR, a
> real radio or real speakers.** How large the delay to a distant receiver
> is, and how steady, has not been measured, and **Estimate** has only
> ever been given generated audio.

1. Connect your own radio as usual.
2. Open **Radio ▸ Multi-Receiver & Displays ▸ Receiver Compare**, type the remote receiver's address
   (`kiwi://host:port`, with a password the same way as in Connect) and
   press **Connect**. Nothing connects before that, and nothing reconnects
   afterwards.
3. Use **Listen to** to switch between **A · Local** and **B · Remote**.

What the window shows and does:

- **Two receivers, labelled.** Each shows its name or address, frequency
  and mode, whether audio is arriving (Live, No audio, Paused), its signal
  strength and its audio level. Both are measured all the time, whichever
  one you are listening to. The two S-meters are calibrated separately:
  compare how each moves, not the two numbers.
- **Follow frequency / Follow mode.** With these on, the remote takes your
  dial (plus RIT while RIT is on) and mode once the dial has been still
  for about half a second. Through a transverter or converter the remote
  takes the RF frequency on your dial, not the radio's IF, and the other
  sideband when the converter inverts. With
  them off, the remote keeps its own frequency and mode, which you set in
  the window. Following never moves the remote while a scan is running,
  and it leaves the remote where it was when your dial is outside
  10 kHz–30 MHz or your mode is FM or wide FM, which do not fit a 12 kHz
  channel. The window says so when that happens.
- **Delay.** Audio from a remote receiver arrives late. Move the slider to
  the right to hold the local audio back until the two line up, by up to
  3 seconds; to the left to hold the remote back instead. The window shows
  what is applied ("Local delayed 250 ms") and **Reset** removes it. Set
  it by ear, or press **Estimate** for a measured starting point.
- **Estimate.** Compares the loudness rhythm of the last ten seconds of
  both receivers' audio (the rise and fall of speech or music, not the
  waveform, because the two receivers filter and level the signal
  differently) and looks for the one delay, up to 3 seconds either way,
  at which they line up. When there is one clear answer it shows, for
  example, "About +420 ms (good match). Applied." and sets the delay to
  it, in the slider's 10 ms steps; a plus sign means the remote is the
  late one. Otherwise it says "No clear match" and leaves the delay as
  you had it. Expect no clear match on a steady tone, a string of
  identical dits, noise, silence on either side, two receivers that are
  not on the same signal, or a delay of more than 3 seconds. It needs both
  receivers to have been live for about 6 seconds without a break, uses
  only audio already received, sends nothing to either receiver, and runs
  only when you press the button: the delay never changes by itself. You
  can still move the slider afterwards. In the automated tests, with
  generated speech-like audio at different sample rates, gains and
  filters, with added noise and with blocks arriving unevenly, the answer
  was within 1 ms of the true delay; on real receivers, where the network
  delay itself wanders, it will be coarser, and that has not been
  measured.

What changes while a comparison runs, and what does not:

- Your radio is not touched: the dial, mode, filter, decoders, recordings
  and streams go on as before, and they carry the local receiver only.
- The **main speaker output is silent** and the local receiver is heard
  through the comparison switch instead, so that it can be delayed. Your
  volume and mute apply to it. If the radio's own audio output is on as
  well (**Radio audio output** on an ANAN, or the HL2 audio codec board),
  it plays the same audio as the comparison speaker: the selected receiver,
  with the same delay. Its own level applies, not the Mac's volume and
  mute. A sub-receiver sent to its own output device is not part of the
  comparison and is left as it is.
- While you transmit, the comparison is silent and the main speakers
  return, so sidetone and the transmit monitor are heard as usual. Hearing
  your own signal on the remote receiver is not offered.
- The comparison ends, the remote channel is given back and the speakers
  return to normal when you press **Disconnect**, close the window,
  disconnect your radio, or when the remote receiver ends the session
  (busy, password refused, time limit, connection lost, audio stopped, or
  the idle limit below). The reason is shown. A remote receiver that is
  busy or unreachable never affects your own radio.

The remote receiver is treated as in the rest of this page: tuning is
paced, nothing scans it, nothing reconnects, and the session ends when
nobody has clicked, typed or scrolled in HermitSDR for the time set in
**Settings ▸ Hardware ▸ KiwiSDR ▸ End when idle for**. Turning the dial by
hand, including with a hardware tuning knob that sends no click or key,
counts as well; CAT, scans and other automatic tuning do not. A
transverter offset is not applied when following.
The receiver that is already your connected radio cannot be compared with
itself.

## What is not there

- The server's own waterfall (`W/F`) as a display source.
- A saved-receiver list (one address is remembered; passwords are kept in
  the Keychain per host and port).
- Auto-reconnect and a public Kiwi directory.
- In Receiver Compare: a delay that tracks by itself (Estimate measures
  once, when asked), a waterfall for the remote receiver, mixing both receivers at once or left / right, and
  diversity reception. These are follow-ups on #602.
- Compressed (ADPCM) audio, and `wss://` (TLS) connections.
- A warning before the idle limit ends a session.
- SpyServer: not built, carried on #573.

## For developers

- `HermitSDR/Protocol/Kiwi/KiwiProtocol.swift`: address parsing, `SET` /
  `MSG` text, SND frame codec, rate plan, password rules, the idle limit.
- `HermitSDR/Protocol/Kiwi/KiwiLink.swift`: the `HPSDRLink`.
- `HermitSDR/Protocol/RadioProfile.swift`: `isSharedPublicReceiver` and
  `sharedReceiverRefusal`, the one place the "no scanners, nothing
  unattended" rule lives.
- `Tests/DSPTests/KiwiLoopbackServer.swift` and `KiwiTests.swift`.
- Receiver Compare: `HermitSDR/App/ReceiveCompare.swift` (delay, A/B
  switch, follow rule, and what the radio's own output plays), `ReceiveCompareDelay.swift` (the envelope rings
  and the delay estimate), `ReceiveCompareService.swift` (the second link
  and its receive chain), `ReceiveCompareModel.swift` and
  `Views/ReceiveCompareView.swift`; `Tests/DSPTests/ReceiveCompareTests.swift`
  and `ReceiveCompareDelayTests.swift`.

The socket is Network.framework, not URLSession. KiwiSDR speaks plain
`ws://`, and App Transport Security refuses that on URLSession.

`connect` blocks its caller, like every radio link's, for at most the ten
seconds above. What the server sends is bounded before it is used: a
`sample_rate` outside 8–48 kHz refuses the session, one SND frame holds at
most 4,096 I/Q pairs, a `MSG` is read as at most 64 short tokens, and at
most 16 frames wait between the socket and the resampler.

## Sources

Where the protocol facts in this code came from, as the contributor
(rezolytics) stated it on pull request #544:

- The client was written in a Cursor session. The prompt did not include
  kiwiclient, the KiwiSDR server or OpenWebRX, and the recorded fetches
  did not open those repositories.
- John Seamons' forum post
  [About Python KiwiClient](https://forum.kiwisdr.com/index.php?p=/discussion/2269/about-python-kiwiclient-kiwi-api-question),
  a public forum thread, gave the connect sequence:
  `ws://host:8073/<id>/SND`, `SET auth`, `SET AR OK`, `SET mod`,
  `SET keepalive`, and `MSG` replies mixed with binary `SND`.
- Two web searches led to two third-party writeups that were then used as
  protocol notes: [OnAir's `docs/kiwisdr.md`](https://github.com/adswill/OnAir/blob/main/docs/kiwisdr.md)
  and the protocol section of
  [radiolab81/ESP32_KiwiSDR](https://github.com/radiolab81/ESP32_KiwiSDR).
  OnAir's page says its message tags, `SET` commands, `SND` layout and
  error names were read from kiwiclient, and that `inactivity_timeout` and
  `kick_by_admin` are assumptions. The ESP32 page says its protocol section
  is derived from kiwiclient's `kiwi/client.py`, `kiwi/wsclient.py` and
  `kiwirecorder.py`.
- The startup `SET` list, the fatal `MSG` keys, the flag bits, the S-meter
  formula `0.1 × raw − 127` and the two `SND` paths came from those two
  writeups, not from the forum post alone.
- The 10-byte GPS block came from HermitSDR's own `kiwi` WAV stamp, in
  `docs/IQImport.md`.
- One live public receiver, after the first build, was where the binary
  `MSG` frames, the flags `0x08` and `0x0d`, the 512-pair `SND` frames and
  the sample rate near 12 kHz were checked.

The KiwiSDR server is AGPL and kiwiclient is GPL. By the contributor's own
account the two writeups are derived from kiwiclient's source, so this part
of HermitSDR was not written from public documentation alone, which is the
project's usual rule. The project owner reviewed that and accepted the code
as it stands.

The fixes made after review (passwords, session-end messages, sample-rate
checks, tuning rate limit, idle limit, bounds) used no further protocol
source: they were written from the contributor's code, his statement above
and the review, and tested against the loopback server.
