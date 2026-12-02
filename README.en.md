<div align="center">

<h1>YaoPlayer <small>(formerly mpv-Yaozhi)</small></h1>

<p><a href="README.md" lang="zh-CN">简体中文</a> | <strong>English</strong></p>

<p>
  <a href="https://github.com/Yaozhil/mpv-Yaozhi/releases/latest"><img src="https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011-0078D4?logo=windows11&amp;logoColor=white" alt="Platform: Windows 10 / 11" height="20"></a>
  <a href="https://github.com/Yaozhil/mpv-Yaozhi/releases/latest"><img src="https://img.shields.io/badge/Architecture-x86--64-4C8BF5" alt="Architecture: x86-64" height="20"></a>
  <a href="https://github.com/mpv-player/mpv"><img src="https://img.shields.io/badge/mpv-Custom%20Build-691B9A?logo=mpv&amp;logoColor=white" alt="mpv: Custom Build" height="20"></a>
  <a href="#core-features"><img src="https://img.shields.io/badge/Core-Yaozhi%20Custom-7C3AED" alt="Core: Yaozhi Custom" height="20"></a>
  <a href="#sources-and-license"><img src="https://img.shields.io/badge/License-See%20details-2EA44F" alt="License: See details" height="20"></a>
</p>

### Make every playback worth looking forward to

**Dolby Vision / HDR · Blu-ray menus · Immersive audio · AI upscaling and frame interpolation**

A ready-to-use Windows media player with picture enhancement, immersive audio and straightforward controls for browsing everything from disc images to online series

<p>
  <a href="https://github.com/Yaozhil/mpv-Yaozhi/releases/latest"><img src="docs/images/download-player-en.svg" alt="Download YaoPlayer" width="200"></a> &nbsp;·&nbsp;
  <a href="https://github.com/Yaozhil/mpv-Yaozhi/releases/tag/mpv-Yaozhi-%E8%B6%85%E5%88%86%E8%A1%A5%E5%B8%A7%E5%AE%8C%E6%95%B4%E4%BE%9D%E8%B5%96%E5%8C%85"><img src="docs/images/download-visionpack-en.svg" alt="Download the complete upscaling and interpolation add-on" width="280"></a>
</p>

<br>

</div>

