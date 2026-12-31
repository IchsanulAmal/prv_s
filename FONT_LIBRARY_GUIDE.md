# Font Library Guide — prv_s

## Purpose and current status

The font collection is a first-choice **reference library** for typography used in video, animation, motion graphics, social content, titles, subtitles, captions, lower thirds, labels, and UI overlays.

Current status: **REFERENCE_ACTIVE / LICENSE_UNVERIFIED** for the MotionEditz archive. The archive contained 126 TTF/OTF files, but the binaries are not stored in this repository and no standalone license documentation was supplied. This permits catalog/reference use of actually recorded metadata; it does not establish permission to install, use commercially, embed, modify, or redistribute any font.

## Start here

1. Read `AGENTS.md` for repository-wide rules.
2. Search `FONT_INDEX.csv` for recorded families, styles, weights, roles, language coverage, and rights status.
3. Distinguish metadata-only candidates from font files that are actually present.
4. Obtain the font from its authoritative source and review the exact license before installation, project use, embedding, or redistribution.
5. Check `FONTS/README.md` for current archive status and directory conventions.

## Font selection workflow

1. Understand the brief: content genre, audience, brand personality, platform, target aspect ratio, resolution, and visual mood.
2. Identify text roles: display/title, subtitle/caption, body/supporting copy, lower third, data/UI label, and optional accent.
3. Search the local index first. Filter by:
   - role and typographic category (serif, sans-serif, slab, monospace, display, handwritten/script);
   - tone (editorial, cinematic, modern, playful, technical, elegant, documentary, etc.);
   - weight, width, contrast, x-height, and readability;
   - required language and writing-system coverage;
   - available font formats and software compatibility;
   - verified license permissions.
4. Recommend a coherent system, usually one display family plus one supporting family, or one versatile family with a suitable weight range. Avoid unnecessary font mixing.
5. Explain hierarchy: title, subtitle, body, caption, emphasis, and fallback fonts.
6. Check legibility at the actual final output size, expected viewing distance, on-screen duration, and background contrast. Consider stroke, shadow, backing panel, or spacing only when needed.
7. If actual rendering cannot be tested, clearly label the recommendation as design guidance rather than render-verified.
8. If no suitable or sufficiently verified local candidate exists, search other user-authorized repositories and authoritative official sources (for example, the font author's or foundry's website). Compare candidates for visual fit, language coverage, software compatibility, and documented rights for the intended project. State the exact source, license, commercial-use, embedding, redistribution, and attribution terms where available. Prefer a clearly licensed candidate; do not treat a third-party repository upload or free download as proof of permission. Do not silently claim an external font is part of this repository.

## Font licensing and redistribution

- A free download is not proof of a free or open license.
- A metadata-only catalog entry can be used for discovery and reference; it is not a grant of font-use rights.
- Check commercial-use, embedding, redistribution, modification, and attribution terms separately.
- Never add font binaries unless the exact license permits redistribution in this repository.
- Keep license files, copyright notices, OFL text, and required attribution alongside the font.
- If redistribution is not permitted or the license is unclear, record metadata and official source URL only; leave `file_path` blank and mark the record `license_pending` or `not_redistributable`.
- Do not repackage, subset, convert, modify, or rename font files unless the license allows it and the user approves.
- Do not commit fonts obtained from private subscriptions or client-provided packages unless redistribution is explicitly authorized.
- Public repository visibility does not override any font license.

## Index fields

`FONT_INDEX.csv` is the source of truth for font metadata. Important fields:
- `font_id`: stable unique identifier such as `FONT_001`.
- `family_name`, `style_name`, `weight`, `stretch`: typographic identity.
- `format`: TTF, OTF, WOFF, WOFF2, variable TTF/OTF, etc.
- `version`, `foundry_or_author`, `source_url`: provenance.
- `license_id`, `license_url`, `license_file_path`: rights evidence.
- `commercial_use`, `embedding_permission`, `redistribution_permission`, `modification_permission`: use rights; never infer these from availability.
- `language_script_coverage`: verified language and script support.
- `variable_axes`: e.g. wght, wdth, opsz, slnt when applicable.
- `intended_roles`, `style_tags`: searchable recommendations, not a substitute for visual review.
- `file_path`: repository-relative path only when the file is actually present.
- `verification_status`: use controlled values such as `metadata_only_license_pending`, `verified`, `license_pending`, `not_redistributable`, `file_missing`, or `needs_render_test`.

## Suggested folder structure

```text
FONTS/
├── README.md
├── FAMILY_NAME/
│   ├── font files permitted for redistribution
│   ├── LICENSE.txt
│   └── OFL.txt (when applicable)
└── ...
```

Keep each family's license and attribution files with its font files. Avoid placing a font binary in the repository until redistribution permission is confirmed.

## Quality control checklist

- [ ] Family and style names match the font's internal metadata.
- [ ] Version and source are recorded.
- [ ] License text is retained and reviewed.
- [ ] Commercial-use, embedding, redistribution, and modification permissions are separately recorded.
- [ ] Required language/script coverage is checked.
- [ ] Font file opens in a supported tool and is not corrupted.
- [ ] Variable axes and available weights are documented.
- [ ] A representative render is checked at target video dimensions when possible.
- [ ] Index path and file presence match.
- [ ] No license notice or attribution has been removed.

## Status

The reference workflow is active. The MotionEditz archive's binaries remain outside this repository pending rights verification. A candidate is not considered installed, locally available, render-tested, or cleared for commercial use until those facts are separately established.
