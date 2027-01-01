# SFX Matching Report Template

Use this template for every video/audio matching task. Search the `prv_s` repository first.

## 1. Visual breakdown — complete before searching
| Time range / frame | Visible action and object | Implied source/material | Intended sound identity | Intensity / tone | Sound role |
|---|---|---|---|---|---|
| 00:00–00:00 | [e.g. fingers type on keyboard] | [keyboard / keys] | [typing / keystrokes] | [soft, fast, dry] | [synchronized action] |

Do not begin with duration. Describe what the viewer sees and what sound that action should plausibly make. For abstract/UI scenes, state whether the intended sound is literal, interface-like, or stylized-but-relevant.

## 2. Semantic search passes
Search prv_s first. Record exact bilingual queries and clips actually auditioned.

1. **Action/object pass (mandatory):** search the visible verb and object (typing/keyboard, click/tap, toggle, checkbox/tick, confirmation, notification, progress/status update, swipe, scroll, card/paper movement).
2. **Source/material pass:** search the implied source and material (keyboard, touchscreen, switch, paper, glass, metal, digital UI, mechanism).
3. **Acoustic pass:** compare attack, decay, texture, pitch, rhythm, intensity, and discrete/continuous character.
4. **Timing pass (last):** compare duration, in/out points, sync frame, tail, transition role, and layering.

**Hard rejection rule:** a clip that only fits the timing but represents the wrong action is rejected. Typing needs typing/keystroke texture, not a generic whoosh; a checkmark needs an appropriate tick/confirmation; a progress bar may use a restrained update cue or silence. Never force a sound onto a scene because a timeline slot exists.

## 3. Candidate comparison
| Candidate / filename | Auditioned? | Action match | Source/material match | Acoustic character | Timing fit | Classification | Decision / reason |
|---|---:|---|---|---|---|---|---|
| SFX_###.wav | yes/no | exact/close/none | exact/close/none | [notes] | [notes] | exact_semantic_match / close_semantic_match / stylized_but_relevant / timing_only_mismatch / unrelated | use/reject + reason |

Only exact_semantic_match, close_semantic_match, or stylized_but_relevant can be selected. Unheard candidates are unverified, not confirmed matches. Do not infer meaning from filename, duration, waveform, or technical groups.

## 4. Final placement
| Video time / frame | Visible action | SFX file | Why it matches this action | In/out point | Gain / processing | Layering purpose |
|---|---|---|---|---|---|---|

Prefer silence over an unrelated effect. Add layers only when each has a distinct purpose. Do not use one generic click for multiple UI states when the actions should sound different.

## 5. Fallback log
Only after three deliberate passes in `prv_s` fail:
- Other user-authorized repositories searched:
- External library and exact asset URL:
- Exact license / commercial-use / embedding terms checked:
- Attribution required:
- Reason selected / rejected:

Never assume a download is licensed for commercial use. Do not bypass paywalls or access controls.

## 6. QC
- [ ] Visual timing actually checked against audio timing.
- [ ] Every selected file was auditioned.
- [ ] Exact match vs approximation clearly stated.
- [ ] No unrelated sound silently substituted.
- [ ] Master WAVs preserved; edits made on working copies only.
- [ ] Fallback license and attribution recorded.
- [ ] Final mix checked for clipping, masking, and abrupt tails.
