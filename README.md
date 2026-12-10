> Maintained in [chirag127/video-speed-controller-userscript](https://github.com/chirag127/video-speed-controller-userscript). [Install](https://raw.githubusercontent.com/chirag127/video-speed-controller-userscript/main/video-speed-controller.user.js) · [Catalog](https://chirag127.github.io/userscripts/)

# video-speed-controller

**Video Speed Controller**. Part of the
[chirag127/userscripts](https://github.com/chirag127/userscripts) collection.

## Install

[![Install](https://img.shields.io/badge/install-userscript-blue)](https://raw.githubusercontent.com/chirag127/video-speed-controller-userscript/main/video-speed-controller.user.js)

Open in Tampermonkey / Violentmonkey / ScriptCat; auto-updates via `@updateURL`.

Keyboard control for HTML5 media playback rate + seeking, with a small overlay
badge on each video showing the current speed.

## Shortcuts (defaults; stored in GM storage keys `k_slower` etc.)
| Key | Action |
|---|---|
| S | slow down 0.25x |
| D | speed up 0.25x |
| R | reset to 1.0x |
| Z | rewind 5s |
| X | advance 5s |

Keys are ignored while typing in an input/textarea/contenteditable.

## Overlay
A tiny "1.00x" badge sits top-left of each video; click it to cycle
1 -> 1.5 -> 2 -> 2.5 -> 1. Hide it with the "Overlay badge" menu command if you prefer keys only.

## Notes
- Applies to the video the mouse is over, else the largest playing video.
- Persists last chosen speed per session (GM storage).
- Local only; no network.

## Run and test

No build step. Check syntax with `node --check video-speed-controller.user.js`.
Then test by hand on a page with a video (press D, expect `1.25x`).

## Configuration

GM storage values: `rate` (last speed), `overlay` (badge on/off),
`k_slower`, `k_faster`, `k_reset`, `k_rewind`, `k_advance` (key bindings).

## Project layout

- `video-speed-controller.user.js`: the whole script.
- `okf/`: knowledge bundle ([index](okf/index.md)).
- `LICENSE`: MIT.

## License
MIT.
