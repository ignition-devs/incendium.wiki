# Description

Internal helpers shared across the incendium package.

This subpackage currently exposes the shared type aliases defined in the
`types` module.

## Type Aliases

### AnyStr

Represents a string type that can be either Python str or unicode.

### DictIntStringAny

A dictionary with keys of type `int`, `str`, or `unicode`, and values of any
type.

### DictStringAny

A dictionary with `str` or `unicode` keys and values of any type.

### InnerException

Represents an optional exception, which can be a Python Exception or a Java
Exception (for Jython compatibility).

### Number

Represents a numeric type, including float, int, or long.

## Usage

Import these type aliases to improve code readability and maintain compatibility
between Python and Java types when working with `incendium`.

```python
from incendium.helper.types import AnyStr, DictIntStringAny, InnerException, Number
```
