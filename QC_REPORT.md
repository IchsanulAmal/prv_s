# Repository QC Report — prv_s
Date: 2027-01-01
Scope: structure, technical metadata, and preview-to-WAV alignment for the 94-file collection.

## Passed: source WAV structure
- 94 WAV files present, consecutively named SFX_001.wav through SFX_094.wav.
- All 94 files decoded successfully.
- All 94 files are mono, 48,000 Hz, PCM 24-bit.
- Duration range: 0.3031875–10.1035 seconds.
- Aggregate WAV duration: 136.8077917 seconds.
- No missing sequence numbers detected.

## Passed: preview alignment
- Uploaded MP3 preview duration: 178.6577917 seconds.
- Aggregate WAV duration plus 93 inter-clip gaps of 0.450 seconds equals 178.6577917 seconds.
- Compared each WAV waveform with its corresponding segment in the MP3 preview after decoding the MP3 to mono 48 kHz.
- All 94 segments passed waveform correlation validation.
- Minimum normalized correlation: 0.99951844.
- Median normalized correlation: 0.99999537.
- `SFX_PREVIEW_MAP.csv` contains the waveform-validated preview offsets.
- This confirms technical alignment of preview segments to WAV files; it does not identify the sounds or certify semantic labels.

## Pending: semantic and provenance review
- Semantic identity, acoustic descriptions, material/source labels, and visual-action tags still require listening-based verification.
- Technical groups are similarity buckets only, not sound categories.
- Licensing and provenance of source recordings have not been independently established.

## Operational decision
**OPERATIONAL / INVENTORY-READY; SEMANTIC CATALOG PENDING AUDITION; LICENSING / PROVENANCE REVIEW PENDING.**

The collection can be used now for inventory lookup, manual audition, and production workflows where the operator verifies the chosen sound. AI assistants may list candidate filenames, but must label them unverified when they cannot audition the WAV. Do not block all use solely because semantic metadata is incomplete. Do not claim confirmed semantic matches, complete semantic annotation, or rights clearance until the relevant reviews are completed.


## Font collection setup
- Added `FONT_INDEX.csv` as the structured font inventory schema.
- Added `FONT_LIBRARY_GUIDE.md` with typography selection, motion-graphics workflow, license checks, and QC requirements.
- Added `FONTS/README.md` with directory and redistribution rules.
- No font binaries have been added yet; the actual font collection and per-font license verification are pending.
- Do not claim a font is locally available until its file exists and is indexed. Do not claim redistribution clearance until the exact license is checked.

## Combined repository status
**SOUND: OPERATIONAL / INVENTORY-READY; SEMANTIC CATALOG PENDING AUDITION; LICENSING / PROVENANCE REVIEW PENDING.**

**FONTS: CATALOG SCAFFOLD READY; FONT FILES AND PER-FONT LICENSE REVIEW PENDING.**


## Font collection — current intake status
- Reference mode: **REFERENCE_ACTIVE / LICENSE_UNVERIFIED**.
- MotionEditz archive: 126 TTF/OTF files inventoried from the user-confirmed download page.
- The ZIP contained no standalone license/readme/attribution document.
- Font binaries are not stored in this repository.
- Catalog/reference discovery is enabled; installation, commercial use, embedding, modification, and redistribution rights are not established.
- Do not claim local availability or render verification for archive fonts.
- Do not add any archive font binary unless its exact license authorizes redistribution in this repository.
