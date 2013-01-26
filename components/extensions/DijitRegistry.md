# DijitRegistry

The DijitRegistry extension adds a couple of considerations for working with Dijit, particularly useful when a dgrid instance is to live inside of a Dijit layout widget.  Its primary purpose is to add dgrid instances to the Dijit registry, as well as provide a couple of methods which Dijit will generally expect to exist.

```js
require([
	"dojo/_base/declare", "dgrid/OnDemandGrid", "dgrid/extensions/DijitRegistry"
], function(declare, Grid, ColumnResizer){
	var gridCols = {
		col1: "Column 1",
		col2: {name: "Column 2", sortable: false},
		col3: "Column 3",
		col4: "Column 4"
	},
	CustomGrid = declare([Grid, DijitRegistry]),
	gridLeft = new CustomGrid({
		id: "gridLeft",
		store: testStore,
		columns: gridCols,
		selectionMode: "single"
	});
});
```

## Usage

See [[Working with Widgets]] for more information.