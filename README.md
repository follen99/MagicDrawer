# MagicDrawer

**▶ Try it: [follen99.github.io/MagicDrawer](https://follen99.github.io/MagicDrawer/)** · version 1.3.0

Design cardboard drawer dividers held together by 3D-printed connectors. MagicDrawer works out which connectors you need, generates their STL files and tells you exactly which cardboard strips to cut, and from which sheet.

Everything runs in your browser: no server, no account, no data sent anywhere. The interface is in Italian.

![Overview of the editor](docs/screenshots/01-overview.png)

Two tabs at the top choose what you want to do:
- **Progetta il cassetto:** design the whole drawer layout (the guide below).
- **Solo connettori:** just download the connectors, without entering any drawer measurements.

## Just the connectors (Solo connettori)

Use this tab when you already know how you'll cut the cardboard and only need the printed parts. You can also open it directly at [follen99.github.io/MagicDrawer/#connettori](https://follen99.github.io/MagicDrawer/#connettori).

1. Set the **slot width** to your cardboard: a bit less than its thickness, so it press-fits. Not sure? Download the slot **tester** first. The other connector parameters (depth, base, arm length, walls from your slicer settings, fillets) are the same as in the project, and changing them in one tab changes them in the other.
2. Download what you need:
   - **Scarica STL** under the **X**, **T** or **L** preview: one connector.
   - **Scarica i file separati:** the three connectors, one file each.
   - **Scarica tutti insieme (un unico STL):** a single file with the connectors side by side, ready for the print bed. Choose how many of each with the **nel file unico** counters (0 leaves a type out). The app tells you the plate size and warns you if it doesn't fit on a 256 mm bed.

**Parameters**
- Click the **i** next to a parameter for a one-line explanation. While its explanation is open, or while you move its slider, the measure is highlighted in orange on all three 3D previews, with its value.
- **↺ Valori standard** puts every connector parameter back to the default values.

**3D previews**
- Drag to rotate, use the mouse wheel to zoom, and right-drag or Shift + drag to pan.
- Changing a parameter rebuilds the model but keeps your view, so you can compare.
- **⟲ Vista** (or a double click) resets one preview, and **⟲ Ripristina le viste** resets all three. Neither touches the parameters.

![Just the connectors](docs/screenshots/09-connectors-only.png)

## Quick guide (Progetta il cassetto)

### 1. Set the parameters (left panel)

Every value is a slider. Drag it to see the change live in the layout, or click the number to type an exact value.

- **Cassetto:** the drawer's inner width, depth and height in mm.
- **Cartone e divisori:**
  - Cardboard thickness (uncompressed) and divider height.
  - Clearance from the drawer walls, and an optional safety margin cut off every piece.
  - Whether you want a cardboard frame around the perimeter.
- **Connettori da stampare:**
  - Slot width (a bit less than the cardboard, so it press-fits), slot depth, base thickness, arm length.
  - Wall thickness, computed from your slicer settings (wall loops, line widths, layer height) so the walls print as clean perimeters with 0% infill.
- **Raccordi e imbocco:**
  - Fillet radii: **Corner radius esterno** (outside corner between two arms) and **Corner radius interno** (inside the slots, where they cross), plus the slot corner of the L.
  - **Imbocco svasato:** the funnel-shaped widening at the top of the slots, which makes the cardboard easier to push in.
- Click the **i** next to any connector parameter for a short explanation.
- **Fogli di cartone:** the cardboard sheets you have. For each one, enter the side parallel to the internal flutes (*∥ canali*): strips are cut along it, which is the stiffest direction.

### 2. Draw the layout (center)

**Adding dividers**
- **Click a compartment** to select it. **+ Divisore verticale / orizzontale** then adds a divider **only inside that compartment**.
- **Click outside the drawer** to select everything. The same buttons then add a divider from wall to wall.
- The compartment panel shows its net size, which you can change with sliders, and lets you name it or split it into 2–6 equal parts.

![Editing a compartment](docs/screenshots/02-compartment.png)

**Moving cardboard segments**
- **Click a cardboard segment** to select it. Use **Ctrl/⌘ + click** to select more than one.
- **Drag the selected segments** to move them. A moved segment becomes a divider of its own, or snaps onto a nearby divider, and the cardboard pieces are recomputed.
- **Togli** (or the Delete key) removes the selected segments, merging the compartments on either side. **Rimetti** puts removed ones back.
- The handles on the drawer edge move a whole divider.

![Moving a segment](docs/screenshots/03-segments.png)

**Editing joints**
- **Click a joint** to choose its connector or remove it, pick which strip runs through uninterrupted at an X or L joint, or split a strip that is too long for your sheets (on a straight run this adds an **I** splice connector). On a joint against the drawer wall you can set a custom gap, for example to shorten a strip to fit your sheet.
- **Drag a joint** (Ctrl/⌘ + click to select several) to move it. The dividers passing through it move too, and every other joint on those dividers follows. For example, the two X joints on the same horizontal divider move together.

![Editing a joint](docs/screenshots/04-joint.png)

Connectors are added automatically and drawn to scale: **L** corners, **T** joints, **X** crossings and **I** splices. The summary on the right updates live and warns you when two connectors overlap, an arm hits the drawer wall, the dividers are too tall, or a strip doesn't fit on any sheet.

![Layout with a perimeter frame](docs/screenshots/08-frame.png)

### 3. Generate (Conferma progetto e genera STL)

- **Connectors:** one STL per connector type, with a 3D preview, the number to print (2 per joint: one below, one on top) and the estimated weight. There is also a slot **tester**: three channels at slot −0.5 / slot / slot +0.5 mm, so you can check how your cardboard fits before printing everything.

![Connectors to print](docs/screenshots/05-connectors.png)

- **Cardboard pieces:** grouped by size. Two strips of the same size show up as one row with "× 2", together with where each one goes. You can also download the list as CSV.

![Cardboard cut list](docs/screenshots/06-cut-list.png)

- **Cutting plan:** a drawing of how the strips fit on your sheets, following the flute direction. You can print it or save it as PDF.

![Cutting plan](docs/screenshots/07-cutting-plan.png)

### Printing tips

- Print with the slots facing up and no supports.
- Use the wall loops and line widths you entered, 0% infill and the "classic" wall generator.
- Use enough bottom/top shell layers to make the base solid.

## Saving your work

The project is saved automatically in your browser. Use **Salva progetto / Apri progetto** to export or import it as JSON. **Esempio** loads a sample 720 × 430 mm drawer. **Annulla / Ripeti** (Ctrl+Z / Ctrl+Y) undo and redo every change.

## Hosting

It's a static site: `index.html` plus the `vendor/` folder, which contains the [manifold-3d](https://github.com/elalish/manifold) geometry engine (Apache-2.0). If `vendor/` is missing, the engine is loaded from jsDelivr. To run it locally, serve the folder with any static server, for example `python3 -m http.server`. Opening the file directly doesn't work, because the browser won't load ES modules and WASM from `file://`.

## Changelog

### 1.3.0
- 3D previews are white, with the edges drawn. You can rotate, zoom and pan them, and they keep your view when a parameter changes. **⟲ Vista** resets the view only.
- An **i** next to each connector parameter gives a short explanation. While it is open, or while you edit the value, the measure is highlighted on the previews.
- **↺ Valori standard** in the Solo connettori tab restores the default connector parameters.
- Renamed: «Corner radius esterno», «Corner radius interno», «Corner radius angolo L», and «Imbocco svasato» instead of «invito».
- Fix: the L connector lost its slot, or disappeared, when the slot width was 4 mm or less. Its corner radius is now kept below half the slot width.

### 1.2.0
- New **Solo connettori** tab: download the X, T and L connectors one by one, as separate files, or all in a single STL laid out for the print bed, with a quantity for each. No drawer measurements needed, and the 3D previews update live. It opens directly at `#connettori`.
- The connector parameters are shared between the two tabs.

### 1.1.0
- The **+ Divisore** buttons work on the selection: inside the selected compartment only, or wall to wall when you click outside the drawer.
- Cardboard segments are selected with a click (Ctrl/⌘ + click for more) and dragged to move them. Clicking a segment no longer removes it: use **Togli** or Delete.
- Joints can be selected and dragged. The dividers through them, and the joints linked to them, follow.
- All numeric fields are now sliders with a live preview. Click a value to type an exact number.
- Version shown in the header.

### 1.0.0
- First release: layout editor, automatic L/T/X/I connectors, STL generation in the browser, cut list and cutting plan.
