# Column Plugins

Column plugin modules define plugins designed for individual columns of a grid.
Each of these modules returns a function (*not* a constructor); the function is
designed to be passed a column definition object (and possibly other arguments),
yielding a (modified) column definition object.

* [[editor]]
* [[tree]]
* [[selector]]