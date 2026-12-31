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
- Preview map updated with verified waveform-alignment status.

## Pending: semantic and provenance review
- Semantic identity, acoustic descriptions, material/source labels, and visual-action tags still require listening-based verification.
- Technical groups are similarity buckets only, not sound categories.
- Licensing and provenance of source recordings have not been independently established.

## Release status
STRUCTURE_READY; PREVIEW_ALIGNMENT_VERIFIED; SEMANTIC_CATALOG_PENDING_AUDITION; LICENSING_REVIEW_PENDING.

The collection is technically indexed and preview-aligned. Do not describe it as fully semantically annotated or rights-cleared until the pending reviews are completed.
