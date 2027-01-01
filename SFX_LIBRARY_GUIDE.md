# SFX Library Guide — prv_s

## Purpose and status
Use this guide to match the repository's 94 WAV clips to video, animation, motion graphics, UI demonstrations, and other visual sequences. Inventory and preview alignment are available, but per-clip semantic fields remain pending audition. Never treat the full collection as semantically labeled until clips have actually been listened to and described.

## Non-negotiable principle
**Match the meaning of the sound to the visible action first. Timing is a technical constraint, not the definition of a match.** A clip with the right duration but the wrong action is not a suitable SFX.

## Workflow
1. Inspect the video or read the user's precise shot description.
2. Make a cue sheet for every intended sound: time/frame, visible verb, object, implied physical/digital source, material, intensity, emotional tone, sound role, and whether the sound should be literal, UI-like, or stylized.
3. Search the local repository first using four passes: action/object in English and Indonesian; implied source/material; acoustic character (attack, decay, texture, pitch, rhythm, intensity); duration, timing, sync, tail, and layering.
4. Audition every finalist. Compare it with the visual action, not just the waveform or timeline.
5. Reject semantic mismatches even if their duration fits. Prefer no sound over an unrelated sound.
6. After semantic approval, fit the clip to the exact action frame and adjust trim, gain, fades, EQ, or time-stretch only as appropriate. Do not process a clip into a misleading sound merely to force a match.
7. Check the combined mix for sync, clipping, masking, excessive repetition, and abrupt tails.
8. If no local clip is suitable, search user-authorized alternatives and reputable libraries; record exact asset URL, license, commercial-use permissions, and attribution.

## Action-to-sound examples
| Visible action | Search concepts | Expected match / rejection rule |
|---|---|---|
| Typing | typing, keyboard, keystrokes, mengetik, papan ketik | Keyboard/keystroke rhythm and texture; reject generic whoosh/impact |
| Mouse click or finger tap | click, tap, button, klik, ketuk | Discrete click/tap with suitable physical or UI character |
| Checkbox/checkmark | tick, check, confirm, centang, konfirmasi | Small tick or confirmation cue; not a heavy impact unless the visual warrants it |
| Toggle/switch | toggle, switch, on/off, sakelar | Switch-like movement/click or restrained UI state-change cue |
| Notification | notification, alert, ping, notifikasi | Short attention cue with tone appropriate to urgency |
| Progress/status bar | progress, loading, update, status, proses | Subtle progress/update cue only if meaningful; often silence is preferable |
| Swipe/scroll | swipe, scroll, geser, gulir | Soft friction/gesture sound only when it fits the interface and visual style |
| Card/paper movement | paper, card, page, slide, kertas, kartu | Paper/card movement texture, not generic digital effects |
| Success/error state | success, error, confirmation, failure | Distinguishable but restrained status cue that matches the state and brand tone |

These are search prompts, not assignments to any SFX_### file. Never label a clip until it has been auditioned.

## Candidate classification
- exact_semantic_match: audible source/action clearly matches.
- close_semantic_match: same action/source family with a minor acoustic difference.
- stylized_but_relevant: designed UI/graphic cue that reinforces the action without pretending to be literal.
- timing_only_mismatch: duration/sync fits but semantic identity does not; reject.
- unrelated: does not represent or support the action; reject.

## Metadata discipline
- SFX_METADATA.csv blank or pending_audition fields mean unknown.
- Fill semantic descriptions, visual_actions, and bilingual tags only after listening.
- SFX_TAGS.csv is a bilingual search vocabulary, not a per-file tag assignment list.
- Technical similarity groups and preview alignment do not identify the sound.
- Never fabricate descriptions or claim semantic completion.

## Mix and delivery
- Use working copies; preserve master WAVs.
- Sync to the action's actual onset, not merely the beginning of a scene.
- Use only the number of layers needed. Every layer must have a distinct function.
- Avoid repetitive generic whooshes, clicks, and impacts.
- If no relevant clip exists or audio cannot be auditioned, report the limitation and leave the cue silent/unverified rather than inventing a match.

## Rights
Check ASSET_RIGHTS_REGISTER.csv and ASSET_RIGHTS_POLICY.md. The 94 SFX rights/provenance records remain Pending. Pending clips may be auditioned and recommended with uncertainty disclosed, but do not claim royalty-free or commercially cleared status. Record source and attribution requirements for external fallback assets.
