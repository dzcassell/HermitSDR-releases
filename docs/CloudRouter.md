# HermitSDR Cloud Router client (#181, #570)

Operate a home HermitSDR receiver from another network without port
forwarding, dynamic DNS or a public address. Both Macs dial out to a HermitSDR
Cloud Router; the router joins the two connections and forwards bytes. The
remote Mac runs its own waterfall, DSP and decoders from relayed I/Q, exactly
as it does with a Hermit Remote server on the LAN (`docs/RemoteOperation.md`).

This is the client for the **pilot** router (private repository
`dzcassell/HermitSDR-Cloud-Router`). A router can front several stations, and
each takes one remote session at a time. A station either enrolls itself
while the router's administrator has enrollment open, or uses a station token
the administrator issued. An operator uses an operator credential from the
administrator and picks one of the stations the administrator has given that
credential access to. The travelling Mac never holds the administrator's
sign-in. Accounts, direct (QUIC) paths and billing are later milestones of
that repository's design; this client is written so they slot in behind the
same window.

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
- **Enrollment**: **Enroll this station** registers this Mac with the router
  by itself. Ask the router's administrator to open enrollment first
  (Manage Tokens ▸ Open enrollment; it stays open for 15 minutes), then press
  the button. HermitSDR makes a random station ID for this installation and a
  random 32-byte credential, saves the credential in the Keychain for this
  router address, and only then sends both to the router. The window shows
  the **Station ID** with a Copy button: send it to the administrator, who
  checks it with you before giving any operator access. A new station starts
  with no operator access at all. The ID is not a secret and is used for
  nothing else; it is not derived from the Mac, the radio or your call sign.
- **Station token**: for a router without self-enrollment, or when the
  administrator created the station for you, paste the station token they
  sent (at least 32 characters). Stored in the Keychain for this router
  address.
- **Replace…**: when the administrator generates a new token for your
  station, the earlier credential stops working at that moment. The sharing
  line then says the router refused the station's credential, and a
  **Replacement** field appears: paste the new token and press Save. It is
  stored in place of the earlier credential and the station reconnects with
  it. The Station ID stays the same.
- The station ID and the enrollment belong to this Mac. They are not part of
  a settings export, and a file that carries another Mac's is not believed.
- **Remove** deletes this station's credential for this router from the
  Keychain. If an enrollment is still waiting for its answer, a late answer
  is ignored. The router still knows the station under its ID, so sharing again
  needs a replacement token from the administrator.

What the window says when enrollment does not go through:

| The router answers | The window says | What to do |
|---|---|---|
| Enrollment is closed (403) | The router is not accepting new stations right now | Ask the administrator to open enrollment, then press Enroll again |
| Conflict (409) | The router already has this station ID or credential under a different registration | Ask the administrator for a replacement station token and paste it |
| Full or unavailable (503) | The router cannot add a station right now | Try later, or ask the administrator |
| Not found / not allowed (404, 405) | This router is an older version without self-enrollment | Ask the administrator for a station token and paste it |
| Too many attempts (429) | The router is turning away repeated attempts | Wait a minute |
| No answer | No answer from the router | Press Enroll again |

Pressing **Enroll again** after a lost answer sends exactly the same station
ID and credential, and the router answers the same way whether or not the
first request arrived, also after the administrator's 15 minutes have run
out. The station is never enrolled twice. HermitSDR repeats an unanswered
request twice by itself before it asks you. Until the router has confirmed
the enrollment, the credential is not used for anything else.

Every credential is kept for the router address it was saved for (scheme,
host and port) and is sent only there. Changing the Router field to another
router shows that router's own saved state; a credential saved by an earlier
version stays with the router that was configured when you updated. If a
router address answers with a redirect to a different address, the request
is not followed and nothing is sent there.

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

1. Enter the same router address and the **operator credential** the router's
   administrator issued for this Mac (at least 32 characters, Keychain).
   **Check stations** asks the router which stations this credential may use
   and whether the chosen one is online and free.
