# Live view

**Live view** shows the part you are editing as a Rocksmith-style highway, so you can see
how the chart will read while you write it. Open it from the **Live view** tab in the status
bar (next to Mixer, Stave, History, Scratch and Errors), or **View > Live view (highway)**.

![The live view of a chord part: chord boxes with names, open strings as slim bars](images/live-view-chords.png)

It follows the cursor, and plays along when you press Play. Drag the playhead (or anywhere on
the waveform strip at the top of the Tab view) to move smoothly through the song and watch
the highway with it.

## What it shows

- **Strings** in their colours, for 4- to 8-string guitar and bass.
- **Notes** coming toward you along their fret lanes, with the fret number and technique
  tags (H, P, PM, harmonics and so on). Muted notes show an X.
- **Chord notes** show their fingering instead (1-4, T for the thumb), as in the game.
- **Sustains** as trails behind the note; **slides** bend the trail toward the target fret
  and **bends** lift it.
- **Chords** as boxes with their names. Repeated strums inside a hand shape show as an
  outline, as in the game. A chord whose name is hidden shows no name.
- **Open strings** as a thin glowing line in the string's colour, across the fret-hand
  position. A chord's box covers the fret-hand position too, so its open strings line up with
  the lit lanes.
- **Hand shapes** as frames on the board (arpeggios dashed).
- **The fret-hand position (anchor)**: its lanes are lit on the board and its fret numbers
  are highlighted. The view follows it as it moves.
- The current **section and phrase**, top left.

![A seven-string part](images/live-view-7-string.png)

## Options

The buttons above the highway change how it is drawn. OCE remembers them.

- **Low string on top / Low string at the bottom**: which string runs along the top.
- **Left-handed**: mirrors the neck.
- **Slower / Faster**: how far ahead the highway shows (slower puts notes closer together).

![Left-handed: the neck mirrored](images/live-view-left-handed.png)

![A bass with the low string at the bottom](images/live-view-bass.png)

## FeedBack's highways (optional)

When OCE runs inside FeedBack, the live view can also draw with FeedBack's own highway
plugins, such as the **3D highway**. Pick one in the list at the left of the live view's
buttons; **OCE highway** is the editor's own and stays the default.

![FeedBack's 3D highway drawing the part inside OCE](images/live-view-feedback-3d.png)

- The list shows the FeedBack highways installed and enabled in your FeedBack that suit the
  part (a guitar or bass highway for guitar and bass).
- It follows OCE's cursor and playback, and your edits (shortly after each change).
- **Left-handed** and **Low string on top** are passed on; everything else (camera,
  colours, backdrop) follows that plugin's own settings in FeedBack.
- Without FeedBack (for example OCE on its own), the list does not appear and the OCE
  highway is used. If a FeedBack highway cannot draw the part, the view switches back to
  the OCE highway and says so.
- The camera of a 3D highway frames the neck for a full screen, so it looks small in a short
  panel: make the lower panel taller, or use FeedBack's own settings for that highway.

Previews of other parts (drums, keys, other pitched parts) through FeedBack's highways are not
checked yet.

The OCE highway is for guitar and bass parts. Both are previews: use **Playtest** to see the
chart in FeedBack itself.

The highway's layout follows the 3D preview in Charter by Lordszynencja (BSD 3-Clause).
