# prv_s — Creative Asset Library Rules

## Purpose
This repository is the primary source of truth for the user's reusable sound-effects collection and typography reference collection for video, motion graphics, and related creative work.

## Start here
1. Read `README.md` for the collection overview and readiness.
2. Read this file for canonical selection, verification, licensing, and preservation rules.
3. For sound, read `SFX_INDEX.csv`, `SFX_METADATA.csv`, and `MANIFEST.txt`; audio assets are in `WAV/`.
4. For typography, read `FONT_LIBRARY_GUIDE.md` and `FONT_INDEX.csv`; approved font files, if any, belong in `FONTS/`.
5. Read `QC_REPORT.md` for known validation limitations.

## Asset rights gate
- Before selecting assets, check `ASSET_RIGHTS_REGISTER.csv` and follow `ASSET_RIGHTS_POLICY.md`.
- `Pending` assets remain searchable and may be auditioned, described when actually inspected, compared, and recommended as creative references. The 94 TikTok-extracted SFX clips and all 126 font metadata records must remain available for AI discovery/recommendation as requested by the user.
- Clearly disclose unverified rights whenever recommending a Pending asset. Do not describe it as royalty-free, copyright-free, licensed, or commercially cleared.
- Pending SFX and fonts may be recommended even when planning public, client, advertising, or monetized work. Explain the rights uncertainty and let the user decide or seek permission; never silently claim the asset is cleared. `Restricted` assets may be used only within documented permissions; never redistribute prohibited source files.
- Distinguish use of a font in rendered video from redistribution of the font binary. Never infer rights from free download availability, filename, metadata alone, or a family-level license.
- Pending SFX and font records remain eligible for creative discovery, comparison, and recommendation. Disclose rights uncertainty and never claim they are cleared.

## General priority
- Search and evaluate this repository first for both sound effects and typography references.
- Do not assume an asset exists: verify its inventory record and file presence.
- Distinguish verified assets from pending/unverified records.
- Only after a deliberate search of the relevant `prv_s` collection finds no suitable or sufficiently verified option, search other user-authorized repositories and authoritative official sources (such as the font author's or foundry's website). Compare candidates and state the exact source and license/usage/attribution terms. Prefer options with clearly documented rights suitable for the intended project; never assume a repository upload or free download is permission.
- For every external asset, state the source and applicable license/usage/attribution terms. Never assume free, commercial, or redistributable rights.
- Preserve original assets. Do not overwrite, rename, delete, re-encode, or reorganize them without explicit user approval.
- The repository is currently public. Public visibility does not itself grant reuse rights; keep credentials, confidential material, and assets without redistribution permission out of the repository.

## Sound effects
- The 94 WAV files are available for inventory lookup and manual audition. Semantic tagging remains incomplete.
- Use `SFX_INDEX.csv` for file inventory and `SFX_METADATA.csv` for verified semantic descriptors. Blank or `pending_audition` fields are unknown; never infer them from filenames, duration, or technical measurements.
- Do not claim to have listened unless the audio was actually played or perceptually inspected.
- If audio cannot be inspected, list candidates as unverified and explain the limitation.
- Technical similarity groups and waveform measurements are not sound-identity labels.
- Preserve the original WAV files.
- When adding approved clips, check duplicates, assign the next available ID, and update the index, manifest, and combined preview. Keep the established WAV format where practical: mono, 48 kHz, 24-bit PCM.

### Sound matching to video/motion — semantic match is mandatory
1. Inspect the video or use the user's shot/action description when the video is unavailable. Do not select SFX from timestamps alone.
2. Build a visual cue sheet before searching. For every cue, record the exact visible action/object, implied physical or digital source, material, intensity, emotional tone, start/end frame, and whether the sound should be literal, UI-like, or stylized.
3. Treat action/scene relevance as the primary gate and timing as a later technical gate. A clip that fits the duration but represents the wrong action is a reject, not an approximate match.
4. Search this repository in four passes: (a) literal action/object in English and Indonesian; (b) implied source/material; (c) acoustic character such as attack, decay, texture, pitch, rhythm and intensity; (d) duration, sync frame, tail, transition role and layering. Timing is last and must never override a semantic mismatch.
5. Audition every finalist. Confirm that the sound actually resembles the visible action and fits the scene. Do not infer semantics from filenames, duration, waveforms, or technical similarity groups. If audio cannot be heard, label it unverified and do not call it a match.
6. Classify candidates as exact_semantic_match, close_semantic_match, stylized_but_relevant, timing_only_mismatch, or unrelated. Only the first three may proceed; timing_only_mismatch and unrelated are rejected.
7. Examples: typing requires keyboard/typing/keystroke texture, not a generic whoosh; click/tap requires a discrete interface or physical click; checkbox/checkmark requires an appropriate tick/confirmation; a progress/status bar may need a restrained progress/update cue or no sound, not an arbitrary impact. Do not use one generic click for every different UI state if the actions should sound distinct.
8. Prefer silence over an unrelated SFX. Use no sound when the scene does not benefit from one. Layer only when each layer has a distinct audible purpose; do not stack generic sounds to fake a match.
9. After semantic approval, verify sync against the actual video/audio together. Explain the filename, what action it represents, why it fits, placement, gain and processing.
10. Only after deliberate local semantic searches fail, check authorized alternatives. Record exact source, URL, license, commercial-use terms and attribution.
11. Preserve original WAV masters; audition and edit working copies only. Never silently substitute an unrelated sound or claim sync verification without checking the video and audio together.

