# Selecting association source from a class diagram

[UmpleOnline PR #155](https://github.com/umple/umpleonline/pull/155)

## What was done

Updated diagram edge selection to locate association and inheritance statements in either endpoint class, including compact declarations such as `1--*Y;`.

## What improved

Selection ends at the statement’s semicolon. The lookup skips comments and quoted text, so a similar-looking fragment inside a method does not capture the selection.

## Impact

Clicking a supported edge takes the reader directly to the declaration that defines it. Adjacent attributes stay outside the selection, even when they share a line with the association.

## Screenshots

![The regression test checks that the X-to-Y edge selects the declaration inside X despite matching text elsewhere.](regression.png)

The regression test checks that the X-to-Y edge selects the declaration inside X despite matching text elsewhere.
