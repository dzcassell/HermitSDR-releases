# Weather Alerts

HermitSDR can show the active **US National Weather Service** alerts for
your station's location: a badge in the bottom status bar while a severe
alert is running, a window listing every active alert, and a reminder to
consider disconnecting antennas during a Severe Thunderstorm or Tornado
warning. It is receive-side only. Nothing in it can key, arm or tune the
radio.

It is **off by default**, and it covers the **United States and its
territories only**.

It is a convenience, not a warning system. A check that fails, is late, or
is skipped because the Mac was asleep shows nothing. Keep a weather radio or
your phone's emergency alerts for anything your safety depends on.

## Setting it up

1. Open **Settings › Station** and enter your Maidenhead **Grid**. Use six
   characters (for example `FN31pr`). With four characters the position used
   is the centre of a square about 110 by 170 km, which can be a county or
   two from your antenna; the Settings row says so.
2. Turn on **Severe-weather alerts for my location (US only)**. The first
   time, HermitSDR explains what will be sent and asks you to confirm.
   **Cancel** leaves it off and sends nothing.
3. Choose **Show the badge from**: Minor, Moderate, Severe (the default) or
   Extreme. Tornado and Severe Thunderstorm warnings are Severe or Extreme.

The line under the switch says what the feature is doing, and **Position
sent** shows the exact numbers that go into each request.

## What is sent, to whom, and how often

| | |
| --- | --- |
| To whom | `api.weather.gov`, the public API of the US National Weather Service (NOAA), over HTTPS |
| What | One request: `GET /alerts/active?point=<latitude>,<longitude>` |
| Position | The centre of your station grid, rounded to **two decimal places** (about 1 km). The service accepts finer positions; HermitSDR never sends one |
| Identification | `User-Agent: HermitSDR/<version> (weather alerts)`. The National Weather Service asks every application to identify itself. HermitSDR sends its name and version only: no call sign, no email address, no contact details |
| Also sent | `Accept: application/geo+json`, and `If-Modified-Since` when the service's last answer carried a `Last-Modified` date. As with any internet request, the service sees your IP address |
| Never sent | Call sign, name, the grid itself, frequency, mode, audio, anything from the radio. No cookies are kept |
| How often | At most once every **five minutes** while the app is running and the feature is on. After a failed check the wait grows: 10, 20, 40 minutes, then an hour, until a check succeeds. If the service names a longer wait, that is used, up to an hour |
| Kept on this Mac | The three settings. Alerts are held in memory only and are not written to disk |

No request is made at all when:

- the feature is off, or the explanation has not been accepted;
- no valid grid is set (the Settings row asks for one);
- the grid is outside the service's area (see below);
- the app was started for a test, a demo, a replay or a probe (any launch
  with a `HERMITSDR_…` debug variable other than `HERMITSDR_STATION_ID`).

## How to turn it off

Untick **Settings › Station › Severe-weather alerts for my location (US
only)**. The request in flight is cancelled, the alerts held are discarded,
the badge goes away, and nothing more is sent. Hiding **Weather Alerts** in
**Station › Features** only hides the menu entry and the badge; use the
switch to stop the requests.

## Coverage

The National Weather Service issues alerts for the fifty states, Puerto
Rico, the US Virgin Islands, Guam, the Northern Marianas and American Samoa.

Before asking anything, HermitSDR compares your position with rough boxes
around those areas. Outside all of them it shows **No coverage for this
location** and sends nothing, so a station elsewhere in the world never has
its position sent. The boxes are generous: they also take in parts of
Canada, Mexico and open sea. A station there is asked about and the answer
is simply "no active alerts". If the service itself refuses a position
(HTTP 400 or 404), HermitSDR shows the same **No coverage** line and asks
again only every six hours.

## What you see

**Status-bar badge.** Present only while at least one alert at or above
your chosen severity is running. It shows the event name ("Tornado
Warning") and `+1`, `+2` … when more than one qualifies. Red for Severe and
Extreme, amber for Moderate. Click it for the list. It disappears when the
alert's end time passes, without waiting for the next check.

**Weather Alerts window** (**Log ▸ Propagation ▸ Weather Alerts**). Every
active alert whatever its severity, most severe first: event, severity,
headline, the area the alert names, and the start and end in this Mac's
local time. Alerts below your badge severity are drawn dimmer.

**Antenna reminder.** A **Severe Thunderstorm Warning** or **Tornado
Warning** adds the line "Thunderstorm warning: consider disconnecting
antennas" to the alert and to the badge's hover text. It is a reminder
only. HermitSDR does not know where lightning is and does not disconnect
or switch anything.

Only real alerts are shown: test, exercise and draft messages and
cancellations are dropped.

## Not included yet

- **Lightning: not yet; needs a source whose terms allow it.** Lightning
  distance and bearing need a strike network. The well-known community
  networks have terms that restrict automated or third-party use, and no
  source has been chosen. Until one is, there is no "strike within N km"
  reminder, only the thunderstorm-warning line above.
- **No chime.** There is no sound when an alert arrives. A sound from the
  app would also be picked up by the "App audio" transmit source, so it
  needs the same guard the spoken status readout has before it can be added.
- Wind, forecasts and personal weather stations.
- Alerts outside the United States.

## Source and terms

Data comes from the National Weather Service API (`api.weather.gov`). Its
documentation (weather.gov/documentation/services-web-api, read 2026-12-11)
says:

- the information is "intended to be open data, free to use for any
  purpose";
- "A User Agent is required to identify your application"; contact details
  in it are optional;
- there is a rate limit that is "not public information", and a refused
  request "may be retried after the limit clears (typically within 5
  seconds)"; the alerts page asks for polling "no more than every 30
  seconds". HermitSDR asks every five minutes at most and never sooner than
  30 seconds after its previous request;
- no API key is needed today; the documentation says the User-Agent "will be
  replaced with an API key in the future". If that happens this feature will
  stop getting answers until it is updated.

Alert text is the National Weather Service's own. HermitSDR shows the event
name, headline and area as received, cut to a fixed length.

## What has been checked

Covered by automated tests on hand-written sample answers: reading the
alert list, the severity threshold, dropping finished alerts, the position
rounding, the retry schedule, and that nothing is requested while the
feature is off, unconfirmed, without a grid, outside the coverage boxes or
in a test launch.

**Not exercised against a live warning**, and not run against the live
service in development: the first real request will be an operator's. The
windows and the badge have not been looked at on screen. Whether the service
answers `If-Modified-Since` with "not modified" is not documented; when it
does not, each check simply downloads the list again.
