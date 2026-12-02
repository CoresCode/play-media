# Play Media

**A Windows media player for whole folders of music and videos.**
Point it at a folder and it plays everything back to back, songs and videos mixed together, in order or shuffled.

![Play Media playing a song, with the tracklist on the right](screenshots/audio.png)

> This repository is a showcase only. It holds screenshots and a feature overview. The source code and installer are not published.

---

## Why it exists

Most players are built for a single file or a curated library. Play Media is built for the folder you already have: a mix of `.mp3`, `.mp4`, `.mkv`, `.wav` and `.mov` files that you just want to hear and watch one after another, without importing anything.

## Highlights

- **Folders, not libraries.** Open a folder (optionally with subfolders), pick files, or drag them onto the window. Audio and video play in one queue.
- **Filter what plays.** Switch the tracklist between *All*, *Audio* and *Video*, and **Play all** plays only that view. Search narrows it further.
- **Earbuds and media keys.** Double-tap an earbud for the next track, triple-tap for the previous one. Keyboard media keys and `Fn + PgUp / PgDn` work too, even when the window is in the background.
- **Right-click in File Explorer.** *Play with Play Media* and *Add to Play Media playlist* on files and folders. Play Media also appears in **Open with**.
- **Plays the awkward formats.** AVI, WMV, WMA, MPEG-2, ProRes, and AC3 / E-AC3 / DTS audio are converted live while they play (via ffmpeg), so they play with picture and sound, and seeking still works.
- **Picks up where you left off.** It remembers the queue, position in each long file, volume, filters and window size.

## Screenshots

| | |
|---|---|
| ![Start screen](screenshots/empty.png) | ![Video with subtitles](screenshots/video-subtitles.png) |
| **Start screen.** Open a folder, pick files or drop them in. | **Subtitles.** Sidecar and embedded tracks, styled and adjustable. |
| ![Audio panel with equalizer](screenshots/equalizer.png) | ![Video panel with the tracklist filtered to videos](screenshots/video-settings.png) |
| **Audio.** 10-band equalizer with presets, a volume booster up to 200%, and balance. | **Video.** Fit, zoom, rotate, mirror and colour controls. The tracklist here is filtered to videos only. |

## Features

### Playback
- Mixed audio and video queue with shuffle, repeat (off / all / one) and a sleep timer
- Previous goes to the track you actually heard before, including in shuffle
- Speed from 0.5× to 2×, A–B loop, frame stepping, go to an exact time
- Mini player and always-on-top modes, picture-in-picture, fullscreen
- Windows taskbar thumbnail buttons and system media controls

### Subtitles
- SRT, VTT, ASS/SSA and LRC (synced lyrics)
- Finds matching subtitle files next to the video or in a `Subs` folder
- Reads subtitle tracks embedded in MKV/MP4 files, with their languages
- Turn on or off, switch track, change size, colour and background, shift timing in 0.1 s steps

### Audio
- Choose the audio track in multi-language files
- 10-band equalizer (32 Hz to 16 kHz) with presets: Bass boost, Vocal, Rock, Pop, Dance, Classical, Headphones, Laptop speakers and more
- Volume booster up to 200% with a limiter so it stays clean
- Stereo balance
- Visualizer for audio tracks

### Video
- Fit, fill or stretch, zoom, rotate, mirror
- Brightness, contrast, saturation and hue
- Snapshot the current frame to `Pictures\Play Media`
- File details: codecs, resolution, frame rate, bitrate, tracks

### Supported formats
| Type | Formats |
|---|---|
| Audio | MP3, WAV, FLAC, M4A, AAC, OGG, OPUS, WMA, AC3, AIFF, APE, WV, MKA, M4B, AMR |
| Video | MP4, MKV, MOV, WEBM, M4V, AVI, WMV, MPG/MPEG, VOB, FLV, TS/M2TS/MTS, 3GP, ASF, OGV, DIVX, F4V |
| Video codecs | H.264, HEVC/H.265, AV1, VP8/VP9 natively; MPEG-2, MPEG-4/XviD, WMV, ProRes and others through live conversion |
| Audio codecs | AAC, MP3, Opus, Vorbis, FLAC, PCM natively; AC3, E-AC3, DTS, WMA and others through live conversion |

## Keyboard shortcuts

| Keys | Action |
|---|---|
| `Space` / `K` / media play | Play / pause |
| `N` / `Fn + PgDn` / media next | Next |
| `P` / `Fn + PgUp` / media previous | Previous track |
| Earbuds: tap · double · triple | Play-pause · next · previous |
| `←` `→` (with `Shift`: 30 s) | Seek 5 s |
| `0`–`9` · `Home` | Jump to 0–90% · restart |
| `↑` `↓` · mouse wheel | Volume (past 100% boosts) |
| `S` · `R` · `M` | Shuffle · repeat · mute |
| `F` · double-click | Fullscreen |
| `I` · `T` | Mini player · always on top |
| `[` `]` · `=` | Slower / faster · normal speed |
| `L` · `Ctrl + F` · `Ctrl + O` | Tracklist · search · open folder |
| `C` · `V` | Subtitle settings · switch subtitle track |
| `G` · `H` | Subtitles 0.1 s earlier · later |
| `B` | Switch audio track |
| `Ctrl + E` | Settings panel (subtitles, audio, video, tools) |
| `Shift + S` · `A` | Snapshot · A–B loop |
| `,` `.` · `Ctrl + T` | Frame back / forward · go to time |
| `?` | Show all shortcuts |

## Built with

- Electron (Chromium media pipeline) for playback
- Web Audio for the equalizer, booster, balance and visualizer
- ffmpeg / ffprobe for file details, embedded subtitles and live conversion
- A custom interface set in Bahnschrift and Cascadia Mono

## About the screenshots

All media in the screenshots is generated demo content (fractals, cellular automata, gradients and test tones) with made-up track names.
