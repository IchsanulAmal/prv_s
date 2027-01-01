---
name: motion-design-pro
description: Select and match sound effects (SFX) to visible actions and scenes, build coherent typography systems, verify font loading and asset rights for video editing, motion graphics, animation, UI demos, and rendered content. Use whenever planning, editing, reviewing, or rendering video or motion-design work.
---

# prv_s — Motion Design Asset Selection Skill

## Purpose

Use this skill whenever selecting sound effects (SFX) or typography for video, motion graphics, animation, UI demonstrations, social content, or rendered scenes. The repository `prv_s` is the first-choice reference library. Follow `AGENTS.md`, `ASSET_RIGHTS_POLICY.md`, and the detailed SFX/font guides. This skill is an operational checklist; it does not override per-file evidence or license restrictions.

## 1. Mandatory SFX selection workflow

### Core rule

**Match the sound to the visible action and scene first. Timing and duration are checked only after semantic suitability.** A sound that fits a timeline slot but represents the wrong action must be rejected.

### A. Inspect and create a cue sheet

Before searching the audio library, inspect the video or the user's exact shot description. For each sound moment record:

- Timecode / start and end frame.
- Visible action (verb) and object.
- Implied sound source and material.
- Intended sound identity (literal, UI-like, ambience, transition, or stylized-but-relevant).
- Acoustic character, intensity, rhythm, mood, and role in the mix.

Do not begin with a duration target. If the video cannot be inspected, state that the cue sheet is based on the user's description.

### B. Search semantically, in this order

1. **Action + object:** search in Indonesian and English (e.g. mengetik/typing + keyboard).
2. **Source + material:** keyboard, touchscreen, switch, paper, glass, metal, mechanism, digital interface.
3. **Acoustic character:** attack, decay, texture, pitch, rhythm, intensity, dry/reverberant, discrete/continuous.
4. **Timing:** duration, onset frame, tail, transition, layering, and sync. Timing is last.

Examples (search concepts, not claims about any numbered clip):

| Visible action | Search for | Reject |
|---|---|---|
| Fingers typing | typing, keyboard, keystrokes | generic whoosh or unrelated click |
| Mouse/finger click | click, tap, button | impact that sounds too large or unrelated |
| Checkbox becomes checked | tick, check, confirmation | generic boom or arbitrary swipe |
| Toggle changes state | toggle, switch, on/off | unrelated notification or impact |
| Progress/status bar changes | progress, loading, update, status | dramatic whoosh/impact; often silence is better |
| Card/page swipe or scroll | swipe, scroll, friction, paper/card movement | generic click with no gesture character |

### C. Audition and classify every finalist

- Listen to every finalist and compare it with the visible action and scene tone.
- Never infer sound identity from filename, ID, duration, waveform, preview offset, or technical similarity group.
- Blank or `pending_audition` metadata is unknown. `SFX_TAGS.csv` is a search vocabulary, not proof that a tag describes a specific clip.
- If a clip cannot be heard, mark it `unverified`; do not call it a match.
- Classify candidates as:
  - `exact_semantic_match`
  - `close_semantic_match`
  - `stylized_but_relevant`
  - `timing_only_mismatch` — reject
  - `unrelated` — reject

Only the first three classes may proceed. Do not use a sound merely because its length is convenient. Prefer silence over an unrelated sound.

### D. Fit timing only after semantic approval

After a candidate passes the semantic and audition gates, adjust trim, in/out, gain, fade, EQ, or time-stretch only as appropriate. Do not process a clip into a misleading sound to force a match. Check onset against the actual action frame, not merely the start of a scene.

Layer only when each layer has a distinct audible purpose. Avoid repetitive generic clicks, whooshes, and impacts. Listen to the final mix with the video and check sync, clipping, masking, repetition, and abrupt tails. If joint audio/video QC was not performed, say so.

### E. Record the decision

Use `SFX_MATCHING_TEMPLATE.md`. Record the cue, exact file ID/path, audition status, semantic classification, reason it fits, placement, processing, and any rejected candidates. Preserve original WAV masters and edit working copies only.

All 94 SFX rights records are Pending until exact source/provenance and rights are verified. Pending clips may be explored and recommended with a clear rights caveat; do not call them royalty-free or commercially cleared.

## 2. Mandatory typography selection workflow

### Core rule

**Choose one coherent typography system for the whole project, not a different attractive font for each scene.** Consistency is the default; exceptions need a clear design/story reason.

### A. Understand the visual brief

Identify genre, audience, brand personality, mood, platform, aspect ratio, resolution, viewing distance, and expected on-screen duration. Define text roles before selecting families:

