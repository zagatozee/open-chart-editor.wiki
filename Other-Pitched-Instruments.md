# Flute, strings, winds and other pitched parts

Any part that is not guitar, bass or drums is charted on the piano roll: flute, violin,
viola, cello, saxophone, trumpet, synth, voice and so on. Its **instrument label** tells
the stave how that instrument is written:

- melodic instruments get a single stave in their own clef;
- transposing instruments are shown at written pitch;
- piano, organ, harp, synth and other keyboard-style parts keep the grand staff.

![A flute part on the piano roll, with its stave below](images/stave-flute-full.png)

## Setting the instrument

- **Importing:** Guitar Pro, MusicXML and MIDI parts are labelled from the track name
  ("Flute in C", "Viola Ensemble", "Alto Sax"…). For Guitar Pro, the track's General MIDI
  instrument is used when the name doesn't say. A Guitar Pro synth pad becomes "synth",
  for example.
- **New part:** in **Arrangement > Add arrangement**, choose **Piano roll / pitched**
  and type or pick the instrument label.
- **Existing part:** change **Instrument label** under **Settings**.

The label names the part only; it does not change how FeedBack plays it.

## How each instrument is written

| Instrument | Stave | Written |
|---|---|---|
| Flute, oboe, violin, voice, vibraphone | Treble | As it sounds |
| Viola | Alto (C) clef | As it sounds |
| Cello, bassoon, trombone, tuba | Bass | As it sounds |
| Contrabass / double bass | Bass | An octave above sounding |
| Clarinet, trumpet, soprano sax | Treble | A major 2nd above sounding (B♭ instruments) |
| Alto sax | Treble | A major 6th above sounding (E♭) |
| Tenor sax, bass clarinet | Treble | A major 9th above sounding |
| Baritone sax | Treble | An octave and a major 6th above sounding |
| French horn, English horn | Treble | A perfect 5th above sounding (F) |
| Piccolo, recorder, xylophone | Treble | An octave below sounding |
| Glockenspiel | Treble | Two octaves below sounding |
| Piano, organ, synth, harp, celesta, marimba | Grand staff | As it sounds |

The stave header names the instrument and, for transposing instruments, how far the
written notes are from the sounding notes. Notes entered on the stave are placed at the
pitch they sound, so a written C on an alto sax stave enters the E♭ below it.

![A viola part on the alto clef](images/stave-viola.png)

## Rests

The stave fills the gaps between notes with rests:

- an empty bar gets a whole-bar rest;
- a shorter gap is filled with the largest rests that fit on the beat, completing the
  beat first;
- rests never cross a bar line.

The **𝄽 Rests** button in the stave toolbar shows or hides them. The stave is laid out
on the timeline, so hiding rests moves nothing: they still take their place in time and
simply aren't drawn. OCE remembers the setting.

![Flute stave with rests](images/stave-flute.png)

![The same bars with rests hidden](images/stave-flute-no-rests.png)

## Where it can go

These parts save to FeedPak like any piano-roll part. Rocksmith 2014 has no place for
them; Rocksmith+ only takes keyboard parts.
