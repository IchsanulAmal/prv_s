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
| Claude Code | [`CLAUDE.md`](CLAUDE.md) and [`.claude/skills/motion-design-pro/SKILL.md`](.claude/skills/motion-design-pro/SKILL.md) | Project instructions plus an auto-discoverable/invocable Agent Skill (`/motion-design-pro`). |
| Gemini CLI / Antigravity | [`GEMINI.md`](GEMINI.md) and [`.agents/skills/motion-design-pro/SKILL.md`](.agents/skills/motion-design-pro/SKILL.md) | Shared Agent Skill in the interoperable `.agents/skills/` path; verify discovery in Gemini CLI with `/skills list`, or invoke `/motion-design-pro` in Antigravity. |
| General agents | [`AGENTS.md`](AGENTS.md) | Shared rules for tools supporting the AGENTS.md convention. |
| ChatGPT | [`CHATGPT_INSTRUCTIONS.md`](CHATGPT_INSTRUCTIONS.md) and [`skill.md`](skill.md) | Operational SFX/font selection skill plus ChatGPT project setup notes; not automatically loaded into every ordinary chat by GitHub connection alone. |

For tools that do not automatically read these files, open the repository as the project/workspace and configure project instructions to read `AGENTS.md`. The shared skill is deliberately duplicated only into the platform-recognized skill locations: `.agents/skills/motion-design-pro/SKILL.md` (Gemini CLI and Antigravity) and `.claude/skills/motion-design-pro/SKILL.md` (Claude Code). Keep both copies synchronized with the root `skill.md` when the canonical workflow changes.

## Sound-effect workflow

Use [SFX_INDEX.csv](SFX_INDEX.csv), [SFX_METADATA.csv](SFX_METADATA.csv), [SFX_TAGS.csv](SFX_TAGS.csv), and the actual WAV files. Blank or pending_audition semantic fields are unknown; the tags file is a search vocabulary, not proof that a tag belongs to a particular clip. Follow the semantic-first workflow in [AGENTS.md](AGENTS.md) and the detailed [SFX_LIBRARY_GUIDE.md](SFX_LIBRARY_GUIDE.md).

Create a visual cue sheet before searching. Match the sound to the visible action/object first, then source/material and acoustic character, and only then timing/duration. Typing must be matched to typing/keystroke sound; click/tap to a click/tap; checkbox/checkmark to an appropriate tick/confirmation; status/progress UI to a restrained progress/update cue or silence. A clip that only fits the timeline but does not fit the scene is rejected. Audition every finalist; never infer identity from filenames, duration, waveform, or technical groups. If it cannot be auditioned, label it unverified. Silence is preferable to an unrelated effect. Never claim a confirmed match or sync test that was not performed.

## Font text and typography workflow

Use [FONT_LIBRARY_GUIDE.md](FONT_LIBRARY_GUIDE.md), [FONT_INDEX.csv](FONT_INDEX.csv), and [FONTS/README.md](FONTS/README.md). The index contains file-level metadata records, but font binaries from the MotionEditz archive are not stored here. Eighteen Poppins files and one Montserrat Bold file have embedded SIL OFL 1.1 evidence (Approved-with-conditions); the archive's BebasNeue.otf is Restricted under its embedded Dharma Type EULA; other records remain Pending unless their exact record proves otherwise. Check the rights register before selecting fonts. Do not claim font binaries are installed, locally available, or render-tested.

Design one coherent type system per project, not a new font choice per scene. Define a primary family and deliberate weight range; use at most one secondary family for a distinct role unless an exceptional reason is documented. Map title, heading, body, subtitle/caption, and UI/data roles to fixed families, weights, sizes, tracking, and line heights. Keep the system consistent across scenes and compare candidates using the same representative text samples. Check Indonesian glyph coverage, legibility at final dimensions, software compatibility, actual binary availability, and exact rights. A font name or metadata record is not proof that a binary is available.

If no suitable or sufficiently verified candidate exists in prv_s, search other user-authorized repositories and authoritative official sources such as the font author's or foundry's website. Compare design suitability, language/script coverage, software compatibility, and documented rights. State source, exact license, commercial-use, embedding, redistribution, modification, and attribution terms where available. Do not assume free download or third-party repository presence grants permission.

## Search data files

- [SFX_INDEX.csv](SFX_INDEX.csv): sound inventory.
- [SFX_METADATA.csv](SFX_METADATA.csv): semantic SFX fields; pending values are unknown.
- [SFX_TAGS.csv](SFX_TAGS.csv): bilingual search vocabulary, not per-file assignments.
- [SFX_PREVIEW_MAP.csv](SFX_PREVIEW_MAP.csv): waveform-validated preview offsets.
- [SFX_TECHNICAL_GROUPS.csv](SFX_TECHNICAL_GROUPS.csv): technical similarity buckets, not semantic categories.
- [SFX_MATCHING_TEMPLATE.md](SFX_MATCHING_TEMPLATE.md): sound matching report format.
- [skill.md](skill.md): canonical end-to-end motion-design SFX and typography selection skill.
- [`.agents/skills/motion-design-pro/SKILL.md`](.agents/skills/motion-design-pro/SKILL.md): Agent Skills-standard adapter for Gemini CLI and Antigravity.
- [`.claude/skills/motion-design-pro/SKILL.md`](.claude/skills/motion-design-pro/SKILL.md): Claude Code project skill adapter.
- [FONT_INDEX.csv](FONT_INDEX.csv): font metadata schema; currently header-only.
- [FONT_LIBRARY_GUIDE.md](FONT_LIBRARY_GUIDE.md): typography selection and font-rights workflow.
- [FONTS/README.md](FONTS/README.md): font intake status and binary inclusion policy.
- [QC_REPORT.md](QC_REPORT.md): QC results and known limitations.
- [ASSET_RIGHTS_POLICY.md](ASSET_RIGHTS_POLICY.md): public-production rights gate.
- [ASSET_RIGHTS_REGISTER.csv](ASSET_RIGHTS_REGISTER.csv): per-file rights decisions.

## Readiness

SFX: inventory/preview-ready; semantic catalog and source-rights review pending; all 94 SFX records are Pending in the rights register. Fonts: 126 metadata records indexed; 19 exact files are Approved-with-conditions under embedded OFL evidence, one is Restricted under an embedded EULA, and remaining records are Pending; binaries are not stored. Do not claim full collection clearance.
