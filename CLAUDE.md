# MagicDrawer: project notes for future sessions

Read this first. It records what the project is, how the code is organised, the decisions already taken and the rules for working on it.

- Live site: https://follen99.github.io/MagicDrawer/ (GitHub Pages, branch `main`, root)
- Repository: `follen99/MagicDrawer`
- Current version: **1.3.0** (`APP_VERSION` in `index.html`)

## Rules for working on this repo

- **Talk to the owner in Italian.** The UI is in Italian, while the README and these notes are in English.
- **Authorship:** commits are authored and committed as `Giuliano Ranauro <giulianoranauroiphone1@gmail.com>`. **Never** add Claude as author or co-author, and never add `Co-Authored-By` lines, session links or "generated with" lines, in commits or in files.
- **Releases:** every release bumps the version (semver) in four places:
  1. `APP_VERSION` in `index.html`.
  2. The version line at the top of `README.md`.
  3. A new entry in the README "Changelog".
  4. A git tag `vX.Y.Z`, created and pushed when the owner asks to commit. `v1.1.0` and `v1.2.0` are on the remote; `v1.3.0` is not created yet.
- **When features change:** update the README guide and recapture the screenshots in `docs/screenshots/` (see Testing).
- **Committing and pushing:** only when the owner asks. On the owner's Windows PC `git push origin main <tag>` works directly. Lightweight tags are not pushed by `--follow-tags`, so name them. In the cloud workspace GitHub answered 403: there, hand over `git format-patch --binary --stdout <base>..main > X.patch` for `git am`.

## What the tool does

It designs cardboard drawer dividers joined by 3D-printed connectors, all in the browser. Two tabs under the header switch mode: **Progetta il cassetto** (everything below) and **Solo connettori**.
- **Editor:** a top view of the drawer.
  - Dividers are made of segments. Click a segment to select it (Ctrl/⌘ for multi-select) and drag to move it. "Togli" or Delete removes segments.
  - Click a compartment to select it. "+ Divisore" then adds a divider inside it only; click outside the drawer to add wall-to-wall dividers.
  - Joints can be selected and dragged, which moves the dividers through them.
  - All numeric parameters are sliders, and clicking the value lets you type an exact number.
- **Automatic connectors:** **L**, **T**, **X**, plus **I** straight splices when a strip is split on a straight run. Each node can be overridden: no connector, split here, which strip passes through, gap from the drawer wall.
- **"Conferma progetto e genera STL":**
  - One STL per connector type, plus a slot tester (channels at slot −0.5 / slot / slot +0.5 mm).
  - The cut list grouped by size ("× n"), also as CSV.
  - A cutting plan on the cardboard sheets, following the flute direction.
- **Solo connettori** tab (since 1.2.0, also opened by the URL hash `#connettori`): for users who cut the cardboard their own way and only want the printed parts.
  - Left: the connector parameters only (the `conn.*` groups of `PARAMS`, without "Pezzi per giunto"). They are the same `st.conn` values as in the project.
  - Right: X, T, L cards with a live 3D preview, size and weight, "Scarica STL" each, and a "nel file unico" quantity counter.
  - "↺ Valori standard" resets `st.conn` to `defaultState().conn`, with undo. "⟲ Ripristina le viste" and each card's "⟲ Vista" reset only the camera.
  - Every connector parameter has an "i" (`info` in `PARAMS`) with a short description. While it is open, or while the value is being edited, the measure is drawn in orange on the previews (`dimAnnot`). A parameter that doesn't apply to a type (the L corner radius on X and T) shows a note instead.
  - Owner's naming: `rBetween` = "Corner radius esterno", `rCross` = "Corner radius interno", `rChan` = "Corner radius angolo L", `flare`/`flareH` = "Imbocco svasato" (the old word "invito" was unclear).
  - Buttons: one STL with all of them laid out for the bed (`plateMesh`, rows up to 230 mm, warns above 250 mm), the three separate files, and the slot tester.
  - I splices are not offered there: the owner asked for X, T and L.

## Files

