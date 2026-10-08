# zusb wiki

**zusb** is a Zig binding for [libusb-1.0](https://libusb.info), ported from
the Rust library [rusb](https://github.com/a1ien/rusb). It lets Zig programs
talk to USB devices from user space: enumerate the bus, read descriptors, open
devices, claim interfaces and run control, bulk and isochronous transfers.

This wiki is both a **user guide** for the library and a **USB primer**: every
protocol concept is explained together with the zusb API that exposes it.

## Start here

| If you want to... | Read |
|---|---|
| Add zusb to a project | [Installation](Installation) |
| See working code in two minutes | [Quick Start](Quick-Start) |
| Understand ownership and lifetimes | [Core Concepts](Core-Concepts) |
| Look up a function | [API Reference](API-Reference) |
| Run the bundled programs | [Examples](Examples) |

## Learn USB with zusb

1. [USB Protocol Overview](USB-Protocol-Overview): host and devices, topology, speeds, enumeration
2. [Descriptors](Descriptors): how a device describes itself
3. [Endpoints and Packets](Endpoints-and-Packets): addressing, packets, handshakes, short reads
4. [Transfer Types](Transfer-Types): control, bulk, interrupt and isochronous compared
   - [Control Transfers](Control-Transfers)
   - [Bulk Transfers](Bulk-Transfers)
   - [Interrupt Transfers](Interrupt-Transfers)
   - [Isochronous Transfers](Isochronous-Transfers)
5. [Interfaces and Kernel Drivers](Interfaces-and-Kernel-Drivers): claiming, alternate settings, detaching
6. [Device Classes](Device-Classes): HID, mass storage, video and friends

## Practical guides

- [Error Handling](Error-Handling)
- [Linux Permissions](Linux-Permissions)
- [Using Raw libusb](Using-Raw-libusb): reach everything zusb does not wrap yet
- [Testing](Testing)
- [Known Issues](Known-Issues)
- [Troubleshooting](Troubleshooting)

## At a glance

```zig
const std = @import("std");
const zusb = @import("zusb");

pub fn main() !void {
    var ctx = try zusb.Context.init();
    defer ctx.deinit();

    const device_list = try ctx.devices();
    defer device_list.deinit();

    var devices = device_list.devices();
    while (devices.next()) |device| {
        defer device.deinit();
        const descriptor = try device.deviceDescriptor();
        std.debug.print("{x:0>4}:{x:0>4}\n", .{ descriptor.vendorId(), descriptor.productId() });
    }
}
```

## Requirements

- Zig **0.16.0**
- libusb **1.0.22+** with development headers
