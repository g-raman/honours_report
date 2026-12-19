# Opening legacy models and shared source links

[UmpleOnline PR #144](https://github.com/umple/umpleonline/pull/144)

## What was done

Added import of legacy model.ump saves, their companion tabs, and saved layout data. Added URL loading for saved models, examples, inline text, and public source files.

## What improved

An explicit link takes precedence over a stale browser session. The editor keeps the source URL while editing and switches to a saved-model URL when the user shares it.

## Impact

Users can reopen multi-file work without copying each file into a new session. A reviewer verified legacy model discovery, editing, reopening, and Java generation locally.

## Screenshots

![The browser test opens a legacy model link and checks that switching tabs reveals the companion file.](regression.png)

The browser test opens a legacy model link and checks that switching tabs reveals the companion file.
