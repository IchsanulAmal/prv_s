# prv_s — Creative Asset Library Rules

## Purpose
This repository is the primary source of truth for the user's reusable sound-effects and typography/font collections for video, motion graphics, and related creative work.

## Start here
1. Read `README.md` for the collection overview and readiness.
2. Read this file for the canonical selection, verification, licensing, and preservation rules.
3. For sound, read `SFX_INDEX.csv`, `SFX_METADATA.csv`, and `MANIFEST.txt`; audio assets are in `WAV/`.
4. For typography, read `FONT_LIBRARY_GUIDE.md` and `FONT_INDEX.csv`; font files, when added and licensed for repository distribution, belong in `FONTS/`.
5. Read `QC_REPORT.md` for known validation limitations.

## General priority
- Search and evaluate this repository first for both sound effects and fonts.
- Do not assume an asset exists: verify its inventory record and file presence.
- Distinguish verified assets from pending/unverified records.
- Only search other user-authorized repositories or external libraries after a deliberate search of the relevant collection here finds no suitable option.
- For every external asset, state the source and applicable license/usage/attribution terms. Never assume free, commercial, or redistributable rights.
- Preserve original assets. Do not overwrite, rename, delete, re-encode, or reorganize them without explicit user approval.
- Keep the repository private unless the owner explicitly authorizes public visibility. Public visibility does not itself grant reuse rights.

## Sound effects
- The 94 WAV files are available for inventory lookup and manual audition. Semantic tagging remains incomplete.
- Use `SFX_INDEX.csv` for file inventory and `SFX_METADATA.csv` for verified semantic descriptors. Blank or `pending_audition` fields are unknown; never infer them from filenames, duration, or technical measurements.
- Do not claim to have listened unless the audio was actually played or perceptually inspected.
- If audio cannot be inspected, list candidates as unverified and explain the limitation.
- Technical similarity groups and waveform measurements are not sound-identity labels.
- Preserve the original WAV files.
- When adding approved clips, check duplicates, assign the next available ID, and update the index, manifest, and combined preview. Keep the established WAV format where practical: mono, 48 kHz, 24-bit PCM.

### Sound matching to video/motion
1. Inspect the video or use the user's shot/action description when the video is unavailable.
2. Break it into sound moments and note timing, action, intensity, duration, texture, and sound role.
3. Search this repository first, using three distinct passes:
   - literal action/object;
   - acoustic character;
   - edit role, timing, duration, and layering.
4. Audition candidates when possible. If not, label them unverified; do not claim a confirmed match.
5. Prefer a verified suitable local WAV. Explain filename, placement, and processing suggestions.
6. Only after the three passes fail, check authorized alternative repositories and reputable external libraries.
7. Record source, URL, license, commercial-use terms, and attribution for fallback assets.
8. Never silently substitute an unrelated sound or claim sync verification without checking the video and audio together.

## Typography and font collection
- Treat `FONTS/` and `FONT_INDEX.csv` as the primary font source for video titles, subtitles, captions, lower thirds, labels, UI overlays, and motion-graphic typography.
- Read `FONT_LIBRARY_GUIDE.md` before selecting, adding, or distributing fonts.
- Search the local font index first by language/script support, intended role, style, weight, width, readability, and technical compatibility.
- A font name or metadata record does not prove that the font file is present or that its license permits redistribution, embedding, or commercial use.
- Never add a font binary to the repository until its source and license have been checked and the license permits redistribution in this repository. If redistribution is not permitted or unclear, record metadata and an official download/source link only; do not upload the font file.
- Never remove font copyright notices, OFL text, license files, or attribution requirements.
- Do not convert, subset, modify, or repackage font files unless the license permits it and the user approves.
- Preserve the original font files and their directory structure.
- Prefer fonts with verified language coverage for the actual text, including Indonesian diacritics and any required non-Latin scripts.
- For video/motion selection, consider the visual brief: genre, mood, brand character, audience, platform, screen size, reading distance, duration on screen, hierarchy, contrast, and animation behavior.
- Recommend a coherent type system rather than isolated font names: display/title, body/caption, optional accent, weights, and fallback stack.
- Check legibility at final output size and against the actual background. Do not claim a visual font rendering test unless one was performed.
- For fallback fonts outside this repository, provide official source, license, and whether commercial use, embedding, and redistribution are allowed.
- If no suitable licensed font exists in the collection, report the gap and propose an appropriately licensed fallback. Do not silently choose a random font.

## Font addition and metadata
- Before adding a font, identify family, style/weight, version, file format, foundry/author, official source, license identifier/text, redistribution permission, embedding permission, commercial-use permission, language/script coverage, and variable-font axes if applicable.
- Keep the complete license and attribution text with the font when required.
- Update `FONT_INDEX.csv` and `FONTS/README.md` for every approved addition.
- Do not infer license terms from a website's "free download" wording.
- A font record marked `license_pending` or `not_redistributable` is not permission to include the binary in the public repository.

## Permissions, privacy, and safety
- Treat repository changes as read-only by default. Obtain explicit user approval for writes unless the user has explicitly requested the specific change.
- Never store API keys, passwords, tokens, private client assets, or confidential brand material.
- Do not publish private or client fonts/assets without authorization.
- Report exactly which files changed and whether commits succeeded.

## Search assets and QC
- Sound: `SFX_INDEX.csv`, `SFX_METADATA.csv`, `SFX_TAGS.csv`, `SFX_PREVIEW_MAP.csv`, `SFX_TECHNICAL_GROUPS.csv`, `SFX_MATCHING_TEMPLATE.md`.
- Fonts: `FONT_INDEX.csv`, `FONT_LIBRARY_GUIDE.md`, `FONTS/README.md`.
- `QC_REPORT.md` records the status of each collection separately. Do not claim sound semantic completion or font-license clearance unless the corresponding checks have passed.