- `index.html`: the whole app, unminified, and the **single source of truth**. Edit it directly. It has two `<script>` blocks:
  1. **Classic script:**
     - Geometry: `buildConnector(wasm, type, P)`, `buildTester`, `stlBinary`, `plateMesh` (merges several pieces into one mesh, side by side).
     - Layout model and calculations: `defaultState`, `analyze`, `groupPieces`, `packSheets`.
     - Edit operations: `addLine`, `removeLine`, `moveLine`, `addFullLine`, `addInRegion`, `splitRegion`, `resizeRegion`, `moveSegments`, `moveNodes`, `toggleSeg`, `cleanup`.
     - These are plain functions, testable in Node by extracting the script: a single `module.exports` at the end of the script exports them all.
  2. **Module script, the UI:**
     - `slider()` component and the `PARAMS` config table that builds the parameter panel.
     - SVG editor: `renderEditor`, with pointer handlers for selection and drag.
     - `renderInspector` / `inspectorBody`, `renderSummary`, `renderLive` (fast path while dragging) and `renderAll`.
     - 3D previews: `createViewer(box)`, a small WebGL viewer.
       - White model with feature edges (`prepMesh`, >25° dihedral) and an orthographic camera.
       - Drag rotates, right-drag or Shift pans, the wheel zooms, and a double click resets.
       - `setMesh` keeps the current view; only the first mesh or `reset()` fits it.
       - A 2D canvas on top draws the highlighted measures from `setAnn`.
       - `drawMesh` (the old painter's-algorithm canvas renderer) is only the fallback without WebGL.
     - Results: `confirmAndGenerate` (its viewers are disposed on every regeneration, to free WebGL contexts) and `sheetSVG`.
     - Solo connettori: `setMode`, `buildConnCards`, `scheduleConn` / `rebuildConn` (debounced rebuild, skipped when `connParams` did not change), `updateAnn`, `renderPlateInfo`. `CM_PARAMS` builds its panel through the shared `buildParamPanel`; `renderParams` updates both panels. `attachInfo` adds the "i" and emits bubbling `paramhl` events (`src` info/edit), which `#cm-params` listens to.
     - The geometry engine loads from `./vendor/manifold.js`, falling back to the jsDelivr CDN.
- `vendor/`: manifold-3d 3.5.5 (`manifold.js`, `manifold.wasm`, Apache-2.0 licence).
- `docs/screenshots/`: the README images, numbered 01–09 (09 = Solo connettori).

## Data model (state `v: 3`, saved in `localStorage` key `divisori-cassetto-v1`)

UI-only state (current tab and the "nel file unico" quantities) lives apart, in `localStorage` key `magicdrawer-ui` as `{mode, qty:{X,T,L}}`, so it is not part of saved projects or undo.


- **Lines:** `lines.v` / `lines.h` are `[{id, pos}]`. `pos` is the cardboard centreline in mm from the left or back drawer wall. The boundary lines have ids `L R T B`: they sit at the drawer walls, or inset when `frame` is true.
- **Segments:** a segment is the part of a line between two adjacent perpendicular lines. Its key is `v:<lineId>:<perpA>:<perpB>` or `h:<lineId>:<perpA>:<perpB>`. Every segment is ON unless `off[key]` is set. Lines with no ON segment are removed by `cleanup`.
- **Nodes:** keyed `n:<vId>:<hId>`, with optional overrides in `nodes[key]`: `mode` (`auto|none|split`), `through` (`v|h`) and `gap` (mm from the drawer wall).
- **Compartment labels:** `labels["<vId>|<hId>"]`, keyed by the region's top-left cell.
- **Other sections:** `drawer {W,D,H}`, `board {t,h,tol,clear}`, `conn {...}`, `sheets [{name, along, across, qty}]` (`along` = the side parallel to the flutes) and `cut {kerf, trim, allowCross}`.

### Piece-length rules (in `analyze`)

- **X:** the "through" strip passes and the other butts against its faces (centre ± t/2). With `split`, the through strip is cut at the centre.
- **T:** the bar passes and the stem butts.
- **L:** the through strip runs into the corner (centre + t/2), and the other butts.
- **Wall end** (no frame): the piece stops at `wall ± gap`.
- **Free end:** the piece stops at the node.
- **Straight node with `split`:** cut at the centre, with an I connector.
- Every piece is then shortened by `board.tol`. Butt faces use the uncompressed cardboard thickness `board.t`.

## Connector geometry (v3, the same in Python history and JS)

- **Footprint:** one outline extruded for the full height: base `B` = 1.2 mm, height `B + depth` (10 mm). The open channels (`slot`) are subtracted above the base. There is no centre block, so channels cross freely.
- **Walls:** straight arm walls are `wall` thick. From slicer settings, `T = 2·(wo/2 + (sp_o+sp_i)/2 + (n−2)·sp_i) + sp_i`, where `sp = w − h(1−π/4)`. With P1S defaults (0.42 / 0.45 / 0.2 mm, 2 loops) that gives **1.611 mm**, i.e. 4 lines, 0% infill, "classic" wall generator.
- **Radii:**
  - `rBetween` 6 mm: concave fillet between arms. It leaves a hollow there, which the owner accepted.
  - `rCross` 3 mm: wall corners facing the crossing.
  - `rTip` = wall thickness, on the arm tips.
  - L corner: inner channel `rChan` 2 mm and outer `rChan + wall`. A larger outer radius thins the wall to almost nothing at the diagonal.
  - `rChan` is clamped to `0.95 · slot/2` in `buildConnector`. The channel is rounded with a morphological opening, which erased the whole channel when `slot ≤ 2·rChan`. This was a bug up to 1.2.0.
- **Lead-in:** over the top 1.6 mm the whole part grows 0.5 mm per side, so the wall thickness stays constant.

## The owner's real setup (for context)

- **Drawer:** 720 × 430 × 150 mm (inner).
- **Cardboard:** double-wall, about 8 mm uncompressed, from a 62 × 42 × 12 cm box. It has two large 62 × 42 panels with the flutes parallel to the 42 cm side; strips are cut along the flutes.
- **Chosen layout:** no frame, 2 X joints, so 4 X connectors to print. Pieces at 95 mm height: 2 × 410 (verticals, the full panel length, 19 mm gap at the front) and 200 + 251 + 251 (horizontal). This is the "Esempio" preset.
- **Printer:** Bambu Lab P1S, 0.4 mm nozzle. Slot width 7 mm by default; the owner had not yet reported the tester result.

## Testing (in the cloud workspace)

- Serve the repo with `python3 -m http.server` and drive it with Playwright (Python) using `/usr/bin/google-chrome --no-sandbox`. The page must reach "Motore 3D pronto."
- On segment `<line>` hit areas `locator.click` fails (zero-size bounding box). Click at coordinates converted from mm with `svg.getScreenCTM()`.
- Check that downloaded STLs are watertight with `trimesh`.
- For logic tests, extract the classic script and `require` it in Node. For geometry tests, use `npm install manifold-3d@3` and the ESM import, or import `vendor/manifold.js` directly with `pathToFileURL`.
- On the owner's Windows PC there is no Playwright: use the app's built-in browser against `python -m http.server`, and capture README screenshots with headless Chrome. For a plain page: `chrome --headless=new --window-size=1440,900 --virtual-time-budget=15000 --blink-settings=preferredColorScheme=1 --screenshot=...`. When clicks are needed (05, or 09 with an "i" open), drive it through the DevTools protocol with a small Node script: `--remote-debugging-port`, Node's built-in `WebSocket`, `Runtime.evaluate` and `Page.captureScreenshot`. Use a fresh `--user-data-dir`, so the page starts from the "Esempio" state, and add a `?nocache=N` query in the built-in browser, which caches `index.html`.

## Known limitations and ideas

- A dragged segment cannot cross a parallel divider: it snaps onto it instead.
- Dragging a joint moves whole dividers, not just the segments around it.
- Handle position labels hide when two dividers are very close.
- Possible next steps:
  - English UI toggle.
  - A 3MF export with quantities.
  - Per-compartment height.
  - Choosing which sheet a piece comes from.
