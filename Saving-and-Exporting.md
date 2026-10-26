# Saving and exporting: what to expect

**Save As** (Ctrl+Shift+S) chooses a target. **Ctrl+S** saves to the target you last
chose. Each target uses its own format: a file made for FeedBack is not the same as a
project for Rocksmith 2014, so pick the one for where the chart is going.

## Keep the editable project

**Editable chart project (.json)** is the only target that keeps everything: all
instruments and layouts, every difficulty level, techniques, tones, scratch tracks,
source files and the embedded audio. Save one alongside any export.

Every other target also writes the full editable master (`editable.oce.json`) into its
output. So a part a target cannot use is never lost; it is simply not playable there.

**Hidden** arrangements (Arrangement > Hide) are never written to a build or playtest;
they stay in the editable master. See [Managing arrangements](Arrangements#hide).

## Delivery

FeedPak, loose folder, DLC Builder project and Rocksmith+ folder can be delivered as a
**ZIP / file download** or straight into a **folder**. A folder export always creates a
new child folder and never overwrites existing files. When your browser supports it, OCE
uses the system Save dialog and remembers each target's destination separately.

## Targets

### FeedBack FeedPak (`.feedpak`)

The main FeedBack format: FeedPak 1.25, packed as a ZIP or written as a `.feedpak`
folder.

- **Content:** all instruments and string counts, piano, drums, vocals, tones and
  stems.
- **Validation:** checked against the bundled FeedPak schemas before it is written.
- **Audio:** needs real backing audio. If no stem is OGG or WAV, OCE adds an OGG full
  mix (needs FFmpeg) and keeps your original as an extra stem.
- **Phrases:** every note must sit inside a phrase at every difficulty level. If one
  doesn't, the export names the uncovered events and writes nothing. Add or move a
  phrase marker to fix it.
- **Kept as they are:** files and fields OCE does not understand. A pack without a year or
  album is saved without them.
- **Before saving:** if a part would lose its link to its written notation, or a lesson in
  the pack would be affected, OCE lists what changes and asks you to confirm. See
  [Parts with written notation](Piano-Authoring#parts-with-written-notation-feedpak).
- **Keys parts** keep their instrument type (piano, organ, …) and are saved without the
  guitar-only tuning, capo and string fields.

### FeedBack loose song folder

A flat folder FeedBack's standard loose loader can play.

- **Charts:**
  - six-string guitar and four-string bass as Rocksmith-style XML;
  - piano parts as keyboard XML;
  - vocals.
- **Audio:** as `audio.mp3` (OCE encodes one with FFmpeg if your audio is not MP3 or
  WEM), plus cover art.
- **Typed data:** a `manifest.json` and typed data carrying everything else (extended
  layouts, drums, difficulty levels). FeedBack needs a host adapter that is not merged
  yet to play those from a loose folder.
- **Source XML:** XML files from the source folder are kept as `editor/original-source/*.xml.original`.
  This stops FeedBack loading them twice.

For extended-range guitar or bass, or drums, use FeedPak.

### Rocksmith+ song folder

Writes **new** chart files into a Rocksmith+ style song folder and never touches the
original files:

- a changed chart becomes the next revision `Official_*_v<n>.xml`;
- a new keyboard chart gets the grand piano tone and its own ID.

FeedBack reads these folders as loose folders. Whether Rocksmith+ itself accepts the new
files is not tested.

### DLC Builder project (Rocksmith 2014)

![Save As with the DLC Builder project chosen: guitar parts ticked, piano and drums not available](images/save-as.png)

A project folder that opens directly in [DLC Builder](https://github.com/iminashi/Rocksmith2014.NET),
which builds the actual package. OCE does not build packages.

- **Contents:**
  - `project.rs2dlc` with the song details filled in;
  - one XML per selected arrangement, plus vocals;
  - tones;
  - audio as PCM WAV, with your original kept too;
  - a cover (a plain placeholder if you have none);
  - the editable master.
- **Arrangements:** you tick which ones to include. Six-string guitar and four-string
  bass are supported. Seven-string guitar is written in the RS7X layout for the
  rs7string mod (see [Extended-range authoring](Extended-Range-Authoring#seven-string-guitar-for-rocksmith-2014-rs7x)).
  Other parts stay in the master only.
- **Settings:** author name, DLC key and cover are set in the dialog and remembered with
  the project.
- **Song year:** DLC Builder needs one. Save As has a **Song year** field, filled in when
  the song has a year. If it has none, OCE asks for it before saving (Ctrl+S included) and
  keeps it in Song details. OCE never makes up a year: imports record one only when the
  score, the R+ metadata or the audio's tags give one, and the other targets save a song
  without a year as it is.
- **Checks:** the stock game's limits are checked first, such as chord and phrase name
  lengths, at most four tones per arrangement, 32 bend points and valid chord shapes.
  FeedBack-only data the game cannot hold is dropped from the XML with a warning.
- **Audio:** non-PCM audio is decoded to a full-length PCM copy (up to 128 MiB
  decoded). A project with only `.wem` audio needs the original audio file.
- **Not proven in game:** nothing here has been tested in the game itself; review the
  build in DLC Builder.

### Rocksmith 2014 arrangement XML / vocal XML

A single stock-compatible guitar or bass arrangement as XML, or the lyrics as vocal XML.
Use these for other tools; for a whole song, use the DLC Builder project.

## Playtest (FeedBack plugin)

**Build and playtest** writes a uniquely named preview FeedPak into your FeedBack library
and starts playback, from the start, the cursor or the selected loop. It plays the
difficulty level you are viewing, including unsaved edits. **End playtest** returns to the
editor where you were. **Remove generated preview build** deletes that preview. Opening
or editing a project never writes to your library.
