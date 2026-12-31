<div align="center">

<sub><strong>OPTION 4 &nbsp;·&nbsp; ARCHITECTURE STUDY</strong></sub>

<h1>House 06</h1>

<p><strong>Interactive 3D architectural model, CAD floor plan overlay, structural frame study, and eye-level walkthrough — packaged in a single self-contained HTML file.</strong></p>

<p>
  <a href="https://kenil-gopani.github.io/HOME-606/">
    <img src="https://img.shields.io/badge/Open_Live_Model-House_06-965031?style=for-the-badge&logo=googlechrome&logoColor=faf9f6&labelColor=1d342f" alt="Open Live Model" />
  </a>
  <img src="https://img.shields.io/badge/Three.js-r171-224a40?style=for-the-badge&logo=threedotjs&logoColor=faf9f6" alt="Three.js r171" />
  <img src="https://img.shields.io/badge/glTF_2.0-171.1K_Tris-1d342f?style=for-the-badge&logo=webgl&logoColor=faf9f6" alt="glTF 2.0" />
  <img src="https://img.shields.io/badge/Single_File-21.52_MB-224a40?style=for-the-badge&logo=html5&logoColor=faf9f6" alt="Single HTML File" />
  <a href="https://github.com/kenil-gopani/HOME-606/actions/workflows/static.yml">
    <img src="https://img.shields.io/github/actions/workflow/status/kenil-gopani/HOME-606/static.yml?style=for-the-badge&label=Pages&color=965031&labelColor=1d342f" alt="GitHub Pages" />
  </a>
</p>

<p>
  <a href="#interactive-views">Interactive Views</a> ·
  <a href="#eye-level-walkthrough">Walkthrough</a> ·
  <a href="#floor-guide--dimensions">Floor Guide</a> ·
  <a href="#controls">Controls</a> ·
  <a href="#architecture">Architecture</a> ·
  <a href="#run-locally">Run Locally</a>
</p>

<br />

<img src="assets/hero-overview.jpg" alt="House 06 Option 4 — Interactive 3D viewer and editorial interface" width="100%" />

<br />

<table>
  <tr>
    <td align="center"><strong>4 Floors + Roof</strong><br /><sub>Ground to solar terrace</sub></td>
    <td align="center"><strong>30 Named Rooms</strong><br /><sub>Measured from Option 4 plans</sub></td>
    <td align="center"><strong>36 Tour Stops</strong><br /><sub>Auto-walk + free roam</sub></td>
    <td align="center"><strong>171,136 Triangles</strong><br /><sub>34 meshes · 67 materials</sub></td>
    <td align="center"><strong>Zero External CDN</strong><br /><sub>100% embedded in <code>index.html</code></sub></td>
  </tr>
</table>

</div>

---

## Overview

**House 06 (Option 4)** turns four architectural plan sheets into a fully interactive browser experience powered by bundled **Three.js r171** and an embedded **glTF 2.0** scene. There is no build step, server backend, or external asset fetch — everything ships inside [`index.html`](index.html).

Inspect the full exterior, peel open any floor as a **3D cutaway**, align the live model directly over the **architect’s CAD drawings** with a live opacity slider, toggle the **structural column & beam study**, or drop into **eye-level walkthrough mode** across all 36 stops from ground-floor parking up to the solar roof.

> [!NOTE]
> Room sizes come from the final Option 4 plan sheets (each storey modeled at an assumed **10′6″** / `3.20 m`). Furniture, kitchen appliances, bathroom fittings, window heights, upper framing, and roof details are illustrative. The 10 ground-to-first-floor columns reflect Sheets 01 / 02; have a structural engineer verify framing before construction.

---

## Interactive Views

<table>
  <tr>
    <td width="50%" align="center">
      <img src="assets/floor-cutaway.jpg" alt="First floor 3D cutaway with room list and layer toggles" width="100%" />
      <br /><sub><strong>Floor Cutaway</strong> · Select rooms to highlight &amp; toggle layers</sub>
    </td>
    <td width="50%" align="center">
      <img src="assets/plan-compare.jpg" alt="3D model aligned over the architect CAD floor plan" width="100%" />
      <br /><sub><strong>CAD Plan Compare</strong> · Live <code>Model ↔ Plan</code> opacity slider</sub>
    </td>
  </tr>
</table>

