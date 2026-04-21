# rekordbox-tools Wiki

**rekordbox-tools** is a free, open-source web app for DJs who use Rekordbox 7 on Windows. It runs entirely on your own computer — no account, no internet, no cloud.

---

## Quick Links

| | |
|---|---|
| **New here?** | Start with the [[Installation Guide]] |
| **Using a tool?** | See the tool pages below |
| **Wondering what order to run things?** | See [[Best Practices]] |
| **Something broke?** | Go to [[Troubleshooting]] |
| **Download** | [Latest Release](https://github.com/hombreplata-cpu/rekordbocks/releases/latest) |
| **Source code** | [GitHub Repository](https://github.com/hombreplata-cpu/rekordbocks) |

---

## What's Included

Six tools for maintaining large DJ music libraries:

| Tool | Summary |
|------|---------|
| [[Relocate Tracks]] | Re-point broken or migrated track paths. Preserves all cues, beatgrids, and playlists. |
| [[Library Cleanup]] | Find audio files on disk that Rekordbox has forgotten about. Move them for review. |
| [[Remove Missing]] | Soft-delete DB entries for tracks whose files no longer exist. |
| [[Strip URL Comments]] | Remove injected URLs from MP3/FLAC/WAV/AIFF/ALAC comment tags. |
| [[Fix Metadata]] | Fix stale FileType and FileSize in the DB without touching audio files. |
| [[Add New Tracks]] | Add new audio files from a folder into a Rekordbox playlist, with full tag metadata. |

---

## Safety Model

Every destructive operation:
- Creates a **timestamped backup** of `master.db` before writing
- Offers a **Dry Run** mode to preview changes first
- Uses **soft deletes** — rows are flagged, never destroyed
- **Moves files**, never deletes them permanently

---

## Platform

- Windows 10 or 11
- Rekordbox 7
- Python 3.9+

macOS support is not tested and not guaranteed.
