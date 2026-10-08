# API Reference

All types are reached through the module root:

```zig
const zusb = @import("zusb");
```

`Error` below means `zusb.Error.Error`. Source links point to
[`src/`](https://github.com/ViniciusJO/zusb/tree/main/src).

- [Context](#context)
- [DeviceList](#devicelist)
- [Device](#device)
- [DeviceDescriptor](#devicedescriptor)
- [ConfigDescriptor](#configdescriptor)
- [InterfaceDescriptor](#interfacedescriptor)
- [EndpointDescriptor](#endpointdescriptor)
- [DeviceHandle](#devicehandle)
- [Transfer](#transfer)
- [PacketDescriptor](#packetdescriptor)
- [Error](#error)
- [Fields](#fields)
- [Constants](#constants)
- [Options](#options)

---

## Context

`zusb.Context`, [src/context.zig](https://github.com/ViniciusJO/zusb/blob/main/src/context.zig)

| Field | Type |
|---|---|
| `raw` | `*libusb_context` |

### `init() Error!Context`
Creates a libusb session (`libusb_init`).

### `deinit(self: Context) void`
Destroys the session. Call after every child object is released.

### `devices(self: *Context) Error!DeviceList`
Snapshot of the attached devices. Same as `DeviceList.init(self)`.

### `openDeviceWithVidPid(self: *Context, vendor_id: u16, product_id: u16) Error!?DeviceHandle`
Opens the first device matching the ids. Returns `null` when none matches
**or** it cannot be opened (permissions).

### `openDeviceWithFd(self: *Context, fd: isize) Error!DeviceHandle`
Wraps an already opened OS device file (`libusb_wrap_sys_device`). Currently
does not compile, see [Known Issues](Known-Issues#contextopendevicewithfd-does-not-compile).

### `handleEvents(self: Context) Error!void`
Processes pending asynchronous events, running transfer callbacks. Blocks
until an event is handled or libusb's 60 s timeout elapses.

---

## DeviceList

`zusb.DeviceList`, [src/device_list.zig](https://github.com/ViniciusJO/zusb/blob/main/src/device_list.zig)

| Field | Type | Meaning |
|---|---|---|
| `ctx` | `*Context` | Owning context |
| `list` | `[*c]?*libusb_device` | Raw list |
| `len` | `usize` | Number of devices |

### `init(ctx: *Context) Error!DeviceList`
### `deinit(self: DeviceList) void`
Frees the list. Devices taken from it stay valid.

### `devices(self: DeviceList) Devices`
Returns an iterator. Can be called repeatedly; each call starts over.

### `Devices.next(self: *Devices) ?Device`
Next device, with a **new reference**: call `device.deinit()`.

---

## Device

`zusb.Device`, [src/device.zig](https://github.com/ViniciusJO/zusb/blob/main/src/device.zig)

| Field | Type |
|---|---|
| `ctx` | `*Context` |
| `raw` | `*libusb_device` |

| Function | Returns | Notes |
|---|---|---|
| `deinit(self)` | `void` | Drops this reference |
| `deviceDescriptor(self)` | `Error!DeviceDescriptor` | Cached, no open needed |
| `configDescriptor(self, config_index: u8)` | `Error!ConfigDescriptor` | Index, not value. `NotFound` when out of range |
| `busNumber(self)` | `u8` | |
| `portNumber(self)` | `u8` | `0` for root hubs |
| `address(self)` | `u8` | 1..127 |
| `open(self)` | `Error!DeviceHandle` | `Access`, `NoDevice`, `NotSupported` |

---

## DeviceDescriptor

`zusb.DeviceDescriptor`, [src/device_descriptor.zig](https://github.com/ViniciusJO/zusb/blob/main/src/device_descriptor.zig)

| Field | Type |
|---|---|
| `descriptor` | `libusb_device_descriptor` (value) |

| Function | Returns | Raw field |
|---|---|---|
| `classCode(self)` | `u8` | `bDeviceClass` |
| `subClassCode(self)` | `u8` | `bDeviceSubClass` |
| `vendorId(self)` | `u16` | `idVendor` |
| `productId(self)` | `u16` | `idProduct` |

Other fields: `descriptor.bcdUSB`, `bDeviceProtocol`, `bMaxPacketSize0`,
`bcdDevice`, `iManufacturer`, `iProduct`, `iSerialNumber`,
`bNumConfigurations`.

---

## ConfigDescriptor

`zusb.ConfigDescriptor`, [src/config_descriptor.zig](https://github.com/ViniciusJO/zusb/blob/main/src/config_descriptor.zig)

| Field | Type |
|---|---|
| `descriptor` | `*libusb_config_descriptor` |

### `deinit(self) void`
Frees the libusb allocated descriptor. Everything borrowed from it becomes
invalid.

### `interfaces(self) Interfaces`
Iterator over the `bNumInterfaces` interfaces.

### `Interfaces.next(self: *Interfaces) ?InterfaceDescriptor`

Raw fields: `bConfigurationValue`, `bNumInterfaces`, `bmAttributes`,
`MaxPower`, `iConfiguration`, `wTotalLength`, `extra`.

---

## InterfaceDescriptor

`zusb.InterfaceDescriptor`, [src/interface_descriptor.zig](https://github.com/ViniciusJO/zusb/blob/main/src/interface_descriptor.zig)

The file struct represents one **interface** (all its alternate settings).

| Function | Returns |
|---|---|
| `number(self)` | `u8`, the `bInterfaceNumber` |
| `descriptors(self)` | `InterfaceDescriptors` iterator over alternate settings |

### `InterfaceDescriptors.next(self: *InterfaceDescriptors) ?InterfaceDescriptor.InterfaceDescriptor`

### `InterfaceDescriptor.InterfaceDescriptor` (an alternate setting)

| Field | Type |
|---|---|
| `descriptor` | `*const libusb_interface_descriptor` |

| Function | Returns |
|---|---|
| `endpointDescriptors(self)` | `EndpointDescriptors` iterator |

> Check `descriptor.bNumEndpoints != 0` before calling
> `endpointDescriptors`, see [Known Issues](Known-Issues).

### `EndpointDescriptors.next(self: *EndpointDescriptors) ?EndpointDescriptor`

Raw fields of an alternate setting: `bInterfaceNumber`, `bAlternateSetting`,
`bNumEndpoints`, `bInterfaceClass`, `bInterfaceSubClass`,
`bInterfaceProtocol`, `iInterface`, `extra`, `extra_length`.

---

## EndpointDescriptor

`zusb.EndpointDescriptor`, [src/endpoint_descriptor.zig](https://github.com/ViniciusJO/zusb/blob/main/src/endpoint_descriptor.zig)

| Field | Type |
|---|---|
| `descriptor` | `*const libusb_endpoint_descriptor` |

| Function | Returns | Notes |
|---|---|---|
| `address(self)` | `u8` | `bEndpointAddress` |
| `number(self)` | `u8` | Wrong for 8..15, see [Known Issues](Known-Issues) |
| `direction(self)` | `Fields.Direction` | bit 7 |
| `transferType(self)` | `Fields.TransferType` | `bmAttributes & 3` |
| `interval(self)` | `u8` | `bInterval` |

Raw: `wMaxPacketSize`, `bmAttributes`, `extra`.

---

## DeviceHandle

`zusb.DeviceHandle`, [src/device_handle.zig](https://github.com/ViniciusJO/zusb/blob/main/src/device_handle.zig)

| Field | Type | Meaning |
|---|---|---|
| `ctx` | `*Context` | |
| `raw` | `*libusb_device_handle` | |
| `interfaces` | `u256` | Bit mask of claimed interfaces |

### `deinit(self: *DeviceHandle) void`
Releases every claimed interface, then closes the device.

### `device(self: *DeviceHandle) Device`
The handle's device, with a new reference.

### `claimInterface(self: *DeviceHandle, iface: u8) Error!void`
Detaches a bound kernel driver, claims, sets the mask bit.

### `releaseInterface(self: *DeviceHandle, iface: u8) Error!void`
Releases and clears the mask bit. `NotFound` if not claimed.

### `setInterfaceAltSetting(self: *DeviceHandle, iface: u8, setting: u8) Error!void`
Selects an alternate setting of a claimed interface.

### `writeControl(self, requestType: u8, request: u8, value: u16, index: u16, buf: ?[]const u8, timeout_ms: u64) (error{Overflow} || Error)!usize`
Host-to-device control transfer. `InvalidParam` for IN request types.

### `readBulk(self, endpoint: u8, buf: []u8, timeout_ms: u64) (error{Overflow} || Error)!usize`
Bulk IN. `InvalidParam` for OUT endpoints. Returns partial count on timeout.

### `writeBulk(self, endpoint: u8, buf: []const u8, timeout_ms: u64) (error{Overflow} || Error)!usize`
Bulk OUT. `InvalidParam` for IN endpoints.

---

## Transfer

`zusb.Transfer.Transfer(T)`, [src/transfer.zig](https://github.com/ViniciusJO/zusb/blob/main/src/transfer.zig) (work in progress)

`T` is the type of the callback state.

| Field | Type | Meaning |
|---|---|---|
| `allocator` | `Allocator` | Used for `buf` and the object |
| `buf` | `[]u8` | Transfer buffer |
| `transfer` | `*libusb_transfer` | Raw transfer |
| `callback` | `*const fn (*T, []const u8) void` | Called per completed packet |
| `user_data` | `*T` | Passed to the callback |
| `active` | `bool` | In flight |
| `should_resubmit` | `bool` | Cleared by `cancel` |

### `fillIsochronous(allocator, handle: *DeviceHandle, endpoint: u8, packet_size: u16, num_packets: u16, callback, user_data: *T, timeout: u64) !*Self`
Allocates a buffer of `packet_size * num_packets` (computed as `u16`) and a
libusb transfer with `num_packets` packets.

| Method | Returns |
|---|---|
| `submit(self: *Self)` | `Error!void`, no-op after `cancel` |
| `cancel(self: *Self)` | `Error!void`, `NotFound` if nothing in flight |
| `isActive(self)` | `bool` |
| `buffer(self)` | `[]u8` |
| `deinit(self: *const Self)` | `void` |

`fillInterrupt` exists but does not compile.

---

## PacketDescriptor

`zusb.PacketDescriptor`, [src/packet_descriptor.zig](https://github.com/ViniciusJO/zusb/blob/main/src/packet_descriptor.zig)

### `PacketDescriptors.init(transfer: *libusb_transfer, iter: []libusb_iso_packet_descriptor) PacketDescriptors`
### `PacketDescriptors.next(self: *PacketDescriptors) ?PacketDescriptor`

### `PacketDescriptor`

| Field | Type |
|---|---|
| `transfer` | `*libusb_transfer` |
| `descriptor` | `*libusb_iso_packet_descriptor` |
| `idx` | `usize` |

| Function | Returns |
|---|---|
| `buffer(self)` | `[]u8`, the packet slot trimmed to `actual_length` |
| `isCompleted(self)` | `bool` |
| `status(self)` | `Error`, currently always `Other`, see [Known Issues](Known-Issues) |

---

## Error

`zusb.Error`, [src/error.zig](https://github.com/ViniciusJO/zusb/blob/main/src/error.zig)

### `Error`
```zig
error{ Io, InvalidParam, Access, NoDevice, NotFound, Busy, Timeout,
       Overflow, Pipe, Interrupted, OutOfMemory, NotSupported, BadDescriptor, Other }
```

### `errorFromLibusb(err: c_int) Error`
Maps a `LIBUSB_ERROR_*` code; unknown codes become `Other`.

### `failable(err: c_int) Error!void`
`0` succeeds; anything else becomes the mapped error.

See [Error Handling](Error-Handling).

---

## Fields

`zusb.Fields`, [src/fields.zig](https://github.com/ViniciusJO/zusb/blob/main/src/fields.zig)

```zig
pub const Direction = enum { In, Out };
pub const TransferType = enum { Control, Isochronous, Bulk, Interrupt };
```

---

## Constants

`zusb.Constants`, [src/constants.zig](https://github.com/ViniciusJO/zusb/blob/main/src/constants.zig)

| Name | Value | Meaning |
|---|---|---|
| `dt_hid` | `0x21` | HID class descriptor type |

---

## Options

[src/options.zig](https://github.com/ViniciusJO/zusb/blob/main/src/options.zig), **not re-exported** by `zusb.zig`.

### `disableDeviceDiscovery() Error!void`
Sets `LIBUSB_OPTION_NO_DEVICE_DISCOVERY` on the default options: contexts
created afterwards do not enumerate (device lists are empty). Meant for use
with `openDeviceWithFd` on Android.

To use it, give it a module in your `build.zig`. It shares `error.zig` with
zusb, and a file can belong to only one module per binary, so a program
importing this module cannot also import `zusb`:

```zig
const options_mod = b.createModule(.{
    .root_source_file = zusb_dep.path("src/options.zig"),
    .imports = &.{.{ .name = "libusb", .module = libusb_mod }},
});
```

Alternatively call `libusb_set_option(null, LIBUSB_OPTION_NO_DEVICE_DISCOVERY)`
directly.
