# Slicer Integration & Deep Linking

GyroidVault provides seamless desktop slicer integration. Instead of manually downloading STL/3MF/STEP files, opening your slicer application, and navigating file pickers, you can launch models directly into your slicing environment with 1 click.

---

## How It Works

GyroidVault utilizes desktop URI protocol schemes registered by your slicing software during installation. When you click an **Open in Slicer** button, your browser dispatches an OS-level signal telling the slicer to fetch the file directly from GyroidVault's HTTP endpoint—including files stored inside .zip archives.

---

## Supported Slicers & Protocols

| Slicer | Protocol Scheme | Status | Compatibility Notes |
|---|---|---|---|
| **OrcaSlicer** | `orcaslicer://open?file=` | ✅ Fully Supported | Excellent self-hosted support. Accepts direct LAN URLs without restriction. |
| **Bambu Studio** | `bambustudio://open?file=` | ✅ Fully Supported | **On-the-Fly 3MF Packaging:** Because Bambu Studio expects `.3mf` packages, GyroidVault automatically wraps raw `.stl` files into a valid `.3mf` stream on the fly. |
| **Creality Print (v2.3.0)** | `crealityprint://open?file=` | ✅ Fully Supported | Compatible with Creality Print 5.x+ protocol associations. |
| **Elegoo Slicer** | `orcaslicer://open?file=` | ✅ Fully Supported | Forked from OrcaSlicer; fully compatible with the same protocol handler. |
| **Ultimaker Cura** | `cura://open?file=` | ✅ Supported | Automatically handles STL/3MF protocol associations. |
| **PrusaSlicer** | `prusaslicer://open?file=` | ⚠️ Domain Gated | PrusaSlicer enforces an upstream domain whitelist (`printables.com`) in certain builds unless local URLs are enabled in PrusaSlicer preferences. |

---

## Setting Your Preferred Slicer

1. Open **Settings → General** (or select from your user profile / slicer dropdown on any model detail page).
2. Choose your **Default Slicer** (OrcaSlicer, Bambu Studio, Creality Print, Elegoo Slicer, Cura, or PrusaSlicer).
3. GyroidVault will display a dedicated 1-click launch button for your preferred slicer across all model detail pages.

---

## First-Time Browser Prompt

The first time you click an "Open in Slicer" link:
1. Your web browser (Chrome, Firefox, Edge, Safari) will display a security dialog:
   *"Open Bambu Studio / OrcaSlicer / Creality Print? This site is trying to open an application."*
2. Check the box **"Always allow <your-vault-address> to open links of this type"**.
3. Click **Open**. Future clicks will launch your slicer instantly.

---

## Large Files & Slicer Pre-Caching

For large CAD assemblies or high-density organic sculpts (100MB+):
- Your browser hands the streaming URL directly to your desktop slicer.
- Depending on your local network speed, your slicer may take 2–5 seconds to download and parse the geometry before displaying it on the virtual bed.
