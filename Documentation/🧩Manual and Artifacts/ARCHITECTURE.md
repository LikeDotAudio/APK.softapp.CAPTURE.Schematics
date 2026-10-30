# Architecture — CAPTURE.Schematics

## Use
There is nothing to build or run here. The functions this repository used to copy run inside the Scanalyzer:

| Was here | Lives at (under `PODS/POD.THIN/Softapps/`) | How it runs |
|---|---|---|
| `cad_plugin.rs` | [`SCANALYZER_SUITE/SCANALYZER.Like.audio/graphics_suite_rs/src/plugins/cad_plugin.rs`](../../../../SCANALYZER_SUITE/SCANALYZER.Like.audio/graphics_suite_rs/src/plugins/cad_plugin.rs) | compiled into `apkaudio_graphics_suite` (`cargo build` / `cargo test` in `graphics_suite_rs`; server default `127.0.0.1:26303`) |
| `dxf_plugin.rs` | [`SCANALYZER_SUITE/SCANALYZER.Like.audio/graphics_suite_rs/src/plugins/dxf_plugin.rs`](../../../../SCANALYZER_SUITE/SCANALYZER.Like.audio/graphics_suite_rs/src/plugins/dxf_plugin.rs) | compiled into `apkaudio_graphics_suite` (`cargo build` / `cargo test` in `graphics_suite_rs`; server default `127.0.0.1:26303`) |
| `schematicsFinder.ts` | [`SCANALYZER_SUITE/SCANALYZER.Like.audio/Web_Front/src/schematicsFinder.ts`](../../../../SCANALYZER_SUITE/SCANALYZER.Like.audio/Web_Front/src/schematicsFinder.ts) | bundled into the Scanalyzer web app (`npm run build` in `Web_Front`) |

## Files
| File | What it is |
|---|---|
| `display.json` | Launch-grid manifest (Scanalyzer `1 · Scan`, stage 10); no `app`. Topic `APK.audio/Gui/Display/SCANALIZER_Extractor_Schematics`, on which nothing publishes. |
| `README.md` | The pointer. |

Also reachable as the symlink `SCANALYZER.Like.audio/01_CAPTURES/CAPTURE.Schematics`.
