# Class TagError

- [exceptions.BaseException]
  - [exceptions.Exception]
    - [incendium.exceptions.Error]
      - incendium.exceptions.TagError

## Syntax

### TagError(message)

Args:

- message (`str`): The error message.

## Code Examples

```python
import incendium.tag
from incendium.exceptions import TagError


def write_tags():
    """Perform bulk write."""
    tags = [
        "[tagProvider]Tags/T2",
        "[tagProvider]Tags/T3",
        "[tagProvider]Tags/T5",
        "[tagProvider]Tags/T7",
    ]
    values = [2, 3, 5, 7]

    ret = incendium.tag.write(tags, values)
    if 0 in ret:
        raise TagError("Error writing to one or more tags.")
```

[exceptions.BaseException]: https://docs.python.org/2/library/exceptions.html#exceptions.BaseException
[exceptions.Exception]: https://docs.python.org/2/library/exceptions.html#exceptions.Exception
[incendium.exceptions.Error]: https://github.com/ignition-incendium/incendium/wiki/incendium.exceptions.Error
