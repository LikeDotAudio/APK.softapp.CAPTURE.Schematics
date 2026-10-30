# Principles — CAPTURE.Schematics

The principles this code keeps, each pointed at the line that keeps it. Ecosystem rules are cited, not copied: [Refusal over fabrication](../../../../../../../Documentation/%F0%9F%8F%9BPhilosophy/Doctrine/readme.Refusal%20over%20fabrication.md), [Soft Apps](../../../../../../../Documentation/%F0%9F%8F%9BPhilosophy/Soft%20Apps/readme.Soft%20Apps.md).

← [Wiki home](../README.md)

| # | Principle | Kept by |
|---|---|---|
| 1 | **Unknown says unknown.** A file that cannot be opened yields `"Unknown"` / `"Unknown DXF"` and `is_vector_drawing: false`, not a guessed type. | `cad_plugin.rs:62` `empty()`, `dxf_plugin.rs:104` `empty()` |
| 2 | **No invented confidence on screen.** Classifier confidence renders through `formatConfidence()`; an image the classifier could not read shows "not measured" and its metrics show `—`. | `schematicsFinder.ts:66`, `:121`, metrics rows `:131–134` |
| 3 | **Names from disk are text, not markup.** File names, relative paths, alt text and classifier traits pass through `escapeHTML` before `innerHTML`. | `schematicsFinder.ts:64`, `:97`, `:103`, `:106`, `:129–130`, `:166` |
| 4 | **Lossy on purpose, and says so.** The DXF reader counts entities and lists layers and text; it does not render (`svg_preview: None`). | `dxf_plugin.rs:92` |
| 5 | **Thick core, soft front.** Parsing is Rust; the inspector is the browser; they meet over HTTP (`POST /api/dxf-parse`) rather than by linking. | `dxf_plugin.rs:19` `parse_bytes`, `schematicsFinder.ts:7` |

## Where the code still falls short

- **Tags come from the extension, not the bytes.** `CadPlugin::parse_file` tags `.dwg`/`.dxf`/`.ai`/`.eps` by name and sets `is_vector_drawing: true` for any file it opened; `version` reads `"Standard"` when the magic does not match — a stand-in value (`cad_plugin.rs:17–58`).
- **`PK\x03\x04` is a ZIP signature**, yet it is labelled "Adobe Illustrator PDF-based AI" (`cad_plugin.rs:47`); a PDF-based AI starts `%PDF`.
- **A short file is read as zeros.** `read_exact` failure is ignored (`cad_plugin.rs:24`).
- **One corpus in the keyword list.** `isSchematicFilename()` keys on part numbers such as `t1202a`, `m480c` (`schematicsFinder.ts:158`) — a hard-coded corpus list in source rather than a tunable.
- All three files are copies of Scanalyzer files; a fix must land in both.
