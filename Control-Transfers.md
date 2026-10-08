# Control Transfers

Control transfers carry configuration and commands. They always use
**endpoint 0** and have up to three stages:

```
Setup stage   SETUP token + 8 byte setup packet          (host -> device)
Data stage    0..wLength bytes, direction from bit 7     (optional)
Status stage  zero length packet, opposite direction     (acknowledges the request)
```

## The setup packet

| Offset | Field | Meaning |
|---|---|---|
| 0 | `bmRequestType` | Direction, type, recipient |
| 1 | `bRequest` | Request code |
| 2 | `wValue` | Request specific |
| 4 | `wIndex` | Request specific, often interface or endpoint |
| 6 | `wLength` | Data stage length |

### bmRequestType

```
 bit   7       6 5         4 3 2 1 0
      dir      type        recipient
      0 = host-to-device   00 = standard   00000 = device
      1 = device-to-host   01 = class      00001 = interface
                           10 = vendor     00010 = endpoint
                                           00011 = other
```

| Value | Meaning |
|---|---|
| `0x00` | Standard, OUT, device |
| `0x01` | Standard, OUT, interface |
| `0x02` | Standard, OUT, endpoint |
| `0x80` | Standard, IN, device |
| `0x21` | Class, OUT, interface (HID `SET_REPORT`, CDC `SET_LINE_CODING`) |
| `0xa1` | Class, IN, interface (HID `GET_REPORT`) |
| `0x40` | Vendor, OUT, device |
| `0xc0` | Vendor, IN, device |

## Standard requests

| bRequest | Name | Dir | Purpose |
|---|---|---|---|
| `0x00` | GET_STATUS | IN | Self-powered / remote wakeup / halt status |
| `0x01` | CLEAR_FEATURE | OUT | e.g. clear ENDPOINT_HALT |
| `0x03` | SET_FEATURE | OUT | e.g. DEVICE_REMOTE_WAKEUP |
| `0x05` | SET_ADDRESS | OUT | Enumeration only |
| `0x06` | GET_DESCRIPTOR | IN | `wValue` = type << 8 \| index |
| `0x07` | SET_DESCRIPTOR | OUT | Rarely implemented |
| `0x08` | GET_CONFIGURATION | IN | Current configuration value |
| `0x09` | SET_CONFIGURATION | OUT | Select a configuration |
| `0x0a` | GET_INTERFACE | IN | Current alternate setting |
| `0x0b` | SET_INTERFACE | OUT | Select an alternate setting |
| `0x0c` | SYNCH_FRAME | IN | Isochronous sync |

Never send `SET_ADDRESS`, `SET_CONFIGURATION` or `SET_INTERFACE` as raw
control requests: the OS must track those changes. Use
`setInterfaceAltSetting` for alternate settings.

## writeControl

```zig
pub fn writeControl(
    self: *Device.Handle,
    requestType: u8,
    request: u8,
    value: u16,
    index: u16,
    buf: ?[]const u8,
    timeout_ms: u64,
) (error{Overflow} || Error)!usize
```

Sends a **host-to-device** request and returns the number of data stage bytes
sent.

```zig
// Vendor OUT request with two data bytes.
const sent = try handle.writeControl(
    0x40,             // OUT | vendor | device
    0x01,             // bRequest
    0x0000,           // wValue
    0x0000,           // wIndex
    &.{ 0xab, 0xcd }, // data stage, or null
    1000,             // timeout in ms
);
```

| Error | Cause |
|---|---|
| `InvalidParam` | `requestType` has bit 7 set (IN request) |
| `Overflow` | Data longer than 65535 bytes, or timeout above `c_uint` |
| `Pipe` | Device STALLed: request not supported |
| `Timeout` | No status stage within the timeout |
| `NoDevice` | Device unplugged |

## Device-to-host requests

zusb has no `readControl` yet. Use libusb directly, as shown in
[Using Raw libusb](Using-Raw-libusb#in-control-transfers).

## Example program

```sh
cd example
zig build control_transfer -- <vid:pid> <bmRequestType> <bRequest> <wValue> <wIndex> [hex_data] [timeout_ms]
zig build control_transfer -- 1234:5678 0x40 0x01 0x0000 0x0000 abcd
```
