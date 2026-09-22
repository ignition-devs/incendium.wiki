# Class FilePrinter

- [object]
  - [Printer]
    - FilePrinter

## Description

A printer that receives its job through a file/port path.

The [ZPL II job] is written to the configured path using a
`java.io.PrintStream` wrapping a `java.io.FileOutputStream`, and the stream is
always closed afterward.

## Syntax

### FilePrinter(port)

Args:

- port (`str`): The file path or OS port name.

## Code Examples

```python
from incendium.zpl import label, printer

lbl = label.Label()
lbl.field_origin(x=5, y=5)
lbl.write_text("Hello, world!")
lbl.end_origin()
zpl_code = lbl.dump_zpl()

file_printer = printer.FilePrinter("/dev/usb/lp0")
file_printer.send_job(zpl_code)
```

[Printer]: incendium.zpl.printer.Printer
[ZPL II job]: https://en.wikipedia.org/wiki/ZPL_(Zebra_Programming_Language)
[object]: https://docs.python.org/2/reference/datamodel.html#index-0
