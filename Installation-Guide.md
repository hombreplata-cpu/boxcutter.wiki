# Installation Guide

This page walks through installing rekordbox-tools from scratch on a Windows PC. The whole process takes about 5 minutes.

---

## Prerequisites

You need three things before you start:

### 1. Windows 10 or 11
The app is built and tested on Windows. macOS is not supported.

### 2. Python 3.9 or higher

Download from [python.org](https://www.python.org/downloads/) and run the installer.

> **Critical:** On the first screen of the Python installer, check the box that says **"Add Python to PATH"** before clicking Install.
>
> If you skip this, the installer won't find Python and you'll need to uninstall and reinstall Python with that box checked.

To check if Python is already installed and on PATH, open a terminal (Win+R → `cmd`) and run:
```
python --version
```
You should see something like `Python 3.11.9`. If you get "not recognized", Python isn't on PATH.

### 3. Rekordbox 7 installed and launched at least once

The app reads and writes Rekordbox's `master.db` database. That file is only created the first time Rekordbox launches, so Rekordbox must be installed and opened at least once before rekordbox-tools will work.

---

## Step 1 — Download

1. Go to the [Releases page](https://github.com/hombreplata-cpu/rekordbocks/releases/latest)
2. Under **Assets**, click **Source code (zip)**
3. Extract the ZIP anywhere — `Desktop\rekordbox-tools` or `C:\Tools\rekordbox-tools` both work well

---

## Step 2 — Run install.bat

Inside the extracted folder, double-click **`install.bat`**.

The installer will:
1. Confirm Python is installed and show you the version
2. Install `flask`, `pyrekordbox`, and `mutagen` via pip
3. Verify all imports succeed
4. Run the one-time **SQLCipher key setup** (see below)

### About the SQLCipher setup

Rekordbox encrypts its database with SQLCipher. The `pyrekordbox` library handles decryption automatically, but it needs a one-time setup step to locate the encryption key on your system.

The installer runs `python -m pyrekordbox install-sqlcipher` for you. You'll see output from that command — as long as there are no error messages at the end, it worked.

If this step fails, see the [[Troubleshooting]] page.

---

## Step 3 — Launch

Double-click **`start.bat`** inside the rekordbox-tools folder.

- A terminal window opens (keep it open — it's the server)
- Your browser opens automatically at `http://localhost:5000`

To stop the server, close the terminal window or click inside it and press `Ctrl+C`.

> **Tip:** Right-click `start.bat` → Send to → Desktop (create shortcut) for quick daily access.

---

## Step 4 — First-run setup

On your first visit you'll see the **Setup** screen. Enter:

| Field | What to enter | Default location |
|-------|---------------|-----------------|
| Database path | Full path to `master.db` | `C:\Users\YourName\AppData\Roaming\Pioneer\rekordbox\master.db` |
| Music folder | Root folder where your audio files live | Wherever you keep your music |

You can paste paths directly — if you use Windows Explorer's "Copy as path", the surrounding quotes are stripped automatically.

These settings are saved to `~/.rekordbox_tools_config.json` and pre-filled on every future launch.

---

## Updating

To update to a newer version:

1. Download the new release ZIP
2. Extract it over your existing folder (or to a new folder)
3. Run `install.bat` again — it will update any packages that need it
4. Your config file (`~/.rekordbox_tools_config.json`) is stored separately and is not affected

---

## Uninstalling

1. Delete the rekordbox-tools folder
2. Delete `~/.rekordbox_tools_config.json` if you want to remove saved paths
3. The Python packages installed by `install.bat` remain on your system — to remove them: `pip uninstall flask pyrekordbox mutagen`

No registry entries, no system files modified.
