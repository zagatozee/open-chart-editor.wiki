# Keyboard profiles

Edit > **Keyboard and mouse…** (also under Help) picks one of four keyboard profiles. Each follows the
shortcuts of an editor you may already know, for every command OCE shares with it:

- **Open Chart Editor:** The editor's own layout, close to R+ Workshop.
- **R+ Workshop:** Rocksmith+ Workshop's published shortcuts.
- **EOF (Editor on Fire):** EOF's keys for the commands this editor shares with it.
- **Charter:** Charter's default shortcuts (Alt+technique key sets each selected note on its own).

In the same dialog you can give any command a different key (**Set…**, then press the key),
remove a key (Backspace), or put a command back (**Reset**). A key you give to one command is
taken from any other. Your changes are kept per profile and remembered.

**Technique keys set each selected note on its own** is an option there too: with it, toggling a
technique on a mixed selection flips each note, instead of making them all the same.

Keys every profile shares: fret numbers (0-9, and the number pad for 10-19), arrows to move the
cursor and change string, Shift+arrows to select, Delete, Escape. A profile that uses one of
those keys for something else (for example Charter's arrows) takes it over.

⚠ marks keys a browser tab may keep for itself (for example Ctrl+T); they work in the FeedBack
desktop app. A blank cell means that editor has no key for the command.

## Mouse

The same dialog picks how the mouse works on the timeline:

- **Open Chart Editor / R+ Workshop** (default): click selects or, with the pencil tool, adds a
  note; right-click opens a menu; the wheel scrolls; Ctrl+wheel zooms.
- **EOF:** right-click adds a note (at the snapped time, on the string you click) or removes the
  note under the pointer; the wheel makes the selected notes' sustain longer or shorter by a
  grid step; Ctrl+wheel moves them up or down a fret; middle-click selects a note and opens its
  fret field; left-click only selects. With nothing selected the wheel and Ctrl+wheel scroll and
  zoom as usual, and Shift+right-click still opens the menu.

Charter's mouse behaviour is not confirmed yet, so there is no Charter mouse model.

This table is generated from the editor's own key lists.

## File

| Command | Open Chart Editor | R+ Workshop | EOF (Editor on Fire) | Charter |
|---|---|---|---|---|
| Save | `Ctrl+S` | `Ctrl+S` | `Ctrl+S`, `F2` | `Ctrl+S` |
| Save as… | `Ctrl+Shift+S` | `Ctrl+Shift+S` |  | `Ctrl+Shift+S` |
| Open… | `Ctrl+O` | `Ctrl+O` |  | `Ctrl+O` |
| New project |  |  |  | `Ctrl+N` ⚠ |
| Import arrangements… | `Ctrl+I` | `Ctrl+I` | `F6`, `F7`, `F12` ⚠ |  |
| Import a beat map… | `Ctrl+Shift+T` ⚠ | `Ctrl+Shift+T` ⚠ |  |  |
| Arrangement info | `Ctrl+Shift+I` |  | `F9` |  |

## Edit

| Command | Open Chart Editor | R+ Workshop | EOF (Editor on Fire) | Charter |
|---|---|---|---|---|
| Undo | `Ctrl+Z` | `Ctrl+Z` | `Ctrl+Z` | `Ctrl+Z` |
| Redo | `Ctrl+Y`, `Ctrl+Shift+Z` | `Ctrl+Shift+Z` |  | `Ctrl+R` |
| Copy | `Ctrl+C` | `Ctrl+C` | `Ctrl+C` | `Ctrl+C` |
| Cut | `Ctrl+X` | `Ctrl+X` |  | `Ctrl+X` |
| Paste | `Ctrl+V` | `Ctrl+V` | `Ctrl+V` | `Ctrl+V` |
| Select all notes | `Ctrl+A` | `Ctrl+A` | `Ctrl+A` | `Ctrl+A` |
| Select matching notes | `Ctrl+L` |  | `Ctrl+L`, `Shift+L` | `F` |
| Select the phrase | `Shift+Enter` |  |  |  |
| Select the next note |  |  |  | `Page Down` |
| Select the previous note |  |  |  | `Page Up` |

## View

| Command | Open Chart Editor | R+ Workshop | EOF (Editor on Fire) | Charter |
|---|---|---|---|---|
| Tab view |  | `F1` |  |  |
| Tempo view |  | `F2` |  |  |
| Show arrangements together… |  |  | `Shift+Enter` |  |
| Next arrangement |  |  | `Ctrl+Enter` | `Tab` |
| Previous arrangement |  |  |  | `Shift+Tab` |
| Mixer panel | `Ctrl+M` | `Ctrl+M` |  |  |
| Scratch track | `Ctrl+K` | `Ctrl+K` |  |  |
| Errors panel | `Ctrl+B` | `Ctrl+B` |  |  |
| Show / hide lower panel | `Ctrl+J` |  |  |  |
| Properties inspector | `Ctrl+1` | `Ctrl+1` | `F`, `N`, `Ctrl+F` |  |
| Chords inspector | `Ctrl+2` | `Ctrl+2` |  |  |
| Settings inspector | `Ctrl+3` | `Ctrl+3` |  |  |
| Zoom in |  |  |  | `Ctrl+]`, `Ctrl+Shift+]` |
| Zoom out |  |  |  | `Ctrl+[`, `Ctrl+Shift+[` |
| Keyboard and workflow help |  |  | `F1` |  |

## Playback

| Command | Open Chart Editor | R+ Workshop | EOF (Editor on Fire) | Charter |
|---|---|---|---|---|
| Play / pause | `Space` | `Space` | `Space` | `Space` |
| Play from the beginning |  | `Ctrl+Shift+Space` |  |  |
| Loop | `L` | `L` |  | `F6` |
| Metronome |  | `Shift+M` |  | `F4` |
| MIDI guide |  |  | `Shift+T` | `F2` |
| Slower | `J` | `J` | `;` | `-`, `Shift+-`, `Ctrl+-`, `Num -` |
| Faster | `K` | `K` | `'` | `Shift+=`, `Ctrl+Shift+=`, `Num +` |
| Volume down |  | `Shift+J` |  |  |
| Volume up |  | `Shift+K` |  |  |
| Playtest from the cursor |  | `Ctrl+Space` |  |  |
| Playtest from the beginning |  | `Ctrl+Alt+Space` |  |  |

## Move

| Command | Open Chart Editor | R+ Workshop | EOF (Editor on Fire) | Charter |
|---|---|---|---|---|
| Next grid line |  |  | `Ctrl+Shift+Page Down` | `Ctrl+→`, `Ctrl+Alt+→` |
| Previous grid line |  |  | `Ctrl+Shift+Page Up` | `Ctrl+←`, `Ctrl+Alt+←` |
| Next beat |  |  | `Page Down` | `Alt+Shift+→` |
| Previous beat |  |  | `Page Up` | `Alt+Shift+←` |
| Next bar |  |  |  | `Shift+→` |
| Previous bar |  |  |  | `Shift+←` |
| Next note |  |  | `Shift+Page Down` | `Alt+→` |
| Previous note |  |  | `Shift+Page Up` | `Alt+←` |
| Next anchor |  |  | `Alt+Page Down` |  |
| Previous anchor |  |  | `Alt+Page Up` |  |
| First note |  |  |  | `Ctrl+Home` |
| Last note |  |  |  | `Ctrl+End` |
| String 1 (highest) |  |  |  | `Ctrl+1` |
| String 2 |  |  |  | `Ctrl+2` |
| String 3 |  |  |  | `Ctrl+3` |
| String 4 |  |  |  | `Ctrl+4` |
| String 5 |  |  |  | `Ctrl+5` |
| String 6 |  |  |  | `Ctrl+6` |
| String 7 |  |  |  | `Ctrl+7` |
| String 8 |  |  |  | `Ctrl+8` |

## Grid

| Command | Open Chart Editor | R+ Workshop | EOF (Editor on Fire) | Charter |
|---|---|---|---|---|
| Finer grid | `Shift+=`, `=`, `Num +` | `Shift+=`, `=`, `Num +` | `.` | `.` |
| Coarser grid | `-`, `Num -` | `-`, `Num -` | `,` | `,` |
| Snap options… |  |  | `Ctrl+Shift+G` | `G` |
| Resnap selected notes |  |  | `Shift+R` | `Ctrl+G`, `Ctrl+Shift+G` |

## Structure

| Command | Open Chart Editor | R+ Workshop | EOF (Editor on Fire) | Charter |
|---|---|---|---|---|
| Insert anchor | `A` | `A` | `Shift+F` | `Insert+F` |
| Insert phrase | `Ctrl+P` | `Ctrl+P` | `Shift+P` | `Insert+E` |
| Remove phrase | `Ctrl+Shift+P` | `Ctrl+Shift+P` |  |  |
| Insert section | `Alt+S` | `Ctrl+Alt+S` | `Shift+S` |  |
| Insert tone change |  | `Ctrl+Alt+T` | `Ctrl+Shift+T` ⚠ | `Insert+T` |
| Time signature… |  | `Ctrl+T` ⚠ | `Shift+I` |  |
| Add beat |  |  |  | `Insert` |

## Chords

| Command | Open Chart Editor | R+ Workshop | EOF (Editor on Fire) | Charter |
|---|---|---|---|---|
| Create chord | `F` | `F` |  |  |
| Add / remove strum | `N` | `N` |  |  |
| Insert chord zone (hand shape) |  |  | `Ctrl+Shift+H` | `Insert+H`, `Ctrl+H` |
| Cycle zone presentation | `Shift+F` | `Shift+F` |  |  |
| Hide chord name | `Ctrl+Shift+H` | `Ctrl+Shift+H` |  |  |
| Split chords into notes |  |  |  | `S` |
| Finger: thumb | `Shift+0` | `Shift+0` |  | `Alt+5` |
| Finger 1 | `Shift+1` | `Shift+1` |  | `Alt+1` |
| Finger 2 | `Shift+2` | `Shift+2` |  | `Alt+2` |
| Finger 3 | `Shift+3` | `Shift+3` |  | `Alt+3` |
| Finger 4 | `Shift+4` | `Shift+4` |  | `Alt+4` |

## Techniques

| Command | Open Chart Editor | R+ Workshop | EOF (Editor on Fire) | Charter |
|---|---|---|---|---|
| Palm mute | `P` |  | `Ctrl+M` |  |
| Fret-hand mute | `M` |  | `Ctrl+X`, `Shift+X` |  |
| Mute: palm, fret-hand, none |  | `M` |  | `M` |
| Hammer-on, pull-off, none | `H` | `H` |  | `H` |
| Hammer-on |  |  | `H` |  |
| Pull-off |  |  | `P` |  |
| Harmonic, pinch harmonic, none | `R` | `R` |  | `O` |
| Natural harmonic |  |  | `Ctrl+H` |  |
| Pinch harmonic |  |  | `Shift+H` |  |
| Slap, pop, none | `Q` | `Q` |  | `P` |
| Pop |  |  | `Ctrl+Shift+P` |  |
| Tap | `U` | `U` | `Ctrl+T` ⚠ |  |
| Accent | `C` | `C` | `Ctrl+Shift+A` | `A`, `Alt+A` each note |
| Vibrato | `O` | `O` | `Shift+V` | `V`, `Alt+V` each note |
| Tremolo | `T` | `T` | `Ctrl+Shift+O` | `T`, `Alt+T` each note |
| Ignore | `I` | `I` | `Ctrl+Shift+I` | `I`, `Alt+I` each note |
| Link to next note |  |  | `Shift+N` | `L`, `Alt+L` each note |
| Slide, unpitched slide, none | `Shift+S` |  |  |  |
| Slide to the next note |  | `Shift+S` |  |  |
| Unpitched slide |  | `Shift+U` | `Ctrl+U` |  |
| Slide target up a fret |  |  | `Ctrl+↑` |  |
| Slide target down a fret |  |  | `Ctrl+↓` |  |
| Raise the bend | `B` | `B` | `Ctrl+B` |  |
| Lower the bend | `V` | `V` |  |  |
| Sustain on / off | `S` | `S` |  |  |
| Shorter sustain | `[` | `[` | `[` | `[`, `Shift+[` |
| Longer sustain | `]` | `]` | `]` | `]`, `Shift+]` |
| Sustain gutter | `G` | `G` |  |  |

## Shift

| Command | Open Chart Editor | R+ Workshop | EOF (Editor on Fire) | Charter |
|---|---|---|---|---|
| Move notes earlier | `,` | `,` |  |  |
| Move notes later | `.` | `.` |  |  |
| Up a fret (semitone) |  | `Ctrl+.` | `Ctrl+=` | `Alt+↑` |
| Down a fret (semitone) |  | `Ctrl+,` | `Ctrl+-` | `Alt+↓` |
| Up an octave |  |  |  | `Alt+Shift+↑` |
| Down an octave |  |  |  | `Alt+Shift+↓` |
| Up a string, same fret |  | `Shift+.` |  | `Ctrl+↑` |
| Down a string, same fret |  | `Shift+,` |  | `Ctrl+↓` |
| Up a string, same pitch |  | `Ctrl+Shift+.` | `Shift+↑` | `↑` |
| Down a string, same pitch |  | `Ctrl+Shift+,` | `Shift+↓` | `↓` |

## Frets

| Command | Open Chart Editor | R+ Workshop | EOF (Editor on Fire) | Charter |
|---|---|---|---|---|
| Enter fret 0 |  |  | `Ctrl+`` |  |
| Enter fret 1 |  |  | `Ctrl+1` |  |
| Enter fret 2 |  |  | `Ctrl+2` |  |
| Enter fret 3 |  |  | `Ctrl+3` |  |
| Enter fret 4 |  |  | `Ctrl+4` |  |
| Enter fret 5 |  |  | `Ctrl+5` |  |
| Enter fret 6 |  |  | `Ctrl+6` |  |
| Enter fret 7 |  |  | `Ctrl+7` |  |
| Enter fret 8 |  |  | `Ctrl+8` |  |
| Enter fret 9 |  |  | `Ctrl+9` |  |
| Enter fret 10 |  |  | `Ctrl+0` |  |
| Enter fret 11 |  |  | `Ctrl+F1` |  |
| Enter fret 12 |  |  | `Ctrl+F2` |  |
| Enter fret 13 |  |  | `Ctrl+F3` |  |
| Enter fret 14 |  |  | `Ctrl+F4` |  |
| Enter fret 15 |  |  | `Ctrl+F5` |  |
| Enter fret 16 |  |  | `Ctrl+F6` |  |
| Enter fret 17 |  |  | `Ctrl+F7` |  |
| Enter fret 18 |  |  | `Ctrl+F8` |  |
| Enter fret 19 |  |  | `Ctrl+F9` |  |
| Enter fret 20 |  |  | `Ctrl+F10` |  |
| Enter fret 21 |  |  | `Ctrl+F11` |  |
| Enter fret 22 |  |  | `Ctrl+F12` |  |
