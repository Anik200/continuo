# Continuo User Manual

**Continuo** is a local music player for Android built for high-resolution audio playback, spatial formats, real-time Liquid Glass visuals, animated album artwork, word-synced lyrics, and deep visual customization.

| Detail | Value |
| :--- | :--- |
| App Name | Continuo |
| Version | `1.0.0` |
| Platform | Android 12 and newer (`arm64-v8a`) |

---

## Table of Contents

1. [Overview](#overview)
2. [Getting Started](#getting-started)
3. [Supported Formats and Tags](#supported-formats-and-tags)
4. [Navigation and Library](#navigation-and-library)
5. [Controls and Gestures](#controls-and-gestures)
6. [Motion Artwork](#motion-artwork)
7. [Lyrics and Lyric Sharing](#lyrics-and-lyric-sharing)
8. [Spatial Audio and Hardware Output](#spatial-audio-and-hardware-output)
9. [Vocal Separation](#vocal-separation)
10. [MusicBee `.asx` Support](#musicbee-asx-support)
11. [Artist Pages and Multi-Disc Albums](#artist-pages-and-multi-disc-albums)
12. [Settings Reference and Defaults](#settings-reference-and-defaults)
13. [Backing Up and Sharing Settings](#backing-up-and-sharing-settings)
14. [Last.fm Scrobbling](#lastfm-scrobbling)
15. [Troubleshooting](#troubleshooting)
16. [Credits and Community](#credits-and-community)

---

## Overview

Continuo is a folder-first, offline-capable local music player. It does not automatically scan your phone unless you add a music folder or turn on optional MediaStore fallback.

Highlights:

- **High-resolution and spatial audio**: Lossless playback for FLAC, ALAC, WAV, and AIFF, lossy formats including M4A, MP3, OGG, Opus, AAC, and MKA, plus Dolby Atmos and Sony 360 Reality Audio.
- **Hardware output control**: Live DAC, Bluetooth codec, and speaker readout with toggleable USB Exclusive mode and shared mode for external EQ apps.
- **Word-synced fluid lyrics**: Local `.ttml` and `.lrc` support with smooth syllable-level animation, background voices, translations, romanization/pronunciation, songwriter credits, and lyric card sharing.
- **Liquid Glass interface**: Real-time refraction, subtle chromatic edges, rim highlights, progressive top blur, plain blur fallback, and Dark, System, and Light themes.
- **High-resolution artwork**: Full-detail embedded album art, folder covers, animated `.mp4` motion artwork, and artist portraits with hero wordmark logos.

---

## Getting Started

1. Install and open **Continuo**.
2. Allow audio and notification permissions when prompted.
3. Go to **Settings > Library & Media** and tap **Add Folder** to pick your music folder (for example, `Music` or `Download/musik`).
4. For the fastest scanning and full access to sidecar lyrics and `.asx` files, allow **All files access** when prompted under **Settings > Lyrics**.
   - Even without All files access, Continuo still reads `.asx`, `.ttml`, and `.lrc` files inside folders you added.
5. Watch scan progress directly on the Home screen circular progress indicator or on the **Rescan** button inside **Settings > Library & Media**.
6. Whenever you edit file tags (title, artist, album, comment, disc number, static artwork, motion artwork, or lyrics), tap **Rescan** in **Settings > Library & Media** to refresh your library.

---

## Supported Formats and Tags

### Audio Formats

| Category | Supported Extensions |
| :--- | :--- |
| Lossless | `.flac`, `.alac`, `.wav`, `.aiff` |
| Compressed / Container | `.m4a`, `.mp3`, `.ogg`, `.opus`, `.aac`, `.mka` |
| Spatial / Surround | Dolby Atmos (`.m4a`, `.ec3`, `.eac3`, `.thd`, and multi-channel or Atmos-tagged `.flac`), Sony 360 Reality Audio (`.m4a`) |
| MusicBee Redirect / Playlist | `.asx` |

### Embedded Tags Recognized

Continuo automatically reads and displays:

- Title, artist, album artist, album, genre, year, track number, and disc number.
- Song comments (shown in **Songs**, **Top Songs**, and **Album** track lists).
- Explicit ratings and titles.
- Release date and copyright information for album footers.
- Spatial audio markers (Dolby Atmos and 360 Reality Audio) from file metadata, names, folders, or comments.

### Folder Cover Artwork Names

If a folder contains any of the following image files (case-insensitive), Continuo uses it as album artwork:

`cover.jpg`, `cover.jpeg`, `cover.png`, `folder.jpg`, `folder.jpeg`, `folder.png`, `album.jpg`, `album.png`, `front.jpg`, `front.png`, `artwork.jpg`, `artwork.png`.

Embedded album art is automatically displayed at high resolution on the Now Playing screen without overwriting folder covers.

---

## Navigation and Library

### Bottom Navigation Tabs

| Tab | Description |
| :--- | :--- |
| **Home** | Recently played tracks, quick access shelves, and scan progress indicator. |
| **New** | Recently added albums and songs. |
| **Albums** | Full album grid with sorting (Title, Artist, Year, Recently Added) and zoom transitions. |
| **Library** | Browsing hub for all library categories. |
| **Search** | Fast search across songs, artists, and albums with recent searches. |

### Library Categories

- **Playlists**: Your custom playlists and imported multi-entry `.asx` playlists. Includes a pinned **New Playlist** button at the top. Playlists without a custom cover automatically display a 2x2 collage of the first four distinct albums.
- **Artists**: Browse all artists with portrait banners, hero wordmark logos, and full discographies.
- **Albums**: Albums grouped accurately by file metadata. A folder name is only used as the album name if the folder contains a matching motion `.mp4`.
- **Songs**: Complete song list sortable by Title, Artist, Album, Recently Added, or Duration.
- **Favorites**: Your starred tracks.
- **Genres**: Tracks grouped by genre.
- **Folders**: Folder-by-folder browser mirroring your storage layout.
- **Files**: Summary of your library grouped by audio format and sample rate (for example, 44.1 kHz FLAC, 48 kHz FLAC, 96 kHz FLAC, M4A, MP3).

---

## Controls and Gestures

### Track Lists

- **Tap a song**: Plays immediately and queues the rest of the current list or album.
- **Tap the song duration** (right side of a track row): Opens the track menu (Play Next, Add to Queue, Add to Playlist, Favorite, View Credits, and more).
- **Swipe a song**: Quickly adds it to the queue.
- **Now playing indicator**: The active track displays an animated 4-bar equalizer icon synced to your accent color. When paused, the bars settle cleanly at the baseline.
- **Comments and featured artists**:
  - **Songs** and **Top Songs** show `Artist · Album · Comment` when a comment tag is present.
  - **Album** pages show featured, collaborating, or differing track artists below the title (plus `· Comment` when present).

### Playlists

- **Create a playlist**: Tap the pinned **New Playlist** button in **Library > Playlists**.
- **Customize a playlist**: Press and hold any playlist (in the list or on its page) to **Rename**, **Set Image**, **Use Collage**, or **Delete**.

### Album Pages

- Dynamic color backdrop extracted from the album artwork.
- **Shuffle**, **Play**, and **+** (Add Album to Queue) buttons.
- Automatic **Disc 1**, **Disc 2**, ... headers for multi-disc albums.
- Release date, song count, total duration, and copyright details at the bottom.
- Smooth spring-zoom animation when pulling down from the top.

### Now Playing Screen

- **Open / Close**: Gentle transition from the miniplayer for both static square covers and animated artwork.
- **Scrolling titles**: Long song titles and artist names smoothly scroll with feathered left and right fades on Now Playing and in the Lyrics/Queue header. When switching between artwork and lyrics, scrolling resets cleanly.
- **Keep screen awake**: The screen stays on automatically while Now Playing is open.
- **Top grabber bar**: Optional translucent white pill near the top edge; can be hidden or moved vertically (`-100 dp` to `500 dp`) in Settings.
- **Volume slider**: Optional on-screen volume bar that adjusts volume in real time as you drag.
- **Bottom buttons**: **Lyrics**, **Devices**, and **Queue** (resizable in Settings).
- **View Credits**: Opens from the track menu, adapts to Dark/Light mode, and displays file type, file size, lyric file type, and whether lyrics are word-synced or line-synced.

### Devices Button and DAC Menu

- **Tap Devices**: Opens the standard audio output picker.
- **Press and hold Devices**: Opens the **DAC & Output** menu showing:
  - Connected device status and name (USB DAC, Bluetooth device, or phone speaker).
  - Output sample rate (Hz), bitrate, and estimated latency.
  - Active Bluetooth codec (such as LDAC or other codecs) when using Bluetooth.
  - Current **USB Exclusive** status and a quick Liquid Glass toggle to turn it on or off.

---

## Motion Artwork

Continuo supports looping `.mp4` motion artwork on Now Playing and album views.

Place an `.mp4` file inside the album folder (or parent folder) using any of these names (case-insensitive):

1. `motion.mp4`
2. `<foldername>.mp4` (matching the album folder name)
3. A filename matching the album title (exact or partial match)
4. A close name match overlapping most words in the album/folder title
5. A single `.mp4` file inside a dedicated album folder

Motion artwork works on both internal storage and SD cards. Tap **Rescan** after adding or replacing a motion `.mp4`.

---

## Lyrics and Lyric Sharing

Continuo reads **local** `.ttml` and `.lrc` lyric files stored next to your audio files (and embedded lyrics where available). It never downloads lyrics automatically.

### Automatic Updates

If you add, edit, or replace a `.ttml` or `.lrc` file next to a song, replaying that song automatically loads the updated file without needing a rescan. Word-synced `.ttml` files are preferred when both `.ttml` and `.lrc` exist.

### Lyric Display Features

- **Word-synced (`.ttml`)**: Smooth wave-staggered syllable lift, gentle arch motion, smooth vector scaling for glow and grow effects, and an optional toggle to disable the subtle shake.
- **Line-synced (`.lrc`)**: Clean active-line highlighting and smooth scrolling without horizontal clipping.
- **Background voices**: Sublyrics stay collapsed when inactive and expand only while being sung.
- **Translations and pronunciation**:
  - Sublyric translations appear cleanly beneath their sublyric line in smaller dimmed text without brackets.
  - Romanization/pronunciation lines beneath lyrics are shown only for non-word-synced files.
- **Songwriter credits**: Appears at the bottom of the lyrics view with **Written by:** in bold and names in regular weight.
- **Sync offset**: Fine-tune lyric timing in `100 ms` steps under **Settings > Lyrics**.

### Sharing Lyrics

1. Open the **Lyrics** view on Now Playing.
2. **Press and hold** any lyric line (or tap **Share Lyrics** from the menu) to enter selection mode.
3. Tap one or more lines to include. The screen and generated card use the current Now Playing background and follow Dark/Light mode.
4. Tap **Share** to send or save an image featuring the background, your selected lyric lines, album thumbnail, song title, and artist name.

---

## Spatial Audio and Hardware Output

### Dolby Atmos

- Plays Dolby Atmos files smoothly even on devices without built-in Atmos support.
- Recognizes Atmos `.m4a`, `.ec3`, `.eac3`, `.thd`, and multi-channel or Atmos-tagged `.flac` files.
- Displays the **Dolby Atmos** badge and transparent monochrome icon in place of the Lossless tag.

### Sony 360 Reality Audio

- Plays MPEG-H 360 Reality Audio `.m4a` files seamlessly.
- Displays the **360 Reality** badge with a transparent white icon matching the Lossless tag style.

### USB Exclusive Mode

- **On**: Requests bit-perfect USB output on supported Android 14+ DAC setups. External equalizer apps cannot process audio while active.
- **Off (default)**: Uses the shared Android mixer so external EQ apps (such as Poweramp EQ, Wavelet, or JamesDSP) can process playback.

---

## Vocal Separation

Continuo includes built-in, on-device vocal separation accessible from the Now Playing lyrics screen.

- Blend between vocal and instrumental levels directly during playback.
- Runs completely offline.
- Switching vocal separation on or off or changing tracks keeps lyrics synchronized.

---

## MusicBee `.asx` Support

Continuo supports MusicBee / Windows Media `.asx` files in two modes:

- **Single-entry `.asx` (virtual track)**: Lets you keep one master audio file on disk while listing a virtual copy inside another album folder with its own metadata, cover art, motion artwork, and lyrics. Also supports HTTP/HTTPS stream links.
- **Multi-entry `.asx` (playlist)**: Imports playlists automatically, resolving relative, absolute, Windows-style, and filename-matched track paths.

Additional details:

- Supports UTF-8 and UTF-16 `.asx` files.
- Displays the live **.asx Files** count in **Settings > Library & Media** right below the scanner controls.
- Automatically avoids double-counting across overlapping folders.

---

## Artist Pages and Multi-Disc Albums

### Artist Pages

- Automatically fetches artist portraits, hero wordmark logos, and matching theme colors (individually when viewing an artist or in bulk from **Settings > Library & Media**).
- Download progress is shown in Settings.
- Displays a crisp drop shadow behind artist text whenever no hero wordmark logo is available.
- Press and hold any artist banner to choose a custom local image.
- Progressive radial backdrop blur intensifies smoothly as you scroll.

### Multi-Disc Albums

- Reads disc numbers automatically from file tags (`DISCNUMBER`, `TPOS`, `disk`, and MediaStore disc info) as well as subfolder names like `Disc 1`, `Disc 2`, `CD 1`, and `CD 2`.
- Albums with multiple discs display muted **`Disc 1`**, **`Disc 2`**, ... headers aligned cleanly with track numbers.
- Playing through a multi-disc album continues seamlessly across discs.
- Tap **Rescan** once to populate disc numbers for previously scanned albums.

---

## Settings Reference and Defaults

### Appearance

| Setting | Options / Default |
| :--- | :--- |
| Theme | `Dark` \| `System` \| `Light` (`System` follows your phone theme live) |
| Fullscreen (Hide Status Bar) | Toggle (default: off) |
| Accent Color | 8 presets (default: `#FA2D48`) plus custom color wheel |

### Library & Media

| Setting | Description |
| :--- | :--- |
| Add Folder / Remove Folder | Choose which folders Continuo scans |
| Rescan | Performs a full refresh of tags, artwork, motion artwork, disc numbers, `.asx` files, and lyrics |
| `.asx Files` | Displays the count of detected `.asx` files |
| MediaStore Fallback | Toggle (default: off) |
| Artist Images & Hero Logos | Bulk download artist portraits, wordmark logos, and theme colors |

### Audio Output

| Setting | Description |
| :--- | :--- |
| USB Exclusive Mode | Toggle (default: off) for bit-perfect USB DAC vs shared mixer (external EQ) |
| Output Details | Displays active output name, USB Exclusive status, Bluetooth codec or format, sample rate, and latency |

### Liquid Glass & Blur

| Setting | Default | Range |
| :--- | :--- | :--- |
| Disable Liquid Glass | Off | Toggle |
| Blur Behind Album Card | On | Toggle |
| Plain Blur (when Glass is disabled) | Off | Toggle |
| Plain Blur Strength | `16 dp` | `2..32 dp` |
| Glass Blur | `1.5 dp` | `0..28 dp` |
| Surface Opacity | `0.02` | `0..0.85` |
| Rim Alpha | `0.52` | `0..1.0` |
| Rim Width | `0.78 dp` | `0.25..2.5 dp` |
| Refraction Height | `22 dp` | `0..32 dp` |
| Refraction Amount | `32 dp` | `0..48 dp` |
| Depth Effect | On | Toggle |
| Chromatic Aberration | On | Toggle |
| Vibrancy | On | Toggle |
| Menu Opacity | `26%` | `0..95%` |
| Navbar Opacity | `27%` | `0..95%` |
| Miniplayer Opacity | `27%` | `0..95%` |
| Top Blur Height | `32 dp` | `32..180 dp` |
| Top Blur Amount | `10 dp` | `0..36 dp` |

### Now Playing

| Setting | Default | Range |
| :--- | :--- | :--- |
| Lyrics Header Top Gap | `39 dp` | `0..72 dp` |
| Header Thumbnail Size | `68 dp` | `40..112 dp` |
| Header Thumbnail Corners | `6 dp` | `0..56 dp` |
| Skip Button Size | `56` | `1..200` |
| Play Button Size | `39` | `1..160` |
| Bottom Buttons Size | `21` | `12..36` |
| Show Volume Bar | Off | Toggle |
| Hide Lossless Tag | On | Toggle |
| Show Top Grabber Bar | On | Toggle |
| Top Grabber Height | `16 dp` | `-100..500 dp` |
| Animated Glow | On | Toggle |
| Beat Pulse | Off | Toggle |
| Mesh Pinch Warp | On | Toggle |
| Random Motion Drift | On | Toggle |
| Glow Blur | `65` | `0..300` |
| Saturation | `2.02x` | `0.5..3.5x` |
| Brightness | `103%` | `25..200%` |
| Opacity | `100%` | `25..100%` |
| Motion Speed | `112%` | `0..300%` |
| Dark Floor | `0.01` | `0.0..0.40` |

### Lyrics

| Setting | Default | Range |
| :--- | :--- | :--- |
| Sync Offset | `0 ms` | Step `-100 / +100 ms` |
| Fluid Spring Cascade | On | Toggle |
| Blur Inactive Lyrics (Progressive) | Off | Toggle |
| Glow & Grow Shake | On | Toggle |
| Show Pronunciation (Ruby) | On | Toggle |
| Show Translation | On | Toggle |
| Top Gap (Header Offset) | `56 dp` | `16..140 dp` |
| Lyric Font Scale | `110%` | `70..150%` |
| Line Spacing (Gap) | `25 dp` | `4..36 dp` |
| Inactive Lyric Opacity | `16%` | `4..60%` |
| Highlight Fade Length | `3.10` | `0.1..10.0` |
| Snap Speed Multiplier | `2.50x` | `0.5..3.0x` |
| Stretch Glow | `8.2` | `0.0..30.0` |
| Glow Opacity | `28%` | `0..100%` |
| Glow Radius Scale | `1.49x` | `0.0..5.0x` |
| Grow / Spread Scale | `0.94x` | `0.0..3.0x` |

### Typography

- Select custom **Regular** and **Bold** `.otf` or `.ttf` font files (for example, SF Pro). UI text uses Regular/Medium; lyrics use Bold.
- Includes a one-tap reset back to the system font.

---

## Backing Up and Sharing Settings

Open **Settings > Backup & Config** to save or transfer your setup:

- **Export Settings**: Choose a filename and save your settings to a folder as `<filename>-continuo-conf.xml`.
- **Share Settings**: Share `<filename>-continuo-conf.xml` directly through the Android share sheet.
- **Import Settings**: Load a saved `.xml` configuration file and apply it immediately.

Personal library data (selected folders, playlists, play history, favorites, hidden tracks, and Last.fm login) is excluded from exported configuration files.

---

## Last.fm Scrobbling

Open **Settings > Services > Last.fm Scrobbler** to connect your account:

- Shows live connection status (`@username` or `Disconnected`).
- Displays the count of offline scrobbles queued to sync automatically when back online.

---

## Troubleshooting

- **`.asx`, `.ttml`, or `.lrc` files are not detected**: Ensure the music folder is added in **Settings > Library & Media**, allow **All files access** under **Settings > Lyrics**, and tap **Rescan**.
- **Updated tags or disc numbers do not appear**: Tap **Rescan** in **Settings > Library & Media** to re-read tags, artwork, and disc numbers from disk.
- **External EQ app is not working**: Press and hold the **Devices** button on Now Playing (or open **Settings > Audio Output**) and turn **USB Exclusive** off.
- **UI feels heavy on older phones**: Open **Settings > Liquid Glass & Blur**, turn on **Disable Liquid Glass** (and optionally **Plain Blur**), or turn off **Blur Inactive Lyrics** in **Settings > Lyrics**.
- **Motion artwork does not appear**: Confirm the `.mp4` is inside the album folder and named `motion.mp4`, `<foldername>.mp4`, or matches the album title, then tap **Rescan**.

---

## Credits and Community

- **Creator**: myhem (`8uys` on Discord)
- **Contributor**: cheeriothecat_
- **Early Testers and Bug reporters**: wynnel, Zayan, cheeriothecat_, RewindRecordsY2K
- **Community**: [Join Telegram](https://t.me/mldlapp/562)
