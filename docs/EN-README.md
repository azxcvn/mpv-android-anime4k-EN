# XiaoMiao Player - Local Anime Video Real-Time Super-Resolution Player

**[中文版本](README.md) | [English Version](README_EN.md)**

An Android local video player based on libmpv, featuring an open-source implementation of the Anime4K real-time super-resolution algorithm optimized for anime/animations/Bangumi video styles, significantly enhancing the viewing experience of low-resolution anime.

It also supports danmaku (bullet comments), subtitles, gesture controls, Bilibili Bangumi online playback, and more — and can also be used as a general-purpose local video player.

## Table of Contents

### Project Information
- [Disclaimer](#disclaimer) - Open source license and usage notes

### Getting Started
- [Quick Start](#quick-start) - Download and installation
- [Features](#features) - Core features overview
- [Screenshots](#screenshots) - App interface preview

### Technical
- [Technical Architecture](#technical-architecture) - Tech stack overview
- [Acknowledgments](#acknowledgments) - Open source project acknowledgments

### Privacy & Documentation
- [Privacy & Third-Party Services](#privacy--third-party-services) - Privacy policy and API notes
- [Technical Documentation](#technical-documentation) - Complete technical documentation index
- [Feedback & Suggestions](#feedback--suggestions) - Feedback channels

---

## Disclaimer

> [!IMPORTANT]
> This project complies with the [GPL-3.0-or-later](LICENSE) open source license and is free and open source.
>
> **Any form of redistribution must remain open source, comply with the same license, and retain the original author and copyright information.**

**This project is intended for learning technology and testing code. Do not abuse!**

We strongly oppose and do not condone any form of piracy, illegal redistribution, underground activities, or other unlawful uses or behaviors.

- Any consequences arising from the use of this project (including but not limited to illegal use, account restrictions, or other losses) shall be borne solely by the user and have nothing to do with [the author](https://github.com/azxcvn), who assumes no responsibility.
- This project is **open source and free**. The author has not derived any financial benefit from it.
- This project does not bypass authentication mechanisms, crack paid resources, or engage in other illegal activities.
- "哔哩哔哩" and "Bilibili" names, logos, and related graphics are registered trademarks or trademarks of Shanghai Hode Information Technology Co., Ltd.
- This project is an independent third-party tool and has no affiliation, cooperation, authorization, or endorsement relationship with Bilibili or its affiliated companies.
- Content obtained through this project belongs to the original rights holders. Please comply with relevant laws, regulations, and platform service agreements.
- If there is any infringement, please [contact](https://github.com/azxcvn) at any time for resolution.

---

## Quick Start

**Download**: [GitHub Releases](https://github.com/azxcvn/mpv-android-anime4k/releases)

> **System Requirements**: Android 12 (API 31) or above, 8GB+ RAM recommended

---

## Features

### Core Features

- **Video Playback**: Supports mainstream video formats (MP4, MKV, AVI, etc.)
- **Web Sniffing**: Built-in WebView for sniffing web videos and one-click playback
- **Bilibili Bangumi**: Supports login, online playback, and video/Bangumi downloads
- **WebDAV**: Connect to cloud servers and directly play online videos
- **Playlist**: Automatic scanning, sorting, and category management
- **Subtitles**: Embedded/external subtitles, auto-loading, style adjustment
- **Audio**: Multi-track switching, volume boost
- **Danmaku**: DanDanPlay matching, Bilibili danmaku download, style customization
- **Gesture Controls**: Brightness, volume, and progress adjustment with customization support
- **Super Resolution**: Anime4K real-time video super-resolution
- **Others**: Screenshot capture, playback progress memory

**Full feature details**: [Features Documentation](docs/features.md)

---

## Screenshots

### App Main Interface (Portrait)

| Home | Video List | Bangumi | Web Sniffing |
|---------|----------|----------|----------|
| <img src="docs/screenshots/APP首页.jpg" width="250"/> | <img src="docs/screenshots/视频列表页.jpg" width="250"/> | <img src="docs/screenshots/番剧解析页.jpg" width="250"/> | <img src="docs/screenshots/网页嗅探页.jpg" width="250"/> |

| WebDAV | MediaInfo | Settings | Theme |
|--------|-----------|------|------|
| <img src="docs/screenshots/webdav页.jpg" width="250"/> | <img src="docs/screenshots/mediainfo.jpg" width="250"/> | <img src="docs/screenshots/设置页.jpg" width="250"/> | <img src="docs/screenshots/主题调整页.jpg" width="250"/> |

### Player Interface (Landscape)

| Player Main | Danmaku System | Danmaku Settings | Gesture Controls |
|------------|----------|----------|----------|
| <img src="docs/screenshots/播放主界面.jpg" width="250"/> | <img src="docs/screenshots/弹幕系统.jpg" width="250"/> | <img src="docs/screenshots/弹幕设置页.jpg" width="250"/> | <img src="docs/screenshots/手势控制.jpg" width="250"/> |

| More Menu | Subtitle Settings | Resume Playback | Super Resolution |
|----------|----------|----------|----------|
| <img src="docs/screenshots/更多菜单页.jpg" width="250"/> | <img src="docs/screenshots/更多设置.jpg" width="250"/> | <img src="docs/screenshots/记忆播放.jpg" width="250"/> | <img src="docs/screenshots/超分功能页.jpg" width="250"/> |

---

## Technical Architecture

Semi-MVVM layered architecture based on the Manager pattern.

View the complete technical architecture documentation: [project_architecture.md](docs/project_architecture.md)

## Acknowledgments

This project would not exist without the contributions of the following open source projects and developers. Special thanks!

### Core Foundations

The following projects provide the core technical foundation for this application:

- **[mpv-player/mpv](https://github.com/mpv-player/mpv)**  
  The core foundation of this project — a powerful open source multimedia player library

- **[mpv-android/mpv-android](https://github.com/mpv-android/mpv-android)**  
  Android platform porting reference

- **[Riteshp2001/mpvlibAndroid](https://github.com/Riteshp2001/mpvlibAndroid)**  
  Provides ready-to-use precompiled libmpv library files

- **[bilibili/DanmakuFlameMaster](https://github.com/bilibili/DanmakuFlameMaster)**  
  Bilibili's open source Android danmaku engine — the core of this project's danmaku functionality

### Algorithms & Feature Implementations

The following projects provided important references for feature implementation:

- **[Riteshp2001/mpvRx](https://github.com/Riteshp2001/mpvRx)**  
  Referenced thumbnail preview algorithm (FastThumbnails), HDR color configuration, and many other excellent designs

- **[bloc97/Anime4K](https://github.com/bloc97/Anime4K)**  
  Real-time super-resolution algorithm, providing GLSL shader files

- **[marlboro-advance/mpvEx](https://github.com/marlboro-advance/mpvEx)**  
  Referenced swipe algorithms and other features

- **[abdallahmehiz/mpvKt](https://github.com/abdallahmehiz/mpvKt)**  
  Referenced gesture control, external subtitle import, and other implementations

- **[xyoye/DanDanPlayForAndroid](https://github.com/xyoye/DanDanPlayForAndroid)**  
  Referenced danmaku system architecture, WebDAV feature implementation, and many other features

- **[the1812/Bilibili-Evolved](https://github.com/the1812/Bilibili-Evolved)**  
  Referenced danmaku download concurrency optimization strategies and API calling methods

- **[btjawa/BiliTools](https://github.com/btjawa/BiliTools)**  
  Referenced implementation principles of Bilibili video/Bangumi downloads

- **[qiusunshine/hikerView](https://github.com/qiusunshine/hikerView)**  
  Referenced web video sniffing functionality and anti-sniffing algorithm logic

### API Services & Documentation

Thanks to the following projects for providing API services and technical documentation:

- **[DanDanPlay](https://www.dandanplay.com/)**  
  Provides danmaku matching API service, supporting intelligent matching and danmaku download for local videos

- **[wyziedevs/wyzie-subs](https://github.com/wyziedevs/wyzie-subs)**  
  Provides subtitle search API service, supporting online search and download of subtitle files for film and TV works

- **[SocialSisterYi/bilibili-API-collect](https://github.com/SocialSisterYi/bilibili-API-collect)**  
  Collected and organized Bilibili public APIs, providing valuable API reference documentation for this project

### Inspiration

- **[Predidit/Kazumi](https://github.com/Predidit/Kazumi)**  
  The initial inspiration and requirement source for this project

### Assets

- **App Icon**: Generated by AI
- **Player Control Icons**: From [Fluent UI System Icons](https://github.com/microsoft/fluentui-system-icons)
- **Other UI Icons**: Material Icons (provided by Google, under Apache License 2.0)

---

**Special thanks to all the open source projects and developers above for their selfless contributions!** Without their open source work, this project would not have been born.

---

## Privacy & Third-Party Services

### Privacy Policy

- No personal information is collected
- No data is uploaded to any server
- All features run locally on the device
- The project is fully open source and the code is auditable

### Third-Party APIs

Public API services from Bilibili and DanDanPlay are used for Bangumi playback and danmaku matching functionality.

Detailed API list: [Third-Party API Documentation](docs/third_party_api.md)

### Data Security

Login credentials are stored locally on the device using AES-256 encryption and are not uploaded to any server.

Detailed security notes: [Data Security Documentation](docs/data_security.md)

### Permission Notes

The app requests the following permissions:

- Storage permission (Manage all files): Read and save local video, subtitle, and danmaku files
- Network permission: Bilibili Bangumi online playback, danmaku download, video download (triggered by user action)

---

## Technical Documentation

- **[Project Architecture & Tech Stack](docs/project_architecture.md)** - Project architecture and tech stack overview
- **[Build Guide](docs/development_guide.md)** - Project build and DanDanPlay API configuration tutorial
- **[.nomedia Support](docs/nomedia_support.md)** - .nomedia file handling mechanism
- **[WebDAV Usage Guide](docs/webdav使用说明.md)** - WebDAV configuration and usage tutorial
- **[Third-Party API Usage](docs/third_party_api.md)** - Detailed list of third-party APIs used
- **[Data Security](docs/data_security.md)** - Data encryption and security mechanism notes
- **[Bilibili Login Mechanism](docs/bilibili_login.md)** - Bilibili login process and implementation principles
- **[Bilibili Bangumi Parsing](docs/bilibili_bangumi.md)** - Bangumi parsing and playback implementation
- **[Bilibili Danmaku Download](docs/bilibili_danmaku_download.md)** - Danmaku download algorithm and optimization strategies
- **[Bilibili Download Principles](docs/bilibili_download_principle.md)** - Video/Bangumi download implementation principles
- **[Bilibili Security Analysis](docs/bilibili_security_analysis.md)** - Anti-crawler and security mechanism analysis
- **[Device Info Detection](docs/device_info_detection.md)** - Device hardware detection principles and API reference

---

## Feedback & Suggestions

Encountered an issue or have improvement suggestions? Feel free to reach out through the following channels:

- **Feature Suggestions & Feedback**: [Submit an Issue](https://github.com/azxcvn/mpv-android-anime4k/issues)
- **Contact the Author**: [GitHub Profile](https://github.com/azxcvn)

---

**Last Updated:** 2026-07-10
