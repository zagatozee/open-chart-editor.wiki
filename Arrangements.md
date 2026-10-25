# Managing arrangements

The **Arrangement** menu works on the arrangement selected in the arrangement list. Every
action can be undone.

| Action | What it does |
|---|---|
| **Clone current arrangement** | Makes an editable copy, named "… copy", and selects it. The copy starts unlocked and visible, with its own note IDs and priority set to *alternative* |
| **Lock / unlock** | A locked arrangement's chart cannot change |
| **Hide / unhide** | Keeps the arrangement in the project but leaves it out of every build |
| **Delete…** | Removes the arrangement (and its scratch track) after asking. Locked arrangements must be unlocked first |
| **Combine arrangements…** | Merges several parts into one playable chart with tone changes |
| **Clear overlap highlights** | Removes the overlap marks a Combine left on the chart |
| **Manage arrangements…** | Rename, duplicate, reorder and remove, as before |

## Lock

A locked arrangement shows "· locked" in the list. While it is locked:

- note entry, technique keys, dragging, the inspector, chord and difficulty tools, the tone
  editor and MIDI recording all refuse changes, with a message saying it is locked;
- it cannot be deleted;
- renaming, reordering and hiding still work;
- a tempo edit with **notes follow the beat map** is refused, because it would move the
  locked chart's notes. Unlock first, or turn "notes follow" off.

The lock is saved in editable JSON and in FeedPak.

## Hide

A hidden arrangement is greyed out and shows "· hidden" in the list. You can still select
it, view it and edit it. A hidden arrangement:

- is not written to FeedPak, loose folder, DLC Builder project, Rocksmith+ folder or single
  XML output, and cannot be playtested;
- is kept in the editable master. A FeedPak keeps it in an editor file and it comes back
  hidden when the pack is reopened in OCE;
- is skipped by the Error Finder until you unhide it.

At least one arrangement must stay visible.

## Combine

Guitar Pro often splits one guitarist's part across several tracks: an acoustic intro, a
rhythm tone, a lead solo, a delay section. **Combine** turns them back into a single
playable chart, with a tone per part and a tone change wherever the playing part switches.

1. **Arrangement > Combine arrangements…** lists the arrangements of the same instrument.
2. Tick the parts to combine, and give each a **priority** (1 wins overlaps by default) and
   a **tone name**. Any language or script works in names.
3. Name the combined arrangement and choose whether to **hide the source arrangements
   afterwards** (on by default).
4. **Check overlaps** lists every place where two parts play at the same time:

   | What overlaps | Meaning |
   |---|---|
   | Same notes in both | The parts duplicate each other; one copy is kept |
   | Different notes | The parts play different music at once |
   | Same string, sustains overlap | A sustain from one part runs into a note of another on the same string |
   | Different notes on the same string | Both parts play the same string at the same moment with different frets |

   For each overlap choose **Keep** one part, or **Keep both**. Keep both is not offered
   for different notes on the same string, and when both are kept, sustains are shortened
   so they stop before the next note on that string. **Set all to** applies one choice to
   every overlap.
5. **Combine** builds the new arrangement and selects it.

![The Combine dialog with four parts, their tone names and two overlaps](images/combine-dialog.png)

What the combined chart contains:

- The notes and chords that were kept, with new IDs. Identical chord shapes are merged.
- **Tones**: one per part, copied from that part's base tone (a default tone is created
  for parts that have none). A tone change goes half a second before a part starts
  playing, or halfway through the gap when the parts are close together. Inside a
  "keep both" overlap the tone does not switch back and forth.
- **Hand positions (anchors)**: each stretch uses the anchors of the part playing it.
  Run **Chords > Repair anchor coverage** afterwards if needed.
- Chord zones that go with the kept chords, and all parts' phrase markers (one per time).

Every overlap stays **highlighted** on the timeline (amber for different notes, grey for
identical ones) and is listed in the **Error Finder** with what was kept, so you can go
through them. **Arrangement > Clear overlap highlights** removes them when you are done.

![The combined chart: a tone change in the Tones lane, a grey band over an identical overlap, and both overlaps in the Error Finder](images/combined.png)

Requirements and limits:

- All parts need the same instrument type, string count, tuning and capo.
- Each part must have a single difficulty level. Combine first, then generate levels.
- The source arrangements are never changed. One Undo removes the combined chart and
  unhides them.
- Highlight bands are drawn on the tab-style timeline. In the bottom-keyboard view of piano
  and drums, use the Error Finder list.
