# Installing and running

OCE runs in two ways: as a **FeedBack plugin** (recommended, needed for Playtest) or
**standalone** in your browser.

## Easiest: download a ready-made copy

No Python, no git, no command line. Go to the
[Releases page](https://github.com/zagatozee/open-chart-editor/releases) and pick one:

| Download | What it is |
|---|---|
| `open-chart-editor-windows-x64-...zip` | Standalone, Windows. Unzip, double-click `open-chart-editor` inside the folder. |
| `open-chart-editor-macos-arm64-...zip` | Standalone, Apple Silicon Mac. Unzip, double-click `open-chart-editor` inside the folder. |
| `open-chart-editor-linux-x64-...zip` | Standalone, Linux. Unzip, run `./open-chart-editor` from a terminal in that folder. |
| `open-chart-editor-feedback-plugin-...zip` | The FeedBack plugin, pre-built. Unzip, move the `open_chart_editor` folder into FeedBack's `plugins` folder, restart FeedBack. |

A standalone download opens the editor in your browser automatically after a few
seconds. Keep the whole unzipped folder together - the program needs the other files
next to it. Windows and macOS will warn that the program is unsigned the first time:

- **Windows:** click **More info**, then **Run anyway**.
- **macOS:** right-click (or Control-click) the program, choose **Open**, then confirm.

If nothing is listed on the Releases page, no one has published a build yet - that
happens by hand, from the "Standalone builds" workflow in the repository's Actions tab.

Everything below this is for running from source or building it yourself.

## Which Python?

- **As a FeedBack plugin:** nothing to install. OCE runs on FeedBack's own Python
  (FeedBack Desktop bundles Python 3.12; the Docker image uses 3.12).
- **Standalone:** Python 3.11 or newer. 3.12 or 3.13 is the safe choice: OCE is tested on
  3.13. On Windows, tick **Add python.exe to PATH** in the Python installer, because
  `launch.cmd` runs plain `python`.

## As a FeedBack plugin

1. Clone the repository somewhere outside FeedBack:
   `git clone https://github.com/zagatozee/open-chart-editor.git`
2. Preview the install. Nothing is written yet:
   ```
   python tools/install-local.py --destination <FeedBack>/plugins/open_chart_editor
   ```
   It lists every file it would copy and prints a `sourceDigest`.
3. Install, passing that digest back:
   ```
   python tools/install-local.py --destination <FeedBack>/plugins/open_chart_editor --apply --expect-source-digest <digest>
   ```
   For FeedBack Desktop, the plugins folder is `%APPDATA%\feedback-desktop\plugins`.
4. Restart FeedBack. OCE appears in the navigation as **Chart Editor**. FeedBack installs
   the one Python dependency (`jsonschema`) from `requirements.txt` for you.

The installer copies only the runtime files (no tests, research or git data) and keeps a
backup of anything it replaces. Re-run it after each update; a second dry run should show
every file as `unchanged`.

In FeedBack, **My Library** card menus also get **Open in Chart Editor**.

## Standalone

Needs Python 3.11 or newer (see above) with `fastapi`, `uvicorn`, `python-multipart`, `PyYAML` and
`jsonschema>=4.18,<5`:

```
pip install fastapi uvicorn python-multipart pyyaml "jsonschema>=4.18,<5"
```

Then double-click `launch.cmd` (Windows) or run `python dev_server.py`, and open the
address it prints (http://127.0.0.1:8766). Playtest is not available standalone.

## Optional tools

OCE works without these, but some features need them. Nothing is downloaded for you.

| Tool | Used for |
|---|---|
| [FFmpeg](https://ffmpeg.org/) on the `PATH` | Previewing audio your browser cannot play; making the OGG/WAV stem a FeedPak needs; the MP3 a loose folder needs; the PCM WAV a DLC Builder project needs |
| [vgmstream](https://vgmstream.org/) (`vgmstream-cli`) | Playing Wwise `.wem` audio, such as Rocksmith+ `audio.wem` |
| FeedBack core (`lib/`) next to OCE, or `OCE_FEEDBACK_LIB` set to it | Guitar Pro 3-8 import and notation-only keys editing, when **running from source**. The standalone and FeedBack-plugin downloads above bundle these converters already, so this is a developer-from-source concern only. |
| A local gp-to-feedpak checkout (`GP_TO_FEEDPAK`) | Optional auto-alignment of an imported score to the song audio, and ML suggestion versions of parts |

## Settings that persist

Panel sizes, zoom, snap, fret display, the stave's light/dark paper, listening
preferences and the mixer are remembered in your browser profile, separately from songs.
The **Recent** list on the Welcome screen keeps up to 12 recently opened files in
browser storage.
