<div align="center">

<h1>House 06 — Parking to Terrace</h1>

<p><strong>Self-contained WebGL 2 architectural walkthrough from ground-floor parking to the rooftop solar terrace.</strong></p>

<p>
  <a href="https://kenil-gopani.github.io/HOME-606/">
    <img src="https://img.shields.io/badge/Live_Tour-Open_3D_Model-f0ca94?style=for-the-badge&logo=googlechrome&logoColor=29221c&labelColor=29221c" alt="Live Tour" />
  </a>
  <img src="https://img.shields.io/badge/WebGL_2-GLSL_ES_3.00-29221c?style=for-the-badge&logo=webgl&logoColor=f0ca94" alt="WebGL 2" />
  <img src="https://img.shields.io/badge/Dependencies-Zero-29221c?style=for-the-badge&logo=html5&logoColor=f0ca94" alt="Zero Dependencies" />
  <img src="https://img.shields.io/badge/Triangles-980.6K-29221c?style=for-the-badge&logo=threedotjs&logoColor=f0ca94" alt="980.6K Triangles" />
  <a href="https://github.com/kenil-gopani/HOME-606/actions/workflows/static.yml">
    <img src="https://img.shields.io/github/actions/workflow/status/kenil-gopani/HOME-606/static.yml?style=for-the-badge&label=Pages&color=f0ca94&labelColor=29221c" alt="GitHub Pages Status" />
  </a>
</p>

<p>
  <a href="#preview">Preview</a> ·
  <a href="#features">Features</a> ·
  <a href="#floor-by-floor-guide">Floor Guide</a> ·
  <a href="#controls">Controls</a> ·
  <a href="#architecture">Architecture</a> ·
  <a href="#run-locally">Run Locally</a>
</p>

<br />

<img src="assets/entry-balcony.jpg" alt="House 06 — Entry balcony opening into the living room" width="100%" />

<br />

<table>
  <tr>
    <td align="center"><strong>5 Levels</strong><br /><sub>Ground to upper terrace</sub></td>
    <td align="center"><strong>28 Stops</strong><br /><sub>6 bedrooms · 5 baths · balconies</sub></td>
    <td align="center"><strong>980,594 Triangles</strong><br /><sub>2,941,782 quantized vertices</sub></td>
    <td align="center"><strong>4:59 Tour</strong><br /><sub>24 fps guided + free walk</sub></td>
    <td align="center"><strong>1 File</strong><br /><sub>17.10 MB · no CDN required</sub></td>
  </tr>
</table>

</div>

---

## Overview

**House 06** is a single-file interactive 3D architectural tour built on a custom **WebGL 2** renderer with **zero external libraries or network requests**. Everything — geometry, camera path, collision heightfield, procedural GLSL shaders, UI, and 28 fallback room renders — lives inside [`index.html`](index.html).

Start on the ground floor in the parking bay and move seamlessly up through all five levels to the rooftop solar panels and courtyard garden view, either along the curated **4:59 guided walkthrough** or by walking freely up and down every flight of stairs.

> [!NOTE]
> Finishes, fixtures, and furniture are illustrative concepts following the four floor plans for House 06. Dimensions are approximate.

---

## Preview

<table>
  <tr>
    <td width="50%" align="center">
      <img src="assets/parking.jpg" alt="Ground floor parking bay" width="100%" />
      <br /><sub><strong>Ground Floor</strong> · Parking &amp; entrance</sub>
    </td>
    <td width="50%" align="center">
      <img src="assets/dining-kitchen.jpg" alt="First floor dining and kitchen" width="100%" />
      <br /><sub><strong>First Floor</strong> · Dining &amp; kitchen</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="assets/bedroom-3.jpg" alt="Second floor Bedroom 3" width="100%" />
      <br /><sub><strong>Second Floor</strong> · Bedroom 3 &amp; rear balcony</sub>
    </td>
    <td width="50%" align="center">
      <img src="assets/outdoor-lounge.jpg" alt="Terrace outdoor lounge and roof stairs" width="100%" />
      <br /><sub><strong>Terrace</strong> · Outdoor lounge &amp; roof stairs</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="assets/solar-panels.jpg" alt="Upper terrace solar panels" width="100%" />
      <br /><sub><strong>Upper Terrace</strong> · Solar panel array</sub>
    </td>
    <td width="50%" align="center">
      <img src="assets/garden-view.jpg" alt="Upper terrace courtyard garden view" width="100%" />
      <br /><sub><strong>Upper Terrace</strong> · Garden view</sub>
    </td>
  </tr>
</table>

---

## Features

