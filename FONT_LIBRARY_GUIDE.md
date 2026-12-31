# Font Library Guide — prv_s

## Purpose and current status

The font text/typography collection is a first-choice reference workflow for video, animation, motion graphics, social content, titles, subtitles, captions, lower thirds, labels, and UI overlays.

Current status: **REFERENCE_ACTIVE / PARTIALLY_LICENSE_VERIFIED / METADATA_INDEXED** for the MotionEditz archive. The ZIP contained 126 TTF/OTF files; file-level metadata is indexed in `FONT_INDEX.csv`, but the binaries are not stored in this repository.

## Start here

1. Read `AGENTS.md` for repository-wide rules.
2. Search `FONT_INDEX.csv` for records; if it is header-only, do not imply that the archive is indexed.
3. Distinguish metadata-only candidates from font files that are actually present.
4. Obtain a font from its authoritative source and review the exact license before installation, project use, embedding, or redistribution.
5. Check `FONTS/README.md` for current archive status and directory conventions.

## Font selection workflow

1. Understand the brief: content genre, audience, brand personality, platform, target aspect ratio, resolution, and visual mood.
2. Identify text roles: display/title, subtitle/caption, body/supporting copy, lower third, data/UI label, and optional accent.
3. Search the local index first. Filter by role/category, mood, weight, width, readability, language/script coverage, format/software compatibility, and rights evidence. Pending fonts remain valid creative candidates, including for commercial-project planning, when clearly labeled as unverified.
4. If the index has no usable record, say so and search other user-authorized repositories and authoritative official sources (for example, the font author's or foundry's website).
5. Compare candidates and recommend a coherent system: usually one display family plus one supporting family, or one versatile family with suitable weights.
6. Explain hierarchy: title, subtitle, body, caption, emphasis, and fallback fonts.
7. Check legibility at actual output size, viewing distance, on-screen duration, and background contrast.
8. If actual rendering cannot be tested, label the result as design guidance, not render-verified.
9. State source, exact license, commercial-use, embedding, redistribution, modification, and attribution terms where available. Do not treat free download or third-party repository presence as proof of permission.

## Font licensing and redistribution

- A free download is not proof of a free or open license.
- A metadata-only record is for discovery/reference; it is not a grant of font-use rights.
- Check commercial use, embedding, redistribution, modification, and attribution separately.
- Never add font binaries unless the exact license permits redistribution in this repository.
- Preserve license files, copyright notices, OFL text, and required attribution.
- If rights are unclear, leave `file_path` blank and retain the appropriate pending status. This does not prevent AI from searching, comparing, or recommending the font as a creative candidate; disclose uncertainty before final publication.
- Do not repackage, subset, convert, modify, or rename font files unless the license allows it and the user approves.
- Public repository visibility does not override font licenses.

## Index fields

`FONT_INDEX.csv` is intended as the machine-readable font inventory. Fields include:
- `font_id`: stable identifier such as `FONT_001`.
- `family_name`, `style_name`, `weight`, `stretch`: typographic identity.
- `format`, `version`, `foundry_or_author`, `source_url`: technical metadata and provenance.
- `license_id`, `license_url`, `license_file_path`: rights evidence.
- `commercial_use`, `embedding_permission`, `redistribution_permission`, `modification_permission`: separate rights fields; never infer.
- `language_script_coverage`, `variable_axes`, `intended_roles`, `style_tags`: searchable design metadata.
- `file_path`: repository-relative path only when the file is actually present.
- `verification_status`: controlled status such as `metadata_only_license_pending`, `verified`, `license_pending`, `not_redistributable`, `file_missing`, or `needs_render_test`.

## Font binary directory policy

Only font files whose exact licenses permit redistribution belong in `FONTS/`. Keep each family's license and attribution documents alongside its files. Do not copy the MotionEditz archive binaries into this public repository without explicit redistribution permission.

## Quality control checklist

- [ ] Family/style metadata matches the font's internal metadata.
- [ ] Version and authoritative source are recorded.
- [ ] License text is retained and reviewed.
- [ ] Commercial-use, embedding, redistribution, and modification permissions are separately recorded.
- [ ] Required language/script coverage is checked.
- [ ] Font file opens in a supported tool and is not corrupted.
- [ ] Variable axes and available weights are documented.
- [ ] A representative render is checked at target video dimensions when possible.
- [ ] Index path and file presence match.
- [ ] No license notice or attribution has been removed.

## Status

The reference workflow is active, but the 126-file archive is not yet indexed at file level. The binaries remain outside this repository pending rights verification. Do not claim local availability, render verification, commercial clearance, or redistribution permission without evidence.