<p align="center">
  <img src="assets/frame-study.jpg" alt="Structural frame study showing ground columns, upper beams, and lift core" width="88%" />
  <br /><sub><strong>Structural Frame Study</strong> · 10 columns through first floor (six <code>9″ × 21″</code>, four <code>9″ × 27″</code>) in teal + illustrative upper frame &amp; lift core</sub>
</p>

---

## Eye-Level Walkthrough

<table>
  <tr>
    <td width="50%" align="center">
      <img src="assets/living-room.jpg" alt="First floor living room walkthrough view" width="100%" />
      <br /><sub><strong>First Floor</strong> · Living room &amp; TV divider wall</sub>
    </td>
    <td width="50%" align="center">
      <img src="assets/dining-kitchen.jpg" alt="First floor dining area and kitchen walkthrough view" width="100%" />
      <br /><sub><strong>First Floor</strong> · Dining area, kitchen &amp; pantry</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="assets/bedroom-3.jpg" alt="Second floor Bedroom 3 walkthrough view" width="100%" />
      <br /><sub><strong>Second Floor</strong> · Bedroom 3 &amp; rear balcony</sub>
    </td>
    <td width="50%" align="center">
      <img src="assets/open-terrace.jpg" alt="Terrace floor open terrace and spiral staircase" width="100%" />
      <br /><sub><strong>Terrace</strong> · Open terrace &amp; spiral roof stair</sub>
    </td>
  </tr>
</table>

---

## Features

- **Orthographic 3D Model & Cutaways** — Switch between `House`, `Ground`, `First`, `Second`, `Terrace`, and `Roof`. Floors open in `Cutaway`, `Top view`, or `Compare` mode with crisp room-dimension sidebars.
- **Live CAD Overlay (`Compare`)** — Aligns the real-time 3D model directly on top of the four embedded `1534 × 2197` source plan sheets (Sheets 01–04) with a smooth `Model ↔ Plan` opacity slider.
- **Interactive Room Highlighting** — Click any room in the sidebar to switch to `Top view` and highlight its exact footprint in 3D.
- **Structural Study (`Frame`)** — Isolates the **10 columns** through the first floor (Sheets 01 / 02) alongside the illustrative upper frame, beams, and lift core.
- **Layer Visibility Toggles** — Independently show or hide `Furniture & car`, `Spiral stair & solar`, `Stairs`, and `Garden strip` (hiding stairs reveals the ground/first-floor common toilet; `Compare` hides spiral/solar extras to match the original sheets).
- **Eye-Level Walkthrough (`Walk inside`)** — Enter first-person mode directly from the current floor or room, cruise through **36 curated stops** with `Play tour`, climb stairs with `↑ Walk upstairs` or `E`, and move freely with a touch joystick or `WASD`.
- **Responsive Design & Static Fallback** — Adapts from wide desktop viewports to phones and landscape screens (with a slide-up details sheet). If WebGL is unavailable, it gracefully falls back to the embedded source plans and exterior still render.

---

## Floor Guide & Dimensions

| Tab | Sheet | Rooms | Highlights |
| :--- | :---: | :---: | :--- |
| **Ground** | Sheet 02 | 7 | Front & rear parking, garden-side connection, Bedroom 1, common toilet, store, lift |
| **First** | Sheet 01 | 8 | Living room facing TV divider, dining & kitchen, wash area, store, front balcony, Bedroom 2, lift |
| **Second** | Sheet 03 | 9 | Bedrooms 3, 4 & 5, en-suite dressing & baths (3 & 5), front & rear balconies, central passage, lift |
| **Terrace** | Sheet 04 | 6 | Bedroom 6 with dressing & bath, open terrace, side garden terrace, store, spiral roof stair, lift |
| **Roof** | Exterior | — | L-shaped upper enclosure, optional solar panel array, top of spiral stair |

<details>
<summary><strong>View all 30 room dimensions (Option 4 plans)</strong></summary>

