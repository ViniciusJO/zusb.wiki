# Device Classes

Class codes let the OS drive a device with a generic driver, without vendor
software. They appear in the device descriptor (`classCode()`) and in each
interface descriptor (`bInterfaceClass`).

- `bDeviceClass = 0x00`: "look at each interface". Most composite devices.
- `0xef / 0x02 / 0x01` (Miscellaneous / Common / IAD): interfaces are grouped
  with Interface Association Descriptors, typical for webcams and audio.

| Code | Class | Examples | Level |
|---|---|---|---|
| `0x00` | Per interface | Composite devices | Device |
| `0x01` | Audio | Headsets, sound cards | Interface |
| `0x02` | Communications (CDC) | Modems, serial, Ethernet | Both |
| `0x03` | HID | Keyboards, mice, gamepads | Interface |
| `0x05` | Physical | Force feedback | Interface |
| `0x06` | Image | PTP cameras | Interface |
| `0x07` | Printer | Printers | Interface |
| `0x08` | Mass Storage | Flash drives, card readers | Interface |
| `0x09` | Hub | Hubs, root hubs | Device |
| `0x0a` | CDC Data | Data half of CDC | Interface |
| `0x0b` | Smart Card | Card readers | Interface |
| `0x0e` | Video (UVC) | Webcams | Interface |
| `0x0f` | Personal Healthcare | Medical devices | Interface |
| `0x10` | Audio/Video | AV devices | Interface |
| `0x11` | Billboard | Alt mode info | Device |
| `0xdc` | Diagnostic | Debug devices | Both |
| `0xe0` | Wireless Controller | Bluetooth adapters | Interface |
| `0xef` | Miscellaneous | IAD composites | Both |
| `0xfe` | Application Specific | DFU, IrDA, USBTMC | Interface |
| `0xff` | Vendor Specific | Custom protocols | Both |

## Filtering by class

Device level:

```zig
const descriptor = try device.deviceDescriptor();
if (descriptor.classCode() == 0x09) {
    // hub
}
```

Interface level, which is what matters for composite devices:

```zig
fn hasInterfaceClass(device: zusb.Device, class: u8) bool {
    const config = device.configDescriptor(0) catch return false;
    defer config.deinit();

    var interfaces = config.interfaces();
    while (interfaces.next()) |interface| {
        var alts = interface.descriptors();
        while (alts.next()) |alt| {
            if (alt.descriptor.bInterfaceClass == class) return true;
        }
    }
    return false;
}
```

`example/find_devices.zig` filters by vendor, product and class:

```sh
cd example
zig build find_devices -- --class 0x09
```

## Class notes

- **HID (`0x03`)**: reports go over an interrupt IN endpoint; the layout is
  described by the report descriptor whose length is in the HID descriptor
  (`Constants.dt_hid`). Claiming detaches the system's input driver.
- **Mass Storage (`0x08`)**: Bulk-Only Transport, SCSI commands wrapped in
  31 byte CBWs over bulk OUT, data, then 13 byte CSWs on bulk IN.
- **CDC (`0x02` + `0x0a`)**: a control interface (line coding via class
  requests `0x21`) and a data interface with bulk endpoints.
- **Video (`0x0e`)**: control interface plus streaming interface whose
  alternate settings carry isochronous endpoints, see
  [Isochronous Transfers](Isochronous-Transfers).
- **Vendor (`0xff`)**: anything goes; protocol knowledge comes from the
  vendor or from reverse engineering (usbmon / Wireshark).
