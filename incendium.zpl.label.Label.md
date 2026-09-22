# Class InParam

- [object]
  - Label

## Description

Build a ZPL II label format.

Dimensions are given in millimeters unless otherwise noted and are
converted to printer dots using the configured dots-per-millimeter
(dpmm) resolution. The assembled command string grows as methods are
called and can be retrieved with :meth:`dump_zpl`.

## Syntax

### Label([height], [width], [dpmm])

Args:

- height (`int`): Label height in millimeters. Defaults to 155mm (6.1in).
- width (`int`): Label width in millimeters. Defaults to 105mm (4.1in).
- dpmm (`int`): Print resolution in dots per millimeter. 8dpmm equals 203dpi and
  12dpmm equals 300dpi. Defaults to 8dpmm (203dpi).

## Recommendations

You may create a template for your labels in `incendium.constants` and
reuse it as required.

## Code Examples

```python
from __future__ import print_function
from incendium.exceptions import ApplicationError
from incendium.zpl import label, printer

# Create a 4" x 6" label (4 in = 101.6 mm, 6 in = 152.4 mm)
# Using dpmm=8 (203 dpi). Adjust dpmm to match your printer (e.g., 12 for 300 dpi)
lbl = label.Label()

# Header - Company name
lbl.field_origin(x=5, y=5)
lbl.set_default_font(height=5, font="0")
lbl.write_text("ACME Corporation", char_height=7, char_width=7, font="0")
lbl.end_origin()

# Horizontal separator line under header
lbl.field_origin(x=5, y=16)
lbl.graphic_box(width=92 * lbl.dpmm, height=1, thickness=1, color="B", rounding=0)
lbl.end_origin()

# Table for Work Order Information
# Column headers
lbl.field_origin(x=5, y=22)
lbl.write_text("WO #", char_height=4, char_width=4, font="0")
lbl.end_origin()

lbl.field_origin(x=40, y=22)
lbl.write_text("Quantity", char_height=4, char_width=4, font="0")
lbl.end_origin()

lbl.field_origin(x=70, y=22)
lbl.write_text("Status", char_height=4, char_width=4, font="0")
lbl.end_origin()

# Horizontal line under table headers
lbl.field_origin(x=5, y=29)
lbl.graphic_box(width=92 * lbl.dpmm, height=1, thickness=1, color="B")
lbl.end_origin()

# Table data (Work Order row)
lbl.field_origin(x=5, y=34)
lbl.write_text("WO-12345", char_height=4, char_width=4, font="0")
lbl.end_origin()

lbl.field_origin(x=40, y=34)
lbl.write_text("50", char_height=4, char_width=4, font="0")
lbl.end_origin()

lbl.field_origin(x=70, y=34)
lbl.write_text("IN PROGRESS", char_height=4, char_width=4, font="0")
lbl.end_origin()

# Vertical separator lines
lbl.field_origin(x=38, y=22)
lbl.graphic_box(width=1, height=14 * lbl.dpmm, thickness=1, color="B")
lbl.end_origin()

lbl.field_origin(x=68, y=22)
lbl.graphic_box(width=1, height=14 * lbl.dpmm, thickness=1, color="B")
lbl.end_origin()

# Horizontal line after table row
lbl.field_origin(x=5, y=38)
lbl.graphic_box(width=92 * lbl.dpmm, height=1, thickness=1, color="B")
lbl.end_origin()

# Footer
lbl.field_origin(x=5, y=138)
lbl.write_text("Thank you for your business!", char_height=3, char_width=3, font="0")
lbl.end_origin()

lbl.field_origin(x=68, y=138)
lbl.write_text("Printed: 2026-09-22", char_height=3, char_width=3, font="0")
lbl.end_origin()

# Generate ZPL
zpl_code = lbl.dump_zpl()

try:
    tcp_printer = printer.TCPPrinter(host="192.168.1.50")
    tcp_printer.send_job(zpl_code)
    print("Label sent to printer successfully!")
except ApplicationError as e:
    print("Failed to send to printer: {}".format(e))
```

[object]: https://docs.python.org/2/reference/datamodel.html#index-0
