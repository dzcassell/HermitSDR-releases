# FSQ, FSQCall and IFKP receive (#742)

Decode › Digital Modes, mode **FSQ / FSQCall** or **IFKP**. Receive only:
HermitSDR prints what these modes send and reads FSQCall sentences. It never
answers a query, relays a message, sounds, or sends a file or picture.

FSQ ("Fast Simple QSO") is a keyboard chat mode by Con Wassilieff ZL2AFP and
Murray Greenman ZL1BPU (2014). It sends one of 33 tones at a time, about
300 Hz wide, and codes each character as the *step* from one tone to the next
(IFK+), so drift and mistuning cancel. It needs no synchronisation: the
receiver does not have to be told the sending speed. FSQCall is the directed
("selective calling") layer most FSQ stations run: every sentence starts with
the sender's call sign and a two-character checksum, and may be addressed to
one station, several, or everyone. IFKP is a sibling mode in fldigi with a
wider tone spacing and a slightly different alphabet, and no addressing.

## What the operator sees

- **Text panel**: everything heard, as an FSQ program's monitor pane shows
  it, for example `zl1bpu:b6zl2abc Have you seen Jim lately?`. The two
  characters after the colon are the checksum.
- **HEARD list** under the text: one row per identified station, newest
  first, with the time (UTC) and the signal-to-noise in dB (2.5 kHz).
  - FSQ: a row is one FSQCall sentence whose checksum matched the call sign,
    read out in words: "zl1bpu to zl2abc: Have you seen Jim lately?",
    "zl1bpu asks for a signal report: zl2abc", "zl2abc to zl1bpu: hears it
    at -21 dB", "zl1bpu sounding". Plain FSQ text with no checksum prints
    above but is not listed, because nothing verifies its call sign.
  - IFKP: a station is listed when the text contains "de" followed by a call
    sign.
- **Sentences, Conversations and Stations** (FSQ only): three views of the
  verified sentences, chosen with the control above the HEARD list.
  - **Sentences** is the HEARD list described above. It belongs to the
    Digital Modes panel, not to the session log: it holds the newest 300
    rows, has no REPLAY mark, and is emptied by **Clear** at the top of the
    window and by every change of mode.
  - **Conversations** groups the sentences by exchange. An exchange is the
    stations `FSQCallSentence.thread` names: the sender and the stations
    addressed, or the final station of a relay request. Sentences to
    `allcall` and `cqcqcq` are one exchange, **Net**. Each station's
    soundings are an exchange of their own. Choose an exchange on the left
    to read it on the right, oldest first by the time of each sentence
    (rows from a rewind are put in their place, not at the end), each row with its time (UTC),
    signal-to-noise and a tag: MESSAGE, QUERY, REPORT, REPLY, RELAY, NET or
    SOUNDING.
  - **Stations** lists each station once, most recently heard first: call
    sign, locator if it sent one, last heard (UTC), signal-to-noise,
    frequency and band, and how many sentences and soundings were heard.
    The frequency is where the tones were on the air, to 10 Hz: the tuned
    frequency moved by the audio offset of the tones (down on a lower
    sideband) and then through the transverter profile, if one is active.
    It is worked out once when the sentence arrives; the row, its band,
    what VoiceOver reads and the map pin all show that number.
  - **Open Map** opens Stations Heard. A station with a locator is on its
    **FSQ** layer, at the centre of the four-character square.
  - **Clear Conversations & Stations** forgets the session log behind
    those two views. It sends nothing and leaves the text panel, the
    Sentences list and Stations Heard as they are. **Clear** at the top of
    the window (VoiceOver: "Clear Digital Modes panel") does the reverse:
    it empties the text and the Sentences list and leaves Conversations
    and Stations alone.
  - Conversations and Stations are kept for the session only (up to 500
    sentences and 256 stations) and are not written to disk. They survive
    a change of mode; the Sentences list does not.
  - There is nothing to type and nothing to send: no reply, relay, query or
    sounding control exists.
- **Meter strip**: LOCK while the squelch is open, S/N, the tuning error once
  most of the 33 tones have been heard, and the sending speed that was
  detected.
- **Decoder Activity**: each identified station is a bookmark.
- **Frequencies menu** (FSQ): the published calling frequencies, the selected
  band plan's IARU region first. FSQ is used on fixed channels with the tones
  centred on 1500 Hz audio in USB. IFKP has no published calling frequency;
  its menu lists the data part of each band.
