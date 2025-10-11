# Description

Performs a form validation.

## Syntax

### incendium.gui.validate_form([strings], [numbers], [collections])

Args:

- strings (dict): A dictionary containing all strings which must not be empty.
  Optional.
- numbers (dict): A dictionary containing all numbers which must be greater than
  zero. Optional.
- collections (dict): A dictionary containing all collections which must at
  least contain an element. Optional.

Returns:

- tuple[bool, str]: A tuple containing:
    is_valid (`bool`): True if all validation tests have passed, False otherwise.
    error_message (`str`): Error message in case any validation test has failed.

## Recommendations

If you happen to have a [Table] or [Power Table] inside a [Container], you may
retrieve the title of the Container programmatically by doing the following:

```text
<container>.getBorder().getTitle()
```

## Code Examples

```python
from __future__ import print_function

import system.dataset
import incendium.gui
import incendium.vision.gui

# Constants.
ERROR_WINDOW_TITLE = "Error"
FORM_ERROR = "Please provide information in the following fields:"

# Initialize variables.
rootContainer = event.source.parent
# Labels, Text Boxes, and Spinners.
lblName = rootContainer.getComponent("lblName")
txtName = rootContainer.getComponent("txtName")
lblDescription = rootContainer.getComponent("lblDescription")
txtDescription = rootContainer.getComponent("txtDescription")
lblQuantity = rootContainer.getComponent("lblQuantity")
sprQuantity = rootContainer.getComponent("sprQuantity")
# Containers.
ctrContainer = rootContainer.getComponent("ctrContainer")
tblPowerTable = ctrContainer.getComponent("tblPowerTable")

# Required Strings.
strings = {
    lblName.text: txtName.text,
    lblDescription.text: txtDescription.text,
}

# Required Numbers.
numbers = {lblQuantity.text: sprQuantity.intValue}

# Required Collections.
collections = {
    ctrContainer.getBorder().getTitle(): len(
        system.dataset.toPyDataSet(tblPowerTable.data)
    )
}

is_valid, error_message = incendium.gui.validate_form(strings, numbers, collections)

if is_valid:
    # TODO: Do something.
    print(1)
else:
    incendium.vision.gui.info(FORM_ERROR, ERROR_WINDOW_TITLE, error_message)
```

[Table]: https://docs.inductiveautomation.com/docs/8.3/appendix/components/vision-components/tables/table
[Power Table]: https://docs.inductiveautomation.com/docs/8.3/appendix/components/vision-components/tables/power-table
[Container]: https://docs.inductiveautomation.com/docs/8.3/appendix/components/vision-components/containers/container
