# Transfer Types

Every endpoint has one of four transfer types, read from bits 1..0 of
`bmAttributes` and exposed as `endpoint.transferType()`.

| | Control | Bulk | Interrupt | Isochronous |
|---|---|---|---|---|
| `Fields.TransferType` | `.Control` | `.Bulk` | `.Interrupt` | `.Isochronous` |
| Direction | Both (endpoint 0) | One way | One way | One way |
| Delivery guaranteed | Yes, retries | Yes, retries | Yes, retries | **No** |
| Bandwidth reserved | A slice | **No** | Yes | Yes |
| Latency | Best effort | None | Bounded by `bInterval` | Fixed |
| Typical use | Setup, commands | Storage, printers, serial | Keyboards, mice, events | Audio, video |
| zusb API | `writeControl` | `readBulk`, `writeBulk` | raw libusb | `Transfer(T)` |
| Page | [Control Transfers](Control-Transfers) | [Bulk Transfers](Bulk-Transfers) | [Interrupt Transfers](Interrupt-Transfers) | [Isochronous Transfers](Isochronous-Transfers) |

## How to choose

- **Need every byte, timing does not matter** → bulk.
- **Small data, must arrive within N ms** → interrupt.
- **Continuous stream, late data is useless** → isochronous.
- **Commands, configuration, small queries** → control.

You rarely choose freely: the device firmware defines its endpoints. The
choice matters when you design firmware, and when interpreting a device's
descriptors to know how to talk to it.

## Polling intervals

`bInterval` is only meaningful for periodic endpoints:

| Endpoint | Speed | Period |
|---|---|---|
| Interrupt | Low / Full | `bInterval` ms (1..255) |
| Interrupt | High / Super | 2^(`bInterval` - 1) × 125 µs (`bInterval` 1..16) |
| Isochronous | Full | 2^(`bInterval` - 1) ms |
| Isochronous | High / Super | 2^(`bInterval` - 1) × 125 µs |

## Picking endpoints from descriptors

```zig
const Endpoints = struct {
    bulk_in: ?u8 = null,
    bulk_out: ?u8 = null,
};

fn findBulkEndpoints(alt: zusb.InterfaceDescriptor.InterfaceDescriptor) Endpoints {
    var found: Endpoints = .{};
    if (alt.descriptor.bNumEndpoints == 0) return found;

    var endpoints = alt.endpointDescriptors();
    while (endpoints.next()) |endpoint| {
        if (endpoint.transferType() != .Bulk) continue;
        switch (endpoint.direction()) {
            .In => found.bulk_in = endpoint.address(),
            .Out => found.bulk_out = endpoint.address(),
        }
    }
    return found;
}
```
