# Piano authoring

Piano (keys) parts use a piano roll: one lane per MIDI pitch, time running along the
timeline. Other pitched instruments (organ, synth, strings and so on) use the same piano
roll.

![A piano part in the roll: right-hand chords above, a left-hand bass line below](images/piano-roll.png)

## The roll

- The roll always shows at least the 88 piano keys (A0 to C8). Notes outside that range
  widen the view; the full MIDI range 0-127 is allowed.
- The **⟳** toolbar button switches the roll between keyboard-on-the-left and
  keyboard-at-the-bottom. Bottom is a falling-notes view: during playback it scrolls
  smoothly, with the playhead just above the keyboard.
- Alt+wheel changes lane height; Ctrl+wheel zooms.

## Entering and editing notes

- Double-click the roll to enter a note at that pitch. The cursor and Up / Down move
  between pitches.
- Drag notes to move them and drag tails to change their length.
- **Properties** (Ctrl+1) edits:
  - MIDI pitch, 0-127;
  - velocity, 0-127 (0 is silent in the editor's guide playback);
  - hand: left, right or unassigned.
- **Hands:** assign by a split point (a MIDI pitch: notes below it go to the left hand),
  or set the selected notes to left, right or unassigned. Hand shading can tint the
  roll by hand.
- **Chords** on piano are named from their pitches. Guitar chord-shape rules (frets,
  fingers, "incomplete chord" labels) do not apply to piano.
- **Ctrl+L** selects every note of the same pitch.

## Note colours

The **Settings** inspector tab has a **Note colors** preset picker for the piano roll, next
to hand shading. **Editor (original)** is the editor's own scheme, cycling its eight string
colours by pitch class. Every other preset — Classic, Emerald, Vivid, Pastel, Ice, Legacy
and Octaves — matches one of FeedBack's own Keys Highway 3D palettes, so a part looks the
same in the editor as it will on the player's highway. Octaves colours by octave instead of
pitch class, with sharps shown half as bright as naturals.

![Note colors set to Vivid: each pitch class gets its own colour from the preset, matching FeedBack's Keys Highway 3D](images/piano-note-colors.png)

Accidentals always use the preset's sharp entry, since the editor has no note spelling to
tell a sharp from a flat. The choice is remembered between sessions and applies to every
piano part you view, not just the current one.

## Recording from a MIDI keyboard

1. **Playback > Connect MIDI** asks your browser for MIDI access. OCE only asks when you
   choose this.
2. Choose the device, then **Record MIDI**.
3. A count-in can start recording after a set number of beats or bars.

The sustain pedal extends released notes. **Audition MIDI** lets you play through the
editor's guide sound without recording. Recording has only been tested with simulated
devices, not real hardware.

## Parts with written notation (FeedPak)

A FeedPak keys part can carry a notation file (standard notation) that FeedBack's Staff
View, Keys 3D and lessons use.

- **Notation-only parts** open as editable keys parts. With FeedBack core next to OCE, the
  notes are built with FeedBack's own rule, so they match what FeedBack plays. Saved
  unedited, the part stays notation-only. Without FeedBack core it stays read-only.
- **Hands** missing from the notes are filled in from the notation's right-hand and
  left-hand staves. A hand you set is never changed.
- **The key signature** comes from the notation, or from MusicXML or an R+ chart, and the
  stave uses it instead of guessing.
- **The instrument type** (piano, organ, …) is kept when saving.
- **Changing only the beat map** keeps the notation: if the notes moved with the beats,
  the notation file is re-timed to match. **Editing notes** detaches the notation, because
  it no longer matches; OCE asks before saving and lists what the part will lose.
- **Lessons** in the pack are checked, and OCE warns before a save changes what a lesson
  judges.
- **Playtest** keeps the notation link for an unedited part. FeedBack then uses whichever
  keys renderer you have chosen in its settings.

## Importing piano parts

MIDI, MusicXML and Guitar Pro tracks import as piano-roll parts. A Guitar Pro guitar
track whose notes go past fret 24 also imports as a pitched part, with a warning, instead
of being cut. See [Importing](Importing) for timing options when the score's tempo does
not match the audio.

## The stave

**View > Stave** shows the part on a grand staff, synced to the roll. Add mode, the
arrow keys and the length buttons make simple edits there. The key signature is guessed
from the notes and falls back to C when there are fewer than 16. It is a viewing and
quick-edit aid, not a full notation editor.

Rests fill the gaps between notes; the **𝄽 Rests** button hides them. Flute, strings,
winds and other single-line parts get their own clef instead of the grand staff; see
[Flute, strings, winds and other pitched parts](Other-Pitched-Instruments).

![The stave panel for a piano part](images/stave-piano.png)

## Where it can go

| Target | Piano |
|---|---|
| Editable JSON, FeedPak | Yes, every field |
| FeedBack loose folder | Yes, also as a Rocksmith+-style keyboard chart (`NN_keyboard.xml`) that FeedBack's loose reader plays |
| Rocksmith+ song folder | Yes, as a new keyboard chart (`Official_Keyboard1_<id>_v1.xml`) with the grand piano tone |
| Rocksmith 2014 | No (the game has no piano) |

In FeedBack, Playtest uses the Piano 2D provider or Keys Highway 3D. Those highways play
your backing audio; they do not synthesise the chart's notes from velocity.
