# AI platform integration guide

This guide explains how to make AI coding assistants use the `prv_s` sound-effects library. The canonical policy is in [AGENTS.md](AGENTS.md); platform-specific files repeat or point to those rules. Use [SFX_METADATA.csv](SFX_METADATA.csv) for verified acoustic descriptors and tags; treat pending or blank fields as unknown, not as permission to guess.

## Platforms with repository instruction files

| Platform | Instruction file | Notes |
|---|---|---|
| GitHub Copilot | [`.github/copilot-instructions.md`](.github/copilot-instructions.md) | Repository custom instructions for supported Copilot experiences. |
| Cursor | [`.cursor/rules/prv-s.mdc`](.cursor/rules/prv-s.mdc) | Project rule configured to apply always. |
| Windsurf | [`.windsurfrules`](.windsurfrules) | Root-level rules file; support can vary by Windsurf version. |
| Cline | [`.clinerules/01-prv-s.md`](.clinerules/01-prv-s.md) | Workspace rule file; verify Cline's current rules settings. |
| Continue | [`.continue/rules/prv-s.md`](.continue/rules/prv-s.md) | Project rule; verify rules are enabled in the installed Continue version. |
| Claude Code | [`CLAUDE.md`](CLAUDE.md) | Reads project instructions when repository is opened as a Claude Code project. |
| Gemini / Antigravity | [`GEMINI.md`](GEMINI.md) | Keep repository open as the workspace; confirm the installed agent reads workspace instructions. |
| General agents | [`AGENTS.md`](AGENTS.md) | Shared rules for tools that support the AGENTS.md convention. |
| ChatGPT | [`CHATGPT_INSTRUCTIONS.md`](CHATGPT_INSTRUCTIONS.md) | Reference for a ChatGPT Project or connected-repository workflow; not automatically loaded into every chat by GitHub connection alone. |

## Other assistants and tools

For tools that do not automatically read one of the files above, open this repository as the project/workspace and configure their project-level instructions to read `AGENTS.md`. If the tool cannot read repository instructions, it will need a one-time project configuration or explicit context. Do not assume merely installing or connecting a GitHub app automatically activates these rules.

## Access to private audio

Repository text access does not guarantee binary WAV playback. The AI tool must have permission to read the private repository and a supported way to retrieve the WAV bytes to listen to or process audio. Never make the repository public to work around access limitations.


## Visual-to-audio matching and fallback policy

All supported assistants should follow the matching workflow in [AGENTS.md](AGENTS.md) when selecting sound effects for generated video or motion. The `prv_s` repository is always the first source. The assistant should inspect the visual action and timing, then make up to three meaningfully different matching passes (literal action, acoustic character, and edit/timing role). Only after those attempts fail should it search other authorized repositories or reputable external sound libraries. External assets must be accompanied by source and license/attribution information where available. Never silently use an unrelated sound or assume an asset is commercially reusable.


## Search and matching data files

- [SFX_INDEX.csv](SFX_INDEX.csv): filename and source inventory.
- [SFX_METADATA.csv](SFX_METADATA.csv): semantic descriptions; blank or pending fields are unknown.
- [SFX_TECHNICAL_ANALYSIS.csv](SFX_TECHNICAL_ANALYSIS.csv): measured signal features. Measurements are not semantic labels.
- [SFX_TECHNICAL_GROUPS.csv](SFX_TECHNICAL_GROUPS.csv): coarse technical similarity buckets, not sound categories.
- [SFX_PREVIEW_MAP.csv](SFX_PREVIEW_MAP.csv): calculated preview timestamps; spot-check sync before relying on frame-accurate placement.
- [SFX_TAGS.csv](SFX_TAGS.csv): bilingual search synonyms. These are a vocabulary only; do not assign a tag to a clip without auditioning it.
- [SFX_MATCHING_TEMPLATE.md](SFX_MATCHING_TEMPLATE.md): recommended result format.
- [QC_REPORT.md](QC_REPORT.md): current validation and release limitations.

## Readiness

The repository structure and technical inventory are ready for search workflows. Semantic tagging and exact preview synchronization are not certified until clips are auditioned and the preview map is checked against the actual MP3 waveform. An AI assistant must disclose these limits and must not claim full semantic QC.
