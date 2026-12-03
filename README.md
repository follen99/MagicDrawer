# MagicDrawer

**▶ Try it: [follen99.github.io/MagicDrawer](https://follen99.github.io/MagicDrawer/)**

Design cardboard drawer dividers held together by 3D-printed connectors. MagicDrawer works out which connectors you need, generates their STL files and tells you exactly which cardboard strips to cut, and from which sheet.

Everything runs in your browser: no server, no account, no data sent anywhere. The interface is in Italian.

![Overview of the editor](docs/screenshots/01-overview.png)

## Quick guide

### 1. Set the parameters (left panel)

- **Cassetto:** the drawer's inner width, depth and height in mm.
- **Cartone e divisori:**
  - Cardboard thickness (uncompressed) and divider height.
  - Clearance from the drawer walls, and an optional safety margin cut off every piece.
  - Whether you want a cardboard frame around the perimeter.
- **Connettori da stampare:**
  - Slot width (a bit less than the cardboard, so it press-fits), slot depth, base thickness, arm length.
  - Wall thickness, computed from your slicer settings (wall loops, line widths, layer height) so the walls print as clean perimeters with 0% infill.
  - Fillet radii and the lead-in flare at the top of the slots.
- **Fogli di cartone:** the cardboard sheets you have. For each one, enter the side parallel to the internal flutes (*∥ canali*): strips are cut along it, which is the stiffest direction.

### 2. Draw the layout (center)

- **+ Divisore verticale / orizzontale** adds a full-length divider.
- **Drag the handles** on the drawer edge to move a divider. The number next to each handle is its position in mm.
- **Click a cardboard segment** to remove it and merge two compartments. Click the dashed line to put it back.
- **Click a compartment** to name it, set its net width and depth, or split it into 2–6 equal parts.

![Editing a compartment](docs/screenshots/02-compartment.png)

- **Click a node** to override the automatic choice:
  - remove the connector;
  - pick which strip runs through uninterrupted at an X or L joint;
  - split a strip that is too long for your sheets (on a straight run this adds an **I** splice connector);
  - set a custom gap from the drawer wall, for example to shorten a strip to fit your sheet.

![Editing a joint](docs/screenshots/03-node.png)

Connectors are added automatically and drawn to scale: **L** corners, **T** joints, **X** crossings and **I** splices. The summary on the right updates live and warns you when two connectors overlap, an arm hits the drawer wall, the dividers are too tall, or a strip doesn't fit on any sheet.

![Layout with a perimeter frame](docs/screenshots/07-frame.png)

### 3. Generate (Conferma progetto e genera STL)

- **Connectors:** one STL per connector type, with a 3D preview, the number to print (2 per joint: one below, one on top) and the estimated weight. There is also a slot **tester**: three channels at slot −0.5 / slot / slot +0.5 mm, so you can check how your cardboard fits before printing everything.

![Connectors to print](docs/screenshots/04-connectors.png)

- **Cardboard pieces:** grouped by size. Two strips of the same size show up as one row with "× 2", together with where each one goes. You can also download the list as CSV.

![Cardboard cut list](docs/screenshots/05-cut-list.png)

- **Cutting plan:** a drawing of how the strips fit on your sheets, following the flute direction. You can print it or save it as PDF.

![Cutting plan](docs/screenshots/06-cutting-plan.png)

### Printing tips

- Print with the slots facing up and no supports.
- Use the wall loops and line widths you entered, 0% infill and the "classic" wall generator.
- Use enough bottom/top shell layers to make the base solid.

## Saving your work

The project is saved automatically in your browser. Use **Salva progetto / Apri progetto** to export or import it as JSON. **Esempio** loads a sample 720 × 430 mm drawer.

## Hosting

It's a static site: `index.html` plus the `vendor/` folder, which contains the [manifold-3d](https://github.com/elalish/manifold) geometry engine (Apache-2.0). If `vendor/` is missing, the engine is loaded from jsDelivr. To run it locally, serve the folder with any static server, for example `python3 -m http.server`. Opening the file directly doesn't work, because the browser won't load ES modules and WASM from `file://`.
