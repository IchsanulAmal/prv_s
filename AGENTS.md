# Sound Effects Library Rules — prv_s

## Purpose
This repository is the private source of truth for the user's reusable sound-effects library.

## Start here
1. Read `README.md` for the collection overview.
2. Read `SFX_INDEX.csv` for the machine-readable list of clips, filenames, source clips, and durations.
3. Read `SFX_METADATA.csv` for acoustic descriptions and matching tags when populated. Blank or `pending_audition` fields are unknown; never infer them from filenames.
4. Read `MANIFEST.txt` for the detailed provenance and duplicate-review record.
5. Audio assets are in `WAV/`; the combined listening preview is `SFX_Preview_All.mp3`.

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

## Matching sound effects to generated video or motion
When the user asks to add sound to a generated video, animation, motion graphic, or other visual sequence, do not select a clip by keyword alone. First understand the visible action and its timing.

### Matching workflow
1. Inspect the video or motion sequence, or use the user's shot/action description if the visual file is not accessible.
2. Break the sequence into meaningful sound moments (for example: impacts, movement, transitions, ambience, object interaction, or UI cues). Note approximate timing, intensity, texture, duration, and whether the sound should be continuous or a one-shot.
3. Search this repository first. Consult `SFX_INDEX.csv` and `MANIFEST.txt`, then audition or inspect candidate WAV files when the audio bytes are available.
4. Try up to three deliberate matching passes before declaring that the primary library has no suitable match. Each pass must adjust the search approach, not merely repeat the same query:
   - Pass 1: match the literal action and object.
   - Pass 2: match the acoustic character (such as impact, scrape, whoosh, rumble, click, texture, pitch, or material).
   - Pass 3: match the role in the edit (timing, duration, intensity, transition, ambience, or layered combination).
5. If a suitable match is found in `prv_s`, prefer it over external sources. Explain the chosen filename(s), intended placement/timing, and any editing needed. Do not alter the master WAV; propose or create a separate working copy only when authorized.
6. If no suitable match is found after the three passes, the user authorizes a fallback search: check other repositories the user has access to, then reputable external sound-effect libraries or sources. Keep `prv_s` as the first-choice source, not the only source.
7. For every fallback asset, identify its source, link, license/usage terms, and any attribution requirement where available. Do not assume that an asset is free for commercial use. Do not bypass paywalls, access controls, or licensing restrictions.
8. If no suitable and appropriately licensed sound is found, report the gap and ask whether the user wants a custom/generated sound or wants to provide another source. Never silently use an unrelated effect.

### Matching quality and transparency
- Do not claim a visual/audio sync is verified unless you inspected the visual sequence and the audio and actually checked their timing together.
- Distinguish an exact match from a creative approximation. Explain when multiple layers may be needed.
- For each proposed sound, provide the file/source, approximate in/out timing, and why its acoustic character fits the action.
- A sound's filename, index row, or text description is not proof of what it sounds like; audition it when possible.

## When no suitable clip exists
Tell the user that no matching clip was found. Do not silently substitute an unrelated effect or generate a replacement unless the user asks.


## Search assets and QC
- Use `SFX_INDEX.csv` for the file inventory and `SFX_METADATA.csv` for verified semantic descriptors only.
- `SFX_TAGS.csv` is a bilingual synonym vocabulary, not a clip-to-tag mapping. Do not assign its concepts to a clip without auditioning.
- `SFX_TECHNICAL_ANALYSIS.csv` may be available as a conversation attachment; `SFX_TECHNICAL_QC.csv` summarizes technical checks. Signal measurements and `SFX_TECHNICAL_GROUPS.csv` are not sound-identity labels.
- `SFX_PREVIEW_MAP.csv` contains calculated preview offsets. Spot-check the MP3 waveform before frame-accurate use.
- Use `SFX_MATCHING_TEMPLATE.md` to report candidate comparisons and final placement.
- Consult `QC_REPORT.md` for readiness. Do not claim semantic catalog completion or verified preview sync while their statuses remain pending.
