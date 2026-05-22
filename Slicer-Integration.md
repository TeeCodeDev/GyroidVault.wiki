# Slicer Integration

One of my favorite features of GyroidVault is the "Send to Slicer" button. Instead of downloading a file to your downloads folder, then opening your slicer, and then dragging it in... you can just click one button.

## How it works
GyroidVault uses custom protocol handlers to talk directly to the slicer software installed on your computer. 

Currently supported slicers:
- Bambu Studio
- PrusaSlicer
- Orca Slicer

## Setup
Actually, there is no real setup required! As long as you have the slicer installed on your computer, your operating system already knows how to handle the links.

Just click the "Open in [Slicer]" button on any model page. Your browser will probably ask you for permission ("Do you want to allow this website to open Bambu Studio?"). Check the box to always allow it, and you're good to go.

### A quick note on large files
If you click send to slicer on a massive 100MB 3MF file, it might take a few seconds to download in the background before the slicer pops up. Just be patient, it's working!
