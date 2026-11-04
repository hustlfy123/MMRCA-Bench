# MMRCA-Bench Demo

This directory contains a publicly shareable demonstration subset of **MMRCA-Bench**, a multimodal benchmark for root-cause analysis (RCA) in mobile networks.

## Why this is only a subset

The complete MMRCA-Bench is much larger than the material included here. GitHub repository and individual-file size limits make it impractical to publish the complete benchmark in this repository. Therefore, this release contains only a subset of cases to demonstrate the dataset schema, multimodal alignment, provenance records, and evaluation input format.

For this GitHub demonstration, each included case uses the reduced machine-data configuration:

- **20 drive-test metric records**;
- **20 network-alert records**;
- **20 element-log records**.

These reduced counts are intended for structure inspection and lightweight reproducibility. They are not the final benchmark scale. The full benchmark is planned to contain substantially larger, configurable machine-data traces and additional cases. After the ToolRCA paper is finally accepted, we plan to release the complete MMRCA-Bench through an appropriate distribution channel, subject to repository size, licensing, and data-release constraints.

The current build status is recorded in [`build_status.json`](build_status.json). A case is included in the public subset only after its required artifacts pass the local packaging and integrity checks. Cases that are still pending generation are listed in that file.

## What a case contains

Each case is derived from one source case in the TeleLogs dataset. The mapping is stored in [`source_mapping.json`](source_mapping.json), including the zero-based source index, one-based source case number, and source-content hash.

A packaged case follows the Table-4-style structure used by ToolRCA:

```text
cases/
└── M-0001/
    ├── case.json
    ├── solver_case.json
    ├── gold.json
    ├── source_mapping.json
    ├── source_measurements.json
    ├── checksums.json
    ├── collab_data/
    │   ├── meeting.json
    │   ├── chat.json
    │   ├── screenshots.json
    │   └── operations_docs.json
    ├── machine_data/
    │   ├── drive_metrics.jsonl
    │   ├── alerts.jsonl
    │   ├── element_logs.jsonl
    │   └── element_logs.log
    ├── media/
    │   ├── audio/
    │   │   ├── meeting.wav
    │   │   ├── turns/
    │   │   ├── tts_manifest.json
    │   │   ├── audio_alignment.json
    │   │   └── audio_qc.json
    │   └── screenshots/
    │       ├── *.png
    │       ├── *.svg
    │       ├── image_mapping.json
    │       └── render_manifest.json
    └── author/
        ├── source_case.json
        ├── manifest.json
        ├── screenshot_descriptions.json
        ├── media_mapping.json
        ├── demo_machine_manifest.json
        ├── demo_metric_provenance.json
        ├── demo_status.json
        └── demo_completed.json
```

## File descriptions

### Case-level files

- `case.json` contains the complete eleven-field case object used to describe the benchmark case: `case_id`, `alert_summary`, `user_report`, `machine_data`, `collab_data`, `vendor_style`, `root_cause`, `gold_evidence`, `difficulty`, `ue_mobility`, and `network_load`.
- `solver_case.json` is the solver-facing case representation. It excludes author-only root-cause and gold-evidence fields.
- `gold.json` stores author-side root-cause and evidence information. It should not be provided to an evaluated RCA system.
- `source_mapping.json` connects the packaged case to its TeleLogs source case.
- `source_measurements.json` preserves the source-aligned drive-test observations used by the rendering and generation pipeline.
- `checksums.json` records file hashes for package integrity verification.

### Collaboration data

The `collab_data` directory contains text-based multimodal evidence associated with the same TeleLogs case:

- `meeting.json`: English emergency-meeting transcript, speaker roles, turn order, and source references.
- `chat.json`: English engineer group-chat messages with participants, timestamps, replies, and source references.
- `screenshots.json`: screenshot descriptions and structured chart specifications.
- `operations_docs.json`: generated operations and maintenance documents, including configuration, neighbor, handover, and work-order material.

The collaboration artifacts are scenario-based synthetic reconstructions anchored to TeleLogs observations. They should be interpreted as correlated views of one case rather than statistically independent evidence sources.

### Machine data

The `machine_data` directory contains the reduced machine-side trace used by this demonstration:

- `drive_metrics.jsonl`: source-preserving drive-test records and explicitly marked synthetic extensions.
- `alerts.jsonl`: synthetic monitoring and alert records with lifecycle and provenance fields.
- `element_logs.jsonl`: synthetic network-element log records in structured form.
- `element_logs.log`: one-line rendered log text for tools that consume plain-text logs.

The demonstration uses 20 records in each of these three categories. The machine data should not be interpreted as the original TeleLogs dataset size or as a measurement of a production operator's event rate.

### Audio

The `media/audio` directory contains the meeting transcript's generated audio:

- `meeting.wav`: merged multi-speaker meeting audio.
- `turns/`: individual speaker-turn audio files and their metadata.
- `tts_manifest.json`: synthesis configuration, speaker assignment, source hash, and measured audio metadata.
- `audio_alignment.json`: mapping between transcript turns and measured audio time intervals.
- `audio_qc.json`: audio quality-control information when available.

The current implementation uses the local Piper TTS engine with the LibriTTS-R multi-speaker model. Audio is generated from the English meeting transcript and is intended as a reproducible synthetic modality, not as a recording of a real operator meeting.

### Screenshots

The `media/screenshots` directory contains rendered monitoring evidence:

- PNG files are raster images for direct inspection and model input.
- SVG files preserve the corresponding vector rendering.
- `image_mapping.json` links screenshot IDs to image paths and description references.
- `render_manifest.json` records the rendering metadata and source-specification hash.

The renderer uses a consistent monitoring-panel style. The time axis is aligned with the source measurements. When a source field is unavailable, the figure keeps it unknown or explicitly labels the available substitute; missing PRB utilization must not be inferred from scheduled RB counts.

### Author-side material

The `author` directory contains provenance, generation, validation, and review information. It is useful for dataset maintainers and auditors, but it should normally be excluded from solver prompts because it may contain source answers, root-cause guidance, generation details, or author-only evidence.

## Top-level files

- `dataset.jsonl`: one packaged Table-4-style case object per line for completed cases.
- `index.json`: paths and source mappings for completed cases.
- `source_mapping.json`: dataset-level source-case mapping.
- `demo_manifest.json`: frozen selection and reduced-count configuration.
- `build_status.json`: requested cases, completed cases, pending cases, and retained errors.
- `_work/`: private resumable build cache containing intermediate collaboration jobs and model responses. It is useful when continuing generation locally, but it should generally **not** be committed to GitHub because it can be very large and may contain intermediate authoring material.

## Reproducibility and use

This directory is a demonstration release, not a claim that the complete benchmark is present. To reproduce the full generation workflow, use the project-level builder and the source TeleLogs files with the required local models and API configuration. Do not commit API keys, private configuration files, or intermediate caches.

When using this subset in an experiment, report at least:

1. the exact case subset and source mapping version;
2. the machine-data configuration of 20/20/20;
3. whether author-side files and gold fields were excluded from model input;
4. the model, prompt, rendering, and TTS versions;
5. the fact that the collaboration modalities are synthetic and source-anchored.

For the benchmark definition, methodology, quality-control protocol, and planned full-scale release, please refer to the ToolRCA manuscript and the project documentation.
