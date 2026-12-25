# Development ideas — CAPTURE.Schematics

← [Wiki home](../README.md)

These are directions that the code and history show, with their reasons. Roadmap items live only in the APK.audio root `roadmap.htm`.

## One home for code
The tool code lives beside its build and tests. A pointer repository keeps the name and the tile, so the capture family stays complete without a copy.

## In the tool
- The extension selects which formats to try, and the bytes decide. A new format needs one header function.
- The parser returns an `svg_preview` field with no value. The render route gives the picture today.

## One engine
The web version of this tool was deleted in SCANALYZER commit `5532d3c`. The Rust code in `graphics_suite_rs` stays. The command line and the local server reach it.
