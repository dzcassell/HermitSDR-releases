# 4O3A Antenna Genius

HermitSDR can show and switch a 4O3A Antenna Genius (the antenna switch also
sold for FlexRadio stations), and can select the antenna for the band the
radio is on. It is a driver in [Station Devices](StationDevices.md)
(issue #478).

**Not verified on hardware.** Everything here was written from 4O3A's
published document and tested against a simulated switch. Nobody has yet
tried it on a real Antenna Genius.

## Set it up

1. Open **Station → Control Devices → Station Devices** and press **Add…**.
2. Choose the driver **4O3A Antenna Genius**. While the form is open,
   HermitSDR listens for switches on your network; click yours to fill in its
   address. You can also type the address. The port is 9007.
3. Leave **Access code** blank on your own network. The switch asks for a code
   only when you connect from outside it.
4. Press **Add**. The ports, antennas and band table appear in a few seconds.

To let HermitSDR change antennas by itself, go to **Band follow**: choose the
port this radio is wired to, choose an antenna for each band, then turn on
**Follow the radio's band**. It is off until you do.

**Demo antenna switch** adds a simulated switch, so you can try all of this
with no hardware and no network.

## What the panel shows and does

- For each port: the band, the receive and transmit antenna, AUTO, and whether
  the switch says the port is transmitting or inhibited.
- Click an antenna to put it on that port. **RX** beside a name means the
  switch does not allow transmitting on it on this band; a click then changes
  only the receive antenna and leaves the transmit antenna where it is.
- **No antenna** takes the port off every antenna.
- **AUTO** lets the switch pick the port's band from its own band source.

A change is refused, with the reason in the hover text and the device log,
when:

- the radio is transmitting. This includes TUNE, the radio's internal antenna
  tuner, and the end of an over, when the last of your audio and a roger beep
  still go out after you release the key. Changes are allowed again a quarter
  of a second after the transmitter is really off. The internal tuner is
  known only once the radio reports it, so do not change antennas in the moment
  you start it;
- the switch reports that the port is transmitting;
- the switch reports that the port is inhibited (taking a port off its antenna
  is still allowed);
- the antenna is on the other port;
- the switch does not allow the antenna on this band.

## Band follow

- The antenna is changed once each time the radio changes band. An antenna you
  click stays until the next band change, also through a lost connection, an
  AUTO change or an edit of another band's row. Tuning inside a band, or
  between bands, sends nothing.
- Changing the antenna chosen for the band you are on, the port, or turning
  band follow on applies the choice straight away.
- The switch's own band table decides which band a frequency is in.
- The port follows the transmit frequency. Under split across two bands, the
  receive antenna is the one chosen for the receive band.
- With AUTO off, HermitSDR sets the band and the antenna. With AUTO on, the
  switch keeps picking the band; HermitSDR waits until the switch reports the
  radio's band and then sets only the antenna.
- A band with no antenna chosen keeps the antenna it has.
- If a change cannot be made, the panel and the TX interlock strip show a
  **warning**, and the change is made as soon as the switch allows it. Waiting
  for a transmission to end is not a warning. An antenna switch never blocks
  transmitting from HermitSDR, not even when it is offline.

The transmit rule uses HermitSDR's own transmitter state. If you key the radio some
other way, such as a paddle in the radio's own jack, HermitSDR relies on the
switch reporting that its port is transmitting. Wire the PTT line to the
switch as 4O3A describes.

## Network and access code

- HermitSDR never broadcasts to look for a switch. It listens on UDP 9007 only
  while the device form is open on this driver.
- A configured and enabled switch has one TCP connection to its address.
  With none configured there is no connection and nothing listens.
- The access code is kept in the macOS Keychain. It is sent once per
  connection, only if the switch asks, and never written to the log or the
  settings. The protocol sends it unencrypted, so use a VPN from outside.

## Protocol source

| | |
| --- | --- |
| Title | Antenna Genius API v4 (4O3A `genius-api-docs` wiki) |
| Publisher | 4O3A Signature |
| Version | Wiki revision `8427d87`, 2024-09-30; its examples show firmware 4.0.22 |
| URL | <https://github.com/4o3a/genius-api-docs/wiki> |
| Read | 2026-12-15 |

Commands HermitSDR sends: `auth code=`, `info get`, `band list`,
`antenna list`, `sub port all`, `sub antenna`, `port get`, `port set`, and
`ping` while it waits for a valid code. It never sends a command that
configures, renames, resets or reboots the switch.

Points the document leaves open, and what was chosen:

- It prints three responses with a leading `C` where its format says `R`.
  Both are read.
- `sub antenna` is named on the status page, but the `sub` page has no section
  for it. If the switch refuses it, the antenna list is read again at the next
  connection.
- It does not say whether the switch itself refuses an antenna that is in use.
  HermitSDR checks first, from the switch's own port reports.
- It does not say what `source` values exist besides the printed `AUTO` and
  `MANUAL`. With any other value HermitSDR leaves the band alone, as with AUTO.
- Its keepalive needs a ping every second. HermitSDR leaves it off and relies
  on its own polling.

Relay outputs, output groups, stacking two switches and the FlexRadio pairing
are documented by 4O3A but not used here.

## Power Genius XL and Tuner Genius XL

Neither is supported, because their protocols are not published in enough
detail to build on.

**Power Genius XL.** FlexRadio publishes two versions of one document:
"PowerGenius XL API Documentation", March 2024, firmware 3.8.8
([PDF](https://edge.flexradio.com/www/offload/20240326085158/PGXL-Amplifier-to-Radio-API-Documentation.pdf)),
and the wiki page
[PowerGenius Ethernet API](https://github.com/flexradio/smartsdr-api-docs/wiki/PowerGenius-Ethernet-API)
(revision `686222d`, 2024-06-14). They give the port (TCP 9008), the command
framing, the discovery packet and a `status` command, but print its answer as
`state=STANDBY ... meffa=OFF`. The fields for power, SWR, drain current and
temperature are not named, no fault state or fault text is described, and no
operate / standby command is given for a direct connection. Without a
documented fault, a TX inhibit would be a guess, so there is none.

**Tuner Genius XL.** The user guide (firmware 1.1.16, January 2023) says the
API "is published", but no document was found on 4O3A's or FlexRadio's sites or
wikis on 2026-12-15. Third-party programs describe commands; those are not the
maker's description and were not used.
