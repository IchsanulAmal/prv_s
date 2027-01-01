# GitHub Copilot instructions

Follow the canonical repository-wide rules in `AGENTS.md`. This public repository is the user's creative asset library for **sound effects (SFX) and font text/typography** for video, animation, and motion graphics.

## Before working
- Read `README.md` and `AGENTS.md`.
- For SFX, consult `SFX_INDEX.csv`, `SFX_METADATA.csv`, `MANIFEST.txt`, and files in `WAV/`.
- For typography, consult `FONT_INDEX.csv`, `FONT_LIBRARY_GUIDE.md`, and `FONTS/README.md`.
- Verify file presence before claiming an asset is locally available.

## SFX
Build a visual cue sheet before selecting sounds. Semantic action/object match is mandatory and comes before acoustic character and timing. A clip that only fits duration but depicts the wrong action must be rejected. Typing requires typing/keystroke texture; click/tap requires a discrete click; checkbox/checkmark needs a relevant tick/confirmation; progress/status UI needs a restrained update cue or silence. Audition every finalist; never infer meaning from filenames, duration, waveforms, or technical groups. If unheard, mark unverified. Prefer silence to an unrelated effect. Preserve WAV masters.

## Fonts
Use FONT_INDEX.csv as metadata discovery only; the MotionEditz font binaries are not stored here. Do not claim local availability or clearance without evidence. Establish one coherent type system per project: one primary family with deliberate weights and at most one secondary family for a distinct role. Map title, heading, body, caption/subtitle, and UI/data roles to fixed families/weights/sizes and reuse them across scenes. Do not pick a new font per scene for decoration. Check legibility, Indonesian glyph coverage, exact file availability, and license permissions. Never upload or redistribute a font binary without an exact license permitting it.

## Fallback and changes
Search `prv_s` first. If no suitable or sufficiently verified asset exists, search other user-authorized repositories and authoritative official sources. State source and license terms; do not assume a free download grants rights. Preserve originals. Make repository changes only when explicitly requested or approved. Public visibility does not grant reuse rights.
