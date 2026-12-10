# video-speed-controller

Video Speed Controller userscript. It controls the playback speed of any HTML5
`<video>` or `<audio>` with keyboard shortcuts and shows a small speed badge on
each video. It replaces the "Video Speed Controller" Chrome extension.

This repo is a child of the `chirag127/userscripts` collection
(`scripts/video-speed-controller`). It is published as
`chirag127/video-speed-controller-userscript`.

## Layout

- `video-speed-controller.user.js`: the whole script (one IIFE, no dependencies).
- `okf/`: knowledge bundle. Start at [okf/index.md](okf/index.md).
- `README.md`: user docs (install, shortcuts, GM storage keys).
- `LICENSE`: MIT.

## Commands

There is no package.json, build, test suite or CI in this repo.

Syntax check (the only offline check):

```sh
node --check video-speed-controller.user.js && echo OK
```

Healthy output:

```text
OK
```

Manual test: install the raw URL in Tampermonkey, Violentmonkey or ScriptCat,
open a page with an HTML5 video, press D (badge shows `1.25x`), then R
(badge shows `1.00x`).

The parent collection runs `pnpm run validate`, `pnpm test`, `pnpm run build`
and `pnpm run lint` over all scripts, including this one's metadata.

## Constraints

- Keep the metadata block valid. Bump `@version` on every behavior change, so
  `@updateURL` delivers the update.
- Keep `@updateURL` and `@downloadURL` pointing at this repo's `main` raw URL.
- No network calls and no new `@grant` without a reason. State lives in GM
  storage (`rate`, `overlay`, `k_slower`, `k_faster`, `k_reset`, `k_rewind`,
  `k_advance`).
- Keep GM calls optional-chained (`GM_getValue?.()`) so the script runs when a
  grant is missing.
- Ignore keys while the user types (input, textarea, select, contenteditable)
  and when Ctrl, Meta or Alt is held.
- No floating launchers or unsolicited panels. The speed badge is the
  requested on-page control; it can be hidden from the userscript menu.
- Commit and push here first, then update the gitlink in the parent collection.
- Commit identity: the GitHub noreply address. This repo is public; never
  commit secrets, private paths or work emails.

## Knowledge

Durable notes (architecture, commands, decisions) live in
[okf/index.md](okf/index.md), OKF v0.3. Update notes in place; Git holds
history.
