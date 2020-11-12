# Description
Displays a confirmation dialog box to the user with "Yes" and "No" options, and a custom message.

## Syntax
**confirm(message[, title, show_cancel])**

Args:
* message (str): The message to display. This will be translated to the selected Locale.
* title (str): A title for the message box. This will be translated to the selected Locale. Optional.
* show_cancel (bool): Show a cancel button in the dialog. Defaults to False. Optional.

Returns:
* bool: True if the user selected "Yes", False if the user selected "No", None if the user selected "Cancel".

## Code Examples
```python
# Imports
from incendium.vision import gui

message = "Would you like to continue without saving your changes?"
title = "Confirm"

if gui.confirm(message, title, True):
    # TODO: Handle the response.
```