# Open Chart Editor

Open Chart Editor (OCE) is an open-source chart editor for rhythm-game style
instrument charts: guitar and bass (4 to 8 strings), piano, drums, other pitched
instruments and vocals. It is built for [FeedBack](https://git.barlind.se/freedBack/feedBack)
first, and can also read and write Rocksmith 2014 and Rocksmith+ chart formats for
compatibility. OCE is not affiliated with Ubisoft.

OCE is a work in progress (version 0.11). Read
[What isn't implemented yet](Not-Yet-Implemented) before you rely on it for a
finished release.

![The editor: a six-string lead guitar part on the tab highway, with the beat map, sections and anchors above it and the Error Finder below](images/tab-view.png)

## What it does

- **Edit charts** on a timeline that follows a beat map you align to the song audio.
  Guitar and bass use a tab highway, piano and drums use a piano roll / drum grid, and
  every part can also be viewed on a standard-notation stave. Lyrics are synced in their
  own tab by tapping the Space bar along with the song.
- **Import** from Guitar Pro, MIDI, MusicXML, FeedPak, Rocksmith 2014 XML,
  Rocksmith+ song folders, Editor on Fire and Charter projects, and more.
  See [Importing](Importing).
- **Save and export** to FeedBack (FeedPak or loose song folder), a DLC Builder
  project for Rocksmith 2014, a Rocksmith+ song folder, or the complete editable
  project. See [Saving and exporting](Saving-and-Exporting).
- **Playtest** the arrangement you are editing in FeedBack's own highway, when OCE runs
  as a FeedBack plugin.
- **Browse a working-folder library** tagged by which instruments each song already has
  a chart for, and **combine sections from several songs** into one new chart - a full
  album, or a compilation pulled from specific sections across many songs. See
  [Folder browser](Folder-Browser) and [Chart Combiner](Chart-Combiner).

## Pages

- [Installing and running](Installing-and-Running)
- [Keyboard shortcuts](Keyboard-Shortcuts)
- [Managing arrangements: clone, lock, hide, delete, combine](Arrangements)
- [Guitar and bass authoring](Guitar-and-Bass-Authoring)
- [Extended-range authoring: 5/6-string bass, 7/8-string guitar](Extended-Range-Authoring)
- [Piano authoring](Piano-Authoring)
- [Drum charting](Drum-Charting)
- [Lyrics: sheet, syllables and tap timing](Lyrics)
- [Chart Combiner: splice sections from several songs](Chart-Combiner)
- [Spectrum view: notation, waveform and pitch spectrogram together](Spectrum-View)
- [Importing: what to expect](Importing)
- [Saving and exporting: what to expect](Saving-and-Exporting)
- [Folder browser: a tagged working-folder library](Folder-Browser)
- [What isn't implemented yet](Not-Yet-Implemented)

## Licence

GNU Affero General Public License v3.0 only (AGPL-3.0-only), the same licence as
FeedBack. Third-party material and its licences are listed in
`THIRD-PARTY-NOTICES.txt` in the repository.

## What OCE will not do

OCE does not read, build or sign PSARC packages, and does not use or touch any game
encryption keys. For Rocksmith 2014 it hands a ready project to
[DLC Builder](https://github.com/iminashi/Rocksmith2014.NET), which does the packaging.
