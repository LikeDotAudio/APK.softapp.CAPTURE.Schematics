# Contracts — CAPTURE.Schematics

← [Wiki home](../README.md)

The only contract file that this repository keeps is `display.json`. It publishes no MQTT topic, opens no port and has no program. The other sections record the code that reads the manifest, and the CAD and DXF code that the tile stands for.

Path bases:

- `lib/` and `Docker/` are relative to `PODS/POD.THIN/Softapps/SCANALYZER_SUITE/SCANALYZER.Like.audio/graphics_suite_rs/`.
- `OS/` and `WEB.OsApi/` are relative to `PODS/POD.THIN/`.

## Launcher manifest (`display.json`)
| Key | Value | Line | Read by |
|---|---|---|---|
| `id` | `SCANALIZER_Extractor_Schematics` (the spelling is in the file) | 2 | Not read by the project-app walker, which makes the id from the folder path (`WEB.OsApi/SRC/osapi/apps.py`, `app_node`) |
| `name` / `icon` | `Schematics & CAD Extractor (opens Scanalyzer)` / `🔍` | 3-4 | `WEB.OsApi/SRC/osapi/apps.py:122-125` |
| `group` | `Ingest & Capture` | 5 | `apps.py:134-135` (selects the default role) |
| `subGroup` | `Scanners & Classifiers` | 6 | `apps.py:128-129` (stage fallback only; a leading number would set the stage) |
| `stage` | `"10"` | 7 | `apps.py:127` |
| `class` | `execution` | 8 | Not read by `place_app` |
| `route` | `#/scanalyzer` | 9 | `apps.py:143-144`, then `OS/Window Manager/launch-app/launch-app.js:16-21` |
| `description` | Launcher text. It names a schematic finder that the web app no longer has. | 10 | `apps.py:122-125` |
| `autostart` | `false` | 11 | Not read by `place_app` |
| Absent on purpose | `topic`, `entry`, `app`, `menu`, `publish` | | `menu: false` hides a folder (`apps.py:298`) |

## Launch behaviour
| Item | Contract | Kept by |
|---|---|---|
| Pointer rule | For a `project` app (or an app with no `app`) whose `route` starts with `#`, the first path segment is looked up and that window opens | `OS/Window Manager/launch-app/launch-app.js:16-21` |
| Slug match | The order is: route slug, then `id` slug, then `name` slug. `scanalyzer` is the `Scanalyzer` display. | `OS/core/route/route.js:123-131` |
| Second tile | The OS also declares a built-in `SchematicsScanner` tile with the same route. It is not read from this repository. | `OS/Launch Pad/app-database/build-app-database.js:200` |

## Command line (`apkaudio_graphics_suite`)
| Command | Arguments that matter here | Kept by |
|---|---|---|
| `serve` | `--static-dir <folder>` (required), `--scan-root <folder>` (required), `--inventory <file>` (optional), `--host` (default `127.0.0.1`), `--port` (default `26303`) | `lib/main.rs:49-63` |
| `index-sort` | `--dir <folder>` (required), `--sort-by <key>` (default `size`). Prints the catalog report as JSON. It runs the CAD and DXF readers. | `lib/main.rs:64-71`, `:139-142` |

The command line has no command that reads one CAD file only.

## HTTP (server default `127.0.0.1:26303`)
| Route | Body or query | Reply | Kept by |
|---|---|---|---|
| `POST /api/dxf-parse` | DXF bytes | `200`, `DxfMetadata` JSON | `lib/server.rs:186-189` |
| `POST /api/dxf-render` | DXF bytes | `200` `{"status":"ok","png_base64":"data:image/png;base64,…"}`; `500` `{"error","detail","needs"}` when no PNG results; `500` `{"error"}` when the temporary file cannot be written | `lib/server.rs:190-258` |
| `GET /api/catalog` | `sort=name`, `date`, `extension`; any other value means `size` | `CatalogSortReport` JSON of `--scan-root`; `500` `{"error"}` on failure | `lib/server.rs:105-122` |
| `OPTIONS` any path | | `200`, empty, with the CORS headers | `lib/server.rs:71-78` |
| Unknown `/api/…` | | `404` `{"error": "Endpoint not found"}` | `lib/server.rs:276` |
| Other paths | | A file from `--static-dir`; `/` is `index.html`; query and fragment are cut; `403` for a path that leaves the folder; `404` when absent | `lib/server.rs:287-334` |

All `/api/` replies are `application/json`. The server sends `Access-Control-Allow-Origin: *` for `GET, POST, OPTIONS` (`lib/server.rs:65-69`) and checks no identity. The other analysis routes of this server are not part of the CAD tool. See the Scanalyzer contracts.

