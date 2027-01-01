# prv_s — Sound Effects & Font Text Library

A repository-first creative reference library for **sound effects (SFX)** and **font text / typography** used in video editing, animation, motion graphics, and related creative work.

## Asset rights gate

Check [ASSET_RIGHTS_REGISTER.csv](ASSET_RIGHTS_REGISTER.csv) and [ASSET_RIGHTS_POLICY.md](ASSET_RIGHTS_POLICY.md) before selecting assets. Pending SFX and font records are still available for AI search, creative-reference use, and recommendations; SFX may be auditioned; their rights must be disclosed as unverified. The 94 TikTok-extracted SFX clips and 126 font metadata records are intentionally retained and available for AI discovery/recommendation at the user's request. Pending assets may be recommended for creative and commercial-project planning. Before final public, client, advertising, or monetized publication, disclose rights uncertainty and let the user decide or seek permission. Pending is not a finding that an asset is illegal or a claim that it is cleared.

## Collections and current readiness

- **SFX:** 94 WAV clips are indexed and technically checked. Preview alignment passed for all 94 clips. Semantic identification still requires listening; source-recording rights/provenance are not fully verified.
- **Font text / typography:** `FONT_INDEX.csv` contains 126 file-level metadata records extracted from the user-provided ZIP. Font binaries are not stored here. Embedded license evidence was verified for 18 Poppins files and one Montserrat Bold file (SIL OFL 1.1); one Bebas Neue OTF embeds a Dharma Type EULA that prohibits redistribution without permission. Other files remain rights-unverified.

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

- Current archive status: **METADATA_INDEXED / PARTIALLY_LICENSE_VERIFIED / BINARIES_NOT_STORED**.
- Source: [MotionEditz — Fonts Pack for Designers](https://motioneditz.com/fonts-pack-for-designers); the user confirmed using the page's download button.
- 126 TTF/OTF files were detected in the ZIP; the binaries are not committed here.
- The archive contained no standalone license/readme/attribution document. Personal-use/demo wording in some filenames is a warning, not a grant of rights.
- `FONT_INDEX.csv` contains 126 file-level metadata records. Searchable metadata does not mean the binary is available in this repository.
- See [FONT_LIBRARY_GUIDE.md](FONT_LIBRARY_GUIDE.md), [FONTS/README.md](FONTS/README.md), and the [asset rights register](ASSET_RIGHTS_REGISTER.csv).

AI assistants may search the 126 metadata records. For the exact Poppins and Montserrat files whose embedded metadata states SIL OFL 1.1, follow the OFL terms and preserve required notices. The BebasNeue.otf file in this archive embeds a separate Dharma Type EULA; do not redistribute or modify it without permission. All other font permissions remain unknown unless the individual record says otherwise. Do not claim font binaries are installed, locally available, or render-tested. Never add font binaries to this public repository without explicit redistribution permission.

## Rights and production files

- [ASSET_RIGHTS_POLICY.md](ASSET_RIGHTS_POLICY.md): status definitions and production gate.
- [ASSET_RIGHTS_REGISTER.csv](ASSET_RIGHTS_REGISTER.csv): per-file rights tracking for 94 SFX clips and 126 font files.

## AI assistant workflow

Read [AGENTS.md](AGENTS.md) first, then [AI_PLATFORM_GUIDE.md](AI_PLATFORM_GUIDE.md) and the relevant SFX/font guide. Platform entry points include [CHATGPT_INSTRUCTIONS.md](CHATGPT_INSTRUCTIONS.md), [CLAUDE.md](CLAUDE.md), [GEMINI.md](GEMINI.md), and the Agent Skill adapters for Claude Code, Gemini CLI, and Antigravity. Integrations for Cline, Continue, Cursor, Windsurf, and GitHub Copilot are not maintained in this repository. The Motion Design Pro Agent Skill is installed at [`.agents/skills/motion-design-pro/SKILL.md`](.agents/skills/motion-design-pro/SKILL.md) for Gemini CLI/Antigravity and [`.claude/skills/motion-design-pro/SKILL.md`](.claude/skills/motion-design-pro/SKILL.md) for Claude Code. See [AI_PLATFORM_GUIDE.md](AI_PLATFORM_GUIDE.md) for discovery and invocation steps.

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
├── CLAUDE.md
├── GEMINI.md
├── CHATGPT_INSTRUCTIONS.md
├── skill.md
├── .agents/
│   └── skills/motion-design-pro/SKILL.md
├── .claude/
│   └── skills/motion-design-pro/SKILL.md
└── AI_PLATFORM_GUIDE.md
```

## Maintenance

For SFX additions, check duplicates and update the index, metadata, manifest, and preview. For fonts, record metadata and authoritative source information; verify exact rights before adding binaries. Preserve original assets, license files, and attribution. Do not overwrite or remove assets without approval.

---

Maintained by [IchsanulAmal](https://github.com/IchsanulAmal).
