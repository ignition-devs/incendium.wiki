# Description

Safely convert a list of Python dictionaries into a Dataset.

## Syntax

### incendium.dataset.from_list_of_dicts(list_of_dicts)

Args:

* list_of_dicts (list[dict]): The list of dictionaries.

Returns:

* [Dataset](https://files.inductiveautomation.com/sdk/javadoc/ignition81/8.1.26/com/inductiveautomation/ignition/common/Dataset.html): A Dataset representation of the list of dictionaries.

## Note

This is particular useful in Vision when retrieving JSON data from an REST API.

## Recommendations

This can be called from a `runScript` Expression Function to bind the resulting Dataset int a component's `data` property.

## Code Examples

```text
runScript(
    "incendium.dataset.from_list_of_dicts",
    0,
    runScript(
        "fictitious_rest_api_call",
    )
)
```
