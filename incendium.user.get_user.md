# Description

Looks up the logged-in User in a User Source.

## Syntax

### incendium.user.get_user(user_source, [failover])

Args:

- user_source (`str`): The name of the User Source.
- failover (`str`): The name of the Failover Source. Optional.

Returns:

- [`IncendiumUser`]: An IncendiumUser object.

## Recommendations

None.

## Code Examples

Client Startup Script

```python
from incendium import user as _user
from incendium import util as _util

# Set Locale
current_user = _user.get_user("User Source", "Failover Source")
_util.set_locale(current_user)
```

[`IncendiumUser`]: https://github.com/ignition-incendium/incendium/wiki/incendium.user.IncendiumUser
