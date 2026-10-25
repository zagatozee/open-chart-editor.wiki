# Drum charting

Drum parts use a grid with one lane per kit piece. Like the piano roll, the **⟳** button
switches between lanes on the left and a falling-notes view.

![A drum part: kick, snare and closed hi-hat, with a crash on the first beat](images/drums.png)

## Kit pieces

OCE has 18 standard pieces:

| Group | Pieces |
|---|---|
| Kick and snare | kick, snare, snare cross-stick (`snare_xstick`) |
| Hi-hat | closed, open, pedal |
| Toms | high, mid, low, floor |
| Cymbals | crash left, crash right, ride, ride bell, splash, china, stack |
| Other | bell |

A source file can use its own **custom piece IDs**. Each one gets its own lane, labelled
with the name from the source kit. Custom IDs are kept exactly, but see the playtest
limits below.

## Entering and editing hits

- Double-click a lane to add a hit. Up / Down move the cursor between lanes.
- **Properties** (Ctrl+1) edits:
  - the piece;
  - velocity, 1-127;
  - ghost notes, flams and cymbal chokes.
- **Ctrl+L** selects every hit on the same piece.
- Simultaneous hits can be grouped like chords, and the drum view never shows guitar
  chord names.

**View > Stave** shows the kit on a percussion stave:

![The stave panel for a drum part](images/stave-drums.png)

## Listening

OCE plays hits with its own 18 synthesised drum voices, which follow ghost dynamics,
flams and chokes. An open hi-hat is cut off by the next closed or pedal hi-hat. These
voices are listening aids, not drum samples. Custom pieces play a generic click.

## Recording and importing

- **MIDI:** channel 10 (the General MIDI drum channel) imports as a drum part. A drum
  pitch with no matching piece stops the import with a message, so you can remap it
  first; OCE never guesses.
- **Guitar Pro and MusicXML** percussion import the same way.
- You can record drums from a MIDI kit like a keyboard part (Playback > Connect MIDI,
  Record MIDI).

## Difficulty levels

You can author several difficulty levels. In a FeedPak, FeedBack's drum highway plays the
highest level. The other levels, groups and lanes are kept in a sidecar that OCE reads
back. If another tool edits the hits in the pack, OCE notices that its sidecar is out of
date, keeps the edited hits, and warns you rather than overwrite them.

## Playtest and targets

| Target | Drums |
|---|---|
| Editable JSON, FeedPak | Yes, every field |
| FeedBack loose folder | In the typed data; FeedBack needs a host adapter that is not merged yet to play it |
| Rocksmith 2014, Rocksmith+ | No |

- Playtest uses FeedBack's 3D Drum Highway, which needs WebGL2.
- Playtest refuses, before writing anything, when visible hits have no lane in the active
  drum kit. FeedBack's current highway skips custom piece IDs, so hits on custom pieces
  also block a playtest.
- OCE never changes your FeedBack kit settings.
