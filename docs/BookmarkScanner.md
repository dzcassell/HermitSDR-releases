# Bookmark & bank scanner

Open **Radio → Scanning & Recording → Bookmark Scanner**, or **Bookmarks → Bookmark Scanner…**.
The scanner organises existing station memories into **banks** (such as *2m Repeaters* or *Public Safety*), enables one or more banks together, and scans with a top **Live Deck**, **receive power**, **CTCSS / DCS squelch gating**, an optional **priority channel**, and **wideband FFT pre-screening**.

## Make and run scan banks

1. Save the stations in Bookmarks, including their receive mode, width/shift
   and FM squelch where needed (plus gain/attenuation for manual single-bookmark
   recall; automated scan hops preserve your live RF gain and attenuation). Missing
   fields use existing bookmark recall defaults, including per-mode filter memory.
2. In the **Edit Banks** tab, choose **New** (or click **Edit** next to a bank),
   name the bank, tick 1–128 memories (with **Selected only** and **Add
   matching** filters) and **Save bank** / **Create bank**. Up to 32 banks are
   stored. For FM/NFM memories, click the squelch badge beside a row (`Open`,
   `CTCSS …`, or `DCS …`) to set or edit receive CTCSS tone squelch or DCS
   code/polarity directly. Banks refer to bookmark IDs; they do not duplicate
   station memories. Direct edits or deletions in the external Bookmarks
   library interrupt a running scan so it cannot silently use an obsolete memory.
3. In the **Scan** tab, tick one or more banks in **Scan banks** (removable chips
   show all enabled banks at the top, with **Uncheck all**, **Solo**, each bank's
   frequency range, and a **Span locked** / **Multi-span** badge; up to 512
   deduplicated channels across enabled banks). When multiple banks are enabled,
   threshold, timing, squelch, priority, FFT pre-screen and voice settings come from
   the first enabled bank (shown as **Settings from: `<bank>`** in the Live
   Deck). If no checkboxes are ticked, Start scans the single bank selected in
   **Edit Banks**.
4. Set timing, squelch and priority, save changes, then click **Start** in the
   Live Deck with a live connected, disarmed receiver. No scan starts at
   application launch or reconnect. Once started, you can adjust the
   **Threshold** slider and **Live scan controls** (**Hang**, **Require CTCSS/DCS**,
   **Search tone**, **FFT pre-screen**, **Voice only**) live, click **Save tone**
   (or **Save** in Activity) to store any heard CTCSS tone or DCS code to an
   open-squelch bookmark (refused if CTCSS transmit encode is enabled with a
   different tone; a memory with no encode setting is saved with encode off, so
   recalling it never transmits a tone that was only heard), click the **`N` lockouts** badge to unlock individual channels,
   and sort Activity by **Recent** or **Most active** (with hit counts and one-click
   **Tune** when paused or stopped, which applies the saved memory and discards
   pre-scan Restore). **Table** shows one row per memory instead: when it was
   last heard (UTC), name, frequency, mode, highest and lowest level and count.
   Click a heading to sort; double-click a row, with the scan paused or stopped,
   to tune it like **Tune**. **Copy CSV** and **Export CSV…** take every row.
   Levels heard during a hold are added when the scan moves on; levels below the
   threshold are not counted. The table covers the current session: Clear or the
   next Start empties it.

| Control | Bounds / meaning |
| --- | --- |
| Settle | 0.2–10 s, default 0.5; a complete fresh meter window must begin after this delay |
| Dwell | 0.2–60 s, default 2; quiet-channel measurement time, starting with the first valid post-settle report |
| Threshold | −160–0 dBm, default −100; choose above the measured channel noise floor |
| Hysteresis | 1–30 dB, default 6; an active hold continues above threshold minus this amount |
| Hang | 0.1–30 s, default 1; time below the lower threshold (or sub-audio / voice loss) before leaving an active channel |
| Priority channel | Optional bookmark checked periodically during both dwelling and holding |
| Priority interval | 1–60 s, default 5; seconds between priority checks |
| Require CTCSS / DCS match | On by default; FM/NFM memories configured with CTCSS tone squelch or DCS hold only when the matching tone/code decodes |
| Search CTCSS / DCS | Off by default; runs CTCSS & DCS detection on open-squelch FM/NFM channels to show and log heard tones/codes |
| Wideband FFT pre-screen | On by default; when span ≥ 96 kHz, skips quiet in-span channels without a retune delay |
| Hold on voice only | off by default; hold only while the Voice squelch hears speech |

