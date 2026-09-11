# Troubleshooting & FAQ

Encountering an issue or unexpected behavior? Here are solutions to common questions and setup checks.

---

### 1. I don't see any models after starting the container
- **Volume Mappings:** Verify that your `/library` Docker volume path accurately points to the directory containing your 3D files on the host machine.
- **Subfolder Structure:** GyroidVault recognizes folders containing 3D files (`.stl`, `.3mf`, `.step`, `.gcode`) as individual models. Ensure your files are arranged in subdirectories rather than dumped as loose files in the root.
- **Scan Status:** On a fresh install, head to **Settings → Maintenance** and check if a background scan is running or click **Scan for New Files**.

---

### 2. Can GyroidVault handle very large libraries (e.g. 2TB+)?
Yes! GyroidVault 2.0 is specifically optimized for large repositories:
- **Asynchronous Scanner:** Directory traversal yields to the event loop so the server remains fully responsive while indexing.
- **Throttled Commits:** Database writes occur every 1,000 items to prevent disk I/O bottlenecks.
- **300MB Archive Limit:** Compressed `.zip` archives larger than 300MB are cataloged without buffering their entire contents into RAM, avoiding Out-Of-Memory crashes.
- **Paginated Views:** The UI uses indexed database queries with pagination (24 items per page), keeping memory usage low whether you have 50 or 50,000 models.

---

### 3. The 3D viewer is slow or won't load
- **WebGL Hardware Acceleration:** Ensure hardware acceleration is enabled in your browser settings (`chrome://settings/system` or `edge://settings/system`).
- **High-Polygon Meshes:** Incredibly dense 3D scans (e.g. 50M+ polygons or files >200MB) can saturate browser WebGL memory. For massive raw scans, consider simplifying the mesh or opening directly in your desktop slicer.

---

### 4. "Open in Slicer" doesn't launch my application
- Make sure the slicer is installed on the computer you are browsing from (not the server!).
- Check if your browser blocked protocol handlers. When prompted the first time, make sure to check "Always allow".
- In your slicer's preferences, ensure URL scheme registration is enabled (e.g., OrcaSlicer Preferences → "Associate with file extensions & URL protocols").

---

### 5. Mac / Apple Silicon Users (`localhost` not responding)
If GyroidVault doesn't respond on `http://localhost:3457/` immediately after starting the container on macOS:
- Try navigating to `http://127.0.0.1:3457/` instead.
- This is a well-known Docker for Mac networking quirk where `localhost` IPv6 resolution clashes with port bindings.

---

### 6. Where can I report bugs or ask questions?
- **GitHub Issues:** [github.com/TeeCodeDev/GyroidVault/issues](https://github.com/TeeCodeDev/GyroidVault/issues)
- **Unraid Community:** Support thread in the Unraid Community Applications forum.
- **Official Website:** [gyroidvault.com](https://gyroidvault.com)
