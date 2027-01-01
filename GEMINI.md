# Gemini CLI / Google Antigravity workspace instructions

This repository is the `prv_s` creative asset library for sound effects (SFX) and font typography. Follow [AGENTS.md](AGENTS.md) as the canonical repository policy.

## Motion Design Pro skill

The shared Agent Skill is installed at [`.agents/skills/motion-design-pro/SKILL.md`](.agents/skills/motion-design-pro/SKILL.md). Gemini CLI and Google Antigravity discover skills from this interoperable `.agents/skills/` location. Use it for video editing, motion graphics, animation, SFX selection, sound-to-scene matching, typography, font selection, and rendering.

To invoke explicitly:
- Gemini CLI: run `/skills list` to confirm discovery; use `/skills reload` after changes, then ask the agent to activate `motion-design-pro`. Workspace skills may require the workspace to be trusted and Gemini CLI may request approval before activating a skill.
- Antigravity: type `/motion-design-pro` in the agent prompt, or let automatic skill discovery activate it for a relevant task.

## Repository-first workflow

1. Read `AGENTS.md` and `README.md`.
2. For SFX, read `SFX_INDEX.csv`, `SFX_METADATA.csv`, `SFX_LIBRARY_GUIDE.md`, and `SFX_MATCHING_TEMPLATE.md`; audition actual WAV files in `WAV/`.
3. For typography, read `FONT_LIBRARY_GUIDE.md`, `FONT_INDEX.csv`, and `FONTS/README.md`.
4. Verify actual file availability before claiming an asset is local or installed.
5. Search `prv_s` first. If no suitable or sufficiently verified asset exists, search user-authorized repositories and authoritative sources, and report source and rights.

## Non-negotiable selection rules

- SFX semantic match to the visible action/scene is mandatory; timing and duration are checked only after action, source, acoustic character, and audition. A timing-only match is rejected. Typing needs typing/keystrokes; click needs a relevant click; checkmark needs an appropriate tick/confirmation; progress/status UI may need a restrained update cue or silence.
- Never infer SFX identity from filename, duration, waveform, or technical similarity group. Unheard clips are unverified. Prefer silence to unrelated sound.
- Typography must use one coherent system across scenes: one primary family and at most one secondary family unless an exception is justified. Define fixed text roles and verify glyph coverage, binary availability, renderer loading, and exact license.
- Preserve original assets and required license notices. Never claim an asset is commercially cleared, installed, or render-tested without evidence.
- Repository visibility is public; never expose credentials, tokens, or confidential material.