**CTCSS / DCS gating and search.** When an FM or NFM memory carries a receive
CTCSS tone or DCS code, the scanner opens the squelch gate only for that tone or
code and passes over uncoded or wrong-tone carriers once Dwell expires (tested
on synthetic fixtures; live radio RF check pending). When **Search CTCSS / DCS**
is on, open-squelch FM/NFM channels display any decoded tone or DCS code live
and record it in the Activity log. Turning **Require CTCSS / DCS match** off
reverts configured FM channels to carrier-power hold while still applying the
channel's squelch to speaker audio.

**Wideband FFT pre-screening.** When the sampled span is 96 kHz or wider, each
hop transition checks candidate channels in the trusted middle 80% of the live
FFT spectrum (excluding ±1.5 kHz / ±2 bins around DC). Quiet in-span channels are
skipped without paying a retune and settle delay; if every eligible channel in
the active banks sits quietly inside the current span, the scanner stays parked
watching the FFT with zero retunes until activity appears. Wrong-tone carriers
observed on a dwell enter a brief cooldown so FFT pre-screening does not bounce
back onto them immediately. Narrow spans and channels outside the current span
fall back automatically to normal sequential tuning.

**Single-span bank waterfall centering.** When every memory in the active
banks (plus any priority channel) fits inside 80% of the receiver's current
sampled span (such as a 2 MHz police bank on a 10 MHz Airspy R2 span), the
scanner centers the receiver and waterfall once on the bank midpoint (nudging
away from the DC spike if needed) and leaves the waterfall stationary while only
the VFO tuning marker hops between channels. This also keeps every channel in the
bank — including any in-span priority channel — continuously visible to the
wideband FFT pre-screen.

**Priority channel.** Selecting a bookmark under **Priority channel** checks
that channel at the configured **Every s** interval during both quiet dwelling
and active holds. When the priority channel stays inside a wideband FFT span,
quiet checks pass silently with zero audio interruption, and any new activity on
the priority channel breaks in immediately without waiting for the next interval
(with a cooldown if a wrong-tone carrier fails CTCSS/DCS). Otherwise the
scanner tunes briefly to check carrier power and any configured CTCSS/DCS, holds
on priority if active, resumes an interrupted active hold without duplicating its
activity entry, or advances if it interrupted a quiet dwell.

**Hold on voice only.** With this on, a channel above the threshold holds the
scanner only when the [Voice squelch](VoiceSquelch.md) reports speech, so a
steady carrier, noise, FT8 or RTTY is passed after the dwell time. A hold
taken on speech ends one hang time after the speech stops, even if a carrier
stays. Choose **Voice** as the squelch first: the scanner reads that
detector and does not switch it on. Each hop starts with the detector
closed, and it needs up to about 0.3 s of speech to open, so keep the dwell
at 1 s or more. In a mode the voice squelch does not cover (CW, data, DSB,
FM), or with the Voice squelch off, the list holds on receive power (or FM
CTCSS/DCS) and the status line says so. Tested on generated speech and
carriers only; not yet used on the air.

All values must be finite and inside their bounds. **Start** scans the ticked
banks (or the bank selected in **Edit Banks** when none are ticked) using saved
bank settings. Each bank's ID order is used for scanning, deduplicated across
enabled banks. Save takes the selected memories in their current library order.
Stored frequencies retain the bookmark library's IF units; the window and
activity log display the current mapped RF in MHz.

**Pause** keeps the list position. **Resume** explicitly retunes/reacquires that
memory; it never trusts the last hold measurement. **Skip** advances once.
**Lock out** excludes a memory for the current session (click the **`N`
lockouts** badge to unlock individual channels or clear all); locking out every
memory pauses. **Stop & Keep** or **Stop & Restore** ends the scan immediately,
or when paused/stopped choose **Keep current** / **Restore original** and Start
again to clear lockouts.

