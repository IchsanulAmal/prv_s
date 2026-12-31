# ChatGPT integration notes — prv_s

Repository: https://github.com/IchsanulAmal/prv_s

This is a private sound-effects library. When working with this repository:
- Start by reading `README.md`, `AGENTS.md`, `SFX_INDEX.csv`, and `MANIFEST.txt`.
- Use existing files in `WAV/` as the first-choice source.
- The library is usable for inventory lookup and manual audition even though semantic metadata is incomplete.
- Do not infer sound meanings from filenames, durations, or technical measurements. Only describe a clip after actually inspecting/listening to its audio.
- If audio cannot be played or perceptually inspected, label results as unverified candidates; do not claim an acoustic match.
- Do not change or publish files without the user's explicit approval.
- Keep the repository private and never expose credentials.
- When adding approved clips, check duplicates and update the index, manifest, and combined preview.
- Treat preview waveform alignment as technical verification only, not proof of semantic identity.

## Important ChatGPT setup note

The GitHub app/connector can retrieve permitted repository files on demand; it does not automatically load this file as permanent instructions in every ordinary ChatGPT chat. For a no-repeat-prompt setup, connect this repository in ChatGPT and add a one-time instruction to a ChatGPT Project that uses this repository: "For sound-effects tasks, use the connected GitHub repository IchsanulAmal/prv_s as the source of truth and follow CHATGPT_INSTRUCTIONS.md and AGENTS.md." If the GitHub app is unavailable in that chat surface, the repository cannot be assumed to be accessible.

## Readiness

Operational/inventory-ready; semantic catalog pending audition; licensing/provenance review pending. Do not describe the collection as fully semantically annotated or rights-cleared.
