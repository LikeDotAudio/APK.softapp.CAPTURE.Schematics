# Character — CAPTURE.Schematics

← [Wiki home](../README.md)

This repository is small. It is a signpost for the Schematics and CAD tool. Its character is mostly the character of the code that it points to.

## It refuses to keep a second copy
The README records the scar: copies kept by a sync script drifted twice (`ocr.ts`, `svgConverter.ts`). The copies were removed, and the tile stayed.

## The voice of the code
These lines are from the files that this repository points to.

> The extension is the claim; the header is the evidence. A file whose header matches none of the formats its extension allows says so — `"Unknown"`, `is_vector_drawing: false`, no format tags — rather than inheriting a format from its name.
> — `lib/plugins/cad_plugin.rs:22-27`

## An odd choice
The CAD check reads 32 bytes only (`lib/plugins/cad_plugin.rs:19`). It uses `take().read_to_end` so that a short file is not read as zeros.

## A scar that is still open
The `display.json` description says: "schematic / CAD / DXF finder that runs in its Libraries modal (Schematics tab)". The current web app does not run that tool from a control. SCANALYZER commit `5532d3c` (2026-11-01) deleted the old web code.
