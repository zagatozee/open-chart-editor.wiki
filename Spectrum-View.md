# Spectrum view

The **Spectrum** tab (beside Tab, Tempo, Tones and Lyrics) lines up standard notation and
tab for the current arrangement, the song's waveform, and a pitch spectrogram of the
backing audio, so you can sanity-check a chart's note choices against what is actually
playing. It can also show several arrangements' notes together over the same audio, so you
can see at a glance whether another instrument already covers a pitch.

![The spectrum view: staff and tab above an aligned waveform and pitch spectrogram, with coloured note overlays from four arrangements](images/spectrum-view.png)

## Opening it

Click **Spectrum** (or press its toolbar button). If backing audio is already imported,
analysis starts automatically in the background — the status bar and the in-panel status
text both say so while it runs, and it can take a little while for longer songs. The
toolbar's lower panel (Mixer, Stave, History, and so on) also hides itself the first time
you open Spectrum, since it is rarely needed alongside this view; show it again with
**Show panel** at any time. **Analyze audio** re-runs analysis by hand, for example after
changing one of the detection settings below.

## The three aligned panels

From top to bottom, all scrolling together on the same time axis:

- **Staff / tab** — standard notation and tab for one chosen arrangement. The **Staff /
  tab** dropdown picks which arrangement is shown here; it is independent of the
  **Show chart notes** overlays below. **Staff** and **Tab** checkboxes next to it hide
  either one, so you can focus on whichever notation you read — hiding one gives the other
  more room, and hiding both collapses the panel to a thin strip. Guitar and bass are shown
  with a clef and an "8" underneath it, meaning the staff is written an octave above the
  notes' real sounding pitch — standard notation convention, matched to the pitch
  spectrogram below using the true sounding pitch.
- **Audio waveform** — the backing track, for a visual sense of loudness and transients.
- **Pitch spectrogram** — one horizontal lane per MIDI semitone (labelled by octave on the
  left), shaded by how strongly that pitch is present in the audio at that moment. This is
  the actual analysis result; see below for what it can and cannot tell you.

**Time zoom** and **Semitone height** control the horizontal and vertical scale. Zoom is
not capped by song length — the view is virtualised, so it stays responsive even zoomed
a long way into a long song.

## Chart note overlays

**Show chart notes** lists every pitched arrangement (drum charts have no pitches to
show) with a checkbox and a colour swatch. Checking one draws its notes as coloured blocks
on the pitch spectrogram, positioned and sized by the note's actual pitch and held
duration, so you can compare where a chart says a note is against where the audio's energy
actually is. Several arrangements can be shown at once to check for overlap between parts.

**Right-click a swatch** to change that arrangement's colour from a 32-colour picker, or
pick Default to return to the automatic colour. Defaults follow the arrangement's role:
bass is blue, lead is orange, rhythm is green, and piano is pink; anything else cycles
through a wider palette.

![Picking a colour for a chart's note overlay from the 32-colour grid](images/spectrum-color-picker.png)

**Right-click the waveform or the pitch spectrogram itself** for a second picker that sets
the base colour shared by the audio waveform's fill and the heat map's shading — the same
32-colour grid, defaulting to a neutral grey rather than a role colour, since it is not
tied to any one arrangement.

![Picking the shared colour for the waveform and the pitch-energy heat map, defaulting to grey](images/spectrum-base-color-picker.png)

Colour choices are remembered between sessions.

## Reading the pitch spectrogram

The spectrogram is a real analysis of the audio, split into a wide low-frequency pass
(better at telling adjacent low semitones apart, coarser in time) and a narrower
high-frequency pass (finer in time), merged into one view. It is not a substitute for
listening, and it has real limitations worth understanding rather than mistaking for bugs:

- **A note's displayed strength reflects where in the audio its energy actually is** —
  which is not always at its exact written pitch. An overdriven or distorted bass note, for
  example, can carry more audible energy in its 2nd harmonic (one octave up) than in its
  own fundamental. Two detection settings next to **Analyze audio** address this:
  - **Bass harmonics** (on by default) lets a low note whose own fundamental is too weak to
    detect reliably still show up, using its own 2nd/3rd harmonic as supporting evidence.
    This can occasionally show a false note a 5th or an octave away from a real one, since
    checking a note's harmonics is mathematically the same as checking whether the note
    *above* it is playing — turn it off if that trade-off is not worth it for a particular
    song.
  - **Hide octave echoes** (off by default) is the more aggressive opposite case: a row an
    octave or a 12th above a real, strongly-sounding note is hidden outright, even when
    the energy there is completely genuine (a real acoustic harmonic, or another instrument
    doubling the note). This is useful when you are focused on one instrument's part and
    want the redundant copy gone, at the cost of the view no longer showing literally
    everywhere there is real signal.
- Energy from other instruments sharing a pitch or frequency range will show up too — the
  spectrogram analyses the whole mix, not an isolated stem for the arrangement you are
  viewing.

![Collapsing the Tab panel to leave more room for the staff, with the lower panel's own status text visible](images/spectrum-staff-only.png)

## What it is for

This view is a sanity-checking and reference aid, not an editor — notes cannot be entered
or moved here. Use it to decide pitches for an unusual passage, to check whether a note you
authored lines up with where the audio's energy really is, and to compare multiple
arrangements' coverage of the same audio before deciding which instrument should own a
passage.
