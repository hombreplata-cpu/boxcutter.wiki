# Remove Missing

Soft-deletes Rekordbox database entries for tracks whose audio files no longer exist on disk.

Uses `rb_local_deleted=1` — the same flag Rekordbox itself uses when it marks tracks as removed. No rows are destroyed.

---

## When to use this

- Tracks appear greyed out or with a warning icon in Rekordbox
- You've deleted or moved files outside of Rekordbox and the DB is now out of sync
- Routine library maintenance after cleanup operations

---

## What it does

1. Reads all active track entries from the Rekordbox DB
2. Checks whether the file at each `FolderPath` actually exists on disk
3. For any track whose file is missing, sets `rb_local_deleted=1` in the DB

Rekordbox will no longer show these tracks in your library. Playlist memberships and history entries that referenced them remain in the DB but will no longer be surfaced.

---

## Usage

1. Close Rekordbox
2. Open rekordbox-tools → **Remove Missing**
3. Click **Dry Run** first — review how many tracks will be marked
4. If the count looks right, click **Run**

---

## After running

Open Rekordbox — the missing tracks will no longer appear in your library.

---

## Safety

A timestamped backup of `master.db` is created in `%APPDATA%\Pioneer\rekordbox\` before any writes. To restore: close Rekordbox, copy the backup over `master.db`, relaunch Rekordbox.

No rows are destroyed — only flagged. The data is fully recoverable by setting `rb_local_deleted=0` on the relevant rows.
