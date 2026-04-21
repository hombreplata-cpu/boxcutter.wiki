# Troubleshooting

---

## Installation problems

### "Python not found" or "'python' is not recognized"

Python is not on your system PATH.

**Fix:** Uninstall Python, then reinstall from [python.org](https://www.python.org/downloads/). On the **first screen** of the installer, check **"Add Python to PATH"** before clicking Install. Then run `install.bat` again.

---

### SQLCipher setup fails

The `python -m pyrekordbox install-sqlcipher` step failed.

**Try these in order:**

1. Make sure Rekordbox 7 has been installed and launched at least once — the key only exists after first launch
2. Run the command manually in a terminal (Win+R → `cmd`):
   ```
   python -m pyrekordbox install-sqlcipher
   ```
3. If you get a permissions error, run the terminal as Administrator
4. If it still fails, open an [issue on GitHub](https://github.com/hombreplata-cpu/rekordbocks/issues) with the full error output

---

### pip install fails

**Try:**
```
python -m pip install --upgrade pip
python -m pip install flask pyrekordbox mutagen
```

If you're behind a corporate proxy, you may need to configure pip's proxy settings.

---

## Launch problems

### App won't start / "Address already in use"

Port 5000 is occupied by another process.

**Find what's using it:**
```
netstat -ano | findstr :5000
```

Note the PID in the last column, then kill it in Task Manager, or:
```
taskkill /PID <pid> /F
```

---

### Browser doesn't open automatically

Navigate to `http://localhost:5000` manually. The server is running if the terminal window is open.

---

## Tool problems

### "Rekordbox is open" warning appears

Close Rekordbox completely before running any tool. The red banner disappears automatically once Rekordbox is no longer running.

---

### Relocate Tracks misses files

The seven-pass fuzzy matcher is quite broad, but some files may not match if:
- The filename format is unusual (no artist/title info in the name)
- There are significant encoding differences (special characters)

**Try:** Enable the `--prefer-ext` option to prioritise a specific format when multiple candidates exist.

For stubborn mismatches, check whether the file exists in the target folder and whether the name is reasonable from an artist/title perspective. You can also manually update paths in Rekordbox (right-click → Relocate).

---

### Something changed that shouldn't have

Restore from a backup:

1. Close Rekordbox
2. Navigate to `%APPDATA%\Pioneer\rekordbox\`
3. Find the timestamped backup created just before your last operation (format: `master_YYYYMMDD_HHMMSS.db`)
4. Copy that file and rename it to `master.db`, overwriting the current one
5. Relaunch Rekordbox

Each tool also has a "Something broke?" panel at the bottom of its page with these same steps.

---

### Fix Metadata ran but tracks still show wrong format in Rekordbox

You need to re-analyze the tracks. In Rekordbox:
1. Select the affected tracks
2. Right-click → **Analyze Tracks**

This is required because Rekordbox caches waveform/BPM/key data separately from file metadata — Fix Metadata updates the DB record, but Rekordbox's analysis cache needs a manual refresh.

---

## Still stuck?

Open an issue on GitHub: [github.com/hombreplata-cpu/rekordbocks/issues](https://github.com/hombreplata-cpu/rekordbocks/issues)

Include:
- What you were trying to do
- What happened instead
- The full text of any error messages
- Your Windows version and Python version (`python --version`)
