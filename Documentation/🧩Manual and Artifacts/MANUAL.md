# Manual — CAPTURE.Schematics

← [Wiki home](../README.md)

## Purpose
This repository is a launcher for the Schematics and CAD tool. The tool code is in SCANALYZER.Like.audio. The tool can identify CAD and vector files from their first bytes, and read the layers, entities and text of a DXF file.

## Before you start
1. Get the APK.audio monorepo with its submodules.
2. To use the command line or the server, build `graphics_suite_rs` with `cargo build`.

## What the launcher tile does
1. Open the Launch Pad.
2. Select **Schematics & CAD Extractor (opens Scanalyzer)**.
3. The OS opens the Scanalyzer window.

CAUTION: The Scanalyzer web app has no control that runs this tool. Use one of the methods below.

![Scanalyzer window that the tile opens](../%F0%9F%93%B8Shots/scanalyzer.png)

*The Scanalyzer start page, from the built web app.*

## Use the local server
1. Start the server with `serve`, a built web folder and a folder to scan.

```bash
apkaudio_graphics_suite serve --static-dir <web folder> --scan-root <folder>
```

2. The server listens on `127.0.0.1:26303`.
3. Send the request from the table in Contracts.

WARNING: The server has no password and allows requests from any web origin. Keep the default host `127.0.0.1`.

## The result
NOTE: There is no command for the CAD header check. The folder sorter calls it (`lib/file_sorter.rs:221` and `:243`).

| Field | Meaning |
|---|---|
| `entity_counts` | The number of each entity type in the ENTITIES section. |
| `layers` | The layer names, sorted. |
| `version_code` | The CAD version that the header states. `Unknown` when the header does not match. |

![Lines that expose the CAD and DXF code](../%F0%9F%93%B8Shots/Schematics.png)

*Output of a `grep` for the CAD and DXF entry points.*

## Troubleshooting
| Problem | Cause | Action |
|---|---|---|
| `is_dxf` is `false` | The file has no `SECTION`, `HEADER` or `$ACADVER` line. Binary DXF also gives this. | Export the drawing as ASCII DXF. |
| A DWG file shows `Unknown` | The first six bytes are not an AutoCAD version string. | Check that the file is a real DWG. |

## Limits
- The DXF parser reads group codes as text lines. It does not build geometry.
- There is no schematic finder in the current Scanalyzer web app. The `display.json` description still names one.
- This repository has no program of its own.
