# Schema

The JSON dataset at https://nextglint.com/data/lenses.json is an array of lens objects. A flat, one-row-per-pairing version is at https://nextglint.com/data/compatibility.csv, and the same data is available per query from the API at https://nextglint.com/api/.

## Lens object

| Field | Type | Source | Notes |
|---|---|---|---|
| `slug` | string | derived | Stable identifier used in site URLs |
| `name` | string | derived | Clean display name, e.g. `Viltrox AF 85mm F1.4 Pro` |
| `title` | string | manufacturer | Product title as published |
| `maker` | string | manufacturer | Always `Viltrox` in this dataset |
| `mount` | string | manufacturer | e.g. `Sony E`, `Nikon Z`, `Leica L`, `Fujifilm X` |
| `type` | string | manufacturer | e.g. `Prime`, `Zoom`, `Cine` |
| `focal_mm` | number or null | manufacturer | Marked focal length. Null for multi-lens sets |
| `focal_display` | string | manufacturer | Focal length as printed |
| `max_aperture` | number or null | manufacturer | Widest aperture as an f-number |
| `sensor_format` | string | manufacturer | Image circle the lens covers |
| `price_usd` | number or null | manufacturer | Storefront price in US dollars |
| `in_stock` | boolean | manufacturer | Storefront availability at read time |
| `source_url` | string | manufacturer | Product page the record was read from |
| `compat_pdf` | string or null | manufacturer | Compatibility sheet the rows were read from |
| `specs` | object or null | manufacturer | Raw specification table, keys as published |
| `ff_equivalent_mm` | number or null | computed | Equivalent on the lens's own format |
| `hfov_deg` | number or null | computed | Horizontal field of view on the lens's own format |
| `frame_width_cm` | object or null | computed | Frame width at 0.6, 0.75 and 0.9 metres |
| `compat` | object or null | manufacturer | Compatibility sheet, see below |

## Compatibility object

```json
{
  "lens_model": "AF 35/1.4 PRO FE",
  "lens_fw": "v1.0.3",
  "source": "https://cdn.shopify.com/...pdf",
  "checked": "2026-12-07",
  "rows": [
    { "body": "a7", "fw": "v3.20", "photo": "P", "video": "P", "fmt": "Full-frame" }
  ]
}
```

| Field | Meaning |
|---|---|
| `lens_model` | Lens model as named on the sheet |
| `lens_fw` | Lens firmware version the sheet documents |
| `source` | URL of the manufacturer sheet |
| `checked` | Date the sheet was read |
| `rows[].body` | Camera body name as the manufacturer writes it |
| `rows[].fw` | **Camera firmware version** the verdict was recorded on (not lens firmware) |
| `rows[].photo` | Photo-mode verdict code |
| `rows[].video` | Video-mode verdict code |
| `rows[].fmt` | Sensor format of the body |

Verdict codes are documented in the README.

## CSV columns (compatibility.csv)

`lens_slug, lens_name, mount, focal_mm, max_aperture, lens_format, price_usd, body, body_display, body_format, effective_format, cropped, equiv_focal_mm, hfov_deg, frame_width_60cm, frame_width_75cm, frame_width_90cm, camera_firmware_tested, lens_firmware, photo_verdict, video_verdict, source_sheet`

## Pages

- Compatibility checker: `https://nextglint.com/check/`
- Pair pages: `https://nextglint.com/fit/{lens-slug}-on-{body-slug}/` (published where the body crops the lens or the sheet records a caveat)
- Camera pages: `https://nextglint.com/for/{body-slug}/`
- Camera index: `https://nextglint.com/for/`
- 2026 report: `https://nextglint.com/reports/viltrox-autofocus-compatibility-2026/`

Camera bodies that Viltrox spells two ways across sheets (for example `a7II` and `a7 II`) are merged into one camera page; the older spelling redirects.

## API endpoints

| Endpoint | Returns |
|---|---|
| `GET /api/v1/lenses?mount=sony-e&q=85mm` | Lens list, filterable |
| `GET /api/v1/lenses/{slug}` | One lens with specs, optics and full compatibility sheet |
| `GET /api/v1/compat?lens=...&camera=...` | One lens on one camera |
| `GET /api/v1/cameras` | Every camera body covered |
| `GET /api/v1/cameras/{name}` | Every Viltrox lens listed for one camera |

All responses carry a `_meta` attribution block. CC BY 4.0.
