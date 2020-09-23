# Description
Sets the Locale to the user's default Language. If none is configured, the default will be English (US).

## Syntax
**set_locale(user)**

Args:
* user ([_User](https://github.com/thecesrom/incendium/wiki/incendium.user._User)): The User.

## Recommendations
None.

## Code Examples
Client Startup Script.
```python
# Imports.
from incendium import (user, util)
# Get user.
_user = user.get_user(user_source='AD-Internal_Auth', failover='DB_Auth')
# Set locale.
incendium.util.set_locale(_user)
```