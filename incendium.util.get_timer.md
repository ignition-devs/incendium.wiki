# Description

Get a timer with the time elapsed from value until now.

This will be in the following format: hh:mm:ss.

## Syntax

### incendium.util.get_timer(date)

Args:

* date ([Date](https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/util/Date.html)|long): A Date or a date represented in milliseconds.

Returns:

* `str`: Time elapsed.

## Recommendations

This can be called from a `runScript` Expression Function to display the elapsed time.

## Code Examples

```text
# Expression
runScript("incendium.util.get_timer", 1000, {Starting Date})
```
