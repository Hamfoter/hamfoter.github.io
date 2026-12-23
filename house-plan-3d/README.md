# House plan 3D

A 7.2 × 10 m house interpreted from a reference floor plan image, in two versions:

- **Plan A – Open plan:** kitchen, dining and living area in one open space
- **Plan B – Divided:** kitchen, dining room and living room separated by walls and doors

Both plans include stairs, a WC, the entrance door and exterior steps.

## Contents

| File | Description |
|---|---|
| `index.html` | Interactive 3D model (three.js). Drag to rotate, pinch or scroll to zoom. |
| `img/house_plan_2D.png` | AutoCAD 2D plans (A and B) |
| `img/house_plan_3D.png` | AutoCAD 3D model, Conceptual visual style |
| `img/house_render.png` | AutoCAD render |
| `img/house_3D_SE/SW/NE/NW.png` | Isometric views from the four corners |
| `img/house_3D_top.png` | Top view |
| `img/house-3d-web.jpg` | Preview of the interactive model |
| `autocad/house_plan.lsp` | AutoLISP that draws the plans: `HOUSEPLAN` (2D), `HOUSE3D` (3D) |
| `autocad/house_views.lsp` | AutoLISP that exports views: `HOUSEPNG`, `HOUSERENDER` |

## Using it in AutoCAD

1. Start a new drawing from the acadiso template.
2. On the command line, type `(load "house_plan.lsp")` using the file's full path.
3. Run `HOUSEPLAN` for the 2D plans, then `HOUSE3D` for the 3D model.

Units are millimetres. Dimensions are approximate, read from the reference image.
