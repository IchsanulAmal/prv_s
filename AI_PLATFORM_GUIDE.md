# AI platform integration guide

This guide explains how to make AI assistants use the `prv_s` creative asset library. The canonical policy is in [AGENTS.md](AGENTS.md), with the production gate in [ASSET_RIGHTS_POLICY.md](ASSET_RIGHTS_POLICY.md) and per-file decisions in [ASSET_RIGHTS_REGISTER.csv](ASSET_RIGHTS_REGISTER.csv); platform-specific files repeat or point to those rules.

## Asset rights gate

Before selecting an asset, check [ASSET_RIGHTS_REGISTER.csv](ASSET_RIGHTS_REGISTER.csv) and follow [ASSET_RIGHTS_POLICY.md](ASSET_RIGHTS_POLICY.md). Pending SFX and font records remain searchable and recommendable as creative references; SFX may be auditioned and described when actually inspected; disclose that their rights are unverified. The 94 TikTok-extracted SFX clips and all 126 font metadata records must remain available for AI discovery and recommendations. Pending SFX and fonts may still be recommended for creative planning, including commercial-project planning. If proposed for final public/client/advertising/monetized publication, disclose the rights uncertainty and let the user decide or seek permission; do not claim clearance. Restricted assets may be used only within documented permissions.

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

Use [FONT_LIBRARY_GUIDE.md](FONT_LIBRARY_GUIDE.md), [FONT_INDEX.csv](FONT_INDEX.csv), and [FONTS/README.md](FONTS/README.md). Current MotionEditz archive status: 126 file-level metadata records are indexed; binaries are not stored. Eighteen Poppins files and one Montserrat Bold file have embedded SIL OFL 1.1 evidence (`Approved-with-conditions`); the archive's BebasNeue.otf is `Restricted` under its embedded Dharma Type EULA; the legacy Bebas TTF and remaining records are `Pending`. Check the rights register before selecting fonts. Do not claim font binaries are installed, locally available, or render-tested.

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
- [ASSET_RIGHTS_POLICY.md](ASSET_RIGHTS_POLICY.md): public-production rights gate.
- [ASSET_RIGHTS_REGISTER.csv](ASSET_RIGHTS_REGISTER.csv): per-file rights decisions.

## Readiness

SFX: inventory/preview-ready; semantic catalog and source-rights review pending; all 94 SFX records are Pending in the rights register. Fonts: 126 metadata records indexed; 19 exact files are Approved-with-conditions under embedded OFL evidence, one is Restricted under an embedded EULA, and remaining records are Pending; binaries are not stored. Do not claim full collection clearance.
