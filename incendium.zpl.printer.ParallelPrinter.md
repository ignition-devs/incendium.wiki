# Class ParallelPrinter

- [object]
  - [Printer]
    - [FilePrinter]
      - ParallelPrinter

## Description

A printer connected to a parallel port.

The [ZPL II job] is written to the configured port using a
`java.io.PrintStream` wrapping a `java.io.FileOutputStream`, and the stream is
always closed afterward.

## Syntax

### ParallelPrinter([port])

Args:

- port (`str`): The parallel port name. Defaults to `LPT1`.

## Code Examples

```python
from incendium.zpl import printer

parallel_printer = printer.ParallelPrinter()
parallel_printer.send_job(zpl_code)
```

[FilePrinter]: incendium.zpl.printer.FilePrinter
[Printer]: incendium.zpl.printer.Printer
[ZPL II job]: https://en.wikipedia.org/wiki/ZPL_(Zebra_Programming_Language)
[object]: https://docs.python.org/2/reference/datamodel.html#index-0