- **Decode a Recording** offers both modes.
- Ask the Crab: "monitor FSQ", "decode IFKP here".

| Published FSQ calling frequency (USB dial) | Region 1 | Region 2 | Region 3 |
| --- | --- | --- | --- |
| 80 m (sunset to sunrise) | 3588 kHz | 3594 kHz | 3580 kHz |
| 40 m (sunrise to sunset) | 7044 kHz | 7104 kHz | 7105 kHz |
| 30 m (local by day, distant by night) | 10144 kHz | 10144 kHz | 10149 kHz |

Source: [SigIDWiki, FSQ](https://www.sigidwiki.com/wiki/FSQ). The Region 3
pair matches the designers' own "7105 kHz during the day, and 3580 kHz at
night" ([FSQCall page](https://www.qsl.net/zl1bpu/MFSK/Callweb.htm)). The
list lives in `FSQCall.callingFrequencies`.

## What is received

| | FSQ | IFKP |
| --- | --- | --- |
| Tones | 33 | 33 |
| Tone spacing | 8.7890625 Hz (12000 × 3 / 4096) | 11.71875 Hz (16000 × 3 / 4096) |
| Width | 290 Hz (300 Hz with keying sidebands) | 386 Hz |
| Speeds | "6", "4.5", "3", "2": 5.86, 3.91, 2.93, 1.95 baud | 2.0X, 1.0X, 0.5X: 7.81, 3.91, 1.95 baud |
| Speed selection | automatic | automatic |
| Keying | IFK+, offset 1 | IFK+, offset 1 |
| Alphabet | 29 one-symbol and 75 two-symbol characters | the same table; idle, space and new line differ |
| Addressing | FSQCall sentences | none |

The transmitted tone number is the previous tone number plus the character's
symbol plus one, less 33 when it passes the top tone. A symbol 0…28 on its
own is a lower-case letter, space, full stop or new line; followed by 29, 30
or 31 it is a capital, a figure or punctuation.

### How HermitSDR reads it

`SynclessIFKReceiver` mixes the audio to the block centre and decimates it to
1.5 kHz. One sliding tone bank per sending speed, its window one symbol long,
is read eight times a symbol on a grid of three bins per tone that extends
eight tones past each edge of the block. In each bank a tone that stays
strongest becomes a run; a run of at least three looks whose tone reaches
nine times the noise power in its bin at its best look (five times on
average) is a symbol, and the same tone returning after a fade is the same
symbol (IFK+ never sends a tone twice running). The bank whose runs last
about one of its own symbols is the one matched to the sender; that is how
the speed is found, and followed when the next station sends at another
speed. The step between two settled tones, divided by three and rounded, is
the symbol.

The squelch opens when four tones in a row are strong (twelve times the
noise power), last about one symbol, step by within 0.3 of a whole number of
tone spacings and sit on at least three frequencies. The tones that opened
it are printed, so the start of a transmission is not lost. It closes when
no tone has settled for one second or four symbols, whichever is longer; when
fewer than five of the last eight tones fitted the symbol length and tone
grid, or they sat on only two frequencies (a two-tone signal such as RTTY);
or at once on FSQCall's end-of-sentence character. While it is open, a tone
a tenth as strong as the signal's usual tone is taken as noise in a gap and
not printed.

### FSQCall sentences

A sentence is `source:checksum`, then optionally a destination, a
one-character command and a message. The checksum is the CCITT CRC-8
(x⁸ + x² + x + 1, start value 0) of the call sign as sent, in two hexadecimal
characters. HermitSDR recognises these commands after a destination:

| Character | Meaning | Character | Meaning |
| --- | --- | --- | --- |
| space | message | `*` | switch selective calling on |
| `?` | signal report | `#` | store text in a file |
| `$` | stations heard | `+` | request a file |
| `@` | location message | `\|` | alert |
| `&` | station message | `!` | repeat a message |
| `^` | software version | `~` | repeat after a delay |
| `_` | squelch setting | `;` | relay to another station |
| `<` `>` | send slower / faster | `%` | picture |

`allcall` addresses every station and `cqcqcq` is a general call. A sentence
with nothing after the checksum is a sounding. A reply of the form `snr=-21`
is read as a signal report. Each parsed sentence carries the stations of its
exchange (`FSQCallSentence.thread`): the sender and the stations addressed,
or the final station of a relay request, or the net for `allcall`.

### Conversations and the heard roster

`FSQConversationLog` (`HermitSDR/App/FSQConversationCenter.swift`) files each
verified sentence under its exchange and keeps one roster row per sending
station, compared without regard to case. Only the sender of a sentence was
heard; a station that was merely addressed is not in the roster. A sentence
decoded from a recording or a rewind is listed with a REPLAY mark and does
not change the roster or the map. Live reception and replays are also kept
apart when questions are paired with answers: a question heard in one is
never answered by a sentence heard in the other, each has its own
ten-minute window and its own allowance of 64 open questions.

**Answers.** FSQCall's automatic answers have no published layout, apart
from `snr=`. HermitSDR therefore does not parse one. It marks a plain
message as REPLY when it comes from the station that was asked, is
addressed to the station that asked, and arrives no earlier than the
question and at most ten minutes after it; the text is shown as sent. This
is an inference from the order of the sentences, not something the protocol
states. Two limits follow from the one layout that is published:

- An `snr=` report is the answer to a signal-report (`?`) request only. With
  no such request open it is listed as an unsolicited REPORT, and it never
  uses up another question (a pending `@`, say).
- A plain message never uses up a signal-report request.

**Locators.** FSQ has no published field for a locator. One is taken from
text in two cases only:

1. In a REPLY to a location (`@`) or station-message (`&`) question: the
   first word that is a whole four- or six-character Maidenhead locator.
   A locator is shaped like a call sign, so the sentence parser reads one
   straight after the addressee (`zl2abc:2ezl1bpu RE78js near Wellington`)
   as a second addressee. When such a question from an addressed station
   is open, the log puts that word and any after it back into the text, so
   the answer stays in its two-station exchange and the locator is read.
   Without the question the parser's reading stands. A real call sign that
   is also a valid locator (two letters A to R, two digits, optionally two
   letters a to x) would be read as a locator there.
2. In any message, net call or sounding payload: a locator that follows the
   word `grid`, `gridsquare`, `loc`, `locator`, `qra` or `qth` (an `is`, `:`
   or `=` may stand between).

A locator-shaped word anywhere else is left alone, so `ab12` in ordinary
chat does not move a station. The newest locator a station sent wins. A
wrong pin is still possible: an operator can write another station's
locator after one of those words.

## Limits

- **No transmit.** Queries addressed to your call sign are shown, not
  answered. No sounding, relay, file or picture is sent.
- **Pictures are not received** (FSQ and IFKP analogue image modes). The
  announcing sentence prints; the picture that follows is not painted.
- **Conversations and the roster are not saved.** They last until HermitSDR
  quits or **Clear Conversations & Stations** is pressed, and they are not
  written to a log file.
- **The Sentences list reads differently from the other two views.** It
  shows the decoder's own reading of each row (a locator after the
  addressee appears there as a second addressee), marks no replays, and
  has its own lifetime, described above.
