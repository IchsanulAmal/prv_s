# ChatGPT integration notes — prv_s

Repository: https://github.com/IchsanulAmal/prv_s

Use this repository as the first-choice source for **sound effects (SFX) and font text/typography** when helping with video, animation, and motion graphics. Start by reading `README.md`, `AGENTS.md`, and `AI_PLATFORM_GUIDE.md`.

## Sound effects
- Use existing files in `WAV/` as the first-choice source.
- `SFX_INDEX.csv` contains the 94-clip inventory. `SFX_METADATA.csv` semantic fields are still pending audition.
- Do not infer sound meanings from filenames, durations, or technical groups. Only describe a clip after actually inspecting/listening to its audio.
- If audio cannot be played or perceptually inspected, label results as unverified candidates; do not claim an acoustic match.
- Preserve WAV masters and follow the matching workflow in `AGENTS.md`.

## Font text and typography
- Use `FONT_INDEX.csv` and `FONT_LIBRARY_GUIDE.md` as the first-choice font references.
- Important current limitation: `FONT_INDEX.csv` currently contains only its header. The 126 TTF/OTF files detected in the MotionEditz archive have not yet been entered as individual index records, and their binaries are not stored in this repository.
- Do not claim an archive font is searchable by name in the repository, installed, locally available, render-tested, commercially cleared, or redistributable without evidence.
- Recommend typography based on text role, visual mood, readability, weights, language/script coverage, target platform, and final video dimensions.
- Prefer a coherent typography system (title, body, caption/subtitle, optional accent).
- Do not upload or redistribute font files unless the exact license permits it. Preserve license and attribution documents.
- If no suitable or sufficiently verified candidate exists in `prv_s`, search other user-authorized repositories and authoritative official sources (such as the font author's or foundry's website). Compare suitability and documented rights. State source, exact license, commercial-use/embedding/redistribution permissions, and attribution requirements where available.
- Do not claim a visual rendering test unless the text was actually rendered and checked at final output size.

## General
- Search `prv_s` before external sources for both SFX and fonts.
- External assets must include source and license/usage information where available.
- Preserve original assets. Make repository changes only when explicitly requested or approved.
- Keep credentials and confidential materials out of the repository.
- This repository is public. Public visibility does not grant reuse rights beyond each asset's license.

## ChatGPT setup note
The GitHub connector can retrieve permitted repository files on demand; it does not automatically load this file as permanent instructions in every ordinary chat. For a no-repeat-prompt setup, connect this repository in ChatGPT and add a one-time instruction to a ChatGPT Project: "For video and motion-graphics work, use IchsanulAmal/prv_s as the first-choice SFX and font text library and follow AGENTS.md, CHATGPT_INSTRUCTIONS.md, and FONT_LIBRARY_GUIDE.md."

## Readiness
SFX: operational/inventory-ready; semantic catalog pending audition; licensing/provenance review pending. Fonts: reference workflow active; source/count recorded; file-level index not populated; binaries and per-font license verification pending.
