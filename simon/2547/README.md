# Restoring earlier versions of a model in UmpleOnline

[Umple PR #2547](https://github.com/umple/umple/pull/2547), for issue [#1923](https://github.com/umple/umple/issues/1923)

## What was done

Added server-side version history to UmpleOnline. `version_history.php` records each save, tab rename and tab deletion as a numbered version, and keeps a backup once there have been at least five changes and two minutes since the previous backup. Old backups are thinned on the schedule proposed in the issue, with a cap of 500. `version_control.php` serves the history, and `umple_version_history.js` adds a **Restore Earlier Version** dialog to the Save & Load menu. The PR also added PHP unit tests, browser tests and user manual sections.

## What improved

Users can preview a kept version, restore it, and undo the restore. A browser tab showing an out-of-date model asks whether to load the latest version. A tab that saves over another tab's changes says so and offers to switch to them.

## Impact

Work deleted by mistake, or overwritten from another browser tab open on the same saved URL, can now be recovered. Previously the server kept only the latest copy of a model, so that work was lost.
