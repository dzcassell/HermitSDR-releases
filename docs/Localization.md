# Language and regional input

HermitSDR uses English by default. To choose another language, go to
**System Settings → General → Language & Region → Applications**, add
HermitSDR, and choose a language. Reopen the app to apply the change.

## Japanese, German and Spanish

Japanese, German and Spanish cover the interface itself: menus, window
titles, buttons, switches, pickers, status lines, alerts, the macOS privacy
prompts and the help shown when the pointer rests on a control (about 7,500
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
  a network service supplies; a number of status lines the app assembles
  piece by piece; counts with an English plural ("3 clients"); the spoken
  status announcements; Ask The Crab's answers; and the operator manual and
  guides.
- German and Spanish wording is longer than English. When a label is
  truncated, rest the pointer on it to read the help. The main menus and
  the Feedback window at its minimum size were checked in Japanese, German
  and Spanish in Demo Mode. Some labels and help in the first-run
  bandwidth chooser, console and Feedback form still use English.
  Receiver Transcription also has English labels.
- In German Demo Mode, VoiceOver was used to enter a frequency with a
  decimal comma, select AM, adjust receive filter bandwidth, and read the
  main S-meter. The filter slider's name was still in English. The bundled
  privacy prompt translations were checked without opening the system dialogs.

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
