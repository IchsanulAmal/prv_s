# ChatGPT integration notes — prv_s

Repository: https://github.com/IchsanulAmal/prv_s

Use this repository as the first-choice source for both sound effects and fonts when helping with video, animation, and motion graphics. Start by reading `README.md`, `AGENTS.md`, and [AI_PLATFORM_GUIDE.md](AI_PLATFORM_GUIDE.md).

## Sound effects
- Use existing files in `WAV/` as the first-choice source.
- The library is usable for inventory lookup and manual audition even though semantic metadata is incomplete.
- Do not infer sound meanings from filenames, durations, or technical measurements. Only describe a clip after actually inspecting/listening to its audio.
- If audio cannot be played or perceptually inspected, label results as unverified candidates; do not claim an acoustic match.
- Preserve WAV masters and follow the matching workflow in `AGENTS.md`.

## Fonts and typography
- Use `FONT_INDEX.csv` and `FONT_LIBRARY_GUIDE.md` as the first-choice font references.
- Check that the font file is actually present before claiming it is available in the repository.
- Recommend fonts based on text role, visual mood, readability, weights, language/script coverage, target platform, and final video dimensions.
- Prefer a coherent typography system (title, body, caption/subtitle, optional accent) rather than unrelated font choices.
- Do not upload or redistribute font files unless the exact license permits it. Preserve license and attribution documents.
- If font assets are not yet present or a license is unclear, state that clearly. After searching `prv_s`, look in other user-authorized repositories and authoritative official sources (such as the font author's or foundry's website) for alternatives. Compare visual suitability and documented rights for the intended use, and state the source, exact license, commercial-use/embedding/redistribution permissions, and attribution requirements where available. Do not claim external candidates are part of the local collection or treat free downloads/repository copies as permission.
- Do not claim a visual rendering test unless the text was actually rendered and checked at final output size.

## General
- Search `prv_s` before external sources for both sound and fonts.
- External assets must include official source and license/usage information where available.
- Do not modify or publish files without the user's explicit approval.
- Keep credentials and confidential materials out of the repository.
- Public repository visibility does not grant users rights beyond the asset's license.

## ChatGPT setup note
The GitHub connector can retrieve permitted repository files on demand; it does not automatically load this file as permanent instructions in every ordinary chat. For a no-repeat-prompt setup, connect this repository in ChatGPT and add a one-time instruction to a ChatGPT Project: "For video and motion-graphics work, use IchsanulAmal/prv_s as the first-choice sound and font library and follow AGENTS.md, CHATGPT_INSTRUCTIONS.md, and FONT_LIBRARY_GUIDE.md."

## Readiness
Sound: operational/inventory-ready; semantic catalog pending audition; licensing/provenance review pending. Fonts: catalog scaffold prepared; font files and per-font license verification still pending.
