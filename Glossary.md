# SuperduperDB Glossary

_Please keep these glossary entries in alphabetical order within each section._

## Terms from the Python code

### Artifact

The saved result of a training session, model run or other computation.  Artifacts may be very large.

### Controller

A [Listener](#listener) that also sends messages to its target.

### Enable/disable

A "software switch" (i.e. a boolean) that can be turned on and off repeatedly to enable or disable a software component. Compare [start/stop](#startstop)


### JSONable

A Python object is JSONable if 

1. It is a [Pydantic class](#pydantic-class), and
2. if its `.dict()` value can be converted to JSON.

### "Izes": conversions to different Python types.

The types are:

1. JSON: "What json.dump accepts." `None`, `bool`, `Number`, `str`, combined with `list` and string-keyed `dict`s.
2. Dicty: like JSON except the leaves can be of any type
3. BSON
4. Document: our `Document` type

and corresponding to them, four names and methods

1. Jsonize, `.json()`
2. Dictize, `.dict()`
3. BSONize, `.bson()`
4. Documentize, `.document()`

To resolve: in some existing libraries, `.json()` returns a string (post `json.dumps`)

### Listener

A Listener passively accepts events from its target, and then stores or processes them.

### Pydantic class

A class is "Pydantic" if 

1. It's derived from `superduperdb.JSONable` which is derived from `pydantic.BaseModel`, or
2. It's a `pydantic` data class, or equivalently, a `superduperdb.misc.dataclasses` dataclass 

### Start/stop

A start/stop object may be started at most once, and not restarted, and can also become stopped without `stop()` ever being called.  Compare [enable/disable](#enabledisable).

### `type_id`

A `type_id` is a static class member that uniquely represents a class.

We use them in two places: for [discriminated unions in Pydantic](https://docs.pydantic.dev/dev-v2/usage/types/unions/#discriminated-unions-aka-tagged-unions), and in distinguishing classes derived from `Component`.


### Versioning

TBD

