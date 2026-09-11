# Settings & Administration

GyroidVault provides system administrators with fine-grained control over user roles, printer connections, security posture, and library maintenance. Access these panels by clicking the **Settings** icon in the sidebar (Admin access required for most tabs).

---

## 1. User Management & Roles

GyroidVault supports multi-user environments with Role-Based Access Control (RBAC):

| Role | Permissions |
|---|---|
| **Admin** | Full system control. Can alter global settings, manage all users, review security logs, unblock IPs, and modify/delete any model. The first registered user is automatically an Admin. |
| **Uploader** | Can upload new models, edit tags/categories, and manage their own models and files. Cannot alter global system or security settings. |
| **Viewer** | Read-only mode. Can browse public models, preview 3D geometries, and download files. All editing, deletion, and upload controls are stripped from the interface. |

To invite users:
- Navigate to **Settings → Users**.
- If SMTP is configured, send email invitations directly.
- Alternatively, generate registration tokens for manual sign-up.

---

## 2. Security & Access Control

Under the **Security** tab:
- **Private Instance Mode:** When enabled, unauthenticated visitors cannot view any models or library endpoints—they are immediately greeted with a login prompt. Perfect for private homelabs and internal networks.
- **Open Registration:** Toggle whether anyone with access to the URL can create an account, or require admin invitations.
- **Blocked IP Addresses:** GyroidVault actively protects against brute-force login attacks using rate-limiting. Flagged IPs with excessive failed attempts are listed in this panel. Administrators can review timestamps, violation reasons, and unblock IPs with a single click.
- **256-Bit Cryptographic Security:** Session secrets and tokens are cryptographically derived and persisted locally in SQLite, ensuring logins survive container restarts.

---

## 3. Printer Configuration (Moonraker / Klipper)

Connect your 3D printers directly to GyroidVault:
1. Go to **Settings → Printers**.
2. Click **Add Printer** and specify:
   - **Printer Name:** (e.g., `Voron 2.4`, `Ender 3 V3`, `Bambu X1C / OctoPrint`)
   - **Moonraker URL:** (e.g., `http://192.168.1.150:7125`)
   - **API Key:** Optional Moonraker authorization key if authentication is enabled on your printer.
3. Once configured, a **"Send to Printer"** button appears alongside all G-Code files on model detail pages. Slices are pushed directly to the printer's SD card / internal storage without leaving your browser.

---

## 4. Library Maintenance & Duplicates

Under the **Maintenance** tab:
- **Duplicate File Finder:** Scans your entire 3D library using SHA-256 cryptographic hashes. Identifies identical 3D models stored across different folders or collections, allowing you to reclaim valuable storage space.
- **Library Rescan:** Trigger an immediate background scan of your `/library` path. Monitor live progress (folders traversed, models indexed, files cataloged) with the ability to pause or cancel.
- **System Logs:** Review recent server activity, scanning milestones, and background task outputs.

---

## 5. SMTP & Email Notifications

Configure outgoing mail for password resets and user onboarding:
- Go to **Settings → SMTP & Mail**.
- Enter your SMTP Host (e.g., `smtp.gmail.com`, `mail.yourdomain.com`), Port (`587` for STARTTLS or `465` for SSL), and credentials.
- Test your configuration using the **Send Test Email** button before saving.
