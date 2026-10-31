# 🔍 Architecture audit — CAPTURE.Schematics (2026-10-30)

Audited against the APK.audio multi-repo architecture standard: coupling, boundaries, duplication, contracts.
← [Audits](INDEX.md) · Improvements: [🛣Roadmap/IMPROVEMENTS.md](../%F0%9F%9B%A3Roadmap/IMPROVEMENTS.md)

## Bounded context
Retired to a pointer: the schematic finder / CAD and DXF extractor now live only in SCANALYZER.Like.audio (`graphics_suite_rs/src/plugins/{cad,dxf}_plugin.rs`, `Web_Front/src/schematicsFinder.ts`). What remains is `display.json` (launcher tile, Scanalyzer `1 · Scan`, stage 10, no `app`) plus README and wiki. Sampled: every tracked file.

## Context map
| Talks to | How (topic / endpoint / file / import) | Relationship |
|---|---|---|
| OS launch grid (WEB.OsApi walker) | `display.json` with `"route": "#/scanalyzer"` — a launcher pointer that opens the OS Scanalyzer window | Conformist |
| SCANALYZER.Like.audio | README links to the originals | Pointer to the real owner |

## Scorecard
| Category | Score (0–3) | Finding |
|---|---|---|
| Coupling & Cohesion | 3 | No code, no references other than documentation links. |
| Boundary Integrity | 3 | Nothing to leak. |
| Duplication Control | 3 | The byte-identical copies were removed. |
| Testing & Contracts | 3 | The tile is a `route` into the OS Scanalyzer window; no dead topic. |
| Change management | 3 | Tile marked "(opens Scanalyzer)"; retirement documented. |
Score key: 3 meets the standard · 2 minor gaps · 1 significant gaps · 0 absent / violated.

## Findings
1. **Good — duplication removed, not synced.** [README.md](../../README.md) records that the copies drifted (`ocr.ts`, `svgConverter.ts`) and were deleted in favour of the originals in SCANALYZER.Like.audio.
2. **Smoke page present** — [SMOKE.md](../%F0%9F%A7%A9Manual%20and%20Artifacts/SMOKE.md).

This repo meets the standard.
