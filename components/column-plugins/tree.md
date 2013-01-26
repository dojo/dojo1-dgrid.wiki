# tree

The tree plugin enables expansion of rows to display children. 

```js
require([
	"dgrid/OnDemandGrid","dgrid/tree","dgrid/editor", "dgrid/Keyboard", "dgrid/Selection", "dojo/_base/declare"
], function(Grid, tree, editor, Keyboard, Selection){
	var StandardGrid = declare([Grid, Keyboard, Selection]);
	var treeGrid = new StandardGrid({
		store: someStore,
		columns: [
			tree({label: "Name", field:"name", sortable: false}),
			editor({label: "Visited", field: "bool", sortable: false}, "checkbox"),
			{label:"Type", field:"type", sortable: false},
			{label:"Population", field:"population"},
			{label:"Timezone", field:"timezone"}
		]
	}, "treeGrid");
});
```

## Usage

The tree plugin expects to operate on a store-backed grid such as an OnDemandGrid, whose store is expected to provide a `getChildren(object, options)` method to return the children for each object.  Note that for best results, `getChildren` should return results with an `observe` function as well (like `query`), so that changes to children can also be reflected as they occur.

The store may also (optionally) provide a `mayHaveChildren(object)` method which returns a boolean indicating whether or not the row can be expanded.

## Additional Column Definition Properties

The tree plugin recognizes the following additional properties on the column definition object:

Property | Description
----------- | -----------
`shouldExpand(row, level, previouslyExpanded)`| an optional function which returns a boolean indicating whether the given row should be expanded when rendered.  The default implementation simply returns the value of `previouslyExpanded`, which denotes whether the row in question was previously expanded before being re-rendered.
`renderExpando()`| an optional function which can be overridden to customize the logic for rendering the expando icon beside each tree cell's content.
`indentWidth`| the number of pixels to indent each nested level of children; the default is `9`.
`collapseOnRefresh`| a boolean indicating whether to collapse all parents (essentially "forgetting" expanded state) whenever the grid is refreshed; the default is `false`.
`allowDuplicates`| If this is set to `true`, a single object (and single id) can be used in multiple places in a tree structure. However, enabling this means that `grid.row(id)` will only return top-level objects (since it can't disambiguate other levels). The default is `false`.

## Additional Grid APIs

When the tree plugin is applied to a column, the parent grid is augmented with an `expand(row, expand)` method, which can be used to programmatically expand or collapse a row, given a row object (from `grid.row(target)`) or a `dgrid-row` element.  The optional second parameter specifies whether the row should be expanded (`true`) or collapsed (`false`); if unspecified, the method toggles the current expanded state of the row.