# CAPTURE.Schematics

> 📷 **Schematics & CAD Extractor** — the schematic and CAD-file extractor of the Scanalyzer, filed as its own repository in the APK.audio Softapps tree.

📚 **Wiki:** [Documentation/README.md](Documentation/README.md) — [principles](Documentation/%F0%9F%8F%9BPhilosophy/PRINCIPLES.md), [architecture](Documentation/%F0%9F%A7%A9Manual%20and%20Artifacts/ARCHITECTURE.md), [delivery](Documentation/%F0%9F%8C%8DPublishing/DELIVERY.md).

---

## 🧩 Architectural Role
* **Family**: Softapps · `CAPTURE` (data capture, ingestion and scrapers)
* **Category**: `Scanalyzer` group, sub-group `1 · Scan` (`display.json`)
* **Pipeline Stage**: `10` — Device Under Test (`display.json` `"stage": "10"`)

---

## ⚙️ Repository Overview
This repository holds **three source files copied from the Scanalyzer**, plus a manifest. All three are byte-identical; `SCANALYZER.Like.audio/01_CAPTURES/sync_copies.py --check` (run by the root `scanalyzer.yml`) fails on any drift from the Scanalyzer originals; `--write` copies them over. It has no build of its own: no `Cargo.toml`, no `package.json`, and the TypeScript file imports siblings (`./types`, `./imageClassifier`, `./tree`, `./ocr`, `./svgConverter`) that are not here. The code runs only where the originals are compiled:

| File here | Original (checked with `diff`, 2026-10-30) | What it does |
|---|---|---|
| `schematicsFinder.ts` | `SCANALYZER_SUITE/SCANALYZER.Like.audio/Web_Front/src/schematicsFinder.ts` | Browser tab `renderSchematicsTab()`: classifies every loaded image and keeps the ones that read as a schematic (classifier verdict `SCHEMATIC_DIAGRAM`, a `📐` badge, or a filename keyword such as `schematic`, `circuit`, `dwg`, `blueprint`). Shows a list (file names, paths and traits escaped with `escapeHTML`), the classifier's traits and metrics, and two buttons — OCR (`runOCR`) and vectorize (`convertImageToSVG`, see `CAPTURE.Vectorizer`). |
| `cad_plugin.rs` | `SCANALYZER_SUITE/SCANALYZER.Like.audio/graphics_suite_rs/src/plugins/cad_plugin.rs` | `CadPlugin::parse_file(path, ext)`: reads up to 32 header bytes and names `.dwg` / `.dxf` / `.ai` / `.eps` files by them: the `AC10xx` DWG version string, ASCII or binary DXF, `%!PS` / DOS-binary EPS, and `%PDF` (PDF-based Illustrator). The extension only chooses which formats to try; a header that matches none is `"Unknown"`, not a drawing, tagged `#cad_unverified`. Tests: `cargo test cad_plugin` in `graphics_suite_rs`. Used by `graphics_suite_rs/src/file_sorter.rs`. |
| `dxf_plugin.rs` | `SCANALYZER_SUITE/SCANALYZER.Like.audio/graphics_suite_rs/src/plugins/dxf_plugin.rs` | `DxfPlugin::parse_bytes()` / `parse_file()`: a line-pair DXF group-code reader — AutoCAD version from `$ACADVER` (`AC1009`…`AC1032`), entity counts inside `ENTITIES`, layer names (code 8), and text strings (codes 1 and 3). `svg_preview` is always `None`. Used by `file_sorter.rs` and by the `POST /api/dxf-parse` route of `graphics_suite_rs/src/server.rs`. |

Paths above are relative to `PODS/POD.THIN/Softapps/`.

---

## 🚀 Usage & Integration
* **Web Portal Entry**: none of its own. `display.json` has no `entry`/`tech` and the folder has no page, so the OS application walker (`PODS/POD.THIN/WEB.OsApi/SRC/server.py`, `walk_project()`) lists it as a **folder** app at stage 10. The working screen is the Scanalyzer's Schematics tab.
* **Run it**: build and run the Scanalyzer — `graphics_suite_rs` (`cargo run -- serve`, default `127.0.0.1:26303`) for the Rust side, `Web_Front` for the tab. Nothing in this repository runs on its own.
* **Tests**: none here.
* **Remote Repository**: `https://github.com/LikeDotAudio/APK.softapp.CAPTURE.Schematics.git`
* **MQTT**: the manifest names `APK.audio/Gui/Display/SCANALIZER_Extractor_Schematics` as its display topic; no code in this repository publishes or subscribes.

---

## 🏛 Philosophy
What the code actually does, in the ecosystem's vocabulary (`Documentation/🏛Philosophy`):

* **Unknown says unknown.** When a file cannot be opened, `CadPlugin::empty()` and `DxfPlugin::empty()` return `"Unknown"` / `"Unknown DXF"` and `is_vector_drawing: false` rather than a guessed type (`cad_plugin.rs`, `dxf_plugin.rs`) — refusal over fabrication, at the scale of one file.
* **Read the bytes, not the name — mostly.** The CAD plugin names a format only when the header carries its magic; the extension is the claim, not the evidence (`cad_plugin.rs`). The schematic *finder*, by contrast, also trusts filenames: `isSchematicFilename()` keys on words including part numbers like `t1202a` and `m480c` from one specific corpus (`schematicsFinder.ts`).
* **Thick core, soft front.** Parsing lives in Rust (`*.rs`), the inspector in the browser (`schematicsFinder.ts`); they meet over HTTP (`/api/dxf-parse`) rather than by linking.
* **Lossy on purpose.** The DXF reader counts and lists; it does not render (`svg_preview: None`) and does not claim to.

---

## ⚠️ Known gaps
* The three files are copies; a fix made in the Scanalyzer does not reach them, and a fix made here does not reach the Scanalyzer.
* Classifier confidences render through `formatConfidence()`: an image the classifier could not read shows "not measured", and its metrics show `—`.

## 🛣 Plans
Plans live only in `Documentation/🛣Roadmap/roadmap.htm` at the APK.audio root.

<!-- wiki:smoke -->
**Smoke test** — ✅ PASS 1/1 since 2026-10-30 12:51 EDT — [results](Documentation/%F0%9F%A7%A9Manual%20and%20Artifacts/SMOKE.md)
<!-- /wiki:smoke -->
