# Deleting a class without damaging similarly named classes

[Umple PR #2608](https://github.com/umple/umple/pull/2608), for issue [#2605](https://github.com/umple/umple/issues/2605)

## What was done

In `Action.deleteClass` (`umpleonline/scripts/umple_action.js`), the generalization pattern now matches the whole `isA <class>;` statement, and the association patterns require a word boundary before the class name. The PR also removed an off-by-one that deleted an extra character after each match. A new browser regression page, `umpleonline/testsuite/javascript/delete_class_menu.html`, drives the real right-click menu.

## What improved

Deleting `Card` from a Graphviz class diagram no longer turns `isA CardSet;` into `et;`. It also no longer removes associations to `PlayingCard` or associations with the role name `topCard`.

## Impact

In the OhHellWhist example, deleting `Card` now leaves `NotDealtCardSet` and `Trick` as subclasses of `CardSet`. Before the fix, both classes silently lost their superclass and gained a stray `et` attribute.

## Screenshots

![Right-click menu on Card with Delete Class](menu.png)

The Graphviz class menu for `Card` in the OhHellWhist example, in a local build from 29 September 2026.

![September build after deleting Card, with isA CardSet; turned into et;](before.png)

Before: lines 15 and 22 became `et;`, and the diagram shows `NotDealtCardSet` and `Trick` detached from `CardSet` with an `et` attribute.

![try.umple.org after deleting Card, with isA CardSet; kept](after.png)

After, live on `try.umple.org`: both `isA CardSet;` lines remain, and the subclasses stay attached to `CardSet`.
