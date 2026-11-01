# What isn't implemented yet

OCE is at version 0.11 and is still in progress. This page lists what is missing, and
what works but needs more testing before you rely on it. The repository's
`feature-coverage.json` has the detailed record.

## Tones

**This is the biggest gap.**

What works now:

- The **Tones** view edits Rocksmith-style tone definitions (amp, cabinet, pedals,
  racks) and the times each tone switches in. These pass through to FeedPak, loose
  folders and DLC Builder projects unchanged.
- Browser audition is OCE's own rough approximation:
  - the amp EQ;
  - 84 of the 100 pedal and rack types. The other 16, including all five pitch
    shifters, are bypassed and marked on their gear cards.

  It is not the game's sound and does not claim to be.

Not implemented:

- **Choosing a tone for FeedBack's tone plugins.** You cannot yet attach any of these
  to a tone in OCE:
  - an AmpliTube 5 preset;
  - a NAM capture (with or without a cabinet IR);
  - a Tone3000 tone.

  The FeedPak format has a place for these (`rigs.json`). OCE keeps a `rigs.json` it
  finds, but cannot author one, and FeedBack's NAM plugin does not read packs yet.
- **Workaround for AmpliTube 5 today:** in a loose folder or a `.feedpak` folder, put
  presets at `at5/max/<tone name>.at5p` (or `at5/free/`) beside the chart.
  FeedBack's AmpliTube 5 plugin finds them by tone name. The Tone3000 plugin can also
  find matches from the Rocksmith-style gear data at play time.
- **Suggesting a matching preset for an R+ tone.** Rocksmith+ song folders now open
  with each chart's tone and its full gear (amp, cabinet, pedals, knob settings). The
  next step, planned, is to suggest a plausible AmpliTube 5 preset or Tone3000 gear
  list from that gear and the tone's name.
- **Hearing real Rocksmith 2014 tones in the editor.** The game renders tones through a
  proprietary audio engine, so exact replication is unlikely. This is a long-term wish,
  not a plan.

## Lyrics

Manual syncing works now: a lyric sheet in any script, optional English syllable
suggestions, Space-bar tap timing and a karaoke check line (see [Lyrics](Lyrics)). Still to
come:

- **Automatic alignment** as a starting point to correct by hand: timing a pasted lyric
  sheet to the vocal automatically, optional and offline.
- **Lyrics from scores**: MusicXML and Guitar Pro lyrics attached to a melody line, and
  timing and pitch taken from a MIDI or score vocal melody.
- **Pitch suggestions** from the voice, offered per line with a confidence score.
- **A voice-only waveform** in the Lyrics tab, and long-line warnings in the Error Finder
  (the tab shows a count for now).
- The English syllable suggestion is rule-based and English only.

## Deeper work still needed

| Area | Status |
|---|---|
| **Seven-string Rocksmith 2014 (RS7X)** | OCE writes RS7X sources, but stock DLC Builder cannot build them. It needs an RS7X-aware builder (rs7string's `rs7chart` is not published yet), or RS7X support added to DLC Builder. Untested in game |
| **Editor on Fire extended-string XML** | EOF's version 8 XML opens; seven- and eight-string files are read in the RS7X string order. EOF is expected to add eight-string support, which may need revisiting |
| **EOF project folder import (`notes.eof`)** | Verified byte-exact against two real EOF project folders, ground-truthed against EOF's own loader source rather than the stale "proposed format" document that circulates online. Only pro guitar/bass tracks convert; EOF's other track formats (5-lane legacy, pro keys, vocal, variable-lane legacy/drums) are read but not yet mapped to a chart. EOF's secondary "tech notes" layer (alternate fingering/technique variants) is flagged, not imported |
| **Charter project import (`.rscp`)** | Built from Charter's own XStream converter source (github.com/Lordszynencja/Charter), not yet checked against a real Charter project file - only a hand-built test fixture so far. Report anything wrong, missing or sparse |
| **8-string guitar, 5/6-string bass for Rocksmith 2014** | Not exported: the game and RS7X 1.0 don't support them |
| **Extended parts, drums and typed data in loose folders** | Written, but FeedBack needs a host adapter that is not merged yet to play them. Use FeedPak for now |
| **6-string bass in FeedBack** | FeedBack has conflicting tuning conventions for it; display and grading of the extra range are unverified |
| **Rocksmith+ output** | New charts are written in Rocksmith+ format and play in FeedBack. Whether Rocksmith+ accepts them (for example, if `metadata.json` needs a new row) is untested |
| **Rocksmith+ Workshop `.rsw`** | Read-only. The file layout and its checksum are now known, so saving back is possible but not built yet. Every note technique, including slap and pop, is confirmed against R+ server charts, 50 user projects and a labelled test project, as are hidden chord names and bass arrangements. These open as described but may be wrong; check them in the editor |
| **In-game proof** | No export has been tested in Rocksmith 2014 or Rocksmith+. Review DLC Builder builds before sharing |
| **Keys chord panel** | Piano chords are named by pitch, but there is no piano-specific chord panel (voicings without frets) yet |
| **Lyrics over the chart** | Lyrics are synced in the [Lyrics](Lyrics) tab; there is no toggle to show them over the Tab view's roll or highway yet |
| **Standard notation** | The stave view is a viewer with simple editing; there is no full notation editor. Rests are drawn from the gaps between notes, not stored; tuplets, ties and dynamics are not drawn. Editing a keys part that has a notation file detaches that notation (OCE asks first); regenerating the notation from the edited chart is planned |
| **Live view for other parts** | The OCE highway in the [live view](Live-View) shows guitar and bass. Drums, keys, flute and other parts through FeedBack's highways (drums, keys, piano and so on) are not checked yet |
| **Charter mouse model** | Keyboard profiles include Charter's keys, but Charter's mouse behaviour (clicks, drags, wheel) is not confirmed yet, so only the standard and EOF mouse models exist. Needs a short session in Charter to note each mouse action |
| **Combining arrangements** | Works on single-level charts only (combine, then generate levels). Tone change placement is a fixed rule; anchors come from each part and may need Repair anchor coverage. Overlap bands are not drawn in the bottom-keyboard piano/drum view |
| **Difficulty generation** | OCE's own thinning method, not the game's algorithm. Review generated levels |
| **Auto alignment at import** | Heuristic, with a confidence score. Expect to correct the beat map by ear |
| **Custom drum pieces** | Kept and editable, but FeedBack's drum highway skips them, so they block a playtest |
| **Vocal playtest** | Needs a separately installed Vocal Highway provider |

## Works, but needs real-world testing

- **MIDI hardware:** recording and audition are tested with simulated devices only.
  Physical keyboards, pedals and drum kits are unverified.
- **Live instrument input:** latency and sound with real interfaces are unverified.
- **Preview audio:** slowed-down preview can smear transients (Fast mode) or add pre-echo
  (Spectral mode). The source audio itself is never changed.
- **Large songs:** tested with a 30,000-event, ten-minute chart. Frame rate depends on your
  machine.
- **Sustain editing rules, chord zone fitting and finger inheritance** are OCE's own
  policies. They are not exact copies of any official tool's behaviour.

## Reporting problems

Open an issue on the repository with:

- the OCE version;
- what you did, what you expected and what happened;
- the source file type;
- the text from the Errors panel, if any.
