# Extended-range authoring: 5/6-string bass, 7/8-string guitar

Guitar and bass can each have any string count from 4 to 8. Editing works exactly as in
[Guitar and bass authoring](Guitar-and-Bass-Authoring). This page covers what changes
with the string count.

![A seven-string guitar part: the low B is the bottom lane](images/seven-string.png)

## Default layouts

String 0 is always the lowest string. The defaults are standard tunings; set the tuning
your instrument really uses.

| Instrument | Default open strings, low to high |
|---|---|
| 5-string bass | B0 E1 A1 D2 G2 |
| 6-string bass | B0 E1 A1 D2 G2 C3 |
| 7-string guitar | B1 E2 A2 D3 G3 B3 E4 |
| 8-string guitar | F#1 B1 E2 A2 D3 G3 B3 E4 |

You can also set custom open-string pitches. OCE converts them to standard tuning
offsets for the game formats and keeps your own layout in the editable master and
FeedPak.

## Changing the string count

Settings > string count changes it at any time. Adding strings never moves your notes.
OCE refuses to remove a string that still has notes or chord-shape data on it, at any
difficulty level, rather than throwing them away. Move or delete those notes first.

Chord diagrams, the chord editor, Shift > Move up/down one string and the stave all
follow the string count.

![The stave for a five-string bass](images/stave-5-string-bass.png)

## What each target supports

| Target | 5-string bass | 6-string bass | 7-string guitar | 8-string guitar |
|---|---|---|---|---|
| Editable JSON | Yes | Yes | Yes | Yes |
| FeedPak | Yes | Yes (see note) | Yes | Yes |
| FeedBack loose folder | In the typed data (see note) | In the typed data | In the typed data | In the typed data |
| DLC Builder project (RS2014) | No | No | Yes, in the RS7X layout | No |
| RS2014 arrangement XML | No | No | No | No |

Notes:

- **FeedPak** carries every layout. FeedBack's highways display them. Five-string bass
  is covered by OCE's playback tests.
- **6-string bass:** FeedBack currently has conflicting conventions for its tuning, so
  how the extra range is shown and graded is unverified.
- **8-string guitar:** a FeedBack highway labelled the lowest string E1 instead of F#1.
  This was fixed with a local patch; check your FeedBack version.
- **Loose folders:** FeedBack's standard loose-folder reader only plays six-string
  guitar and four-string bass XML. Extended parts are kept in the folder's typed data,
  but FeedBack needs a host adapter that is not merged yet to play them from a loose
  folder. Use FeedPak for extended parts.
- Parts that a target cannot carry are never lost: every export also includes the full
  editable master.

## Seven-string guitar for Rocksmith 2014 (RS7X)

Rocksmith 2014 itself only knows six strings. The community
[rs7string](https://github.com/SomeeName/rs7string) mod adds a seven-string mode, using a
layout called [RS7X](https://github.com/SomeeName/rs7string/blob/main/docs/release/RS7X-SPEC.md).

When you tick a seven-string guitar part in **Save As > DLC Builder project**, OCE
always writes it in the RS7X layout:

- The arrangement XML uses the RS7X string order. Strings 0-5 are the normal low E to
  high e, and the low B becomes string 6. OCE renumbers notes, chords and chord shapes
  for you; your project keeps its own order.
- The tuning has seven entries.
- `rs7x.json` sits beside the XML. It holds:
  - the seven-string tuning object for the package (`string0`-`string5` then
    `Rs7String6`);
  - each chord shape's low-B column;
  - where the low B is used;
  - the rules the package builder has to follow.
- Before writing, OCE checks the spec's rules:
  - exactly seven strings, with the extra string the lowest;
  - frets 0-24;
  - every chord shape has a note on the six normal strings;
  - plain ASCII chord, phrase and section names, chord names at most 30 characters.

**Important:** stock DLC Builder only builds six-string packages. It cannot add the RS7X
data, which lives inside the compiled game file. A seven-string export therefore needs an
RS7X-aware builder (rs7string's own `rs7chart` is announced but not yet published).
Players need the rs7string mod. OCE does not compile game files or build packages itself.

FeedPak and loose folders do not use RS7X. They have their own extended-range format.

Opening seven- and eight-string XML works the other way round: OCE reads it in the RS7X
order and puts the low strings back at the bottom. That includes OCE's own RS7X export and
Editor on Fire version 8 files. XML written by FeedBack's Guitar Pro converter (marked with
a `stringCount` on its tuning) keeps FeedBack's lowest-first order. Editor on Fire's
extended-string output may change as it adds eight-string support; if an extra string
lands on the wrong lane, report which tool and version wrote the file.

8-string guitar and 5/6-string bass are not exported for Rocksmith 2014. RS7X 1.0 does
not cover them for players yet.
