# Keyboard

This mixin adds keyboard handling functionality. The arrow keys can be used to navigate the focus across cells and rows, providing accessibility and ease of use.  The page up and page down keys may also be used for faster navigation, traversing the number of rows specified in the `pageSkip` property of the instance. When used with grids, this mixin references the `cellNavigation` property of the grid instance, to determine whether keyboard navigation and focus should operate at the individual cell level (`true`, the default) or at the row level (`false`).

```js
grid = declare([Grid, Keyboard])({
    selectionMode: "single",
});
```

## APIs

The Keyboard mixin supports the following additional methods and properties:

### Property Summary
Property | Description
----------- | -----------
`cellNavigation`| Boolean indicating whether keyboard navigation should occur at the row or cell level.  Defaults to `true` (cell-level) for grids, `false` (row-level) for lists.

### Method Summary
Method | Description
----------- | -----------
`focus([target])`| Focuses the given target cell or row (depending on the value of `cellNavigation`), or on the last focused target if none is provided.
`focusHeader([cell])`| Focuses the header row.  If `cellNavigation` is true, will focus on the given cell, or the last header cell to be focused if none is provided.

## Events

The Keyboard mixin also emits two custom events, `dgrid-cellfocusin` and `dgrid-cellfocusout`, when keyboard navigation occurs.  Both events bubble, and include the following properties:

* `grid`: The instance in which the event occurred
* `row` or `cell` (depending on value of `cellNavigation` instance property): A row or cell object representing the target of the event
* `parentType`: If the event was triggered by user interaction, this property indicates what type of event originally triggered the event