# Class JavaError

- [exceptions.BaseException]
  - [exceptions.Exception]
    - incendium.exceptions.JavaError

## Syntax

### JavaError(message, [inner_exception], [cause], [remove_substring])

Args:

- message (`str`): The error message.
- inner_exception ([`Throwable`]): The inner Exception. Optional. Defaults to `None`.
- cause (`str`): The cause of the Exception. Optional. Defaults to `None`.
- remove_substring (`str`): The substring to be removed from message. Optional.
  Defaults to `None`.

[exceptions.BaseException]: https://docs.python.org/2/library/exceptions.html#exceptions.BaseException
[exceptions.Exception]: https://docs.python.org/2/library/exceptions.html#exceptions.Exception
[`Throwable`]: https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Throwable.html