[![YaoPlayer in use with subtitles, danmaku and playback information](docs/images/yaoplayer-playback-hero.png)](https://yaozhil.github.io/mpv-Yaozhi/gallery/#yaoplayer-playback-hero)

<p align="center"><sub>Live playback</sub></p>

[![YaoPlayer main interface](docs/images/ui-annotated.png)](https://yaozhil.github.io/mpv-Yaozhi/gallery/#ui-annotated)

### Playback interface

[![YaoPlayer playback interface](docs/images/startup-format-badges-playback.png)](https://yaozhil.github.io/mpv-Yaozhi/gallery/#startup-format-badges-playback)

### YaoPlayer feature menu

[![YaoPlayer feature menu](docs/images/功能界面展示111.png)](https://yaozhil.github.io/mpv-Yaozhi/gallery/#player-menu)

<details>
<summary>View YaoPlayer Configuration Assistant 7.7</summary>

Use the assistant to configure window size, displays, GPUs and audio devices, or to migrate an older configuration. See the relevant release notes for the bundled assistant version

[![Configuration Assistant 7.7 with basic settings and the active configuration](docs/images/config-assistant-7.7.png)](https://yaozhil.github.io/mpv-Yaozhi/gallery/#config-assistant-7.7)

</details>

## Recent highlights

> The current public release, `1.1.3-1`, focuses on local and disc playback. Features marked `Beta` are currently available in the beta edition

**Picture quality and HDR**

- **CB1 Dolby Vision mapping (all GPU vendors supported)** `Beta` — Supports NVIDIA, AMD and Intel GPUs, automatically choosing HDR10 or SDR for the display while preserving shadow detail and highlights
- **HDR10 source output and SDR mapping** `Beta` — Windows HDR preserves the source PQ luminance and color gamut to reduce washed-out blacks and muted colors. SDR displays can switch instantly between four HDR-to-SDR presets

**Cloud drives and media libraries**

- **Quark / 115 QR sign-in and direct playback** `Beta` — Browse and play videos from cloud folders in the player, without importing them first
- **Media wall and automatic poster matching** `Beta` — Manage local, Quark and 115 media together, organize posters and series automatically, and correct matches manually
- **Emby media library** `Beta` — Browse posters and cinematic detail pages, pick episodes by season, and start or resume playback

**Online video and live TV**

- **IPTV live TV** — Save multiple channel sources, search by group, favorite channels, switch with the arrow keys or playback bar, and schedule channel-list updates
- **Bilibili series** — Add collections to the playlist automatically, show chapters on the seek bar, load subtitles automatically and keep the selected track when changing quality

## Emby media library (beta)

### Browse your library and start watching

Connect an existing Emby server and account to browse posters and detailed title pages, select an episode and resume playback in YaoPlayer

<p align="center">
  <a href="https://yaozhil.github.io/mpv-Yaozhi/gallery/#emby-home"><img src="docs/images/emby-cinema-home.png" alt="Emby home with a featured title, synopsis and library categories" width="960"></a>
</p>

<p align="center"><strong>Find something to watch right from Home</strong><br><sub>Featured titles · Library categories · Continue watching</sub></p>

<br>

<p align="center">
  <a href="https://yaozhil.github.io/mpv-Yaozhi/gallery/#emby-library"><img src="docs/images/emby-poster-library.png" alt="Emby series library showing posters, titles and categories" width="48%"></a>&nbsp;&nbsp;<a href="https://yaozhil.github.io/mpv-Yaozhi/gallery/#emby-details"><img src="docs/images/emby-cinema-details.png" alt="Emby series details with a synopsis, playback and season selection" width="48%"></a>
</p>

<p align="center">Poster browsing · Cinematic detail pages and episode selection</p>

- **Browse and filter** — Search by category and see the ratings, summaries and cast information supplied by your server
- **Pick up where you left off** — Resume playback, choose a season and switch between poster and numbered episode views. Jump to an episode or locate the current one
- **Choose a media version** — See the actual resolution, dynamic range and codec. The player remembers each series' audio and subtitle preferences
- **Save titles and browse music** — Emby favorites and the local watchlist are managed separately. The music library supports album browsing, track selection and continuous album playback

> Emby integration is in beta and requires your own server and account. Ratings, cast and available media depend on the server and account permissions

## Local and cloud media wall (beta)

Switch among local media, 115 Drive and Quark Drive. Once imported, titles can be browsed by poster or collection and resumed from the last playback position

[![Desktop media wall with local and cloud library tabs](docs/images/pro-media-wall.png)](https://yaozhil.github.io/mpv-Yaozhi/gallery/#pro-media-wall)

<p align="center"><sub>Desktop media wall showing the local library, with tabs for 115 and Quark</sub></p>

## AI upscaling and frame interpolation

Open `杳知 > 超分与补帧` in the player menu. Upscaling improves detail in low-resolution video and interpolation smooths motion. Both start off disabled, can be enabled independently and remember their settings. Automatic mode selects a method based on your GPU and source, and the menu shows which method is active

- **Upscaling** — SSim and FSRCNNX are the general-purpose choices. Anime4K, NNEDI3 and RAVU can be selected manually
- **AI interpolation** — RIFE v4.6 provides a Vulkan backend. Install the complete add-on to use the optional TensorRT FP16 backend on a compatible NVIDIA RTX GPU
- **Automatic fallback** — The player prioritizes interpolation at the source resolution and retains the existing upscaling quality. It falls back when real-time playback is unsustainable or requirements are unmet
- **4K smoothness mode** — Reduces workload to prioritize interpolation. The SDR path can use reduced-resolution processing. The HDR base path reduces only the motion-inference size and keeps the original frame and final output at source resolution
- **HDR processing** — HDR10 and HDR10+ can retain PQ, BT.2020 and per-frame information. HDR Vivid uses its existing handling by default. The beta offers opt-in interpolation via a standard HDR base path that retains 10-bit PQ and BT.2020 while omitting HDR Vivid-specific dynamic mapping
- **Format handling** — Dolby Vision, HLG, discs and variable-frame-rate playback retain their existing color pipeline and native frame pacing. Pause, seek and resume reuse the active filter graph where possible

[![RTX 5090 D v2 example with 4K input at 25 fps and output at 50 fps](docs/images/ai-interpolation-hdr-4k.png)](https://yaozhil.github.io/mpv-Yaozhi/gallery/#ai-interpolation-hdr-4k)

*Example with an RTX 5090 D v2, a 4K HDR source and RIFE TensorRT at 25 → 50 fps. See the player's stats for the active processing method and inference size. Performance varies by device and source*

[Download the complete upscaling and interpolation add-on](https://github.com/Yaozhil/mpv-Yaozhi/releases/tag/mpv-Yaozhi-%E8%B6%85%E5%88%86%E8%A1%A5%E5%B8%A7%E5%AE%8C%E6%95%B4%E4%BE%9D%E8%B5%96%E5%8C%85) for optional RTX 40 / 50 series TensorRT support. The main player package includes the general-purpose path for other GPUs

## Core features

| Area | Highlights |
| --- | --- |
| **Picture and discs** | HDR10 / HDR10+ / HLG / Dolby Vision including FEL, independent image-based subtitle brightness, and Blu-ray / DVD / ISO menus including HDMV and BD-J |
| **Immersive audio** | TrueHD / DTS-HD passthrough including Atmos / DTS:X, AV3A / Audio Vivid decoding and binaural rendering, and 5.1.4–9.1.6 PCM layouts |
| **Controls and network playback** | Customized uosc UI in Chinese and English, high-refresh danmaku, three subtitle search providers, Bilibili, YouTube, live streams, IPTV, AList, WebDAV and SMB |
| **Playback core and enhancements** | Maintained Windows x64 mpv build with D3D11 and `gpu-next`, FSRCNNX / SSim upscaling, and RIFE interpolation with optional TensorRT |

### Detailed specifications

| Category | Specifications |
| --- | --- |
| **Playback core** | Maintained Windows x86-64 mpv build with D3D11, `gpu-next`, Schannel / libcurl and custom patches |
| **Picture and decoding** | HDR10, HDR10+, HLG and Dolby Vision P5, P7 MEL/FEL, P8.1 and P8.4, plus HDR Vivid metadata detection. Video decoding covers H.264, HEVC, AV1, VVC/H.266, AVS2, AVS3 and animated WebP |
| **Image-based subtitles** | Separate handling for UHD HDR/DV embedded PGS and SDR image-based subtitles, with manual color overrides and independent brightness from 150 to 400 nits |
| **Disc navigation** | Local Blu-ray, DVD and compatible ISO images launch with navigation, including HDMV, BD-J Java menus and Chinese controls. Remote Blu-ray ISO uses main-title playback |
| **Immersive audio and passthrough** | AC-3, E-AC-3, TrueHD, DTS and DTS-HD HRA/MA passthrough, including Atmos / DTS:X in supported bitstreams. AV3A / Audio Vivid / AVS3 Audio decoding, binaural rendering for objects and HOA, 7.1.4 rendering for compatible content, and 5.1.4–9.1.6 PCM layouts. Output depends on hardware and drivers |
| **Upscaling and interpolation** | FSRCNNX, SSim and RIFE v4.6 Vulkan. Optional TensorRT FP16 on compatible NVIDIA GPUs, with automatic fallback under excessive load |
| **Network and controls** | YouTube, Bilibili videos and series, and Bilibili / Douyin / Douyu / Huya live streams. AList / OpenList, WebDAV, SMB, SFTP, HTTPS, direct playback from ZIP/RAR and multiple IPTV subscriptions. Three subtitle search providers, Bilibili platform subtitles, intro/outro markers, playback history and format badges |

## Blu-ray and DVD menus

Local Blu-ray folders, drives and ISO images enable disc navigation when playback starts. If First Play leads directly to the feature, the player requests the disc menu when appropriate. Java is bundled and requires no environment-variable setup

- Blu-ray HDMV and animated BD-J Java menus, plus DVD menus
- The `杳知 > 蓝光圆盘菜单` menu provides controls for the root menu, title menu, pop-up menu and previous level
- During the feature or a segment, press `Home` / `Ctrl+m` to return to the Blu-ray root menu, or `Ctrl+M` to toggle the pop-up menu
- Remote Blu-ray ISO images from AList / OpenList use main-title playback. Skipping the menu VM avoids additional random network reads and startup delays

<p align="center">
  <a href="https://yaozhil.github.io/mpv-Yaozhi/gallery/#bluray-menu-showcase-1"><img src="docs/images/bluray-menu-showcase-1.png" alt="Blu-ray disc menu in playback" width="960"></a>
</p>

### Another disc menu example

<p align="center">
  <a href="https://yaozhil.github.io/mpv-Yaozhi/gallery/#bluray-menu-showcase-2"><img src="docs/images/bluray-menu-showcase-2.png" alt="Another Blu-ray disc menu in playback" width="960"></a>
</p>

> The disc determines the menu's appearance, language, animations, pop-ups and available actions. Images with no authored menus play without a menu

## Playback format badges

Once picture metadata is available, the player briefly shows the detected video format and selected audio track within the picture's safe area. Badges refresh when tracks change. Encoded black-bar detection runs in the background and does not delay the first frame

- **Video** — Dolby Vision, HDR Vivid, HDR10+, HDR10, HLG and SDR
- **Audio** — Audio Vivid, Dolby Atmos, DTS:X, TrueHD, DTS-HD, AC-4, MPEG-H, DRA, APE, FLAC, PCM, AAC and others
- **Styles** — Color badges or transparent white icons
- **Menu** — `杳知 > 起播格式标签`

[![HDR Vivid and Audio Vivid startup badges](docs/images/startup-format-badges-vivid-dual.png)](https://yaozhil.github.io/mpv-Yaozhi/gallery/#startup-format-badges-vivid-dual)

[![Dolby Vision and Dolby Atmos startup badges](docs/images/startup-format-badges-opening.png)](https://yaozhil.github.io/mpv-Yaozhi/gallery/#startup-format-badges-opening)

### Format badge styles

[![Color format badges](docs/images/startup-format-badges-color-overview.png)](https://yaozhil.github.io/mpv-Yaozhi/gallery/#startup-format-badges-color-overview)

[![Transparent white format badges](docs/images/startup-format-badges-white-overview.png)](https://yaozhil.github.io/mpv-Yaozhi/gallery/#startup-format-badges-white-overview)

## Dolby Vision HDR and image-based subtitles

- The player decodes, reshapes and adapts Dolby Vision P5, P7 MEL/FEL, P8.1 and P8.4 for the display
- P7/FEL playback preserves the relationship between the base layer, enhancement layer and RPU. Fast, precise seeks filter damaged enhancement-layer recovery frames to avoid a brief visual artifact
- `gpu-next` distinguishes embedded UHD HDR/DV PGS from external or SDR image subtitles. Embedded PGS can follow HDR mapping, and the SDR path uses conservative SDR/sRGB processing
- `杳知 > HDR 图形字幕色彩与亮度` offers Auto, Follow Video and SDR/sRGB modes, with independent brightness options of 150, 203, 250, 300 and 400 nits
- Subtitle image settings apply only to image-based subtitles. Video, ASS/text subtitles and OSD color processing remain separate
- The recent development build offers Natural, Bright, Brighter and Original settings under `杳知 > HDR 输出与峰值亮度 > HDR→SDR 映射`. Bright is the initial default. Changes take effect immediately and preserve an existing valid setting

## Immersive and multichannel audio

### AV3A / Audio Vivid

- Supports standard multichannel, object and HOA content in AV3A (Audio Vivid / AVS3 Audio)
- Objects and HOA render to binaural stereo by default. Standard tracks keep their layout, and native output preserves the available transport PCM
- Recent builds add a manual **7.1.4 output (12 channels)** for standard beds and point objects, with support for content preselection. The output device must support and correctly map the layout. Unsupported spatial features are left unconverted
- The player decodes AV3A / Audio Vivid to PCM. S/PDIF passthrough is unavailable for this format

### PCM height channels

| Layout | Channel order |
| --- | --- |
| 5.1.4 (10ch) | `FL-FR-FC-LFE-SL-SR-TFL-TFR-TBL-TBR` |
| 7.1.4 (12ch) | `FL-FR-FC-LFE-BL-BR-SL-SR-TFL-TFR-TBL-TBR` |
| 9.1.4 (14ch) | `FL-FR-FC-LFE-BL-BR-SL-SR-TFL-TFR-TBL-TBR-TSL-TSR` |
| 9.1.6 (16ch) | `FL-FR-FC-LFE-BL-BR-SL-SR-TFL-TFR-TBL-TBR-TSL-TSR-WL-WR` |

The player passes named speaker layouts with matching Windows speaker masks so that height channels stay identified. Windows device access and physical channel routing have been verified for 5.1.4 and 7.1.4. Software channel order and PCM channel preservation have been verified for 9.1.4 and 9.1.6. Final speaker output depends on the sound hardware, driver, Windows audio interface, HDMI/eARC link and receiver

A recent development build can save a separate layout for each WASAPI or ASIO device under `音频 > 设备声道布局`, including physical output order and silent padding channels. Output depends on the playback core, track and device

### Audio passthrough

- Supports Dolby Digital, Dolby Digital Plus, Dolby TrueHD, DTS and DTS-HD HRA/MA
- Atmos can be carried in E-AC-3 or TrueHD and DTS:X in DTS-HD
- Four modes are available: all, Dolby only, DTS only and off
- If the device rejects the current bitstream, the player restores PCM to avoid subsequent silence or playback stalls
- **Menu** — `杳知 > 音频直通`

A separate experimental Atmos entry point provides software object-audio decoding and status display. It falls back to standard playback if its component is unavailable

## Phone home theater (beta)

Connect your phone and PC to the same local network to browse titles, control playback and send links. Browse from your phone while the video stays on the big screen

<p align="center"><strong>Watch on the big screen, control it from your phone</strong></p>

### Mobile poster walls

<p align="center">
  <a href="https://yaozhil.github.io/mpv-Yaozhi/gallery/#cinema-remote-film-wall"><img src="docs/images/cinema-remote-film-wall.png" alt="Movie poster wall on a phone" width="190"></a>
  <a href="https://yaozhil.github.io/mpv-Yaozhi/gallery/#cinema-remote-series-wall"><img src="docs/images/cinema-remote-series-wall.png" alt="Series poster wall with episode counts on a phone" width="190"></a>
  <a href="https://yaozhil.github.io/mpv-Yaozhi/gallery/#cinema-remote-local-wall"><img src="docs/images/cinema-remote-local-wall.png" alt="Local poster wall with categories on a phone" width="190"></a>
  <a href="https://yaozhil.github.io/mpv-Yaozhi/gallery/#cinema-remote-library-tabs"><img src="docs/images/cinema-remote-library-tabs.png" alt="Library groups on a phone" width="190"></a>
</p>

<p align="center">Movies · Series · Local library · Poster groups</p>

### Folders and recent playback

<p align="center">
  <a href="https://yaozhil.github.io/mpv-Yaozhi/gallery/#cinema-remote-folders"><img src="docs/images/cinema-remote-folders.png" alt="Browsing local series folders on a phone" width="240"></a>
  <a href="https://yaozhil.github.io/mpv-Yaozhi/gallery/#cinema-remote-sort"><img src="docs/images/cinema-remote-sort.png" alt="Sorting folders on a phone" width="240"></a>
  <a href="https://yaozhil.github.io/mpv-Yaozhi/gallery/#cinema-remote-recent"><img src="docs/images/cinema-remote-recent.png" alt="Recent playback on a phone" width="240"></a>
</p>

<p align="center">Local folders · Sorting · Recent playback</p>

Browse local and cloud folders, pause or seek the current video, and adjust volume, subtitles and audio tracks. Paste a supported shared video link to continue playback on the PC

## Playback controls and network features

- **Interface and playback info** — Switch the uosc player interface between Simplified Chinese and English. Emby and the phone remote currently use Chinese. The playback bar shows decoding, audio and video formats, bitrate and network status in real time. The recent development build adds one-click and automatic cache cleanup in the Tools menu
- **Danmaku and subtitles** — Search for and load Chinese danmaku, mark intros and outros, and skip marked sections automatically. Press `Ctrl+F` or right-click the subtitle button to search Assrt, Xunlei and Zimuku together
- **Online video and live streams** — Press `Ctrl+V` on the home screen to open Bilibili videos and series, YouTube videos, or live streams from Bilibili, Douyin, Douyu and Huya. Switch among available quality levels and sources. Live danmaku is available on Bilibili, Douyu and Huya. The recent development build supports Bilibili collections, multipart chapters and automatic loading of platform subtitles, with subtitle selection preserved when changing quality
- **IPTV** — Use online subscriptions or local M3U playlists. Save multiple channel sources, search by group, favorite channels, switch channels with the arrow keys or playback bar, use fallback streams and schedule updates
- **Cloud storage and previews** — AList / OpenList supports sorting, long paths and playing videos directly from ZIP or RAR archives. Seekable online videos and AList / OpenList / WebDAV media support seek-bar thumbnails
- **Music and playback history** — Music mode supports track repeat, playlist repeat, shuffle without repeats and playback while minimized. Recent playback keeps a history of local and cloud files

## Beta and public editions

<table>
  <thead>
    <tr><th scope="col" align="left">Feature</th><th scope="col" align="center" width="76">Beta</th><th scope="col" align="center" width="76">Public</th></tr>
  </thead>
  <tbody>
    <tr><td><strong>Local media, HDR / Dolby Vision and bitstream passthrough</strong></td><td align="center"><img src="docs/images/version-supported.png" alt="Supported" width="22" height="22"></td><td align="center"><img src="docs/images/version-supported.png" alt="Supported" width="22" height="22"></td></tr>
    <tr><td><strong>Blu-ray / DVD / ISO menus and high-refresh danmaku</strong></td><td align="center"><img src="docs/images/version-supported.png" alt="Supported" width="22" height="22"></td><td align="center"><img src="docs/images/version-supported.png" alt="Supported" width="22" height="22"></td></tr>
    <tr><td><strong>AList / OpenList / WebDAV, IPTV and Configuration Assistant</strong></td><td align="center"><img src="docs/images/version-supported.png" alt="Supported" width="22" height="22"></td><td align="center"><img src="docs/images/version-supported.png" alt="Supported" width="22" height="22"></td></tr>
    <tr><td><strong>Standard TV-led Dolby Vision (experimental)</strong></td><td align="center"><img src="docs/images/version-supported.png" alt="Supported" width="22" height="22"></td><td align="center"><img src="docs/images/version-supported.png" alt="Supported" width="22" height="22"></td></tr>
    <tr><td><strong>Quark / 115 QR sign-in and dual-cloud media wall</strong></td><td align="center"><img src="docs/images/version-supported.png" alt="Supported" width="22" height="22"></td><td align="center"><img src="docs/images/version-unsupported.png" alt="Not supported" width="22" height="22"></td></tr>
    <tr><td><strong>Local media wall and Emby library</strong></td><td align="center"><img src="docs/images/version-supported.png" alt="Supported" width="22" height="22"></td><td align="center"><img src="docs/images/version-unsupported.png" alt="Not supported" width="22" height="22"></td></tr>
    <tr><td><strong>Phone home theater and Trakt sync</strong></td><td align="center"><img src="docs/images/version-supported.png" alt="Supported" width="22" height="22"></td><td align="center"><img src="docs/images/version-unsupported.png" alt="Not supported" width="22" height="22"></td></tr>
    <tr><td><strong>CB1 Dolby Vision mapping (all GPU vendors supported)</strong></td><td align="center"><img src="docs/images/version-supported.png" alt="Supported" width="22" height="22"></td><td align="center"><img src="docs/images/version-unsupported.png" alt="Not supported" width="22" height="22"></td></tr>
  </tbody>
</table>

## Getting started

### System requirements

- Windows 10 or 11, 64-bit
- Direct3D 11-capable GPU and a current graphics driver
- HDR, bitstream passthrough and 5.1.4–9.1.6 output require corresponding display, sound hardware, Windows audio interface, HDMI/eARC or receiver support

### Installation

1. **Download** — Choose the installer or portable package. [Player downloads](https://github.com/Yaozhil/mpv-Yaozhi/releases/latest)
2. **Install or extract** — Run the installer, or fully extract the portable package to a writable folder
3. **Start watching** — Open YaoPlayer and drag a video into the window

**Optional setup** — Use Configuration Assistant to adjust settings and the file association tool to open videos by double-clicking. RTX 40 / 50 users can follow the complete add-on package guide to install TensorRT

> The player package includes mpv and the Java runtime required for Blu-ray BD-J menus

## Compatibility notes

| Feature | Support and requirements |
| :--- | :--- |
| **Dolby Vision** | By default, the player maps Dolby Vision to HDR10 or SDR. Experimental TV-led passthrough is off by default and requires a compatible NVIDIA GPU and a Dolby Vision TV that supports TV-led |
| **HDR Vivid** | Recognizes and labels HDR Vivid. Dedicated dynamic tone mapping and passthrough are currently unavailable |
| **Atmos / DTS:X** | Bitstream passthrough requires a compatible receiver or soundbar. Atmos object-audio software decoding is a separate experimental feature |
| **AV3A / multichannel PCM** | AV3A decodes to PCM. Object audio uses binaural output by default, with optional 7.1.4 for compatible content. Hardware output has been verified for 5.1.4 and 7.1.4. Software channel order has been verified for 9.1.4 and 9.1.6. Actual output depends on the device and driver |
| **Disc menus** | Local Blu-ray and DVD playback supports native menus. Remote Blu-ray ISO playback opens the main title only |
| **AI upscaling and frame interpolation** | Both are off by default and can be enabled separately, with automatic fallback under excessive load. Source resolution is preferred by default. 4K smoothness mode can lower inference resolution, and the HDR base path retains the original output size |
| **Emby / phone home theater** | Both are beta features. Emby requires your own server and account. The phone and PC must be on the same local network for home theater. The player supplies no media |

## Reporting issues

When opening an [issue](https://github.com/Yaozhil/mpv-Yaozhi/issues), include the following when relevant

- Windows version, GPU model and graphics driver version
- YaoPlayer version and whether you use the installer or portable package
- Audio device, connection type and Windows speaker layout
- File format, video and audio codecs, and steps to reproduce the issue
- Relevant excerpts from `portable_config/files/mpv.log`

Remove cloud account information, signed URLs, tokens and private file paths before sharing logs

**YaoPlayer QQ group: 1097387031**

## Support the project

If YaoPlayer improves your viewing experience, you are welcome to support the project. Contributions help keep it maintained and under active development

<p align="center">
  <a href="https://yaozhil.github.io/mpv-Yaozhi/gallery/#support"><img src="docs/images/赞赏码.png" alt="Support YaoPlayer" width="760"></a>
</p>

## Sources and license

YaoPlayer uses or draws on the following projects and community contributions

- [mpv-player/mpv](https://github.com/mpv-player/mpv)
- [dyphire/mpv-config](https://github.com/dyphire/mpv-config)
- [yosh-wang/mpv-stats.lua-zh-chinese-translation-](https://github.com/yosh-wang/mpv-stats.lua-zh-chinese-translation-)
- [yosh-wang/auto_bluray-ISO-](https://github.com/yosh-wang/auto_bluray-ISO-)
- uosc, FFmpeg, libplacebo, SDL2, libbluray and other open-source components credited in the project

Code and documentation independently authored by Yaozhi in this public repository are licensed under the [MIT License](https://github.com/Yaozhil/mpv-Yaozhi/blob/main/LICENSE.md) where explicitly covered by that license

## Trakt Attribution

YaoPlayer uses Trakt but is not endorsed or certified by Trakt

[Trakt integration privacy policy](PRIVACY.md)
