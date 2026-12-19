# Splitting umple_action.js by feature

[Umple PR #2610](https://github.com/umple/umple/pull/2610), for issue [#2356](https://github.com/umple/umple/issues/2356)

## What was done

Split the 7,817-line `umpleonline/scripts/umple_action.js` into 22 feature files under `scripts/core`, `loading`, `tasks`, `editor`, `diagram`, `graphviz` and `codegen`. The PR also moved `umple_action_diagram.js` and `umple_action_gvdiagram.js` into `diagram/` and `graphviz/`. Each new file was created with `git mv` in its own branch, and the branches were combined in one octopus merge so that `git blame` still shows each line's original history. The four script lists (`_load.js`, `allumple-minifyscript`, `build.umple.xml` and `build.gradle`) were updated, and `script_lists_test.php` checks that they stay in sync and load `core` first.

## What improved

The largest file split out of `umple_action.js` is 945 lines, and each file covers one feature, such as the Graphviz class menu or code generation.

## Impact

UmpleOnline behaves as before. Developers changing one feature now edit a small file, which makes changes easier to review and reduces merge conflicts between contributors.

## Screenshots

![GitHub listing of umpleonline/scripts on master with the seven new feature folders outlined](after.png)

The seven feature folders created by the split, outlined in red in `umpleonline/scripts` on master. There is no before screenshot, because UmpleOnline looks the same before and after.
