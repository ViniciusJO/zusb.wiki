# Quick Start

This page goes from an empty project to reading data from a device. Make sure
[Installation](Installation) is done first.

## List devices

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
        defer device.deinit(); // every Device holds its own reference

        const descriptor = try device.deviceDescriptor();
        std.debug.print("Bus {d:0>3} Device {d:0>3}: ID {x:0>4}:{x:0>4}\n", .{
            device.busNumber(),
            device.address(),
            descriptor.vendorId(),
            descriptor.productId(),
        });
    }
}
```

```
Bus 003 Device 004: ID 2b7e:c668
Bus 003 Device 003: ID 2df0:0007
Bus 001 Device 001: ID 1d6b:0002
```

The ids match what `lsusb` prints.

## Inspect endpoints

```zig
const config = try device.configDescriptor(0);
defer config.deinit();

var interfaces = config.interfaces();
while (interfaces.next()) |interface| {
    var alt_settings = interface.descriptors();
    while (alt_settings.next()) |alt| {
        if (alt.descriptor.bNumEndpoints == 0) continue; // see Known Issues

        var endpoints = alt.endpointDescriptors();
        while (endpoints.next()) |endpoint| {
            std.debug.print("interface {d} alt {d}: endpoint 0x{x:0>2} {t} {t}\n", .{
                interface.number(),
                alt.descriptor.bAlternateSetting,
                endpoint.address(),
                endpoint.direction(),
                endpoint.transferType(),
            });
        }
    }
}
```

```
interface 0 alt 0: endpoint 0x01 Out Bulk
interface 0 alt 0: endpoint 0x83 In Interrupt
interface 0 alt 0: endpoint 0x82 In Bulk
```

## Open, claim, read

```zig
var handle = (try ctx.openDeviceWithVidPid(0x2df0, 0x0007)) orelse
    return error.DeviceNotFound;
defer handle.deinit();

try handle.claimInterface(0);

var buffer: [512]u8 = undefined;
const read = handle.readBulk(0x82, &buffer, 1000) catch |e| switch (e) {
    error.Timeout => 0,
    else => return e,
};
std.debug.print("read {d} byte(s): {x}\n", .{ read, buffer[0..read] });
```

`openDeviceWithVidPid` returns `null` if the device is missing **or** cannot
be opened. If it is plugged in and you still get `null`, check
[Linux Permissions](Linux-Permissions).

> `claimInterface` detaches any kernel driver bound to the interface and does
> not re-attach it; `claimAutoDeatachableInterface` does. Read
> [Interfaces and Kernel Drivers](Interfaces-and-Kernel-Drivers) before
> claiming interfaces of keyboards, webcams or storage devices.

## Next steps

- [Core Concepts](Core-Concepts): ownership rules for every type
- [Transfer Types](Transfer-Types): choosing the right kind of I/O
- [Examples](Examples): eleven complete programs