- **Dual Exploration Modes** — Watch the interpolated 4:59 guided tour (`7,177` frames at 24 fps) with timeline scrubbing and drag-to-orbit look offset (which gently re-centers on release), or switch to **Walk freely** at any spot with smooth stair climbing and subtle walking head-bob.
- **Custom WebGL 2 Engine** — No Three.js or runtime dependencies; pure GLSL ES 3.00 shaders with dynamic DPI scaling (capped at `1.9×` DPR and `1.36M` pixels) and warm-dark glass UI matching the interior palette (`#271f18`, `#f0ca94`, `#fff9ef`).
- **Real-Time Planar Mirror Reflections** — Dedicated half-resolution offscreen reflection pass with clip planes and `copyTexSubImage2D` across 6 mirrors.
- **Procedural Surface Shaders** — Wood grain, slatted cladding, plank seams, veined marble, tiled floors, patterned rugs/fabrics, plaster/concrete, photovoltaic panel grids, and atmospheric distance fog (`10 m` – `51 m`).
- **Multi-Floor Collision Navigation** — Walkable heightfield grid (`9 × 210 × 310` cells at `4 cm` resolution, `127,793` valid floor cells spanning `0.00 m` to `12.75 m`) keeps free-walk movement grounded across rooms and stair flights.
- **Room Switcher & Automatic Fallbacks** — Floor-tabbed drawer with JPEG thumbnails jumps to any of the 28 stops. If WebGL 2 or `DecompressionStream` is unavailable, the context is lost, or JavaScript is disabled, the app falls back to the embedded **28-photo gallery** (`832×468` JPEGs).

---

## Floor-by-Floor Guide

Bedrooms 1 and 2 share nearby common bathrooms; Bedrooms 3, 5, and 6 include en-suite bathrooms and dressing areas; Bedroom 4 opens onto the central passage.

| Level | Floor | Stops | Key Spaces |
| :---: | :--- | :---: | :--- |
| `0` | **Ground floor** | 4 | Parking, common bathroom, Bedroom 1, entrance stairs |
| `1` | **First floor** | 8 | Entry balcony, living room, dining & kitchen, common bathroom, Bedroom 2, wash balcony, kitchen counter, stairs |
| `2` | **Second floor** | 8 | Bedrooms 3, 4 & 5, en-suite baths (3 & 5), front & rear balconies, stair to terrace |
| `3` | **Terrace** | 6 | Bedroom 6 & en-suite bath, solar canopy, garden outlook, outdoor lounge, roof stairs |
| `4` | **Upper terrace** | 2 | Solar panels, garden view |

<details>
<summary><strong>View all 28 tour stops &amp; timestamps</strong></summary>

| # | Level | Stop | Tour Start | Jump Time |
| :-: | :--- | :--- | :---: | :---: |
| 01 | Ground floor | Parking | `0:00` | `0:00` |
| 02 | Ground floor | Common bathroom | `0:09` | `0:11` |
| 03 | Ground floor | Bedroom 1 | `0:18` | `0:21` |
| 04 | Ground floor | Entrance stairs | `0:35` | `0:39` |
| 05 | First floor | Entry balcony | `0:49` | `0:50` |
| 06 | First floor | Living room | `0:51` | `0:55` |
| 07 | First floor | Dining &amp; kitchen | `1:01` | `1:04` |
| 08 | First floor | Common bathroom | `1:08` | `1:09` |
| 09 | First floor | Bedroom 2 | `1:16` | `1:20` |
| 10 | First floor | Wash balcony | `1:33` | `1:36` |
| 11 | First floor | Kitchen counter | `1:38` | `1:41` |
| 12 | First floor | Stair to second floor | `1:48` | `1:49` |
| 13 | Second floor | Bedroom 3 | `2:01` | `2:06` |
| 14 | Second floor | Rear balcony | `2:09` | `2:12` |
| 15 | Second floor | Bedroom 3 bath | `2:23` | `2:25` |
| 16 | Second floor | Bedroom 4 | `2:40` | `2:45` |
| 17 | Second floor | Bedroom 5 | `2:57` | `3:01` |
| 18 | Second floor | Front balcony | `3:05` | `3:08` |
| 19 | Second floor | Bedroom 5 bath | `3:20` | `3:21` |
| 20 | Second floor | Stair to terrace | `3:36` | `3:38` |
| 21 | Terrace | Bedroom 6 | `3:48` | `3:53` |
| 22 | Terrace | Bedroom 6 bath | `3:58` | `4:00` |
| 23 | Terrace | Solar canopy | `4:14` | `4:18` |
| 24 | Terrace | Garden outlook | `4:21` | `4:22` |
| 25 | Terrace | Outdoor lounge | `4:27` | `4:30` |
| 26 | Terrace | Roof stairs | `4:34` | `4:36` |
| 27 | Upper terrace | Solar panels | `4:43` | `4:47` |
| 28 | Upper terrace | Garden view | `4:51` | `4:57` |

</details>

---

## Controls

| Action | Mouse / Touch | Keyboard |
| :--- | :--- | :--- |
| **Look around** | Drag anywhere on the viewport | `←` / `→` (turns in free-walk mode) |
| **Walk freely** | Tap **Walk freely**, then drag the virtual joystick | `W` `A` `S` `D` or `↑` `↓` |
| **Play / Pause tour** | Tap **Play tour** / **Pause** | `Space` |
| **Switch room or floor** | Tap **Rooms** or use `‹` / `›` buttons | — |
| **Level camera / Reset look** | Tap the crosshair button (free-walk mode) | `R` |
| **Close dialog / Exit free walk** | Tap **Back to tour** or close button | `Esc` |
| **Fullscreen** | Tap the fullscreen button (top right) | — |

