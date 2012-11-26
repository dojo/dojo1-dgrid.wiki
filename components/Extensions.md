# Extensions

Extension modules are simply additional mixins which dwell outside of dgrid's core
feature set.  Extensions live in the `extensions` subdirectory; their tests and
css/image resources also live under respective `test/extensions` and
`css/extensions` subdirectories.

## ColumnReorder

The ColumnReorder extension adds the ability to reorder the columns of a grid
via drag'n'drop operations on column headers.

In the case of more complex grid structures, note that reordering is only
supported between columns within the same subrow or columnset.

### Additional Column Definition Properties

This extension supports an additional `reorderable` property in column definitions;
if explicitly set to `false`, that particular column's header node will not be
treated as a viable DnD item.

### Events

The ColumnReorder extension emits a `dgrid-columnreorder` event whenever the
user triggers a column reorder operation.  This event includes the following
properties:

* `grid`: The grid instance in which the reorder operation took place
* `subRow`: The specific subrow in which the reorder operation took place,
  reflecting the new order
* `column`: The column definition object representing the column which was
  reordered

## ColumnResizer

The ColumnResizer extension can be used to add column resizing functionality
(accessible via mouse or touch drag).

### Additional Column Definition Properties

The ColumnResizer extension adds support for the following column definition properties:

* `resizable`: If `false`, prevents a given column from being resized; default is `true`.
* `width`: Specifies an initial width for the column.  This is offered as a
    convenience for dynamically restoring persisted column widths; in most
    cases, column styling should still be done separately via CSS.

### Events

The ColumnResizer extension will emit the following event:

* `dgrid-columnresize`: Emitted when a column is resized; may be canceled to
    prevent the indicated resize from occurring.  Includes the following properties:
    * `grid`: The Grid instance in which this event occurred
    * `columnId`: The ID of the resized column, which can be used to retrieve the
        column from `grid.columns`
    * `width`: The new width of the column
    * `parentType`: If the event was triggered by user interaction, this property
        indicates what type of event originally triggered the event

## ColumnHider

The ColumnHider extension adds the ability to dynamically hide or show columns
in a grid without the need to fully reset its layout.  Note, however, that
this is only fully supported for cases of simple, single-row column layouts.

This extension adds a menu accessible from the top right corner of the grid
(represented by a "+" mark); it will open on click, presenting checkboxes for
each column in the grid.  These can be checked or unchecked to show or hide
individual columns, respectively.

### Additional Column Definition Properties

The ColumnHider extension adds support for the following column definition properties:

* `hidden`: If `true`, the column in question will be initially hidden, but can
  be shown by opening the menu and checking its box.
* `unhidable`: If `true`, the column in question will not be listed in the
  menu, denying access to toggle its appearance.  This can be particularly
  useful for a selector column which should always be shown, for example.

### Events

The ColumnHider extension will emit the following event:

* `dgrid-columnstatechange`: Emitted when a column is hidden or shown via the
  ColumnHider popup.  Includes the following properties:
    * `grid`: The Grid instance in which this event occurred
    * `column`: The column definition object representing the column that was
      hidden or shown
    * `hidden`: Boolean representing the new state of the column: `true` if
      hidden, `false` if shown

## CompoundColumns

The CompoundColumns extension adds the ability to define a column structure
which includes additional spanning header cells above the actual columns in
the grid.

CompoundColumns works by defining any compound header cells first, then defining
the more granular cells via a `children` property of each column definition
object.  This can be extended to nest any number of levels.

This is most easily demonstrated with an example.  The following `columns` array
would define a structure which presents 4 columns (first name, middle name,
last name, and age), with an additional label cell spanning above first and
middle name, and yet another label cell spanning above all 3 name fields combined:

```js
[
    { label: "Full Name", children: [
        { label: "Given", children: [
            { field: "firstname", label: "First" },
            { field: "middlename", label: "Middle", sortable: false }
        ] },
        { field: "lastname", label: "Last" }
    ] },
    { field: "age", label: "Age" }
]
```

Additionally, the headers on the innermost children can be suppressed by
specifying `showChildHeaders: false` on their immediate parent.

For an example of the CompoundColumns extension in use, see
`dgrid/test/extensions/CompoundColumns.html`.

