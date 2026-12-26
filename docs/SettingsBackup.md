# Settings Backup: export, import and snapshots

HermitSDR can write your settings to one file, read such a file back and
restore the parts of it you tick, and keep named snapshots of your settings
(#686). It is a way to move to another Mac, to keep a known-good setup
before a contest or an experiment, and to get back from a change you regret.

It does not move passwords, and it never changes what the transmitter is
allowed to do. See [What is not included](#what-is-not-included).

## Where to find it

- **File ▸ Export Settings…** saves the settings in use now to a
  `.hermitsettings` file.
- **File ▸ Import Settings…** opens a `.hermitsettings` file and shows what
  is in it.
- **File ▸ Settings Snapshots…** opens the **Settings Backup** window with
  the list of snapshots.

All three open the Settings Backup window, which also has **Export
Settings…** and **Import Settings…** buttons and shows the result of the last
action. The command palette (⌘K) and the Features window open it by name.

## What is in the file

| Section | Holds |
| --- | --- |
| Station identity and location | Call sign, grid, location, clock |
| Radios and per-radio profiles | The receive profile kept for each radio, front-end settings, antenna tuner memory |
| Receiver and DSP settings | Mode, filters, AGC, noise reduction, equaliser, squelch, receive presets, tuning steps |
| Bookmarks and band memories | Bookmarks, band memories, band stacks, favourites |
| Scan banks and search plans | Bookmark Scanner banks, Search Scan plans and lockouts |
| Workspaces and console layouts | Receive workspaces, named console layouts, which tools are shown, which tool windows are kept on top (a damaged list, or one from a later version, is not restored; the main window can never be in it) |
| Display and appearance | Skin, waterfall, panadapter, frequency display, map layers, scenes, the Moon & Sun window's preferences |
| Transmit audio profiles | Microphone, transmit profile, equaliser, gate, compressor, effects, and the drive (which a restore only ever lowers) |
| Keyboard, knob, MIDI and Stream Deck mappings (can include transmit keys) | Keyboard shortcuts, knob templates, and the MIDI and Stream Deck layout files. **Starts unticked** |
| Decoder and digital mode settings | FT8, RTTY, NAVTEX, fax, ALE and the other decoders |
| Logging, spotting and online services | Logbook, awards, spotting displays, recording and file locations |
| Remote control, network servers and service addresses | CAT, TCI, Control API, remote access, web console, OBS, I/Q server and ADS-B network output listeners, and the address ADS-B client mode connects to; the hosts, addresses and user names of loggers, DX clusters, callsign lookup, logbook uploads, MQTT, Icecast, Twitch, YouTube, social and AI services; the last radio address and saved KiwiSDR receivers. **Starts unticked** |
| Other preferences | Every setting this version does not sort into a section above. **Starts unticked** |

A setting the app does not recognise is kept in **Other preferences**; nothing
is dropped from the file because it is unfamiliar.

User names travel in the file: the LoTW login, the Icecast, MQTT and QRZ /
eQSL / Club Log user names and the Twitch nick. Their passwords do not.

### Sections that start unticked

Three sections are in the file but are not ticked when the import sheet
opens. Tick them for a file you made yourself; leave them for a file from
someone else.

- **Remote control, network servers and service addresses.** Your saved
  passwords and tokens stay in the Keychain, and the app sends them to the
  addresses in its settings. A file that changed those addresses would send
  your passwords somewhere else. The section also switches on listeners that
  other programs and computers connect to.
- **Keyboard, knob, MIDI and Stream Deck mappings.** A mapping can bind PTT,
  MOX, TUNE or the CW paddles to a key, pad or button. ARM and every
  interlock still apply, but a file should not add a transmit key without
  your say.
- **Other preferences.** The app cannot tell what a setting it does not know
  will do in a later version.

The file is an XML property list. It opens in a text editor, and
`plutil -p file.hermitsettings` prints it. At the top are the format
version, the version of HermitSDR that wrote it, the date, and the list of
sections with a count of settings in each.

## What is not included

These are never written to the file, and never restored from one, even from
a file edited by hand:

- **Passwords, stream keys, tokens and pairing codes.** They live in the
  macOS Keychain and stay there. After moving to another Mac, enter them
  again (YouTube and Twitch keys, logbook and lookup passwords, Icecast, MQTT,
  OBS, Discord, the AI provider key), and pair remote clients again. A
  setting that carries a password inside it is left out whole rather than
  written with the password.
- **Armed state.** ARM, MOX, PTT and TUNE are not settings and are not saved
  anywhere.
- **Transmit permission and protection.** The operator transmit policy and
  its frequency ranges, SWR protection and its threshold, the PA temperature
  warning, the transmit source and file, the transmit antenna, the amplifier
  profile, transverters, the CW keyer, the Input Mixer, native digital
  limits and the data-mode transmit bundle all stay as they are on this Mac.
- **Keying sources and station hardware.** VOX levels, the FT8 beacon,
  keyboard CW paddles, Serial Lines, Station Devices and OC Outputs.
- **Anything that makes the app run something.** Companion Apps (programs
  opened with HermitSDR), the script run after a contact is logged, and the
  confirmation step before a stream goes live.
- **Addresses that can carry a password.** The meeting link and the stream
  destinations with their ingest addresses; set them up again on a new Mac.
- **Calibration.** Forward-power calibration, the NetSDR calibration unlock
  and the radio calibration file.
- **This installation's own records.** Update and crash-report bookkeeping,
  the anonymous usage identifier, window positions, and the Cloud Router
  installation ID, station IDs and enrollment records.

More rules apply to a restore:

- **Drive is never raised.** The transmit drive, the TUNE drive and each
  per-band drive value come back as the lower of the value on this Mac and
  the value in the file. On a Mac that has never been set up, that is the
  app's default drive. A band this Mac has no drive value for is not added.
- **The receiver is never unmuted** by a restore.
- **Opt-ins and confirmations can be switched off by a restore, never on.**
  Usage reports, automatic crash reports, the automatic update check,
  weather alerts and their explanation, the Meshtastic alert, command
  and crab-question confirmations, background mesh monitoring, the saved
  mesh inbox, mesh chat on the waterfall and on the OBS overlay, experimental modes, PSK Reporter and WSPRnet uploads, the
  Heard By and MUF look-ups, POTA / SOTA spots, Club Log live rankings, the
  automatic FCC station refresh, Discord, the Crab's web search and co-host,
  RF Vision, the Speaker Tracker, and public listening (its access code is
  never in the file). Switch them on again by hand where you want them.
- **A file never lets a mesh node in.** Ask the Crab by mesh, Mesh commands
  and **Accept broadcast commands** follow the same rule, also in the copy of
  the mesh command settings saved with each radio. While one is on here, its
  allow list stays this Mac's own. While it is off, the list in the file
  comes back but does nothing until you switch the feature on, so check it
  first.
- **A file never starts alerts to the mesh.** The same holds for **Send
  alerts to mesh**, also in the copy saved with each radio. While it is on
  here, all its settings stay this Mac's own. While it is off, the events
  and destination in the file come back but send nothing until you switch
  it on.
- **Transmit audio is checked before it is written.** If the transmit audio
  settings in a file are not in a form this version can read, the whole
  transmit section is left out and the window says so; the settings in use
  are not touched.
- **A setting the file could never hold is never removed.** Restoring a
  section sets back to default the settings the file does not have, except
  those listed here as never in the file.

Logbook contacts, recordings, received images, decoder logs, the Speaker
Tracker's voice data and downloaded station lists are data, not settings,
and are not in the file.

## Importing

1. **File ▸ Import Settings…** and choose a file.
2. A sheet lists the sections found, each with a tick box, with the version
   of HermitSDR that wrote the file and its date. The three sections under
   [Sections that start unticked](#sections-that-start-unticked) are not
   ticked; the rest are. This is the same when you restore one of your own
   snapshots.
3. **Restore at Next Launch** keeps the ticked sections ready. Nothing
   changes in the running app.
4. Quit HermitSDR and open it again. At launch the app first saves a
   snapshot of the settings in use ("Before restore of …"), then restores.
   If that snapshot cannot be saved, nothing is restored.

Until you quit, the Settings Backup window shows that a restore is waiting,
with **Quit HermitSDR** and **Cancel Restore**. After the launch it shows
what was restored.

A ticked section is replaced by what the file holds: settings in that
section that the file does not have go back to their defaults. Unticked
sections are not touched.

If HermitSDR does not get as far as showing its main window at the launch
that applied a restore, the next launch puts back the snapshot taken before
that restore, once, and the Settings Backup window says so. A drive the
restore lowered stays lowered. Quitting before the main window appears
counts as not starting, so the restore is undone in that case too; import
the file again.

The restore waits for a launch because the running app writes its settings
back all the time and once more when it quits, which would undo a restore
made under it. No radio connection is restarted by a restore.

A file written by a newer HermitSDR with a newer settings format is refused,
and the message names the version that wrote it. Files in an older format
are read.

## Snapshots

A snapshot is a settings file kept by the app in the **Settings Snapshots**
folder of its support folder
(`~/Library/Application Support/HermitSDR/Settings Snapshots`;
`HermitSDR Dev` for the Debug build). The folder is not removed when the app
is dragged to the Trash, so snapshots survive a reinstall.

In the Settings Backup window:

- **Create Snapshot** saves the settings in use now under the name in the
  **Snapshot name** field.
- The **Snapshot** list shows each one with its name, date and the version
  that wrote it, newest first.
- **Restore…** opens the same sheet as an import.
- **Rename to entered name**, **Delete…** (asks first) and **Reveal in
  Finder** act on the chosen snapshot. **Show Snapshots Folder** opens the
  folder.

One snapshot is taken automatically before every restore. The ten newest
automatic snapshots are kept and older ones are removed. Snapshots you
created, and automatic ones you renamed, are kept until you delete them.

Snapshot files are readable only by your user account. They hold your call
sign, location and station details, so treat an exported file the same way
before sharing it.

## The Settings.plist mirror

The automatic `Settings.plist` in the support folder, with its five conflict
backups, is unchanged and still brings every setting back after a reinstall
on the same Mac. Export and snapshots are the deliberate, selective way to
do the same thing.

## What was checked

Export, import, selective restore, the exclusion lists, the drive rule, the
check of transmit audio, the off-only switches, the unticked sections, the
refusal of a newer format, snapshot pruning, the restore at launch and the
put-back after an unfinished launch are covered by automated tests on private test preferences and temporary
folders. The window and the menu commands were not looked at on screen, and
a file was not carried between two Macs.
