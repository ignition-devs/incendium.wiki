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
import incendium.tag


# This example would read a value and display it in a message box.
  
qv = incendium.tag.read("[default]EastSection/ValveG/HOA_bit")
system.gui.messageBox("The value is %d" % qv.value)
```