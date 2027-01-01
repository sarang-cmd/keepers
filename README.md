# Keepers

**Sort a photo dump into collections, then build the final cut.**

Keepers is a single self-contained HTML file. Drop your trip's photos and videos into it, swipe or click through the dump, and sort everything into collections until only the keepers are left. Nothing is uploaded anywhere. Files are read straight from disk in the browser.

- Formerly called *Dump Curator*. Sort maps exported by the old name still import.
- One file, no build step, no dependencies to install, no server.

Live copy: <https://keepers-inky.vercel.app>

Native build: [Keepers 1.0.0 for Windows](https://github.com/sarang-cmd/keepers/releases/latest), a single 5 MB exe that sorts the same way without a browser.

---

---

## Desktop app

The same app as a native binary. Rust, drawn with egui over wgpu, one window, nothing to install.

| Swipe | Grid |
|---|---|
| ![Desktop swipe view](docs/desktop-swipe.jpg) | ![Desktop grid](docs/desktop-grid.jpg) |

| Compare, all at once | Compare, one on one |
|---|---|
| ![Desktop compare](docs/desktop-compare.jpg) | ![Desktop compare one on one](docs/desktop-compare-pairs.jpg) |

| Settings | Empty state |
|---|---|
| ![Desktop settings](docs/desktop-settings.jpg) | ![Desktop empty state](docs/desktop-empty.jpg) |

- Pick any number of photos in the grid, then compare them all at once or one pair at a time where the loser drops to Rejected.
- The window is styled to match the web app: soft panels, a warm and cool page wash, a dot grid, Bricolage Grotesque headings and one accent gradient.
- HEIC decodes through the Windows Imaging Component, so the HEIF extension already in Windows does the work. No WASM, no 3 MB download on first open.
- The tile pass decodes on every core at once. 24 photos at 1600 px finish in 0.35 s on a 2 core box, warm from the disk cache in 0.01 s with the first tile at 8 ms.
- Same collections, same keys, same sort map file. Export writes `keepers-sortmap.json` next to the photos, restore reads it back.
- Binary: `keepers-1.0.0-windows-x64.zip` on the [releases page](https://github.com/sarang-cmd/keepers/releases/latest). Source lives in [`desktop/`](desktop).
- Unsigned, so Windows shows a SmartScreen prompt once. More info, then Run anyway.

---

## Screenshots

The photos behind these shots are stock AI images converted to real HEIC files, so what you see is the actual decode and cache path.

![Swipe view, the card sized from a 4:3 photo, rule of thirds on](docs/swipe.jpg)

| Compare two at a time | Grid of cached tiles |
|---|---|
| ![Compare view, two panes with keep, later and reject](docs/compare.jpg) | ![Grid view with cached tiles](docs/grid.jpg) |

![Settings modal with a pinned header, scrolling body and pinned footer](docs/settings.jpg)

<p align="center"><img src="docs/mobile.jpg" width="340" alt="Phone layout: sidebar, swipe card with rule of thirds, controls"></p>

<p align="center"><sub>Phone layout at 390 px. Sidebar, card and controls fit with no sideways scroll.</sub></p>

![First run](docs/hero.jpg)

---

## What it does

- **Swipe view**, keyboard or touch, with a card that fits the photo instead of the other way round: 4:3 stays 4:3, panoramas get a wide card, portraits get a tall one, and video sizes itself from the clip's own metadata. The card is a flex box wrapped around the pixels, so the shape comes from the image file itself. No script decides the size, nothing waits, and a wrong guess can only leave a margin, never a squashed photo. `←` reject, `→` candidate, `Space` later, `↑` final cut, `↓` skip, `Z` undo. Drag the card if you prefer gestures.
- **Compare two photos**, side by side, from anywhere: pick two cells in the grid and hit Compare, press `C` while swiping, or use Compare side by side inside Final cut to step through the slides as pairs without leaving the view. Each side has Keep, Later and Reject, so a near duplicate sits one click from its twin. Keep and Reject pull the next photo into that slot, so you keep judging without reopening anything. `1` and `2` keep the left or right photo, `Q` and `W` reject, `S` swaps the sides, `N` jumps to the next pair.
- **Quick reject in the grid**: a small red cross on every tile. Hover a photo, click the cross, it leaves the collection with an undo in the toast.
- **Guide lines** over the photo in swipe and compare: rule of thirds, golden ratio, centre cross, diagonals or a fine grid, with colour, width and opacity in Settings.
- **Grid view**, virtualized: only the rows on screen live in the DOM, so a folder of a thousand photos scrolls at the same cost as a folder of thirty. Click to select a bunch, then move them all at once. Undo from the toast.
- **Collections**: Inbox, Candidates, Save for later, Final cut, Rejected, plus your own. Counts and progress stay visible.
- **Final cut**, reorder slides, cap is 20 (Instagram carousel), compare two slides side by side inside the view, copy filenames in order, get music ideas, keep notes/caption.
- **Search and filters**, filter by photos / videos / HEIC only, and search by filename.
- **Settings**: a real modal with a pinned header, a scrolling middle and a pinned footer. Theme (auto/light/dark), thumbnail size, guide lines, full-screen preview size, cached tile quality, parallel decoding, cache controls (usage in MB, clear, pre-cache the decoder).
- Flat controls in the top bar, the sidebar, the menus and Settings: a 1 px border, no inset shadows, one shared surface colour. The page background sits on a fixed layer so nothing can band at the bottom, and the floating bulk bar and the toast stay pinned to the viewport, with the toast stepping above the bulk bar when both are up.

## What you can take out of it

Two downloads, both from Settings:

| Download | What you get |
|---|---|
| **Sort map** (`.json`) | Every decision, your collections, final order, notes and settings. Restore it later and the same folder sorts itself instantly. Files match by name, size and modified time, with a filename fallback. |
| **Sorted ZIP** | One folder per collection (`Candidates/…`, `Final cut/01 - cover.heic`) plus a `manifest.json`. Original files, not previews. |

The toolbar `↓` button zips just the collection you are looking at.

## HEIC / HEIF

Browsers can't decode HEIC except Safari, so Keepers uses [libheif](https://github.com/strukturag/libheif) compiled to WASM (via [`heic-to`](https://github.com/hoppergee/heic-to)).

- The decoder (~3 MB) is downloaded **once**, then stored in IndexedDB and served from there, so HEIC keeps working offline.
- After a folder opens, Keepers pre-caches every photo in the background: one small tile per HEIC, built inside the worker. Decodes run in a worker pool sized from your core count, and the pool starts once the first photo has painted, so the photo in front of you never waits behind the cache run. A progress row in the sidebar shows the count and the rate, and carries a stop button.
- Decoding runs in a **Web Worker**, so libheif never blocks the interface. The worker hands back a ready `ImageBitmap` and the small cached tile in one message. Browsers without `OffscreenCanvas` fall back to decoding on the main thread automatically.
- **Viewing never converts anything.** libheif hands back pixels and they are painted on a `<canvas>` at exactly the size needed. No JPEG round trip, no intermediate file, no full size copy in memory for 48 MP shots.
- The only encoded artifact is a small cached tile (≤ 480 px, roughly 30 KB per photo) so a grid of hundreds of HEICs reopens instantly and works with no network at all.
- Large files are decoded straight to display size (`ispe` box is read first), which keeps a 48 MP photo from blowing up a tab's memory.

MOV/MP4 playback is left to the browser, so HEVC video still needs Safari.

## Privacy

Everything happens locally: no uploads, no analytics, no accounts. The only network requests are the font (optional, loads without blocking) and the HEIC decoder on first use. Sort decisions and cached tiles live in `localStorage` and IndexedDB of the browser you opened the file in.

## Usage

1. Open `index.html` in Chrome, Edge, Firefox or Safari (double-clicking the file is fine).
2. **Choose folder** (or choose files).
3. Sort. Press `,` for settings at any time.
4. Download the sort map and/or the sorted ZIP when you're done.

Sorting state persists per browser, so you can close the tab and come back.

## Keyboard

| Key | Action |
|---|---|
| `←` / `→` | Reject / Candidate |
| `Space` | Save for later |
| `↑` / `↓` | Final cut / Skip |
| `1`–`9` | Move to collection N |
| `Z` | Undo |
| `C` | Compare this photo with the next one |
| `/` | Focus search |
| `,` | Settings |
| `Esc` | Close menu / clear search |

## Notes on the source

Single HTML document: inline CSS, inline JS, inline SVG data-URI favicon. The ZIP writer is a ~60 line store-only implementation (CRC32, local headers, central directory) so there is nothing to load at runtime. Swipe actions patch counters in place instead of rebuilding the shell. Compare is a third view beside swipe and grid: it mounts two media boxes, sizes them from the wider of the pair, and repaints one side at a time when a judgement lands. Guide lines are an SVG overlay with non-scaling strokes, so the width you pick looks the same at any photo size. The grid keeps a translated window of cells around the viewport and recycles them on scroll, and HEIC work is posted to a worker that owns its own copy of the decoder.

## License

MIT
