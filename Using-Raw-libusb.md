# Using Raw libusb

zusb wraps a part of libusb. Everything else is reachable through the raw
pointers every wrapper exposes (`ctx.raw`, `device.raw`, `handle.raw`), using
the same translated `libusb` module zusb is built with.

## Setup

In `build.zig`:

```zig
const zusb_mod = zusb_dep.module("zusb");
const libusb_mod = zusb_mod.import_table.get("libusb").?;
exe.root_module.addImport("libusb", libusb_mod);
```

> zusb's `build.zig` also exposes a `libusb` module
> (`zusb_dep.module("libusb")`), but it is currently a **different** module
> instance from the one zusb imports, so using both fails with
> `file exists in modules 'libusb' and 'libusb0'`. Use `import_table` until
> that is fixed; see [Known Issues](Known-Issues#exposed-libusb-module-conflicts-with-zusb).

In code:

```zig
const zusb = @import("zusb");
const libusb = @import("libusb");
```

Use `zusb.failable` / `zusb.errorFromLibusb` to turn return codes into Zig
errors.

## IN control transfers

zusb only has `writeControl`. Device-to-host requests:

```zig
fn readControl(
    handle: *zusb.Device.Handle,
    request_type: u8,
    request: u8,
    value: u16,
    index: u16,
    buf: []u8,
    timeout_ms: c_uint,
) !usize {
    const rc = libusb.libusb_control_transfer(
        handle.raw,
        request_type | 0x80, // force the device-to-host bit
        request,
        value,
        index,
        buf.ptr,
        @intCast(buf.len),
        timeout_ms,
    );
    if (rc < 0) return zusb.errorFromLibusb(rc);
    return @intCast(rc);
}
```

Reading the raw device descriptor with `GET_DESCRIPTOR`:

```zig
var raw: [18]u8 = undefined;
const n = try readControl(&handle, 0x80, 0x06, 0x0100, 0, &raw, 1000);
std.debug.print("{x}\n", .{raw[0..n]});
```

## String descriptors

```zig
fn readString(handle: *zusb.Device.Handle, index: u8, buf: []u8) ![]const u8 {
    if (index == 0) return "";
    const rc = libusb.libusb_get_string_descriptor_ascii(handle.raw, index, buf.ptr, @intCast(buf.len));
    if (rc < 0) return zusb.errorFromLibusb(rc);
    return buf[0..@intCast(rc)];
}

const descriptor = try device.deviceDescriptor();
var name: [256]u8 = undefined;
const product = try readString(&handle, descriptor.descriptor.iProduct, &name);
```

## Interrupt transfers

```zig
var transferred: c_int = 0;
try zusb.failable(libusb.libusb_interrupt_transfer(
    handle.raw, 0x81, &buffer, buffer.len, &transferred, 1000,
));
const report = buffer[0..@intCast(transferred)];
```

More in [Interrupt Transfers](Interrupt-Transfers).

## Kernel driver control

Auto detach is wrapped by `handle.claimAutoDeatachableInterface(iface)`. The
finer grained calls:

```zig
const active = libusb.libusb_kernel_driver_active(handle.raw, 0) == 1;
try zusb.failable(libusb.libusb_detach_kernel_driver(handle.raw, 0));
try zusb.failable(libusb.libusb_attach_kernel_driver(handle.raw, 0));
```

## Configuration, halt, reset

```zig
var config: c_int = 0;
try zusb.failable(libusb.libusb_get_configuration(handle.raw, &config));
try zusb.failable(libusb.libusb_set_configuration(handle.raw, 1));
try zusb.failable(libusb.libusb_clear_halt(handle.raw, 0x81));
try zusb.failable(libusb.libusb_reset_device(handle.raw));
```

`libusb_reset_device` may re-enumerate the device; the handle then reports
`NotFound` and must be reopened.

## Device information

```zig
const speed = libusb.libusb_get_device_speed(device.raw); // LIBUSB_SPEED_*

var ports: [7]u8 = undefined;
const depth = libusb.libusb_get_port_numbers(device.raw, &ports, ports.len);
if (depth > 0) {
    // port path from the root hub, e.g. 3-1.4 -> {1, 4}
    std.debug.print("path {any}\n", .{ports[0..@intCast(depth)]});
}

const max_packet = libusb.libusb_get_max_packet_size(device.raw, 0x81);
```

## Logging

```zig
_ = libusb.libusb_set_option(ctx.raw, libusb.LIBUSB_OPTION_LOG_LEVEL, libusb.LIBUSB_LOG_LEVEL_DEBUG);
```

Or set `LIBUSB_DEBUG=4` in the environment.

## Version

```zig
const version = libusb.libusb_get_version().*;
std.debug.print("libusb {d}.{d}.{d}\n", .{ version.major, version.minor, version.micro });
```

## Building zusb types from raw pointers

A `Device.Handle` is a plain struct, so a handle obtained from libusb can be
wrapped and used with the rest of the API:

```zig
var raw_handle: ?*libusb.libusb_device_handle = null;
try zusb.failable(libusb.libusb_wrap_sys_device(ctx.raw, fd, &raw_handle));
var handle: zusb.Device.Handle = .{ .ctx = &ctx, .raw = raw_handle.?, .interfaces = 0 };
defer handle.deinit();
```
