# Hiding editing menus in read-only Graphviz diagrams

[Umple PR #2583](https://github.com/umple/umple/pull/2583)

## What was done

Guarded Graphviz diagram context menus and manual drag handlers against `Page.readOnly` in `umpleonline/scripts/umple_action.js` and `umpleonline/scripts/umple_action_gvdiagram.js`, and added two Capybara specs in `umpleonline/testsuite/spec/page_load_test_spec.rb`.

## What improved

In read-only mode, the Graphviz class context menu keeps only view-only actions (*Focus on this class* and *Do not show this class*) and omits all six model-editing items. State, transition, attribute, and association menus, empty state-table cell clicks, and class dragging in `gvmanual` mode are all suppressed while editable mode retains every action.

## Impact

On live `try.umple.org`, opening a Graphviz diagram with `&readOnly` prevents right-click menus or drags from mutating the model while still allowing readers to focus on or hide classes for exploration.

## Screenshots

![Editable Graphviz class diagram context menu showing all eight items including editing actions](editable-menu.png)

Live capture on `try.umple.org/umpleonline/` in editable mode (`?example=OhHellWhist&diagramtype=GvClass`), showing all six editing items alongside the two view options.

![Read-only Graphviz class diagram context menu showing only Focus on this class and Do not show this class](readonly-menu.png)

Live capture on `try.umple.org/umpleonline/` in read-only mode (`?example=OhHellWhist&readOnly&diagramtype=GvClass`), showing only the two non-editing view options.
