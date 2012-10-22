# Column Plugins

Column plugin modules define plugins designed for individual columns of a grid.
Each of these modules returns a function (*not* a constructor); the function is
designed to be passed a column definition object (and possibly other arguments),
yielding a (modified) column definition object.

For example, to create a column structure where the first column has a
tree expander and the second column has a checkbox editor, we could do this:

```js
require(["dgrid/OnDemandGrid", "dgrid/tree", "dgrid/editor"],
function(Grid, tree, editor){
    var grid = new Grid({
        store: myHierarchicalStore, // a Dojo object store
        columns: [
            // first column will have a tree expander:
            tree({label: "Name", field: "name"}),
            // second column will render with a checkbox: 
            editor({label: "A CheckBox", field: "bool"}, "checkbox"),
            // just a normal column:
            {label: "Type", field: "type"},
            ...
        ]
    }, "grid");
});
```

A synopsis of currently available column plugins follows.

## editor

The editor plugin provides the ability to render editor controls within cells
for a column.  When used in conjunction with a store-backed grid such as an
OnDemandGrid, edited fields are directly correlated with the dirty state of the grid;
changes can then be saved back to the store based on edits performed in the grid.

For examples of editor in use, see the various `editor` test pages,
as well as the `GridFromHtml_editors` test page for declarative examples.

### Additional Column Definition Properties

The editor plugin recognizes the following additional properties on the column
definition object:

* `editor`: One of the following:
    * a string specifying a type of standard HTML input to create
    * a Dijit widget constructor to instantiate
* `editOn`: A string containing the event (or multiple events, comma-separated)
  upon which the editor should activate.  If unspecified, editors are always
  displayed in this column's cells.
* `editorArgs`: An object containing input attributes or widget arguments.  For
  HTML inputs, the object will have its key/value pairs applied as node attributes
  via `put-selector`; for widgets, the object will be passed to the widget constructor.
* `autoSave`: If `true`, the grid's `save` method will be called as soon as a
  change is detected in an editor in this column.  Defaults to `false`.
    * Note: if an error is encountered as a result of a store operation triggered
      by `autoSave`, a `dgrid-error` event will be emitted.
* `dismissOnEnter`: By default, pressing enter will store the current
  value in the grid's dirty data hash.  This can be undesirable particularly for
  textarea editors; setting this property to `false` will disable the behavior.

For convenience, the `editor` and `editOn` properties may also be specified as
the second and third arguments to the `editor` function.
For example, both of the following would result in an editor which presents a
text field when a cell in the column is double-clicked:

```js
// long version, everything in column def object
editor({
    editor: "text",
    editOn: "dblclick",
    /* rest of column definition here... */
})

// shorthand version, editor and editOn as arguments
editor({ /* rest of column definition here... */ }, "text", "dblclick")
```

### Additional Grid APIs

When the editor plugin is applied to one or more columns, the parent grid is
augmented with an `edit(cell)` method, which will activate/focus the specified
cell (which can be a cell object from `grid.cell()`, or a DOM node or event
resolvable to one).

### Events

The editor plugin emits one custom event, `dgrid-datachange`, generally whenever
an editor field loses focus after its value is changed.  This event includes
the following properties:

* `grid`: The Grid instance in which the edit occurred
* `cell`: The `cell` object to which the edit applied, as reported by the
  `grid.cell` method
* `oldValue`: The value before the edit occurred
* `value`: The value after the edit occurred

This event bubbles and is cancelable; if the event is canceled, the modification
will be reverted.

### Recommendations for the editOn property

If attempting to trigger an editor on focus (to accommodate
keyboard and mouse), it is highly recommended to use dgrid's custom event,
`dgrid-cellfocusin` instead of `focus`, to avoid confusion of events.  Note
that this requires also mixing the Keyboard module into the Grid constructor.

If touch input is a concern for activating editors, the easiest solution is to
use the `click` event, which browsers on touch devices tend to normalize to
fire on taps as well.  If a different event is desired for desktop browsers,
it is possible to do something like the following:

```js
require(
    ["dgrid/OnDemandGrid", "dgrid/editor", "dojo/has" /*, ... */],
    function(Grid, editor, has /*, ... */){
        var columns = [
            /* ... more columns here ... */
            editor({ name: "name", label: "Editable Name" }, "text",
                has("touch") ? "click" : "dblclick")
        ];
        /* ... create grid here ... */
    }
);
```

There are also a couple of useful simple gesture implementations available in the
`util/touch` module, namely `tap` and `dbltap`.

## tree

The tree plugin enables expansion of rows to display children.
It expects to operate on a store-backed grid such as an OnDemandGrid, whose
store is expected to provide a `getChildren(object, options)` method to return
the children for each object.  Note that for best results, `getChildren` should
return results with an `observe` function as well (like `query`), so that
changes to children can also be reflected as they occur.

The store may also (optionally) provide a `mayHaveChildren(object)` method
which returns a boolean indicating whether or not the row can be expanded.

### Additional Column Definition Properties

The tree plugin recognizes the following additional properties on the column
definition object:

* `shouldExpand(row, level, previouslyExpanded)`: an optional function which
  returns a boolean indicating whether the given row should be expanded when
  rendered.  The default implementation simply returns the value of
  `previouslyExpanded`, which denotes whether the row in question was previously
  expanded before being re-rendered.
* `renderExpando()`: an optional function which can be overridden to customize
  the logic for rendering the expando icon beside each tree cell's content.
* `indentWidth`: the number of pixels to indent each nested level of children;
  the default is `9`.
* `collapseOnRefresh`: a boolean indicating whether to collapse all parents
  (essentially "forgetting" expanded state) whenever the grid is refreshed;
  the default is `false`.
* `allowDuplicates`: If this is set to `true`, a single object (and single id)
  can be used in multiple places in a tree structure. However, enabling this
  means that `grid.row(id)` will only return top-level objects (since it can't
  disambiguate other levels). The default is `false`.

### Additional Grid APIs

When the tree plugin is applied to a column, the parent grid is augmented with
an `expand(row, expand)` method, which can be used to programmatically expand or
collapse a row, given a row object (from `grid.row(target)`) or a `dgrid-row`
element.  The optional second parameter specifies whether the row should be
expanded (`true`) or collapsed (`false`); if unspecified, the method toggles
the current expanded state of the row.

## selector

Used in conjunction with the Selection mixin, the selector plugin dedicates a
column to the purpose of rendering a selector component, providing alternate
means for selecting and deselecting rows in a grid.

Note that a selector column can be used to allow selection even in a grid where
`selectionMode` is set to `none`, in which case the controls in the selector
column will be the only means by which a user may select or deselect rows.

Also note that selector inputs will be disabled for rows for which `allowSelect`
returns `false`.

### Additional Column Definition Properties

The selector plugin supports the following additional column definition property:

* `selectorType`: Specifies the type of selector component to use.  Defaults to
  `checkbox`, but `radio` may also be specified, as a more appropriate choice for
  grids in `single` selection mode.

Alternatively, `selectorType` may be specified as the second argument to
the `selector` function instead of including it within the column definition.
