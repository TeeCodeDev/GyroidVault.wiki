# Settings & Administration

GyroidVault gives you full control over who has access to your library and how the system communicates. You can find these options in the Settings menu (assuming you are logged in as an administrator).

## User Management
By default, GyroidVault is a private vault. You can create additional user accounts if you want to share access with family members or friends, and assign them specific roles to control what they can do:

- **Admin**: Has full access to everything. Can change system settings, manage users, and delete any file. (Note: The first registered user automatically becomes the Admin).
- **Uploader**: Can upload new models, and edit/delete their *own* models and files.
- **Viewer**: A read-only role. Viewers can browse the library, preview models in 3D, and download files, but all upload, edit, and delete buttons are completely hidden from their interface.

To manage users:
- Go to the **Users** section in the settings (requires Admin role).
- You can add new users and give them their own login credentials.
- This is great if multiple people in your household use the 3D printer and need access to the library.

## System & Privacy Settings
In GyroidVault, you have granular control over how public your library is via the **System** tab in your settings:

- **Enable Open Registration**: When enabled, anyone visiting your Vault can create an account via the Register tab on the login screen. Disabling this hides the register option, ensuring only you can manually invite/create users.
- **Private Instance Mode**: By default, GyroidVault is public to anyone on your network. If you enable Private Instance Mode, unauthenticated guests will be forced to a full-screen login prompt. They will not be able to browse or view any models until they log in.

## Printer Configuration (Moonraker / Klipper)
GyroidVault allows you to connect directly to your 3D printers via the **Printers** settings tab (Admin only).
- You can add multiple Klipper/Moonraker instances by specifying their Name and IP/URL (e.g., `http://192.168.1.100`).
- If your printer requires an API Key for remote access, you can securely enter it here.
- Once configured, all users can use the "Send to Printer" button on G-Code files to push prints directly to the machine's `gcodes` folder.

## Public Sharing & Direct Links
By default (if Private Instance Mode is OFF), anyone who can access the web interface can browse your entire collection. User accounts are only required to *manage* the vault (upload, edit, delete).

When you use the **Share** button on a model, it generates a direct, clean link to that specific item. This is purely for convenience: if you want to show a specific model to a friend, you can just send them the link and they will land exactly on the right page without having to search through your whole library.

## SMTP (Email) Settings
GyroidVault can send email notifications (like password resets or system alerts). To enable this, you need to configure your SMTP server details.

- Head to the **SMTP Settings** panel.
- Enter your email provider's SMTP host (e.g., `smtp.gmail.com`), port (usually `587` or `465`), and your credentials.
- You can use standard email providers, or your own self-hosted mail server if you're running one.
