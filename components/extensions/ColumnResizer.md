# ColumnResizer

The ColumnResizer extension can be used to add column resizing functionality (accessible via mouse or touch drag).

```js
require([
	"dojo/_base/declare", "dgrid/OnDemandGrid", "dgrid/extensions/ColumnResizer"
], function(declare, Grid, ColumnResizer){
	var columns = {
		col1: {
			label: "Column1",
			resizable: false
		},
		col2: "Column 2"
	};
	...
});
```

## Additional Column Definition Properties

The ColumnResizer extension adds support for the following column definition properties:

Property | Description
----------- | -----------
`resizable` | If `false`, prevents a given column from being resized; default is `true`.
`width` | Specifies an initial width for the column.  This is offered as a convenience for dynamically restoring persisted column widths; in most cases, column styling should still be done separately via CSS.

## Events

The ColumnResizer extension will emit a`dgrid-columnresize` event when a column is resized; may be canceled to prevent the indicated resize from occurring.  Includes the following properties:

* `grid`: The Grid instance in which this event occurred
* `columnId`: The ID of the resized column, which can be used to retrieve the column from `grid.columns`
* `width`: The new width of the column
* `parentType`: If the event was triggered by user interaction, this property indicates what type of event originally triggered the event