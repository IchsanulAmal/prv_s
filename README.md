# prv_s — Creative Asset Library

A curated library of reusable sound effects and typography assets for video, motion graphics, and related creative projects.

## Collections and readiness

- **Sound effects:** 94 WAV files, operational for inventory lookup and manual audition. Semantic catalog and licensing/provenance review remain pending.
- **Fonts and typography:** collection structure and metadata index are being established. Font files will be added only after redistribution rights are checked.

The repository is intended to be the first-choice source for both sound-effect selection and font selection. A pending metadata or license record must never be treated as verified.

## Sound effects

- **94 unique sound effects**
- **Audio format:** WAV (PCM), mono, 48 kHz, 24-bit
- **Duplicate review:** 6 duplicate copies removed; one representative retained per duplicate group.

[Listen to the combined preview (MP3)](SFX_Preview_All.mp3). All individual WAV files are in [WAV/](WAV/), numbered from `SFX_001.wav` to `SFX_094.wav`.

See [SFX_INDEX.csv](SFX_INDEX.csv), [SFX_METADATA.csv](SFX_METADATA.csv), [SFX_TAGS.csv](SFX_TAGS.csv), [SFX_PREVIEW_MAP.csv](SFX_PREVIEW_MAP.csv), [SFX_MATCHING_TEMPLATE.md](SFX_MATCHING_TEMPLATE.md), and [QC_REPORT.md](QC_REPORT.md). Blank or pending semantic metadata must not be guessed. Preview waveform alignment verifies technical timing only, not sound identity.

## Fonts and typography

The [FONTS/](FONTS/) directory is the intended home for font files whose licenses permit redistribution in this repository. [FONT_INDEX.csv](FONT_INDEX.csv) is the machine-readable inventory and [FONT_LIBRARY_GUIDE.md](FONT_LIBRARY_GUIDE.md) defines selection, verification, licensing, and video/motion-graphic usage rules.

Font binaries are **not** automatically distributable just because they can be downloaded for free. Each font must have its source and license reviewed. If a license does not permit redistribution or is unclear, keep only its metadata and official source link in the index; do not commit the font file. Preserve required license and attribution documents.

The font collection is intended to help AI assistants recommend coherent type systems for titles, subtitles, captions, lower thirds, labels, and other motion-graphic text. Selection should account for legibility, language/script coverage, hierarchy, mood, weights, and actual output size.

## AI assistant usage

AI assistants should read [AGENTS.md](AGENTS.md) and [AI_PLATFORM_GUIDE.md](AI_PLATFORM_GUIDE.md), then search this repository before external sources for both sound and fonts. Platform-specific entry points include [CHATGPT_INSTRUCTIONS.md](CHATGPT_INSTRUCTIONS.md), [CLAUDE.md](CLAUDE.md), [GEMINI.md](GEMINI.md), and the supported editor rules. Repository rules do not guarantee that every AI platform automatically loads the files; configure the project/workspace where required.

## Download and use

### Download the repository

1. Open this repository on GitHub.
2. Select **Code → Download ZIP**.
3. Extract the archive.
4. Use audio and legally distributable font files in your creative workflow.

### Clone with Git

```bash
git clone https://github.com/IchsanulAmal/prv_s.git
```

Access depends on the repository's current GitHub visibility and your account permissions.

## Structure

```text
prv_s/
├── WAV/                         # Sound effects
├── FONTS/                       # Font files with verified redistribution permission
├── SFX_Preview_All.mp3
├── SFX_INDEX.csv
├── SFX_METADATA.csv
├── SFX_TAGS.csv
├── SFX_PREVIEW_MAP.csv
├── SFX_MATCHING_TEMPLATE.md
├── FONT_INDEX.csv
├── FONT_LIBRARY_GUIDE.md
├── MANIFEST.txt
├── QC_REPORT.md
├── AGENTS.md
└── AI_PLATFORM_GUIDE.md
```

## Maintenance

For sound additions, check duplicates and update the sound index, manifest, and preview. For font additions, verify license permissions first, preserve required license text, and update `FONT_INDEX.csv` and `FONTS/README.md`. Never overwrite original assets without approval.

## Access and rights

Repository visibility and asset licensing are separate. Public visibility allows public access to repository contents; it does not grant users permission to reuse assets beyond their applicable licenses. Consult each asset's license and attribution record.

---

Maintained by [IchsanulAmal](https://github.com/IchsanulAmal).
