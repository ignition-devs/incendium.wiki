# Class GatewayError

- [exceptions.BaseException]
  - [exceptions.Exception]
    - [incendium.exceptions.JavaError]
      - incendium.exceptions.GatewayError

## Syntax

### GatewayError(message, [inner_exception], [cause])

Args:

- message (`str`): The error message.
- inner_exception ([`Throwable`]): The inner Exception. Optional. Defaults to `None`.
- cause (`str`): The cause of the Exception. Optional. Defaults to `None`.

## Recommendations

See `incendium.exceptions` [recommendations].

## Code Examples

Call from the UI; from a button's actionPerformed code.

```python
from incendium.vision import gui
from incendium.exceptions import GatewayError

try:
    # Call some function.
    app.some_important_function()
except GatewayError as exc:
    gui.error(exc.message, "Error")
```

And the `some_important_function` would look like this:

```python
import traceback

from incendium import constants, exceptions
from java.lang import Exception as JavaException


def some_important_function():
    """Very important function."""
    try:
        # TODO: Do something very important.
        pass
    except JavaException as exc:
        message = constants.UNEXPECTED_ERROR_CAUSED_BY.format(
            exceptions.get_function_name(),
            "\n".join(traceback.format_exc().splitlines()),
            exc.cause,
        )
        raise exceptions.GatewayError(message, exc, exc.cause)
```

[exceptions.BaseException]: https://docs.python.org/2/library/exceptions.html#exceptions.BaseException
[exceptions.Exception]: https://docs.python.org/2/library/exceptions.html#exceptions.Exception
[incendium.exceptions.JavaError]: https://github.com/ignition-incendium/incendium/wiki/incendium.exceptions.JavaError
[recommendations]: https://github.com/ignition-incendium/incendium/wiki/incendium.exceptions#recommendations
[`Throwable`]: https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Throwable.html
