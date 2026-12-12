# Tuner Memory

Open **Station → Control Devices → Tuner Memory**. It is a notebook for a
manual antenna tuner: you write down the settings you found for an antenna on a
frequency, and the window shows them again when the dial comes back.

It controls nothing. No value is sent to a tuner, to the radio or to any other
device, and the window never keys the transmitter.

## Storing a setting

1. Choose the antenna in the **Antenna** list. There are three to begin with.
2. Tune the tuner by hand the way you always do.
3. Type what its three controls read into the three fields, add a note if you
   like, and press **Store Current Frequency**.

The values are kept exactly as you type them, so a turns counter (`127`), a
dial scale (`6.5`) or a switch position (`B`) all work.

If an entry already exists within the **Exact within** distance of the dial,
storing replaces it. Otherwise a new entry is added. Each antenna holds up to
2,000 entries.

## Reading it back

The **At the dial** panel follows the dial. With a transverter selected it
follows the frequency the dial shows, not the radio's IF.

- When the dial is within the **Exact within** distance of a stored frequency,
  the three values are shown in full brightness with **Exact**.
- Otherwise the nearest stored entry is shown, dimmed, with its frequency and
  how many kHz it is above or below the dial. Of two entries equally far away
  the lower one is shown.
- The entry in use is highlighted in the list.

**Exact within** can be 100 Hz, 500 Hz, 1 kHz (the default), 2.5 kHz, 5 kHz or
10 kHz. A narrow antenna such as a magnetic loop wants a small value; a wide
one can use a large value.

## SWR

While the transmitter is keyed, on a radio that reports SWR, the panel shows
the same SWR reading as the main window's header. At other times it shows a
dash. The window only displays the reading. Keying is done from the main
window as usual, under the usual interlocks.

## Antennas and value names

**Rename and Labels…** changes the antenna's name and what its three values
are called. The usual names are Input, Output and Inductor; a tuner with other
controls can use its own, for example Transmitter, Antenna and Turns. Each
antenna has its own names.

**Add Antenna** adds an empty antenna, up to 16. **Remove Antenna…** deletes
the selected antenna and its entries after a confirmation. The last antenna
cannot be removed.

## Editing and deleting

The pencil on a row opens the entry to change its frequency, values or note.
Changing the frequency does not tune the radio. The trash can deletes the
entry; there is no undo.

## CSV

**Export CSV…** writes the selected antenna's entries to a file:

```
frequency_hz,frequency_mhz,"Input","Output","Inductor",note
3650000,3.650000,"2","8","301",""
7150000,7.150000,"4","6.5","127","SWR 1.2"
```

The three middle column headings are the antenna's own value names. Text cells
are quoted, and a cell that begins with `=`, `+`, `-` or `@` is written with a
leading apostrophe so a spreadsheet does not treat it as a formula. The
apostrophe is removed again on import.

**Import CSV…** reads such a file into the selected antenna:

- The file needs a `frequency_hz` or a `frequency_mhz` column. When both are
  present, hertz is used. A decimal comma is accepted.
- A `note` column is optional. The first three other columns are the values.
- An entry on the same frequency as an existing entry replaces it; the others
  are added.
- An antenna with no entries also takes the value names from the file's
  heading row.
- Rows without a readable frequency are left out, and the status line says how
  many.

Files are limited to 1 MiB and 2,000 rows.

## Where it is kept

The antennas and entries are saved with the station's settings, so each
station instance has its own. They are included in the `Settings.plist` copy
of the settings like everything else.

## What was checked

The lookup, the tolerance, storing and replacing, the CSV round trip and the
saved format are covered by automated tests. The window has not been tried on
screen or beside a real tuner, and the SWR readout has not been watched during
a transmission.
