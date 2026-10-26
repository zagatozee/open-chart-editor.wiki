# Guitar and bass authoring

This page covers six-string guitar and four-string bass. Other string counts work the
same way; [Extended-range authoring](Extended-Range-Authoring) covers what is different
about them.

## Set up the arrangement

1. **Get audio and a beat map.** Open a song, or start with **File > New project** and
   **File > Import audio**. Then go to the **Tempo** view and line the beats up with the
   waveform. You can drag beat markers, tap the tempo, or import a beat map. The Tempo
   menu also has Auto generate beat map, Align beats to transients, tempo ramps,
   Constant BPM and time signatures (see [the beat map](Importing#the-beat-map-tempo-menu)).
   Automatic suggestions are guesses; check them by ear.
2. **Add the part** with the **+** arrangement button: choose guitar or bass.
3. **Settings inspector** (Ctrl+3) sets:
   - name and instrument label;
   - role (lead, rhythm or bass) and priority (main, alternative or bonus); the
     Rocksmith 2014 export uses these;
   - string count, tuning offsets per string, and capo;
   - tuning reference in cents (0 = A440). This changes the chart's guidance only, not
     your audio;
   - the guide instrument OCE uses to play the notes back to you.

   The defaults are standard tunings. Set the tuning your recording actually uses.

To clone, lock, hide, delete or combine arrangements, see
[Managing arrangements](Arrangements).

## Enter notes

- Put the cursor on a string with the arrow keys, then type the fret: 0-9, numpad for
  10-19, Ctrl+numpad for 20-24. Or double-click the highway.
- The note lands on the cursor, snapped to the grid. Change the snap in the toolbar or
  with + / -.
- Drag notes to move them and drag the tail to change the sustain. [ and ] change
  sustains by a snap step.
- The **Shift** menu transposes, and moves notes to another string either keeping the
  fret or keeping the pitch. It checks the whole selection first and refuses if any note
  would not fit.
- The **Properties** inspector (Ctrl+1) edits the selected notes: fret, sustain,
  techniques, bend curves, slides, left-hand fingering, tap, picking direction and
  more.

Technique keys are listed on [Keyboard shortcuts](Keyboard-Shortcuts). Palm mute and
fret-hand mute switch each other off.

**Fret display.** Frets are shown relative to the capo by default (fret 0 = the capo),
which is how FeedBack charts store them. You can switch the display to physical frets.
The Rocksmith 2014 XML export always writes physical frets.

## Chords

- Select notes played together and press **F** to make a chord. OCE names it from how it
  sounds in your tuning, ignoring the capo.
- The **Chords** inspector (Ctrl+2) holds the chord library. It can search chords and
  edit a shape on a live diagram: fingers, open and muted strings, thumb.
- **Chord zones** (hand shapes) can show the chord, show fingerprints only, or show an
  arpeggio (Shift+F cycles them), and can hide the name.
- **N** adds or removes repeat strums inside a zone.
- The **Chords** menu also has:
  - bulk fingerprint generation and removal;
  - splitting chords;
  - **Fit zone ends** and **Shorten zones by gutter**;
  - **Repair anchor coverage**, which proposes missing hand positions (anchors) for the
    current difficulty.

## Chord strip

Below the strings, the **chord strip** shows a chord box for every hand shape, and for
every chord that is not inside a hand shape:

- each block lasts as long as the shape is held;
- the header names the chord and the frets it uses ("F♯m7 · fret 2–4"). A chord with no
  name of its own gets one suggested from its notes; "B8" is a B octave shape;
- the **shading** in each box is the fret-hand position (anchor) at that moment: the frets
  the Rocksmith lane highlight covers, even ones the chord does not use. The box shows a
  spare fret either side, so you can see where the highlight starts and stops.

![Tab-style chord boxes: the shading is the anchor zone](images/chord-strip.png)

Click a block to select its hand shape or chord. In the label column:

- **Chords ▾** folds the strip to a thin row of names (click again to open it);
- **⟳** switches between tab-style boxes and **upright** boxes;
- **⇡ / ⇣** moves the strip above or below the strings.

The View menu has the same three: **Show / hide chord strip**, **Chord diagrams upright /
tab-style** and **Chord strip above / below strings**. OCE remembers your choices.

**Upright boxes** look like a traditional chord chart and are all the same width:

- strings run down the box, low string on the left, in their string colours;
- ○ marks an open string and × a muted one, above the nut;
- each fret row is numbered on the right.

A box may reach past a short block into free space, so even quick shapes get one.

![Upright chord boxes, with fret numbers on the right](images/chord-strip-upright.png)

![Upright boxes on a lead part's octave shapes](images/chord-strip-upright-lead.png)

Seven- and eight-string charts get taller tab-style boxes and wider upright ones. The
strip is hidden while [several arrangements are shown together](Several-Arrangements-Together).

## Phrases, sections and difficulty

- **Ctrl+P** adds a phrase and **Alt+S** a section.
- The **Difficulty** menu generates simpler levels from the current one. It can also
  duplicate or remove a level, and copy or clear one phrase's content at a chosen level.
  Every level stays editable.
- The level generator is OCE's own thinning method. It does not copy any game's
  algorithm, so check the results.
- FeedBack plays its phrase-by-phrase difficulty only from levels you have authored. OCE
  does not add any levels for you.

## Tones

The **Tones** view edits Rocksmith-style tone definitions (amp, cabinet, pedals and
racks) and when each tone switches in. You can listen to an approximation in the
browser. See [What isn't implemented yet](Not-Yet-Implemented#tones): tone selection for
FeedBack's tone plugins is the biggest open item.

## Checking your work

- **Errors** (Ctrl+B) is the Error Finder. Choose the rule set (FeedBack, RS2014 stock,
  or editor conventions), then click a finding to jump to it.
- **View > Stave** shows the part on a standard-notation stave, synced to the timeline.
  It uses your tuning, and simple edits made there go into the normal undo history.

  ![The stave panel under a guitar part in E♭ tuning](images/stave-guitar.png)
- **Playtest** (FeedBack plugin only) builds a temporary preview pack and plays the
  arrangement in FeedBack, from the start, from the cursor, or over the selected loop.
  **Remove generated preview build** deletes it again.

## Where it can go

| Target | Six-string guitar / four-string bass |
|---|---|
| FeedPak, FeedBack loose folder | Yes, every field |
| DLC Builder project (Rocksmith 2014) | Yes. Some FeedBack-only data (such as bend intent marks) is dropped with a warning; the editable master keeps it |
| Rocksmith 2014 arrangement XML | Yes |
| Rocksmith+ song folder | Yes, as new chart files |

See [Saving and exporting](Saving-and-Exporting) for the details.
