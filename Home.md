# Welcome to the GyroidVault Wiki!

Hi! Thanks for checking out GyroidVault. I built this tool because I was tired of slow, clunky cloud services and bloated interfaces to manage my 3D printing models. I wanted something fast, self-hosted, and designed specifically for how makers actually work with 3D printers and slicers.

GyroidVault runs directly on your own home server or NAS right alongside your CAD files. It gives you a calm, visual workspace to organize your collection, inspect STL, 3MF, and STEP assemblies in 3D with physical millimeter dimensions, and push files straight to your slicers or Klipper printers with a single click.

🌐 **Official Website:** [gyroidvault.com](https://gyroidvault.com)  
📦 **GitHub Repository:** [github.com/TeeCodeDev/GyroidVault](https://github.com/TeeCodeDev/GyroidVault)

---

### Core Philosophy

- **Local First & Private:** No forced cloud accounts, no subscriptions, no external telemetry. Your models and print metadata stay strictly on your own hardware.
- **Scale Without Bottlenecks:** Engineered to comfortably handle 2TB+ collections, 20,000+ models, and 180,000+ files with sub-80ms paginated SQLite queries and asynchronous background indexing.
- **Makers-First Workflow:** Slicer deep links (OrcaSlicer, Bambu Studio, PrusaSlicer, Elegoo Slicer, Cura), Klipper/Moonraker 1-click uploads, physical mm bounding boxes, and multi-part assembly on a virtual build plate.
- **Clean Vector UI:** Modern dark aesthetic without clutter, built for clarity while you're designing or slicing.

---

### What's New in GyroidVault v2.2 & v2.1

1. **Quick Format Filter Pills & Clickable Badges (v2.2.0):** Filter your library with a single click using toolbar format pills (All, STL, 3MF, STEP, G-Code, OBJ) or by clicking any format badge directly on a model card, paired with a live model & storage counter.
2. **Bulk Category Assignment (v2.2.0):** Multi-select models or folders in both **All Models** and **Folder Explorer (Browse)** to assign or clear categories across dozens of items at once.
3. **Native STEP / STP 3D Viewer & Fusion 360 Thumbnails (v2.1.0):** Inspect parametric CAD .step / .stp files directly in the browser via WebAssembly (OpenCASCADE), and automatically extract embedded thumbnails from Fusion 360 (.f3d) files.
4. **1-Click Bambu Studio Integration (v2.1.0):** Raw .stl files are automatically packaged on the fly into a .3mf stream when launching ambustudio:// deep links.
5. **1000x Faster Large Library Queries & ZIP Scan Control (v2.1.1 / v2.2.0):** Sub-80ms page loads on libraries with 20k+ models, in-place streaming directly from .zip archives, and an instant toggle in **Settings → General** to enable or disable deep .zip archive indexing.
6. **Modular Backend & Container Health Checks (v2.2.0):** Refactored Express router architecture with a built-in /healthz endpoint for Docker and Unraid health monitoring.

---

### Wiki Navigation

Use the sidebar or links below to explore the documentation:

- [Installation (Unraid & Docker)](Installation-(Unraid-and-Docker)) — Step-by-step setup for Unraid, Docker Compose, health checks, and bare metal.
- [Usage & Features](Usage-and-Features) — Exploring Studio 2.0, format filters, STEP/3MF viewing, multi-part assemblies, and batch editing.
- [Slicer Integration](Slicer-Integration) — Setting up 1-click deep links for OrcaSlicer, Bambu Studio, PrusaSlicer, Cura, and Elegoo Slicer.
- [Settings & Administration](Settings-and-Administration) — General settings, ZIP archive indexing, user roles, Moonraker printers, SMTP, and IP security.
- [Troubleshooting & FAQ](Troubleshooting) — Solutions for common questions, large library scans, and WebGL tips.

---
*Built for the 3D printing community.*