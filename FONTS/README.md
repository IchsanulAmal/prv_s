# FONTS — Font Text and Typography Reference

## Current operating mode

**REFERENCE_ACTIVE / LICENSE_UNVERIFIED / INDEX_NOT_POPULATED**

The MotionEditz archive is recorded as a reference source for typography discovery. Its 126 TTF/OTF binaries are not stored in this repository. The repository's `FONT_INDEX.csv` currently contains only its header; individual family/style records have not yet been committed. Therefore AI assistants must not claim that the 126 fonts are searchable by name through the repository index.

## Archive source and intake facts

- Archive: `Best-50-Fonts-For-Designers-by-mrgraphiz.zip`
- Source page: https://motioneditz.com/fonts-pack-for-designers
- Download method: user confirmed download through the page's own button.
- 126 TTF/OTF files were detected, despite the archive title saying “Best 50”.
- Internal family/style/version metadata was readable during the earlier intake inspection.
- No standalone license, readme, or attribution document was included.
- Some filenames contain terms such as “PERSONAL USE”, “PersonalUseOnly”, or “DEMO”; these are rights-review warnings, not permission.
- Technical embedding flags do not establish a license.
- The source page could not be directly inspected during review because it returned a bot-verification page. A separate page for a different MotionEditz pack is not evidence of this archive's terms.

## What is enabled

- General typography guidance and font discovery strategy.
- Recording the archive's stated source and file count.
- Using individual metadata only after it has actually been added to `FONT_INDEX.csv`.
- Searching other user-authorized repositories and authoritative official sources when the local index has no suitable or sufficiently verified candidate.
- Comparing candidates for visual fit, language coverage, software compatibility, and documented rights.

## What is not cleared

- No blanket commercial-use, embedding, redistribution, or modification permission is established.
- No font binary from the archive is stored in this repository.
- Do not claim that an archive font is installed, locally available, searchable by name in the repository, or render-tested unless separately verified.
- Do not commit or redistribute any archive binary based only on download availability.

## Before adding font metadata or binaries

1. Extract exact family, style, weight, format, and version from the source font file; do not guess from filenames.
2. Add one record per font file/style to `../FONT_INDEX.csv`, with `file_path` blank while the binary is absent.
3. Use `metadata_only_license_pending` while rights remain unverified; leave permission fields unknown.
4. Obtain authoritative license evidence from the font author/foundry or another reliable rights holder.
5. Record commercial use, embedding, redistribution, modification, and attribution terms separately.
6. Preserve required license/copyright/OFL/attribution documents.
7. Add a binary only when its exact license permits redistribution in this repository.
8. Verify the file path, file integrity, and render behavior before marking it locally available.

See [FONT_LIBRARY_GUIDE.md](../FONT_LIBRARY_GUIDE.md) and [AGENTS.md](../AGENTS.md) for the complete workflow.
