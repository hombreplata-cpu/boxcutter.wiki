# Library Cleanup

Scans your music folder on disk and identifies audio files that are **not referenced by any active track in Rekordbox**. Moves them to a review folder so you can decide what to keep.

Files are **never permanently deleted** — always moved first.

---

## When to use this

- After running Relocate Tracks — the old MP3s are now orphans on disk
- After removing tracks from Rekordbox — the files remain on disk
- Periodic library hygiene — find files that slipped in and were never imported

---

## What it does

1. Reads all active track paths from the Rekordbox database
2. Scans every audio file in your music folder
3. Any file not in the DB list is moved to a `DELETE` folder on your Desktop for review

---

## Usage

1. Close Rekordbox
2. Open rekordbox-tools → **Library Cleanup**
3. Enter your **music folder** path
4. Click **Dry Run** first — review the list of files that would be moved
5. If the list looks correct, click **Run**

---

## After running

Check the `Desktop\DELETE` folder before emptying it. If you spot anything that shouldn't be there, move it back — nothing has been permanently deleted.

When you're satisfied, empty the DELETE folder.

---

## Supported file types

MP3, FLAC, WAV, AIFF, AIF, M4A, ALAC, OGG, WMA, MP4

---

## Safety

This tool never calls `delete` on any file. It only calls `move`. The DELETE folder acts as a recycle bin you review before emptying.
