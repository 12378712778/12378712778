# Hi there 👋

Building open-source Android / Kotlin media & privacy tools:

- **[VidSave](https://github.com/12378712778/VidSave)** (`GPL-3.0`) — Open-source Android HLS & M3U8 video downloader, WebView stream sniffer, 403 self-healing resume engine, and Fail-Closed AES-256-GCM encrypted video vault. ([Website](https://12378712778.github.io/VidSave/) · [Latest Release](https://github.com/12378712778/VidSave/releases/latest))
- **[SubNova-Android](https://github.com/12378712778/SubNova-Android)** (`MIT` code · `CC-BY-NC-SA-4.0` models) — Pure-offline Japanese → Chinese bilingual subtitles for Android. **Zero `INTERNET` permission**: SenseVoice-Small int8 ASR + Silero VAD + Sakura-1.5B Q4_K_M (sherpa-onnx + llama.cpp / KleidiAI) all ship inside the APK, so audio and video never leave the device. Real-time floating subtitles, offline GPU hardsub export for 1.5GB+ videos (Media3 1.5.1), and `.srt` export. ([Website](https://12378712778.github.io/SubNova-Android/) · [Signed Lite-Compat APK — 1.34 GiB, ARMv8.2+](https://github.com/12378712778/SubNova-Android/releases/download/v10.0.0/SubNova-v10.0-lite-compat.apk) · [Latest Release](https://github.com/12378712778/SubNova-Android/releases/latest))

### Two-device offline workflow

```
VidSave (save video)  ──Share──▶  SubNova (ASR → translate → GPU hardsub)  ──▶  Gallery
```

Both apps run fully on-device: VidSave saves the video locally, SubNova picks it up through the Android share sheet (`OfflineVideoSubtitleService`) and burns bilingual subtitles with zero network access — no server, no upload, no account.