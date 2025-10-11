# Description

Get a timer with the time elapsed from value until now.

This will be in the following format: hh:mm:ss.

## Syntax

### incendium.time.get_timer(date)

Args:

- date ([Date]|long): A Date or a date represented in milliseconds.

Returns:

- `str`: Time elapsed.

## Recommendations

This can be called from a [`runScript`] Expression Function to display the
elapsed time.

## Code Examples

On your project, create a New Package under `Scripting > Project Library` called
`app`, and then create a New Script called `time` inside `app`.

`app.time`:

```python
import incendium.time


def get_timer(date):
    return incendium.time.get_timer(date)
```

And then you may reference that inside [`runScript`] like this:

```text
# Expression
runScript("app.time.get_timer", 1000, {Starting Date})
```

[Date]: https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/time/Date.html
[`runScript`]: https://docs.inductiveautomation.com/docs/8.3/appendix/expression-functions/advanced/runScript
