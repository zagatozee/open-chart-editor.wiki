# Lyrics

The **Lyrics** tab (beside Tab, Tempo and Tones) is where you write lyrics and sync them to
the song. Lyrics can be in any language or script.

![The Lyrics tab: Space bar mode, the karaoke line, the lyric sheet and the tap controls](images/lyrics.png)

## Quick import from a native lyrics chart

**Right-click the Lyrics tab button** for **Import lyrics chart…**, which reads a native
vocal XML chart (for example from a Rocksmith song folder) and replaces the project's
current lyrics with it.

![Right-clicking the Lyrics tab for the quick-import menu](images/lyrics-import-menu.png)

- Instrument charts, audio and the beat map are all left unchanged — only the lyrics are
  replaced.
- If the project already has lyrics, OCE confirms before replacing them and tells you how
  many syllables each side has.
- The import is a single undo step.
- The source XML is retained alongside the imported lyrics, the same as other native
  imports.

## Search LRCLIB for existing lyrics

For a song that has no lyrics yet, the Lyrics tab has a **Search LRCLIB** panel that
looks up [LRCLIB](https://lrclib.net) - a free, crowdsourced lyrics database - by title
and artist (prefilled from the project's own song details). Pick a result and **Use
these lyrics** puts its text straight into the lyric sheet, ready for **Apply text**,
**Suggest syllables** and tap timing like any other pasted lyrics.

- Nothing is written to the project until you press **Apply text** - a search result
  only fills the sheet.
- A result with no lyrics (an instrumental) has its button disabled.
- LRCLIB is "openly accessible" on trust, not copyright-cleared: anything you bring in
  through it is still your own lyric to clear, the same as typing it in by hand.

## Import chord chart (experimental)

The Lyrics tab also has an **Import chord chart** panel for bringing in a plain chord
chart - the "chords on their own line above the lyric line" format used by sites like
Ultimate Guitar - as a starting draft chord-rhythm arrangement, in the spirit of
Rocksmith+'s Hum-n-Strum charts (chord shapes strummed on the timeline, not full
note-for-note tab).

**This is a paste-only workflow.** Copy the chord/lyric text off the page yourself and
paste it into the box; OCE does not fetch pages or accept a URL. That's a deliberate
choice, not a missing feature - automatically fetching and parsing a site's page raises
terms-of-service questions this project isn't taking a position on, so the human stays
in the loop for that step.

Press **Import as a new chord arrangement** to:

- Add a new rhythm-role guitar arrangement with chord shapes resolved from the names in
  your paste (major, minor, 7, maj7, m7, sus4 and power chords are resolved to real
  guitar voicings; dim, aug, sus2, add9 and a few others are recognised but have no
  shape yet and are listed back to you by name so you can add them by hand).
- Place each chord by *proportion*, not by beat: a chord's position is spread across the
  song in rough proportion to where its lyric line sits in the pasted text, against the
  project's existing beat map (and existing timed lyrics, if any). There is no timing
  information in a chord chart to begin with, so this is explicitly a rough first guess,
  not an aligned result.
- Strum every placed chord with a plain quarter-note down-strum. No real strum pattern
  exists in the source either, so this is a generic placeholder, not a transcription.

**Manual synchronization afterward is expected, not optional.** Treat the result the
way you'd treat a quick first pass, not a finished chart:

- Move each chord strum onto the beat it actually belongs to.
- Add the chord shapes for anything listed as unresolved.
- Pick real strum patterns where the song calls for something other than quarter notes.
- Use [Spectrum view](Spectrum-View) alongside the chart to check chord changes line up
  with what's actually playing in the audio - it's the same tool used to sanity-check any
  other arrangement's note choices against the backing track, and it applies just as
  well here.

A chord chart import is one undo step, same as any other change.

## The lyric sheet

Type or paste the lyrics into the sheet:

- one sung line per line of text (blank lines are ignored);
- words separated by spaces;
- a hyphen between syllables that are sung separately: `morn-ing`, `a-gain`.

Then press **Apply text**.

- Syllables that are already timed keep their timing and take the sheet's text, in
  order.
- Extra syllables wait to be tapped. The counter shows "Timed X of Y syllables" and the
  next one to tap.
- If the sheet has fewer syllables than are already timed, OCE asks before removing the
  extra timed ones.

Changing the number of syllables early in the sheet shifts the text of every timed
syllable after it. Fix the sheet before you tap, or re-tap from the change.

Lines are saved with the usual lyric markers: a syllable that continues a word ends in
`-`, and the last syllable of a line ends in `+`. FeedBack's highways, FeedPak and Rocksmith
vocal XML all read these.

### Suggest syllables (English)

**Suggest syllables** proposes splits for English words (`morning` → `morn-ing`) and lists
them. **Accept** puts them in the sheet for you to check and edit before Apply text;
**Dismiss** leaves the sheet as it was.

- Words you have already hyphenated are left alone.
- Words with accents or in other scripts are never changed.
- The suggestion is rule-based, so check it. A non-English word written in plain a–z
  letters can get an English-style suggestion; dismiss it or fix it by hand.

## Two modes for the Space bar

| Mode | Space does |
|---|---|
| **Playback check** | Play / pause, as everywhere else. The karaoke line follows the audio so you can check the timing |
| **Tap timing** | Starts a tap pass, then marks syllables |

## Tapping the timing

1. Choose **Tap timing**.
2. Choose **to the end** or **one line**, a **lead-in** (seconds of song before the first
   syllable, default 2) and, if you tap late, a **tap latency** to subtract.
3. Press **Space** (or **Start tapping**). Playback starts the lead-in before the first
   syllable to tap. That is the selected syllable, or the first untimed one.
4. **Hold Space** while each syllable is sung: press when it starts, release when it ends.
   A quick tap gets its length from the next tap.
5. **Backspace** undoes the last tap and rewinds 2 seconds. Presses during that replay
   that would land before the previous tap are ignored.
6. **Enter** or **Escape** stops. A one-line pass stops by itself at the end of the line.

The whole pass is saved as **one undo step**. If you re-tap syllables in the middle of
the song, later syllables that would now start too early are moved just after them, so
the lyric order never changes. OCE tells you how many moved.

Playback speed (J / K) works while tapping; times are always song time.

## Fixing the timing

The lower half of the tab is the syllable timeline and table:

- Drag syllables to move them and drag the right edge to change the length.
- **Alt+Left / Right** nudge the selection.
- **Select line** selects the whole line around the selected syllable, so you can nudge or
  drag the line together.
- **Snap starts to onsets** moves the selected syllables' starts to the nearest detected
  attack in the audio (within 0.15 s), keeping their ends. Onsets come from the mixed song,
  so they also catch drums; check the result.
- The table edits time, length, optional MIDI pitch and text exactly.

## Saving

| Target | Lyrics |
|---|---|
| Editable JSON | Everything, including syllables not yet tapped |
| FeedPak | Timed lyrics and pitch; untimed syllables in an editor file OCE reads back |
| DLC Builder project / vocal XML | Timed lyrics. Rocksmith 2014 limits each syllable to 47 bytes of UTF-8 (the Error Finder checks this) |

Untimed syllables only exist in OCE. Other players see only the timed ones.

## What's next

See [What isn't implemented yet](Not-Yet-Implemented#lyrics): automatic alignment as a
starting point, lyrics from scores, and pitch suggestions are planned.
