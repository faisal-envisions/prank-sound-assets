# prank-sound-assets

Files the Prank Sound Android app downloads at runtime instead of bundling them in the APK.
Served through jsDelivr: `https://cdn.jsdelivr.net/gh/faisal-envisions/prank-sound-assets@<tag>/<path>`.

- `effects/` – full-size crack / glitch overlays (1080x2400 WebP).
- `videos/`  – fake-call caller videos.

Tags are immutable releases: to change a file, add a new tag (v2, ...) and point the app's
Remote Config key `assets_base_url` at it.
