# Installation Guide

GyroidVault is packaged as a lightweight Docker container designed to run seamlessly on Unraid, Docker Compose, TrueNAS, Synology, or any Linux/Mac/Windows Docker host.

---

## 1. Unraid Setup (Recommended)

Installing GyroidVault on Unraid takes less than a minute through **Community Applications (CA)**:

1. Open your Unraid WebGUI and head to the **Apps** tab.
2. Search for **GyroidVault** in the search bar.
3. Click **Install**.
4. The template comes pre-configured. Ensure your volume paths match your storage layout:
   - **AppData (`/app/data`)**: Map to `/mnt/user/appdata/gyroidvault`. This holds your SQLite database, custom settings, and generated thumbnails.
   - **Library (`/library`)**: **Most important mapping!** Point this to the root share where your 3D models live (e.g. `/mnt/user/3Dprints` or `/mnt/user/data/models`).
   - **WebUI Port**: Default container port is `3000`, typically mapped to host port `3457` (or any free port you prefer).
5. Click **Apply**. Unraid will download the image and launch the container.

> 💡 **Read Permissions:** GyroidVault reads your 3D files non-destructively. Ensure the container has read permissions on your 3D models share.

---

## 2. Docker Compose

For Debian, Ubuntu, TrueNAS SCALE, or homelab Docker setups, Docker Compose is the most convenient method:

```yaml
services:
  gyroidvault:
    image: ghcr.io/teecodedev/gyroidvault:latest
    container_name: gyroidvault
    ports:
      - "3457:3000"
    volumes:
      - ./data:/app/data
      - /mnt/storage/3dprints:/library
    environment:
      - NODE_ENV=production
      - PORT=3000
      - LIBRARY_PATH=/library
    restart: unless-stopped
```

Run:
```bash
docker compose up -d
```
Then open your browser to `http://<your-server-ip>:3457`.

---

## 3. Standard Docker CLI (`docker run`)

```bash
docker run -d \
  --name=gyroidvault \
  -p 3457:3000 \
  -v /path/to/appdata:/app/data \
  -v /path/to/your/3dprints:/library \
  -e LIBRARY_PATH=/library \
  --restart unless-stopped \
  ghcr.io/teecodedev/gyroidvault:latest
```

---

## 4. Large Libraries & 2TB+ Performance Tips

GyroidVault 2.0 features an asynchronous background scanner designed specifically for large model repositories:
- **Non-blocking indexing:** Scanning runs in the background without freezing the UI or web server.
- **Throttled database commits:** Changes are persisted to SQLite every 1,000 items to avoid disk saturation.
- **In-memory archive safety:** Archives exceeding 300MB are safely cataloged without unzipping into RAM, preventing Out-Of-Memory (OOM) crashes.
- **First Scan:** On initial boot with a multi-terabyte library, the scanner will index models in the background. You can monitor live progress under **Settings → System Settings → Scan Status**.

---

## 5. First Boot & Admin Setup

1. Once the container is running, open `http://<server-ip>:3457`.
2. The very first user account registered on a fresh instance is automatically granted the **Administrator** role.
3. No registration token or invite code is needed for this initial admin account.
