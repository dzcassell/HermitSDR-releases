# Receive Workspaces

**View → Receive Workspaces…** (#597) saves a whole receive setup under a
name, so you can go from, say, HF digital to airband without reopening each
window and resetting the receiver by hand. Each saved workspace also appears
in the command palette (⌘K) as *Workspace: name*; choosing it there opens
this window on that workspace's preview.

This is the first milestone. It is receive-side only.

## What a workspace holds

| Saved | Detail |
| --- | --- |
| Tool windows | Which Radio, Decode, Log and Display tool windows are open, and the main window, each with its position and size and the display it was on. For a tool window, also whether **Keep on Top** was on (Window → Keep on Top); a recall sets it back as saved and the preview has a line for each window it changes. A workspace saved before this existed leaves each window's choice alone. |
| Main receiver | Frequency, mode, and the receive DSP settings a Receive Preset holds (filter, AGC, noise reduction, blankers, EQ, CW aids). If a named Receive Preset matched those settings when you saved, its name is remembered too. |
| Audio output | The output device chosen for the main receiver, or "system default". |
| Decoders | Which of these were switched on: FT8, FT4, CW, RTTY, SSTV, Weather Fax, ALE Monitor, Contestia, NAVTEX / SITOR, HFDL, ADS-B, UAT, Digital Modes. |

Never saved, and never changed by a recall:

- transmitter settings of any kind, and the transmit tool windows;
- passwords, keys and sign-ins;
- network connections and other running sessions (DX cluster, streaming,
  remote access and so on), and the Station tool windows that manage them;
- recordings, the recording schedule and decoder runs in progress;
- the settings that belong to the radio itself (sample rate, antenna, RF
  gain, sub receiver, diversity, front-end options). Those stay with the
  per-radio profile, which restores them when that radio connects.
  Independent Receiver windows keep their own settings as before and are
  not part of a workspace yet.

## Using it

1. Arrange the windows and set the receiver the way you want it.
2. Type a name and press **Save Workspace**. Up to 32 workspaces.
3. Later, select a workspace. The **Preview** lists, line by line, what a
   recall would do right now. Selecting changes nothing.
4. Press **Recall**.

**Replace with Current…** overwrites the selected workspace with the setup
as it is now and keeps its name. **Rename** gives it the name in the name
field. **Delete…** removes it. Replace and Delete ask first.

*On recall, also close tool windows that are not in the workspace* is off
by default: a recall then only opens and places windows. Turned on, tool
windows that are open but not part of the recalled workspace are closed.
The main window is never closed, and closing a window stops nothing that is
running.

## The preview and its fallbacks

Each line starts with a mark: a tick for something that will be restored as
saved, a branch for a fallback, a minus for something left alone, and an
"i" for a note. Nothing is substituted silently; each of these has its own
line:

| Situation | What happens |
| --- | --- |
| The display a window was on is not attached | The window opens centred on the main display, shrunk to fit if needed. |
| A window's saved place is off the edge of the displays attached now | The same. |
| The tool is hidden in Features | The window is not opened. |
| The workspace names a window this version does not have | It is not restored. The entry stays in the saved workspace. |
| No radio is connected | Windows are restored. The dial, mode, DSP and audio output are left as they are; connect and recall again. |
| A different radio is connected | Said first, with both names. Then only what this radio can do is applied. |
| The saved frequency is outside what the radio can tune | The dial and the mode stay as they are. DSP and audio output are still applied. |
| The saved mode is not available (for example WFM at a low sample rate) | The frequency is set; the mode stays as it is. |
| The audio output is not connected | The output in use now stays. |
| The named Receive Preset has been deleted or edited since | The DSP settings saved with the workspace are applied. The preset itself is not touched. |
| The transmitter is armed, keyed or tuning | Nothing is recalled. Disarm first. |

After a recall the list stays on screen under **Last recall**, with any
extra line for something that did not go as previewed (for example a
recording in replay that covers only its own span, where the dial stops at
the edge).

## Decoders are listed, not started

A recall never starts a recording or a decoder. The preview lists the
decoders that were on when you saved and whether each is on now. After a
recall, **Switch On Saved Decoders** appears if any of them are off;
pressing it uses each decoder's own switch, the same one in its window or
menu. A decoder that the connected radio or current mode cannot run stays
off, and the window says so.

## Per-radio profiles and presets

A workspace is stored on this Mac under its own name, apart from the
per-radio profiles and the Receive Presets. Saving, renaming, replacing or
deleting a workspace writes neither of them. A recall sets the dial, mode,
DSP and output through the same controls you would use by hand, so the
connected radio's profile then remembers the new values exactly as it would
after any change you make; the profiles of other radios are not touched.

If the saved workspaces cannot be read (a damaged settings file, or
workspaces written by a newer version of HermitSDR), the window says so,
keeps the stored data exactly as it is, and turns saving off rather than
overwriting it.

## What was and was not verified

The saved format, the exclusions above, the preview and every fallback in
the table are covered by automated tests that run without a radio or a
screen. Window placement, the behaviour across a restart, and recalls on
real hardware with a display or audio device removed need a check on
screen; see the release notes for what was checked.
