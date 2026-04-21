# Fix Metadata

Fixes stale `FileType` and `FileSize` values in the Rekordbox database for tracks whose file path is correct but whose cached metadata doesn't match the actual file on disk.

Does **not** modify audio files — only the database entries.

---

## When to use this

- You converted files from one format to another and re-pointed the paths, but Rekordbox still shows the wrong format
- Files show incorrect sizes in Rekordbox
- Tracks appear to play but waveforms or BPM are wrong (often caused by a FileType mismatch)
- After using Relocate Tracks with a format change (e.g. MP3 → FLAC)

---

## What it does

For each active track in the Rekordbox DB:
1. Reads the file at `FolderPath`
2. Checks the actual file extension against the stored `FileType`
3. Checks the actual file size against the stored `FileSize`
4. If either has drifted, updates the DB record

FileType values used:

| Extension | FileType |
|-----------|----------|
| .mp3 | 1 |
| .m4a (AAC) | 4 |
| .wav | 5 |
| .flac | 6 |
| .aif / .aiff | 7 |
| .ogg | 8 |
| .wma | 9 |
| .mp4 | 10 |
| .alac | 11 |

---

## Usage

1. Close Rekordbox
2. Open rekordbox-tools → **Fix Metadata**
3. Click **Run** (no dry run needed — this is safe to run at any time)

---

## After running — important

**You must re-analyze tracks in Rekordbox after running Fix Metadata.**

Rekordbox caches waveform, BPM, and key data separately from file metadata. Updating FileType/FileSize tells Rekordbox what the file is, but does not re-read the audio. To refresh:

1. Open Rekordbox
2. Select the tracks that were updated
3. Right-click → **Analyze Tracks**

---

## Safety

A timestamped backup of `master.db` is created in `%APPDATA%\Pioneer\rekordbox\` before any writes.
