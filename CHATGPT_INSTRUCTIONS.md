# ChatGPT integration notes — prv_s

Repository: https://github.com/IchsanulAmal/prv_s

This is a private sound-effects library. When working with this repository:
- Start by reading `README.md`, `AGENTS.md`, `SFX_INDEX.csv`, and `MANIFEST.txt`.
- Use existing files in `WAV/` as the source of truth.
- Do not infer sound meanings from filenames alone; inspect/listen to the actual audio before describing a clip.
- Do not change or publish files without the user's explicit approval.
- Keep the repository private and never expose credentials.
- When adding approved clips, check duplicates and update the index, manifest, and combined preview.

## Important ChatGPT setup note
The GitHub app/connector can retrieve permitted repository files on demand; it does not automatically load this file as permanent instructions in every ordinary ChatGPT chat. For a no-repeat-prompt setup, connect this repository in ChatGPT and add a one-time instruction to a ChatGPT Project that uses this repository: "For sound-effects tasks, use the connected GitHub repository IchsanulAmal/prv_s as the source of truth and follow CHATGPT_INSTRUCTIONS.md and AGENTS.md." If the GitHub app is unavailable in that chat surface, the repository cannot be assumed to be accessible.
