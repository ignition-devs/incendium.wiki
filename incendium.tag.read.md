# Description
Reads the value of the Tags at the given paths. Will block until the read operation is complete or times out.

## Syntax
**incendium.tag.read(tag_path)**

Args:
* tag_path (str): Reads from the given tag path. If no property is specified in the path, the Value property is assumed.

Returns:
* QualifiedValue: A qualified value. This object has three sub-members: value, quality, and timestamp.

## Code Examples
```python
# Imports.
from incendium import (gui as _gui, tag as _tag)

# This example would read a value and display it in a message box.
qv = _tag.read("[default]EastSection/ValveG/HOA_bit")
_system._gui.info("The value is {}".format(qv.value))
```