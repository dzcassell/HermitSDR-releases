# HermitSDR Cloud Router client (#181)

Operate a home HermitSDR receiver from another network without port
forwarding, dynamic DNS or a public address. Both Macs dial out to a HermitSDR
Cloud Router; the router joins the two connections and forwards bytes. The
remote Mac runs its own waterfall, DSP and decoders from relayed I/Q, exactly
as it does with a Hermit Remote server on the LAN (`docs/RemoteOperation.md`).

This is the client for the **pilot** router (private repository
`dzcassell/HermitSDR-Cloud-Router`): one station and one remote session per
router, a station credential and an operator credential issued by the router's
administrator. The travelling Mac never holds the administrator's sign-in.
Accounts, device
enrollment, a station list, direct (QUIC) paths and billing are later
milestones of that repository's design; this client is written so they slot
in behind the same window.

Off by default. Nothing contacts a router until you turn sharing on or press
Connect.

## Station ▸ Cloud Router

**Registration**

- **Router**: the router's host name. It starts as the HermitSDR pilot router,
  `router-p1.hermitsdr.com`, until you save another address; clear the field
  and press Apply to leave it empty. `https` is assumed and required; plain
  `http` is accepted only for a tunnel on this Mac (`http://127.0.0.1:8787`,
  the pilot's SSH forward).
- **Station name**: what the router shows for this station (80 characters).
  Empty uses the connected radio's name.
- **Credential**: the station credential from the router administrator
  (at least 32 characters). Stored in the Keychain.

**Share this station** (the shack Mac)

1. Turn on **Settings ▸ Remote Access ▸ Hermit Remote server** (the window
   offers a button). Note its pairing code and certificate fingerprint.
2. Turn on **Make this station reachable through the router**.
3. Connect a radio. The status line reads *Online* once the router has the
   station.

While a radio is connected the Mac keeps one outbound heartbeat request open
to the router (`?wait=20`): the router holds it for up to 20 seconds and
answers the moment a remote session is reserved, so the station joins without
delay and without polling. A router that predates the held heartbeat answers
at once; the Mac then polls every 2 seconds while idle and every 10 while a
session is relaying. When the router admits a remote session it hands the
station a single-use ticket in the reply; the Mac then opens one WebSocket to
the router and
bridges it to the Hermit Remote server on `127.0.0.1`. Disconnecting the
radio, switching sharing off or quitting tells the router the station is gone,
which closes any session. **Kick** in Settings ▸ Remote Access ends a session
at once.

**Operate a shared station** (the travelling Mac)

1. Enter the same router address, the **operator credential** the router's
   administrator issued for this Mac (at least 32 characters, Keychain), and
   the shack's pairing code. **Check station** asks the router whether its
   station is online and free.
2. **Connect through the router**. The Mac reserves the router's station,
   waits until the router reports that the station has joined the relay, then
   starts an ordinary receive-only Hermit Remote session through it. A router
   without the session-status endpoint cannot say when the station has joined,
   so the session starts at once and relies on the station's 2-second poll.
3. The first connection pins the shack's certificate; the fingerprint is shown
   in the window for comparison with the shack's. **Forget** removes the
   pairing code and the pin.

Disconnect the receiver as usual; the relay session is released with it.

## What the router can and cannot do

| Layer | Who terminates it | What it protects |
|---|---|---|
| HTTPS / WSS to the router | The router (public certificate, system trust) | The station credential, the operator credential and the relay tickets |
| Hermit Remote TLS inside the relay | The two Macs (self-signed shack certificate, pinned by fingerprint) | Every radio byte; the router sees ciphertext |
| Pairing challenge inside that TLS | The shack Mac | Who may receive at all |

- The operator credential reserves a relay leg and reads the state of this
  Mac's own session. It is refused on every administrator and station path,
  and it is not the pairing code.
- The router cannot tune, listen or transmit. Joining a relay grants nothing:
  the remote end still has to pass the pinned-certificate handshake and the
  pairing challenge.
- The shack bridges the relay to one fixed destination, the Hermit Remote
  port on its own loopback interface. Nothing the router or the remote end
  sends can name another host, port or service. Hermit Remote has no transmit
  opcodes, so this path is receive only by construction.
- The pairing code and the certificate pin are stored under the router's
  address (`cloud.<host>`), not under the transient loopback port, and never
  reach the router.
- On the travelling Mac the relay appears as a single-use listener on
  `127.0.0.1` with a random port. It accepts one connection and closes; a
  session nobody claims within 15 seconds is released.

## Limits of this first version

- Pilot admission is a shared secret per device, issued and revoked by hand
  on the router. Accounts and enrolled device keys replace it later.
- One station per router, so there is no station list yet.
- Relayed TCP (WebSocket) only. No direct path, no QUIC, no automatic
  handover; a dropped connection is reconnected by hand.
- The Hermit Remote server's three-strikes cooldown is per source address,
  and every relayed client arrives from `127.0.0.1`: three wrong pairing
  codes through the router pause all relayed pairing for 60 seconds.
- Relay rates and bandwidth are Hermit Remote's: 48, 96 or 192 kHz I/Q,
  about 1.5, 3.1 or 6.1 Mbit/s.

## Implementation

| File | Role |
|---|---|
| `Integration/CloudRouter/CloudRouterProtocol.swift` | Address validation, the pilot API's requests and replies, typed refusals. Pure. |
| `Integration/CloudRouter/CloudRouterTransport.swift` | The network seam, its URLSession implementation and `CloudRelayBridge` (WebSocket ⇄ loopback TCP, one block at a time in each direction so a slow side applies backpressure). |
| `Integration/CloudRouter/CloudRouterConnectors.swift` | `CloudStationConnector` (presence, ticket, bridge to the Hermit Remote port) and `CloudOperatorConnector` (session, relay leg, single-use loopback listener). |
| `App/CloudRouterCenter.swift` | Main-actor owner: preferences, Keychain, status text. |
| `Views/CloudRouterView.swift` | Station ▸ Cloud Router. |

`RemoteAccessServer`, `HermitRemoteConnection` and the wire protocol are
unchanged.

The two connectors and the bridge are actors whose executor is one serial
dispatch queue per connector, so their confinement is compiler-checked and
Network.framework callbacks, delivered on that queue, enter synchronously.
No `@unchecked Sendable` type is added (#61).

## Tests

`python3 tools/swiftpm.py test --filter CloudRouterTests` runs the pure
protocol tests and four loopback tests in which the production connectors,
URLSession transport and bridge talk to an in-process router with the pilot
broker's HTTP and WebSocket surface: bytes in both directions through the
relay, release and reuse, wrong credentials, no station, busy, a station whose
Hermit Remote server is not listening, an unclaimed session, and a router
without session status or the held heartbeat.

`testLiveRouterRelaysBothDirections` repeats the exchange against a real
broker when `HERMIT_ROUTER_LIVE_URL`, `HERMIT_ROUTER_LIVE_TOKEN` and
`HERMIT_ROUTER_LIVE_OPERATOR_TOKEN` are set (a local build of the Go service, or the deployed pilot through its SSH
tunnel). Run it only while no real station is registered.

### In-app end to end on one Mac (Debug builds)

`HERMITSDR_CLOUD_ROUTER` drives two Dev processes without a pointer
(`App/RadioState+DebugCloudRouter.swift`): one shares a receiver, the other
pairs, connects through the router, tunes and disconnects. With a local build
of the Go broker on `127.0.0.1:8787`, any receiver the shack process can reach
(a loopback `rtl_tcp` server will do) and both processes sandboxed to
loopback:

```sh
HERMITSDR_CLOUD_ROUTER="role=station;url=http://127.0.0.1:8787;token=<station token>;radio=rtl_tcp://127.0.0.1:12345;pairing_file=/private/tmp/pairing.txt;seconds=100"
HERMITSDR_CLOUD_ROUTER="role=operator;url=http://127.0.0.1:8787;token=<operator token>;pairing_file=/private/tmp/pairing.txt;hz=14250000;tune_at=22;seconds=50"
```

Use throwaway router credentials only. Both roles log `[cloud-router]` lines
and put back the switches they turned on. The sandbox must also allow the
`/private/var/run/mDNSResponder` socket, or pass nothing and rely on the
listener's fallback below.

Result on 2026-11-28 (macOS 27.2, fake `rtl_tcp` receiver at 1.536 MS/s,
router branch `feature/2-operator-admission` with a named operator device
credential): station online about a second after the radio connected; the
operator was paired, pinned and receiving about one second after Connect;
192 kHz I/Q for 50 s, 9,221 frames, 0 sequence errors; a tune on the operator
side reached the receiver as `frequency = 14250000`; disconnecting released
the route, the station returned to ready, and the router's activity list read
"Session reserved by travel-mbp". The live relay test also passes against the
router as deployed on that date (`6520933`: operator credential, no session
status, no held heartbeat). An earlier run of the same recipe used the
administrator sign-in, which this client no longer supports.

Two faults in existing code surfaced and are fixed on this branch:

- **TLS identity could not be created on macOS 27.** `SecItemAdd` of the
  private key fails with -34018 (missing entitlement) in a Developer ID build,
  so neither the Hermit Remote server nor the Control API could start on a Mac
  without an existing identity, and each attempt left a certificate without a
  key. The key is now imported into the login keychain when that happens, the
  certificate is added only after the key, and the identity is looked up from
  its exact certificate. A label query for an identity is no longer trusted:
  the login keychain ignores the label and returns the first identity it has,
  which on a developer's Mac is a code-signing identity.
- **The Hermit Remote listener died when Bonjour was refused** (Local Network
  permission denied or unanswered). It now restarts without the advertisement,
  which manual, overlay and Cloud Router connections do not need.

Not covered by software tests: two real Macs on separate networks, a real
radio, the Cato-restricted public entry point, and behaviour on a lossy or
proxied network.
