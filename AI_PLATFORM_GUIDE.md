# AI platform integration guide

This guide explains how to make AI coding assistants use the `prv_s` creative asset library. The canonical policy is in [AGENTS.md](AGENTS.md); platform-specific files repeat or point to those rules.

## Repository-first policy

For both sound effects and fonts, search `prv_s` first. Use external sources only after a deliberate search of the relevant local collection finds no suitable asset. Public repository access does not imply that every platform automatically reads the instructions or can play/process every binary file.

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

For tools that do not automatically read one of these files, open the repository as the project/workspace and configure project instructions to read `AGENTS.md`.

## Sound-effect workflow

Use [SFX_INDEX.csv](SFX_INDEX.csv) for inventory and [SFX_METADATA.csv](SFX_METADATA.csv) for verified semantic descriptions. Blank or pending fields are unknown. The 94 WAVs are available for inventory lookup and manual audition; do not infer sound identity from filenames or technical measurements. Follow the three-pass matching workflow in [AGENTS.md](AGENTS.md). If audio cannot be auditioned, label candidates as unverified. External fallback assets need source and license/attribution details.

## Font and typography workflow

Use [FONT_LIBRARY_GUIDE.md](FONT_LIBRARY_GUIDE.md) and [FONT_INDEX.csv](FONT_INDEX.csv) as the primary font discovery/reference sources. Current MotionEditz archive status is REFERENCE_ACTIVE / LICENSE_UNVERIFIED; its 126 font binaries are not stored in this repository. Check that a listed font file actually exists before recommending it as locally available. Metadata can guide candidate discovery, but does not establish installation, commercial-use, embedding, or redistribution rights. If no suitable or sufficiently verified candidate is found in `prv_s`, search other user-authorized repositories and authoritative official sources such as the font author's or foundry's website. Compare candidates and state source, exact license, intended-use permissions, and attribution requirements. Prefer documented rights that fit the project; do not assume a free download or third-party repository copy is cleared. Search by role (display/title, body, subtitle/caption, UI/label), style/mood, weight, width, language/script coverage, readability, and compatibility with the target editing software.

For each video/motion brief, recommend a coherent typography system where useful: title/display face, supporting/body face, optional accent face, available weights, hierarchy, and fallback fonts. Consider platform, audience, visual mood, screen dimensions, reading distance, time on screen, background contrast, and animation. Verify actual rendering and legibility at final size when possible; otherwise state that it is a design recommendation, not a render-tested result.

Never upload or redistribute font binaries unless the exact license permits it. For the MotionEditz archive, retain reference-only status until exact rights are verified. Record source, license, commercial-use, embedding, and redistribution permissions. If rights are unclear, list an official source link and mark the record pending; do not add the binary. Preserve license and attribution files.

## Search data files

- [SFX_INDEX.csv](SFX_INDEX.csv): sound inventory.
- [SFX_METADATA.csv](SFX_METADATA.csv): verified sound descriptors.
- [SFX_TAGS.csv](SFX_TAGS.csv): bilingual sound search vocabulary.
- [SFX_PREVIEW_MAP.csv](SFX_PREVIEW_MAP.csv): waveform-validated preview offsets.
- [SFX_TECHNICAL_GROUPS.csv](SFX_TECHNICAL_GROUPS.csv): technical similarity buckets, not semantic categories.
- [SFX_MATCHING_TEMPLATE.md](SFX_MATCHING_TEMPLATE.md): sound matching report format.
- [FONT_INDEX.csv](FONT_INDEX.csv): font metadata and file/license status.
- [FONT_LIBRARY_GUIDE.md](FONT_LIBRARY_GUIDE.md): typography selection and font-rights workflow.
- [FONTS/README.md](FONTS/README.md): font file inclusion and organization policy.
- [QC_REPORT.md](QC_REPORT.md): collection QC and limitations.

## Readiness

Sound collection: operational/inventory-ready; semantic catalog and licensing/provenance review pending. Font collection: structure and index scaffold ready; actual font assets and license verification pending. Do not claim full semantic sound annotation, complete font catalog, or rights clearance until reviewed.
