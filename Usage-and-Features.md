# Usage & Features Guide

GyroidVault 2.0 re-imagines how 3D printer operators and makers interact with their model archives. This guide walks through the primary workspaces, 3D inspection tools, and batch organization workflows.

---

## 1. The Library Workspace & Navigation Views

GyroidVault offers two distinct ways to explore your collection:

### Flat Grid / List View (Default)
A high-performance visual catalog displaying all models across your library.
- **Dynamic Filtering:** Filter instantly by Category, Tag, Uploader, or CAD Format (STL, 3MF, STEP, G-Code).
- **Search:** Instant full-text search matching model names and descriptions.
- **View Toggle:** Switch between a spacious visual card grid and a compact row-by-row List View.

### Folder View (Browse Disk)
For makers who prefer navigating their hard drive directory structure directly:
- Switch to Folder View from the top toolbar or under **Settings → System Settings**.
- Navigate through nested folders with breadcrumbs and directory trees.
- **2x2 Folder Collages:** Folders automatically generate dynamic 2x2 image collages showing previews of the 3D files inside them.

---

## 2. Studio 2.0: Interactive 3D Inspection

Clicking on any model opens the **Studio 2.0** workspace, organized in a calm 2-column layout:

### Multi-Part Assembly (`✦ All Parts on Build Plate`)
If your project contains multiple STL or 3MF parts (e.g. a multi-body robot, phone stand, or articulated figurine):
- The **Part Selector** lets you inspect each part individually.
- Switch to **✦ All Parts on Build Plate** to load and render every component simultaneously in the 3D viewport.
- Each part is rendered in a distinct filament color from a harmonious CAD palette, allowing you to check tolerances, orientation, and fit before printing.

### Real-Time Physical Millimeter Dimensions
No more guessing if a model will fit your printer's build volume:
- GyroidVault automatically computes the physical geometry bounding box and displays it directly in the viewer:
  `📐 120.4 × 85.0 × 42.1 mm`
- Dimensions update dynamically when switching between individual parts and the complete assembly.

### Interactive Bottom Studio Dock
- **Camera Angles:** Jump instantly between `Iso` (Isometric), `Top`, `Front`, and `Side` orthogonal views.
- **Shading Modes:** Switch between `Solid` surface shading, `Wireframe` mesh triangle inspection, and semi-transparent `X-Ray` mode to examine internal cavities.
- **Live Filament Swatches:** Test real-time material colors (Cyan, Emerald, Orange, Purple, Gold, White, Slate) with a single click.
- **1-Click Cover Snapshot (`Cover`):** Capture your current camera angle, zoom, and orientation directly as the model's official primary thumbnail.
- **Fullscreen Studio:** Click the expand icon or press `F` to enter true fullscreen CAD inspection (`Esc` to return).

---

## 3. Organizing with Categories, Tags & Collections

### Categories
High-level classifications (e.g., `Functional`, `Decorative`, `Mechanical`, `Tools`, `Miniatures`). Each category has a customizable color badge.

### Tags
Granular descriptive markers (e.g., `print-in-place`, `gridfinity`, `no-supports`, `m3-hardware`). Easily appended or searched.

### Collections & 2x2 Collages
Group related models into dedicated project albums:
- Great for multi-model kits, client jobs, or thematic groups.
- Set a collection to **Private** to hide it from read-only viewers and guests.
- **1-Click ZIP Streaming:** Download an entire collection as a single compressed archive directly from the browser without server disk bottlenecks.

---

## 4. Power Batch Editing

To organize dozens or hundreds of models quickly:
1. In the main Library view, hold `Ctrl` (or `Cmd` on Mac) and click model cards to multi-select. Hold `Shift` to select a range.
2. A frosted glass **Batch Action Dock** will slide up from the bottom of the screen.
3. Perform instant bulk operations:
   - **Tag:** Add tags or replace existing tags across all selected items.
   - **Collection:** Add all selected models to a project collection.
   - **Delete:** Safely remove multiple models in one operation with confirmation.

---

## 5. Extended G-Code Analysis & Toolpath Preview

When you upload or scan sliced `.gcode` or `.bgcode` files, GyroidVault parses deep slicer metadata:
- Estimated print duration, filament weight in grams, and total print cost.
- Layer height, infill percentage and pattern, nozzle diameter, and bed temperature.
- **Interactive Layer-by-Layer Preview:** Inspect G-Code toolpaths with live layer sliders, Z-height readouts, and nozzle path animations.
- **Send to Printer:** Direct 1-click upload to configured Moonraker / Klipper printers.
