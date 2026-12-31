# prv_s — Sound Effects & Font Text Library

A repository-first creative reference library for **sound effects (SFX)** and **font text / typography** used in video editing, animation, motion graphics, and related creative work.

## Collections and current readiness

- **SFX:** 94 WAV clips are indexed and technically checked. Preview alignment passed for all 94 clips. Semantic identification still requires listening; source-recording rights/provenance are not fully verified.
- **Font text / typography:** reference workflow is active. A user-provided MotionEditz ZIP contained 126 TTF/OTF files, but no license/readme/attribution document. Font binaries are not stored here. **Important:** `FONT_INDEX.csv` currently contains only its header; the 126 individual font records have not yet been committed. Do not imply that the archive is searchable by individual font family in this repository yet.

This repository is the first place AI assistants should search. If no suitable or sufficiently verified local asset exists, search other user-authorized repositories and authoritative official sources, and report the exact source and applicable rights.

## Sound effects

- 94 unique WAV files, mono, 48 kHz, 24-bit PCM.
- Numbered `SFX_001.wav` through `SFX_094.wav`.
- [Combined preview](SFX_Preview_All.mp3); individual clips are in [WAV/](WAV/).
- [SFX_INDEX.csv](SFX_INDEX.csv) is the file inventory.
- [SFX_METADATA.csv](SFX_METADATA.csv) contains semantic fields that remain pending audition; do not guess them.
- [SFX_TAGS.csv](SFX_TAGS.csv) is a bilingual search vocabulary, not per-file tagging.
- [SFX_PREVIEW_MAP.csv](SFX_PREVIEW_MAP.csv) contains waveform-validated preview offsets.
- [SFX_TECHNICAL_GROUPS.csv](SFX_TECHNICAL_GROUPS.csv) contains technical similarity groups, not sound categories.
- [SFX_MATCHING_TEMPLATE.md](SFX_MATCHING_TEMPLATE.md) defines the video/audio matching report.

## Font text and typography

- Current archive status: **REFERENCE_ACTIVE / LICENSE_UNVERIFIED**.
- Source: [MotionEditz — Fonts Pack for Designers](https://motioneditz.com/fonts-pack-for-designers); the user confirmed using the page's download button.
- 126 TTF/OTF files were detected in the ZIP; the binaries are not committed here.
- The archive contained no standalone license/readme/attribution document. Personal-use/demo wording in some filenames is a warning, not a grant of rights.
- `FONT_INDEX.csv` is currently a schema-only template, not a populated 126-font catalog.
- See [FONT_LIBRARY_GUIDE.md](FONT_LIBRARY_GUIDE.md) and [FONTS/README.md](FONTS/README.md).

AI assistants may use actually recorded metadata to guide discovery and recommend typography. Do not claim a font is installed, locally available, render-tested, commercially cleared, embeddable, modifiable, or redistributable unless verified. Obtain font files from authoritative sources and check exact license terms before installation or project use. Never add font binaries to this public repository without explicit redistribution permission.

## AI assistant workflow

Read [AGENTS.md](AGENTS.md) first, then [AI_PLATFORM_GUIDE.md](AI_PLATFORM_GUIDE.md) and the relevant SFX/font guide. Platform entry points include [CHATGPT_INSTRUCTIONS.md](CHATGPT_INSTRUCTIONS.md), [CLAUDE.md](CLAUDE.md), [GEMINI.md](GEMINI.md), and editor-specific rules.

Search order:
1. Search `prv_s` and verify the asset record and file presence.
2. If no suitable or sufficiently verified candidate exists, search other user-authorized repositories.
3. Search authoritative official sources (such as the creator/foundry website).
4. State source, license, commercial-use, embedding, redistribution, modification, and attribution terms where available. Never assume free download means unrestricted rights.

## Download and clone

```bash
git clone https://github.com/IchsanulAmal/prv_s.git
```

Or use GitHub **Code → Download ZIP**. This repository is currently public. Public access does not grant reuse rights beyond each asset's applicable license.

## Repository structure

```text
prv_s/
├── WAV/                         # 94 sound effects
├── FONTS/                       # Policy and approved font files only
├── SFX_Preview_All.mp3
├── SFX_INDEX.csv
├── SFX_METADATA.csv
├── SFX_TAGS.csv
├── SFX_PREVIEW_MAP.csv
├── SFX_TECHNICAL_GROUPS.csv
├── SFX_MATCHING_TEMPLATE.md
├── FONT_INDEX.csv
├── FONT_LIBRARY_GUIDE.md
├── MANIFEST.txt
├── QC_REPORT.md
├── AGENTS.md
└── AI_PLATFORM_GUIDE.md
```

## Maintenance

For SFX additions, check duplicates and update the index, metadata, manifest, and preview. For fonts, record metadata and authoritative source information; verify exact rights before adding binaries. Preserve original assets, license files, and attribution. Do not overwrite or remove assets without approval.

---

Maintained by [IchsanulAmal](https://github.com/IchsanulAmal).