- Display / title.
- Section heading.
- Body / supporting copy.
- Subtitle / caption.
- UI / data label.
- Optional accent.

### B. Establish and lock a type system

- Default to **one primary family** with a deliberate range of weights.
- Use **at most one secondary family** only when it has a distinct role (for example, editorial display versus technical UI). A third family is exceptional and requires a documented reason.
- Create a role map with exact family, weight/style, size scale, tracking, line-height, capitalization, and fallback for each role.
- Reuse the same role map in every scene. Create hierarchy through size, weight, color, position, layout, tracking, and motion before adding another family.
- Do not change font family from scene to scene for decoration. A diegetic exception (e.g. text on a prop or terminal) must be contained and justified.

### C. Compare candidates fairly

Compare all candidates using the same specimens: a title/hook, a short paragraph, numbers/currency, UI labels, and Indonesian-language text. Check:

- Visual tone and fit with the art direction.
- Legibility at final output dimensions and actual viewing distance.
- Glyph coverage for the required language/scripts.
- X-height, character width, numerals, punctuation, available weights, and renderer/software compatibility.
- Contrast and time available to read the text.

Reject fonts that look attractive in isolation but break the visual voice, hierarchy, legibility, or required glyph coverage.

### D. Verify binary availability and rendering

- `FONT_INDEX.csv` is metadata, not an installable font directory. The MotionEditz archive's 126 font binaries are **not stored** in this repository.
- Verify that the actual TTF/OTF/WOFF/WOFF2 binary exists in the project before claiming local availability.
- Obtain missing binaries only from an authoritative source or a reputable package with an inspectable font license. Review the font license, not merely the package's code license.
- For Vite/bundled projects, install/import only required families and weights; lock dependency versions. For static HTML, put required WOFF2 files in the published asset directory and use correct relative `@font-face` URLs.
- Wait for fonts to load before capture/render where supported. Check network/runtime errors and inspect actual rendered specimens at target dimensions. `document.fonts.check()` alone is not proof that a requested family was actually loaded.
- Record family, weight, source/package, version, license, asset path, and render-test result. If loading fails, fix the import/path/bundle and render again; otherwise report the actual fallback used.

### E. Rights gate

Check `ASSET_RIGHTS_REGISTER.csv`, `ASSET_RIGHTS_POLICY.md`, and `FONTS/README.md`. Current repository facts:

- 18 Poppins files and one Montserrat Bold file have embedded SIL OFL 1.1 evidence and are Approved-with-conditions subject to OFL terms.
- The archive's `BebasNeue.otf` is Restricted under its embedded Dharma Type EULA; redistribution without permission and modification are prohibited.
- The separate legacy Bebas TTF and remaining font records are Pending.
- Font binaries from the MotionEditz archive are not stored in this repository.

Never infer permission from a family name, filename, metadata, download page, or another version's license. Preserve all notices and attribution. Do not add font binaries unless the exact license permits redistribution in this public repository. Distinguish permission to use a font in rendered video from permission to redistribute the font file.

## 3. Final quality gates

Before delivery, confirm:

- [ ] Every selected SFX was actually auditioned.
- [ ] Every SFX matches the visible action/object semantically; timing was checked afterward.
- [ ] No `timing_only_mismatch` or unrelated sound was used.
- [ ] Silence was considered where no relevant sound exists.
- [ ] Final audio/video sync and mix were checked, or the limitation is disclosed.
- [ ] One consistent type system is applied across scenes.
- [ ] Font role map, weights, fallbacks, glyph coverage, and final-size legibility are checked.
- [ ] Actual font binary availability and renderer loading are verified.
- [ ] Asset rights and attribution are disclosed and respected.
- [ ] Original repository assets and masters remain unchanged.

## 4. Repository references

- `AGENTS.md`: canonical repository rules.
- `SFX_LIBRARY_GUIDE.md`: detailed semantic SFX matching.
- `SFX_MATCHING_TEMPLATE.md`: cue sheet and candidate decision report.
- `SFX_INDEX.csv`, `SFX_METADATA.csv`, `SFX_TAGS.csv`: inventory and search data.
- `FONT_LIBRARY_GUIDE.md`, `FONT_INDEX.csv`, `FONTS/README.md`: font discovery, consistency, binary and licensing workflow.
- `ASSET_RIGHTS_POLICY.md`, `ASSET_RIGHTS_REGISTER.csv`: rights gate.

Repository-first means search this repository first; it does not mean pretending missing binaries exist or using semantically incorrect assets.
