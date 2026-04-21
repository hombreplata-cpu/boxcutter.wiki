# Relocate Tracks

Re-points track file paths in the Rekordbox database from an old location to a new one. Designed for DJs who are upgrading file formats (e.g. MP3 → FLAC), reorganising folders, or recovering from a drive rename.

**All cues, beatgrids, hot cues, loops, and playlist memberships are preserved** — only the file path stored in the DB changes.

---

## When to use this

- You've downloaded FLAC versions of tracks you had as MP3s and want Rekordbox to point to the FLACs
- You moved your music folder to a different drive or path
- You reorganised your folder structure and now have broken tracks (greyed out in Rekordbox)
- You renamed or re-tagged files and the paths no longer match

---

## How it works

The tool scans all tracks in the Rekordbox DB whose path starts with your **Source folder**. For each one, it tries to find a match in your **Target folder** using seven passes, in order:

| Pass | Strategy |
|------|----------|
| 1 | Exact filename match |
| 2 | `Title - Artist` pattern |
| 3 | `Artist - Title` pattern |
| 4 | Passes 2+3 with mix/version suffixes stripped |
| 5 | Numeric prefix stripped (e.g. `00 - `, `001_`) |
| 6 | Title substring search |
| 7 | Fuzzy normalized match (separators and brackets collapsed) |

If a match is found, the DB path is updated. If no match is found, the track is listed as unmatched in the report.

---

## Usage

1. Close Rekordbox
2. Open rekordbox-tools → **Relocate Tracks**
3. Enter your **Source folder** (where tracks currently point) and **Target folder** (where the new files are)
4. Click **Dry Run** first — review the matches
5. If the matches look correct, click **Run**

---

## Options

**Prefer Extension (`--prefer-ext`)**

If multiple files in the target folder match the same track name (e.g. both `Track.mp3` and `Track.flac` exist), this option lets you specify which format to prefer. Enter the extension without the dot (e.g. `flac`).

Without this option, the first match found wins — which may not always be the format you want.

---

## After running

- Open Rekordbox
- All previously broken tracks should now be linked
- No re-analysis needed (waveform/BPM/key data is unchanged)

---

## Safety

A timestamped backup of `master.db` is created in `%APPDATA%\Pioneer\rekordbox\` before any writes. To restore: close Rekordbox, copy the backup over `master.db`, relaunch Rekordbox.
