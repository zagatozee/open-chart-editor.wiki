# Chart Combiner

Splices chosen sections from several different songs into one new project - a full
album stitched into one continuous chart, or a compilation pulled from specific
sections across many songs (every chart marked "Solo", say). This is a different tool
from [Several arrangements together](Several-Arrangements-Together): that stacks
arrangements of the song you already have open so you can compare and edit them; the
Chart Combiner builds a brand-new project out of pieces of other songs entirely, and
never touches whatever you currently have open.

## Opening it

**File > Chart Combiner…**. It opens as a panel at the bottom of the window, alongside
Mixer, Stave, History, Scratch and Errors, and switches the [folder browser](Folder-Browser)
panel into inclusion mode for as long as it stays open.

## Adding sources

With the Chart Combiner panel open, every song row in the folder browser gets a
checkbox. Tick one to load it as a source (unticking removes it); this never touches
your currently open project - sources are held separately until you build.

Each ticked source shows in the Chart Combiner panel as its own block:

- An **All song** checkbox for the whole thing as one clip.
- One row per distinct section name the song has (grouped together, so four "riff"
  markers show as one "riff (4)" row with a tick-all box, plus a small timestamped
  checkbox per occurrence if you only want one or two of them). A song with no section
  markers only offers **All song**.

**All song** and ticking individual sections are mutually exclusive per source - ticking
one clears the other. Every tick - whole-song or a single section - adds one entry to
the **Clip order** list on the right; several clips can come from the same source (two
different sections) or from different sources, in any mix.

## Ordering

Drag entries in the Clip order list into the sequence you want. A clip's position there
is its final position in the combined output, independent of which source it came from
or where it sat in its own song.

## Settings

- **Include parts** - which instrument categories to carry over (Lead, Rhythm, Bass,
  Vocals, Piano, Drums, Other). Untick everything but Lead, for example, to build a
  lead-only solos chart from full multi-instrument sources, instead of combining every
  instrument.
- **Padding between clips** / **Fade out / in at each join** - the gap left between
  clips and the crossfade shaping it. The note track always starts exactly
  `padding` seconds after the previous clip ends; only the audio fades, so the chart
  never drifts out of time with the backing track.
- **Trim leading silence to _n_ seconds** - many real-world chart sources carry several
  seconds of dead air before the song audio actually starts. When ticked, each clip's
  detected leading silence is trimmed down to the target (0 for no gap at all; a few
  seconds for a natural pause). A clip with less silence than the target is left alone -
  this only ever removes excess, never adds padding.
- **Fade in (start) / out (end) of whole track** - a single fade shaping just the very
  start and end of the whole combined output, separate from the per-join crossfades
  above.

## Building

**Build combined project** decodes each source's audio, splices every clip's chart
content and audio in your chosen order, and opens the result as a new standalone
project - always a new project, never appended onto whatever you had open. A section
marker is added at the start of every clip, labelled with its source song (and section
name, if it was a partial pick), so the combined chart shows exactly where each piece
begins.

All of a clip's tone definitions carry over, even when several different sources bring
their own distinct tones - they stay separate and selectable afterward rather than
being collapsed into one.

## Tuning handling

Combining several songs' arrangements only works cleanly when their tunings agree:

- **Matching tuning** merges straight in.
- **Off by a constant number of semitones** (same string count, a uniform shift) is
  retuned automatically to match.
- **Genuinely incompatible** tuning (different string count, or a non-uniform shift)
  gets its own separate destination track instead of being forced in wrong, with a
  warning explaining why.

Check the **Errors** panel after building for any of these warnings, plus anything else
flagged about the result.

## Things to know

- The combined backing track is built as uncompressed WAV; a long combine (a full album
  and beyond) produces a correspondingly large audio file.
- Each source's own tempo map isn't carried over to the combined project's beat grid -
  notes keep their correct absolute timing regardless, but the bar/measure display is a
  generic grid spanning the combined duration, not each source's real tempo map.
- Source arrangements are matched into one destination track per instrument category by
  their own `role`/name; a source that doesn't record an explicit role (seen on some
  non-R+ chart conversions) is matched by checking its name for "rhythm" instead of
  guessing wrong.
