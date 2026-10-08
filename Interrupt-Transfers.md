# Interrupt Transfers

Despite the name, USB has no hardware interrupts from devices: the host
**polls** an interrupt endpoint every `bInterval` and the device answers with
data or NAK. Interrupt transfers suit small, latency sensitive messages:
key presses, mouse movement, "data ready" notifications, HID reports.

| Property | Value |
|---|---|
| Delivery | Guaranteed, with retries |
| Latency | At most one polling period |
| Packet size | ≤ 8 (Low), ≤ 64 (Full), ≤ 1024 × 3 per microframe (High) |
| Period | Full Speed: `bInterval` ms. High Speed: 2^(`bInterval` - 1) × 125 µs |

## Status in zusb

zusb does not provide a working interrupt API yet: `Transfer.fillInterrupt`
exists but does not compile (see [Known Issues](Known-Issues)). Use the
synchronous libusb call through the raw handle:

```zig
const libusb = @import("libusb");

fn readInterrupt(handle: *zusb.DeviceHandle, endpoint: u8, buf: []u8, timeout_ms: c_uint) !usize {
    var transferred: c_int = 0;
    const rc = libusb.libusb_interrupt_transfer(
        handle.raw,
        endpoint,
        buf.ptr,
        @intCast(buf.len),
        &transferred,
        timeout_ms,
    );
    if (rc != 0 and !(rc == libusb.LIBUSB_ERROR_TIMEOUT and transferred > 0)) {
        return zusb.Error.errorFromLibusb(rc);
    }
    return @intCast(transferred);
}
```

Usage, reading HID reports from interface 0:

```zig
try handle.claimInterface(0);

var report: [64]u8 = undefined;
while (running) {
    const read = readInterrupt(&handle, 0x81, &report, 100) catch |e| switch (e) {
        error.Timeout => continue,
        else => return e,
    };
    handleReport(report[0..read]);
}
```

See [Installation](Installation#4-optional-import-raw-libusb) for importing
`libusb`.

> Claiming a HID interface detaches the kernel HID driver: the keyboard or
> mouse stops working for the system until it is re-attached. See
> [Interfaces and Kernel Drivers](Interfaces-and-Kernel-Drivers).
