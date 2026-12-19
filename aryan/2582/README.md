# Keeping temporary UmpleOnline models out of search engines

[Umple PR #2582](https://github.com/umple/umple/pull/2582)

## What was done

Updated `umpleonline/umple.php` to emit `<meta name="robots" content="noindex" />` whenever the requested `model` parameter starts with `tmp`, and added an HTTP regression test in `umpleonline/testsuite/php/version_control_http_test.php`.

## What improved

Checking the request parameter rather than the internal data handle ensures that shared temporary model URLs (`umple.php?model=tmp...`) carry the `noindex` directive while fresh home page visits, examples, and saved bookmarks remain indexable by search engines.

## Impact

On live `try.umple.org`, loading a temporary model URL now includes `<meta name="robots" content="noindex" />` in the document `<head>`, preventing crawlers from indexing scratch models shared by users without affecting bookmarked or example pages.

## Screenshots

![Live HTML head comparison on try.umple.org showing robots noindex on a temporary model URL and absent on default and bookmarked pages](noindex.png)

Comparison of live `<head>` HTML served by `try.umple.org/umpleonline/umple.php` for a `?model=tmp...` URL versus the default and bookmarked pages.
