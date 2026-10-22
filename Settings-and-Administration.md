# Settings & Administration

GyroidVault provides system administrators with fine-grained control over library indexing, user roles, interface customization, printer connections, security posture, and data backups. Access these panels by clicking **Settings** in the sidebar.

---

## 1. User Interface & Customization (v2.3.0)

Under the **User Interface** tab, you can personalize the visual theme and toggle modular application features:

- **Theme Picker:** Choose from 6 custom UI themes:
  - **Dark Glass (Default):** Calm translucent glass aesthetic with subtle ambient glow.
  - **Slate:** Neutral dark gray workspace.
  - **Midnight:** Deep navy dark theme.
  - **Light Mode:** High-readability bright interface.
  - **OLED High Contrast:** True pure black (`#000000`) theme optimized for OLED displays and maximum contrast.
  - **Cyberpunk:** Neon accents and hyper-saturated dark terminal tones.
- **Accent Color Palette:** Customize interactive highlights across the app with 6 preset accent colors: Cyan (Electric), Blue, Emerald (Green), Purple, Amber, and Rose.
- **Default Landing Page:** Configure where users arrive when opening the vault:
  - **All Models (Grid/List View)** (Default)
  - **Folder Explorer (Browse)**
  - **Collections**
- **Modular Feature Toggles:** Clean up your interface by disabling features you don't use:
  - **Organization:** Toggle Categories, Collections, Tags, and Favorites.
  - **Navigation:** Toggle Folder Explorer (Browse), Statistics, and Format Pills.
  - **Workflow:** Toggle Print History / Materials, Public Share Links, and Moonraker Printers.
  - *Note:* When a module is turned off, its sidebar entries, card badges, and toolbar controls hide automatically across the UI.

---

## 2. Library Storage & Scanning Engine

Under the **System** tab:

- **Library Scan & Grouping Method (v2.3.0):**
  - **Folder Mode (Recommended):** Treats each subfolder as a single unified 3D model. Ideal for multi-part prints, assemblies, and projects containing multiple STL/3MF files in one folder.
  - **File Mode (Individual Files):** Treats each standalone 3D file as its own model. Files sharing the same base name (e.g., `model.stl`, `model.png`, `model.gcode`) are automatically linked as thumbnails and companion files.
- **Auto-Scan Interval (Hours):**
  - Determines how frequently GyroidVault scans your disk for new files and folders. Default is 24 hours. Set to `0` to disable automated background scanning.
- **Auto-Sync Interval (Hours) (v2.3.0 / Issue #83):**
  - Determines how often GyroidVault validates database records against the filesystem to prune deleted files.
  - **Spin-Down Friendly (Unraid / NAS):** Set to `0` to completely disable automated disk synchronization. This prevents mechanical hard drives from waking up hourly from low-power sleep mode. Default is 1 hour.
- **Scan & Index ZIP Archives:**
  - **Enabled (Default):** The scanner inspects inside .zip archives and indexes the 3D models inside so they can be viewed in 3D and streamed directly to your slicer without manual unpacking.
  - **Disabled:** .zip files are treated as regular downloadable attachments without deep-scanning internal contents.

---

## 3. Backup & Data Protection (v2.3.0)

Under the **System** tab:

- **1-Click Database & Thumbnail Archive:**
  - Click **Download Backup (.zip)** to instantly generate and download a complete compressed snapshot of your SQLite database (`gyroidvault.db`), user accounts, tags, collections, print logs, and custom uploaded thumbnail images.
  - Keeps backups lightweight and portable by omitting giant 3D file directories.

---

## 4. User Management & Roles (RBAC)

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

## 5. Security & Single Sign-On (OIDC SSO)

Under the **Security** tab:

### OpenID Connect (OIDC / SSO) (v2.3.0)
Integrate GyroidVault with your identity provider (Authentik, Keycloak, Authelia, Okta):
- **Enable OIDC Single Sign-On:** Toggles the OIDC login button on the login screen.
- **Issuer URL:** Your IdP's OpenID discovery endpoint (e.g., `https://auth.example.com/application/o/gyroidvault/`).
- **Client ID & Client Secret:** OAuth2 client credentials generated in your IdP.
- **Role Claim:** JSON token path to extract user roles/groups (defaults to `groups`).
- **Admin Group Name:** Group name that grants Administrator privileges (defaults to `gyroidvault-admins`).
- **Custom Button Label:** Text displayed on the SSO button (defaults to `Sign in with SSO`).

### General Security Toggles
- **Private Instance Mode:** When enabled, unauthenticated visitors cannot view any models or library endpoints—they are greeted with a login prompt immediately.
- **Allow Public Registration:** Toggle whether new users can register without an invite token.
- **Blocked IP Addresses:** GyroidVault protects against brute-force login attacks using rate-limiting. Flagged IPs with excessive failed attempts are listed here and can be unblocked with a single click.

---

## 6. Printer Configuration (Moonraker / Klipper)

Connect your 3D printers directly to GyroidVault:
1. Go to **Settings → Printers**.
2. Click **Add Printer** and specify:
   - **Printer Name:** (e.g., Voron 2.4, Bambu X1C, Ender 3 V3, Klipper Rig)
   - **Moonraker URL:** (e.g., `http://192.168.1.150:7125`)
   - **API Key:** Optional Moonraker authorization key.
3. Once configured, a **Send to Printer** button appears alongside G-Code files on model detail pages.

---

## 7. Library Maintenance, Sync & Duplicates

Under the **Maintenance** tab:
- **Duplicate File Finder:** Scans your 3D library using SHA-256 cryptographic hashes to identify identical files stored across different folders.
- **Trigger Library Rescan:** Start an immediate non-blocking scan of your `/library` directory.
- **System Logs:** Review recent server activity, scanning milestones, and security events.

---

## 8. SMTP & Email Notifications

Configure outgoing mail for password resets and user onboarding:
- Go to **Settings → SMTP & Mail**.
- Enter your SMTP Host, Port (587 for STARTTLS or 465 for SSL), and credentials.
- Test your configuration using the **Send Test Email** button before saving.
