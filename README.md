# NekoRMedia

**English** · [Русский](README.ru.md)

Eighteen programs in one Windows app: a video editor, Paint, 3D, a browser, an office suite, a player, a file manager and more. You open only the ones you need, each in its own tab.

**[Download the latest version](https://github.com/AlexanderPatsukov/NekoRMedia-releases/releases/latest)**

![Editing: clips, titles and music on the timeline](images/editing.jpg)

| | |
|---|---|
| ![Desktop](images/desktop.jpg)<br>**Desktop.** Your own desktop, taskbar and widgets instead of the ones in Windows. | ![3D](images/3d.jpg)<br>**3D.** Modelling, sculpting, animation and rendering. |
| ![Explorer](images/explorer.jpg)<br>**Explorer.** Files, archives and previews in one window. | ![Calendar](images/calendar.jpg)<br>**Calendar.** Events, tasks and reminders. |

## What's inside

**Video and sound**
- **Editing:** timeline, effects, titles, sound and export
- **Graphics:** animated titles and layers
- **Record:** screen recording and streaming with scenes
- **VTuber:** an avatar that follows your face
- **Voice:** a voice changer for games and calls
- **Player:** music, videos and playlists
- **Downloader:** saves videos and music from YouTube and other sites
- **Converter:** changes video, sound, pictures and documents to other formats

**Pictures and 3D**
- **Paint:** layers, brushes, filters, PSD and camera RAW
- **3D:** models, sculpting, animation and rendering

**Documents**
- **Documents, Spreadsheets, Presentations:** open and save .docx, .xlsx and .pptx

**Every day**
- **Browser:** tabs, downloads, page and comic translation
- **Assistant:** an AI helper that can work the app's programs for you
- **Calendar:** events, tasks and Windows reminders
- **Explorer:** a file manager that opens archives like folders
- **Desktop:** a desktop, taskbar and widgets in your own style, off until you turn it on

The Assistant and AI translation need a language model you connect yourself: a local one (LM Studio, Ollama, llama.cpp) or any service with an OpenAI-compatible API.

![The home screen with all the programs](images/home.jpg)

## Install

You need Windows 10 or 11, 64-bit. On the [releases page](https://github.com/AlexanderPatsukov/NekoRMedia-releases/releases/latest), pick one:

- **Installer:** `NekoRMedia_X.Y.Z_x64-setup.exe`
- **No installation:** `NekoRMedia_X.Y.Z_x64-portable.zip`. Unpack it anywhere and run `NekoRMedia.exe`

The files have no publisher certificate, so Windows may warn about an unknown publisher on the first start.

The app updates itself (Settings → Updates). The interface is in English and Russian.

## About this repository

It holds only the builds, not the source code. The files and events in the screenshots are made up.

Third-party programs in the build:

- **ffmpeg and ffprobe**, GPL-3.0, separate programs. Source: [ffmpeg.org](https://ffmpeg.org/download.html), build: [gyan.dev](https://www.gyan.dev/ffmpeg/builds/)
- **nv-raw.exe**, LGPL-2.1-or-later, a separate program that opens camera files with [rawler](https://github.com/dnglab/dnglab). Its source is in `ThirdParty-LICENSE.txt`, and you may put your own build in its place
- **ONNX Runtime**, MIT, and **DirectML** by Microsoft

The licence texts of these and of every library inside come with the app: the `*-LICENSE.txt` files beside it, and Settings → Licences (from version 0.1.49).
