# Slicer Integration & Deep Linking

GyroidVault provides seamless desktop slicer integration. Instead of manually downloading STL/3MF files, opening your slicer application, and navigating file pickers, you can launch models directly into your slicing environment with 1 click.

---

## How It Works

GyroidVault utilizes desktop URI protocol schemes registered by your slicing software during installation. When you click an "Open in Slicer" button, your browser dispatches an OS-level signal telling the slicer to fetch the file directly from GyroidVault's HTTP endpoint.

---

## Supported Slicers & Protocols

| Slicer | Protocol Scheme | Status | Compatibility Notes |
|---|---|---|---|
| **OrcaSlicer** | `orcaslicer://open?file=` | ✅ Fully Supported | Excellent self-hosted support. Accepts direct LAN URLs without restriction. |
| **Elegoo Slicer** | `orcaslicer://open?file=` | ✅ Fully Supported | Forked from OrcaSlicer; fully compatible with the same protocol handler. |
| **Bambu Studio** | `bambustudio://open?file=` | ⚠️ Partial | Supported via standard URI handler. Slicer will open and attempt download. |
| **PrusaSlicer** | `prusaslicer://` | ⚠️ Domain Gated | PrusaSlicer enforces an upstream domain whitelist (printables.com) in certain builds. If restricted, use GyroidVault's direct **Download** button and drag into the slicer. |
| **Ultimaker Cura** | `cura://` | ✅ Supported | Automatically handles STL protocol associations. |

---

## Setting Your Preferred Slicer

1. Click your profile avatar / username in the top right header.
2. Select your **Preferred Slicer** (OrcaSlicer, Bambu Studio, PrusaSlicer, Elegoo Slicer, or Cura).
3. GyroidVault will prioritize your chosen slicer across all model file cards and detail views.

---

## First-Time Browser Prompt

The first time you click an "Open in Slicer" link:
1. Your web browser (Chrome, Firefox, Edge, Safari) will display a security dialog:
   *"Open OrcaSlicer? This site is trying to open an application."*
2. Check the box **"Always allow <your-vault-address> to open links of this type"**.
3. Click **Open**. Future clicks will launch your slicer instantly.

---

## Large Files & Slicer Pre-Caching

For large CAD assemblies or high-density organic sculpts (100MB+):
- Your browser requests the file and hands the streaming stream to your slicer.
- Depending on your local network speed, your slicer may take 2-5 seconds to download and parse the geometry before displaying it on the virtual bed.