2. Pick the station in the **Station** menu. It lists only stations the
   administrator has given this operator access to; the choice is remembered
   for this router address. A router that predates the station list has one
   station, and the menu is not shown. Enter that shack's pairing code: each
   station has its own pairing code and its own pinned certificate, stored
   under the router address plus the station ID, so one station's code is
   never offered to another.
3. **Connect through the router**. The Mac reserves the chosen station,
   waits until the router reports that the station has joined the relay, then
   starts an ordinary receive-only Hermit Remote session through it. A router
   without the session-status endpoint cannot say when the station has joined,
   so the session starts at once and relies on the station's 2-second poll.
4. The first connection pins the shack's certificate; the fingerprint is shown
   in the window for comparison with the shack's. **Forget** removes the
   pairing code and the pin.

Disconnect the receiver as usual; the relay session is released with it.

If the router refuses the operator credential, the window says so in its own
words: the administrator may have replaced or revoked it (remove it and save
the new one), or has not yet given a new operator access to any station.

## What the router can and cannot do

| Layer | Who terminates it | What it protects |
|---|---|---|
| HTTPS / WSS to the router | The router (public certificate, system trust) | The station credential, the operator credential and the relay tickets |
| Hermit Remote TLS inside the relay | The two Macs (self-signed shack certificate, pinned by fingerprint) | Every radio byte; the router sees ciphertext |
| Pairing challenge inside that TLS | The shack Mac | Who may receive at all |

- The operator credential lists the stations it may use, reserves a relay
  leg and reads the state of this Mac's own session. It is refused on every
  administrator and station path, and it is not the pairing code.
- The station credential (the enrolled secret or a station token), the
  operator credential and the pairing code are three separate Keychain items
  per router address. Replacing or removing one leaves the others alone.
- The router cannot tune, listen or transmit. Joining a relay grants nothing:
  the remote end still has to pass the pinned-certificate handshake and the
  pairing challenge.
- The shack bridges the relay to one fixed destination, the Hermit Remote
  port on its own loopback interface. Nothing the router or the remote end
  sends can name another host, port or service. Hermit Remote has no transmit
  opcodes, so this path is receive only by construction.
- The pairing code and the certificate pin are stored under the router's
  address and the station ID (`cloud.<host>` for the default station,
  `cloud.<host>/<station id>` for any other), not under the transient
  loopback port, and never reach the router.
- On the travelling Mac the relay appears as a single-use listener on
  `127.0.0.1` with a random port. It accepts one connection and closes; a
  session nobody claims within 15 seconds is released.

## Limits of this first version

- Pilot admission is a secret per device. A station can make its own by
  enrolling; an operator's is issued by the administrator, who also decides
  which stations it may use. Accounts replace this later.
- A replacement station token travels from the administrator to the owner by
  hand (the router shows it once); there is no in-band rotation.
