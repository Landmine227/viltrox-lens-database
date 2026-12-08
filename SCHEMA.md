# Schema

The JSON dataset at https://nextglint.com/data/lenses.json is an array of lens objects.

## Lens object

| Field | Type | Source | Notes |
|---|---|---|---|
| `slug` | string | derived | Stable identifier used in site URLs |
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
  "lfw": "v1.0.3",
  "rows": [
    { "body": "a7 IV", "fw": "v3.20", "photo": "C", "video": "P", "fmt": "Full-frame" }
  ]
}
```

| Field | Meaning |
|---|---|
| `lfw` | Lens firmware version the sheet documents, where stated |
| `body` | Camera body name as the manufacturer writes it |
| `fw` | Lens firmware version required for this body |
| `photo` | Photo-mode verdict code |
| `video` | Video-mode verdict code |
| `fmt` | Sensor format of the body, where the sheet states it |

Verdict codes are documented in the README.

## Per-pair pages

The live site publishes a page for each lens-and-body pair whose answer is not obvious, meaning the body crops the lens or the sheet records a caveat. Each states the equivalent focal length, horizontal field of view, frame width at three distances, both verdicts and the required firmware.

- Pair pages: `https://nextglint.com/fit/{lens-slug}-on-{body-slug}/`
- Body pages: `https://nextglint.com/for/{body-slug}/`
- Body index: `https://nextglint.com/for/`

## Notes on the derived fields

The per-pair figures are not stored in the JSON. They are computed from `focal_mm`, the lens `sensor_format` and the body's sensor format, using the formulae in the README, so that anyone can reproduce them from the published data.
