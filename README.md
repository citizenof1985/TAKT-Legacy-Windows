# TAKT Legacy

Portable audio player for Windows with ASIO support. Play local files and cloud tracks, tune in to internet radio, and record live broadcasts.

**[Download TAKT Legacy 1.247 for Windows x64](https://github.com/citizenof1985/TAKT-Legacy-Windows/releases/download/v1.247/TAKT-Legacy-1.247-Windows-x64.zip)** · [All releases](https://github.com/citizenof1985/TAKT-Legacy-Windows/releases)

![TAKT Legacy with a turquoise spectrum analyzer on brushed steel](images/spectrum-en.png)

## Getting started

Requires Windows 10 or 11 (64-bit) and .NET Framework 4.8.

1. Extract the ZIP to a folder where you can save files.
2. Run **TAKT.exe**. No installation required.
3. Drag music into the playlist or open the Radio tab. Press **F1** to open Help and switch between English and Russian.

TAKT saves your settings in **TAKT.xml** next to the executable. To update, close the player and replace **TAKT.exe** and the **Licenses** folder. Keep your XML file.

## Mini player

Minimize TAKT to keep playback controls above the taskbar. Drag the panel to move it, click the timeline to seek, or use the mouse wheel to adjust volume. Double-click the track title to restore the full player.

## Sound and playback

Switch between a ten-band spectrum analyzer and analog VU meters. In Studio mode, open the panel on the right to adjust the graphic equalizer while you listen. For local tracks, you can also display the waveform and click it to jump to a specific point.

![TAKT Legacy with black needles on white stereo VU meters](images/meters-en.png)

| Feature | Support |
|---|---|
| Audio output | Windows (WASAPI) or ASIO with a compatible driver |
| Audio files | MP3, FLAC, WAV, APE, AIFF, AAC, M4A and WMA |
| DSD | DSF and uncompressed DFF, converted to PCM |
| Library | Folders, favorites, M3U and M3U8 playlists, CUE sheets |
| Radio | Internet stations, favorites and stream recording |

## Screenshots

### Studio waveform

See the whole track alongside the playback controls. Click the waveform to seek.

[![Studio mode with stereo VU meters, the waveform and the playlist](images/studio-en.png)](images/studio-en.png)

### Playlist, folders and equalizer

Select any screenshot to view it at full size.

| Playlist | Folder browser | Graphic equalizer |
|:---:|:---:|:---:|
| [![Album tracks with the playing track highlighted](images/playlist-en.png)](images/playlist-en.png) | [![Album folders and favorite locations](images/browser-en.png)](images/browser-en.png) | [![Ten-band graphic equalizer with adjustable gain](images/eq-en.png)](images/eq-en.png) |

*The screenshots use sample track names and a test signal to demonstrate the visualizations.*

## Downloads and licenses

Choose **TAKT-Legacy-1.247-Windows-x64.zip** to get the player. GitHub’s automatic “Source code” archives contain only the files for this page.

TAKT Legacy uses [FFmpeg](https://ffmpeg.org/) 8.1.2 under LGPL 2.1 or later. The **Licenses** folder contains third-party notices. The [FFmpeg source and relinking kit](https://github.com/citizenof1985/TAKT-Legacy-Windows/releases/download/v1.247/FFmpeg-8.1.2-relink.zip) is available separately.
