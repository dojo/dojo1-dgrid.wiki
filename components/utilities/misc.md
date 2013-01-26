# util/misc

The `util/misc` module provides miscellaneous utility functions.  Currently this consists of functions related to throttling or debouncing function calls (particularly for events which tend to fire rapidly, such as scroll).

```js
require(["dgrid/util/misc"], function(misc){
	// Don't let `someFunction` get called more than once every 1000 ms
	misc.throttle("someFunction", null, 1000);
})
```

## APIs

### Method Summary
Method | Description
----------- | -----------
`throttle(func, context, delay)` | limits a function to being called at most once within a given period of time; subsequent calls within the same time window are ignored
`debounce(func, context, delay)` | involves waiting until a certain amount of time has elapsed before calling the function; the target function will not be
  called at all until no calls have been made within that amount of time
`throttleDelay(func, context, delay)` | acts like `throttle`, but runs the target function *after* each time window elapses, rather than before it.  This can be useful for things like scroll events, where the last event is really what matters, but you still want to handle intermediate events as well.