# Class OutParam

- [_Param]
  - OutParam

## Description

Class used for declaring OUTPUT parameters.

## Syntax

### OutParam(name_or_index, type_code)

Args:

- name_or_index (`int` | `str`): Index (int starting at 1, not 0), or name (`str`).
- type_code (`int`): Type code constant from `system.db`.

## Recommendations

Create a `list` of `OutParam` when calling `incendium.db` functions.

## Code Examples

See [`incendium.db.get_output_params`].

[`incendium.db.get_output_params`]: https://github.com/ignition-incendium/incendium/wiki/incendium.db.get_output_params
[_Param]: https://github.com/ignition-incendium/incendium/wiki/incendium.db._Param
