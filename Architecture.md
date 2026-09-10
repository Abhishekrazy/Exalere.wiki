# 🏗️ Architecture & Provider Plugin System

Exalere is built with modularity and redundancy at its core. Upstream streaming endpoints frequently experience domain blocks, API rotations, or anti-scraping changes. To ensure zero-downtime streaming, Exalere implements an extensible plugin registry architecture.

---

## 🧩 The Plugin Interface: `MediaProviderPlugin`

Every streaming provider is an isolated Dart class extending `MediaProviderPlugin` (`lib/services/media_provider_plugin.dart`).

```dart
abstract class MediaProviderPlugin {
  String get id;
  String get name;
  int get priority; // Higher priority runs first (100 = primary, 50 = fallback)

  Future<bool> isAvailable();
  Future<MediaDetails?> getDetails(String id, {String? mediaType});
  Future<List<StreamSource>> resolveStreams({
    required String id,
    required String title,
    String? mediaType,
    int? season,
    int? episode,
  });
}
```

### Key Provider Methods

| Method | Description |
| :--- | :--- |
| `isAvailable()` | Fast liveness probe to verify domain connectivity before executing heavier parsing requests. |
| `getDetails()` | Fetches synopsis, seasons, episode lists, and cast information. |
| `resolveStreams()` | Resolves playable media URLs (HLS `.m3u8`, MP4, DASH) with custom HTTP headers. |

---

## 🔄 Automated Failover via `ProviderRegistry`

The `ProviderRegistry` (`lib/services/provider_registry.dart`) is a singleton orchestrator managing all registered provider plugins:

1. **Priority Sorting:** When `resolveStreams()` is called, plugins are sorted by `priority` descending.
2. **Silent Fallback:** If the primary provider fails, times out, or returns empty streams, the registry seamlessly calls the next provider without crashing or throwing UI exceptions.
3. **Dynamic Registration:** New providers can be registered dynamically at runtime:
   ```dart
   ProviderRegistry().register(MyCustomProviderPlugin());
   ```

---

## 📦 Upstream Scrapers: MovieBox Provider

Exalere's primary streaming resolver (`lib/services/moviebox_provider.dart` and `lib/services/moviebox_config_service.dart`) is built with inspiration and upstream cryptographic synchronization from **[MovieBox-TUI](https://github.com/mesamirh/MovieBox-TUI)** by [@mesamirh](https://github.com/mesamirh):

* **HMAC-SHA256 Request Signing:** Upstream API endpoints require custom cryptographic request signatures (`X-Client-Token` and `X-Tr-Signature`) generated from alphabetized parameter maps, timestamps, and salt secrets.
* **Dynamic Host Pool Rotation:** The client dynamically routes traffic across a verified host pool (`api6.aoneroom.com`, `api.inmoviebox.com`, etc.) to circumvent DNS filtering and domain takedowns.
* **Upstream Synchronization:** Exalere can pull updated vendor host arrays and decryption seeds directly from the upstream repository without requiring client app updates.

---

## 🗄️ Caching & TMDB Metadata Enrichment

To keep network bandwidth minimal and UI transitions instantaneous:
* **Disk Caching:** Enriched TMDB metadata (16:9 episode thumbnails, cast bios, certification ratings) is cached persistently in `shared_preferences`.
* **Dynamic Search Candidates:** Title variations (`G.D.N.`, `G.D.N`, `GDN`, `Edison of India`) are generated algorithmically to ensure 100% TMDB match rates even when vendor titles contain non-standard punctuation.
