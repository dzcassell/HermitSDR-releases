# File Save Locations: decoder log files

HermitSDR can write what a decoder hears to plain CSV files on disk, in a
folder you choose, start a new file on a schedule, and remove its own old
files after a time you set. Everything is **off until you switch it on**.
Receive side only: nothing here transmits, tunes or uploads.

Eighteen logs exist (#619, #573): FT8 / FT4, Aircraft Messages, AIS, DSC,
APRS, NAVTEX, RTTY, the weak-signal modes of Digital Modes (WSPR, JS8, JT65,
JT9, Q65), ALE, the CW Skimmer, FM broadcast RDS, radiosondes, HFDL, packet,
ADS-B, UAT, Background Decoder Jobs and the Super Skimmer. The decoders that
cannot log yet are listed under [Not covered yet](#not-covered-yet).
The Meteor Echoes window (#739) has one more, `meteor-echoes`, for its
events.

The same pane also says where new recordings, received images, waterfall
captures, the FT8 heard-list export, clips and the Signal History log are
saved: see
[Recordings, pictures and exports](#recordings-pictures-and-exports).

## Where to find it

- **Settings ▸ File Save Locations**: the master folder and one block per
  decoder log.
- A **LOG FILE chip** in each window that can log: FT8 / FT4 decodes,
  ACARS (Aircraft), AIS Vessels, the DSC panel, the Packet / APRS
  controls of Digital Modes, the NAVTEX / SITOR window, the RTTY decoder
  window, Digital Modes while WSPR, JS8, JT65, JT9 or Q65 is selected,
  the ALE window, the Radiosondes window, the Background Decoder Jobs
  window, the HFDL, ADS-B and UAT windows, the Super Skimmer window, the
  OmniSkimmer panel (CW Skimmer text) and the FM broadcast controls (RDS). The Packet / APRS
  controls carry a second chip, **LOG AX.25**, for frames that are not
  APRS. Click the chip to switch that log on or off.
  Hold the click, or right-click, for **Show in Finder** and **Log File
  Settings…**, which opens Settings ▸ File Save Locations scrolled to that
  decoder's block, with the block marked. The chip is dim when the log is off, green while it is
  logging and red with an exclamation mark when there is a problem. Off, it
  is outlined like the buttons beside it.
- The command palette (⌘K), the Features window and Ask The Crab open the
  pane by name.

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
| NAVTEX messages | `<master>/NAVTEX` |
| RTTY text | `<master>/RTTY` |
| WSPR, JS8, JT65, JT9 and Q65 decodes | `<master>/WSPR JS8 JT65 JT9 Q65` |
| ALE words heard | `<master>/ALE` |
| CW Skimmer text | `<master>/CW Skimmer` |
| FM broadcast RDS | `<master>/RDS` |
| Radiosonde frames | `<master>/Radiosondes` |
| HFDL messages (not ACARS) | `<master>/HFDL` |
| Packet (AX.25) frames that are not APRS | `<master>/Packet` |
| ADS-B aircraft positions | `<master>/ADS-B` |
| UAT aircraft positions | `<master>/UAT` |
| Background decoder job decodes | `<master>/Background Decoder Jobs` |
| Super Skimmer decodes | `<master>/Super Skimmer` |
| Meteor echo events | `<master>/Meteor Echoes` |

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

`<log>` is `ft8`, `aircraft-messages`, `ais`, `dsc`, `aprs`, `navtex`,
`rtty`, `weak-signal`, `ale`, `cw-skimmer`, `rds`, `radiosondes`, `hfdl`,
`packet`, `adsb`, `uat`, `decoder-jobs`, `super-skimmer` or `meteor-echoes`.

- Every boundary is a **UTC** boundary: the top of the hour, 00:00 UTC,
  Monday 00:00 UTC, the first of the month 00:00 UTC. A week that spans the
  new year belongs to the ISO week year: 1 January 2027 is in `2026-W53`.
- The **number** starts at `001`. With a **Size limit** set, a file that
  would pass the limit is closed and the next number starts, inside the
  same period.
- Quitting and starting again inside a period carries on in that period's
  newest file. The header is not written twice.
- A finished file that has been compressed has `.gz` added to its name:
  `hermitsdr-ft8_2026-12-02_001.csv.gz`.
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

### NAVTEX messages (`navtex`)

`time_utc, frequency_hz, message_id, transmitter, subject, subject_name, serial, complete, characters, errors, text`

One line per NAVTEX or SITOR message as the window lists it. `time_utc` is
when "ZCZC" was received and `frequency_hz` the dial when the message
closed. `message_id`, `transmitter`, `subject` and `serial` are empty when
the header was not read cleanly. `complete` is `yes` when "NNNN" was seen.
`errors` counts the characters received in error out of `characters`. The
message text keeps its line breaks inside one quoted cell.

### RTTY text (`rtty`)

`time_utc, frequency_hz, mark_audio_hz, baud, shift_hz, reverse, text`

RTTY prints a stream of characters, not separate decodes, so the log cuts
it into lines: at each line break, at the first space after 72 characters
(at 120 in any case), and when the decoder's settings or the frequency
change. A line left unfinished by a pause of three seconds or more is
written when printing resumes or when the app quits, so the last words of a
transmission can reach the file late. `time_utc` is when the line was
written, `frequency_hz` the mark tone on the air.

### WSPR, JS8, JT65, JT9 and Q65 decodes (`weak-signal`)

`time_utc, mode, frequency_hz, audio_hz, snr_db, dt_s, call, grid, power_dbm, drift_hz, message`

One line per decode listed by Digital Modes in those five modes. `mode`
tells them apart. `power_dbm` and `drift_hz` are filled for WSPR only; a
cell is empty when the mode does not carry that value.

### ALE words heard (`ale`)

`time_utc, frequency_hz, source, type, address, sounding, golay_errors, repeats, snr_db`

`source` is `decoder` for a word from the ALE window's single-channel
decoder, or `skimmer` for an address group from the ALE Skimmer. A decoder
line holds one word, so a long address arrives three characters a line; a
skimmer line holds the whole address, with how many times it was repeated
and the channel's S/N. With both running, the same station can be written
once from each source; the file does not merge them.

### CW Skimmer text (`cw-skimmer`)

`time_utc, frequency_hz, snr_db, wpm, confidence, row, text`

The skimmer keeps a row per signal and updates it several times a second.
A line is written when a row's text has changed, at most once every ten
seconds a row, and once more when the row goes away with text not yet
written. `text` is the row's text at that moment, so successive lines of
one row overlap. Rows the skimmer classed as RTTY are not logged. The main
CW decoder's own print is not logged.

### FM broadcast RDS (`rds`)

`time_utc, frequency_hz, pi, callsign, program_service, program_type, program_type_name, traffic_program, radio_text`

One line when a station's name or RadioText first arrives and one per
change after that, at most every five seconds a station.

### Radiosonde frames (`radiosondes`)

`time_utc, frequency_hz, type, serial, frame, sonde_time_utc, latitude, longitude, altitude_m, climb_m_s, speed_m_s, heading_deg, satellites, battery_v, descending, encrypted`

One line per frame that passed its checks, about one a second from each
sonde in the span. `time_utc` is when this Mac received the frame;
`sonde_time_utc` is the sonde's own GPS clock. `type` is the model the sonde
reports, or its family (`RS41`, `DFM`) until it has. Until a sonde's serial
number has been read, `serial` holds the placeholder name the window lists
it under. A value the frame did not carry is empty; `encrypted` is `yes`
for a sonde whose position is enciphered, and such lines have no position.

### HFDL messages that are not ACARS (`hfdl`)

`time_utc, frequency_hz, ground_station_id, ground_station, aircraft_id, icao, flight, latitude, longitude, direction, kind, mode, snr_db, summary`

Squitters, log-on and log-off exchanges, performance and frequency data
and the other HFDL traffic the HFDL window lists. A message that carries an
ACARS block is written to the Aircraft Messages log instead and does not
appear here. `kind`, `mode` and `summary` are the window's own columns;
position is filled only for messages that carry one. With **Decode Audio**
and **Skim Passband** both on, a message heard by both is written once from
each.

### Packet (AX.25) frames that are not APRS (`packet`)

`time_utc, frequency_hz, snr_db, source, destination, path, frame_type, control, pid, link, info`

Connected-mode packet, BBS and node traffic, and any other frame the
packet decoder of Digital Modes delivers that is not an APRS packet (those
go to the APRS log, never both). `frame_type` is `I`, `UI`, a supervisory
frame (`RR`, `RNR`, `REJ`, `SREJ`) or an unnumbered one (`SABM`, `SABME`,
`DISC`, `DM`, `UA`, `FRMR`, `XID`, `TEST`), read from the control byte as
the AX.25 Link Access Protocol v2.2 lays it out; `control` and `pid` are
those bytes in hex. `link` is `AX.25`, `FX.25` or `IL2P`. `info` is the
information field with unprintable bytes shown as `.`. Frames from the KISS
ports and from a TH-D75 are not logged. Its chip in the Packet / APRS controls
reads LOG AX.25.

### ADS-B aircraft positions (`adsb`)

`time_utc, icao, callsign, category, squawk, altitude_ft, ground_speed_kt, track_deg, vertical_rate_fpm, latitude, longitude, snr_db, messages`

The ADS-B window keeps a table of aircraft, not a list. A line is written
when an aircraft's position changes, at most once every ten seconds an
aircraft, holding that aircraft's row as it stood: `time_utc` is the time
of the position. An aircraft that sends no position (Mode S only) is never
written, and the raw message list is not logged. Distance and bearing from
your station are left out.

### UAT aircraft positions (`uat`)

`time_utc, address, source, callsign, category, squawk, emergency, altitude_ft, ground_speed_kt, track_deg, vertical_rate_fpm, latitude, longitude, nic, snr_db, messages`

The same rule as ADS-B, for 978 MHz: a line when a target's position
changes, at most once every ten seconds a target. `source` is `UAT` for an
aircraft's own report, `TIS-B` or `ADS-R` for one relayed by a ground
station, `SURF` for a surface vehicle and `BCN` for a fixed beacon. `nic`
is the position's integrity category. FIS-B weather and notices are not
logged, and distance and bearing are left out.

### Background decoder job decodes (`decoder-jobs`)

`time_utc, job, mode, frequency_hz, dial_hz, audio_hz, snr_db, dt_s, call, grid, power_dbm, drift_hz, message`

Every decode in the Background Decoder Jobs window's list, from all jobs
in one file; `job` is the job's name. `time_utc` is the start of the slot,
`dial_hz` the job's dial and `frequency_hz` the signal itself. `power_dbm`
and `drift_hz` are filled for WSPR only. These decodes are not in the FT8
log or the WSPR log, which hold the main receiver's.

### Super Skimmer decodes (`super-skimmer`)

`time_utc, monitor, band, frequency_hz, snr_db, call, grid, message`

One line per FT8 decode from a Super Skimmer monitor receiver, as the Super
Skimmer window lists it. `time_utc` is the start of the 15-second slot,
`monitor` the receiver's number in the window (RX 1 to RX 4), `band` the
band that receiver was parked on and `frequency_hz` the signal itself.
`call` and `grid` are empty when the message carries none. The window lists
every decode of every slot and merges nothing, and the file does the same:
a station calling CQ for ten minutes is a line every time it is decoded, as
in the FT8 log. Only a message handed over twice for the same slot of the
same monitor is written once. These decodes are not in the FT8 log, which
holds the main receiver's. The monitors hear the radio only, never a
recording.

### Meteor echo events (`meteor-echoes`)

`time_utc, duration_s, peak_db, offset_hz, drift_hz_per_s, class, counted, carrier_hz`

One line per event from the Meteor Echoes window
([docs](MeteorEchoes.md)), written when the event ends. `time_utc` is the
start to the millisecond (`2026-12-13T22:09:58.432Z`), `peak_db` the
strongest moment over the running noise in one analysis bin, `offset_hz`
the frequency at that moment from the carrier and `drift_hz_per_s` a
straight-line fit of frequency against time. `class` is `underdense`,
`overdense`, `aircraft`, `broadband` or `carrier`; `counted` is 1 for the
first two and 0 for the rest, which are listed and never counted.
`carrier_hz` is the carrier being watched. The hourly counts are not in
this file: the window keeps and exports them itself.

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
5. Its whole name is exactly the pattern above for **that** log (with or
   without `.gz`), with a real date. `hermitsdr-ft8_2026-01-01_001.csv.bak`, `…_001 copy.csv`,
   `…_001.CSV`, a file of another log, and anything else in the folder are
   left alone.
6. It is not the file being written.
7. The period in its name ended at least that many whole days ago. A daily
   file for 1 December kept 7 days is removable from 9 December 00:00 UTC.
8. It was also last modified at least that many days ago. A file you have
   edited or copied back recently stays.

A file dated in the future, or a Mac clock that has jumped backwards,
removes nothing. A file under **Never (one file)** has no end date and is
never pruned by age. When in doubt, the file stays.

## Compressing finished files

**Compress**, off by default for every log, replaces finished files with
gzip copies (`.csv.gz`). A double-click in the Finder unpacks one. Text like
this usually shrinks to a fifth or less.

- **Finished** means that nothing will be added: the file's period has ended,
  or a later number of the same period exists. The file being written is
  never compressed.
- It runs when the switch is turned on, when the app starts and each time the
  log starts a new file, one file after another in the background. Logging
  carries on meanwhile.
- The copy is written as `….csv.gz.partial`, put on the disk, read back,
  unpacked and compared with the original byte for byte. Only then does it get
  its final name, and only after that is the original deleted. If the app or
  the Mac stops at any point, the original, the finished copy or both are
  there. The next run completes the work.
- The copy keeps the original's modification time, so **Keep** treats it as
  the same file. Prune Now, the total cap and the file count include it.
- Left alone: links, files another program has locked, files that change
  meanwhile, files that iCloud Drive has moved off this Mac, and a file whose
  `.csv.gz` already exists with other contents. If you unpack a file in the log's folder, your
  unpacked copy stays until it is as old as **Keep** allows or the total cap
  reaches it.
- A full disk, a read-only folder or a missing volume stops the run and is
  shown in the log's block. The next new file tries again.
- Quitting stops a compression at once; its file stays as it was.

## Total size cap

**Total cap**, off by default, limits what one log's files take up together.
When the log passes the cap, the oldest finished files are deleted until it
fits. This is checked when the app starts, when the log starts a new file and
as the current file grows.

- Picking a cap first shows which files it would delete now. Nothing is set or
  deleted until you press **Set Cap and Delete**. A cap that would delete
  nothing now is set at once. After that, files go without asking.
- The file being written counts, but is never deleted. If it alone is larger
  than the cap, every finished file goes and the log stays over the cap. Use a
  **Size limit** or a shorter **New file** period well below the cap.
- The age comes from the period in the name; for **Never (one file)** logs
  split by a size limit, from when a file was last written.
- A cap deletes under **Keep for ever** too.
- Rules 2 to 6 above hold here as well. If a file cannot be deleted, the run
  stops there; no newer file is deleted in its place.
- With **Compress** on, files are compressed first and the cap is applied to
  what is left.
- The cap belongs to the folder it was confirmed for. After a change of folder
  it does nothing until you press **Review…** and confirm the list for the new
  one. A folder that is missing or unreadable cannot be checked and gets no cap.

## Importing settings

A settings file (Settings export and import) never starts or speeds up the
deletion of logs on this Mac:

- A log already on here in the same folder keeps this Mac's total cap, keeps
  its files at least as long as before, and stays compressed only if
  **Compress** is on in both.
- A log the file switches on, or moves to another folder, starts with
  **Keep: For ever**, no cap and no compression. Set them again if you want them.
- A file with no log settings in it leaves this Mac's log settings as they are.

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

## Recordings, pictures and exports

The files you keep are not logs. HermitSDR never prunes, compresses, caps,
moves, renames or deletes them; this part of the pane only says where **new**
ones are saved.

| Kind | What it covers | Usual folder | In the master folder |
| --- | --- | --- | --- |
| Recordings (audio and IQ) | IQ recordings (`.hiq`), audio recordings (WAV), gated recordings, scheduled recordings, the saved IQ buffer, IQ excerpts, the Wave Editor's receive recordings, the second receiver's recordings | `~/Documents/HermitSDR Recordings` | `<master>/Recordings` |
| Received images | SSTV, Weather Fax, Meteor LRPT and MFSK pictures | `~/Documents/HermitSDR Recordings` | `<master>/Received Images` |
| Waterfall captures | The panadapter picture from Save and Share, and the one automation asks for | `~/Documents/HermitSDR Recordings` | `<master>/Waterfall Captures` |
| FT8 heard list (ADIF) | The FT8 panel's export of stations heard | `~/Documents/HermitSDR Recordings` | `<master>/Exports` |
| Clips | Auto-Clips (MP4) and a copy of the list the Clips window keeps of them (`clips-index.json`) | `~/Documents/HermitSDR Recordings/Clips` | `<master>/Clips` |
| Signal History log (CSV) | The Signal History window's **Log to CSV** files, and a scheduled signal strength log | `~/Documents/HermitSDR Recordings/Signal History` | `<master>/Signal History` |

Each kind has three choices:

- **Usual folder** (the default for everybody): where it has always been
  saved. Nothing changes for an existing installation, and a new one
  starts the same way. The Debug build's usual folder is
  `~/Documents/HermitSDR Dev Recordings`. For clips and the Signal History
  log it is the subfolder of that folder they have always had; choosing
  another folder for recordings does not move them.
- **Master folder**: the kind's own subfolder of the master folder at the
  top of the pane. Change the master folder later and new files follow it.
- **Choose…**: any folder of yours.

What to expect:

- **Files already saved stay where they are.** After a change, older
  recordings are still in the old folder; open them from there. The Received
  Images window and the Gated Recordings window keep listing what is in the
  usual folder as well as the new one. The Clips window keeps its own list
  of the clips it has saved, with the full path of each, so a clip stays
  listed whichever folder it was saved in, across restarts. A clip whose
  file is not there (deleted or moved, or on a disk that is not connected)
  stays on the list marked **File not found**; it works again if the file
  comes back, and **Remove** takes it off the list. Clips that an earlier
  version saved in a folder you chose and had already left before updating
  are not found again by themselves; they are still on the disk. HermitSDR
  removes a clip's file only when you press **Remove** in that window.
- A change applies to the next file saved. A recording that is running
  finishes in the folder it started in.
- **A folder that is missing or cannot be written to is reported, and
  nothing is saved**: the recording does not start, the picture or export
  fails with a message naming the folder, the clip is not cut, the Signal
  History log does not start, and the pane shows the problem in red. HermitSDR does not quietly save somewhere else. A folder you chose
  is never made again when it is missing, because that usually means an
  unplugged disk; plug it in, or pick another folder. The same holds for a
  master folder you chose. The usual folder and the default master folder
  in Documents are created when needed.
- A settings file from another Mac (Settings import) does not change where
  this Mac saves these files.
- Tips and captions elsewhere in the app no longer name a fixed folder for
  these kinds; they point here.
- File ▸ Show Recordings Folder, and the panels that open a recording, start
  in the recordings folder chosen here.

Satellite pass captures are IQ recordings and follow the Recordings choice.

Still in the usual recordings folder, whatever is chosen here: QRSS captures
(which have their own folder setting in the QRSS window),
the Wave Editor's microphone and transmit-monitor recordings, and everything on the
transmit side (`HermitSDR Airchecks`, `HermitSDR TX Telemetry`). NBEMS files
(`HermitSDR NBEMS`) and YouTube transcripts (`HermitSDR Transcripts`) keep
their own folders. Anything saved through a save dialog goes where you put
it.

## Other saved files

The pane lists, read-only, where the logbook and the settings copy are
kept. They stay where they are in this version.

## Not covered yet

- The main CW decoder and the text modes of Digital Modes (PSK, Olivia,
  Contestia, MFSK, THOR, DominoEX): each prints a stream of characters with
  no decode to make a line of.
- The raw ADS-B and UAT message lists and UAT's FIS-B products (the
  aircraft positions have logs).
- Tone signalling.
- The Decoder Activity window: it shows what each decoder is doing (a
  session starting, progressing and ending), not decodes, and what those
  decoders hear is already in their own logs.
- ISM Sensors and paging (POCSAG / FLEX). These carry other people's
  devices and messages and need a decision on what a file may hold first.
- Packet frames from the KISS ports and a TH-D75; DSC calls with a bad
  check character.
- Choosing a folder for satellite pass captures apart from the other
  recordings, for the logbook, and for the files saved through a save dialog
  (their dialogs still open where they did).
- A retention other than the listed choices, and a size limit other than
  1 MB, 10 MB, 100 MB or 1 GB, can only be set in the settings file. A total
  cap written there by hand needs `totalCapFolder`, the log's folder, with it.

## What was and was not verified

Naming, rollover (including the year boundary), the size-limit numbering,
relaunching inside a period, retention arithmetic, every pruning rule
above, compression stopped after every step, the total cap, links and other
people's files in the folder, a full test volume, an unwritable, full and
vanished folder with recovery, a full
queue, a folder changed while logging and the CSV quoting are covered by
automated tests on a temporary folder with a controlled clock. Each log's
columns and a sample line are pinned by a test, and so is the cutting of
the RTTY, CW Skimmer and RDS streams into lines, the pacing of the ADS-B
and UAT position lines, and that an ACARS message over HFDL and an APRS
packet are each written to one log only. The radiosonde, HFDL, packet,
ADS-B, UAT, decoder job and Super Skimmer logs have not written a file from
a live decoder. Where recordings, pictures and exports go (no choice, the
master folder followed through a change, a chosen folder, the Dev build, a
missing, unwritable or wrong-kind folder reported and never replaced, an
imported settings file) is covered by automated tests on a temporary
folder, for clips and the Signal History log as well; no recording, picture,
export, clip or signal log has been saved by the running app into a folder
chosen there, and the Clips window's reading of two lists is compiled but
not tested. The pane and
the chips were compiled but not looked at on screen in this version, and no
log has yet been run against a live decoder across a real rollover or an
unplugged volume.
