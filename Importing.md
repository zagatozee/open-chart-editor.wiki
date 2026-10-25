# Importing: what to expect

There are three ways to bring material in:

- **File > Open** replaces the current project with the file you choose.
- **File > Open song folder** opens a whole song folder.
- **File > Import arrangements** (Ctrl+I) adds tracks from a file to the song you have
  open, keeping its audio, beat map and song details.

**Import audio** sets the backing track.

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

## Formats

| Source | Notes |
|---|---|
| FeedPak (`.feedpak` file or folder) | Every field, including stems, lyrics, tones and unknown files, which are kept as they are |
| OCE project (`.json`) | Everything. Projects saved before the rename to OCE still open |
| Rocksmith 2014 arrangement XML (v7) and vocal XML | Guitar and bass charts, lyrics |
| MIDI (format 0 and 1) | Each track/channel becomes a part: channel 10 is drums, everything else piano roll. Program changes pick an approximate guide sound. Format 2 and SMPTE timing are refused |
| MusicXML (`.musicxml`, `.xml`) and compressed `.mxl` | Part-wise scores with several parts. Numeric dynamics become velocities; tempo marks affect the beat map. Ornaments and navigation it cannot play are refused or listed. Notation it cannot turn into a chart is kept as a read-only part |
| Guitar Pro 3-8 (`.gp3` `.gp4` `.gp5` `.gpx` `.gp`) | Needs FeedBack core next to OCE (it uses FeedBack's Guitar Pro converter). Chord shapes are named from their sound. Capo is read from the track or staff. Guitar tracks past fret 24 import as piano-roll parts with a warning |
| Guitar Pro audio sync folders (GPA) | OCE offers the score's own beat map, which is timed to the audio |
| FeedBack loose song folders | Flat XML/audio/art folders, and folders OCE wrote (read back in full from their editable master) |
| Rocksmith+ song folders | `Official_*.xml` charts (guitar, bass and keyboard), `metadata.json`, lyrics and `audio.wem` (needs vgmstream to play). Opened through **Open song folder** |
| Rocksmith+ Workshop projects (`.rsw`) | **Read-only**: notes, chords, techniques, tempo, sections and phrases come in as a new project. OCE cannot write `.rsw` files |

Audio: anything your browser plays. Other formats can be previewed through FFmpeg, and
Wwise `.wem` through vgmstream. The original audio bytes are always kept.

## Timing options for Import arrangements

When adding tracks to a song that already has a beat map, choose how they line up:

| Option | Use it when |
|---|---|
| Use this score's tempo map for the song | The song has no real beat map yet. This replaces the map |
| Align source beat positions to current beat map | Your beat map already matches the audio; the score's bars and beats are placed onto it |
| Keep source timing in seconds | The source is already timed to this exact audio |
| Auto-align to the song audio: beat-tracker ensemble | Needs the optional local tools. About 1-2 minutes |
| Auto-align to the song audio: sync engine | Needs the optional local tools. About 30 seconds |

You can also shift the incoming material by a time offset. With the optional tools
installed, an import can also add **ML suggestion** versions of each part (anchors,
fingering, techniques, piano hands) to compare against the original part. Every
auto-alignment reports its own confidence; listen through the result.

Guitar Pro often puts one guitarist's acoustic, rhythm, solo and effect sections on
separate tracks. After importing, **Arrangement > Combine arrangements…** turns them into
one chart with tone changes; see [Managing arrangements](Arrangements#combine).

If a project was imported before its beat map was right, **Tempo > Restore score tempo
map** puts the score's own map back.

## Opening from FeedBack

As a FeedBack plugin, **My Library > Open in Chart Editor** opens a song from your library.
If you have unsaved edits, OCE asks before replacing them. If you cancel, or a newer load
takes over, the current project stays as it was.
