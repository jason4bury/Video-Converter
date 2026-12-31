# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), with versions numbered
`<major>.<minor>` and a two-digit minor (v1.00, v1.01 ... v1.10) to match the release folder names.

## [Unreleased]

## [1.12] - 2026-12-31

### Added
- **Add from a list...** (beside Add folder...) adds the videos named in a list. A `.txt` list has one video on each line, such as `D:\Films\Film.mkv` (a folder on a line adds the whole folder). A `.csv` list, from Excel or anywhere else, can have the full paths in any column, or a Folder column and a Name column, so a report saved from Whole list... can be added back. Commas, semicolons or tabs between columns all work.
- Dropping a `.csv` or `.txt` list onto the window does the same, and dropping a saved `.vclist` opens it.
- A video named without a folder is looked for next to the list. Headings and lines that aren't videos are skipped. Any video that can't be found is named afterwards, and **Copy the missing list** puts them on the clipboard.

## [1.11] - 2026-12-27

### Changed
- **Help** has a new look, like Download Queue Board's: buttons along the top for each topic (Getting started, Converting, Quality and formats, This video, Whole list and More), a big title for the page, headings in the app's colour, and lists with bullets and numbers so the steps are easier to follow. The wording is the same, just grouped into pages.

## [1.10] - 2026-12-26

### Changed
- Easier-to-see scrollbars in the light look: the scrollbar handle is darker, so it stands out clearly against the page. The dark look is unchanged.

## [1.09] - 2026-12-26

### Fixed
- If a picture (such as a preview) can't be loaded, the app now writes why in its log instead of hiding it.

### Changed
- Tidied the code: the few places where the app deliberately lets a small problem pass (for example when Windows has no light/dark setting to read) now say why. Nothing you see changes.

## [1.08] - 2026-12-25

### Changed
- **Help** now names every button: Save the trimmed part, Make a small clip, Make the copy, Make the contact sheet, Clean it up, Choose a picture... and the Needs work button above the list.

## [1.07] - 2026-12-21

### Added
- Convert anyway: a video that should already play on your TV can now be converted all the same, for example to turn a WMV into an MP4. Click it and press Convert anyway under the reasons on the right, then Convert as usual. The file type changes as set under File type; when it would stay the same type the picture is converted too, so the new file is never just a copy. Leave it as it is changes your mind.
- Whole list... has Convert anyway for every video that plays, and Leave the convert anyway ones as they are to undo it.

## [1.06] - 2026-12-13

### Changed
- Choosing a folder now opens Windows' own Explorer-style folder window (Quick access, search, New folder and a Select Folder button) instead of the old "Browse For Folder" tree. It still opens on the folder already set, or the nearest one above it that still exists.

## [1.05] - 2026-12-07

### Fixed
- The taskbar and title bar icon is sharp and full size: Windows now gets every size of the icon, not just the small one.

## [1.04] - 2026-11-28

### Added
- Utilities: a Remove the sound box. Saves a copy of the video with no sound at all in seconds (nothing is converted); the picture, subtitles and chapters are kept. It is named after the original with (no sound).

### Changed
- Clearer button names: Utilities... is now This video... (things to do to the video you clicked) and More... is now Whole list... (join, duplicates, stats, reports, save or open the list, convert at a set time).
- The four buttons under the preview (Play, Open folder, Try 20 seconds, This video...) sit in two even rows instead of one button on its own.
- The preview side grows with the window (two-fifths of it, up to 960 wide) and the preview picture keeps a widescreen shape, so it is much bigger on a large or maximised window.

## [1.03] - 2026-11-28

### Added
- Quality: Same as the source video. Keeps the original's size (unless the TV or device can't play it that big) and matches its quality as closely as it can: the picture is made at best quality but never uses more than the original's bit rate (allowing more when HEVC, VP9 or AV1 becomes H.264), sound keeps its own bit rate, and 10-bit colour stays 10-bit where the target plays HEVC 10-bit. Works on the processor (CPU) and the graphics card.
- What converting will do shows the bit rate used, and says when a picture is made smaller or 10-bit colour becomes 8-bit.

## [1.02] - 2026-11-26

### Fixed
- Long tick-box labels (such as Use the graphics card when it can) wrap onto a second line instead of being cut off.

## [1.01] - 2026-11-26

### Changed
- The app always starts with an empty list: it no longer reopens last time's list (the Open the same list next time tick is gone). Save the list and Open a list in More still keep a job for another day.

## [1.00] - 2026-11-25
First release.

### Added
- Checks videos (files or whole folders, dropped or added) with ffprobe and marks each Plays, Quick fix, Sound fix, Convert or Can't read, with the reasons.
- Targets: Sony BRAVIA XR-42A90K (from Sony's Help Guide list), Samsung TV, LG TV, any 4K smart TV, older HD TV, phones and tablets, Plex/Jellyfin/Emby direct play, and My own choice (file type, picture, sound, largest size).
- Converts only what's needed: the picture is copied untouched when it plays, MP4 or MKV is picked to keep it, otherwise H.264 (or HEVC for 4K and HDR); sound converted per track; every language, subtitle (where the file type can hold it) and chapter kept.
- Text subtitles saved as .srt files beside the video too (optional); subtitle files beside the original copied with it.
- HDR kept for HDR TVs, turned into normal colours for the rest; interlaced video de-interlaced; pictures bigger than the target plays made smaller.
- Preview: picture, streams, reasons, what converting will do, Play, Open folder and Try 20 seconds (with the whole file's estimated size).
- Batch converting with progress, time left, Pause/Resume, Stop, taskbar progress and no sleep while working. Each new file is checked before the original is touched.
- Graphics card encoding (NVIDIA NVENC, Intel Quick Sync, AMD AMF) when one works on the PC, test-run at start, with automatic fallback to the processor.
- Utilities for one video: keep or remove sound and subtitle tracks and pick the main sound, trim, GIF (shown first, then saved where you choose), small clip, sound out of step, split by time or chapters, shrink under a size, save the sound (as it is or MP3), save subtitles as .srt/.sup, save a picture and contact sheet (both shown first, then saved where you choose), old tape and DVD clean-up, cover and title, make it louder (EBU R128), turn it, remove tags.
- More menu: join videos, find duplicates, stats (with all-time space saved), report as CSV for Excel or HTML, save and open the list (kept between runs too), convert at a set time.
- When done: copy or move each finished video to a folder, notification and sound, sleep or shut down after the list (60 seconds to cancel).
- Choices: quality, file type, picture format, save next to the original or in a chosen folder, keep or recycle originals.
- FFmpeg found automatically (PATH, winget, scoop, Chocolatey), with Install FFmpeg (winget) and Choose ffmpeg.exe.
- Light, Dark or the same as Windows, Help and About.
