# Keeping compiler requests out of the shared model folder

[Umple PR #2551](https://github.com/umple/umple/pull/2551), for issue [#2549](https://github.com/umple/umple/issues/2549)

## What was done

`getOrCreateDataHandle()` in `umpleonline/scripts/compiler_config.php` now accepts a `filename` only when its directory is a model directory (`tmp…`, a saved `yymmdd…` model, or a task). Any other filename gets an HTTP 400 response. A missing or empty filename, or one whose directory has been cleaned up, uses a new temporary directory. Loads and the tab-save lock file in `compiler.php` also stay inside the model directory. The PR added the `compiler_filename_test_spec.rb` browser spec.

## What improved

A bare filename such as `model.ump` made `dirname()` return `.`, so the request compiled in the `ump/` folder that all users share. Callers no longer share that folder. Java and Python generation no longer fail with error 9200 (Permission denied), and a response can no longer contain classes generated for another caller.

## Impact

Clients of the compiler API, such as the Umple skills, each get their own working directory. Clients that send `filename=model.ump` now receive a 400 response and should omit the filename. The UmpleOnline page always sends a model directory, so it is unaffected.

## Screenshots

![September build answering filename=model.ump with HTTP 200 and a zip link in the shared ump folder](before.png)

Before: a local build from 29 September 2026 accepts `filename=model.ump` and puts its output in `/ump/./`, the folder shared by all users. The grey label shows the request. The generated Java comes from the compiler service shared by the local servers.

![try.umple.org rejecting filename=model.ump with HTTP 400](after.png)

After, live on `try.umple.org`: the same request gets HTTP 400 and asks for a model directory or no filename.
