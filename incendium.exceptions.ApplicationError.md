# Class ApplicationError

- [exceptions.BaseException]
  - [exceptions.Exception]
    - [incendium.exceptions.JavaError]
      - incendium.exceptions.ApplicationError

## Syntax

### ApplicationError(message, [inner_exception], [cause], [remove_substring])

Args:

- message (`str`): The error message.
- inner_exception ([`Throwable`]): The inner Exception. Optional. Defaults to `None`.
- cause (`str`): The cause of the Exception. Optional. Defaults to `None`.
- remove_substring (`str`): The substring to be removed from message. Optional.
  Defaults to `None`.

## Recommendations

See `incendium.exceptions` [recommendations].

## Code Examples

Call from the UI; from a button's actionPerformed code.

```python
from incendium import gui
from incendium.exceptions import ApplicationError

try:
    # Call some function.
    app.some_important_function()
except ApplicationError as exc:
    gui.error(exc.message, "Error")
```

And the `some_important_function` would look like this:

```python
import traceback

from incendium import constants, util
from incendium.exceptions import ApplicationError
from java.lang import Exception as JavaException


def some_important_function():
    """Very important function."""
    try:
        # TODO: Do something very important.
        pass
    except JavaException as exc:
        message = constants.UNEXPECTED_ERROR_CAUSED_BY.format(
            util.get_function_name(),
            "\n".join(traceback.format_exc().splitlines()),
            exc.cause,
        )
        raise ApplicationError(message, exc, exc.cause)
    except (IndexError, KeyError) as exc:
        message = constants.UNEXPECTED_ERROR.format(
            util.get_function_name(),
            "\n".join(traceback.format_exc().splitlines()),
        )
        raise ApplicationError(message, exc)
```

[exceptions.BaseException]: https://docs.python.org/2/library/exceptions.html#exceptions.BaseException
[exceptions.Exception]: https://docs.python.org/2/library/exceptions.html#exceptions.Exception
[incendium.exceptions.JavaError]: https://github.com/ignition-incendium/incendium/wiki/incendium.exceptions.JavaError
[recommendations]: https://github.com/ignition-incendium/incendium/wiki/incendium.exceptions#recommendations
[`Throwable`]: https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Throwable.html
