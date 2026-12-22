# hikrobot-camera-assets

Public static camera preview assets (version `v2`, lossless gzip-9 GLB models, deduplicated WebP rear photos, minimal public model index, and redistributable Three.js runtime with MIT license).

## Layout (`v2/`)
- `v2/manifest.json` — Versioned asset manifest and checksums
- `v2/data/camera_catalog.min.json` — Minimal public mapping (640 models / 611 with 3D model / 29 without)
- `v2/img/thumb/*.webp` — 191 deduplicated rear-photo thumbnails (max 360px)
- `v2/img/full/*.webp` — 191 deduplicated rear photos (max 960px)
- `v2/models/*.glb.gz` — 46 lossless gzip-9 GLB models (decoded bit-for-bit identical via `DecompressionStream('gzip')`)
- `v2/vendor/three_bundle.js` — Classic bundle of Three.js + OrbitControls + GLTFLoader
- `v2/vendor/LICENSE` — Three.js MIT License

## License & Notice
- `v2/vendor/three_bundle.js` is redistributed under the MIT License (`v2/vendor/LICENSE`, Copyright 2010–2025 three.js authors).
- This repository contains no pricing, selector/material databases, credentials, internal records, or raw CAD/STEP files.
