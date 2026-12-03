# MagicDrawer: project notes for future sessions

Read this first. It records what the project is, how the code is organised, the decisions already taken and the rules for working on it.

- Live site: https://follen99.github.io/MagicDrawer/ (GitHub Pages, branch `main`, root)
- Repository: `follen99/MagicDrawer`
- Current version: **1.1.0** (`APP_VERSION` in `index.html`)

## Rules for working on this repo

- **Talk to the owner in Italian.** The UI is in Italian, while the README and these notes are in English.
- **Authorship:** commits are authored and committed as `Giuliano Ranauro <giulianoranauroiphone1@gmail.com>`. **Never** add Claude as author or co-author, and never add `Co-Authored-By` lines, session links or "generated with" lines, in commits or in files.
- **Releases:** every release bumps the version (semver) in four places:
  1. `APP_VERSION` in `index.html`.
  2. The version line at the top of `README.md`.
  3. A new entry in the README "Changelog".
  4. A git tag `vX.Y.Z`. The tag `v1.1.0` was created locally but is **not on the remote yet**.
- **When features change:** update the README guide and recapture the screenshots in `docs/screenshots/` (see Testing).
- **Pushing:** Claude has **no push access** to this repo (GitHub answers 403). Commit locally, then hand over the commits with `git format-patch --binary --stdout <base>..main > X.patch`. Tell the owner to download the file and run `git am ~/Downloads/X.patch && git push --follow-tags` from the repo folder: `git am` needs the patch's full path. Also offer a zip of the changed files as an alternative.

## What the tool does

It designs cardboard drawer dividers joined by 3D-printed connectors, all in the browser:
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

## Files

- `index.html`: the whole app, unminified, and the **single source of truth**. Edit it directly. It has two `<script>` blocks:
  1. **Classic script:**
     - Geometry: `buildConnector(wasm, type, P)`, `buildTester`, `stlBinary`.
     - Layout model and calculations: `defaultState`, `analyze`, `groupPieces`, `packSheets`.
     - Edit operations: `addLine`, `removeLine`, `moveLine`, `addFullLine`, `addInRegion`, `splitRegion`, `resizeRegion`, `moveSegments`, `moveNodes`, `toggleSeg`, `cleanup`.
     - These are plain functions, testable in Node by extracting the script.
  2. **Module script, the UI:**
     - `slider()` component and the `PARAMS` config table that builds the parameter panel.
     - SVG editor: `renderEditor`, with pointer handlers for selection and drag.
     - `renderInspector` / `inspectorBody`, `renderSummary`, `renderLive` (fast path while dragging) and `renderAll`.
     - Results: `confirmAndGenerate`, `drawMesh` (a small canvas renderer), `sheetSVG`.
     - The geometry engine loads from `./vendor/manifold.js`, falling back to the jsDelivr CDN.
- `vendor/`: manifold-3d 3.5.5 (`manifold.js`, `manifold.wasm`, Apache-2.0 licence).
- `docs/screenshots/`: the README images, numbered 01–08.

## Data model (state `v: 3`, saved in `localStorage` key `divisori-cassetto-v1`)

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
- For logic tests, extract the classic script and `require` it in Node. For geometry tests, use `npm install manifold-3d@3` and the ESM import.

## Known limitations and ideas

- A dragged segment cannot cross a parallel divider: it snaps onto it instead.
- Dragging a joint moves whole dividers, not just the segments around it.
- Handle position labels hide when two dividers are very close.
- Possible next steps:
  - English UI toggle.
  - A 3MF export with quantities.
  - Per-compartment height.
  - Choosing which sheet a piece comes from.
