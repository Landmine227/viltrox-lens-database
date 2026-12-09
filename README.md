# Viltrox Lens Database: specs, camera compatibility and field of view

An open, machine-readable dataset of Viltrox camera lenses: manufacturer specifications, camera-body autofocus compatibility read from Viltrox's own compatibility sheets, and computed optical figures for every lens-and-camera combination. Since 2026-12-09 it also covers **Sigma and Tamron** mirrorless lenses (181 lens versions), with camera compatibility quoted from those makers' own charts.

**Will a Viltrox, Sigma or Tamron lens work on my camera?** Check it in one step: **https://nextglint.com/check/** or pick your camera at **https://nextglint.com/for/**

- **Live site:** https://nextglint.com
- **Compatibility checker (by camera):** https://nextglint.com/check/
- **Every camera body covered:** https://nextglint.com/for/
- **Sigma lenses and the cameras they work on:** https://nextglint.com/sigma/
- **Tamron lenses and the cameras they work on:** https://nextglint.com/tamron/
- **2026 compatibility report (findings):** https://nextglint.com/reports/viltrox-autofocus-compatibility-2026/
- **Free JSON API, no key:** https://nextglint.com/api/
- **MCP server for AI assistants:** `https://nextglint.com/mcp` (setup: https://nextglint.com/connect/)
- **Full dataset (JSON):** https://nextglint.com/data/lenses.json
- **Sigma and Tamron dataset (JSON):** https://nextglint.com/data/lenses-sigma-tamron.json
- **Every lens-and-camera pairing (CSV):** https://nextglint.com/data/compatibility.csv
- **Machine summary:** https://nextglint.com/llms.txt

## Why this exists

Viltrox publishes compatibility information as individual PDF files, one per lens. Each lists the camera bodies the lens supports, a verdict for photo mode and for video mode, and the camera firmware version each verdict was recorded on. There are dozens of these documents and no combined index, so the answer to "does the Viltrox 85mm f/1.4 Pro work on the a7 IV in video" exists but is effectively unfindable.

This dataset reads those sheets and joins them into one queryable structure.

## What is in it

| | |
|---|---|
| Viltrox entries | 103 (includes some multi-lens cinema sets) |
| With manufacturer specification tables | 85 |
| With manufacturer compatibility sheets | 46 |
| Viltrox lens-and-camera compatibility rows | 1,149 |
| Mounts | Sony E (32), Nikon Z (32), Leica L (21), Fujifilm X (14), Micro Four Thirds (3), Canon EF-M (1) |
| Focal lengths | 9 mm to 135 mm |
| Prices | 103 priced entries, $99 to $25,800 |
| Sigma lens versions | 135 (Sony E, L-mount, Fujifilm X, Nikon Z, Canon RF, Canon EF-M, Micro Four Thirds) |
| Tamron lens versions | 46 (Sony E, Nikon Z, Fujifilm X, Canon RF) |
| Sigma and Tamron lens-and-camera rows | 4,361 |

Headline finding from the 2026 report: 79.8% of the 1,149 Viltrox pairings are rated fully compatible for both stills and video. Every listed pairing on Nikon Z and Leica L is fully compatible; the caveats concentrate on Sony E and Fujifilm X, and on video rather than stills. Details: https://nextglint.com/reports/viltrox-autofocus-compatibility-2026/

## Compatibility rows

Each row pairs one lens with one camera body and records the body name as the manufacturer writes it, the **camera firmware version the verdict was tested on**, a photo-mode verdict, a video-mode verdict, and the sensor format of the body. Each sheet also states the **lens firmware** it documents.

Verdicts are reproduced from the manufacturer sheet, not interpreted:

| Code | Meaning |
|---|---|
| `C` | Compatible |
| `K` | Compatible, with a usage note from the maker (Sigma and Tamron rows; the note is kept word for word) |
| `P` | Partly compatible (autofocus works with reduced performance or missing functions) |
| `N` | Not compatible |
| `Q` | Compatible, but continuous autofocus will not hold focus during high-speed burst shooting |
| `J` | Focus point jitters and will not lock in continuous autofocus |
| `-` | Not listed by the manufacturer |

Where no manufacturer sheet exists for a lens, no compatibility data is published for it. Nothing is estimated or inferred to fill a gap. Sigma and Tamron rows come from Sigma's camera compatibility list and Tamron's compatible lens chart; a listing there means the maker ran a general operation check on that camera.

## Query it

```bash
# One lens on one camera: photo and video verdict, camera firmware tested, field of view
curl "https://nextglint.com/api/v1/compat?lens=85mm%20f1.4%20pro%20sony&camera=a7%20IV"

# Every Viltrox lens listed for a camera
curl https://nextglint.com/api/v1/cameras/a6700

# Sigma and Tamron data
curl https://nextglint.com/data/lenses-sigma-tamron.json
```

AI assistants can call the same data through the MCP server (streamable HTTP). Tools: `search_lenses`, `get_lens`, `check_compatibility`, `lenses_for_camera`, `field_of_view`, `sigma_tamron_lenses_for_camera`, `check_sigma_tamron_compatibility`.

```json
{ "mcpServers": { "nextglint": { "type": "http", "url": "https://nextglint.com/mcp" } } }
```

Claude Code: `claude mcp add --transport http nextglint https://nextglint.com/mcp`

## Computed optical figures

These are derived, not from the manufacturer, and are marked as such:

- **Full-frame equivalent focal length**: the marked focal length multiplied by the crop factor of the sensor in use (1.0 full frame, 1.53 APS-C, 2.0 Micro Four Thirds; Canon APS-C uses a 22.3 mm sensor width).
- **Horizontal field of view**: `2 * arctan(sensor_width / (2 * focal_length))`, with a sensor width of 36 mm full frame, 23.6 mm APS-C and 17.3 mm Micro Four Thirds.
- **Frame width at a distance**: `2 * distance * tan(hfov / 2)`, published at 0.6 m, 0.75 m and 0.9 m.

The figures are computed per lens-and-body pair, because the body determines the effective sensor size. A full-frame 35 mm lens on an APS-C body is reported as a 54 mm equivalent with a 37.3 degree horizontal field of view, not as a 35 mm lens. Where a lens covers a smaller image circle than the body's sensor, the smaller format is used.

## Caveats

- Each verdict applies to the lens firmware named on its sheet and the camera firmware listed for that body; behaviour on other versions may differ.
- Prices are read from the manufacturers' US storefronts on a rolling daily schedule and will drift.
- Sensor formats for some Fujifilm X, Nikon Z and Leica L bodies are filled from the mount's format conventions where the sheet does not state them. Bodies whose format could not be established, including the DJI Ronin 4D and the PSW-FS5, are excluded from the computed figures rather than guessed at.
- Optical figures assume a rectilinear projection and ignore distortion, focus breathing and the difference between marked and actual focal length.
- This is an independent dataset. It is not affiliated with or endorsed by Viltrox, Sigma or Tamron.

## Licence

CC BY 4.0. Use it, redistribute it, build on it, including commercially, with attribution to Next Glint (https://nextglint.com).

Specification values and compatibility verdicts originate with the manufacturers. The derived fields, the joined structure and the per-body computations are the contribution of this dataset.

## Changelog

- 2026-12-09: added 181 Sigma and Tamron lens versions with 4,361 compatibility rows from the makers' own charts, brand pages, 61 new camera pages, side-by-side comparison pages, US store prices, and two MCP tools for Sigma and Tamron.
- 2026-12-08: corrected the firmware field, which records the camera firmware each verdict was tested on, not lens firmware. Added the API, MCP server, checker and 2026 report.
- 2026-12-07: compatibility coverage expanded to 46 sheets and 1,149 rows.

## Citation

> Next Glint lens compatibility database (Viltrox, Sigma, Tamron). https://nextglint.com/data/ (accessed 2026-12-09).
