# Class TCPPrinter

- [object]
  - [Printer]
    - TCPPrinter

## Description

A network printer reached over a TCP socket.

The [ZPL II job] is sent over the socket using a `java.io.DataOutputStream`,
and the socket is always closed afterward.

## Syntax

### TCPPrinter([host], [port])

Args:

- host (`str`): The printer host name or address. Defaults to the loopback
  address when `None`.
- port (`int`): The TCP port. Defaults to `9100`. The well-known ZPL port.

## Code Examples

```python
from incendium.zpl import label, printer

lbl = label.Label()
lbl.field_origin(x=5, y=5)
lbl.write_text("Hello, world!")
lbl.end_origin()
zpl_code = lbl.dump_zpl()

tcp_printer = printer.TCPPrinter(host="192.168.1.50")
tcp_printer.send_job(zpl_code)
```

[Printer]: incendium.zpl.printer.Printer
[ZPL II job]: https://en.wikipedia.org/wiki/ZPL_(Zebra_Programming_Language)
[object]: https://docs.python.org/2/reference/datamodel.html#index-0
