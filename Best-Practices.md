# Best Practices

---

## Recommended Workflows

### New Tracks Workflow
Use this when you've downloaded new music and want it in Rekordbox.

| Step | Tool | Why |
|------|------|-----|
| 1 | **Strip URL Comments** | Clean injected URLs from tags before importing — easier than fixing them after the fact |
| 2 | **Add New Tracks** | Import files into Rekordbox with full metadata populated from the file |
| 3 | Rekordbox → Analyze Tracks | Generate waveforms, BPM, and key data for the new tracks |

---

### Format Upgrade Workflow
Use this when you're replacing tracks in one format with a better one (e.g. MP3 → FLAC).

| Step | Tool | Why |
|------|------|-----|
| 1 | **Relocate Tracks** | Re-point DB paths from old files to new files — always dry run first |
| 2 | **Fix Metadata** | Correct the FileType and FileSize in the DB for the newly pointed tracks |
| 3 | **Library Cleanup** | Move the old files (now orphaned on disk) to the DELETE review folder |
| 4 | Rekordbox → Analyze Tracks | Re-analyze the re-pointed tracks to refresh waveforms and BPM |

> Review the DELETE folder before emptying it. Only empty it once you've confirmed everything looks right in Rekordbox.

---

## Ordering Rules

These aren't suggestions — running tools in the wrong order can cause data loss that requires a restore from backup.

### Always run Relocate Tracks before Remove Missing

**Remove Missing** soft-deletes any DB entry whose file doesn't exist on disk. **Relocate Tracks** only processes active (non-deleted) tracks.

If you run Remove Missing first on a library where files have *moved* (not been deleted), those tracks get marked as deleted before Relocate can re-point them. Relocate then skips them entirely — your tracks disappear from your active library.

**Correct order:** Relocate → Remove Missing

---

### Don't run Library Cleanup with unimported files in your music folder

**Library Cleanup** moves any audio file that isn't in the Rekordbox DB to the DELETE folder. It has no way to know whether a file is "about to be imported" or "genuinely unwanted."

If your watch folder lives inside your main music library (common setup), any tracks you've downloaded but haven't yet added via **Add New Tracks** will be treated as orphans and moved to DELETE.

**Rule:** Before running Library Cleanup, make sure you've imported everything you want to keep — either via Add New Tracks or manually in Rekordbox.

---

## General Habits

**Always close Rekordbox first.** Every tool that writes to the database will warn you if Rekordbox is open. Don't ignore it — writing to the DB while Rekordbox has it open risks corruption.

**Always dry run first.** Every tool offers a Dry Run mode. Use it. The output tells you exactly what will change before anything is committed.

**Check the DELETE folder before emptying it.** Library Cleanup moves files — it never deletes them. The DELETE folder is your last line of defence. Scan it before emptying.

**Backups are automatic, but know where they are.** Every DB write creates a timestamped backup at `%APPDATA%\Pioneer\rekordbox\`. If something goes wrong, that's where you recover from. See [[Troubleshooting]] for restore steps.
