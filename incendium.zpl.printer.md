# Description

Helpers for sending ZPL II jobs to label printers.

The classes here wrap the common transport mechanisms used to deliver a
ZPL II format to a printer: a filesystem path or OS port, a TCP socket,
or a USB device exposed as a port. Each exposes a uniform `send_job`
interface.

## Classes

- [FilePrinter](incendium.zpl.printer.FilePrinter)
- [ParallelPrinter](incendium.zpl.printer.ParallelPrinter)
- [Printer](incendium.zpl.printer.Printer)
- [SerialPrinter](incendium.zpl.printer.SerialPrinter)
- [TCPPrinter](incendium.zpl.printer.TCPPrinter)
- [USBPrinter](incendium.zpl.printer.USBPrinter)
