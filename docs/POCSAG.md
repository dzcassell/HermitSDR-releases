# Paging — POCSAG and FLEX

*Decode ▸ Text & Messaging ▸ Paging.* Issue #566. Receive only.

HermitSDR listens to **one channel, the centre of the sampled span**. Tune
the paging channel and leave it in the middle; the mode and filter chosen
for listening do not matter, because the decoder takes the radio's samples
directly and uses its own 14 kHz channel filter. POCSAG at 512, 1200 and
2400 bit/s and FLEX at 1600, 3200 and 6400 bit/s are all looked for at the
same time, so a channel that carries both (many do) shows both.

Any sample rate from 20 kHz up works. The channel may sit a few hundred
hertz off the dial; the carrier is measured from each transmission.

## What the window shows

Each row is one page: the time (UTC), POCSAG or FLEX, the channel, the bit
rate, the address, what the message was read as, and the text. Under a
POCSAG page are its function bits; under a FLEX page the phase it came
from, its cycle and frame number and the message number.

The line above the list names the last FLEX frame heard (speed, cycle and
frame, how many of its codewords were readable) and counts the frames, so
a channel that is sending FLEX with nothing readable in it can be told
from a silent one. A count below the full number is not always poor
reception: a transmitter that also sends POCSAG can end a FLEX frame early.
On 152.600 MHz such frames stopped at a block boundary and the rest of the
frame held the reversals that open a POCSAG transmission.

Under the header, **Frequencies** lists the same seven frequencies as the
header buttons (`152.600`, `157.710`, `157.740`, `157.890`, `929.6125`, `929.6625` and `929.9375 MHz`) and moves
the dial to the one you pick; the **DIAL** line beside it shows the dial and mode and says whether the dial is on a listed frequency, how far off it is, or that it needs another mode, with **Fix dial** or **Set** *mode* to put it right. The verdict is arithmetic on the dial against the list, not a measurement of the signal. The decoder reads the centre of
the sampled span in any receive mode, so no mode is listed and the menu
leaves the mode alone (the header frequency buttons also set NFM and turn Decode
on, and **Center VFO** centres the current VFO in the span, sets NFM and turns Decode on). On a radio that does not tune that high the entries are disabled and
say where the radio stops.

The list is kept in memory for the session. Nothing is written to disk,
sent to MQTT or uploaded. Paging channels carry other people's messages;
in many countries it is lawful to receive them and not lawful to pass on
what they say.

## POCSAG

POCSAG is the 512, 1200 and 2400 bit/s two-tone pager code of ITU-R
M.584-2 annex I (Radio Paging Code No. 1). Each rate has its own receiver.
A transmission is taken up at any sync codeword (`0x7CD215D8`), with or
without the reversals in front of it, when at least half of the sixteen
codewords after it pass their check. Timing is taken again at every
following sync codeword, and a message carries on from one batch into the
next.

The address is the 18 address bits plus the frame the page was sent in.
The message is one of:

- **Tone**: an address with no message, shown as `(call)`.
- **Numeric**: 4-bit digits, first bit least significant.
- **Alpha**: 7-bit characters, first bit least significant.
- **Data**: neither. The message codewords are shown as five hex digits
  each. Such messages are usually encrypted or meant for a machine.

The Recommendation gives function 0 to numeric and function 3 to
alphanumeric messages and networks do not all follow it, so the content
decides when it is clear: function 0 with ordinary digits is numeric, a
message that reads as text is text whatever its function bits, and a
message of eight characters or more may have one unprintable character in
ten (shown as `·`) and still be text.

Each codeword is the (31,21) BCH code with generator
x^10+x^9+x^8+x^6+x^5+x^3+1 plus one even parity bit. One wrong bit is
repaired. A codeword with more is unreadable: its twenty bits are kept as
unknown so that the characters after it stay in step, the characters it
touched are shown as `?`, and two unreadable codewords in a row end the
message (M.584-2 §2.5.1).

The lower tone is a 1. A transmission with the tones the other way round
is also read, and marked.

