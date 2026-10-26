# Keyboard shortcuts

These are the keys of the **Open Chart Editor** profile. If you are used to R+ Workshop, EOF or
Charter, switch to that editor's keys under Edit > Keyboard and mouse…, where you can also change
any single key and pick the EOF mouse (right-click adds notes, the wheel sets sustain). See [Keyboard profiles](Keyboard-Profiles) for every profile side by side.

On a Mac, use Cmd where this page says Ctrl. **Help > Keyboard and workflow** in the editor
has a short version of this list.

Chart shortcuts work when the **Tab** or **Tempo** view is showing and the timeline has
focus (click it). Typing in a text box never triggers them. Save, Undo/Redo and playback
also work in the Tones and Vocals views.

## Files and panels

| Keys | Action |
|---|---|
| Ctrl+S | Save to the current target (the format you last chose in Save As) |
| Ctrl+Shift+S | Save As |
| Ctrl+O | Open |
| Ctrl+I | Import arrangements into the current song |
| Ctrl+Shift+T | Import a beat map |
| Ctrl+Shift+I | Arrangement info (Settings inspector) |
| Ctrl+1 / Ctrl+2 / Ctrl+3 | Show or hide the Properties / Chords / Settings inspector |
| Ctrl+Tab | Move focus between the timeline and the inspector |
| Ctrl+M | Mixer panel |
| Ctrl+B | Errors panel (Error Finder) |
| Ctrl+K | Scratch track |
| Ctrl+J | Show or hide the lower panel (Mixer / Stave / History / Scratch / Errors) |
| F10 | Menu bar; then arrows, Home/End, letters, Enter and Escape |

## Playback

| Keys | Action |
|---|---|
| Space | Play / pause (in the Lyrics tab's Tap timing mode, Space taps instead) |
| L | Loop on / off (drag the measure ruler to set the loop) |
| J / K | Slower / faster preview, 5% steps, 25-200% |
| Home / End | Song start / end |

## Moving and selecting

| Keys | Action |
|---|---|
| Left / Right | Cursor back / forward one snap step |
| Ctrl+Left / Right | Previous / next bar |
| Alt+Left / Right | Previous / next phrase |
| Shift + any of the above | Extend the selection; reversing direction shrinks it |
| Up / Down | Previous / next string (tab) or lane (piano, drums) |
| Shift+Up / Down | Select the notes at the cursor across neighbouring strings or lanes |
| + / - | Finer / coarser snap (1/4, 1/8, 1/16, 1/32, triplets, off) |
| Ctrl+A | Select all notes |
| Ctrl+L | Select matching notes (same string and fret, same piano pitch or same drum piece) |
| Shift+Enter | Select the current phrase |

## Editing

| Keys | Action |
|---|---|
| Ctrl+Z | Undo |
| Ctrl+Y or Ctrl+Shift+Z | Redo |
| Ctrl+C / Ctrl+X / Ctrl+V | Copy / cut / paste (paste merges at the cursor) |
| Delete / Backspace | Delete the selection (or the selected marker) |
| , / . | Move the selection earlier / later |
| [ / ] | Shorten / lengthen sustains by one snap step |
| S | Sustain on / off |
| G | Sustain gutter on / off (Edit > Sustain editing sets it up) |

## Entering frets (guitar and bass)

| Keys | Action |
|---|---|
| 0-9 | Fret 0-9 at the cursor, on the cursor string |
| Numpad 0-9 | Fret 10-19 |
| Ctrl+Numpad 0-9 | Fret 20-24 |
| Shift+0-4 | Left-hand finger for the selection (0 = thumb, 1-4 = index to pinky) |

Frets follow the fret display you chose (capo-relative or physical). In physical mode,
frets below the capo are not available.

## Structure

| Keys | Action |
|---|---|
| A | Anchor (hand position) |
| F | Chord from the selected notes |
| Shift+F | Cycle the chord zone's presentation (chord, fingerprint, arpeggio) |
| Ctrl+Shift+H | Show / hide the chord zone's name |
| N | Add / remove a strum inside a chord zone |
| Ctrl+P | Phrase at the cursor |
| Ctrl+Shift+P | Remove the phrase |
| Alt+S | Section at the cursor |

## Techniques (selected notes)

| Key | Technique |
|---|---|
| P | Palm mute (turns off fret-hand mute) |
| M | Fret-hand mute (turns off palm mute) |
| H | Hammer-on, then pull-off (press again to cycle) |
| R | Harmonic, then pinch harmonic |
| U | Tap |
| C | Accent |
| O | Vibrato |
| T | Tremolo |
| I | Ignore |
| Q | Slap / pluck (press again to cycle; which comes first depends on the string) |
| Shift+S | Slide to the next note on the string, then unpitched slide, then no slide (press again to cycle). A note with no length gets one |
| B / V | Raise / lower the bend at the cursor by a half step |

## Mouse

| Action | Result |
|---|---|
| Click | Place the cursor |
| Double-click | Enter a note (vocals: add a syllable, or edit one) |
| Drag a note / its tail | Move it / change its length |
| Drag empty space | Box-select |
| Shift+click | Add to the selection |
| Right-click | Note and structure actions |
| Ctrl+wheel | Zoom around the pointer |
| Shift+wheel | Scroll in time |
| Alt+wheel | Taller / shorter lanes |
| Drag the measure ruler | Set a loop; drag either end to adjust it |
| Panel dividers | Drag, or focus and use the arrow keys |
| Drag the playhead, or the Tab view's waveform strip | Scrub smoothly through the song (the timeline scrolls on at the edges) |

## Stave panel (View > Stave)

| Keys | Action |
|---|---|
| Up / Down | Selected note up / down a semitone |
| Shift+Up / Down | Up / down an octave |
| Delete | Delete the selection |
| Escape | Leave add mode |

The **𝄽 Rests** button in the stave toolbar shows or hides rests.

## Lyrics tab

In **Playback check** mode, Space plays and pauses as usual. In **Tap timing** mode:

| Keys | Action |
|---|---|
| Space (first press) | Start a tap pass (playback starts after the lead-in) |
| Hold Space | Mark a syllable: press at its start, release at its end |
| Backspace | Undo the last tap and rewind 2 seconds |
| Enter / Escape | Stop the tap pass |

On the syllable timeline and table:

| Keys | Action |
|---|---|
| Double-click | Add a syllable, or edit one |
| Ctrl+A / C / X / V, Delete | Select all, copy, cut, paste, delete syllables |
| Alt+Left / Right | Nudge the selected syllables |
| Tab / Shift+Tab | Next / previous field in the lyric table |

See [Lyrics](Lyrics) for the full workflow.

## Tones view

Up / Down in a knob field steps the value by the gear's own increment.
