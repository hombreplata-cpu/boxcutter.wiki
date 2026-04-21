# Add New Tracks

Scans a watch folder for new audio files and adds them to a chosen Rekordbox playlist, with full tag metadata populated from the file at insert time.

---

## When to use this

- You've downloaded a batch of new tracks and want them imported into a specific Rekordbox playlist without manual drag-and-drop
- You want metadata (Title, Artist, Album, Genre, BPM, Year) imported from the file tags automatically, without having to use Rekordbox's "Reload Tags" step

---

## What it does

1. Scans the specified **watch folder** for audio files not already in the Rekordbox DB
2. For each new file, reads its audio tags using mutagen
3. Creates a new DB entry with all available metadata:
   - Title, Artist, Album, Genre
   - BPM, Year, Track number
   - Comment, Length, BitRate, SampleRate
   - Artist, Album, and Genre resolved via get-or-create (no duplicates in those tables)
4. Adds the new track to the selected **playlist**

---

## Supported formats

MP3, FLAC, WAV, AIFF, AIF, M4A, ALAC

---

## Usage

1. Close Rekordbox
2. Open rekordbox-tools → **Add New Tracks**
3. Enter the **watch folder** path
4. Select a **playlist** from the dropdown (populated from your Rekordbox playlists)
5. Click **Run**

---

## After running

Open Rekordbox — the new tracks will appear in the selected playlist with metadata already populated. No "Reload Tags" step needed.

If you want Rekordbox to generate waveforms and analyse BPM/key: select the newly imported tracks → right-click → **Analyze Tracks**.

---

## Notes

- Tracks already in the Rekordbox DB are skipped — running this twice on the same folder is safe
- The tool adds to the playlist without removing any existing tracks
