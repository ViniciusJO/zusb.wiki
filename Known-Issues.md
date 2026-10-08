# Known Issues

zusb is a work-in-progress port of rusb. This page lists current bugs and
gaps with workarounds.

## Bugs

### Context.openDeviceWithFd does not compile

`src/context.zig` passes `*T` where `libusb_wrap_sys_device` expects
`[*c]?T`. Any call fails to compile.

Workaround:

```zig
var raw_handle: ?*libusb.libusb_device_handle = null;
try zusb.failable(libusb.libusb_wrap_sys_device(ctx.raw, fd, &raw_handle));
var handle: zusb.Device.Handle = .{ .ctx = &ctx, .raw = raw_handle.?, .interfaces = 0 };
```

Fix: declare `var device_handle: ?*clibusb.libusb_device_handle = null;` and
use `device_handle.?` when constructing.

### endpointDescriptors panics on alternate settings without endpoints

libusb sets the endpoint array pointer to NULL when `bNumEndpoints == 0`, and
slicing a NULL C pointer panics in safe builds.

Workaround:

```zig
if (alt.descriptor.bNumEndpoints == 0) continue;
var endpoints = alt.endpointDescriptors();
```

Fix: return an empty iterator when `bNumEndpoints == 0`.

### EndpointDescriptor.number masks with 0x07

Endpoint numbers are 4 bits (`0x0f`); endpoints 8 to 15 get the wrong number.

Workaround: `endpoint.address() & 0x0f`.

### Transfer.fillInterrupt does not compile

It references `Allocator.err.Error` and `handle.handle`, and its callback
signature does not match the stored field.

Workaround: use `libusb_interrupt_transfer`, see
[Interrupt Transfers](Interrupt-Transfers).

### PacketDescriptor.status always returns Other

Packet statuses are `LIBUSB_TRANSFER_*` values (positive), but they are fed
to `errorFromLibusb`, which expects negative error codes.

Workaround: compare `packet.descriptor.status` with
`libusb.LIBUSB_TRANSFER_*`.

### fillIsochronous size arithmetic

`packet_size * num_packets` is computed in `u16`: above 65535 it overflows
(panic in safe builds). Also, if allocating the libusb transfer or the object
fails, the buffer is leaked.

Workaround: keep the product at or below 65535; use several transfers for
more buffering.

### Exposed libusb module conflicts with zusb

`build.zig` registers the translated header as a public `libusb` module
(`libusb.addModule("libusb")`), but hands zusb a separate instance
(`libusb.createModule()`). Importing `zusb_dep.module("libusb")` next to
`zusb` therefore fails:

```
error: file exists in modules 'libusb' and 'libusb0'
```

Workaround: `zusb_mod.import_table.get("libusb").?`.

Fix: pass `libusb_mod` (the one created with `addModule`) in the `imports`
of the `zusb` module.

## Gaps

| Missing | Use instead |
|---|---|
| IN control transfers | `libusb_control_transfer` |
| String descriptors | `libusb_get_string_descriptor_ascii` |
| Interrupt transfers | `libusb_interrupt_transfer` |
| Configuration get/set | `libusb_get_configuration`, `libusb_set_configuration` |
| Clear halt, reset | `libusb_clear_halt`, `libusb_reset_device` |
| Device speed, port path | `libusb_get_device_speed`, `libusb_get_port_numbers` |
| Hotplug | `libusb_hotplug_register_callback` |
| Logging / version | `libusb_set_option`, `libusb_get_version` |
| `options.zig` export | Separate module, or `libusb_set_option(null, ...)` |

All of these are shown in [Using Raw libusb](Using-Raw-libusb).

## Behaviour to be aware of

- `claimInterface` detaches kernel drivers and never re-attaches them; use
  `claimAutoDeatachableInterface` for automatic re-attach.
- `claimAutoDeatachableInterface` turns auto detach on for the whole handle,
  so later plain `claimInterface` calls on it re-attach on release too.
- The method name is spelled `claimAutoDeatachableInterface` (sic).
- `openDeviceWithVidPid` returns `null` both when the device is missing and
  when it cannot be opened.
- `handleEvents` blocks up to 60 s when nothing is pending.
- `ctx.devices()` stores `*Context`: do not move the context while lists,
  devices or handles exist.
