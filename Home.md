# Welcome to the GyroidVault Wiki!

Hi! Thanks for checking out GyroidVault. I built this tool because I was tired of slow, clunky cloud services and bloated interfaces to manage my 3D printing models. I wanted something fast, self-hosted, and designed specifically for how makers actually work with 3D printers and slicers.

GyroidVault runs directly on your own home server or NAS right alongside your CAD files. It gives you a calm, visual workspace to organize your collection, inspect assemblies in 3D with physical millimeter dimensions, and push files straight to your slicers or Klipper printers with a single click.

🌐 **Official Website:** [gyroidvault.com](https://gyroidvault.com)  
📦 **GitHub Repository:** [github.com/TeeCodeDev/GyroidVault](https://github.com/TeeCodeDev/GyroidVault)

---

### Core Philosophy

- **Local First & Private:** No forced cloud accounts, no subscriptions, no external telemetry. Your models and print metadata stay strictly on your own hardware.
- **Scale Without Bottlenecks:** Engineered to comfortably handle 2TB+ collections and 50,000+ files using SQLite composite indexing and asynchronous background indexing.
- **Makers-First Workflow:** Slicer deep links, Klipper/Moonraker 1-click uploads, physical mm bounding boxes, and multi-part assembly on a virtual build plate.
- **Clean Vector UI:** Modern dark aesthetic without clutter, built for clarity while you're designing or slicing.

---

### What's New in GyroidVault 2.0

If you're upgrading from v1.x, version 2.0 brings major architectural enhancements:

1. **Studio 2.0 & Multi-Part Assembly:** Inspect individual parts or render all project STL/3MF files together on the build plate with harmonic filament palette colors.
2. **Physical Millimeter Dimensions:** Automatic real-time bounding box measurements (`W × D × H mm`) in the 3D viewer.
3. **Background Library Scanner:** Asynchronous, non-blocking indexing with live UI status polling, concurrency locks, and memory safeguards.
4. **Calm 2-Column Model Detail:** Clean CAD-inspired layout separating 3D visualization, specs, unified file tables, and chronological print logs.
5. **Dynamic 2x2 Collages & ZIP Streaming:** Instant collection collages and browser-direct ZIP archive downloads.
6. **Hardened Security:** 256-bit cryptographic keys, parameterized SQL binding, strict filesystem path confinement, and IP auto-blocking.

---

### Wiki Navigation

Use the sidebar or links below to explore the documentation:

- [Installation (Unraid & Docker)](Installation-(Unraid-and-Docker)) — Step-by-step setup for Unraid, Docker Compose, and bare metal.
- [Usage & Features](Usage-and-Features) — Exploring Studio 2.0, multi-part assemblies, collages, and batch editing.
- [Slicer Integration](Slicer-Integration) — Setting up 1-click deep links for OrcaSlicer, Bambu Studio, PrusaSlicer, and Elegoo Slicer.
- [Settings & Administration](Settings-and-Administration) — User roles, Moonraker printers, SMTP, and IP security.
- [Troubleshooting & FAQ](Troubleshooting) — Solutions for common questions, large library scans, and WebGL tips.

---
*Built for the 3D printing community.*
