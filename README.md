# WW-005 Public Canvas Assets

Stable, anonymous-GET image assets used by the WW-005 internal AI image-replacement evaluation pipeline.

The repository contains image files and their SHA-256 manifest only. Runtime consumers must verify the downloaded bytes against `manifest.json`.

## Current assets

- `SET_FULL_BODY_FRONT_REVIEW_V1`
- `SET_FULL_BODY_FRONT_THREE_QUARTER_REVIEW_V1`
- 10 WW-005 V3 category-ready canvases for TOP / OUTERWEAR / BOTTOM / DRESS-BODYSUIT / SET
- 6 WW-005 V3 complement canvases: white T-shirt, warm-ecru straight jeans, and neutral midi skirt

The seven-column configuration input for the V3 assets is [`WW005-v3-agent-import.csv`](WW005-v3-agent-import.csv). Its image URLs are pinned to immutable asset commit `60758a2c84603b5c8290a438e0294c1df86989ca`; no jsDelivr URL is used.

More canvases can be appended without changing existing URLs.
