# Importing: what to expect

There are three ways to bring material in:

- **File > Open** replaces the current project with the file you choose.
- **File > Open song folder** opens a whole song folder.
- **File > Import arrangements** (Ctrl+I) adds tracks from a file to the song you have
  open, keeping its audio, beat map and song details.

**Import audio** sets the backing track.

Browsing a large library instead of picking one file at a time? See the
[Folder browser](Folder-Browser), which tags each song folder by which instruments it
already has a chart for.

## General rules

- **The original is kept.** OCE stores the source file's bytes with the project, so a
  later save can still include it. Data OCE does not understand is kept unchanged, not
  dropped.
- **Nothing is guessed silently.** OCE refuses an input it cannot convert reliably, such
  as an unmapped drum pitch, a conflicting Guitar Pro capo or an unsupported MusicXML
  feature, and says why. Smaller limits are listed in the **Errors** panel after
  opening.
- **Check the beat map.** A score's tempo map almost never matches a recording exactly.
  Expect an imported score to drift by a few beats somewhere until you align it (see
  the timing options below).
- **Set the tuning.** Imports bring the source's tuning where it has one. Check it
  against the recording.
- **PSARC packages are refused.** OCE does not open game packages.
- **A song folder's own working junk is skipped automatically.** An EOF or Charter
  project folder accumulates save backups and old exports over an authoring session
  that can run well past the import size limit; OCE recognises the folder shape and
  skips that junk (EOF's loose `.bak`/`.lastsaved`/`.backup`/PSARC files; Charter's own
  `backups/` subfolder) rather than requiring it be pruned by hand first.

## Formats

