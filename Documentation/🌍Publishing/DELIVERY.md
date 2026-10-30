# Delivery — CAPTURE.Schematics

How it is built, tested and shipped, and where it lands.

← [Wiki home](../README.md)

| Step | What happens | Automated? |
|---|---|---|
| Source of truth | The running copies live in SCANALYZER.Like.audio (`Web_Front/src/schematicsFinder.ts`, `graphics_suite_rs/src/plugins/{cad,dxf}_plugin.rs`). | Mirroring is by hand. |
| Build | None here. The `.ts` builds with Scanalyzer's Vite front end; the `.rs` files compile into `apkaudio_graphics_suite`. | Only where Scanalyzer builds them. |
| Check | `cd graphics_suite_rs && cargo check`; `cd Web_Front && npx tsc --noEmit -p tsconfig.app.json` (pre-existing import errors aside, nothing new from this file). | No CI in this repo (no `.github/`), no tests. |
| Image | The Softapps tree is copied as source into **WEB.Frontend-Assets** (`Portal-WebStatic`, nginx), served at `/APK:Softapps/CAPTURE/CAPTURE.Schematics/` behind the gateway. `.rs` files answer 404 there (nginx source-type rule); `schematicsFinder.ts`, `display.json` and the docs are static files. Nothing here executes in that image. Rebuild: `PODS/POD.manager/MANAGER.Docktor/K8/up-stack.sh WEB.Frontend-Assets`. | Copy automatic on rebuild; rebuild by hand. |
| Publish | `git push` to <https://github.com/LikeDotAudio/APK.softapp.CAPTURE.Schematics>; `.apk.scripts/deploy_all.py` pushes every submodule. No public URL of its own. | Run by hand. |
| Smoke | `.apk.scripts/smoke.py` checks HEAD is on origin ([SMOKE](../%F0%9F%A7%A9Manual%20and%20Artifacts/SMOKE.md)). | Run by hand. |

Not automated: keeping this copy and Scanalyzer's in step, and any test of the classifier or the CAD readers.
