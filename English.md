[Doujin Audio](https://github.com/NameIess-art/Doujin-Audio/wiki)　 · 　[English](https://github.com/NameIess-art/Doujin-Audio/wiki/English) · [日本語](https://github.com/NameIess-art/Doujin-Audio/wiki/Japanese) · [Türkçe](https://github.com/NameIess-art/Doujin-Audio/wiki/Turkish)

**Quick links**　[Download and installation](#download-and-installation) · [Screenshots](#screenshots) · [Main features](#main-features) · [Supported formats](#supported-formats) · [Using Windows](#using-windows) · [In-app updates and privacy](#in-app-updates-and-privacy) · [Troubleshooting](#troubleshooting) · [Development and releases](#development-and-releases)

## Download and installation

Download an installer from [GitHub Latest Release](https://github.com/NameIess-art/Doujin-Audio/releases/latest). On Android, choose universal if you are unsure of your device's architecture. Windows supports Windows 10/11 x64, with runtime dependencies included. Each installer comes with a matching `.sha256` file.

| Platform | Installer | Compatible devices |
| --- | --- | --- |
| Android universal | `DoujinAudio-android-universal-<tag>.apk` | Includes arm64-v8a, armeabi-v7a, and x86_64; suitable when the architecture is unknown |
| Android arm64-v8a | `DoujinAudio-android-arm64-<tag>.apk` | Smaller download for most modern 64-bit Android devices |
| Android armeabi-v7a | `DoujinAudio-android-armv7-<tag>.apk` | Older 32-bit ARM Android devices |
| Android x86_64 | `DoujinAudio-android-x64-<tag>.apk` | x86_64 tablets, emulators, and compatible devices |
| Windows x64 | `DoujinAudio-windows-x64-<tag>-setup.exe` | Windows 10/11; installs for the current user |

Official releases are distributed only through GitHub Releases. App-store AAB packages and an iOS version are not provided. The current version is defined in [`pubspec.yaml`](https://github.com/NameIess-art/Doujin-Audio/blob/main/pubspec.yaml).

> **Upgrading from older versions:** The current Android application ID is `com.doujin.audio`. It installs as a separate application and cannot replace versions from before the rename or inherit their private data. Full `.dabackup` restores require the same platform. Android and Windows can merge compatible backup data incrementally. Imports require a compatible backup format and database version. Data and backup formats from before the rename do not migrate automatically.

> Before upgrading to 0.40, export a `.dabackup` from the old version. Database version 31 cannot be fully restored by a build that only understands version 30. Copy media files separately.

### Getting started

1. Install the package for your platform. If Android blocks installation, allow the browser or file manager opening the APK to install unknown applications. On Windows, follow the wizard to install for the current user.
2. Add a media folder, subfolder, or individual file in the local audio library. Android uses the SAF system picker for authorization; Windows uses local folders.
3. Select a work to view its details, or select an audio/video entry to play it. You can also browse ASMR.ONE and Japanese ASMR resources in the online library; ASMR.ONE account sync features require sign-in.
4. On Android, long-press selectable items in the local library or playlists to enter multi-select, or swipe left on playback queue entries to open edit actions. In the online library, open a work to view its actions. On Windows, use right-click menus; in the local/online library or playlists, right-click and choose Select multiple to select the current item and continue selecting others. Closing the Windows main window keeps the application running in the tray. Choose Exit from the tray to stop playback and quit.

## Screenshots

Choose a screenshot to view it at full size. All works shown are examples.

### Mobile (Android)

<table>
  <tr>
    <td align="center" valign="top"><strong>Library list</strong><br><a href="https://github.com/NameIess-art/Doujin-Audio/blob/main/docs/screenshots/android-local-library-list.png?raw=true"><img src="https://github.com/NameIess-art/Doujin-Audio/blob/main/docs/screenshots/android-local-library-list.png?raw=true" alt="Library list" width="195"></a></td>
    <td align="center" valign="top"><strong>Library grid</strong><br><a href="https://github.com/NameIess-art/Doujin-Audio/blob/main/docs/screenshots/android-local-library-grid.png?raw=true"><img src="https://github.com/NameIess-art/Doujin-Audio/blob/main/docs/screenshots/android-local-library-grid.png?raw=true" alt="Library grid" width="195"></a></td>
    <td align="center" valign="top"><strong>Playlist</strong><br><a href="https://github.com/NameIess-art/Doujin-Audio/blob/main/docs/screenshots/android-playlist.png?raw=true"><img src="https://github.com/NameIess-art/Doujin-Audio/blob/main/docs/screenshots/android-playlist.png?raw=true" alt="Playlist" width="195"></a></td>
    <td align="center" valign="top"><strong>Me</strong><br><a href="https://github.com/NameIess-art/Doujin-Audio/blob/main/docs/screenshots/android-my-page.png?raw=true"><img src="https://github.com/NameIess-art/Doujin-Audio/blob/main/docs/screenshots/android-my-page.png?raw=true" alt="Me" width="195"></a></td>
  </tr>
  <tr>
    <td align="center" valign="top"><strong>Portrait player</strong><br><a href="https://github.com/NameIess-art/Doujin-Audio/blob/main/docs/screenshots/android-playback-portrait.png?raw=true"><img src="https://github.com/NameIess-art/Doujin-Audio/blob/main/docs/screenshots/android-playback-portrait.png?raw=true" alt="Portrait player" width="195"></a></td>
    <td colspan="3" align="center" valign="top"><strong>Landscape player</strong><br><a href="https://github.com/NameIess-art/Doujin-Audio/blob/main/docs/screenshots/android-playback-landscape.png?raw=true"><img src="https://github.com/NameIess-art/Doujin-Audio/blob/main/docs/screenshots/android-playback-landscape.png?raw=true" alt="Landscape player" width="585"></a></td>
  </tr>
</table>

### Desktop (Windows)

<table>
  <tr>
    <td align="center" valign="top"><strong>Library list and work details</strong><br><a href="https://github.com/NameIess-art/Doujin-Audio/blob/main/docs/screenshots/windows-local-library-list.png?raw=true"><img src="https://github.com/NameIess-art/Doujin-Audio/blob/main/docs/screenshots/windows-local-library-list.png?raw=true" alt="Library list and work details" width="390"></a></td>
    <td align="center" valign="top"><strong>Library grid and work details</strong><br><a href="https://github.com/NameIess-art/Doujin-Audio/blob/main/docs/screenshots/windows-local-library-grid.png?raw=true"><img src="https://github.com/NameIess-art/Doujin-Audio/blob/main/docs/screenshots/windows-local-library-grid.png?raw=true" alt="Library grid and work details" width="390"></a></td>
  </tr>
  <tr>
    <td align="center" valign="top"><strong>Playlist and work details</strong><br><a href="https://github.com/NameIess-art/Doujin-Audio/blob/main/docs/screenshots/windows-playlist.png?raw=true"><img src="https://github.com/NameIess-art/Doujin-Audio/blob/main/docs/screenshots/windows-playlist.png?raw=true" alt="Playlist and work details" width="390"></a></td>
    <td align="center" valign="top"><strong>Player and subtitles</strong><br><a href="https://github.com/NameIess-art/Doujin-Audio/blob/main/docs/screenshots/windows-playback-details.png?raw=true"><img src="https://github.com/NameIess-art/Doujin-Audio/blob/main/docs/screenshots/windows-playback-details.png?raw=true" alt="Player and subtitles" width="390"></a></td>
  </tr>
  <tr>
    <td colspan="2" align="center" valign="top"><strong>Me · Random pick and listening time</strong><br><a href="https://github.com/NameIess-art/Doujin-Audio/blob/main/docs/screenshots/windows-my-page.png?raw=true"><img src="https://github.com/NameIess-art/Doujin-Audio/blob/main/docs/screenshots/windows-my-page.png?raw=true" alt="Me · Random pick and listening time" width="780"></a></td>
  </tr>
</table>

## Main features

[Playback and audio effects](#playback-and-audio-effects) · [Subtitles and scripts](#subtitles-and-scripts) · [Local media library](#local-media-library) · [Batch metadata review](#batch-metadata-review) · [LAN and WebDAV](#lan-and-webdav) · [Online library and downloads](#online-library-and-downloads) · [Timers and background playback](#timers-and-background-playback) · [Android widgets and sleep mode](#android-widgets-and-sleep-mode) · [Me](#me) · [History](#history) · [Work collections](#work-collections) · [Interests and exclusions](#interests-and-exclusions) · [Personalization and data maintenance](#personalization-and-data-maintenance) · [Backups and migration](#backups-and-migration)

### Playback and audio effects

- **Multiple sessions and custom queues** Keep several independent sessions, each tracking its audio, position, volume, repeat mode, subtitles, and effects. Name, sort, drag to reorder, and color queues; pause, resume, or remove sessions in batches. Saved sessions can be pinned, and temporary sessions can be included in a multi-selection.
- **Six playback modes** Repeat one track, play the current folder in order or shuffle it, play across folders in order or shuffle them, or stop after one track. Removing the current track from its queue lets it play until it ends or you switch tracks manually.
- **Playback controls** Play/pause, previous/next track, fast-forward/rewind, precise seeking, and retry after failure, with feedback while loading or buffering.
- **Audio adjustments** include EQ presets and band gains, silence skipping, light noise reduction, dynamic volume balancing, channel swap and balance, and pitch-preserving speed control from 0.25x–3.0x. Android uses native EQ and Windows uses software EQ. For stereo tracks, the channel balance page also adjusts virtual front/rear position over headphones. [MIT KEMAR measurement data](https://github.com/NameIess-art/Doujin-Audio/blob/main/assets/audio/KEMAR.md)
- **Timeline markers** Name and color points or segments, and loop a selected range. Markers can be saved with local metadata and backups.
- **Video playback** Watch video on the playback details page, with fullscreen, screen-off audio playback, and an Audio only mode.
- **Android orientation** The main interface stays in portrait. Playback details and fullscreen video can rotate. Playback details, fullscreen video, and bedtime mode hide the system bars. Swipe from an edge to show them temporarily.

### Subtitles and scripts

Translation uses Google by default. You can select an OpenAI-compatible endpoint or Ollama for scripts and subtitles or for all translations. The selected service receives the source text.

- Automatically match same-name subtitles or associate them manually. Supports `.srt`, `.ass`, `.ssa`, `.vtt`, and `.lrc`. Playback details, the mini-player, and the system overlay display subtitles together, with timing adjustments, full-timeline browsing, and tap-to-seek.
- Drag subtitle overlays and customize their font, size, color, background opacity, and outline. Android requires overlay permission; Windows uses a separate always-on-top window.
- Importing local subtitles renames and moves the selected file beside the audio. If a subtitle file already exists, the app asks before replacing it. Add, edit, or delete cues, undo deletions, and check for overlapping times before saving in the original format, including through Android SAF.
- Transcribe local Japanese audio without a script offline into an `.srt` subtitle. The app asks before replacing the primary subtitle, preserves other subtitles, and uses a separate filename if the usual SRT name is taken. You can also select a Japanese `.txt` / `.md` script to match against audio and generate a timed `.lrc`. A `.txt` with valid timestamps can be imported directly. Translate Japanese subtitles to Chinese or English with Google by default, or configure an OpenAI-compatible endpoint or local Ollama in Settings → Translation and models. The translation preserves the timeline and saves a bilingual SRT.
- Each translation is saved separately as `<full-audio-filename>.translated.<target-language>.srt` (`zh-CN` for Chinese, `en` for English), appending `.2`, `.3`, etc. on name collisions while leaving the original subtitle and other translations untouched. "Select subtitle" in the subtitle menu switches between the original subtitle and each translation and remembers the choice per audio track; a newly succeeded translation is activated automatically.
- Subtitle translation explicitly sets Japanese as the source language and preserves multi-line originals; each cue is translated as a complete block within request length limits. Newly generated SRT translations carry original-text boundary markers hidden from in-app display so re-translation only processes the original text rather than re-translating previous translations. Editing a generated bilingual subtitle edits the original and translated lines separately while preserving those boundaries.
- Recognition and translation results are saved beside local audio; results for online audio are stored in the application data directory. First use of speech recognition or script recognition downloads and verifies the corresponding local models on demand, and tasks support background processing, progress viewing, and resuming after interruption. **Offline speech recognition and script recognition are not currently supported on 32-bit Android, but online subtitle translation remains available.** Translation sends the source text to the selected provider. In Settings → Translation and models, choose a speech model, download it in advance, or delete it to free space. Failed or cancelled translation does not overwrite subtitles.

If Save changes to Locate error, use it to jump to the invalid cue. Check the start and end times and any overlap with adjacent cues.

#### Local models

In Translation and models, select a speech model to download or remove. The app suggests the memory sizes below. Use Wav2Vec2 to align an existing Japanese script.

| Speech recognition model | Suggested RAM |
| --- | --- |
| Kotoba-Whisper v2.0 (Q5_0) | 4 GB+ |
| Whisper Large-v3-Turbo (Q8_0) | 6 GB+ |
| Whisper Large-v3 (Q5_0) | 8 GB+ |
| Kotoba-Whisper v2.0 (FP16) | 8 GB+ |
| Qwen3-ASR 1.7B (Q4_K) | 12 GB+ |

For a custom translation service, enter the endpoint, model and any required key. Fetch the model list, test a sample, then save. Leaving the key blank keeps the saved value. Use Clear key to remove it.

### Local media library

- **Folders and organization** — Preserve folder hierarchies and organize works by voice actor, tags, release date, time added, or title. Filter by duration, search with multiple keywords, pin entries, drag to reorder, and add items to queues in batches.
- **Folder authorization** Android uses persistent SAF authorization and also supports direct-path scans and single-file imports. Windows uses local folders. Scans update the library in batches.
- **Covers** Extract covers from folder images, embedded audio artwork, or video frames. Prefer a file's own cover or select one manually. Duplicate embedded covers are deduplicated; WAV APIC covers are supported.
- **Work attachments** Read `.txt`, `.md`, and `.pdf` scripts and documents on the details page. Open the text viewer's top-right menu to browse files, change the encoding or font size, or copy the full text. PDFs offer paged previews.
- **Page translation** Translate titles, circles, tags, directory structures, and file names from the top-right corner of local and ASMR.ONE work detail pages; translate loaded TXT and Markdown text from the top-right corner of the text viewer while preserving formatting, links, and code blocks (PDF translation is not supported). The target language follows the app language; tap again to revert to the original text, and in-progress requests can be cancelled. Translations only change the display without altering work metadata, file paths, or source files. Google public translation is the default and needs no API key. A configured custom service can translate scripts and subtitles or handle all page translations.
- **Work metadata** Look up work information by RJ code, filename, or title across ASMR.ONE, DLsite, and Japanese ASMR in order. If an earlier source fails or still leaves fields missing, later sources fill only the missing fields and queries stop once metadata is complete. Match works in batches, review them individually, edit results, and confirm before saving. Local works with an RJ code can open the online library download page directly to add missing files to the current work folder.
- **Removal and restoration** Undo a library removal. Removed folders are skipped in future scans and can be restored from Removed folders.
- **Reviews and listening status** Set a listening status, give a personal star rating, or write a note from local or online work details. Filter works by status and sort them by personal rating. Status can update automatically based on listening activity, with undo when a work is marked as finished. Eligible reviews can sync through a signed-in ASMR.ONE account.

### Batch metadata review

Filter by missing fields, existing RJ codes or selected works. Search by title or RJ code. Inspect field changes, confirm matches, exclude incorrect results, then confirm the list to write changes. Existing fields may change. Check the saved, skipped and failed counts.

Work information is stored in `doujin-audio.json` inside the folder, including the chosen cover, timeline markers, and segment loops. Scan imports and RJ-code completion do not rewrite existing JSON. Automatic duration completion updates only missing durations, preserving other fields and entries; unreadable or incompatible files remain unchanged. Folder-work markers use relative track paths for restoration after moves, and repeated imports retain newer markers.

Review the previous value before accepting an overwrite. Text and image viewers can reset zoom to 100%.

### LAN and WebDAV

1. On both devices, open **Settings → Network services** and enable LAN sharing on a trusted network. From the local library, add a LAN device by discovery or enter its address and port.
2. Enter the other device’s six-digit code. Pairing without a code works only when both devices disable code protection. HTTP traffic is unencrypted. If discovery fails, check UDP access or enter the address manually.
3. Switch to the paired source to stream. Enable sync separately on **both** devices to merge progress, collections, ratings, listening history, markers and preferences. Sharing and sync are off by default.

Android hosts can allow metadata and cover edits separately. This permission does not allow remote file deletion or renaming. On Windows, right-click a remote work to play it, add it to a queue or download it.

Add a WebDAV folder with its URL and credentials. Test access, then select the same writable folder on each device under **Data and storage → WebDAV sync**. Only selected targets receive `.dasync` records. A successful directory refresh does not guarantee a successful sync.

### Online library and downloads

Download folder names can combine RJ code, voice actors, circle and work title. Drag fields to reorder them and retain at least one. Configure file conflicts, artwork and metadata separately.

- Browse and search ASMR.ONE and Japanese ASMR on a single page without choosing a source; works with the same code are merged with ASMR.ONE preferred. Added, latest, and recommended lists aggregate both sites, while sales, rating, and review rankings use ASMR.ONE metrics. Favorites and history are managed locally together, with ASMR.ONE content synchronized after sign-in.
- Japanese ASMR search and catalogs are fetched through Eara (`earaasmr.com`), while playback and downloads connect directly to the media site. Third-party endpoints may change or become temporarily unavailable; if one site fails, a notice is shown and results from the other are kept. Because this endpoint only provides release order, Japanese ASMR participates in "Added time" sorting using the added date of loaded batches and does not guarantee cross-page site-wide added order.
- Popular voice actors and tags on the search page use Eara's popular suggestions endpoint, showing cached or bundled snapshots immediately and refreshing in the background; each section shows three rows by default and expands to up to 30 items.
- Japanese ASMR streams by chapter with progress and track switching. Downloads resolve the source file page and actual URL with limited retries on network failure, and fall back to HLS saved as M4A when the source file remains unavailable. "Size unknown" is shown when the endpoint omits file size, and the actual size is recorded upon completion. Paused HLS chapters re-download the incomplete chapter rather than reusing partial remuxed files.
- Download individual tracks, subfolders, or complete works while preserving the original folder structure. Covers are saved separately to `Cover/<RJ code>.<extension>`. Android uses SAF download folders; Windows uses local folders.
- Pause individual tasks or all downloads, resume interrupted transfers, and retry failures. Download 1–5 works concurrently and set a retry limit of 3–10 attempts (default 5). Tasks are suspended when entering the background or before exit, then continue on resumption.
- The task list has controls to pause or resume all downloads. Clearing completed tasks removes their records and keeps their files. If a work is already queued, you can jump directly to the task list.
- Resuming downloads only reuses temporary files verified to belong to the same remote version; unverifiable legacy partial files are re-downloaded. Auto-caching during playback is enabled only after a complete download passes length verification, and legacy auto-caches are regenerated; completed user downloads are not rebuilt in batches.
- When saving work metadata is enabled, download tasks reuse the ASMR.ONE → DLsite → Japanese ASMR lookup and gap-filling flow by RJ code, following the work-metadata language setting; if all lookups fail or there is no RJ code, online catalog data is preserved without interrupting media downloads. New `doujin-audio.json` files are created before writing media files, and existing JSON files remain untouched.
- Completed work downloads automatically refresh already-added libraries. **Download folders are not automatically added to the library**; works outside it require manual import.

Expand a folder in download details to retry just the failed file. When downloading an app update, you can dismiss the progress dialog and keep using the app. Keep it running until verification finishes.

### Timers and background playback

- Adjust an active countdown by 5 or 15 minutes in either direction. In bedtime mode, double-tap to pause or resume playback and hold the screen for two seconds to exit.
- After setting a countdown, you can enable "Pause sessions after playback ends" so each playback session pauses when its current track finishes once the timer expires. Supports fade-out before pausing, automatic resumption at a preset time, and fade-in on resume.
- Android uses a native foreground media service for background and screen-off playback. The system media notification provides playback controls. The app can retry recoverable playback errors and restore pending timers after reboot.
- Android Doze and manufacturer background restrictions can still affect long listening sessions. Review battery optimization and background permissions under Permissions and background. WakeLocks cannot bypass system restrictions.
- Windows restores pending timer tasks through the current user's Task Scheduler. Waking from sleep depends on hardware and power policy. **Waking from shutdown and playback while signed out are not supported.**

Start the countdown immediately or wait for playback to trigger it. The black sleep screen and the stop timer are independent.

### Android widgets and sleep mode

Add a Standard, Compact or Square playback widget from the launcher. Tap its background for playback details. When a session is available, use the previous, play/pause and next controls.

Play audio before tapping the moon in Playlists. Under Playback, choose manual entry or automatic entry five minutes after playback or the countdown starts. Double-tap to pause or resume. Hold for two seconds and confirm to leave without cancelling the timer.

Private playback hides the title, subtitles and cover in system media controls. Remembering playback position is a separate setting. If headphones-only playback is enabled, select headphones as the active output.

Automatic entry requires the app in the foreground and audio still playing. The countdown option also requires a running timer.

### Me

Open Me next to Playlists. To hide it, use Settings → General → Page display. You can also set Me or Settings as the startup page when visible.

- **Random pick** Play the suggested work directly on the Me page or select the refresh button in the card’s upper right corner for another pick.
- **Listening time** View actual listening time across local and online works by day, week, month, or year. Simultaneous sessions count once; pauses and buffering do not count, and playback speed does not multiply elapsed time. Older history does not add time retroactively.
- **Bar chart and heatmap** Switch styles on the upper right of the chart; the last choice is remembered. The heatmap fills the available area with seven rows of larger cells, with the latest period at the bottom right. Color intensity follows the theme and increases with listening time.
- **Dates and exact durations** Click the date to enter a selection and scroll horizontally through past periods. Select a bar or cell to see its date range and exact duration. Windows also supports hover details, mouse dragging, wheel scrolling, and trackpad scrolling.

Select a tag, voice actor or circle to see related works. Use Manage interests to add or exclude entries. Previous and Next change tracks within a work. Refresh picks another work, favoring unplayed, unmarked and uncollected titles when available.

### History

Filter by the most recent play date of each work. Filter by today, yesterday, the last 7 or 30 days, or an inclusive custom range. Scroll for older entries. The player looks for a local track first, then a remote source or an online RJ match. Swipe left on Android or right-click on Windows to delete a record. Undo is available. Listening totals stay intact.

### Work collections

Choose **Collect** on a work and pick or create a group. Add local or online works, or enter an RJ code. Filter by source, then play the group or create a queue. Unavailable works are skipped.

A unique local RJ match takes priority over an online or LAN copy. Removing the local copy restores the original link. If the host is offline and there is no match, reconnect or link the work manually.

### Interests and exclusions

The recommendations take into account listening history, collections and interests. Use the Works tab to filter by listening status.

- **Interests (Tags, Voice Actors, Circles)** Switch between Tags, Voice Actors, and Circles tabs on the Me page to view the top 20 entries. When tags have fewer than 20 entries, confirmed manual tags are appended to the auto-selected list and retain their manual selection state even if pushed out by other tags. Manual selections have no limit and feed into recommendation preferences once confirmed.
- **Excluded interests** Select or deselect tags, voice actors, and circles to exclude on each management page, hiding matching works across online library lists. Existing favorites, history, downloads, and active playback are retained, including history in Me. Complete metadata supports offline search and batch saving.

### Personalization and data maintenance

- **Network services** Test DLsite, ASMR mirrors, and Japanese ASMR; choose a mirror. System/VPN, HTTP, SOCKS5 (with optional authentication), and custom DNS apply to in-app requests, including streaming, downloads, updates, and translation. New connections use changed settings while current tasks continue. Proxy passwords remain encrypted on the device and are excluded from preference backups.
- Choose light, dark, or system theme, pure black theme, frosted menu bars, a theme color, the startup page, transition speed, reduced motion, and cover decoding quality. The interface supports Simplified Chinese, English, and Japanese.
- On Android, configure behavior after headphone disconnection, temporary audio-focus loss, or calls, and choose exclusive audio focus or mixing with other applications.

- Persistent cover caching supports offline access and survives restarts, with no automatic eviction by age or capacity. Lists, filters, pagination, and browsing positions are retained only during the current run; reopening details loads the file tree again.

- Export diagnostic reports with sensitive account information removed to help report problems.

### Backups and migration

For a complete restore, use a compatible backup from the same platform and restart the app fully. On Windows, exit from the tray. A backup from a newer database cannot replace an older database.

A merge needs no restart. Android ↔ Windows always merges portable records by RJ code and relative track path. Re-add folders and grant access on the destination. Account and general settings are optional. Backups can contain unencrypted ASMR.ONE credentials. Keep them private.

A merge can include playback positions, favorites, ratings, listening time, markers and interests. Back up your files separately.

## Supported formats

| Type | Formats |
| --- | --- |
| Audio | `flac`, `wav`, `mp3`, `m4a`, `aac`, `ogg`, `opus`, `3gp` |
| Video | `mp4`, `mkv`, `webm`, `mov`, `m4v`, `avi`, `3gp` |
| Subtitles | `.srt`, `.ass`, `.ssa`, `.vtt`, `.lrc` |
| Documents | `.txt` (encoding detection), `.md`, `.pdf` |
| Covers | `jpg`, `jpeg`, `png`, `webp`, embedded audio artwork, video frames |
| Backups & Sync | `.dabackup` (same-platform full restore / cross-platform incremental merge) |

## Using Windows

Use the floating player to switch sessions, check track counts and time, or expand subtitles. Hide it to the tray and restore the main window with `Ctrl+Alt+↑`.

**Storage** reports capacity on drives containing local works. Add a local folder first if no drives are listed. Android separately offers cache cleanup that preserves source files and history.

Each drive counts once even if it holds several library folders. Reconnect missing drives before checking the total. Collapse the sidebar for more room.

The main interface uses a landscape layout, with a default client area of 1280×800 and a minimum of 960×600 logical pixels. Windows can be resized and maximized. Use right-click menus for card actions and to copy metadata tags. Vertical pages have always-visible scrollbars. Subtitle overlays remain visible with the main window in the foreground or background. They can be dragged and resized horizontally, with automatic text wrapping and height adjustment. Position and width are saved across restarts.

Closing the main window minimizes to the tray. Exit from the tray saves data and ends the process. The application provides a single instance, system media controls, handling of audio-output-device changes, and taskbar thumbnail playback buttons. Upgrades preserve user data; uninstallation removes scheduled tasks but retains the user data directory.

Press `F1` to view keyboard help and global shortcut registration status:

| Scope | Keys | Action |
| --- | --- | --- |
| System-wide (including background and tray) | `Ctrl+Alt+Space` | Play / pause |
| System-wide | `Ctrl+Alt+←` / `→` | Previous / next track |
| System-wide | `Ctrl+Alt+↑` | Restore main window |
| Application foreground | `Ctrl+Space` | Play / pause |
| Application foreground | `Ctrl+←` / `→` | Previous / next track |
| Application foreground | `Alt+←` / `→` | Seek backward / forward 5 seconds |
| Application foreground | `↑` / `↓` | Increase / decrease the controlled session's volume by 5% |
| Main interface | `Ctrl+1` through `Ctrl+5` | Switch navigation pages in displayed order |
| Main interface | `Ctrl+Tab` / `Ctrl+Shift+Tab` | Next / previous page |
| Controls and menus | `Tab` / `Shift+Tab`, `Enter` | Move focus and activate controls |
| Cards | `Shift+F10` or the menu key | Open actions |
| Menus and pages | `↑` / `↓`, `Esc` | Select items, close menus, or go back |

Text fields retain their editing keys. Space first activates a focused button and controls playback if no control consumes it. Global shortcuts claimed by another application appear as unavailable in help. Playback commands use the same session-selection rules as system media controls.

## In-app updates and privacy

Check GitHub Latest Release automatically at startup or manually from settings. The application selects an installer for the platform and CPU architecture, displays download progress, and launches the Android system installer or Windows installation wizard **only after SHA-256 verification passes**. Android chooses universal if the architecture is unknown. Windows chooses the x64 installer and requests that the player exit when you confirm installation in the wizard.

Library indexes, settings, and playback state are stored locally on the device. Network access is used for online catalogs and metadata, GitHub updates, on-demand model downloads, user-initiated translation, and configured remote libraries and sync. Speech recognition and script alignment run on-device. Android and Windows LAN sharing uses HTTP and is off by default. Permissions such as file access and overlays are requested when their features are used. See the [Privacy Notice](https://github.com/NameIess-art/Doujin-Audio/blob/main/PRIVACY.md) for details.

### Android permissions

| Permission | Purpose |
| --- | --- |
| `READ_MEDIA_AUDIO` / `READ_EXTERNAL_STORAGE` | Direct filesystem scans and traditional file selection |
| `MANAGE_EXTERNAL_STORAGE` | Optional full-storage access; not required for SAF |
| `FOREGROUND_SERVICE_MEDIA_PLAYBACK` / `WAKE_LOCK` | Background and screen-off playback |
| `SYSTEM_ALERT_WINDOW` | System subtitle overlay |
| `SCHEDULE_EXACT_ALARM` / `RECEIVE_BOOT_COMPLETED` | Exact timers and task restoration after reboot |
| `REQUEST_INSTALL_PACKAGES` | Launch the system installer after downloading updates |
| `INTERNET` | Online content, metadata queries, and updates |

## Troubleshooting

| Problem | What to check |
| --- | --- |
| Missing download | Add the download folder to the library and refresh it. |
| Subtitle edits fail | Grant access to the entire folder. The provider must allow file creation and renaming. |
| Playback stops with the screen off | Check battery restrictions and background permissions. Verify the output device. |
| No progress sync | Check both LAN sync switches or write access to the selected WebDAV folder. |

For a bug report, include the app version, platform and steps to reproduce. Review the diagnostic report before sharing it. Never attach a backup. [GitHub Issues](https://github.com/NameIess-art/Doujin-Audio/issues)

## Development and releases

Flutter provides shared UI and business logic. Android playback uses Media3 / ExoPlayer; Windows uses media_kit / libmpv. Code is organized by responsibility:

| Path | Responsibility |
| --- | --- |
| `lib/app/` | Startup, dependency assembly, routing, global state, themes, and language |
| `lib/core/` | Persistence, platform gateways, shared media models, and reusable components |
| `lib/features/` | Library, Player, ASMR, Work Collection, Settings, and Data Support, separated into `domain` / `application` / `presentation` |
| `android/` | Playback service, channels, scanning, storage, metadata, subtitles, and updates |
| `windows/runner/desktop/` | Windows, tray, system media controls, subtitle overlays, and scheduled tasks |
| `test/`, `integration_test/` | Unit, widget, and platform integration tests |
| `tool/` | Validation, dependency preparation, builds, and installer scripts |

### Local verification

```powershell
flutter pub get
flutter analyze
flutter test --no-pub --coverage --concurrency=1
dart run tool/verify_coverage.dart
$tag = dart tool/verify_release.dart --print-tag
dart run tool/verify_release.dart --tag $tag
```

### Android Release builds

Configure `android/key.properties` and its keystore before building. Missing official signing information stops the build; it does not fall back to debug signing.

```powershell
flutter build apk --release --obfuscate --split-debug-info=build/app/outputs/symbols
flutter build apk --release --split-per-abi --target-platform android-arm,android-arm64,android-x64 --obfuscate --split-debug-info=build/app/outputs/symbols
```

### Windows builds

Install Flutter 3.41.6, Visual Studio's Desktop development with C++ workload, and the Windows SDK, then run:

```bat
tool\build_windows.bat
```

The unified script works from any working directory, downloads and verifies pinned versions of media tools and Inno Setup, then builds Release and outputs the installer and `.sha256` to `dist/windows/`. The installer includes required DLLs, Flutter assets, and media tools; copying only the main EXE is insufficient. Windows code signing is not configured by default.

Before running `flutter run -d windows` directly, run `tool\build_windows.bat -PrepareOnly` to prepare media tools. `-SkipBuild` only reuses an existing Release build and does not replace build verification. Debug and installed builds each maintain their own single instance, with debug scheduled tasks also isolated from the installed application.

### GitHub Release

Pull requests and tags run the Android app smoke test with prebuilt APKs and `flutter drive`. Tags also run native smoke tests. The Windows null-audio baseline skips hardware rendering. Verify the exact main commit before tagging.

[GitHub Actions](https://github.com/NameIess-art/Doujin-Audio/blob/main/.github/workflows/flutter.yml) runs static analysis, the full Flutter test suite, Android JVM tests, validation builds for both platforms, and official packaging. Official Releases include Android universal, arm64, armv7, and x64 APKs plus a Windows x64 installer. Each asset has a matching `.sha256` file.

Before creating a tag, ensure the version matches `pubspec.yaml` and wait for all main-branch CI checks to pass for the corresponding commit:

```powershell
$tag = dart tool/verify_release.dart --print-tag
dart run tool/verify_release.dart --tag $tag
```

The tag workflow builds Android assets with official signing keys, verifies signatures, ABIs, and checksums, and generates the Windows installer. Once all required checks and builds pass, the workflow creates a draft Release, verifies the complete set of assets, and publishes it. See the [current release notes](https://github.com/NameIess-art/Doujin-Audio/blob/main/release_notes.md) and [past releases](https://github.com/NameIess-art/Doujin-Audio/releases).

---

[Doujin Audio](https://github.com/NameIess-art/Doujin-Audio/wiki) · [GitHub Releases](https://github.com/NameIess-art/Doujin-Audio/releases) · [GitHub Issues](https://github.com/NameIess-art/Doujin-Audio/issues)
