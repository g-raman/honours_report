# Showing association classes in diagrams

[Umple PR #2581](https://github.com/umple/umple/pull/2581)

## What was done

The parser now identifies the participating association ends. The GraphViz generator draws a junction between the participants and attaches the association class with a dashed line.

## What improved

The UmpleOnline diagram and SVG export preserve role names and multiplicities at the participant ends. Regression tests cover reflexive associations, named roles, and associations with more than two participants.

## Impact

In the Ticket example, readers can now see that Ticket describes the relationship between Performance and TicketHolder. Previously, the two lines looked like independent associations.

## Screenshots

![Before the change, Ticket has two ordinary associations](before.png)

![After the change, Ticket attaches to the participant junction](after.png)
