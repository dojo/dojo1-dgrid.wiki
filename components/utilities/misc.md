# util/misc

The `util/misc` module provides miscellaneous utility functions.  Currently this
consists of functions related to throttling or debouncing function calls
(particularly for events which tend to fire rapidly, such as scroll).

For those unfamiliar with these concepts, they both center around the idea of
limiting the frequency in which functions are called.

* *throttling* limits a function to being called at most once within a given
  period of time; subsequent calls within the same time window are ignored.
* *debouncing* involves waiting until a certain amount of time has
  elapsed before calling the function; the target function will not be
  called at all until no calls have been made within that amount of time.

`util/misc` provides three functions relating to these concerns: `throttle`,
`debounce`, and `throttleDelayed`, all of which return new functions wrapped
with the appropriate limiting logic.  These functions accept three parameters:
the function to limit, the context to run that function in (global if
unspecified), and an optional delay.  If a delay is not specified, it falls back
to the value of `defaultDelay`, which is also exposed on the `util/misc` module
return value.

`throttle` and `debounce` do what one would expect based on the above
definitions.  `throttleDelayed` acts like `throttle`, but runs the target
function *after* each time window elapses, rather than before it.  This can be
useful for things like scroll events, where the last event is really what
matters, but you still want to handle intermediate events as well.