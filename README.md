# hi-classic
嗨古典 Android APP - 中国古典音乐电台/资讯产品
# 嗨古典 Android APP

![hi-classic](https://github.com/fineyear516-lgtm/hi-classic/blob/main/hero.png)
We play the classic only. —— 只播经典。
一个中文优先、可续播、可纯听的古典音乐电台 / 资讯应用，同时提供原生 Android APP 与网页 PWA 两种形态。
A Chinese-first classical music radio & news app with resume playback and a pure-listening mode — available as both a native Android app and a web PWA.
Android
Version
APK Size
Built with love
📖 关于 / About
中文：嗨古典聚焦中文古典音乐，把「电台、播客、资讯、纯听」整合进一个流畅的播放器。它以中文古典内容优先，首次打开默认调谐到经典 947，并会记住你上次没听完的电台或节目，下次打开自动续播。网页版与 APP 版数据互通，随身续听。
English: Hi Classical puts Chinese classical music first. It brings radio, podcasts, news and pure listening into one smooth player. It prioritizes Chinese classical content, tunes to Classic 947 on first launch, and remembers the station or episode you did not finish — resuming automatically next time. The web PWA and the native app share the same data, so you can pick up where you left off on any device.
✨ 功能亮点 / Features
功能 / Feature
说明 / Description
🔄 续播播放 / Resume playback
打开 APP 自动接着上次没听完的台或节目。Auto-resumes the last unfinished station or episode.
📻 首启默认 947 / Default to Classic 947
第一次打开默认调谐到经典 947。First launch tunes to Classic 947 (Shanghai).
🈶 中文优先 / Chinese-first
播客与电台中文古典内容优先展示。Chinese classical podcasts and streams are prioritized.
🎵 古典随心听 / Classical Random Listening
「只想听音乐」轻量模式（升级自“静享纯听”）。A lightweight "just play music" mode.
🎉 现场 Banner / Live banners
中国现场（上海大歌剧院）与欧洲现场（维也纳）。China (Shanghai Grand Theatre) & Europe (Vienna) live banners.
🅾️ 947 镂空台标 / Hollow 947 logo
发现页右上角为镂空 947 台标。Hollowed-out 947 logo on the discovery page.
🖼️ 图片统一 / Unified artwork
古典音乐流卡片尺寸统一，视觉更整齐。Consistent artwork sizing for classical stream cards.
🎨 作曲家页 / Composer pages
巴赫 / 贝多芬 / 莫扎特只关联对应流。Bach / Beethoven / Mozart map only to their own streams.
📰 资讯实时更新 / Live news
RSS 抓取合法新闻源，含公众号原文与真实配图。Real news feeds with original articles and real thumbnails.
🈶 中译字幕 / Chinese subtitles
部分节目提供中译标签与字幕。Chinese-tagged episodes and subtitles for selected shows.
🚀 快速开始 / Quick Start
下载 / Download
- APK 直连 / Direct APK: 下载嗨古典 v1.4.4
- 官方网站 / Official site: https://serene-classics-download.app.workbuddy.host/?sharecode=WDSO6VYZ4I
- 网页版 / Web PWA: https://serene-classics-download.app.workbuddy.host/radio/?sharecode=WDSO6VYZ4I
安装 / Installation
1. 把 hi-classic-v144.apk 传到 Android 手机。Copy hi-classic-v144.apk to your Android phone.
2. 打开文件；如有提示，允许「安装未知应用」（设置 → 安全 → 安装未知应用）。Open the file and allow "Install unknown apps" if prompted.
3. 点击安装，完成后启动嗨古典即可收听。Tap Install, then launch Hi Classical.
⚠️ 升级提示 / Upgrading: 请直接覆盖安装新版，不要先卸载，以免丢失本地数据。Install the new APK directly over the old one — do not uninstall first, or you may lose local data.
📱 使用指南 / Usage Guide
- 续播 / Resume: 再次打开会自动接上次没听完的电台或节目。Reopening the app resumes your last unfinished station or episode.
- 电台 / Radio: 首页热门名台与现场 Banner 可直接播放；浏览页支持搜索与分类。Play curated stations and live banners from the home page; browse and search on the discovery page.
- 播客 / Podcasts: 中文古典节目优先，单集支持播放与中译标签。Chinese classical shows come first, with per-episode playback and Chinese subtitles.
- 古典随心听 / Random Listening: 曲库里的纯听模式，点开就能听，无需选择。A pure-listening mode in the library — tap once and music plays.
- 更新 / Updates: 在设置里检查更新，可自动获取最新版本。Check for updates in Settings to fetch the latest build.
🏗️ 技术架构 / Tech Stack
- 前端 / Frontend: 原生 JavaScript + HTML + CSS，无框架载入。Vanilla JavaScript, HTML and CSS — no framework overhead.
- 原生包装 / Native shell: Capacitor + Android WebView。Capacitor with Android WebView.
- 音频 / Audio: HLS 流媒体播放，支持断点续播。HLS streaming with seek/resume support.
- 资讯 / News: RSS 抓取与配图识别，本地快照与线上同步。RSS fetching, image extraction, local snapshots synced with the cloud.
- PWA: Service Worker 缓存 + Web App Manifest，可添加到桌面。Service Worker caching + Web App Manifest, installable to home screen.
📁 项目结构 / Project Structure
hi-classic/
├── README.md              # 本文档 / This document
├── assets/
│   └── hero.png           # 页首海报 / Hero banner
├── hi-classic-v144.apk     # v1.4.4 安装包（附在 Release 上）/ APK attached to Release
└── (Releases)             # 历史版本 / Historical builds
📜 版本说明 / Version Information
版本 / Version
内部号 / Build
状态 / Status
v1.4.4
144
最新版 / Latest
历史版本请访问 Releases 页面。Historical builds are available on the Releases page.
❓ 常见问题 / FAQ
Q: 安装时提示“未知来源”怎么办？
A: 在设置 → 安全 → 安装未知应用中允许即可。Go to Settings → Security → Install unknown apps and allow the installer.
Q: 为什么打开 APP 没有声音？
A: 部分电台需要网络连接，请确认 Wi-Fi 或数据已开启。Some streams need internet access — check your Wi-Fi or mobile data.
Q: 更新会丢失收藏吗？
A: 直接覆盖安装不会丢失本地收藏，卸载后重装才会。Direct over-the-top updates keep your favorites; uninstalling first will erase them.
Q: 网页版和 APP 版数据通吗？
A: 通。两者共享相同的电台与内容数据。Yes — both share the same station and content data.
🐛 反馈与支持 / Feedback & Support
- GitHub Issues: https://github.com/fineyear/hi-classic/issues
- 邮箱 / Email: 410948692@qq.com
- 在线反馈 / Web feedback: https://serene-classics-download.app.workbuddy.host/feedback
- 官方网站 / Official site: https://serene-classics-download.app.workbuddy.host/?sharecode=WDSO6VYZ4I
发现 Bug 或有功能建议，欢迎通过以上方式联系。Bug reports and feature requests are welcome via any of the channels above.
⚠️ 免责声明 / Disclaimer
本应用中的新闻与播客内容来源于公开 RSS 源，版权归原作者所有。本包仅供个人非商业学习交流使用。如有版权问题，请通过上方邮箱联系，我们将及时处理。
News and podcast content in this app comes from public RSS feeds; all rights remain with their respective owners. This build is for personal, non-commercial use only. For copyright concerns, please contact the email above and we will respond promptly.
👉 作者 / Author
fineyear · 410948692@qq.com
Built with love for classical music lovers / 用爱为古典音乐爱好者构建。
We play the classic only. — 只播经典。
