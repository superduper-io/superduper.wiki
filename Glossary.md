# SuperduperDB Glossary

_Please keep these glossary entries in alphabetic order within each section._

## Terms from the Python code

### [Artifact](#artifact)

TBD

### [Enable/disable](#enable-disable)

A "software switch" (i.e. a boolean) that can be turned on and off repeatedly to enable or disable a software component.


### [JSONable](#jsonable)

A Python object is JSONable if 

1. It is an instance of a [[Pydantic class]] AND
2. if its `.dict()` value can be converted to JSON.


### [Pydantic class](#pydantic-class)

A class is "Pydantic" if 

1. It's derived from `superduperdb.JSONable` which is derived from `pydantic.BaseModel` OR
2. It's a `pydantic` data class, or equivalently, a `superduperdb.misc.dataclasses` dataclass 

### [Start/stop](#start-stop)

A start/stop object may be started at most once, and not restarted, and can also become stopped without `stop()` ever being called.  Compare [[#enable-disable]].

### [type_id](#type_id)

A `type_id` is a static class member that uniquely represents a class.

We use them in two places: for [discriminated unions in Pydantic](https://docs.pydantic.dev/dev-v2/usage/types/unions/#discriminated-unions-aka-tagged-unions), and in distinguishing classes derived from `Component`.


### [Versioning](#versioning)

TBD

