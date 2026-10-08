# Descriptors

Descriptors are small binary structures through which a device describes
itself. They all start with the same header:

| Offset | Field | Meaning |
|---|---|---|
| 0 | `bLength` | Size of this descriptor in bytes |
| 1 | `bDescriptorType` | Kind of descriptor |

The uniform header lets software walk a byte stream of descriptors and skip
the ones it does not understand: read `bLength`, jump ahead.

## Descriptor types

| Type | Value | Notes |
|---|---|---|
| Device | `0x01` | One per device |
| Configuration | `0x02` | Header of a configuration block |
| String | `0x03` | UTF-16LE text; index 0 holds the language id list |
| Interface | `0x04` | One per alternate setting |
| Endpoint | `0x05` | One per endpoint of an alternate setting |
| Interface Association (IAD) | `0x0b` | Groups the interfaces of one function |
| BOS | `0x0f` | Binary Object Store, device capabilities |
| Device Capability | `0x10` | Lives inside the BOS |
| **HID** | `0x21` | `zusb.Constants.dt_hid` |
| HID Report | `0x22` | Fetched separately |
| Hub | `0x29` | USB 2 hub class descriptor |
| SuperSpeed Endpoint Companion | `0x30` | Follows each endpoint on SuperSpeed devices |

## Device descriptor

18 bytes, one per device.

| Field | Meaning | zusb |
|---|---|---|
| `bcdUSB` | Spec version in BCD | `d.descriptor.bcdUSB` |
| `bDeviceClass` | Class, `0x00` = per interface | `d.classCode()` |
| `bDeviceSubClass` | Subclass | `d.subClassCode()` |
| `bDeviceProtocol` | Protocol | `d.descriptor.bDeviceProtocol` |
| `bMaxPacketSize0` | Endpoint 0 packet size (8/16/32/64; 9 = 512 on SuperSpeed) | `d.descriptor.bMaxPacketSize0` |
| `idVendor` | Vendor id (USB-IF) | `d.vendorId()` |
| `idProduct` | Product id | `d.productId()` |
| `bcdDevice` | Device release | `d.descriptor.bcdDevice` |
| `iManufacturer`, `iProduct`, `iSerialNumber` | String indexes, 0 = none | `d.descriptor.i*` |
| `bNumConfigurations` | Number of configurations | `d.descriptor.bNumConfigurations` |

```zig
const d = try device.deviceDescriptor();
std.debug.print("{x:0>4}:{x:0>4} USB {x}.{x:0>2}, {d} configuration(s)\n", .{
    d.vendorId(),
    d.productId(),
    d.descriptor.bcdUSB >> 8,
    d.descriptor.bcdUSB & 0xff,
    d.descriptor.bNumConfigurations,
});
```

`Device.Descriptor` is a plain value; nothing to free.

## Configuration descriptor

A configuration is a full operating mode: which interfaces exist and how much
power the device draws. Most devices have one.

| Field | Meaning |
|---|---|
| `wTotalLength` | Bytes of the whole block (config + interfaces + endpoints + class descriptors) |
| `bNumInterfaces` | Interfaces, not counting alternate settings |
| `bConfigurationValue` | Value used by `SET_CONFIGURATION` |
| `iConfiguration` | String index |
| `bmAttributes` | Bit 6 self-powered, bit 5 remote wakeup, bit 7 always 1 |
| `MaxPower` | Max current in **2 mA** units (USB 2) or **8 mA** units (SuperSpeed) |

libusb parses the whole block into a tree; `ConfigDescriptor` wraps it and
owns libusb memory:

```zig
const config = try device.configDescriptor(0); // index, not bConfigurationValue
defer config.deinit();

std.debug.print("{d} interface(s), {d} mA\n", .{
    config.descriptor.bNumInterfaces,
    @as(u32, config.descriptor.MaxPower) * 2,
});
```

`configDescriptor` takes an **index** in `0 .. bNumConfigurations - 1`. Out
of range gives `error.NotFound`.

## Interface descriptor

