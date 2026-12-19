# Documenting warning W7002 in the user manual

[Umple PR #2562](https://github.com/umple/umple/pull/2562)

## What was done

Added the user manual page `build/reference/9702DistributedAssociationToNonDistributed.txt` with two manual examples (`W7002DistributedAssociationToNon-DistributedClass1.ump` and `2.ump`), updated `cruise.umple/src/en.error` to link warning `7002` to the new page, and updated `build/python_corpus_manifest.json`.

## What improved

Warning `7002` no longer points to the `PageBeingDeveloped.html` placeholder. The new page explains why a navigable association from a `distributable` class to a non-distributable class triggers the warning and demonstrates how to resolve it.

## Impact

On the live Umple user manual (`manual.umple.org`), users who encounter W7002 can follow the compiler warning link straight to an explanation and runnable before-and-after examples in UmpleOnline.

## Screenshots

![User manual page for W7002 Distributed Association To Non-Distributed Class](manual-page.png)

Screenshot of the W7002 manual page reproduced from the PR description (live on `manual.umple.org/?W7002DistributedAssociationToNon-DistributedClass.html`).
