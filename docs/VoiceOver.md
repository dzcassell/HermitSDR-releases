# HermitSDR with VoiceOver

A step-by-step guide for a blind operator: connect, tune, listen, decode and
log, without looking at the screen.

**Nobody who is blind has tried this yet, and nobody has run VoiceOver
against it.** The steps come from reading the app's own code and Apple's
accessibility documentation. Expect something here to be wrong, clumsy or
missing. If it is, please say so: **Help ▸ Provide Feedback…**, or an issue at
[HermitSDR-releases](https://github.com/dzcassell/HermitSDR-releases/issues).
Say what you did, what you heard and what you expected to hear.

In this guide **VO** means the VoiceOver keys: Control and Option held
together, or Caps Lock if you set that up in VoiceOver Utility.

## Before you start: two keys to know

HermitSDR has single-key shortcuts. They work in all of its windows except
while you type in a text field.

- **Space is push-to-talk.** Held down, it keys the transmitter *if you have
  armed transmit*. Transmit is off until you arm it, and VO with Space is a
  different key press and does not transmit. But if you work with Full
  Keyboard Access, where Space alone presses the focused button, move
  push-to-talk to another key first.
- **Escape mutes and unmutes the receiver.** If the radio goes silent after
  you closed something with Escape, press it again.

To change keys, press the **Keyboard shortcuts** button in the main window.
Each action has a button that reads the action and its key: press it, then
press the new key. The **Unbind key** button after it clears the key. **View ▸ Keyboard Shortcut Reference…** lists what is
set.

These read-out keys are already set:

| Key | What you hear |
|---|---|
| F5 | Frequency |
| F6 | Mode and filter width |
| F7 | S-meter; while you transmit, power and SWR |
| F8 | All of it |

On a Mac notebook hold **Fn** with them, or turn on "Use F1, F2, etc. keys as
standard function keys" in System Settings ▸ Keyboard.

The voice is the Mac's own and needs no VoiceOver. It is never transmitted,
recorded, streamed or sent to remote listeners.

## 1. Choose how much is announced

1. Press **Command-Comma** for Settings. The **General** tab has a heading
   called **Accessibility**.
2. **VoiceOver announcements**: Off, Important or All. Start with Important.
   All adds finished CW and RTTY lines and one summary for each FT8 period.
3. **Status read-outs**: Voice or Morse, for the F5 to F8 keys. With Morse
   you also get a speed (10 to 45 words a minute) and a pitch.
4. **Tuning aid** and **Beep level**: see step 5.

Transmit on and off are not announced. F8 tells you whether the transmitter is
armed, and F7 reads power and SWR during a CW or TUNE transmission.

## 2. Connect to a radio

1. **Radio ▸ Connect…** opens the Connect to Radio sheet. The groups in it are
   headings, so **VO-Command-H** steps through them.
2. Each radio found is a name and an address, followed by its buttons. The
   button says which radio it belongs to: "Connect to ANAN-G2".
3. If yours is not listed, use **Rescan**, or go to the heading **Direct IP
   connection**, type the address and press "Connect to the typed address".
4. With announcements on Important you hear "Radio connected". F8 also tells
   you: with no radio it says "not connected".

## 3. Tune

Pick whichever suits you. All of them respect the dial lock (the L key).

- **Type it.** **Radio ▸ Set Frequency…**, type the frequency in megahertz
  and press Return. Or press **Command-K** and type `7.074` or `7.200 lsb`.
- **Step it.** Find the element called **Frequency** in the main window.
  Interact with it if VoiceOver asks, then VO-Up and VO-Down move by the
  tuning step. Its actions (**VO-Command-Space**) go up or down by 1 or 10
  kilohertz, or open the entry field.
- **Go from signal to signal.** The element **Panadapter and waterfall** has
  the actions Next signal, Previous signal, Read the band, Zoom in and Zoom
  out. The same commands are in **Radio ▸ Speak** and can have keys of their
  own, which is faster. [Accessibility](Accessibility.md) says how signals
  are picked.
- **Turn a knob.** A USB tuning knob, a MIDI controller or a Stream Deck
  works as it does for anyone else.

The group **Console displays** above the tuning rows is read-only. It holds
**Frequency**, **VFO B frequency** (read as megahertz), **Filter width**, the
antennas, and one element for each lamp with its full name and "Active" or
"Inactive": Dial lock, Split, Sub receiver, RIT, Attenuator, ADC overload,
Automatic attenuation and, on a radio that transmits, On air. The meters
there give their reading in units: the S-meter in S-units and dBm, the audio
spectrum as its strongest band, the oscilloscope as its peak in dBFS, both
clocks as a time and a date. The tuning rows below are groups named **Tuning
controls**, **Band and filter controls** and **Quick Decode**; the small tags
TUNE, MODE, BAND, FILTER, DECODE and RX PROFILE are headings, so
**VO-Command-H** steps from one group of keys to the next.

**Without VoiceOver, by keyboard.** With keyboard navigation switched on
(System Settings ▸ Keyboard), Tab reaches the console's buttons. The four
tuning step buttons take Return for one step, and repeat while it is held.
The **Tuning flywheel** takes the arrow keys, one tuning step each. The bars
between the panadapter and the Receiver, Transmitter and Workspace panels
take the arrow keys too, 20 points at a time. Space presses a focused button
only if push-to-talk has been moved off Space (see above).

## 4. Mode, filter, volume

- **Mode**: the group **Receive mode** holds one button for each mode, "Mode
  USB", and VoiceOver says which is selected. Radio ▸ Mode is the same list as
  a menu. Command-K, then `cw`, works too.
- **Band**: the group **Band** holds "Band 40 meters" and the rest. Pressing
  the selected band again steps through its four remembered frequencies.
- **Filter**: "Filter 2700 Hz" and the other preset buttons, next to the mode
  buttons. The classic layout has one control, **Receive filter width**, which
  VO-Up and VO-Down make wider and narrower.
- **Volume**: a slider called Volume. Beside it is **Mute receive audio**,
  which becomes **Unmute receive audio** while the receiver is muted.

## 5. Tune by ear with the tuning aids

Both are off every time HermitSDR starts. Switch one on in Settings, in
**Radio ▸ Speak**, or with Command-K and `peaking` or `zero beat`. You can
also give each a key.

**S-meter peaking tone.** Four short beeps a second. Their pitch follows the
S-meter: one semitone higher for each decibel stronger. Use it to peak an
antenna, a rotator, a tuner or the dial. The pitch is relative, not a fixed
scale, so listen for higher and lower and use F7 for the number.

**Zero-beat cue.** Works in CW, AM, SAM and DSB, where the other station's
carrier belongs on your dial frequency.

| You hear | It means |
|---|---|
| Two notes, the second higher | The signal is above you: tune up |
| Two notes, the second lower | The signal is below you: tune down |
| Two notes far apart in pitch | Well off |
| Two notes close together | Nearly there |
| One long note | On frequency, to about 10 hertz |
| Nothing | No carrier strong enough within reach |

It follows the strongest carrier inside the filter, and looks at least 250
hertz either side. Narrow the filter and go near one station first if several
are calling. It waits while the other station is between letters, and for a
moment after each turn of the dial. On a wide sample rate, zoomed out, it is
less exact, because the spectrum behind it is coarser.

The beeps stop in every transmission, while **App audio** is the armed
transmit source, and while VOX is on with the transmitter armed. They pause
while a read-out is being given. They play on the Mac only and are never
transmitted, recorded, streamed or sent to remote listeners. A microphone
left open next to the loudspeaker can of course still hear them: use
headphones.

## 6. Read a decoder

1. Open one from the **Decode** menu, for example **CW Decoder**. Each opens
   in its own window.
2. At the top is an element called **Decoder** that says On or Off, then the
   name, then **Enable** if it is off, and **Clear**.
3. The decoded text is ordinary text. Interact with it to read by line, word
   or character.
4. To hear lines as they arrive, set VoiceOver announcements to **All**.

In the FT8 list each decode is one button: the message, then its level and
audio frequency, then notes such as "in the log". Pressing it tunes to the
signal. If FT8 transmit is set up, a CQ also has a separate **Reply** button,
which does transmit.

## 7. Log a contact

1. **Log ▸ QSO Log**, then **Add…**.
2. Tab through the fields. Each is named, and the station's call comes
   first. Date and time are filled in for you.
3. **Save** closes the form. If a field is wrong, the reason is a line of
   text just above **Save**, and the form stays open.
4. The log is a table. Type in **Search contacts** to find a station.

## Step through the band by ear

Three commands stand in for looking at the panadapter. They use the Mac's
voice whether or not VoiceOver is running.

| Command | What you hear |
|---|---|
| **Next signal** | The receiver tunes to the next signal above the dial; then the frequency, the strength and, with the band plan strip on, the kind of segment. |
| **Previous signal** | The same, downwards. |
| **Read the band** | How many signals are in view, then the strongest five with frequency and strength, strongest first. |

- Find them in **Radio ▸ Speak**, with Command-K (`next signal`, `read the
  band`), or as actions on the **Panadapter and waterfall** element. They
  have no keys until you give them some with the **Keyboard shortcuts**
  button; three free function keys beside F5 to F8 work well.
- Any other spoken command cuts a reading short, and **Read the band** a
  second time stops it.
- Only what the panadapter shows is read: zoom in for one part of the band,
  out for all of it. With nothing there you hear "No signals in view".
- Past the highest signal **Next signal** goes back to the lowest and says
  so. The dial lock holds these commands like any other tuning.
- You can also ask the crab: "next signal", "read the band", "band up", or
  "how do I read the band". It runs the same commands and answers with the
  sentence that was spoken. "Announce band changes" switches on the spoken
  band name after each band change (also **Radio ▸ Speak ▸ Announce Band
  Changes**).

[Accessibility](Accessibility.md) says how signals are picked.

## Low vision

- **Radio ▸ Multi-Receiver & Displays ▸ Large Readout** opens a window with the frequency, mode, filter
  and S-meter in figures that grow with the window. Choose black on white or
  white on black, and **Keep in front** to hold it above the other windows.
- **Text size** in Settings ▸ General: Standard, Large (112 %) or Extra
  Large (125 %). It enlarges text and the cells that hold it.
- **Interface scale** in Settings ▸ General, under Accessibility: 100 %,
  115 %, 130 % or 150 %. It enlarges the console itself: text, buttons and
  the rows they sit in, meter rows, label columns, the gaps between
  controls, the frequency dial, and the scale, cursor read-out and labels
  over the panadapter. 100 % is the designed layout. The same choice is in
  **View ▸ Appearance** and in Command-K (type `scale`). See below for what
  it does to the layout.
- HermitSDR follows **Increase Contrast**, **Differentiate Without Colour**
  and **Reduce Transparency** from System Settings ▸ Accessibility ▸ Display.
  [Accessibility](Accessibility.md) says what each one changes.
- The **Light** palette has dark text on a light ground.

### Interface scale and the layout

Interface scale and Text size multiply: 150 % with Extra Large draws text at
nearly twice its designed size. At larger scales the spectrum action bar
wraps above the panadapter. The tuning and decoder rows scroll sideways
when needed. In a narrow window, the dock opens Space weather and Telemetry
in popovers. The Receiver and Transmitter banks scroll up and down.

What does not grow: the waterfall and spectrum picture itself, window
sizes, and the controls the Mac draws (pop-up menus, checkboxes, slider knobs, the menu bar). For those use
**System Settings ▸ Displays ▸ Larger Text** or **Accessibility ▸ Zoom**.

## What does not work yet

- The waterfall is a picture. VoiceOver gets a name and actions for it, not
  its contents; Read the band is the nearest thing.
- Marking a time range in Signal History, drawing a box around a signal in
  Signal Inspector, and drawing on a Waterfall Studio picture need a pointer.
- Parts of the transmit windows have controls with no name. Transmit on and
  off are not announced.
- The order in which VoiceOver walks through the main window has not been
  checked or tuned. Nobody has yet listened to the console display with
  VoiceOver or driven the console with the Tab key.
- Read-outs by the Mac's voice are in English only. VoiceOver's own wording
  follows the app's language where it has been translated.
