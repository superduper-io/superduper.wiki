# SuperduperDB Glossary

_Please keep these glossary entries in alphabetic order within each section._

## Terms from the Python code

### [Artifact](#artifact)

TBD


### [JSONable](#jsonable)

A Python object is JSONable if 

1. It is an instance of a [[Pydantic class]] AND
2. if its `.dict()` value can be converted to JSON.


### [Pydantic class](#pydantic-class)

A class is "Pydantic" if 

1. It's derived from `superduperdb.JSONable` which is derived from `pydantic.BaseModel` OR
2. It's a `pydantic` data class, or equivalently, a `superduperdb.misc.dataclasses` dataclass 

### [Versioning](#versioning)

TBD

