# Documenting library and URL use statements

[Umple PR #2550](https://github.com/umple/umple/pull/2550)

## What was done

Expanded the Use Statements page in `build/reference/0304UseStatements.txt` to document how to load built-in pattern libraries with the `lib:` prefix and how to load remote `.ump` files from an `https` URL.

## What improved

The manual now lists all three built-in pattern libraries (`AbstractionOccurrence.ump`, `PlayerRole.ump`, and `TransportationPatternA.ump`) with direct links to their documentation pages, and gives a concrete raw GitHub URL example showing the required `.ump` suffix.

## Impact

On the live Umple user manual, modelers can copy working `use lib:` and `use https://` statements directly from the Use Statements page instead of guessing file names or URL rules.

## Screenshots

![Use Statements user manual page documenting built-in lib: libraries and HTTPS URLs](use-statements.png)

Screenshot of the rebuilt Use Statements manual page from the PR description (live on `manual.umple.org/?UseStatements.html`).
