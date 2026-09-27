# Settings & Administration

GyroidVault provides system administrators with fine-grained control over library indexing, user roles, printer connections, security posture, and maintenance. Access these panels by clicking **Settings** in the sidebar.

---

## 1. General & Library Settings

Under the **General** tab:
- **Scan & Index ZIP Archives (v2.1.1 / v2.2.0):**
  - **Enabled (Default):** The scanner inspects inside .zip archives (up to 300MB) and indexes the 3D models inside so they can be viewed in 3D and streamed directly to your slicer without unpacking the archive on disk.
  - **Disabled:** .zip files are treated as regular downloadable attachments without deep-scanning their internal contents.
  - *Note:* System toggles in Settings auto-save immediately with a confirmation toast when switched.
- **Default Library View Mode:** Choose whether users land in the indexed **All Models (Grid/List)** view or **Folder Explorer (Browse)**.
- **Default Slicer:** Configure the primary slicer button shown on model pages (OrcaSlicer, Bambu Studio, PrusaSlicer, Elegoo Slicer, or Cura).

---

## 2. User Management & Roles (RBAC)

GyroidVault supports multi-user environments with Role-Based Access Control:

| Role | Permissions |
|---|---|
| **Admin** | Full system control. Can alter global settings, manage all users, review security logs, unblock IPs, and modify/delete any model. The first registered user is automatically an Admin. |
| **Uploader** | Can upload new models, edit tags/categories, bulk-assign categories/tags, and manage their own models and files. Cannot alter global system or security settings. |
| **Viewer** | Read-only mode. Can browse public models, preview 3D geometries, and download files. All editing, bulk selection, deletion, and upload controls are hidden. |

To invite users:
- Navigate to **Settings → Users**.
- If SMTP is configured, send email invitations directly, or generate registration tokens for manual sign-up.

---

## 3. Security & Access Control

Under the **Security** tab:
- **Private Instance Mode:** When enabled, unauthenticated visitors cannot view any models or library endpoints—they are immediately greeted with a login prompt. Ideal for private homelabs.
- **Allow Public Registration:** Toggle whether new users can register without an invite token.
- **Blocked IP Addresses:** GyroidVault actively protects against brute-force login attacks using rate-limiting (server/middleware/rateLimit.js). Flagged IPs with excessive failed attempts are listed here and can be unblocked with a single click.
- **256-Bit Cryptographic Security:** Session secrets and tokens are cryptographically derived and persisted locally in SQLite, ensuring logins survive container restarts.

---

## 4. Printer Configuration (Moonraker / Klipper)

Connect your 3D printers directly to GyroidVault:
1. Go to **Settings → Printers**.
2. Click **Add Printer** and specify:
   - **Printer Name:** (e.g., Voron 2.4, Ender 3 V3, Klipper Rig)
   - **Moonraker URL:** (e.g., http://192.168.1.150:7125)
   - **API Key:** Optional Moonraker authorization key.
3. Once configured, a **Send to Printer** button appears alongside G-Code files on model detail pages.

---

## 5. Library Maintenance, Sync & Duplicates

Under the **Maintenance** tab:
- **Duplicate File Finder:** Scans your 3D library using SHA-256 cryptographic hashes to identify identical files stored across different folders.
- **Library Rescan & Hourly Disk Sync:** Trigger an immediate background scan of your /library path, or rely on the automatic background watcher and optimized hourly batched disk synchronization (server/services/backgroundTasks.js).
- **System Logs:** Review recent server activity, scanning milestones, and security events.

---

## 6. SMTP & Email Notifications

Configure outgoing mail for password resets and user onboarding:
- Go to **Settings → SMTP & Mail**.
- Enter your SMTP Host, Port (587 for STARTTLS or 465 for SSL), and credentials.
- Test your configuration using the **Send Test Email** button before saving.