# File Save Locations: decoder log files

HermitSDR can write what a decoder hears to plain CSV files on disk, in a
folder you choose, start a new file on a schedule, and remove its own old
files after a time you set. Everything is **off until you switch it on**.
Receive side only: nothing here transmits, tunes or uploads.

This is the first version (#619). Five decoders can log; the others, and
moving recordings and images under the same folder, are listed under
[Not covered yet](#not-covered-yet).

## Where to find it

- **Settings ▸ File Save Locations**: the master folder and one block per
  decoder log.
- A **LOG FILE chip** in each window that can log: FT8 / FT4 decodes,
  Aircraft Messages, AIS Vessels, the DSC panel and the Packet / APRS
  controls of Digital Modes. Click the chip to switch that log on or off.
  Hold the click, or right-click, for **Show in Finder** and **File Save
  Locations…**. The chip is dim when the log is off, green while it is
  logging and red with an exclamation mark when there is a problem.
- The command palette (⌘K) and the Features window open the pane by name.

## Folders

| | Default |
| --- | --- |
| Master folder | `HermitSDR Logs` in your Documents folder (`~/Documents/HermitSDR Logs`), beside `HermitSDR Recordings` |
| Master folder, Debug ("Dev") build | `~/Documents/HermitSDR Dev Logs`, so test runs never mix with the installed app's logs |
| FT8 and FT4 decodes | `<master>/FT8 and FT4` |
| Aircraft messages | `<master>/Aircraft Messages` |
| AIS messages | `<master>/AIS` |
| DSC calls | `<master>/DSC` |
| APRS packets | `<master>/APRS` |

- **Choose…** points the master folder, or one log, somewhere else.
  **Use Default** puts it back.
- No folder is created until a log is switched on. Switching a log on, or
  choosing a folder for a log that is on, creates the folder if it is
  missing.
- A change takes effect with the next decode. Files already written stay
  where they are; HermitSDR does not move them.
- A folder you choose through a symbolic link is stored as the real folder
  it points to.
- The app is not sandboxed, so any folder your account can write to works,
  including an external or network volume.
- A second station instance's default master folder is
  `~/Documents/HermitSDR/StationInstances/<id> Logs`, apart from the main
  station's logs.
- If your Documents folder is kept in iCloud Drive, the logs are synced with
  it. Choose a master folder outside Documents if you do not want that.

## File names

```
hermitsdr-<log>_<UTC period>_<number>.csv
```

| Rollover ("New file") | Period in the name | Example |
| --- | --- | --- |
| Every hour | `YYYY-MM-DDTHHZ` | `hermitsdr-ft8_2026-12-02T14Z_001.csv` |
| Every day (the default) | `YYYY-MM-DD` | `hermitsdr-ft8_2026-12-02_001.csv` |
| Every week | ISO week `YYYY-Www`, Monday to Sunday | `hermitsdr-ais_2026-W49_001.csv` |
| Every month | `YYYY-MM` | `hermitsdr-dsc_2026-12_001.csv` |
| Never (one file) | `all` | `hermitsdr-aprs_all_001.csv` |

`<log>` is `ft8`, `aircraft-messages`, `ais`, `dsc` or `aprs`.

- Every boundary is a **UTC** boundary: the top of the hour, 00:00 UTC,
  Monday 00:00 UTC, the first of the month 00:00 UTC. A week that spans the
  new year belongs to the ISO week year: 1 January 2027 is in `2026-W53`.
- The **number** starts at `001`. With a **Size limit** set, a file that
  would pass the limit is closed and the next number starts, inside the
  same period.
- Quitting and starting again inside a period carries on in that period's
  newest file. The header is not written twice.
- The names sort by time, and a file's age can be read from its name.

## What is in the files

Every file is CSV (RFC 4180): a header line first, one line per decode,
lines ending in CR LF, a cell quoted when it holds a comma, a quote or a
line break. Times are UTC in ISO 8601 (`2026-12-02T14:03:15Z`). Text that
came off the air and starts with `=`, `+`, `-` or `@` gets a leading
apostrophe so a spreadsheet does not run it as a formula.

**Only decodes heard off the air are logged.** A recording being replayed,
or the time machine, is not written to the logs.

A log holds only what its window already shows for that decode.

### FT8 and FT4 decodes (`ft8`)

`time_utc, mode, frequency_hz, audio_hz, snr_db, dt_s, call, grid, message`

The slot start, FT8 or FT4, the signal's radio frequency, its audio offset
in the passband, the S/N estimate, the time offset, the sending call, the
grid when the message carries one, and the message text.

### Aircraft messages (`aircraft-messages`)

`time_utc, link, frequency_hz, direction, mode, registration, flight, label, label_name, block_id, message_number, acknowledgement, blocks, complete, text`

The same columns, in the same order, as the Aircraft Messages window's own
CSV export: one line per whole ACARS message from VHF, HFDL or VDL Mode 2,
with its registration, flight, label and message text. These are other
parties' operational messages, sent in the clear; the file holds exactly
what the window lists. Check what your country allows you to keep.

### AIS messages (`ais`)

`time_utc, channel, frequency_hz, mmsi, type, latitude, longitude, summary, nmea`

One line per AIS message: channel A or B, the MMSI, the message type, the
position when the message carries a real one, the window's one-line summary
and the message as `!AIVDM` sentence(s), separated by a space when a message
needs more than one.

### DSC calls (`dsc`)

`time_utc, frequency_hz, channel_khz, profile, format, category, from_mmsi, to, telecommand1, telecommand2, snr_db, summary`

One line per call **with a good check character**. Calls that fail the
check are not logged: the window hides them unless asked, and their fields
cannot be trusted. `to` is the called MMSI or the geographic area.

### APRS packets (`aprs`)

`time_utc, frequency_hz, snr_db, source, destination, path, kind, latitude, longitude, summary, raw`

One line per APRS packet decoded by Digital Modes ▸ Packet, including APRS
text messages between stations, as the window shows them. Packet frames
that are not APRS, and stations from the APRS-IS Internet feed, are not
logged.

Columns are only ever added at the end; the existing ones keep their names
and order.

## Retention and pruning

**Keep** sets how long a finished file is kept: a number of days (90 by
default), or **For ever**.

HermitSDR prunes a log's folder when the app starts (only for logs that are
switched on), each time that log starts a new file, and when you press
**Prune Now…**. Prune Now first shows the list of files it would remove and
their total size; nothing is removed until you press **Remove These
Files**. Pruned files are deleted, not moved to the Trash.

A folder you chose may hold your own files. A file is removed only when
**all** of these are true:

1. The log's Keep setting is a number of days. Under For ever nothing is
   ever removed.
2. The log's folder is a real folder, not a symbolic link.
3. The file is directly in that folder. Subfolders are never looked into.
4. It is an ordinary file: never a symbolic link, never a folder.
5. Its whole name is exactly the pattern above for **that** log, with a real
   date. `hermitsdr-ft8_2026-01-01_001.csv.bak`, `…_001 copy.csv`,
   `…_001.CSV`, a file of another log, and anything else in the folder are
   left alone.
6. It is not the file being written.
7. The period in its name ended at least that many whole days ago. A daily
   file for 1 December kept 7 days is removable from 9 December 00:00 UTC.
8. It was also last modified at least that many days ago. A file you have
   edited or copied back recently stays.

A file dated in the future, or a Mac clock that has jumped backwards,
removes nothing. A file under **Never (one file)** has no end date and is
never pruned. When in doubt, the file stays.

## When the folder has a problem

If the folder is missing (an unplugged or unmounted volume), read-only or
full, or something that is not an ordinary file has the log file's name:

- the chip turns red and Settings names the problem;
- that log's lines are dropped and counted, and decoding carries on
  unaffected;
- every later decode tries the **same** folder again, so logging resumes by
  itself when the volume is back;
- nothing is written anywhere else, and a missing folder is not created
  again behind your back. To make it again, switch the log off and on.

Writing happens off the decoder's path, behind a queue of 2,048 lines per
log. If the disk cannot keep up, further lines are dropped and counted
rather than making the receiver wait.

## Other saved files

The pane lists, read-only, where recordings, received images, the logbook
and the settings copy are kept. They stay where they are in this version.

## Not covered yet

- The other decoders: radiosondes, NAVTEX, RTTY, CW, the CW and super
  skimmers, ALE, HFDL, ADS-B, UAT, JS8, WSPR and the other Digital Modes
  decoders, RDS, the Decoder Activity window, Background Decoder Jobs.
- ISM Sensors and paging (POCSAG / FLEX). These carry other people's
  devices and messages and need a decision on what a file may hold first.
- Non-APRS packet frames; DSC calls with a bad check character.
- Moving recordings, received images, the logbook and exports under the
  master folder.
- Compressing finished files; a total size cap per log.
- A retention other than the listed choices, and a size limit other than
  1 MB, 10 MB, 100 MB or 1 GB, can only be set in the settings file.

## What was and was not verified

Naming, rollover (including the year boundary), the size-limit numbering,
relaunching inside a period, retention arithmetic, every pruning rule
above, an unwritable, full and vanished folder with recovery, a full
queue, a folder changed while logging and the CSV quoting are covered by
automated tests on a temporary folder with a controlled clock. The pane and
the chips were compiled but not looked at on screen in this version, and no
log has yet been run against a live decoder across a real rollover or an
unplugged volume.