- **A station is mapped only if it wrote its locator in text** under the two
  rules above. FSQ carries no locator in a published layout, so most
  stations will have no pin.
- **A REPLY tag is an inference** from who asked whom and when. A station
  that happens to send an ordinary message to the asker within ten minutes
  of a question is tagged the same way.
- **Not parsed, because no public description of the layout was found:** the
  heard-list reply, the formatted sounding of FSQCall 0.42 (locator, power,
  checksum), and the form of a sentence relayed with `;`. These print as the
  text they are, and a relayed sentence is listed under the relaying station.
- **`-` is read as part of a call sign**, not as a command. The published
  reserved-character list gives it to "message delete (not supported)", but
  the designers' own example call sign is `zl1ee-2`.
- **RSID does not start these decoders.** The identifier table HermitSDR
  reads is the primary list, which has no FSQ or IFKP code, and the public
  code list could not be opened to check for one.
- **Tuning.** The analysis grid reaches 70 Hz (FSQ) or 94 Hz (IFKP) past each
  edge of the block; the designers quote ±50 Hz for FSQ, and ±50 Hz is what
  the tests cover. Beyond the grid the outer tones are lost.
- **A change of speed inside one transmission** is followed, but the receiver
  needs a few symbols to see it: the line breaks there and the first
  characters after the change can be lost. A new transmission at another
  speed needs nothing.
- **Other signals in the passband.** Noise and RTTY do not open the squelch
  in the tests. A strong MFSK signal of another spacing (MFSK16 was tried)
  now and then lands four tones in a row on the FSQ grid and prints a few
  wrong characters before the squelch closes again. A transmission that does
  not end with FSQCall's end-of-sentence character can be followed by one or
  two wrong characters when it is weak.
