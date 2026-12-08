# Assets

Static media files (images and videos) used by a mobile app and loaded at runtime.

## Structure

```
effects/   images
videos/    video clips
```

## Usage

Files are served over a CDN from tagged releases of this repository:

```
https://cdn.jsdelivr.net/gh/faisal-envisions/prank-sound-assets@<tag>/<path>
```

Example: `https://cdn.jsdelivr.net/gh/faisal-envisions/prank-sound-assets@v1/effects/crack_3.webp`

## Updating files

1. Add or replace files and push to `main`.
2. Create a new tag (`v2`, `v3`, ...). Existing tags are never changed.
3. Point the app to the new tag.