- Enrollment and credentials need `https`, or plain `http` to a tunnel on
  this Mac (`127.0.0.1`), as for every other router request.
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
| `Integration/CloudRouter/CloudRouterConnectors.swift` | `CloudStationConnector` (presence, ticket, bridge to the Hermit Remote port; stops on a refused credential) and `CloudOperatorConnector` (session for the chosen station, relay leg, single-use loopback listener). |
| `Integration/CloudRouter/CloudRouterAccount.swift` | What is saved (#570): the installation ID, credentials per router origin and role, the enrollment record and its retry, the operator's station choice. The secret store is injected; the app passes the Keychain. |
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
protocol tests and the loopback tests in which the production connectors,
URLSession transport and bridge talk to an in-process router with the pilot
broker's HTTP and WebSocket surface: bytes in both directions through the
relay, release and reuse, wrong credentials, no station, busy, a station whose
Hermit Remote server is not listening, an unclaimed session, and a router
without session status or the held heartbeat.

For #570 the in-process router also has the fleet's enrollment, token and
station-list behaviour (written from the router's `fleet.go` and `tokens.go`),
and the tests use an in-memory secret store, never the Keychain:

- the enrollment request byte for byte, and every reply code as a typed
  refusal with its own sentence;
- the secret is saved before the first request (a Keychain that refuses the
  write means nothing is sent); a lost reply leaves the enrollment pending
  and unused; a restarted client repeats the same ID and secret and is
  confirmed after the window has closed; the router holds one station;
- closed, conflict, full, rate-limited and older-router answers, and the
  manual station token still working on an older router;
- a replaced or revoked credential: the connector reports
  `credentialRefused` once, sends no further heartbeat and no goodbye with
  it, the pasted replacement is stored in place of the bootstrap secret and a
  new connector comes up ready; the operator credential is untouched;
- credentials, the station choice and the pairing key are per router origin
  (and per station ID for pairing); a credential saved by an earlier version
  moves to the configured router once;
- a router that redirects every request to another origin: enrollment,
  heartbeat, operator requests and the relay handshake are refused and the
  other origin receives no request at all (the test fails if the redirect
  guard is taken out);
- the station list, the `station` parameter on status, reservation and
  session requests, a session relayed to a listed station, the default
  station without the parameter, an unknown station, a station the operator
  is not granted, and the default-only fallback on a router without a list.

`testLiveRouterRelaysBothDirections` repeats the exchange against a real
broker when `HERMIT_ROUTER_LIVE_URL`, `HERMIT_ROUTER_LIVE_TOKEN` and
`HERMIT_ROUTER_LIVE_OPERATOR_TOKEN` are set (a local build of the Go service, or the deployed pilot through its SSH
tunnel). Run it only while no real station is registered.

`testLiveRouterEnrollsReplacesRevokesAndListsStations` runs the #570 flows
against a real router on this Mac when `HERMIT_ROUTER_ENROLL_URL`,
`HERMIT_ROUTER_ENROLL_ADMIN_USER` and `HERMIT_ROUTER_ENROLL_ADMIN_PASSWORD`
are set. It refuses any host but `127.0.0.1` / `localhost`. The router needs a
state directory (enrollment is stored in SQLite); the administrator sign-in
is used by the test alone, to press the Manage Tokens buttons:

```sh
go build -o /private/tmp/hermit-router ./cmd/hermit-router      # in the router checkout
mkdir -p /private/tmp/router/creds /private/tmp/router/state && cd /private/tmp/router
for f in admin-password station-token operator-token; do
  head -c 32 /dev/urandom | od -An -tx1 | tr -d ' \n' > creds/$f; done
CREDENTIALS_DIRECTORY=$PWD/creds STATE_DIRECTORY=$PWD/state HERMIT_ADMIN_USER=tester /private/tmp/hermit-router &
HERMIT_ROUTER_ENROLL_URL=http://127.0.0.1:8787 HERMIT_ROUTER_ENROLL_ADMIN_USER=tester \
  HERMIT_ROUTER_ENROLL_ADMIN_PASSWORD="$(cat creds/admin-password)" \
  python3 tools/swiftpm.py test --filter CloudRouterTests/testLive      # in the HermitSDR checkout
```

The router listens on `127.0.0.1:8787` only; check that nothing else (the
pilot's SSH tunnel) holds that port first.

Result on 2026-12-08 (macOS 27.2, router branch `codex/manage-tokens` at
`af211c8`, built with Go 1.27.4): enrollment refused while closed; enrolled
with the first answer discarded, pending, then confirmed by the retry after
the window was closed again; the same ID under another secret refused as a
conflict; heartbeats accepted with the bootstrap secret; a new operator saw
no station until granted, then exactly the enrolled one; 256 KiB echoed both
ways through a session to that station (a secondary station, not the
default); after Generate token the station reported the refused credential,
and came back ready with the pasted replacement; after Revoke it was refused
again and the list showed it offline. The router's log held station IDs and
operator names and no credential.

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

A station spec without `token=` enrolls itself (open enrollment on the router
first), and an operator spec with `station=<id>` picks that station from the
router's list. These two options were added for #570 and have not been run
in the app yet.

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
proxied network. For #570 in particular: the window itself (enrollment,
replacement and the station menu were tested below the window, not by
clicking), a receive session in the app to an enrolled secondary station,
and enrollment through the public HTTPS entry point.
