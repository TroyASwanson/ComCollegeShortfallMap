# Illinois Community College Shortfall Calculator

An interactive map of Illinois's 39 community college districts showing how far each district's state operating grants fall short of what the funding formula calls for, including the equalization grant shortfall.

The whole site is one self-contained file, `index.html`: the district boundaries, the figures and the logo are embedded in it, so it runs on any static host (GitHub Pages included) with no build step. The only outside request is for the Archivo web font from Google Fonts.

## Files

| Path | What it is |
| --- | --- |
| `index.html` | The calculator page. |
| `data/district-data-fy2027-iccb.csv` | Per-district FY2027 grant figures, full-formula amounts and shortfalls, from ICCB tables. These are the figures the page uses. |
| `data/equalization-shortfall-fy2026-est.csv` | Earlier FY2026 estimate of the equalization shortfall, kept for reference. |
| `data/geo.json` | Simplified district boundaries built from Illinois county shapes. |
| `scripts/geo.py` | Builds `data/geo.json` from a US counties TopoJSON file. |

## Rebuilding the district map

```sh
pip install shapely
python scripts/geo.py counties-10m.json data/geo.json
```

`counties-10m.json` is the US Atlas counties TopoJSON (https://github.com/topojson/us-atlas). Districts are assembled from whole or partial counties, so boundaries are approximate.

The figures are embedded in `index.html` as JSON. If you update the CSV, update the matching values in the page too.

## Viewing locally

Open `index.html` in a browser. A district can be linked directly with a URL hash, which the page sets when you select one.
