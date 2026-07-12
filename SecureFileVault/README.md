# SecureFileVault
**Author:** Afnan Ijaz

---

## Project Overview
SecureFileVault is a web-based encrypted file storage system built with Flask. Users register
and log in with password + TOTP-based two-factor authentication, then upload files which are
encrypted with AES before being stored, and decrypted on demand when downloaded.

**Tech stack:** Python · Flask · `cryptography` (AES) · `bcrypt` · `pyotp` (2FA) · `qrcode`

---

## Features
- User registration and login with hashed passwords (bcrypt)
- Two-factor authentication (TOTP) with QR code setup for authenticator apps
- Per-user encrypted vault — each user's files are stored in their own folder
- AES encryption/decryption of files on upload/download (`cryptography` library, AES-CFB mode)
- Activity logging
- Simple Flask web dashboard for managing vault files

---

## How Encryption Works
- On first run, a random 256-bit AES key is generated and stored locally (`data/key.bin`).
- Each file is encrypted with AES in CFB mode, using a random IV per file, before being written
  to `vault_files/<username>/`.
- Files are decrypted back on demand when the user downloads them from their vault.

> **Security note:** The encryption key and user credential store are intentionally excluded from
> this repository (see `.gitignore`). These are generated automatically the first time the app
> runs — they should never be committed to version control, since anyone with the key could
> decrypt every file in the vault.

---

## How to Run
1. Install Python 3.10+.
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Run the app:
   ```bash
   python app.py
   ```
4. Open `http://localhost:5000` in your browser.
5. Register a new account (you'll get a QR code to scan with an authenticator app for 2FA),
   then log in and start uploading files to your vault.

---

## File Structure
```
SecureFileVault/
├── app.py             # Flask routes — register, login, dashboard, upload/download
├── auth.py             # Password hashing, TOTP generation & verification
├── config.py           # Paths for vault, data, and log files
├── crypto_utils.py     # AES key generation, file encryption/decryption
├── logger.py            # Activity logging
├── main.py              # CLI entry point
├── requirements.txt
├── templates/            # HTML templates (login, register, dashboard)
├── static/                # CSS
├── data/                  # (generated at runtime — not included) user store & encryption key
├── logs/                   # (generated at runtime — not included) activity log
└── vault_files/            # (generated at runtime — not included) per-user encrypted files
```

---

## Key Concepts Demonstrated
- Symmetric encryption (AES) applied to real file storage, not just toy strings
- Secure password storage with bcrypt hashing
- Two-factor authentication implementation with TOTP
- Separation of application code from runtime-generated secrets/data
