# Editing and filtering association classes

[Umple PR #2596](https://github.com/umple/umple/pull/2596)

## What was done

Selecting a junction while adding an association now targets its model class. The editor also removes its click listeners when the edit finishes.

## What improved

Role names appear along the connecting lines with room for long labels. Multiplicities stay at the participant ends. Filtering hides the junction and dashed line when every participant is hidden.

## Impact

Users can connect an association directly to Enrollment through its junction. In a filtered view, they can still see the ordinary Enrollment–Extra association without a dangling junction.

## Screenshots

![Filtered diagram retaining Enrollment and Extra and their ordinary association](filtered.png)
