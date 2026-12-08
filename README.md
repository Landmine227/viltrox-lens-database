# Viltrox Lens Database

An open, machine-readable dataset of Viltrox camera lenses: manufacturer specifications, camera-body compatibility read out of Viltrox's own compatibility sheets, and computed optical figures for specific lens-and-body combinations.

- **Live site:** https://nextglint.com
- **Full dataset (JSON):** https://nextglint.com/data/lenses.json
- **Full dataset (CSV):** https://nextglint.com/data/lenses.csv
- **Machine summary:** https://nextglint.com/llms.txt

## Why this exists

Viltrox publishes compatibility information as individual PDF files, one per lens, each listing which camera bodies the lens supports and which lens firmware version that body requires. There are dozens of these documents and no combined index. If you want to know whether a given lens autofocuses correctly on a given camera, the answer exists but is effectively unfindable.

This dataset reads those sheets and joins them into one queryable structure.

## What is in it

| | |
|---|---|
| Entries | 103 (includes some multi-lens cinema sets) |
| With manufacturer specification tables | 85 |
| With manufacturer compatibility sheets | 46 |
| Camera-body compatibility rows | 1,149 |
| Distinct camera bodies covered | 171 |
| Mounts | Sony E (32), Nikon Z (32), Leica L (21), Fujifilm X (14), Micro Four Thirds (3), Canon EF-M (1) |
| Focal lengths | 9 mm to 135 mm |
| Prices | 103 priced entries, $99 to $25,800 |

## Compatibility rows

Each row pairs one lens with one camera body and records the body name as the manufacturer writes it, the lens firmware version that body requires, a photo-mode verdict, a video-mode verdict, and the sensor format of the body where the sheet states it.

Verdicts are reproduced from the manufacturer sheet, not interpreted:

| Code | Meaning |
|---|---|
| `C` | Compatible |
| `P` | Partly compatible (degraded autofocus) |
| `N` | Not compatible |
| `Q` | Compatible, but continuous autofocus will not hold focus during high-speed burst shooting |
| `J` | Focus point jitters and will not lock in continuous autofocus |
| `-` | Not listed by the manufacturer |

Where no manufacturer sheet exists for a lens, no compatibility data is published for it. Nothing is estimated or inferred to fill a gap.

## Computed optical figures

These are derived, not from the manufacturer, and are marked as such:

- **Full-frame equivalent focal length** — the marked focal length multiplied by the crop factor of the body's sensor (1.0 for full-frame, 1.53 for APS-C).
- **Horizontal field of view** — `2 * arctan(sensor_width / (2 * focal_length))`, using a sensor width of 36 mm for full-frame and 23.6 mm for APS-C.
- **Frame width at a distance** — `2 * distance * tan(hfov / 2)`, published at 0.6 m, 0.75 m and 0.9 m.

The figures are computed per lens-and-body pair rather than per lens, because the body determines the effective sensor size. A full-frame 35 mm lens on an APS-C body is reported as a 54 mm equivalent with a 37.3 degree horizontal field of view, not as a 35 mm lens. Where a lens covers a smaller circle than the body's sensor, the smaller of the two formats is used.

## Caveats

- Prices are read from the manufacturer's own storefront on a fixed schedule and will drift.
- Sensor formats for Fujifilm X, Nikon Z and Leica L bodies are filled from the mount's known format conventions where the compatibility sheet does not state them. Bodies whose format could not be established, including the DJI Ronin 4D and the PSW-FS5, are excluded from the computed figures rather than guessed at.
- Optical figures assume a rectilinear projection and ignore distortion, focus breathing and the difference between marked and actual focal length.
- This is an independent dataset. It is not affiliated with or endorsed by Viltrox.

## Licence

CC BY 4.0. Use it, redistribute it, build on it, including commercially, with attribution.

Specification values and compatibility verdicts originate with the manufacturer. The derived fields, the joined structure and the per-body computations are the contribution of this dataset.

## Citation

> Next Glint Viltrox Lens Database. https://nextglint.com/data/ (accessed 2026-12-07).
