---
type: Reference
description: Commands to install and check the userscript.
tags: [userscript, commands]
generated: {by: claude-code, at: 2026-12-07}
---
# Commands

There is no package.json, build or test suite.

## Syntax check

```sh
node --check video-speed-controller.user.js && echo OK
```

Healthy output (verified 2026-12-07):

```text
OK
```

## Install

Open the raw URL in Tampermonkey, Violentmonkey or ScriptCat:
`https://raw.githubusercontent.com/chirag127/video-speed-controller-userscript/main/video-speed-controller.user.js`.
Updates come through `@updateURL`.

## Manual test

Open any page with an HTML5 video. Press D. The badge shows `1.25x`. Press R. It shows `1.00x`.
