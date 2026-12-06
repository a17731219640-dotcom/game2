# Sprite Sheet Animator & Slicer

A single-page web app that slices a sprite sheet into animation frames, previews the
animation live, lets you inspect any frame, and exports frame coordinates as JSON
plus individual frames as PNG files.

No build step, no backend, no dependencies — pure HTML/CSS/JS in one file.

## What it does

- **Load a sprite sheet** — drag & drop a PNG (or any image) onto the drop zone, or
  use the file picker. A built-in demo sheet (an 8-frame running penguin, generated
  in code) is loaded by default, so the page works with no upload.
- **Slice it** — set columns/rows, or frame width/height (the two stay in sync).
  Frames are cut left-to-right, top-to-bottom.
- **Live animation preview** — the sliced frames play in a loop on a canvas, with
  adjustable FPS (1–60) and preview scale (1–8×). Play / pause / step / restart.
- **Frame grid** — every frame is shown as a thumbnail; click one to inspect it.
- **Inspector** — the selected frame enlarged, with its exact `x, y, width, height`
  in the sheet, plus a button to download that frame as a PNG.
- **Export** — copy or download the frame coordinates as `frames.json`
  (`{ meta, frames: [{ index, x, y, width, height }, …] }`), or download all frames
  as individual PNG files (`frame-00.png`, `frame-01.png`, …).

## How to run

Just open `index.html` in any modern browser (Chrome, Firefox, Safari, Edge).
No server needed — double-click the file, or serve it with any static server:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## How to use

1. Drop your sprite sheet PNG onto the drop zone (or click it to browse).
2. Set **Columns** / **Rows** (or **Frame width** / **Frame height**) until the grid
   lines up with your sheet.
3. Watch the animation play. Tune **FPS** and **Preview scale** to taste.
4. Click any frame thumbnail to inspect it and download it as a PNG.
5. Click **Download frames.json** for the coordinates, or **Download all frames
   (PNG)** to grab every frame as a separate image.

## Files

- `index.html` — the whole app (HTML + CSS + JS, no dependencies).
- `README.md` — this file.
