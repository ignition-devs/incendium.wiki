# Description

> [!WARNING]
> Deprecated since version 2024.5.0.

Set the Locale to the user's default Language.

If none is configured, the default will be English (US).

## Syntax

### incendium.util.set_locale(user)

Args:

- user ([`IncendiumUser`]): The User.

## Recommendations

Use [`incendium.l10n.set_locale`].

## Code Examples

Client Startup Script.

```python
from incendium import user, util

# Get user.
_user = user.get_user(user_source="AD-Internal_Auth", failover="DB_Auth")
# Set locale.
util.set_locale(_user)
```

[`incendium.l10n.set_locale`]: https://github.com/ignition-incendium/incendium/wiki/incendium.l10n.set_locale
[`IncendiumUser`](https://github.com/ignition-incendium/incendium/wiki/incendium.user.IncendiumUser)
