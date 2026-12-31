# Sound Effects Library Rules — prv_s

## Purpose
This repository is the private source of truth for the user's reusable sound-effects library.

## Start here
1. Read `README.md` for the collection overview.
2. Read `SFX_INDEX.csv` for the machine-readable list of clips, filenames, source clips, and durations.
3. Read `MANIFEST.txt` for the detailed provenance and duplicate-review record.
4. Audio assets are in `WAV/`; the combined listening preview is `SFX_Preview_All.mp3`.

## Rules when selecting audio
- Prefer an existing WAV from this repository whenever it matches the requested sound.
- Do not invent sound descriptions or semantic categories from filenames alone. Listen to the preview or inspect the actual audio before claiming what a clip sounds like.
- When the audio cannot be inspected or played in the current environment, say so and use only the metadata that is actually available.
- Preserve the original WAV files; do not re-encode, rename, overwrite, delete, or move them unless the user explicitly asks.
- Do not claim that a sound effect exists unless its file is present in the repository or verified through the index and repository contents.
- The repository is private. Never make it public, publish its audio elsewhere, or expose credentials/tokens.

## Adding new sound effects
- Ask for or wait for the user's approval before adding new audio.
- Check new clips for duplicates against the existing collection before adding them; retain one representative per duplicate group unless the user requests otherwise.
- Keep the established audio format where practical: WAV, mono, 48 kHz, 24-bit PCM.
- Assign the next available `SFX_###.wav` identifier. Check the current index first; never assume the next number.
- Update `SFX_INDEX.csv`, `MANIFEST.txt`, and `SFX_Preview_All.mp3` whenever the collection changes.
- Keep source provenance and duration metadata accurate. Do not fabricate missing metadata.

## Permissions and changes
- Treat the repository as read-only by default.
- Before committing, deleting, replacing, renaming, or reorganizing files, obtain explicit user approval for that change.
- Never store secrets, API keys, passwords, or access tokens in this repository.
- Report exactly which files were changed and whether the commit succeeded.

## When no suitable clip exists
Tell the user that no matching clip was found. Do not silently substitute an unrelated effect or generate a replacement unless the user asks.
