# Language and regional input

HermitSDR uses English by default. To choose another language, go to
**System Settings → General → Language & Region → Applications**, add
HermitSDR, and choose a language. Reopen the app to apply the change.

## Japanese, German and Spanish

Japanese, German and Spanish cover the interface itself: menus, window
titles, buttons, switches, pickers, status lines, alerts, the macOS privacy
prompts and the help shown when the pointer rests on a control (about 9,000
strings each).

- The translations were produced by machine against a ham-radio glossary and
  **have not yet been read by an operator who speaks the language**. Expect
  some wrong or stiff wording. Corrections are welcome through
  **Help → Provide Feedback**; say which window the text is in.
- Names printed on a radio's front panel and names of modes stay as they are
  in every language: USB, CW, FT8, VFO, RIT, AGC, PTT, ARM, TUNE, S9, dBm.
  So do Q-codes and the app's own coined feature names, such as Media Deck
  and OmniSkimmer.
- Still in English in these three languages: text that a decoder, a radio or
  a network service supplies; names that come from a device or a saved
  profile, and the names of the built-in voice profiles (Standard, DX SSB,
  Contest …), which are stored by name; status and error lines that the app
  assembles piece by piece or that a model outside the windows supplies
  (connection and upload results, decoder and scheduler status); counts
  inside such status lines ("Exported 3 nets"); the spoken status
  announcements; Ask The Crab's answers and its suggested questions; the
  Arcade achievement names; replies sent to stream viewers in chat; and
  the operator manual and guides.
- Also still in English: legends that are front-panel names (ALC, COMP,
  SWR, RF Pwr, TEMP, FWD, REV, SNAP, SEEK), the numeric readouts with
  their units, the names of signal families and decoder states that a
  detector supplies inside a translated tooltip, and some labels and
  status lines in windows not yet worked through (among them Space
  Weather, Station Devices, the QSO log's field names, MAGNET and the
  Media Deck).
- Prepared for translation in builds after 2026.1201_001 (#573), and shown
  in English until the translations are added: the action names and their
  group headings in the **Stream Deck Setup**, **MIDI Controller** and
  **Tuning Device** action menus (for example "Tune down one step",
  "Speak frequency", "Tuning step 1 kHz"). Band and mode names, bookmark
  names and the suggested text for a Stream Deck key (PTT, DOWN ×10) stay
  as they are; the MIDI Input Mixer rows are still built from English
  strip and parameter names.
- Translated in builds after 2026.1130_002, and not yet checked on screen:
  the TX Meters legends and its two coaching lines (MIC IN, SPEECH, TALK
  PWR, "QUIET — RAISE MIC GAIN OR WORK CLOSER"); the App Audio route
  tiles and their status line in TX Controls; counts, which now take the
  singular or plural of each language ("1 Client", "3 Clients"; Japanese
  has one form); the map tooltips in the Heard map and AIS, the RF Vision
  and OmniSkimmer status lines and the DX cluster spot tooltips; the
  Received Images details, the Cabrillo header fields, the spectrum
  measurement names, the FT8 filter chips and the seek-button help. A
  count of 1,000 or more in these lines is now written with the digit
  grouping of the language ("1.234 Meldungen"); ports, frequencies and
  identifiers are not grouped.
- Translated in builds after 2026.1130_001, and not yet checked on screen:
  the choices in the transmit settings panels (audio source, keyer mode,
  equalizer type, voice effect, roger beep, rack units), the TX Audio
  Chain window's tile names, readouts and stage panels, the help for
  individual choices inside segmented controls and pop-up menus, the
  section headings of Settings and the tool windows, and the choice names
  on the Airspy, RTL-TCP, SDRplay, band plan and Clips rows. Voice effect
  and roger beep names that are coined words (Dalek, Chipmunk, Meep Meep)
  stay as they are.
- German and Spanish wording is longer than English. When a label is
  truncated, rest the pointer on it to read the help. The main menus and
  the Feedback window at its minimum size were checked in Japanese, German
  and Spanish in Demo Mode. That review found English labels in the
  first-run bandwidth chooser, the console's shared controls, the receive
  filter, the Feedback form and Receiver Transcription. They are translated
  in builds after 2026.1129_003; the new wording has not yet been checked
  on screen.
- A short word that serves two meanings needs two catalog keys. "Release"
  and "Monitor" are the audio terms (gate and compressor release, transmit
  monitor); the buttons that release a busy radio or a quarantined plug-in
  and that start Meshtastic monitoring use `Release.action` and
  `Monitor.action`. In the same way the equalizer's bell band type is
  `EQType.peak` (not the meter's "Peak"), the sections of the TX Audio
  Chain are `TXChainSection.input`, `.rack` and `.output`, and the roger
  beep and voice effect names Classic, Whale, Giant and Alien have their own
  keys. Other short words may still read oddly in one of their places.
- In German Demo Mode, VoiceOver was used to enter a frequency with a
  decimal comma, select AM, adjust receive filter bandwidth, and read the
  main S-meter. The filter slider's name was in English in 2026.1129_003
  and is translated in later builds. The bundled privacy prompt
  translations were checked without opening the system dialogs.

## Other languages

In the other languages listed below, translations cover the Radio, Transmit,
Decode, Log and Station menu titles, key commands, the radio connection
sheet’s main labels, and the Set Frequency dialog. Other controls, detailed
help and operator documentation still use English.

- Europe and Latin America include Czech, Danish, Dutch, Finnish, French,
  German, Greek, Hungarian, Italian, Norwegian Bokmål, Polish, Portuguese
  for Brazil and Portugal, Romanian, Russian, Spanish including Latin
  America, Swedish, Turkish and Ukrainian.
- South Asia includes Bengali, Gujarati, Hindi, Kannada, Malayalam,
  Marathi, Nepali, Punjabi in Gurmukhi and Shahmukhi, Sinhala, Tamil,
  Telugu and Urdu.
- East and Southeast Asia include Simplified and Traditional Chinese,
  Indonesian, Japanese, Korean, Thai and Vietnamese.

## Regional number entry

**Radio → Set Frequency** and the inline dial accept your regional decimal
separator, a decimal point or comma, full-width characters and Unicode
decimal digits. For example, `7.074125`, `7,074125`, `７．０７４１２５`,
`७.०७४१२५` and `৭.০৭৪১২৫` all enter 7.074125 MHz. Enter the value
without digit grouping. Regional number entry follows macOS regional
settings and works even when the app language is English.
