# Description

Get the User's full name.

## Syntax

### incendium.vision.user.get_user_full_name([user_source], [failover])

Args:

- user_source (`str`): The name of the User Source. If not provided, the default
  User Source will be consulted. Optional.
- failover (`str`): The name of the Fallback profile. Optional.

Returns:

- `str`: User's full name.

## Recommendations

None.

## Code Examples

```python
from __future__ import print_function

from incendium.vision import user as _user

# Get current user's full name
print(_user.get_user_full_name("User Source", "Failover Source"))
```
