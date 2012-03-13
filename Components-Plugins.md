# Column Plugins

Column plugin modules define plugins designed for individual columns of a grid.
Each of these modules returns a function (*not* a constructor); the function is
designed to be passed a column definition object (and possibly other arguments),
yielding a (modified) column definition object.

For example, to create a column structure where the first column has a
tree expander and the second column has a checkbox editor, we could do this:

    require(["dgrid/OnDemandGrid", "dgrid/Tree", "dgrid/Editor"],
    function(Grid, Tree, Editor){
        var grid = new Grid({
            store: myHierarchicalStore, // a Dojo object store
            columns: [
                // first column will have a tree expander:
                Tree({label: "Name", field: "name"}),
                // second column will render with a checkbox: 
                Editor({label: "A CheckBox", field: "bool"}, "checkbox"),
                // just a normal column:
                {label: "Type", field: "type"},
                ...
            ]
        }, "grid");
    });

A synopsis of currently available column plugins follows.

## Editor

The Editor plugin provides the ability to render editor controls within cells
for a column.  When used in conjunction with a store-backed grid such as an
OnDemandGrid, edited fields are directly correlated with the dirty state of the grid;
changes can then be saved back to the store based on edits performed in the grid.

The Editor plugin recognizes the following additional properties on the column
definition object:

* `editor`: Either a string or a Dijit widget constructor, specifying what type
  of standard HTML input or widget to use, respectively.
* `editOn`: A string containing the event (or multiple events, comma-separated)
  upon which the editor should activate.  If unspecified, editors are always
  displayed in this column's cells.
* `editorArgs`: An object containing input attributes or widget arguments.  For
  HTML inputs, the object will have its key/value pairs applied as node attributes
  via `put-selector`; for widgets, the object will be passed to the widget constructor.
* `autoSave`: If `true`, the grid's `save` method will be called as soon as a
  change is detected in an editor in this column.  Defaults to `false`.
* `dismissOnEnter`: By default, pressing enter will store the current
  value in the grid's dirty data hash.  This can be undesirable particularly for
  textarea editors; setting this property to `false` will disable the behavior.

For convenience, the `editor` and `editOn` properties may also be specified as
the second and third arguments to the `Editor` column plugin function.
For example, both of the following would result in an Editor which presents a
text field when a cell in the column is double-clicked:

    // long version, everything in column def object
    Editor({
        editor: "text",
        editOn: "dblclick",
        /* rest of column definition here... */
    })
    
    // shorthand version, editor and editOn as arguments
    Editor({ /* rest of column definition here... */ }, "text", "dblclick")

For examples of Editor in use, see the various `Editor` test pages,
as well as the `GridFromHtml_Editors` test page for declarative examples.

### Recommendations for the editOn property

If attempting to trigger an Editor on focus (to accommodate
keyboard and mouse), it is highly recommended to use dgrid's custom event,
`dgrid-cellfocusin` instead of `focus`, to avoid confusion of events.  Note
that this requires also mixing the Keyboard module into the Grid constructor.

If touch input is a concern for activating Editors, the easiest solution is to
use the `click` event, which browsers on touch devices tend to normalize to
fire on taps as well.  If a different event is desired for desktop browsers,
it is possible to do something like the following:

    require(
        ["dgrid/OnDemandGrid", "dgrid/Editor", "dojo/has" /*, ... */],
        function(Grid, Editor, has /*, ... */){
            var columns = [
                /* ... more columns here ... */
                Editor({ name: "name", label: "Editable Name" }, "text",
                    has("touch") ? "click" : "dblclick")
            ];
            /* ... create grid here ... */
        }
    );

There are also a couple of useful simple gesture implementations available in the
`util/touch` module, namely `tap` and `dbltap`.

## Tree

The Tree plugin enables expansion of rows to display children.
It expects to operate on a store-backed grid such as an OnDemandGrid, whose
store is expected to provide a `getChildren(object, options)` method to return
the children for each object.  Note that for best results, `getChildren` should
return results with an `observe` function as well, so that changes to children
can also be reflected as they occur.

The store may also (optionally) provide a `mayHaveChildren(object)` method
which returns a boolean indicating whether or not the row can be expanded.

When the tree plugin is applied to a column, the parent grid is augmented with
an `expand(row, expand)` method, which can be used to programmatically expand or
collapse a row, given a row object (from `grid.row(target)`) or a `dgrid-row`
element.  The optional second parameter specifies whether the row should be
expanded (`true`) or collapsed (`false`); if unspecified, the method toggles
the current expanded state of the row.

## Selector

Used in conjunction with the Selection mixin, the Selector plugin dedicates a
column to the purpose of rendering a selector component, providing alternate
means for selecting and deselecting rows in a grid.

The Selector plugin supports the following additional column definition property:

* `selectorType`: Specifies the type of selector component to use.  Defaults to
  `checkbox`, but `radio` may also be specified, as a more appropriate choice for
  grids in `single` selection mode.

Alternatively, `selectorType` may be specified as the second argument to
the Selector function instead of including it within the column definition.

Note that a Selector column can be used to allow selection even in a grid where
`selectionMode` is set to `none`, in which case the controls in the Selector
column will be the only means by which a user may select or deselect rows.

Also note that selector inputs will be disabled for rows for which `allowSelect`
returns `false`.