| Floor | Room | Size |
| :--- | :--- | :--- |
| **Ground** | Bedroom 1 | `10′ × 11′` |
| **Ground** | Front parking | `16′10½″ × 24′5½″` |
| **Ground** | Rear parking | `15′6″ × 12′1½″` |
| **Ground** | Store | `3′6″ × 3′7½″` |
| **Ground** | Common toilet | `6′4½″ × 3′6″` |
| **Ground** | Lift | `4′3″ × 4′6″` |
| **Ground** | Rear passage | `2′ wide` |
| **First** | Bedroom 2 | `10′ × 11′` |
| **First** | Living room | `17′3″ × 12′10″` |
| **First** | Kitchen &amp; dining | `14′9″ × 16′` |
| **First** | Store | `4′6″ × 4′` |
| **First** | Wash area | `10′3″ × 4′` |
| **First** | Front balcony | `18′3″ × 4′9″` |
| **First** | Common toilet | `6′4½″ × 3′6″` |
| **First** | Lift | `4′3″ × 4′6″` |
| **Second** | Bedroom 3 | `14′3″ × 11′` |
| **Second** | Dressing &amp; bath 3 | `7′6″ × 11′` |
| **Second** | Bedroom 4 | `11′3″ × 12′6″` |
| **Second** | Bedroom 5 | `14′3″ × 12′10″` |
| **Second** | Dressing &amp; bath 5 | `7′6″ × 12′10″` |
| **Second** | Front balcony | `12′8½″ × 2′6″` |
| **Second** | Rear balcony | `10′10½″ × 2′6″` |
| **Second** | Passage | `4′9″ × 12′6″` |
| **Second** | Lift | `4′3″ × 4′6″` |
| **Terrace** | Bedroom 6 | `17′3″ × 11′` |
| **Terrace** | Dressing &amp; bath 6 | `7′6″ × 11′` |
| **Terrace** | Open terrace | `25′1½″ × 12′5½″` |
| **Terrace** | Side terrace | `11′2¾″ × 13′3″` |
| **Terrace** | Store | `4′9″ × 3′` |
| **Terrace** | Lift | `4′3″ × 4′6″` |

</details>

<details>
<summary><strong>View all 36 eye-level walkthrough stops</strong></summary>

| Level | Stops |
| :--- | :--- |
| **Ground (0–5)** | `0` Parking entrance · `1` Parking bay · `2` Rear parking · `3` Bedroom 1 · `4` Common toilet · `5` Entrance stair |
| **First (6–15)** | `6` Front balcony · `7` Living room · `8` Dining area · `9` Kitchen · `10` Sink and prep · `11` Kitchen store · `12` Wash area · `13` Bedroom 2 · `14` Common toilet · `15` Stair and lift |
| **Second (16–27)** | `16` Second-floor passage · `17` Bedroom 3 · `18` Bath and dressing 3 · `19` Basin 3 · `20` Shower 3 · `21` Rear balcony · `22` Bedroom 4 · `23` Bedroom 5 · `24` Bath and dressing 5 · `25` Basin 5 · `26` Shower 5 · `27` Front balcony |
| **Terrace (28–34)** | `28` Terrace landing · `29` Bedroom 6 · `30` Bath and dressing 6 · `31` Basin 6 · `32` Shower 6 · `33` Garden-side terrace · `34` Open terrace |
| **Roof (35)** | `35` Solar roof |

</details>

---

## Controls

### 3D Model & Floor Plans

| Action | Control |
| :--- | :--- |
| **Orbit** (`House`, `Cutaway`, `Roof`) | Left-drag (single-finger drag on touch) |
| **Pan** (`Top view`, `Compare`) | Left-drag (single-finger drag on touch) |
| **Zoom** (`0.6×` – `4.5×`) | Scroll wheel, pinch, or `−` / `+` buttons |
| **Compare with CAD sheet** | Select a floor → **Compare** → drag `Model ↔ Plan` slider |
| **Highlight a room** | Click any room name in the left sidebar |
| **Structural frame** | Click **Frame** / **House** on the bottom bar |
| **Reset camera & slider** | Click **Reset** |

### Eye-Level Walkthrough (`Walk inside`)

| Action | Mouse / Touch | Keyboard |
| :--- | :--- | :--- |
| **Look around** | Drag anywhere on the canvas | `←` / `→` to turn |
| **Walk** | Drag the virtual joystick | `W` `A` `S` `D` or `↑` `↓` |
| **Climb stairs** | Tap **↑ Walk upstairs** (or hold forward on stairs) | `E` |
| **Guided auto-walk** | **Play tour** / **Pause** / **Resume** | — |
| **Jump between rooms** | Room dropdown, **‹ Prev**, **Next ›**, **Face room** | — |
| **Exit to floor plans** | **← Floor plans** | `Esc` |

---

## Architecture

[`index.html`](index.html) bundles a minified **Three.js r171** runtime alongside an inline JSON pack (`<script id="pack" type="application/json">`). On startup, the base64 glTF 2.0 binary is decoded directly into an `ArrayBuffer`, parsed via `GLTFLoader`, and the raw `<script id="pack">` node is removed from the DOM to free memory.

