# Class OutParam

- [Param]
  - OutParam

## Description

Class used for declaring OUTPUT parameters.

## Syntax

### OutParam(name_or_index, type_code)

Args:

- name_or_index (`int` | `AnyStr`): Index (int starting at 1, not 0), or name (`AnyStr`).
- type_code (`int`): Type code constant from `system.db`.

## Recommendations

Create a `list` of `OutParam` when calling `incendium.db` functions.

## Code Examples

See [`incendium.db.get_output_params`].

[`incendium.db.get_output_params`]: https://github.com/ignition-incendium/incendium/wiki/incendium.db.get_output_params
[Param]: https://github.com/ignition-incendium/incendium/wiki/incendium.db.Param
