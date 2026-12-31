# Asset Rights & Production Gate

Last reviewed: 2027-01-01

## Purpose
This register records what is known about each asset's usage rights. A technical file check, public download link, filename, font metadata, or presence in this repository is not proof of permission.

## Status meanings
- **Approved**: authoritative evidence for the exact asset/version supports the intended use, including public/commercial video use where relevant. Any conditions must be recorded.
- **Approved-with-conditions**: use is permitted only when all recorded license conditions are followed.
- **Restricted**: some use is allowed, but specified actions (such as redistribution or modification) are prohibited or require permission.
- **Pending**: evidence is incomplete or unavailable. AI may still search, compare, and recommend the asset for creative planning, including commercial-project planning, with clear disclosure. This is not proof of permission for final publication.
- **Do-not-use**: evidence indicates the intended use is prohibited.

## Discovery, recommendation, and production gate
1. **Pending does not mean hidden or unusable as a creative reference.** AI assistants may search, audition, describe when actually inspected, compare, and recommend Pending assets from this repository for inspiration and creative planning.
2. **The 94 SFX clips and 126 font records remain available.** The user has chosen to keep Pending SFX and font records available for AI discovery and recommendations. Preserve all files and IDs; do not delete or replace them.
3. When recommending a Pending asset, clearly disclose that its rights are unverified. Do not call it royalty-free, copyright-free, licensed, or commercially cleared.
4. If a Pending asset is proposed for a public, client, advertising, or monetized deliverable, explain the rights uncertainty and let the user make an informed decision or seek permission. Do not silently certify it as cleared or automatically suppress it from recommendations.
5. Treat **Do-not-use** assets as blocked. A **Restricted** asset may be used only for the specific use explicitly allowed in its notes; never redistribute the asset file where prohibited.
6. Pending is a precautionary evidence status, not a finding of infringement.
5. Keep rendered video use distinct from redistribution of source files. A font license may permit use in a rendered video while prohibiting redistribution of the font binary.
6. Do not claim that an asset is legally cleared based only on family-level web information or a download page. Evidence must match the exact file/version where possible.
7. Preserve license text, copyright notices, attribution, and other conditions. Record the evidence source and date.
8. If evidence is ambiguous, keep the status Pending and ask for proof from the creator/rightsholder or official source.

## Current decisions
- All 94 SFX clips are Pending because per-clip source/provenance and rights evidence has not been recorded.
- 18 Poppins files and one Montserrat Bold file are Approved-with-conditions based on embedded SIL OFL 1.1 evidence. Follow OFL terms; this status is file-specific.
- The archive's BebasNeue.otf is Restricted: its embedded Dharma Type EULA permits commercial/non-commercial work but prohibits redistribution without permission and prohibits modification.
- The separate legacy Bebas TTF and all remaining font records are Pending.
- Font binaries are not stored in this repository. A rights status does not imply binary availability.
- No claim is made that any Pending asset is unlawful. Pending means rights are not established; it remains eligible for creative recommendations, while final-use permission must not be misrepresented.

## Workflow for clearing an asset
1. Identify exact filename, version, creator/rightsholder, and source.
2. Obtain authoritative license text, receipt, permission email, or official rights-holder page that applies to that exact asset/version.
3. Record separately: public video use, commercial/monetized use, client work, embedding/synchronization, redistribution, modification, and attribution.
4. Update the asset row in `ASSET_RIGHTS_REGISTER.csv`; link or preserve the evidence.
5. Change status only when the evidence supports the exact intended use.
6. Re-check the register before generating or delivering a public video.

## Register
See [ASSET_RIGHTS_REGISTER.csv](ASSET_RIGHTS_REGISTER.csv) for the per-file record. It is a rights-tracking register, not legal advice or a guarantee against platform claims.
