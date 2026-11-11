# Folder browser

A left-side panel that lists song folders from locations you point it at, tagged by
which instruments each one already has a chart for - a quick-glance view across a large
library, instead of drilling the OS file picker one song at a time.

## Opening it

Click **Folders** in the menu bar (next to Edit), or **View > Show / hide folder
browser**. It toggles the same way the inspector and lower panel do, and remembers
whether it was open, its width, your search text and any filter you set.

## Configuring working folders

The panel starts empty. Click **Configure folders…** and enter one absolute folder path
per line - each is a root OCE will scan. A root can hold song folders directly, or an
arbitrary Artist/Album/Song structure; OCE walks down until it finds something it
recognises as a song, then stops descending there.

## What counts as a song

A directory (or, for a packaged archive, a single file) is recognised as a song if it
matches one of:

| Format | Shape |
|---|---|
| Rocksmith+ | A folder of `Official_*.xml` / `UGC_*.xml` charts, same as **File > Open song folder** |
| Editor on Fire | A folder containing `notes.eof` |
| Charter | A folder containing a `.rscp` project file |
| FeedPak | A loose folder with `manifest.yaml`/`manifest.json`, **or** a single packaged `.feedpak`/`.sloppak` file sitting on its own (not inside a folder) |
| Guitar Pro sync export | A folder with a GPA sync XML next to a Guitar Pro score - shown with a format badge only; per-instrument tags for this format aren't built yet |

Anything else is treated as a plain grouping level (an Artist or Album folder, say) and
OCE keeps descending into it.

## Tags

Each recognised song shows a coloured dot per instrument category it has a chart for -
**Lead**, **Rhythm**, **Bass**, **Vocals**, **Piano**, **Drums** - plus a grey **Other**
dot for anything that doesn't fit those six, and a **No audio** label if the folder has
no audio file. These are computed from the folder's own files (filenames, or small
metadata reads) without a full import, so browsing a large library stays fast.

HumStrum and AltRhythm charts (Rocksmith+'s simplified strum-along charts) get their own
dot, shown or hidden with the **Show HumStrum/AltRhythm** checkbox at the bottom of the
panel - they're often bonus content rather than the real chart, so hiding them by
default keeps the tag row meaningful.

## Search and filter

The search box matches against a song's own name or any of its ancestor folder names
(so typing an artist or album name finds every song under it). The **▾** button next to
it opens an advanced filter: build nested AND/OR groups of conditions - **Format is/is
not** a given format, **Has/Doesn't have** a given part - to narrow a large library down
to exactly what you want (for example: *is Editor on Fire AND does not have Bass*, or
*is Rocksmith+ AND has Piano*). The **Clear** button next to the search box resets both
the search text and the filter in one click once either is active.

Both the search text and the filter persist across sessions, the same as the panel's
open/closed state.

## Opening a song

Click a song to open it, the same confirm-before-replacing prompt as **File > Open**
applies if you have unsaved edits. While the [Chart Combiner](Chart-Combiner) panel is
open, clicking a song instead ticks an inclusion checkbox next to it, adding it as a
combine source rather than replacing your current project - see that page for the rest
of that workflow.
