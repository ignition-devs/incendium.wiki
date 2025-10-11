# Description

Looks up the logged-in User in a User Source.

## Syntax

### incendium.vision.user.get_user(user_source, [failover])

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
from incendium.vision import user

# Set Locale
current_user = user.get_user("User Source", "Failover Source")
user.set_locale(current_user)
```

[`IncendiumUser`]: https://github.com/ignition-incendium/incendium/wiki/incendium.vision.user.IncendiumUser
