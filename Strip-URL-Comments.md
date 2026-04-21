# Strip URL Comments

Scans audio files and removes URLs that have been injected into comment tags by download services. All other comment content is left intact.

---

## The problem

Services like Beatport, Bandcamp, Traxsource, and others inject URLs into the comment tag of downloaded files:

```
Comment: https://www.beatport.com/track/example/12345678
```

These URLs appear in Rekordbox's comment field, pollute exports and CDJ displays, and serve no purpose once the file is on your drive.

---

## What it removes

Only HTTP/HTTPS URLs — nothing else. If a comment reads:

```
Great for peak time. https://www.beatport.com/track/...
```

After stripping it becomes:

```
Great for peak time.
```

If the comment is *only* a URL, the entire field is cleared.

---

## Supported formats

| Format | Tag type |
|--------|----------|
| MP3 | ID3 COMM frames |
| FLAC | Vorbis COMMENT and DESCRIPTION fields |
| WAV | ID3 tags |
| AIFF / AIF | ID3 tags |
| ALAC (.alac) | MP4 comment fields |

---

## Usage

1. You do **not** need to close Rekordbox for this tool (it modifies audio files, not the database)
2. Open rekordbox-tools → **Strip URL Comments**
3. Enter your **music folder** path
4. Click **Dry Run** first — see which files contain URLs in their comments
5. If the list looks correct, click **Run**

---

## After running

No Rekordbox action needed. The next time you browse a track in Rekordbox, it will read the updated tag from the file.

If you want the change reflected in the DB immediately (rather than waiting for Rekordbox to re-read the file), right-click the affected tracks in Rekordbox and choose **Reload Tags**.
