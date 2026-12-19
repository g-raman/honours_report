# Drawing enumeration boxes on class diagrams

[Umple PR #2560](https://github.com/umple/umple/pull/2560)

## What was done

Added a `createEnumerations` hook in `Generator_SuperGvGenerator.ump` and implemented enumeration box rendering in `Generator_CodeGvClassDiagram.ump` along with unit tests in `GvCdGeneratorTest.java`.

## What improved

Graphviz class diagrams now draw a dedicated UML-style box for each `enum` declaration showing its name, `«enum»` stereotype, and literal values. Model-level enums use their name as the Graphviz node ID, while class-level enums use `Owner.Name` so two classes can declare enums with the same simple name without colliding.

## Impact

In live UmpleOnline (`try.umple.org`), models with both top-level and class-nested enumerations now display `Status` and `Level` alongside `Student` and `Course` rather than omitting enums from the class diagram.

## Screenshots

![Before and after comparison showing Status and Level enumeration boxes added beside Student and Course](comparison.png)

Before and after diagram comparison reproduced from the PR description.

![Live UmpleOnline Graphviz class diagram rendering Status and Level enumeration boxes](umpleonline.png)

Live capture from `try.umple.org/umpleonline/` showing model-level (`Status`) and class-level (`Level`) enumerations rendered in Graphviz Class Diagram mode.
