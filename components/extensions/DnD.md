# DnD

The DnD extension can be used to add row drag'n'drop functionality.

```js
require([
	"dgrid/OnDemandGrid", "dgrid/Selection", "dgrid/extensions/DnD", "dojo/dnd/Source", "dojo/_base/declare"
], function(Grid, Selection, DnD, DnDSource, declare){
	var DnDGrid = declare([Grid, Selection, DnD, Keyboard]);
	var grid = new DnDGrid({
		store: someStore,
		columns: [
			{label:"Name", field:"name", sortable: false}
		]
	}, "grid");
	// set up other targets
	var anotherTargetDiv = byId("another-target");
	var target = new DnDSource(anotherTargetDiv, {accept:["dgrid-row"], isSource:false});
	target.onDrop = function(source, nodes){
		// do something
	};
});
```

## Requirements

The DnD extension assumes usage of a store-backed component, most commonly an OnDemandGrid instance. The store should be order-aware, supporting the `options.before` parameter on `add()` and `put()` calls to properly respond to DnD operations. Additionally, if the store supports a `copy` method, it will be called for DnD copy operations within the same list/grid (since a `put` would normally relocate the item).

## API

The DnD extension exposes the following properties, which can be specified in the arguments object passed to the constructor:
### Property Summary
Property | Description
----------- | -----------
`dndSourceType`| String specifying the type of DnD items to host and accept. Defaults to `dgrid-row`.
`dndParams`| Object to be passed as the second argument to the DnD Source constructor.  Note that the `accept` DnD parameter is set to match `dndSourceType` by default, but this may be overridden.
`dndConstructor`| Constructor from which to instantiate the DnD Source for the grid.  This defaults to the `GridSource` constructor defined and exposed by the DnD module itself.  It is recommended to only override this value with a constructor which extends `GridSource`.

## Touch Support

As of Dojo 1.8, the `dojo/dnd` package supports interaction via touch events. However, since touch events are also used to control scrolling of dgrid components on touch devices, a conflict ensues and TouchScroll wins by default. There are generally two ways to resolve this conflict:

* Increase `touchesToScroll` to 2 on the instance, to require that two fingers
  be used to scroll it.
* Set up DnD handles somewhere in the grid, and instruct the DnD source to
  only drag by handles by passing `withHandles: true` in `dndParams`.

Examples of both of these solutions can be found in `test/extensions/DnD_touch.html`.