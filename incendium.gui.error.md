# Description
Displays an error-style message box to the user.

## Syntax
**error(message, title[, detail])**

Args:
* message (str): The message to display in an error box. This will be translated to the selected Locale.
* title (str): A title for the error box. This will be translated to the selected Locale.
* detail (str): Additional text to display. This will be translated to the selected Locale. Optional.

## Code Examples
```python
# Imports
import incendium.gui

incemdium.gui.error("An error occurred!", "Error")

# Change Locale to es_MX
system.util.setLocale('es_MX')

incendium.gui.error("An error occurred!", "Error")

# Assuming we have added translations for the provided terms
# this would procude an Error message reading the following:
# Title: Error
# Message: ¡Ha ocurrido un error!
```