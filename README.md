# GTA V Map Tiles

Pre-cut map tiles for the GTA V world map, in the standard XYZ slippy-map scheme
(256x256 tiles, WebP), ready to drop into Leaflet or any other slippy-map client.

## Layout

```
<style>/<z>/<x>-<y>.webp
```

| Style      | Zooms | Tiles | Notes |
|------------|-------|-------|-------|
| `satelite` | 0-5   | 1365  | Photographic in-game satellite view |
| `atlas`    | 0-5   | 1365  | Stylised road map with street labels |
| `grid`     | 0-5   | 1365  | Coordinate grid overlay with axes and labels |

## Why zoom 5 is the ceiling

Each style was cut from a single 8192x8192 master. At 256px per tile that is
32x32 tiles, which is exactly zoom 5 — so z5 is a direct 1:1 crop of the master
with no resampling, and lower zooms are Lanczos downscales of it.

There is no real detail beyond z5. No higher-resolution render of this map is
published anywhere; repositories advertising "20K" tiles turn out to be upscales
(their z6 matches their own z5 magnified 2x at ~45dB PSNR, i.e. no new
information). Anything above z5 has to be interpolated, not sourced.

## Encoding

WebP quality 95, `method=6`. This was measured against the master as both
smaller *and* higher quality than the JPEG encoding it replaced (41.9dB @ 40.5KB
versus 39.2dB @ 42.8KB on a representative tile). The `grid` style uses lossless
WebP to keep its thin lines and numerals exact.

## Usage

```js
L.tileLayer('https://<host>/satelite/{z}/{x}-{y}.webp', {
    minZoom: 0,
    maxZoom: 5,
    noWrap: true,
});
```

Note the `{x}-{y}` filename form — tiles are one directory per zoom rather than
the nested `{z}/{x}/{y}` layout, to keep the directory count manageable.

## Grid style

The `grid` overlay is a grey field with blue 100-unit coordinate lines, red
major axes, numeric labels and a faint road silhouette. Unlike the other two
styles, no master image for it appears to be published anywhere, so these tiles
could not be cut locally and were collected tile by tile instead. They are
encoded as lossless WebP, since the thin lines and numerals do not survive lossy
compression cleanly.

## Provenance

Derived from publicly circulated GTA V map renders. Grand Theft Auto V and all
associated map artwork are the property of Rockstar Games; this repository is
unofficial and is not affiliated with or endorsed by Rockstar Games.