## FLEX

FLEX is read from ARIB RCR STD-43A (FLEX-TD), which publishes the frame
and word layouts. A frame lasts 1.875 s: the first sync part at 1600 bit/s
two-level (which also names the speed of the rest), the frame information
word, the second sync part, and eleven 160 ms blocks.

| Speed | Tones | Phases |
| --- | --- | --- |
| 1600 bit/s | 2 | a |
| 3200 bit/s | 2 | a, c |
| 3200 bit/s | 4 | a, c |
| 6400 bit/s | 4 | a, b, c, d |

Every phase of every frame is read. In a phase the block information word
gives where the addresses and vectors start; each address has a vector
that gives the message type and where its words are.

- **Addresses.** Short addresses and all four kinds of long address are
  turned into the capcode printed on the pager. Temporary (group)
  addresses are followed: a page sent to a group lists the capcodes that
  were put in it.
- **Alpha** messages carry a checksum over each fragment. Fragments of a
  long message are joined across frames by capcode and message number. A
  message whose end has not arrived after five minutes is shown as far as
  it got, with `[…]` where a fragment was lost.
- **Numeric** messages (standard, special format and numbered) carry a
  6-bit checksum. **Binary** messages are shown as hex. **Tone** and
  short-message pages show their few digits. **Instruction** vectors set
  up group calls and are not listed. **Secure** messages are listed with
  no content.
- The network time and date in the block information words are read; the
  time is shown beside the frame.

The codeword is the same BCH code as POCSAG, sent least significant bit
first, and two wrong bits are repaired. Because a repaired word can still
be wrong, nothing is shown unless its check passes: the 4-bit checksum on
the frame information, block information and vector words, the fragment
checksum on text and binary messages, and the 6-bit checksum on numbers.
A page with no checksum of its own (tone, short message) needs its address
and vector words to have had at most one bit repaired.

The four tones are +4.8, +1.6, −1.6 and −4.8 kHz. Tones the other way
round are also read.

## Heard off the air

On 2026-11-30, with an Airspy R2 on an outdoor antenna, 75-second
recordings 3 MHz wide were replayed through the decoder:

| Channel | Heard |
| --- | --- |
| 152.600 MHz | FLEX 3200 bit/s 4-level, 29 frames, 86 text pages; POCSAG 1200, 5 pages |
| 157.740 MHz | POCSAG 512 and 1200, 11 pages (text, numeric and data); one FLEX 1600 frame, 1 page |
| 929.6125 MHz | FLEX 6400 bit/s, 26 frames, 53 pages |
| 929.9375 MHz | FLEX 6400 bit/s, 24 frames, 30 pages |
| 929.3875, 929.5875, 929.6625, 929.8375 MHz | FLEX, weak: 2 to 5 frames each, 4 pages in all |
| 930.675 MHz | POCSAG 1200, 6 data pages |

The FLEX pages were text, binary, numeric and tone pages, on all four
phases. Nothing that looked like paging was found between 452.6 and
454.7 MHz.

On the strong channels every codeword of the frames that ran their full
length was readable. The measured deviation was 4.4 to 4.8 kHz and the
carriers were within 400 Hz of the dial.

The same day the window was run live on the R2 at 192 kHz for a minute on
each of 152.600, 929.6125, 157.740 and 929.9375 MHz: 56 FLEX frames and 88
pages (FLEX 3200 and 6400 text, binary and tone pages, POCSAG 512 and 1200
text).

## Limits

- One channel at a time, at the centre of the span.
- A frame that says it is a repeat of an earlier one (FLEX-TD's
  sub-frames) is counted and not read. None was heard.
- Reversed tones, 3200 bit/s two-level FLEX and POCSAG at 2400 bit/s are
  covered by generated signals only; none was heard.
- Secure FLEX messages and encrypted POCSAG data are not decrypted.
- ReFLEX, the two-way version, is a different system and is not decoded.

The window is offered when the radio tunes above 148 MHz. Nothing is
transmitted.
