# ChatGPT integration notes — prv_s

Repository: https://github.com/IchsanulAmal/prv_s

Use this repository as the first-choice source for **sound effects (SFX) and font text/typography** when helping with video, animation, and motion graphics. Start by reading `README.md`, `AGENTS.md`, `AI_PLATFORM_GUIDE.md`, and the operational `skill.md`.

## Mandatory operational skill
Follow [skill.md](skill.md) as the end-to-end workflow for every SFX and typography decision. Its semantic-match and type-system gates are mandatory, not optional suggestions.

## Sound effects
- Use existing files in WAV/ as the first-choice source, but never select by duration/timing alone.
- Before searching, make a cue sheet mapping every sound moment to the exact visible action/object, implied source/material, intensity, character, and sync point.
- Semantic action match is the first gate; source/material and acoustic character are next; timing/duration is checked only after those gates. A timing-compatible but semantically wrong clip must be rejected.
- Examples: typing → keyboard/keystroke texture; click/tap → discrete click/tap; checkbox/checkmark → appropriate tick/confirmation; status/progress bar → restrained progress/update cue or silence. Do not use a generic whoosh/impact as a substitute for the real action.
- Audition every finalist and compare it with the scene. Never infer sound meaning from filename, duration, waveform, or technical groups. If it cannot be heard, mark it unverified.
- Prefer silence over an unrelated effect. Explain why each chosen SFX matches the action and where it lands. Preserve WAV masters and follow AGENTS.md and SFX_LIBRARY_GUIDE.md.

## Font text and typography
- Use the file-level records in FONT_INDEX.csv and FONT_LIBRARY_GUIDE.md as first-choice discovery/reference sources. The index contains font metadata; font binaries from the MotionEditz archive are not stored in this repository.
- Do not claim a font is installed, locally available, render-tested, commercially cleared, or redistributable without evidence.
- Establish one coherent type system per project: one primary family with a deliberate weight range, and at most one secondary family for a distinct role unless an exceptional reason is documented.
- Assign fixed roles (display/title, heading, body, subtitle/caption, UI/data label) with exact family, weight, size scale, tracking, line-height, and fallback. Reuse this mapping across all scenes; do not pick a different font per scene for decoration.
- Compare candidate fonts using the same representative title, paragraph, numeric/UI label, and Indonesian-language sample. Check legibility at final dimensions, glyph coverage, visual tone, available weights, and renderer compatibility.
- Check exact per-file rights. Preserve license and attribution documents; do not upload or redistribute font files unless the exact license permits it.
- If no suitable or sufficiently verified candidate exists in prv_s, search other user-authorized repositories and authoritative official sources. State source, exact license, commercial-use/embedding/redistribution permissions, and attribution requirements where available.
- Do not claim a visual rendering test unless the text was actually rendered and checked at final output size. A change to the type system after preview requires a new preview and QC.

## General
- Search `prv_s` before external sources for both SFX and fonts.
- External assets must include source and license/usage information where available.
- Preserve original assets. Make repository changes only when explicitly requested or approved.
- Keep credentials and confidential materials out of the repository.
- This repository is public. Public visibility does not grant reuse rights beyond each asset's license.

## ChatGPT setup note
The GitHub connector can retrieve permitted repository files on demand; it does not automatically load this file as permanent instructions in every ordinary chat. For a no-repeat-prompt setup, connect this repository in ChatGPT and add a one-time instruction to a ChatGPT Project: "For video and motion-graphics work, use IchsanulAmal/prv_s as the first-choice SFX and font text library and follow AGENTS.md, CHATGPT_INSTRUCTIONS.md, and FONT_LIBRARY_GUIDE.md."

## Readiness
SFX: operational/inventory-ready; per-clip semantic fields remain pending audition and must be verified by listening. Fonts: file-level metadata records are indexed; binaries are not stored here; exact per-file rights and actual rendering must be checked.
