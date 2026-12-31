# AI platform integration guide

This guide explains how to make AI assistants use the `prv_s` creative asset library. The canonical policy is in [AGENTS.md](AGENTS.md); platform-specific files repeat or point to those rules.

## Repository-first policy

For both sound effects and font text/typography, search `prv_s` first and verify the file exists before claiming local availability. Use other user-authorized repositories and authoritative official sources only when the local collection has no suitable or sufficiently verified option. Public access does not imply that every AI platform automatically loads instructions or can inspect every binary.

## Platforms with repository instruction files

| Platform | Instruction file | Notes |
|---|---|---|
| GitHub Copilot | [`.github/copilot-instructions.md`](.github/copilot-instructions.md) | Repository custom instructions for supported Copilot experiences. |
| Cursor | [`.cursor/rules/prv-s.mdc`](.cursor/rules/prv-s.mdc) | Project rule configured to apply always. |
| Windsurf | [`.windsurfrules`](.windsurfrules) | Root-level rules file; support can vary by version. |
| Cline | [`.clinerules/01-prv-s.md`](.clinerules/01-prv-s.md) | Workspace rule file; verify current settings. |
| Continue | [`.continue/rules/prv-s.md`](.continue/rules/prv-s.md) | Project rule; verify rules are enabled. |
| Claude Code | [`CLAUDE.md`](CLAUDE.md) | Reads project instructions when repository is opened as a Claude Code project. |
| Gemini / Antigravity | [`GEMINI.md`](GEMINI.md) | Keep repository open as the workspace; confirm workspace instructions are loaded. |
| General agents | [`AGENTS.md`](AGENTS.md) | Shared rules for tools supporting the AGENTS.md convention. |
| ChatGPT | [`CHATGPT_INSTRUCTIONS.md`](CHATGPT_INSTRUCTIONS.md) | Reference for a ChatGPT Project or connected-repository workflow; not automatically loaded into every chat by GitHub connection alone. |

For tools that do not automatically read these files, open the repository as the project/workspace and configure project instructions to read `AGENTS.md`.

## Sound-effect workflow

Use [SFX_INDEX.csv](SFX_INDEX.csv) for inventory and [SFX_METADATA.csv](SFX_METADATA.csv) for semantic descriptions. Blank or `pending_audition` fields are unknown. The 94 WAV files are available for inventory lookup and manual audition. Do not infer sound identity from filenames or technical measurements. Follow the three-pass matching workflow in [AGENTS.md](AGENTS.md). If audio cannot be auditioned, label candidates as unverified. External fallback assets need source and license/attribution details.

## Font text and typography workflow

Use [FONT_LIBRARY_GUIDE.md](FONT_LIBRARY_GUIDE.md), [FONT_INDEX.csv](FONT_INDEX.csv), and [FONTS/README.md](FONTS/README.md). Current MotionEditz archive status is **REFERENCE_ACTIVE / LICENSE_UNVERIFIED**: 126 TTF/OTF files were detected, but the binaries are not stored in this repository and `FONT_INDEX.csv` currently contains only its header. Do not claim that individual archive families/styles are searchable from the repository, installed, locally available, or render-tested.

If no suitable or sufficiently verified candidate exists in `prv_s`, search other user-authorized repositories and authoritative official sources such as the font author's or foundry's website. Compare design suitability, language/script coverage, software compatibility, and documented rights. State source, exact license, commercial-use, embedding, redistribution, modification, and attribution terms where available. Do not assume free download or third-party repository presence grants permission.

## Search data files

- [SFX_INDEX.csv](SFX_INDEX.csv): sound inventory.
- [SFX_METADATA.csv](SFX_METADATA.csv): semantic SFX fields; pending values are unknown.
- [SFX_TAGS.csv](SFX_TAGS.csv): bilingual search vocabulary, not per-file assignments.
- [SFX_PREVIEW_MAP.csv](SFX_PREVIEW_MAP.csv): waveform-validated preview offsets.
- [SFX_TECHNICAL_GROUPS.csv](SFX_TECHNICAL_GROUPS.csv): technical similarity buckets, not semantic categories.
- [SFX_MATCHING_TEMPLATE.md](SFX_MATCHING_TEMPLATE.md): sound matching report format.
- [FONT_INDEX.csv](FONT_INDEX.csv): font metadata schema; currently header-only.
- [FONT_LIBRARY_GUIDE.md](FONT_LIBRARY_GUIDE.md): typography selection and font-rights workflow.
- [FONTS/README.md](FONTS/README.md): font intake status and binary inclusion policy.
- [QC_REPORT.md](QC_REPORT.md): QC results and known limitations.

## Readiness

SFX: operational/inventory-ready; semantic catalog and licensing/provenance review pending. Fonts: reference workflow active; MotionEditz source/count recorded; file-level index not populated; binaries and license verification pending. Do not claim complete semantic SFX annotation, complete font catalog, or rights clearance until checks pass.
