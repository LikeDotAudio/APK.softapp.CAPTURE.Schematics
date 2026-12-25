# Contracts — CAPTURE.Schematics

← [Wiki home](../README.md)

The first table is kept by this repository. The other tables are kept by `SCANALYZER_SUITE/SCANALYZER.Like.audio` at the paths given. Paths under `lib/` and `SRC/` are relative to its `graphics_suite_rs/`.

## Launcher manifest
| Key | Value | Kept by |
|---|---|---|
| `id` | `SCANALIZER_Extractor_Schematics` (the spelling is in the file) | `display.json` |
| `group` / `subGroup` / `stage` | `Ingest & Capture` / `Scanners & Classifiers` / `10` | `display.json` |
| `route` | `#/scanalyzer` | `display.json` |
| `class` / `autostart` | `execution` / `false` | `display.json` |
| Absent on purpose | `topic`, `entry`, `app` | `display.json` |

## HTTP (server default `127.0.0.1:26303`, `lib/main.rs:55-61`)
| Route | Body | Reply | Kept by |
|---|---|---|---|
| `POST /api/dxf-parse` | DXF bytes | `DxfMetadata` JSON | `lib/server.rs:186` |
| `POST /api/dxf-render` | DXF bytes | a PNG render; needs Python `ezdxf` and `matplotlib` | `lib/server.rs:190` |

The server sends `Access-Control-Allow-Origin: *` (`lib/server.rs:65-69`) and checks no identity.

## Types and settings
| Item | Fields or value | Kept by |
|---|---|---|
| `DxfMetadata` | `is_dxf`, `acad_version`, `line_count`, `dxf_tags`, `entity_counts`, `layers`, `extracted_text`, `svg_preview` (always `null` from the parser) | `lib/plugins/dxf_plugin.rs:5` |
| `CadMetadata` | `file_type`, `version_code`, `is_vector_drawing`, `cad_tags` | `lib/plugins/cad_plugin.rs:7` |
| Formats by header | DWG, DXF (ASCII and binary), and the PostScript family for `ai` and `eps` | `lib/plugins/cad_plugin.rs:45-55` |
