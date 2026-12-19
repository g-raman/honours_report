# Replacing broken manual links in compiler messages

[Umple PR #2530](https://github.com/umple/umple/pull/2530), for issue [#2218](https://github.com/umple/umple/issues/2218)

## What was done

Changed the manual links of six compiler messages (E1510, W1514, E3607, W7001, W7002 and W7003) in `cruise.umple/src/en.error` to point at the manual's `PageBeingDeveloped.html` page.

## What improved

Five of the old links led to manual pages that did not exist. These messages now link to a page explaining that their documentation is still being written.

## Impact

A user who follows the "More information" link on one of these messages in UmpleOnline, such as warning W7002 for the distributable class in the issue, now reaches a real manual page instead of a missing one. W7002 later received its own manual page in [PR #2562](https://github.com/umple/umple/pull/2562).

## Screenshots

![Live UmpleOnline showing warning 1510 with its More information link outlined](warning.png)

Live capture from `try.umple.org`: warning 1510 for a missing `use` file, with the "More information (1510)" link outlined in red.

![The Page Being Developed manual page that the link opens](after.png)

The page the link now opens. There is no before screenshot: the warning looks the same, and its old link, `E1510UseFileMissing.html`, returns 404.
