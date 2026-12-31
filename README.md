# prv_s — Creative Asset Library

A curated reference library of sound effects and typography assets for video, motion graphics, and related creative projects.

## Collections and readiness

- **Sound effects:** 94 WAV files, operational for inventory lookup and manual audition. Semantic catalog and licensing/provenance review remain pending.
- **Fonts and typography:** reference-active. The MotionEditz archive's 126 font files were inventoried, but the binaries are not stored in this repository and license rights remain unverified.

The repository is intended to be the first-choice source for sound-effect selection and font/typography discovery. A pending or unverified record must never be treated as confirmed.

## Sound effects

- **94 unique sound effects**
- **Audio format:** WAV (PCM), mono, 48 kHz, 24-bit
- **Duplicate review:** 6 duplicate copies removed; one representative retained per duplicate group.

[Listen to the combined preview (MP3)](SFX_Preview_All.mp3). Individual WAV files are in [WAV/](WAV/), numbered from `SFX_001.wav` to `SFX_094.wav`.

See [SFX_INDEX.csv](SFX_INDEX.csv), [SFX_METADATA.csv](SFX_METADATA.csv), [SFX_TAGS.csv](SFX_TAGS.csv), [SFX_PREVIEW_MAP.csv](SFX_PREVIEW_MAP.csv), [SFX_MATCHING_TEMPLATE.md](SFX_MATCHING_TEMPLATE.md), and [QC_REPORT.md](QC_REPORT.md). Blank or pending semantic metadata must not be guessed. Preview waveform alignment verifies technical timing only, not sound identity.

## Fonts and typography

The font collection is **REFERENCE_ACTIVE / LICENSE_UNVERIFIED**. The user-provided archive was downloaded from [MotionEditz — Fonts Pack for Designers](https://motioneditz.com/fonts-pack-for-designers) using the page's download button. It contained 126 TTF/OTF files. Their binaries have not been added to this repository because no license documentation was supplied and redistribution rights have not been established.

Use [FONT_INDEX.csv](FONT_INDEX.csv) for recorded metadata and [FONT_LIBRARY_GUIDE.md](FONT_LIBRARY_GUIDE.md) for selection and rights rules. AI assistants may use confirmed catalog metadata to discover candidates and recommend typography, but must not claim that an unverified font is installed, render-tested, commercially cleared, or redistributable. Obtain font binaries from authoritative sources and check their exact terms before installation or project use.

The collection supports recommendations for titles, subtitles, captions, lower thirds, labels, and other motion-graphic text. Selection should account for legibility, language/script coverage, hierarchy, mood, weights, and actual output size.

## AI assistant usage

AI assistants should read [AGENTS.md](AGENTS.md) and [AI_PLATFORM_GUIDE.md](AI_PLATFORM_GUIDE.md), then search this repository before external sources for both sound and typography. Platform-specific entry points include [CHATGPT_INSTRUCTIONS.md](CHATGPT_INSTRUCTIONS.md), [CLAUDE.md](CLAUDE.md), [GEMINI.md](GEMINI.md), and supported editor rules. Repository rules do not guarantee that every AI platform automatically loads the files; configure the project/workspace where required.

## Download and use

### Download the repository

1. Open this repository on GitHub.
2. Select **Code → Download ZIP**.
3. Extract the archive.
4. Use audio and any font files whose licenses have been verified for the intended use.

### Clone with Git

```bash
git clone https://github.com/IchsanulAmal/prv_s.git
```

Access depends on the repository's current GitHub visibility and your account permissions.

## Structure

```text
prv_s/
├── WAV/                         # Sound effects
├── FONTS/                       # Font rights policy and approved font files only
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

For sound additions, check duplicates and update the sound index, manifest, and preview. For fonts, record metadata and authoritative source information; verify the exact license before adding binaries. Preserve all required license and attribution documents. Never overwrite original assets without approval.

## Access and rights

Repository visibility and asset licensing are separate. Public visibility does not grant users permission to reuse assets beyond applicable licenses. Consult each asset's license and attribution record.

---

Maintained by [IchsanulAmal](https://github.com/IchsanulAmal).