## Stop, ownership and restore

**Stop & Keep** / **Stop & Restore** (or **Pause** followed by **Keep current** /
**Restore original**) cancels the active hop token immediately. Restore is
allowed only when the same connection and unchanged scanner-owned receiver state
remain.
A manual tune (including a deliberate recall of the current frequency),
mode/filter change, RF pan, session or FM-control change discards the old
restore offer. Live RF gain and attenuation adjustments keep the scan running
and keep Restore available without overwriting your gain settings. It cannot undo
an intervening operator edit, even if the dial later happens to return to the
same value.

Dial lock, file replay/time shift, SUB/linked VFO, manual recording, ALE scan,
Band Scout, or armed/keyed/tuning/two-tone/RF-hot/program-owned transmission
refuse or pause scanning. Resume is always explicit. A replacement connection
requires ending the old session and starting a new one. These checks do not
arm, key or release a transmitter.

Scanner recalls use the existing bookmark/tuning owner and prefer in-span
mixer moves. When a center retune is unavoidable, IQ history is cleared and
DVR starts a new frequency segment; the window counts these retunes. Restore
can restore the original dial/center/display/filter/notches while leaving live RF
gain and attenuation untouched, but cannot reconstruct discarded history. Automated
hops leave saved per-mode filter
memories and band stacks unchanged; the final explicit Keep/Restore choice can
remember the resulting receiver normally.

FM receive deviation and CTCSS / DCS squelch follow the memory, and each hop
resets sub-audio gates and detectors so a tone from one channel cannot carry
over to the next. Transmit encode flags, tones, and deviation are never recalled
by the scanner. Pause/Stop return transient FM receive overrides to the existing
FM controls. With **Require CTCSS / DCS match** on, wrong-tone carriers no
longer hold the scanner; turning it off lets carrier power hold even when audio
stays gated closed.

## Timing and bounded work

The main RX chain stamps completed pre-AGC meter windows with a fresh hop token
after submitted mixer settings have been applied. Arming a hop resets the
meter integration window. Delayed old-token, pre-settle, nonfinite, duplicate,
future or stale reports cannot start/refresh a hold. Without fresh reports,
scanning pauses rather than pretending the radio has settled.

The DSP callback copies one immutable snapshot into a single nonblocking slot;
contention drops optional measurements. No UI, disk, timer or protocol wait is
added to the audio callback. A main-actor 10 Hz controller drives the pure
monotonic-clock state machine through existing receive commands. The activity
list keeps the newest 256 UTC reports in memory and is not uploaded or saved.
List persistence is bounded to 256 KiB; malformed saved data is retained until
the operator explicitly saves a replacement. Neither active state nor lockouts
are persisted.

Software geometry tags prove which DSP configuration produced a report. They
are not a hardware acknowledgement of NCO/relay settling. Network buffers and
radio firmware can add settling time; live RF timing and listening are separate
acceptance, not established by synthetic fixtures.

## Receive-only operator acceptance

Use a disarmed HL2 or ANAN receive session and leave transmit controls alone:

1. Save one quiet and one clearly active frequency within the sampled span,
   plus a suitable receive frequency outside it. Check each manually first.
2. Start with settle 0.5 s, dwell 2 s, hysteresis 6 dB and hang 1 s; choose a
   threshold above the observed quiet-channel floor. Confirm the quiet station
   advances and the active station holds, with matching name/RF/mode/UTC/level.
3. Try Skip, temporary lockout, Pause and explicit Resume. Check audio and relay
   settling; increase settle if your radio needs it. Verify no old-channel hold
   immediately after a hop.
4. Tune manually during a scan. Confirm immediate pause and that Restore cannot
   undo your change. End/restart, pause and explicitly **Restore original** (or
   use **Stop & Restore**); verify the original receive settings return.
5. Try the outside-span memory. Expect the indicated center retune and IQ-history
   reset. Disconnect/reconnect and replay must not automatically restart a scan.

No hardware transmission is part of this checklist. Record the radio/firmware,
receive rate, memories, timing and observed result before claiming live success.
