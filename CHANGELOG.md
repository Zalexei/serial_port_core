## 0.1.1

* Fixed: `lines(encoding: ascii)` ended with a `FormatException` on the first
  byte above 127, such as line noise. Such bytes now become U+FFFD, as they
  already did with UTF-8.
* `SerialException.toString()` includes `bytesWritten` after a write timeout,
  and no longer prints `null` when there is no message.

## 0.1.0

* First release: `SerialPort`, the `lines()` and `writeText()` helpers, and
  `SerialException` with `SerialError`, taken out of usb_serial_next 0.1.0
  so that bluetooth_serial_next can share them. New errors for Bluetooth:
  `adapterOff`, `notPaired`, `connectionFailed`.