9 bytes, one per **alternate setting** of each interface.

| Field | Meaning |
|---|---|
| `bInterfaceNumber` | Interface number, shared by all its alternate settings |
| `bAlternateSetting` | Which alternate setting this is |
| `bNumEndpoints` | Endpoints, **excluding** endpoint 0 |
| `bInterfaceClass`, `bInterfaceSubClass`, `bInterfaceProtocol` | Function of the interface, see [Device Classes](Device-Classes) |
| `iInterface` | String index |

In zusb an interface iterates over its alternate settings:

```zig
var interfaces = config.interfaces();
while (interfaces.next()) |interface| {
    std.debug.print("interface {d}\n", .{interface.number()});

    var alt_settings = interface.descriptors();
    while (alt_settings.next()) |alt| {
        const raw = alt.descriptor.*;
        std.debug.print("  alt {d}: class 0x{x:0>2}, {d} endpoint(s)\n", .{
            raw.bAlternateSetting,
            raw.bInterfaceClass,
            raw.bNumEndpoints,
        });
    }
}
```

### Class specific descriptors

Between an interface descriptor and its endpoints, classes add their own
descriptors (HID, audio, video, CDC). libusb keeps the bytes it does not parse
in `extra` / `extra_length`. Finding the HID descriptor:

```zig
const raw = alt.descriptor.*;
if (raw.extra != null and raw.extra_length > 0) {
    const extra = raw.extra[0..@intCast(raw.extra_length)];
    var offset: usize = 0;
    while (offset + 2 <= extra.len) {
        const length = extra[offset];
        if (length < 2 or offset + length > extra.len) break;

        if (extra[offset + 1] == zusb.Constants.dt_hid) {
            const hid = extra[offset .. offset + length];
            const bcd_hid = std.mem.readInt(u16, hid[2..4], .little);
            const report_length = std.mem.readInt(u16, hid[7..9], .little);
            _ = .{ bcd_hid, report_length };
        }
        offset += length;
    }
}
```

Full program: `example/hid_descriptors.zig`.

## Endpoint descriptor

7 bytes, one per endpoint.

| Field | Meaning | zusb |
|---|---|---|
| `bEndpointAddress` | Bit 7 direction, bits 3..0 number | `address()`, `direction()`, `number()` |
| `bmAttributes` | Bits 1..0 type, 3..2 sync, 5..4 usage | `transferType()` |
| `wMaxPacketSize` | Bits 10..0 size, 12..11 extra transactions per microframe | `descriptor.*.wMaxPacketSize` |
| `bInterval` | Polling interval | `interval()` |

Details in [Endpoints and Packets](Endpoints-and-Packets).

## String descriptors

Text (manufacturer, product, serial, interface names) is stored separately and
referenced by index. Strings are UTF-16LE; index 0 lists the supported
language ids (`0x0409` = English, US). zusb does not wrap them yet: see
[Using Raw libusb](Using-Raw-libusb#string-descriptors).

## Dumping the whole tree

`example/descriptor_tree.zig` prints everything, like a compact `lsusb -v`:

```
Bus 003 Device 004 Port 6: ID 2b7e:c668
  class 0xef (Miscellaneous) subclass 0x02
  bcdUSB 2.01  max packet (ep0) 64  configurations 1
  Configuration #0: value 1, 2 interface(s), max power 500mA
    Interface 0
      Alt setting 0: class 0x0e (Video) subclass 0x01 protocol 0x00, 1 endpoint(s)
        Endpoint 0x87: number 7, IN  interrupt, interval 8, max packet 16
    Interface 1
      Alt setting 0: class 0x0e (Video) subclass 0x02 protocol 0x00, 0 endpoint(s)
      Alt setting 1: class 0x0e (Video) subclass 0x02 protocol 0x00, 1 endpoint(s)
        Endpoint 0x81: number 1, IN  isochronous, interval 1, max packet 192
```

> Alternate settings with zero endpoints must be skipped before calling
> `endpointDescriptors()`; see [Known Issues](Known-Issues).
