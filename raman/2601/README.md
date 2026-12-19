# Generating Java for specialized association roles

[Umple PR #2601](https://github.com/umple/umple/pull/2601)

## What was done

Fixed Java generation for the case where Vehicle can have many wheels and Unicycle narrows that role to at most one. Generated methods use the inherited collection names and existing setters.

## What improved

Replacing a wheel updates both ends of the association. An empty optional getter returns null, and deletion clears inherited collections. Three runtime regression tests exercise these operations with default and explicit role names.

## Impact

The reported model now compiles with javac, and its wheel can be reassigned or cleared without leaving stale links. This resolves the reported lifecycle case within the broader specialization issue.

## Screenshots

![Generated Java before and after the setter fix](setter.png)

Screenshot of the generated-code excerpts reproduced from the PR description.
