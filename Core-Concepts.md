# Core Concepts

zusb mirrors the libusb object model. Knowing who owns what is the key to
using it without leaks or use-after-free bugs.

## Object graph

```
Context ──┬── Device.List ── Device (own reference, deinit it)
          │                   ├── Device.Descriptor (plain value)
          │                   ├── ConfigDescriptor (libusb memory, deinit it)
          │                   └── open() ── Device.Handle (deinit it)
          └── openDeviceWithVidPid() ──────── Device.Handle
                                                ├── claimInterface / claimAutoDeatachableInterface
                                                ├── releaseInterface / setInterfaceAltSetting
                                                ├── writeControl / readBulk / writeBulk
                                                └── zusb.Transfer(T) (deinit it)
```

`Device.List`, `Device.Descriptor` and `Device.Handle` are namespaced under
`Device`: they are the list a device comes from, its descriptor and its open
handle.

**Release in reverse order of creation**: transfers, handles, devices,
configuration descriptors, device lists, and the context last.

## Context

[`Context`](https://github.com/ViniciusJO/zusb/blob/main/src/context.zig) is
an independent libusb session with its own device list, event loop and
options.

```zig
var ctx = try zusb.Context.init();
defer ctx.deinit();
```

- Several contexts can coexist (handy in libraries and tests).
- Functions that create children take `*Context` and store the pointer, so the
  context must **not move** while children exist: keep it in a `var` that
  outlives them.

## Device.List and Device

`ctx.devices()` takes a snapshot of the attached devices. Iterating it yields
`Device` values that each hold **their own libusb reference**.

| Rule | Why |
|---|---|
| `defer device.deinit()` for every device taken from the iterator | Otherwise the reference leaks |
| A `Device` stays valid after `device_list.deinit()` | It has its own reference, so you can return it from a search function |
| The list is a snapshot | Devices plugged in later need a new list |

```zig
fn findDevice(ctx: *zusb.Context, vendor_id: u16, product_id: u16) !?zusb.Device {
    const device_list = try ctx.devices();
    defer device_list.deinit();

    var devices = device_list.devices();
    while (devices.next()) |device| {
        const descriptor = device.deviceDescriptor() catch {
            device.deinit();
            continue;
        };
        if (descriptor.vendorId() == vendor_id and descriptor.productId() == product_id) {
            return device; // ownership moves to the caller
        }
        device.deinit();
    }
    return null;
}
```

## Descriptors

| Type | Ownership |
|---|---|
| `Device.Descriptor` | Plain value copy, nothing to free |
| `ConfigDescriptor` | Points to memory allocated by libusb, **call `deinit`** |
| Interfaces, alternate settings, endpoints | Borrow from their `ConfigDescriptor`, invalid after its `deinit` |

Descriptors are cached by the OS, so reading them **does not need an open
handle** or any permission.

## Device.Handle

A `Device.Handle` is an open device, needed for any I/O.

| How to get one | Notes |
|---|---|
| `device.open()` | `error.Access` without permission |
| `ctx.openDeviceWithVidPid(vid, pid)` | First match, or `null` |
| `ctx.openDeviceWithFd(fd)` | Wrap an OS file descriptor (see [Known Issues](Known-Issues)) |

`handle.deinit()` releases every interface still claimed and closes the
device. `handle.device()` returns a new referenced `Device`; `deinit` it too.

## Raw access

Every wrapper keeps its libusb counterpart in a public field:

| zusb | Raw field | libusb type |
|---|---|---|
| `Context` | `.raw` | `*libusb_context` |
| `Device` | `.raw` | `*libusb_device` |
| `Device.Handle` | `.raw` | `*libusb_device_handle` |
| `Device.Descriptor` | `.descriptor` | `libusb_device_descriptor` (value) |
| `ConfigDescriptor` | `.descriptor` | `*libusb_config_descriptor` |
| alternate setting | `.descriptor` | `*const libusb_interface_descriptor` |
| `EndpointDescriptor` | `.descriptor` | `*const libusb_endpoint_descriptor` |

This is how you read fields without accessors (`bNumConfigurations`,
`wMaxPacketSize`, ...) and how you call libusb directly; see
[Using Raw libusb](Using-Raw-libusb).

## Synchronous vs asynchronous

- **Synchronous** calls (`writeControl`, `readBulk`, `writeBulk`) block until
  the transfer completes, fails or times out.
- **Asynchronous** transfers (`Transfer(T)`) complete later, and their callbacks
  run **inside `ctx.handleEvents()`**. Nothing happens unless some thread
  calls it.

`handleEvents` blocks until an event is processed or libusb's internal 60 s
timeout expires. Wake it from another thread with
`libusb_interrupt_event_handler(ctx.raw)`.

## Threading

libusb is thread safe: separate threads may do synchronous I/O on the same
handle, and a dedicated thread may run `handleEvents`. zusb adds no locking of
its own, so do not mutate the same `Device.Handle` (claiming/releasing) from
several threads at once.
