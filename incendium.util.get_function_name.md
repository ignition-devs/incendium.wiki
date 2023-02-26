# Description

Get the name of the function last called.

## Syntax

### incendium.util.get_function_name()

Returns:

* `str`: Function's name.

## Recommendations

None.

## Code Examples

```python
import traceback

from incendium import constants as _constants
from incendium import util as _util
from incendium.exceptions import ApplicationError


def failed_function():
    try:
        raise ValueError("Value Error.")
    except ValueError as exc:
        # An error occurred.
        message = _constants.UNEXPECTED_ERROR.format(
            _util.get_function_name(),
            "\n".join(traceback.format_exc().splitlines()),
        )
        raise ApplicationError(message, exc)
```
