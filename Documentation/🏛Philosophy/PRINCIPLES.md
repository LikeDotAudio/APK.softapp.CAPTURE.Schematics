# Principles — CAPTURE.Schematics

The principles this code keeps, each pointed at the line that keeps it. Ecosystem rules are cited, not copied: [Refusal over fabrication](../../../../../../../Documentation/%F0%9F%8F%9BPhilosophy/Doctrine/readme.Refusal%20over%20fabrication.md), [Soft Apps](../../../../../../../Documentation/%F0%9F%8F%9BPhilosophy/Soft%20Apps/readme.Soft%20Apps.md).

← [Wiki home](../README.md)

| # | Principle | Kept by |
|---|---|---|
| 1 | **Unknown says unknown.** A file that cannot be opened yields `"Unknown"` / `"Unknown DXF"` and `is_vector_drawing: false`, not a guessed type. | `cad_plugin.rs:120` `empty()`, `dxf_plugin.rs:104` `empty()` |
| 6 | **The extension is the claim, the header the evidence.** A CAD/vector file is named only by a magic it carries (`AC10xx`, DXF group code 0 or binary sentinel, `%!PS`, `C5 D0 D3 C6`, `%PDF`); otherwise `"Unknown"`, `is_vector_drawing: false`, `#cad_unverified`. A short file is read as what it has, never zero-padded. | `cad_plugin.rs:28-60` `parse_file`/`identify`, `unrecognised()`; tests at the foot of the file |
| 2 | **No invented confidence on screen.** Classifier confidence renders through `formatConfidence()`; an image the classifier could not read shows "not measured" and its metrics show `—`. | `schematicsFinder.ts:67`, `:122`, metrics rows `:133–136` |
| 3 | **Names from disk are text, not markup.** File names, relative paths, alt text and classifier traits pass through `escapeHTML` before `innerHTML`. | `schematicsFinder.ts:65`, `:98`, `:104`, `:107`, `:130–131` (imported from Scanalyzer's `./lib/html`) |
| 4 | **Lossy on purpose, and says so.** The DXF reader counts entities and lists layers and text; it does not render (`svg_preview: None`). | `dxf_plugin.rs:92` |
| 5 | **Thick core, soft front.** Parsing is Rust; the inspector is the browser; they meet over HTTP (`POST /api/dxf-parse`) rather than by linking. | `dxf_plugin.rs:19` `parse_bytes`, `schematicsFinder.ts:8` |

## Where the code still falls short

- **One corpus in the keyword list.** `isSchematicFilename()` keys on part numbers such as `t1202a`, `m480c` (`schematicsFinder.ts:159`) — a hard-coded corpus list in source rather than a tunable.
- All three files are copies of Scanalyzer files; `SCANALYZER.Like.audio/01_CAPTURES/sync_copies.py --check` (run by the root `scanalyzer.yml`) fails on any drift from the Scanalyzer originals; `--write` copies them over.
