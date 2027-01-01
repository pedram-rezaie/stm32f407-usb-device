# STM32F407 bare-metal USB device driver

I wanted to understand how USB really works, so I wrote the driver myself, directly on the registers from RM0090. It now runs in my [oscilloscope](https://github.com/pedram-rezaie/elizabeth-scope).

The device has one bulk IN and one bulk OUT endpoint. Windows 8.1 and newer load WinUSB by themselves, so you plug it in and talk to it from pyusb or libusb.

## What you need

- STM32F407
- HCLK at 168 MHz and a 48 MHz USB clock from PLLQ. `clock_set()` sets this up from an 8 MHz HSE crystal; skip it if your firmware already configures the clocks this way. All timeouts are counted in CPU cycles at 168 MHz.
- PA11 = D-, PA12 = D+
- Optional: VBUS wired to PA9 (5 V tolerant pin) if you use `usb_vbus_sense_activate()`
- The configuration descriptor reports the device as self-powered with 0 mA from VBUS. Change `cfg_desc` in `usb.c` if your board runs from USB power.

## Using it

1. Add `usb.c`, `usb.h` and `usb_regs.h` to your project.
2. Put `otg_fs_handler` in your vector table at IRQ 67 (vector table entry 83, offset 0x14C).
3. Set up the clocks, then call `usb_enable()`.

All functions are explained in `usb.h`.

## Examples

- `example_echo_once` receives one message and sends it back.
- `example_echo` does the same forever.

Both have a `test.py` for the PC. It needs `pip install pyusb libusb-package`.

## Limits

- Received messages are at most 64 bytes. A longer message from the host arrives split: the first 64 bytes come back from one `usb_receive()` call, the rest from the next.
- `usb_receive()` blocks until a message arrives, with no timeout.
- No string descriptors yet, so the device has no product name or serial number.
- No suspend/resume handling. Without VBUS sensing the driver doesn't notice an unplug.

## Before you ship something with it

- VID 0x1209 / PID 0x0001 is the [pid.codes](https://pid.codes) test PID. Get your own PID before shipping anything.
- Generate your own interface GUID and put it in `msos20_desc` in `usb.c`.
- Windows caches the MS OS 2.0 descriptors per VID/PID/bcdDevice. After changing them, bump `bcdDevice` in `dev_desc`, or Windows keeps using the old ones.

## License

MIT, see [LICENSE](LICENSE).
