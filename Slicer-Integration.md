# Slicer Integration

GyroidVault includes a convenient "Open in Slicer" button. Instead of manually downloading a file, opening your slicer, and dragging it in, you can open it with a single click.

## How it works
GyroidVault uses custom protocol handlers (deep links) to communicate directly with the slicer software installed on your computer. When you click "Open in Slicer", GyroidVault tells the slicer to download the file from your GyroidVault instance and open it automatically.

## Supported Slicers

| Slicer | Status | Notes |
|---|---|---|
| **OrcaSlicer** | ✅ Fully supported | Works with any self-hosted URL |
| **Elegoo Slicer** | ✅ Fully supported | OrcaSlicer fork, same protocol |
| **Ultimaker Cura** | ✅ Fully supported | Registers `cura://` protocol at installation |

## Why is PrusaSlicer / Bambu Studio not listed?

**PrusaSlicer** has a hardcoded domain whitelist that only allows files from `printables.com`. Self-hosted URLs are blocked by the slicer itself, regardless of any configuration. This is a known limitation tracked by PrusaSlicer ([prusa3d/PrusaSlicer#14313](https://github.com/prusa3d/PrusaSlicer/issues/14313)).

**Bambu Studio** has a similar restriction, only accepting files from `makerworld.com`. Since GyroidVault is self-hosted, Bambu Studio will reject the download request.

**Creality Print** claims to support a custom URI scheme (`creality-print://`), but their Windows installer notoriously fails to register this protocol in the Windows Registry (especially for custom installation paths). Because this is a bug in the slicer's installation process that we cannot fix from the web, it has been removed from the supported list to prevent confusion.

These slicers work fine if you use the regular **Download** button in GyroidVault and then drag the file into the slicer manually.

## Setup
No setup required! As long as you have one of the supported slicers installed on your computer, your operating system already knows how to handle the protocol links.

Just click "Open in Slicer" on any STL or 3MF file. Your browser may ask for permission the first time ("Do you want to allow this website to open OrcaSlicer?"). Check the box to always allow it, and you're good to go.

### A quick note on large files
If you click "Open in Slicer" on a large file (e.g. 100MB+), it may take a few seconds to download in the background before the slicer opens. Just be patient — it's working!