`/api/dxf-render` runs `python3 -c` with `ezdxf` and `matplotlib`, and uses `/tmp/dxf_<nanoseconds>.dxf` and the same name with `.png` (`lib/server.rs:192-227`). The PNG is 10 by 8 inches at 150 dpi on `#020617`.

## Types
| Type | Fields | Kept by |
|---|---|---|
| `DxfMetadata` | `is_dxf`, `acad_version`, `line_count`, `dxf_tags`, `entity_counts`, `layers`, `extracted_text`, `svg_preview` (always `null`) | `lib/plugins/dxf_plugin.rs:5-14` |
| `CadMetadata` | `file_type` (`DWG`, `DXF`, `EPS`, `AI`, `Unknown`), `version_code`, `is_vector_drawing`, `cad_tags` | `lib/plugins/cad_plugin.rs:7-12` |
| `CatalogSortReport` | `total_files_indexed`, `total_bytes_scanned`, `sort_key_used`, `total_stacks_created`, `top_file_stacks` (40 or fewer), `category_chart_distribution`, `sorting_benchmarks`, `sidecar_architecture_summary` | `lib/file_sorter.rs:57-66`, `:136` |
| Plugin fields in a `Sidecar` | DXF: `cad_version`. DWG, AI, EPS: `cad_type`, `version`. | `lib/file_sorter.rs:220-249` |

## Exported functions
| Function | Contract | Kept by |
|---|---|---|
| `DxfPlugin::parse_bytes` / `parse_file` | An unreadable file gives `is_dxf: false` and `Unknown DXF` | `lib/plugins/dxf_plugin.rs:19`, `:96-115` |
| `CadPlugin::identify` / `parse_file` | `parse_file` reads 32 bytes or fewer. The extension selects the test and the header must pass it. | `lib/plugins/cad_plugin.rs:19`, `:28-62` |

## File formats
| Format | Test | Kept by |
|---|---|---|
| DXF, full parse | Text lines in group code and value pairs. `SECTION`, `HEADER` or `$ACADVER` sets `is_dxf`. Code 0 in `ENTITIES` counts entities, code 8 is a layer, codes 1 and 3 are text. | `lib/plugins/dxf_plugin.rs:34-75` |
| DXF release codes | `AC1009`, `AC1012`, `AC1014`, `AC1015`, `AC1018`, `AC1021`, `AC1024`, `AC1027`, `AC1032`; other `AC10` values are shown as they are | `lib/plugins/dxf_plugin.rs:46-59` |
| DWG header | `AC` and four letters, digits or points | `lib/plugins/cad_plugin.rs:66-72` |
| DXF header | `AutoCAD Binary DXF`, or a first line of `0` or `999` | `lib/plugins/cad_plugin.rs:77-87` |
| AI and EPS header | `%!PS`, bytes `C5 D0 D3 C6`, or `%PDF-` | `lib/plugins/cad_plugin.rs:93-108` |
| No match | `file_type` `Unknown`, tag `#cad_unverified` | `lib/plugins/cad_plugin.rs:111-118` |
| Scan sidecars | `*.exif.json`, `*.meta.json`, `*.sidecar.json` are not indexed | `lib/file_sorter.rs:325-328` |

## Bus
There is no bus contract for CAD or DXF. The worker built from `graphics_suite_rs` accepts only the `ocr` and `vectorize` operations (`Docker/docker-compose.yml`, header comment).

## Audit coverage
Audit of 2026-12-24, by reading.

Read in this repository: `display.json`, `README.md`, and these pages under `Documentation/`: this file, `MANUAL.md`, `ARCHITECTURE.md`, `INTERFACES.md`, `SMOKE.md`, `DELIVERY.md`. These are all the first-party files that are not wiki prose. The repository has no source, compose file, Dockerfile or script.

Not read in this repository: the other wiki pages (`README.md`, the six `INDEX.md` files of the lanes, the `INDEX.md` under `📸Shots`, `PRINCIPLES.md`, `CHARACTER.md`, `DEVELOPMENT-IDEAS.md`, `ARCHITECTURE-AUDIT.md`, `IMPROVEMENTS.md`) and the two PNG pictures.

Read outside this repository, to check the lines cited above:

- In full: `lib/server.rs`, `lib/plugins/cad_plugin.rs`, `lib/plugins/dxf_plugin.rs`, `Docker/docker-compose.yml`, `Docker/Dockerfile`.
- In part: `lib/main.rs`, `lib/file_sorter.rs`, `WEB.OsApi/SRC/osapi/apps.py`, `launch-app.js`, `route.js`, `build-app-database.js`, `pipeline.py`.

The rest of Scanalyzer was not audited here. Nothing was built or run.
