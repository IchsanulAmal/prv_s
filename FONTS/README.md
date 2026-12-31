# FONTS — Font Text and Typography Reference

## Current operating mode

**METADATA_INDEXED / LICENSE_UNVERIFIED / BINARIES_NOT_STORED**

The MotionEditz archive is recorded as a reference source for typography discovery. Metadata for all 126 TTF/OTF files has been extracted from the user-provided ZIP and committed to `FONT_INDEX.csv`. The font binaries themselves are not stored in this repository. Records are marked `metadata_only_license_pending`; permission fields remain `unknown`, and `file_path` is blank. AI assistants may search the indexed family/style metadata, but must not claim the font files are available from this repository.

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
- Searching the 126 extracted family/style metadata records in `FONT_INDEX.csv`.
- Searching other user-authorized repositories and authoritative official sources when the local index has no suitable or sufficiently verified candidate.
- Comparing candidates for visual fit, language coverage, software compatibility, and documented rights.

## What is not cleared

- No blanket commercial-use, embedding, redistribution, or modification permission is established.
- No font binary from the archive is stored in this repository.
- Do not claim that an archive font is installed, locally available, searchable by name in the repository, or render-tested unless separately verified.
- Do not commit or redistribute any archive binary based only on download availability.

## Before adding font metadata or binaries

1. Extract exact family, style, weight, format, and version from the source font file; do not guess from filenames.
2. Metadata records for all 126 archive font files are now present in `../FONT_INDEX.csv`; correct or enrich them only from source evidence.
3. Keep `metadata_only_license_pending` while rights remain unverified; leave permission fields unknown.
4. Obtain authoritative license evidence from the font author/foundry or another reliable rights holder.
5. Record commercial use, embedding, redistribution, modification, and attribution terms separately.
6. Preserve required license/copyright/OFL/attribution documents.
7. Add a binary only when its exact license permits redistribution in this repository.
8. Verify the file path, file integrity, and render behavior before marking it locally available.

See [FONT_LIBRARY_GUIDE.md](../FONT_LIBRARY_GUIDE.md) and [AGENTS.md](../AGENTS.md) for the complete workflow.


## Preliminary public-license research (2027-01-01)

The following upstream references identify open-font licensing for the named families, but they do not by themselves prove that every binary in the downloaded archive is byte-for-byte or release-identical to the upstream distribution. Keep each archive record's permission fields as `unknown` until the exact file/version and its accompanying notice are matched.

| Family in archive | Upstream evidence | Intake decision |
|---|---|---|
| Poppins | Google Fonts upstream metadata identifies the Poppins project and Open Font License (OFL); see https://github.com/google/fonts/blob/main/ofl/poppins/upstream_info.md | Strong candidate for OFL-licensed family; exact archive file/version and notice still need matching. |
| Montserrat | Adobe Fonts identifies Montserrat as an open-source Google font family; see https://fonts.adobe.com/fonts/montserrat | Open-source family evidence found; exact archive file/version and license notice still need matching. |
| Bebas Neue | Dharma Type's upstream repository states Bebas Neue v1.xxx and v2.000 are licensed under SIL OFL 1.1; see https://github.com/dharmatype/Bebas-Neue/blob/master/README.md | Strong candidate for OFL-licensed family; distinguish Bebas (not Neue), Bebas Neue Pro, and other derivatives. Exact archive file/version and notice still need matching. |

Important:
- This is a family-level research lead, not a legal clearance of the downloaded copies.
- Do not change `commercial_use`, `embedding_permission`, `redistribution_permission`, or `modification_permission` from `unknown` based solely on a family name.
- Do not upload binaries to this public repository until the exact license text and required notices for the exact file are confirmed.
- A font's ability to be used in a rendered video/image is not the same as permission to redistribute the font binary.
