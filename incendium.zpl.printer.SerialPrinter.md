# Class SerialPrinter

- [object]
  - [Printer]
    - [FilePrinter]
      - SerialPrinter

## Description

A printer connected to a serial (COM) port.

The [ZPL II job] is written to the configured port using a
`java.io.PrintStream` wrapping a `java.io.FileOutputStream`, and the stream is
always closed afterward.

## Syntax

### SerialPrinter([port])

Args:

- port (`str`): The serial port name. Defaults to `COM1`.

## Code Examples

```python
from incendium.zpl import printer

serial_printer = printer.SerialPrinter("/dev/ttyUSB0")
serial_printer.send_job(zpl_code)
```

[FilePrinter]: incendium.zpl.printer.FilePrinter
[Printer]: incendium.zpl.printer.Printer
[ZPL II job]: https://en.wikipedia.org/wiki/ZPL_(Zebra_Programming_Language)
[object]: https://docs.python.org/2/reference/datamodel.html#index-0