- **Not checked off the air or against another program.** Every test signal
  was generated by HermitSDR's own test modulator from the same published
  description. A recording made by fldigi or FSQCall has not been decoded.
- The file log has no FSQ kind; text is not written to a decode log.

## Sources

Only public descriptions were used. No fldigi or FSQCall source code was
opened.

- ZL1BPU, "ZL2AFP FSQ": tones, spacing, IFK+ rule, speeds, sensitivity,
  alphabet description, opening and end-of-transmission characters.
  <https://www.qsl.net/zl1bpu/MFSK/FSQweb.htm>
- ZL1BPU, "WSQ Varicode V3.0" (December 2013), the alphabet table image that
  page gives as the FSQ alphabet.
  <https://www.qsl.net/zl1bpu/MFSK/WSQ%20Varicode%20V3.png>
- ZL1BPU, "ZL2AFP FSQCall": command summary and worked sentences.
  <https://www.qsl.net/zl1bpu/MFSK/Callweb.htm>
- ZL1BPU, "How FSQCall and WSQCall Work": sentence structure, header,
  checksum, trailer, command list, sounding, worked sentences.
  <https://qsl.net/z/zl1bpu/SOFT/How%20FSQCall%20and%20WSQCall%20Work.pdf>
- ZL1BPU, "FSQ and Error Correction" (2016): how the non-synchronous
  receiver decides that a new tone has arrived.
  <https://www.qsl.net/zl1bpu/DOCS/FSQ%20and%20Error%20Correction.pdf>
- fldigi Users Manual 4.2.00, "FSQ" (documentation; it says it borrows from
  ZL1BPU's "FSQ Explained"): symbol rates, CRC-8, trigger table, command
  syntax, ±50 Hz tuning figure. Archived copy:
  <http://web.archive.org/web/20250709141923/http://www.w1hkj.com/FldigiHelp/fsq_page.html>
- fldigi Users Manual 4.2.00, "IFKP" (documentation): sample rate, symbol
  length, bandwidth, the three speeds, the IFKP alphabet table, the "de"
  heard-list rule and two worked character-count examples. Archived copy:
  <http://web.archive.org/web/20240801114014/http://www.w1hkj.com/FldigiHelp/ifkp_page.html>
- SigIDWiki, "FSQ": calling frequencies by region.
  <https://www.sigidwiki.com/wiki/FSQ>

The designers' page states that the FSQ and FSQCall protocol specifications
remain their copyright and under their control. HermitSDR implements receive
from the published description and changes nothing in the protocol.

## Tests

`Tests/DSPTests/FSQDecoderTests.swift`, with the test-only generator
`Tests/DSPTests/FSQTestModulator.swift` (not part of the app). Signal-to-noise
is in 2.5 kHz. The suite checks the alphabet against the published table and
its counts, the two worked examples of the IFKP manual page, the checksum of
every published FSQCall sentence, the sentence parser, and round trips:
every FSQ speed with no speed set; every character; error-free copy at
−9 dB (6 baud), −11 dB (4.5), −12 dB (3) and −14 dB (2); more than half the
words at the designers' figures of −13 dB (6 baud) and −16 dB (3 baud), where
the last run copied 77 % and 95 %; mistuning of ±50 Hz; drift of 2 Hz a
second; a change of speed; an FSQCall exchange with its heard rows; IFKP at
its three speeds; and noise, RTTY and MFSK16 against the squelch.

`Tests/DSPTests/FSQConversationCenterTests.swift` covers the conversations
log: exchanges, the net and soundings as separate threads; call signs
compared without case; questions and their answers, including the ten-minute
window, an answer stamped before its question and an answer from the wrong
station; live and replayed questions kept apart in both directions, with
their separate allowances; sentences ordered by time with ties in order of
arrival; a signal report matched only to a signal-report request, asked for
or not; a locator straight after the addressee, with text after it and
beside real further addressees, through `FSQCall.parse`; the role of every
command character; both locator rules and what they refuse; one roster row
per station with its newest reception; the one signal frequency on a
fractional-kilohertz dial, on a lower sideband and through an inverting
transverter, equal in the row and on the map pin; replays; unverified
sentences; the caps; the FSQ layer of Stations Heard; the two Clear
buttons' names; and a source check that the conversations
code has no path to the transmitter, to a reply or relay, or to an upload.
None of this was seen in the running app or heard off the air.
