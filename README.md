<div align="center">

# BoxNetGen

**Parametric box net generator with STL export, score lines, and label engraving**  
Built by [Kayan Shah](https://github.com/KayanShah)

<br/>

[![Status](https://img.shields.io/badge/Status-Work%20in%20Progress-orange?style=for-the-badge)](https://github.com/KayanShah/BoxNetGen)
[![HTML](https://img.shields.io/badge/Built%20with-HTML%20%2F%20JS-f7df1e?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![Platform](https://img.shields.io/badge/Platform-Browser-4f8ef7?style=for-the-badge&logo=googlechrome&logoColor=white)](https://github.com/KayanShah/BoxNetGen)
[![3D Printing](https://img.shields.io/badge/Export-STL%20%2F%20SVG-00bcd4?style=for-the-badge)](https://github.com/KayanShah/BoxNetGen)

<br/>

</div>

---

## ✦ About

**BoxNetGen** is a browser-based parametric box net generator — no install, no dependencies, just open the HTML file and go. Designed for 3D printing on FDM printers (optimised for the BambuLab P1S with a 0.4mm nozzle), it generates flat-lay box nets as manifold STL files with engraved score lines and label text, ready to slice directly in Bambu Studio or PrusaSlicer.

Inspired by [BoxPOPuli](https://www.boxpopuli3d.com). Built as a self-contained single-file tool.

> ⚠️ **Work in progress.** The 3D fold preview is not yet working correctly. The net view, STL export, and SVG export are functional.

---

## ✦ Features

| | Feature |
|---|---|
| 📦 | **4 box types** — Gift Box (with lid), Tray / Display, Mailer Box (with handle), Pillow Box |
| 📐 | **Fully parametric** — set L (front width), D (depth), H (height) in mm |
| 🖊️ | **Label engraving** — custom text rendered using a built-in single-stroke vector font, engraved into the STL top face |
| ✂️ | **Score lines** — fold lines engraved as flat-bottomed channels at exact layer-height multiples |
| 🖨️ | **Manifold STL export** — zero non-manifold edges; top face tessellated around groove holes using bridged-hole triangulation |
| 🗂️ | **SVG export** — scaled dieline in mm with cut lines (pink) and score lines (cyan), ready for laser cutting or reference |
| ⚙️ | **Adjustable STL options** — sheet thickness, score depth/width, text depth/size, stroke width; all snapped to 0.4mm nozzle multiples |
| ⚠️ | **Nozzle size warnings** — alerts if score width drops below 0.8mm (2× nozzle widths) |

---

## ✦ Box Types

| Type | Shape | Assembly |
|---|---|---|
| Gift Box | Cross / plus net with lid flap and thumb notch | Glue tab on left side |
| Tray / Display | T-shaped net, open top | Corner gussets fold up |
| Mailer Box | Horizontal strip with handle cutout | Handle hole punched through |
| Pillow Box | Curved ends approximated as bezier arcs | Pinch top and bottom closed |

---

## ✦ STL Details

The exported STL is a flat sheet extruded to the specified thickness, with:

- **Score lines** as rectangular channels on the top face (depth and width configurable)
- **Label text** as separate engraved channels using a Hershey-style single-stroke font covering A–Z, 0–9, and basic punctuation
- **Cutouts** (thumb notch, handle hole) punched through full thickness with correct inner walls
- **Manifold geometry** — top face is triangulated with all groove and cutout holes bridged into the outer boundary polygon, producing zero open edges

Recommended settings for a 0.4mm nozzle:

| Setting | Value | Reason |
|---|---|---|
| Thickness | 1.6mm | 4 layers — rigid enough to fold without cracking |
| Score depth | 0.4mm | Exactly 1 layer — slicer honours it reliably |
| Score width | 0.8mm | 2 nozzle widths — minimum for clean extrusion |
| Text depth | 0.4mm | 1 layer deep |
| Text size | 10mm+ | Minimum for legible strokes at 0.4mm nozzle |

Print flat on the bed, top face up (score lines on top surface), 0.2mm layer height, no supports.

---

## ✦ Status

| Component | Status |
|---|---|
| Net view (2D dieline) | ✅ Working |
| STL export | ✅ Working — manifold |
| SVG export | ✅ Working |
| Score lines in STL | ✅ Working |
| Label engraving in STL | ✅ Working |
| 3D fold animation | ⚠️ Work in progress — preview geometry incorrect |
| T-shaped net layout (BoxPOPuli style) | 🔲 Planned |
| More box types | 🔲 Planned |

---

## ✦ Usage

No install or server required.

```
1. Download box_net_generator.html
2. Open it in any modern browser (Chrome, Firefox, Safari)
3. Set box type and dimensions
4. Add label text if needed
5. Click Download STL → import into Bambu Studio / PrusaSlicer
   or Download SVG → open in Inkscape for laser cutting
```

---

## ✦ Project Structure

```
BoxNetGen/
├── box_net_generator.html     ← Entire app — self-contained, no dependencies
└── README.md
```

Everything lives in a single HTML file: geometry engine, STL binary writer, ear-clip triangulator, stroke font, canvas renderer, and fold animation — all inline.

---

## ✦ Technical Notes

- **Triangulation** — ear-clipping algorithm with winding normalisation (handles both CW and CCW input polygons)
- **Manifold STL** — groove holes bridged into the top face boundary polygon via seam edges before triangulation; no CSG required
- **Binary STL** — compact binary format, not ASCII; correct 50-byte triangle record layout (12 normal + 36 vertex + 2 attribute bytes)
- **Stroke font** — Hershey-inspired single-stroke vectors for A–Z, 0–9, punctuation; each stroke segment becomes an engraved channel in the STL

---

## ✦ License

This project is licensed under the **[Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)** licence.

You are free to use, modify, and distribute this project provided that you:

- **Credit the author** — Kayan Shah
- **Link to the source** — [github.com/KayanShah](https://github.com/KayanShah)
- **Indicate if changes were made**

> © 2026 Kayan Shah · [github.com/KayanShah](https://github.com/KayanShah)

---

<div align="center">

<br/>

Made by **[Kayan Shah](https://github.com/KayanShah)**  
United Kingdom

<br/>

*Inspired by [BoxPOPuli](https://www.boxpopuli3d.com) · Built for the BambuLab P1S*

</div>
