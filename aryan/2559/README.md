# Removing dead example menus that logged PHP warnings

[Umple PR #2559](https://github.com/umple/umple/pull/2559)

## What was done

Deleted a 50-line HTML-commented block in `umpleonline/umple.php` for removed example menus 6–8 (`itemLoadExamples6` through `itemLoadExamples8`).

## What improved

Because PHP executes inside HTML comments, every UmpleOnline page load had still been calling `file_get_contents()` on three missing files (`generatedExtraExample1Options{EL,MP,QZ}.html`). Removing the dead block eliminates those three server-side PHP warnings per request while leaving the active example menus unchanged.

## Impact

Production UmpleOnline page loads no longer trigger missing-file warnings in the PHP error log on every visit, and users see no change in the rendered Examples menu.

## Screenshots

![Before and after code excerpt from umpleonline/umple.php showing the removed commented-out PHP block](dead-menus.png)

Code excerpt reproduced from the PR diff showing the three `file_get_contents()` calls removed from `umpleonline/umple.php`.
