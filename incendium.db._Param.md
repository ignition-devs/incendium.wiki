# Description

Base class used for defining [IN|OUT]PUT parameters.

## Syntax

### _Param([name_or_index], [type_code], [value])

Args:

- name_or_index (`int` | `str`): Parameter name or index.
- type_code (`int`): Type code constant.
- value (`Any`): Value of type type_code.

## Recommendations

`_Param` is considered to be private, you should use its derived classes:
[`InParam`], and [`OutParam`].

[`InParam`]: https://github.com/ignition-incendium/incendium/wiki/incendium.db.InParam
[`OutParam`]: https://github.com/ignition-incendium/incendium/wiki/incendium.db.OutParam
