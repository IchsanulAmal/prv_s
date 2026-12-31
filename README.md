# prv_s — Private Sound Effects Library

A curated collection of reusable sound effects for creative projects and audio workflows.

## Current readiness

**Operational for inventory lookup and manual audition; semantic catalog and licensing review are still pending.**

The 94 WAV files can be used now. A clip must be auditioned before an AI assistant describes its sound or claims it matches a visual action. Blank or `pending_audition` metadata is unknown, not a reason to block manual use and not permission to guess.

## Collection

- **94 unique sound effects**
- **Audio format:** WAV (PCM)
- **Sample rate:** 48 kHz
- **Bit depth:** 24-bit
- **Channels:** Mono
- **Duplicate review:** 6 duplicate copies removed; one representative retained per duplicate group.

## Listen to the preview

[Open or download the combined sound-effects preview (MP3)](SFX_Preview_All.mp3).

GitHub may display the MP3 as a downloadable file rather than an inline audio player. Download it to listen locally.

## Browse the sound effects

All individual WAV files are stored in the [WAV folder](WAV/), numbered from `SFX_001.wav` to `SFX_094.wav`.

The [MANIFEST.txt](MANIFEST.txt) lists each final filename, its source clip, duration, and duplicate copies removed. [SFX_INDEX.csv](SFX_INDEX.csv) provides the basic index. [SFX_METADATA.csv](SFX_METADATA.csv) holds semantic metadata fields; blank/`pending_audition` fields must not be guessed. [SFX_TECHNICAL_QC.csv](SFX_TECHNICAL_QC.csv) summarizes signal measurements, while [SFX_TECHNICAL_GROUPS.csv](SFX_TECHNICAL_GROUPS.csv) contains technical similarity buckets only. [SFX_PREVIEW_MAP.csv](SFX_PREVIEW_MAP.csv) contains preview positions verified by waveform alignment against the uploaded WAV and MP3 files. [SFX_TAGS.csv](SFX_TAGS.csv) is a bilingual synonym taxonomy and does not assign tags to clips. [SFX_MATCHING_TEMPLATE.md](SFX_MATCHING_TEMPLATE.md) standardizes matching reports. See [QC_REPORT.md](QC_REPORT.md) for validation status and limitations.

## Download and use

### Download the whole library

1. Open this repository on GitHub.
2. Select **Code → Download ZIP**.
3. Extract the ZIP archive.
4. Use the WAV files in your editor, game, video, or audio workflow.

### Clone with Git

```bash
git clone https://github.com/IchsanulAmal/prv_s.git
```

Because this repository is private, you must be signed in to an account that has access to it.

### Use an individual sound effect

Open a file in the `WAV/` folder and download it using GitHub's file controls. For automated workflows, use the file's GitHub raw URL with an authenticated method that has permission to access this private repository.

## Repository structure

```text
prv_s/
├── WAV/
│   ├── SFX_001.wav
│   ├── SFX_002.wav
│   └── ... SFX_094.wav
├── MANIFEST.txt
├── SFX_INDEX.csv
├── SFX_METADATA.csv
├── SFX_TECHNICAL_ANALYSIS.csv
├── SFX_TECHNICAL_GROUPS.csv
├── SFX_PREVIEW_MAP.csv
├── SFX_TAGS.csv
├── SFX_MATCHING_TEMPLATE.md
├── QC_REPORT.md
├── SFX_Preview_All.mp3
└── README.md
```

## Maintenance

When adding new sound effects:

1. Check for duplicates against the existing collection.
2. Keep the audio format consistent where possible (WAV, mono, 48 kHz, 24-bit PCM).
3. Assign the next available `SFX_###.wav` filename.
4. Update `MANIFEST.txt` and regenerate the combined preview if the collection changes.

## Access and privacy

This repository is **private**. Only the owner and users explicitly granted access can view or download its contents.

---

Maintained by [IchsanulAmal](https://github.com/IchsanulAmal).
