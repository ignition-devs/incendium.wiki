# Description

Get a list of PyUser objects from a User Source filtered by role.

## Syntax

### incendium.user.get_user(user_source, [failover])

Args:

* user_source (str): The name of the User Source. If not provided, the default User Source will be consulted. Optional.
* filter_role (str): The name of the role. If provided, a list of PyUser objects for users that are assigned to a matching role will be retrieved, otherwise all users will be retrieved as PyUser objects. Optional.

Returns:

* list[[PyUser](https://files.inductiveautomation.com/sdk/javadoc/ignition81/8.1.19/com/inductiveautomation/ignition/common/user/PyUser.html)]: A list of PyUser objects..

## Recommendations

None.

## Code Examples

Client Startup Script

```python
from incendium import user as _user
from incendium import util as _util

# Set Locale
current_user = _user.get_users("User Source", "Failover Source")
_util.set_locale(current_user)
```