## Pagination

In contrast to the OnDemandList and OnDemandGrid modules, the Pagination
extension implements classic discrete paging controls.  It displays a certain
number of results at a given time, and provides a footer area with controls
to switch between pages.

**Note:** the Pagination extension should be mixed into List or Grid, **not**
one of the OnDemand constructors, since those contain their own virtual scrolling
logic.  Internally, Pagination inherits from the same \_StoreMixin module
inherited by the OnDemand prototypes for common integration with `dojo/store`.

### Properties

The Pagination extension exposes the following properties, which can be specified
in the arguments object passed to the constructor:

* `rowsPerPage`: Number of items to show on a given page. Default: `10`
* `previousNextArrows`: Whether to show arrows which go to the previous/next
  pages when clicked. Default: `true`
* `firstLastArrows`: Whether to show arrows which jump to the first/last pages
  when clicked. Default: `false`
* `pagingLinks`: If a positive number is specified, renders a sequence of
  page numbers around the current page, and for the first and last pages.  The
  number specified indicates how many "neighbors" of the current page are rendered
  in *each* direction.  If `0` is specified, no page number sequence is rendered.
  Default: `2`
* `pagingTextBox`: Whether to show a textbox in place of the current page
  indicator, to allow immediately jumping to a specific page. Default: `false`
* `pageSizeOptions`: An optional array specifying choices to present for the
  `rowsPerPage` property in a drop-down. If unspecified or empty, no drop-down
  is displayed.

In addition to these properties, the Pagination extension also inherits
properties and members supported by `dgrid/_StoreMixin`; for details,
see the first list under OnDemandList in [[Core Components]].

### Events

Like OnDemandList, the Pagination extension will emit a `dgrid-error` event
for any error which occurs while attempting to query the store in response to
user interaction.

### I18n

The Pagination extension retrieves the strings for various parts of its UI from
resources in `dgrid/extensions/nls`, via the `dojo/i18n!` plugin.  These strings
are stored in an `i18nPagination` property on the grid instance, and can be
overridden if desired.  The optimal point in the lifecycle to override any i18n
strings would be in `postMixInProperties`, or in `buildRendering` *before*
calling `this.inherited(arguments)`.

## DijitRegistry

The DijitRegistry extension adds a couple of considerations for working with
Dijit, particularly useful when a dgrid instance is to live inside of a Dijit
layout widget.  Its primary purpose is to add dgrid instances to the Dijit
registry, as well as provide a couple of methods which Dijit will generally
expect to exist.

See [[Working with Widgets]] for more information.

## DnD

The DnD extension can be used to add row drag'n'drop functionality.

### Requirements

The DnD extension assumes usage of a store-backed component, most commonly an
OnDemandGrid instance.

The store should be order-aware, supporting the `options.before` parameter
on `add()` and `put()` calls to properly respond to DnD operations.

Additionally, if the store supports a `copy` method, it will be called for
DnD copy operations within the same list/grid (since a `put` would normally
relocate the item).

### Properties

The DnD extension exposes the following properties, which can be specified in
the arguments object passed to the constructor:

* `dndSourceType`: String specifying the type of DnD items to host and accept.
  Defaults to `dgrid-row`.
* `dndParams`: Object to be passed as the second argument to the DnD Source
  constructor.  Note that the `accept` DnD parameter is set to match
  `dndSourceType` by default, but this may be overridden.
* `dndConstructor`: Constructor from which to instantiate the DnD Source for
  the grid.  This defaults to the `GridSource` constructor defined and exposed
  by the DnD module itself.  It is recommended to only override this value with
  a constructor which extends `GridSource`.

### Touch Support

As of Dojo 1.8, the `dojo/dnd` package supports interaction via touch events.
However, since touch events are also used to control scrolling of dgrid
components on touch devices, a conflict ensues and TouchScroll wins by default.

There are generally two ways to resolve this conflict:

* Increase `touchesToScroll` to 2 on the instance, to require that two fingers
  be used to scroll it.
* Set up DnD handles somewhere in the grid, and instruct the DnD source to
  only drag by handles by passing `withHandles: true` in `dndParams`.

Examples of both of these solutions can be found in
`test/extensions/DnD_touch.html`.