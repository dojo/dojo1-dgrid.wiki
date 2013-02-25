# Keyboard

This mixin adds keyboard handling functionality. The arrow keys can be used to
navigate the focus across cells and rows, providing accessibility and ease of
use. The page up and page down keys may also be used for faster navigation,
traversing the number of rows specified in the `pageSkip` property of the
instance. When used with grids, this mixin references the `cellNavigation`
property of the grid instance, to determine whether keyboard navigation and
focus should operate at the individual cell level (`true`, the default) or at
the row level (`false`).

```js
require([
    "dojo/_base/declare", "dgrid/OnDemandGrid", "dgrid/Keyboard"
], function(declare, OnDemandGrid, Keyboard){
    var grid = declare([OnDemandGrid, Keyboard])({
        pageSkip: 20,
        cellNavigation: false
    }, "grid");
});
```

## APIs

The Keyboard mixin supports the following additional instance properties and methods.

### Property Summary

Property | Description
-------- | -----------
`cellNavigation` | Boolean indicating whether keyboard navigation should occur at the row or cell level.  Defaults to `true` (cell-level) for grids, `false` (row-level) for lists.
`pageSkip` | Number indicating how many rows to navigate when page up or page down is pressed.  Defaults to `10`.
`keyMap` | Object hash mapping key codes to callbacks to be executed when the respective keys are pressed within the body of the grid.  This is typically augmented by calling `addKeyHandler`, but it can also be completely overridden by passing an object hash to the constructor (or otherwise creating one before `Keyboard#postMixInProperties` executes).  The default `keyMap` is exposed via `Keyboard.defaultKeyMap`.
`headerKeyMap` | Object hash mapping key codes to callbacks to be executed when the respective keys are pressed within the header of the grid.  This is typically augmented by calling `addKeyHandler`, but it can also be completely overridden by passing an object hash to the constructor (or otherwise creating one before `Keyboard#postMixInProperties` executes).  The default `headerKeyMap` is exposed via `Keyboard.defaultHeaderKeyMap`.

### Method Summary

Method | Description
------ | -----------
`addKeyHandler(key, callback, isHeader)` | Registers the given callback to be executed when the indicated key code is pressed.  By default the handler is registered for keypresses within the body of the grid; if `isHeader` is true, it is registered for header keypresses instead.
`focus([target])` | Focuses the given target cell or row (depending on the value of `cellNavigation`), or on the last focused target if none is provided.
`focusHeader([cell])` | Focuses the header row.  If `cellNavigation` is true, will focus on the given cell, or the last header cell that was focused if none is provided.

**Note:** The `focus` method can be passed any type of argument acceptable to
List's `row` method or Grid's `cell` method (depending on the value of
`cellNavigation`).

## Events

The Keyboard mixin also emits two custom events, `dgrid-cellfocusin` and
`dgrid-cellfocusout`, when keyboard navigation occurs. Both events bubble, and
include the following properties:

* `grid`: The instance in which the event occurred
* `row` or `cell` (depending on value of `cellNavigation` instance property): A row or cell object representing the target of the event
* `parentType`: If the event was triggered by user interaction, this property indicates what type of event originally triggered the event