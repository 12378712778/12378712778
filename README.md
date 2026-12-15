# Hi there 👋

Building free, ad-free open-source Android / Kotlin media & privacy tools:

- **[VidSave](https://github.com/12378712778/VidSave)** (`GPL-3.0`) — Free, ad-free open-source Android video downloader, M3U8 downloader & WebView video sniffer (1DM open-source alternative). Powered by `yt-dlp` (YouTube, X / Twitter & 1,800+ sites), FFmpeg lossless M3U8 to MP4 remux, multi-thread background 403 self-healing resume, and a Fail-Closed AES-256-GCM encrypted private video vault. ([Website](https://12378712778.github.io/VidSave/) · [Latest APK](https://github.com/12378712778/VidSave/releases/latest) · [Obtainium](https://apps.obtainium.imranr.dev/redirect?r=obtainium://app/%7B%22id%22%3A%22com.vidsave.app%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2F12378712778%2FVidSave%22%2C%22author%22%3A%2212378712778%22%2C%22name%22%3A%22VidSave%22%7D))
- **[SubNova-Android](https://github.com/12378712778/SubNova-Android)** (`MIT` code · `CC-BY-NC-SA-4.0` models) — Pure-offline Japanese → Chinese bilingual subtitles for Android. **Zero `INTERNET` permission**: SenseVoice-Small int8 ASR + Silero VAD + Sakura-1.5B Q4_K_M (sherpa-onnx + llama.cpp / KleidiAI) all ship inside the APK, so audio and video never leave the device. Real-time floating subtitles, offline GPU hardsub export for 1.5GB+ videos (Media3 1.5.1), and `.srt` export. ([Website](https://12378712778.github.io/SubNova-Android/) · [Signed Lite-Compat APK — 1.34 GiB, ARMv8.2+](https://github.com/12378712778/SubNova-Android/releases/download/v10.0.0/SubNova-v10.0-lite-compat.apk) · [Latest Release](https://github.com/12378712778/SubNova-Android/releases/latest) · [Obtainium](https://apps.obtainium.imranr.dev/redirect?r=obtainium://app/%7B%22id%22%3A%22com.subnova.app%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2F12378712778%2FSubNova-Android%22%2C%22author%22%3A%2212378712778%22%2C%22name%22%3A%22SubNova%22%7D))

### 中文简介

- **[VidSave](https://github.com/12378712778/VidSave)**（`GPL-3.0`）：免费无广告开源安卓视频下载器（1DM 开源替代），支持网页视频嗅探、YouTube / 推特（X）视频下载、M3U8 下载自动合并转 MP4、多线程后台断点续传防 403，以及 AES-256-GCM 本地加密隐藏私密视频保险箱。（[中文官网](https://12378712778.github.io/VidSave/zh/) · [下载 APK](https://github.com/12378712778/VidSave/releases/latest)）
- **[SubNova-Android](https://github.com/12378712778/SubNova-Android)**（纯离线）：零联网权限安卓日语视频离线中文字幕与 GPU 压制工具。（[官网](https://12378712778.github.io/SubNova-Android/) · [Releases](https://github.com/12378712778/SubNova-Android/releases/latest)）

### Two-app on-device offline workflow

```
VidSave (save video)  ──Share──▶  SubNova (ASR → translate → GPU hardsub)  ──▶  Gallery
```

Both apps run fully on-device: VidSave saves the video locally, SubNova picks it up through the Android share sheet (`OfflineVideoSubtitleService`) and burns bilingual subtitles with zero network access — no server, no upload, no account.
