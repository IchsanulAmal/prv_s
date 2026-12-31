# FONTS — Font Assets

This directory is reserved for font files whose licenses have been checked and explicitly permit redistribution in this repository.

## Before adding a font
1. Add its metadata to `../FONT_INDEX.csv`.
2. Verify the official source and exact license.
3. Confirm redistribution is permitted, separately from commercial use and embedding.
4. Include required license, copyright, OFL, and attribution files.
5. Store the font under a family-specific directory.
6. Confirm the file opens and the index path is correct.

If a font cannot legally be redistributed or the license is unclear, do not place its binary here. Record its metadata and official source URL in `FONT_INDEX.csv`, leave `file_path` blank, and use `not_redistributable` or `license_pending`.

See [FONT_LIBRARY_GUIDE.md](../FONT_LIBRARY_GUIDE.md) and [AGENTS.md](../AGENTS.md) for the complete rules.

## Intake review — user-uploaded font archive

Archive received: `Best-50-Fonts-For-Designers-by-mrgraphiz.zip`.

Initial technical inventory:
- 126 font files were found (TTF/OTF), despite the archive title saying “Best 50”.
- Internal family/style/version metadata was readable for the font files.
- The archive did not contain a separate license/readme/attribution document.
- Some filenames explicitly contain terms such as “PERSONAL USE”, “PersonalUseOnly”, or “DEMO”. These must be treated as rights-review warnings, not as permission for public redistribution.
- Font metadata embedding flags are technical hints only and do not establish the license.

**Disposition:** archive inventoried, but font binaries have not been copied into this repository. The files remain `license_pending` until the exact license and source for each family/version are established. Do not publish or redistribute these binaries based only on the archive title or download availability.


### Source information supplied by the user
- Download page: https://motioneditz.com/fonts-pack-for-designers
- Download method confirmed by the user: downloaded using the page's own download button.
- This records the stated origin of the archive; it does not by itself establish the license terms or redistribution rights for each font.
- Per-font license and provenance verification remains pending. Keep all 126 font binaries out of the public repository until permission to redistribute each file is established.


## Intake completion status — MotionEditz archive

Source page supplied by the user: https://motioneditz.com/fonts-pack-for-designers
Download method: user confirmed the archive was obtained using the page's own download button.

### Verified from the uploaded ZIP
- 126 TTF/OTF files detected (not 50 individual font files).
- Family, style, version strings, file format, and technical weight class were extracted from embedded font metadata where present.
- These are file-level entries; multiple files can belong to one family or represent different weights/styles.
- The original ZIP did not include a standalone license, readme, or attribution document.
- Several filenames/metadata contain personal-use or demo wording. These are explicit review warnings.
- No font binaries from this archive have been copied into this repository.

### Rights review
The source page could not be directly inspected during review because it returned a bot-verification page. A separate MotionEditz page for a different font pack is indexed as “Personal Use”; that is not proof of the terms for this archive. Do not transfer that page's license statement to these 126 files.

**Final disposition for this intake:** TECHNICAL INVENTORY COMPLETE; LICENSE / REDISTRIBUTION REVIEW BLOCKED; NOT CLEARED FOR PUBLIC REPOSITORY OR COMMERCIAL USE. All 126 files remain outside the repository, with rights fields unknown and status `license_pending` until each family/version has an authoritative license or written permission.

### Remaining actions before any font binary is added
1. Obtain original author/foundry license evidence for each family/version (not merely the pack download page).
2. Record personal/commercial use, embedding, redistribution, and modification permissions separately.
3. Preserve license and attribution documents.
4. Only then populate approved binary paths in `FONT_INDEX.csv` and copy files into family-specific folders under `FONTS/`.