| Source | Notes |
|---|---|
| FeedPak (`.feedpak` file or folder) | Every field, including stems, lyrics, tones and unknown files, which are kept as they are |
| OCE project (`.json`) | Everything. Projects saved before the rename to OCE still open |
| Rocksmith 2014 arrangement XML and vocal XML | Guitar and bass charts, lyrics. Version 7 files, and the version 8 files that Editor on Fire (EOF) writes. EOF files are kept as EOF wrote them when saved back out. Reads the song's own complete chart (`<transcriptionTrack>`), not a Dynamic Difficulty level - DD is not generated or authored by OCE yet. Seven- and eight-string guitar XML is read in the RS7X string order (strings 0-5 are low E to high e, 6 is the low B, 7 the low F#); see [Extended-range authoring](Extended-Range-Authoring) |
| Editor on Fire (EOF) project folder (`notes.eof`) | Pro guitar/bass tracks: notes, chords with per-string finger assignments and chord names, fret hand position anchors, tone changes, and techniques (hammer-on/pull-off, pitched and unpitched slides, bends, harmonics, mutes, vibrato, link-next, bass pop/slap). Read directly from the project's own binary file, even when the folder also holds arrangement XML exported earlier - that export can be stale relative to the live EOF project. EOF's other track formats (5-lane legacy, pro keys, vocal, variable-lane legacy/drums) are not yet converted. EOF's secondary "tech notes" layer (alternate fingering variants) is flagged in the Error Finder, not imported. A 5/6-string bass charted on a guitar-shaped track is flagged rather than silently imported as guitar - see below |
| Charter project folder (`.rscp`, any filename) | Notes, chords with named/fingered chord templates, fret hand position anchors with their real stored widths, tone changes, section markers, and the same technique set as EOF above. Read directly from the project's own XML file. Only the current project format (chartFormatVersion 3) is supported; an older file is refused with a clear message rather than being misread. The same 5/6-string-bass-as-guitar check below also runs on Charter imports |
| MIDI (format 0 and 1) | Each track/channel becomes a part: channel 10 is drums, everything else piano roll. Program changes pick an approximate guide sound. Format 2 and SMPTE timing are refused |
| MusicXML (`.musicxml`, `.xml`) and compressed `.mxl` | Part-wise scores with several parts. On tab staves, a slide or glissando to the next note on the same string becomes a slide to that note's fret. Numeric dynamics become velocities; tempo marks affect the beat map. Ornaments and navigation it cannot play are refused or listed. Notation it cannot turn into a chart is kept as a read-only part |
| Guitar Pro 3-8 (`.gp3` `.gp4` `.gp5` `.gpx` `.gp`) | Needs FeedBack core next to OCE (it uses FeedBack's Guitar Pro converter). Chord shapes are named from their sound. Capo is read from the track or staff. Guitar tracks past fret 24 import as piano-roll parts with a warning. Piano-roll parts are labelled with their instrument (flute, violin, synth…) from the track name or its General MIDI instrument; see [other pitched parts](Other-Pitched-Instruments) |
| GoPlayAlong sync files (.gpa) that come with a score | OCE asks whether to use the sync's beat map, which is timed to the song audio, or keep the existing one. Song details the score lacks (usually the year) are filled from the audio file's tags |
| FeedBack loose song folders | Flat XML/audio/art folders, and folders OCE wrote (read back in full from their editable master) |
| Rocksmith+ song folders | `Official_*.xml` and user-made `UGC_*.xml` charts (guitar, bass and keyboard), `metadata.json`, lyrics, tones and `audio.wem` (needs vgmstream to play). Opened through **Open song folder**. The song uses one beat map, taken from the official charts; user-made charts left on a flat placeholder tempo keep their note times on it. Each chart gets its R+ tone with its full gear from the folder's `tone_*.json`, and an edited chart is saved with the same tones |
| Rocksmith+ Workshop projects (`.rsw`) | **Read-only**, formats 21, 22 and 23. Each arrangement opens with its type (Lead, Alt Lead, Rhythm, Alt Rhythm, Bass, Alt Bass), tuning, capo and cent offset, plus notes, chords, techniques, hand shapes (including arpeggios and hidden names), tempo, sections, phrases and tones. R+ Workshop's scratch pad opens as the part's scratch track. Checked against six projects whose R+ server charts are available (every note, chord and beat matches) and read across 50 more user projects, guitar and bass. Every note technique is confirmed, including slap and pop, taps, natural and pinch harmonics and ignored notes, as are right-hand notes, hidden chord names and bass parts OCE cannot write `.rsw` files yet |

Audio: anything your browser plays. Other formats can be previewed through FFmpeg, and
Wwise `.wem` through vgmstream. The original audio bytes are always kept.

## A 5/6-string bass charted as guitar (EOF/Charter)

EOF has no native 5- or 6-string bass track format, so some charters author one on a
guitar-shaped fretboard instead, often also halving Rocksmith's pitch-detection
reference pitch (`TuningPitch` 220 instead of the standard 440 - a trick that plays the
chart an octave higher than it sounds, so Rocksmith's detector can still track the
extended low range). Imported as-is, that becomes a 6-string guitar chart with a
misleadingly deep tuning rather than the bass part it really is.

OCE checks for this on every EOF and Charter import, for a guitar-typed 5- or 6-string
arrangement (a 4-string part is already classified as bass directly from its string
count):

- If a Rocksmith Toolkit project sits next to the chart (`.rs2dlc`, or the older
  `.dlc.xml`), OCE reads its arrangement label and `TuningPitch` for that track - the
  strongest signal, since it's the author's own record of what the part really is.
- Otherwise, a guitar-typed track tuned uniformly deep (every string down at least 4
  semitones, one of them down at least 5) is flagged, unless the project already has a
  genuine separate bass arrangement - which stops this from firing on ordinary
  low-tuned guitar/bass pairs that just happen to share a deep tuning.

Either way, the result is a note in the Error Finder naming the arrangement and the
evidence, not a silent reclassification - re-flag the arrangement as Bass yourself (see
[Guitar and bass authoring](Guitar-and-Bass-Authoring)) if it agrees with the warning.
Once it's a Bass arrangement, [Extended-range authoring](Extended-Range-Authoring)
covers 5/6-string bass layouts and what each export target supports.

## Import arrangements: merge in, or open as a new project

If the file you pick for **Import arrangements** brings its own ready-to-use audio (a
FeedPak, an Editor on Fire or Charter project, another `.oce-folder`), the dialog asks
what you want:

- **Import selected arrangements into the current project** (the default) adds the
  chosen tracks to the song you have open, keeping its audio, beat map and song
  details - the original behaviour.
- **Open the entire file as a new project** replaces the current project outright,
  audio and all, the same as **File > Open**. OCE asks first if you have unsaved edits.

A source with no audio of its own (a bare arrangement XML, Guitar Pro or MIDI chart)
only ever merges in, same as before.

## Timing options for Import arrangements

When adding tracks to a song that already has a beat map, choose how they line up. The
dialog shows what the selected option does, under the Timing list.

![Import arrangements: the Timing choice with its explanation, and the start time](images/import-dialog.png)

| Option | What it does | Use it when |
|---|---|---|
| Keep source timing in seconds | Notes keep their position relative to the start of the file. The song's beat map is unchanged | The source is already timed to this exact audio |
| Align source beat positions to current beat map | Each note goes to the same bar and beat in your song as in the file. The song's beat map is unchanged | Your beat map already matches the audio |
| Use this score's beat map for the song | Replaces the song's beat map with the file's. Notes already in the song keep their times | The song has no real beat map yet (the default when the song has no notes) |
| Auto-align to the song audio: beat-tracker ensemble | Slower tool that aligns the score to the audio, then replaces the beat map with the result | You have the optional local tools. About 1-2 minutes; check the result |
| Auto-align to the song audio: sync engine | Faster but less accurate version of the above | You have the optional local tools. About 30 seconds; check the result carefully |

**Place source start at (seconds)** shifts everything imported by that many seconds,
including a replaced beat map. It starts at 0. With the optional tools
installed, an import can also add **ML suggestion** versions of each part (anchors,
fingering, techniques, piano hands) to compare against the original part. Every
auto-alignment reports its own confidence; listen through the result.

Guitar Pro often puts one guitarist's acoustic, rhythm, solo and effect sections on
separate tracks. After importing, **Arrangement > Combine arrangements…** turns them into
one chart with tone changes; see [Managing arrangements](Arrangements#combine).

If a project was imported before its beat map was right, **Tempo > Restore score beat
map** puts the score's own beat map back.

## The beat map (Tempo menu)

The beat map is the list of beat markers lined up with the song audio. Everything in the
chart is placed on it. The **Tempo** view shows it over the waveform; hover over a Tempo
menu item to see what it does.

![The Tempo menu](images/tempo-menu.png)

| Menu item | What it does |
|---|---|
| Beat map | Switches to the Tempo view |
| Tap tempo | After 3 taps, sets the whole song to one constant tempo from the first beat |
| Import beat map… | Takes only the beat map from another file: a GoPlayAlong .xml, a .json list of beats, or any song file OCE opens. Right-click the Tempo button for the same thing (**Import beat map from file**) |
| Restore score beat map | Guitar Pro imports only: puts the score's own beat map back, if it fits the notes better |
| Auto generate beat map… | Analyses the audio and shows a suggested beat map in green. Nothing changes until **Accept suggested map** |
| Align beats to transients | Nudges every beat marker to the nearest attack in the audio, within 0.12 s |
| Fit map to audio | Spreads all beats evenly so the last one lands at the end of the audio. Discards the previous beat map |
| Shift beat map… | Slides the beat map and everything on it earlier or later |
| Constant BPM… | Sets the whole song to one tempo |
| Tempo ramp… | Speeds up or slows down smoothly between two beats |
| Time signature… | Changes the bar grouping from the beat at the cursor |
| Add beat at cursor / Remove current beat | Adds or removes one beat marker |

**Move notes with beats** (a checkbox in the Tempo view) decides whether notes follow
most of these changes. Leave it off when you are lining the beat map up with the audio
and the notes are already in the right place in time; turn it on to keep notes on the
same bar and beat while you change the tempo. **Add beat** and **Remove beat** never move
notes; a GoPlayAlong beat map always does.

## Opening from FeedBack

As a FeedBack plugin, **My Library > Open in Chart Editor** opens a song from your library.
If you have unsaved edits, OCE asks before replacing them. If you cancel, or a newer load
takes over, the current project stays as it was.