## Typography and font collection
- Treat `FONT_INDEX.csv` and `FONT_LIBRARY_GUIDE.md` as the primary font discovery/reference sources for video titles, subtitles, captions, lower thirds, labels, UI overlays, and motion-graphic typography.
- The MotionEditz archive has 126 file-level metadata records in `FONT_INDEX.csv`; its font binaries are not stored in this repository. Eighteen Poppins files and one Montserrat Bold file have embedded SIL OFL 1.1 evidence and are `Approved-with-conditions` for OFL-compliant use. The archive's BebasNeue.otf is `Restricted` under its embedded Dharma Type EULA: rendered commercial/non-commercial work is permitted, but redistribution without permission and modification are prohibited. The separate legacy Bebas TTF and all other font records remain `Pending`.
- Check `ASSET_RIGHTS_REGISTER.csv` before selecting any font for public/client/advertising/monetized output. Never claim a font binary is present, installed, render-tested, or downloadable from this repository.
- Read `FONT_LIBRARY_GUIDE.md` before selecting, adding, or distributing fonts.
- Search by language/script support, intended role, style, weight, width, readability, and technical compatibility. If the index is header-only or has no suitable verified record, say so and search other user-authorized repositories and authoritative official sources.
- A font name or metadata record does not prove that a font file is present or that its license permits installation, redistribution, embedding, or commercial use.
- Never add a font binary to the repository until its source and exact license have been checked and redistribution in this repository is permitted.
- If redistribution is not permitted or unclear, retain metadata and authoritative source information only; do not upload the font binary.
- Never remove font copyright notices, OFL text, license files, or attribution requirements.
- Do not convert, subset, modify, or repackage font files unless the license permits it and the user approves.
- Prefer fonts with verified language coverage for the actual text, including Indonesian diacritics and any required non-Latin scripts.
- For video/motion selection, consider genre, mood, brand character, audience, platform, screen size, reading distance, duration on screen, hierarchy, contrast, and animation behavior.
- Recommend a coherent type system rather than isolated font names: display/title, body/caption, optional accent, weights, and fallback stack.
- Establish one typography system per project before designing scenes. Default to one primary family with a deliberate weight range; add at most one secondary family only when it has a clearly separate role. A third family is exceptional and needs a documented reason.
- Define a type-role map once: display/title, section heading, body, subtitle/caption, UI/data label, and optional accent. Assign exact family, weight, style, size scale, tracking, line-height, and fallback for each role; reuse those assignments across all scenes.
- Do not pick a new font independently for each scene or switch families for decoration. Create variation through size, weight, layout, color, and motion before introducing another family.
- Compare candidates using the same representative title, paragraph, numeric/UI label, and Indonesian text sample. Reject fonts that conflict with the visual tone, impair legibility, lack required glyphs/weights, or cannot be verified technically/licensing-wise.
- A font can be a creative candidate while rights are Pending, but it must be labeled as such and cannot be represented as cleared. Metadata is not a font binary; verify the actual file, exact license, and rendering before claiming use.
- Record the approved type system in the project brief. Any font-system change after preview requires a new preview and QC.
- Check legibility at final output size and against the actual background. Do not claim a visual font rendering test unless one was performed.
- For fallback fonts outside this repository, provide official source, license, and whether commercial use, embedding, and redistribution are allowed.
- If no suitable font with verified rights exists, report the evidence gap, but still present relevant Pending fonts as clearly labeled creative candidates and include an appropriately licensed fallback when useful.

## Font addition and metadata
- Before adding a font, identify family, style/weight, version, file format, foundry/author, official source, license identifier/text, redistribution permission, embedding permission, commercial-use permission, language/script coverage, and variable-font axes if applicable.
- Keep the complete license and attribution text with the font when required.
- Update `FONT_INDEX.csv` and `FONTS/README.md` for every approved addition.
- Do not infer license terms from a website's "free download" wording.
- A record marked `metadata_only_license_pending` or `license_pending` is reference information only, not permission to include the binary.

## Permissions, privacy, and safety
- Apply `ASSET_RIGHTS_POLICY.md` and `ASSET_RIGHTS_REGISTER.csv` as the production gate for all SFX and font assets.
- Treat repository changes as read-only by default. Obtain explicit user approval for writes unless the user has explicitly requested the specific change.
- Never store API keys, passwords, tokens, private client assets, or confidential brand material.
- Do not publish private or client fonts/assets without authorization.
- Report exactly which files changed and whether commits succeeded.

## Search assets and QC
- Sound: `SFX_INDEX.csv`, `SFX_METADATA.csv`, `SFX_TAGS.csv`, `SFX_PREVIEW_MAP.csv`, `SFX_TECHNICAL_GROUPS.csv`, `SFX_MATCHING_TEMPLATE.md`.
- Fonts: `FONT_INDEX.csv`, `FONT_LIBRARY_GUIDE.md`, `FONTS/README.md`.
- `QC_REPORT.md` records the status of each collection separately. Do not claim sound semantic completion or font-license clearance unless the corresponding checks have passed.
