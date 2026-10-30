# Architecture — CAPTURE.Schematics

How to use it and how it works inside. Three source files and a manifest, no build of their own: each is a copy of a file that runs inside **SCANALYZER.Like.audio** (`PODS/POD.THIN/Softapps/SCANALYZER_SUITE/SCANALYZER.Like.audio/`).

← [Wiki home](../README.md)

## Files and where they really run

| File here | Runs as | Entry point |
|---|---|---|
| `schematicsFinder.ts` | `Web_Front/src/schematicsFinder.ts` (that copy imports `escapeHTML` from `./lib/html`; this one defines it inline) | `renderSchematicsTab(list, output, files)` |
| `cad_plugin.rs` | `graphics_suite_rs/src/plugins/cad_plugin.rs` (identical) | `CadPlugin::parse_file(path, ext)` |
| `dxf_plugin.rs` | `graphics_suite_rs/src/plugins/dxf_plugin.rs` (identical) | `DxfPlugin::parse_bytes` / `parse_file` |
| `display.json` | the OS app walker | topic `APK.audio/Gui/Display/SCANALIZER_Extractor_Schematics`, no `app` key |

## The Schematics tab (`schematicsFinder.ts`)

1. For every loaded image, `classifyImage` (from `CAPTURE.Image`) runs; the image is kept when the verdict is `SCHEMATIC_DIAGRAM`, the file already carries a `📐` badge, or `isSchematicFilename()` matches a keyword (`dwg`, `schematic`, `circuit`, `blueprint`, …).
2. The list shows each kept file with its confidence (`formatConfidence`: a percentage, or "not measured").
3. Selecting one shows the preview, the classifier's verdict, traits and metrics, and two actions: **Scan Schematic Text** → `runOCR` (`CAPTURE.OCR`), **Vectorize** → `convertImageToSVG` (`CAPTURE.Vectorizer`).

## The Rust readers

- `CadPlugin::parse_file` reads up to 32 header bytes; the extension picks which formats to try and the bytes decide: `AC10…` names a DWG version, group code 0 or the binary sentinel a DXF, `%!PS`/`C5 D0 D3 C6` an EPS, `%PDF` a PDF-based AI. No match is `"Unknown"` and not a drawing. Called by `graphics_suite_rs/src/file_sorter.rs`.
- `DxfPlugin` walks DXF group-code line pairs: `$ACADVER` → AutoCAD release (`AC1009`…`AC1032`), entity counts inside `ENTITIES`, layer names (code 8), text (codes 1 and 3). Called by `file_sorter.rs` and `POST /api/dxf-parse` in `graphics_suite_rs/src/server.rs` (default `127.0.0.1:26303`).

Run: build Scanalyzer — `cargo run -- serve` in `graphics_suite_rs`, and `Web_Front` for the tab. Nothing here runs on its own; nothing publishes on the bus.
