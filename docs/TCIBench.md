# TCI transmit bench record · #693

Local TCI transmit is available from 2026.1228_001 and defaults to off.
See the [operator guide](TCI.md#transmit-off-by-default) before changing
permissions. Use an isolated Dev instance for engineering checks.
Record a separate result for each radio and client. Virtual checks
cannot establish RF performance.

## Prior bench evidence

On 27 December 2026 a Dev build with WSJT-X Improved 3.2.1 audio
compatibility received FT8 and sent a Tune tone through an ANAN 7000
into a dummy load. Subsequent Halt Tx traces recorded TCI release and
tail completion before disarm. A slow user-interface acknowledgement
occurred after the release. The tests below remain a checklist for each
new configuration. The observation does not qualify a complete digital
exchange, another client or the public release on hardware.

## Before connecting hardware

- Record the commit, macOS version, client name, exact build and TCI
  support. Record the link protocol and whether it implements the host
  transmit lease. Use only the bench instance. Leave other stations alone.
- Run the automated checks below in a separate checkout, with a private
  SwiftPM scratch directory. They use virtual hardware and loopback sockets.
  The tests choose their own ports and do not talk to the operator's app.

```sh
export SDKROOT="$(xcrun --sdk macosx --show-sdk-path)"
export HERMITSDR_SWIFTPM_SCRATCH_PATH="$(mktemp -d /private/tmp/tci-check.XXXXXX)"
python3 tools/swiftpm.py test --filter 'TCI|TXCoordinatorTests|TXLifecycleTests|HostTXLeaseWireTests'
zsh tools/listener-session-smoke.sh
zsh tools/cw-session-smoke.sh
```

- Start with the radio disconnected and TX disarmed. In Settings → CAT,
  use a free loopback port and keep LAN access off. Close unrelated TCI
  clients. The app has separate server and transmit switches.
- With the server on and transmit off, confirm the connection reports
  `receive_only:true;`, `tx_enable:0,false;` and finishes with `ready;`.
  Confirm receiver audio, tuning and the mode display.
- Verify changing transmit permission disconnects the old session. With
  transmit permission on but TX disarmed the local client must still see
  `tx_enable:0,false;`. A client cannot arm the radio. Confirm that a
  remote peer remains receive-only in the automated tests.

## Hardware gate

Obtain explicit operator approval for this session before arming, keying
or using TUNE. Record the connected radio, TX jack, dummy load and power
meter, band, frequency, drive limit, ARM state and interlocks. Check
exclusive access with the other agents. Keep normal protection and the
operator's stop control available. Do not proceed if the setup, output
path or interlock status is uncertain. Stop and disarm on unexpected RF,
a policy violation or a failure to return to receive.

## WS 3.2.1 compatibility check

On macOS ARM build 261010, use TCI Client RX1 with TCI audio, CAT PTT
and a 1,500 Hz TX offset. Keep Enable Tx and Auto Seq off. The WS Tune
button uses `trx:0,true,tci;`. Use the [per-connection option](TCI.md#ws-321-on-macos)
only after verifying the local client while disarmed. Check the Digital
profile, both drive readings and the physical power meter. A previous
reading from the local carrier does not establish WS output. End with
Halt Tx and immediately disarm. Disarm first if anything is unexpected.
Check for a release, no rekey, and no lingering permission or selection.

## Transmit settings

All features are behind the separate, default-off local TX permission.
There is no TCI password or pairing. While the switch is on, **any local
program connected to the port can request keying when the app is armed**.
Keep the bench account and its local clients under the operator's control.
If a client offers no TCI audio source, do not assume it will send digital
audio. Record its request with TX disarmed first.

| Request | What to check on the approved setup |
|---|---|
| `trx:0,true,tci;` | The client answers TX_CHRONO with audio for transceiver zero. Select the Digital TX profile for the digital test. The app retains the selected profile. |
| `trx:0,true;` | This selects **the app input**, which can be the microphone. Verify the selected source separately. Never substitute this command for a failed digital test. |
| `trx:0,false;` | Ends the transmission immediately through normal radio release. Check the last decoded symbol because buffered samples are discarded. |
| TUNE | Confirm the dedicated, lower TUNE drive limit and the 30 s stop in the virtual tests. Measure the actual drive separately on the approved setup. |
| Drive and speed | Check the operator ceilings, competing-client refusals and the panel readback. A local client can edit these while idle. |
| CW macros and messages | Check text, speed, stop, hang and return to RX. Check that a CAT stop cannot cancel TCI text and vice versa. CW uses the ordinary keyer and its own TCI ownership. |
| TX sensors | Compare forward power and SWR with the radio display and meter. The peak field repeats forward power. Do not record it as an independent peak measurement. |

The link lease and audio-gap watchdog apply to the **TCI audio** path.
The app-input, TUNE and CW paths use their normal coordinator and keyer
rules. Do not infer a half-second link cutoff for these other paths.
Verify the operator's physical means of ending TX before any RF work.

## Evidence to record

| Check | Expected observation | Result / evidence |
|---|---|---|
| Client negotiation | Record device name, start and ready order, key request source, sample rate, channels, format and packet size. | Pending |
| Admission | Refusal while disarmed, inhibited, out of policy or busy. No competing client can take or release the operator's key. | Pending |
| Digital audio | Confirm the requested audio source on the monitor receiver. Record power, frequency, ALC and underruns. Decode a complete FT8 or FT4 cycle on a second receiver. | Pending |
| Release | Confirm return to RX and a complete final symbol. Record the time of the last audio packet relative to client release. | Pending |
| Stream faults | Missing samples stop TX at the 500 ms watchdog, digital silence at 2 s. Malformed or misaddressed frames stop TX immediately. Use virtual fault injection first. | Pending |
| Ownership loss | Disconnect, disable, listener restart, operator stop and disarm each end the transmission. Verify no automatic rekey after reconnect. | Pending |
| Limits | Check the 120 s digital limit and 500 ms link lease in the virtual tests. Log any client mode that exceeds the limit. | Pending |
| End of session | Disarm, disable TCI transmit, disconnect the test client and confirm RX. Save redacted traces and readings. | Pending |

Keep results for Protocol 1 and Protocol 2 separate. Record client versions
individually for WSJT-X Improved, JTDX and MSHV. Record an unsupported
capability as such. Keep personal identifiers and private connection
details out of the handoff. A test passes only when the observed result
matches the expected behavior.
