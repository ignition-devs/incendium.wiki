# incendium

A Python package that extends and wraps [Ignition System Functions][System Functions].

## Getting Started

Install `incendium` via pip using Python 2 or Jython:

1. Run `python2 -m pip install incendium` or `jython -m pip install incendium`
1. Copy the incendium directory and typing.py from `$JYTHON_OR_PYTHON2_HOME/Lib/site-packages` to `$IGNITION_DIR/user-lib/pylib/site-packages`
1. Done

Then import the module you need:

```python
from incendium import db, tag, time
```

## Modules

### Core

- [constants](incendium.constants) - String literals and package constants
- [exceptions](incendium.exceptions) - Custom exception classes
- [helper.types](incendium.helper.types) - Type aliases for annotations

### Communication

- [net](incendium.net) - Email helpers

### Database & Data

- [db](incendium.db) - Stored procedure execution and database utilities
- [dataset](incendium.dataset) - Dataset conversion (JSON, XML, dicts)

### Tag

- [tag](incendium.tag) - Tag read/write helpers

### Time & Date

- [date](incendium.date) - Date comparison and month boundary helpers
- [time](incendium.time) - Timer and timestamp utilities

### UI

- [gui](incendium.gui) - Shared form validation utilities

### Vision

- [vision](incendium.vision) - SCADA visualization module
  - [gui](incendium.vision.gui) - Dialogs, authentication, and cursor constants
  - [nav](incendium.vision.nav) - Window navigation and swapping
  - [user](incendium.vision.user) - User queries and session management

### ZPL

- [zpl](incendium.zpl) - ZPL II label printing utilities
  - [label](incendium.zpl.label) - Label builder for ZPL II printer command language
  - [printer](incendium.zpl.printer) - Helpers for sending ZPL II jobs to label printers

[System Functions]: https://docs.inductiveautomation.com/docs/8.3/appendix/scripting-functions