---

## Architecture

On load, `index.html` decodes the embedded `<script type="application/octet-stream" id="mesh">` payload using the native browser `DecompressionStream('gzip')` API, frees the DOM node immediately after parsing, uploads interleaved quantized vertices to a single static VBO, and renders each frame with bounding-sphere frustum culling plus an optional planar mirror pass.

```mermaid
flowchart LR
    A["index.html<br/>(embedded base64 + gzip)"] --> B["DecompressionStream<br/>('gzip')"]
    B --> C["Vertex Buffer<br/>2,941,782 verts · 10 B/v"]
    B --> D["Camera Spline<br/>7,177 frames · 24 fps"]
    B --> E["Heightfield Grid<br/>9 × 210 × 310 cells"]
    C --> F["Frustum &amp; Floor<br/>Sphere Culling (410 groups)"]
    F --> G{"Mirror in range?<br/>(6 planar mirrors)"}
    G -- "Yes" --> H["Offscreen Reflection Pass<br/>(half-res + clip plane)"]
    H --> I["Main WebGL 2 Pass<br/>(procedural GLSL + fog)"]
    G -- "No" --> I
    D --> I
    E --> I
    A -. "No WebGL / No JS" .-> J["Static Gallery Fallback<br/>(28 × 832×468 JPEGs)"]
```

### Binary Payload Breakdown

| Section | Format | Raw Size | Notes |
| :--- | :--- | ---: | :--- |
| **Vertex Buffer** | `int16 × 3` pos, `uint8 × 3` RGB, `uint8` mat/axis | `29,417,820 B` | `2,941,782` vertices (`980,594` tris); per-group scale `2048` (127 interior groups, ~0.49 mm precision) or `512` (283 context groups) |
| **Tour Trace** | `float32 × 5` (`x, y, z, azimuth, elevation`) | `143,540 B` | `7,177` frames covering `0` – `299 s` at `24 fps` |
| **Nav Heightfield** | `uint16` elevation (`mm + 1`) | `1,171,800 B` | `9` stacked layers × `210 × 310` grid (`4 cm` spacing; `0.00 m` – `12.75 m`) |
| **Gzip Stream** | `<script id="mesh">` (base64-encoded) | `9,265,834 B` | `12,354,448` base64 chars → `30,733,160 B` decompressed (~3.3× ratio) |
| **Embedded Renders** | Base64 JPEG (`832×468`) | `~3.93 MB` | 28 stops in JS (`~1.93 MB`), 28 in `<noscript>` (`~1.93 MB`), loading backdrop (`~79 KB`) |

### Procedural GLSL Materials

| Material ID (`mat % 32`) | Surface Effect |
| :---: | :--- |
| `1`, `2`, `6` | Procedural wood grain, slatted vertical cladding (`2`), and staggered plank seams (`6`) |
| `3`, `7`, `19` | Fine-grain plaster, stone, and ribbed/brushed surface variation (`19`) |
| `4`, `5` | Veined marble and large-format floor tile grid (`1.19 m` seams) |
| `9` | Soft matte ambient noise tint |
| `11` | Solar panel cell grid |
| `12`, `13` | Layered patterned fabric / rug / artwork shaders |
| `15` | Multi-scale high-frequency speckle (foliage / rough surfaces) |
| `17` | Reflective glass & planar mirrors (`texture(reflection, gl_FragCoord.xy / windowSize)`) |

---

## Run Locally

No build step, package manager, or installation required.

```bash
git clone https://github.com/kenil-gopani/HOME-606.git
cd HOME-606
```

- **Option 1 — Open directly:** Double-click `index.html` in any modern browser.
- **Option 2 — Local HTTP server:**

  ```bash
  python -m http.server 8000
  ```

  Then visit `http://localhost:8000`.

### Browser Compatibility

- **3D Walkthrough:** Any modern browser with **WebGL 2** and **`DecompressionStream('gzip')`** (Chrome/Edge 80+, Firefox 113+, Safari 16.4+).
- **Fallback Gallery:** Browsers without WebGL 2, `DecompressionStream`, or JavaScript automatically fall back to the 28-photo walkthrough gallery.

---

## Project Structure

```text
HOME-606/
├── .github/
│   └── workflows/
│       └── static.yml      # GitHub Pages deployment workflow
├── assets/                 # Preview renders extracted from index.html for this README
│   ├── entry-balcony.jpg
│   ├── parking.jpg
│   ├── dining-kitchen.jpg
│   ├── bedroom-3.jpg
│   ├── outdoor-lounge.jpg
│   ├── solar-panels.jpg
│   └── garden-view.jpg
├── index.html              # Complete standalone WebGL 2 tour + embedded mesh & gallery
└── README.md               # Project documentation
```

## Deployment

Pushing to `main` (or triggering the workflow manually from the **Actions** tab) runs [`.github/workflows/static.yml`](.github/workflows/static.yml), which publishes the repository root directly to **GitHub Pages**.

---

## License

No license file is currently included in this repository. All rights reserved by the repository owner unless stated otherwise.
