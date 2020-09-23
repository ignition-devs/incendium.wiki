# Description
Displays an informational-style message popup box to the user.

## Syntax
**info(message, title[, detail])**

Args:
* message (str): The message to display. This will be translated to the selected Locale.
* title (str): A title for the message box. This will be translated to the selected Locale.
* detail (str): Additional text to display. This will be translated to the selected Locale. Optional.

## Recommendations
None.

## Code Examples
```python
# Imports
import incendium.gui

incendium.gui.info("Important information.", "Information")
```