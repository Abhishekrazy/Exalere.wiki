# ▶️ Video Playback Engine & External Players

Exalere combines an embedded high-performance hardware playback engine with seamless external player handoff.

---

## 🚀 Embedded Engine: `media_kit` (libmpv)

For native in-app playback, Exalere leverages **`media_kit`** backed by **`libmpv`** (`lib/services/libmpv_helper.dart`):

* **Hardware Acceleration:** Zero-copy hardware video decoding (DirectX 11 / D3D11 on Windows, MediaCodec on Android).
* **Multi-Format Playback:** Supports HLS adaptive bitrate streams (`.m3u8`), MP4 direct streams, and DASH manifests.
* **Intro / Outro Auto-Skip:** Skips opening intros and closing credits automatically based on verified intervals stored in the local cache.
* **Aspect Ratio Control:** Allows cycling between *Fit to Screen*, *Stretch*, *16:9*, and *Original*.

---

## 📺 External Player Handoff

When a user encounters a stream format that their hardware decoder cannot decode, or when streaming on lower-powered Android TV devices, Exalere allows 1-click handoff to specialized external media players (`lib/services/external_player_service.dart`):

### Supported External Players
1. **VLC Media Player** (Android & Windows)
2. **Just Player** (Android / Fire TV)
3. **MX Player / MX Player Pro** (Android)

### Command-Line Arguments & Headers
When handing off to VLC on Windows or Android, custom HTTP headers (such as `User-Agent`, `Referer`, and `Cookie`) are passed via MRL parameters:
```bash
vlc.exe "https://stream-url.m3u8" :http-user-agent="..." :http-referrer="..." :start-time=120
```
This ensures authenticated upstream CDNs stream reliably without 403 Forbidden errors.