```mermaid
flowchart LR
    A["index.html<br/>(21.52 MB · 3,934 lines)"] --> B["Three.js r171<br/>(inline MIT runtime)"]
    A --> C["#pack JSON<br/>(19.61 MB inline)"]
    C --> D["pack.glb<br/>14.08 MB · 34 meshes · 171K tris"]
    C --> E["pack.drawings<br/>4 × 1534×2197 PNG plans"]
    C --> F["pack.rooms<br/>30 room bounds (G/F/S/T)"]
    C --> G["pack.preview.A<br/>1290×1405 JPEG fallback"]
    B --> H["Orthographic Viewer<br/>Cutaway · Top view · Frame"]
    D --> H
    E --> I["CAD Compare Overlay<br/>Model ↔ Plan slider"]
    H --> I
    F --> H
    D --> J["Eye-Level Walkthrough<br/>36 stops · joystick · stairs"]
    G -. "No WebGL fallback" .-> K["Static Plan &amp; Still Viewer"]
```

### Embedded Payload Breakdown

| Asset | Format | Size | Details |
| :--- | :--- | ---: | :--- |
| **3D Scene (`pack.glb`)** | glTF 2.0 binary (base64) | `14.08 MB` raw | `34` nodes/meshes, `67` materials, `6` JPEG textures, `349,204` verts, `171,136` tris (`House 06 \| Architecture study`) |
| **Floor Plans (`drawings`)** | 4 × PNG (`1534 × 2197`) | `~372 KB` raw | Ground (`89 KB`), First (`98 KB`), Second (`102 KB`), Terrace (`83 KB`) |
| **Static Preview (`preview.A`)** | JPEG (`1290 × 1405`) | `~268 KB` raw | Exterior fallback render when WebGL is unavailable |
| **Room Metadata (`rooms`)** | JSON bounds | `1.2 KB` | `30` named rooms with exact sheet coordinates and foot/inch dimensions |
| **App + Three.js r171** | Inline HTML / CSS / JS | `~1.9 MB` | Orthographic & perspective views, structural mode, layer controller, walkthrough engine |

### Scene Graph Layers

The 34 GLB nodes are grouped by floor prefix (`G_`, `F_`, `S_`, `T_`, `R_`) and functional layer:
`Slab` · `Walls` · `Lift` · `Stairs` · `Fitout` · `Furniture` · `Finish` · `Car` · `Parapet` · `Spiral` · `Solar` · `Site` · `Greenery` · `GroundPlanting` · `Planters`

---

## Run Locally

No build tool, bundler, or package installation required.

```bash
git clone https://github.com/kenil-gopani/HOME-606.git
cd HOME-606
```

- **Direct open:** Double-click `index.html` in a WebGL-capable browser.
- **Local server:**

  ```bash
  python -m http.server 8000
  ```

  Open `http://localhost:8000`.

### Browser Compatibility

- Modern desktop and mobile browsers with **WebGL** (Chrome, Edge, Firefox, Safari).
- Without WebGL, the app automatically displays the embedded exterior render and cropped floor-plan sheets.

---

## Project Structure

```text
HOME-606/
├── .github/
│   └── workflows/
│       └── static.yml          # GitHub Pages deployment workflow
├── assets/                     # Fresh Option 4 screenshots for this README
│   ├── hero-overview.jpg       # Full interactive app overview
│   ├── floor-cutaway.jpg       # First-floor 3D cutaway + room list
│   ├── plan-compare.jpg        # 3D model aligned over CAD floor plan
│   ├── frame-study.jpg         # Structural column & beam study
│   ├── living-room.jpg         # Eye-level living room walkthrough
│   ├── dining-kitchen.jpg      # Eye-level dining & kitchen walkthrough
│   ├── bedroom-3.jpg           # Eye-level Bedroom 3 walkthrough
│   └── open-terrace.jpg        # Eye-level terrace & spiral stair
├── index.html                  # Standalone House 06 (Option 4) viewer
└── README.md                   # Project documentation
```

## Deployment

Pushing to `main` (or triggering `workflow_dispatch`) runs [`.github/workflows/static.yml`](.github/workflows/static.yml), publishing the repository root directly to **GitHub Pages**.

---

## License

No repository-level `LICENSE` file is currently included; project files remain under the repository owner’s rights unless stated otherwise. [`index.html`](index.html) embeds **Three.js r171**, distributed under its included **MIT License** notice.
