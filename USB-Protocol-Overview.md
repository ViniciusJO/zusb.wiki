# USB Protocol Overview

This page covers the foundations: who talks to whom, how devices are
organised on the bus, how fast they go and what happens when one is plugged
in. Each section ends with the zusb API that exposes the concept.

## Host-centric and polled

- Each bus has exactly **one host**: your computer's host controller.
- **Devices never speak first.** Every transfer is started by the host; even
  "interrupt" data is collected by the host polling the device on a schedule.
- A device exposes **endpoints**, numbered one-way data sinks or sources.
  All communication is a transfer between the host and one endpoint.
- A device describes itself through **descriptors** (see [Descriptors](Descriptors)).
- Endpoints are grouped into **interfaces**, one per function (keyboard, video
  stream, serial port), and interfaces into a **configuration**.

```
Host (your program -> zusb -> libusb -> OS -> host controller)
 │
 └── Device
      └── Configuration (one active at a time)
           ├── Interface 0
           │    └── Alternate setting 0 ── Endpoint 0x81 (IN, interrupt)
           └── Interface 1
                ├── Alternate setting 0 ── (no endpoints, zero bandwidth)
                └── Alternate setting 1 ── Endpoint 0x82 (IN, isochronous)

Endpoint 0 (control) always exists and belongs to the device as a whole.
```

| USB concept | zusb type |
|---|---|
| Library session | `Context` |
| Attached devices | `Device.List`, `Device` |
| Device descriptor | `Device.Descriptor` |
| Configuration | `ConfigDescriptor` |
| Interface / alternate setting | `InterfaceDescriptor` / `InterfaceDescriptor.InterfaceDescriptor` |
| Endpoint | `EndpointDescriptor` |
| Open device | `Device.Handle` |
| Asynchronous transfer | `Transfer(T)` |

## Topology: buses, hubs, ports and addresses

Every host controller drives one **bus**, rooted at a **root hub** built into
the controller. Devices hang from hub **ports**; hubs can be chained into a
tree.

```
Bus 3
└── Root hub (address 1)            port 0 (no parent port)
     ├── port 4: Card reader        (address 2)
     ├── port 5: Fingerprint reader (address 3)
     ├── port 6: Webcam             (address 4)
     └── port 10: Bluetooth         (address 5)
```

- Up to **127 devices per bus**; address 0 is reserved for a device being
  enumerated.
- At most **7 tiers**: root hub, up to 5 external hubs, then the device.
- Addresses are assigned at enumeration and usually **change on replug**.
  Identify devices by vendor id, product id and serial number, or by the
  physical port path.
- A USB 3 controller shows every socket **twice**: on a USB 2 bus and on a
  SuperSpeed bus. That is why root hubs come in pairs (`1d6b:0002` and
  `1d6b:0003`).

**In zusb:**

```zig
std.debug.print("bus {d} address {d} port {d}\n", .{
    device.busNumber(),  // which host controller
    device.address(),    // 1..127
    device.portNumber(), // port on the parent hub, 0 for root hubs
});
```

## Speeds and time base

| Name | Rate | USB version | Time base |
|---|---|---|---|
| Low Speed | 1.5 Mbit/s | 1.0 | 1 ms frame |
| Full Speed | 12 Mbit/s | 1.1 | 1 ms frame |
| High Speed | 480 Mbit/s | 2.0 | 125 µs microframe |
| SuperSpeed | 5 Gbit/s | 3.0 / 3.2 Gen 1 | 125 µs bus interval |
| SuperSpeed+ | 10 / 20 Gbit/s | 3.1 / 3.2 Gen 2, Gen 2x2 | 125 µs bus interval |

The host splits time into **frames** (1 ms) or **microframes** (125 µs),
each started by a Start-of-Frame packet, and schedules work in this order:

1. **Isochronous** and **interrupt** transfers: reserved, guaranteed time
   (up to 90% of a Full Speed frame, 80% of a High Speed microframe).
2. **Control** transfers: a guaranteed slice of the rest.
3. **Bulk** transfers: whatever is left.

So an endpoint's transfer type is a promise about **timing**, not only about
data size. See [Transfer Types](Transfer-Types).

`bcdUSB` in the device descriptor is the specification the device claims
(`0x0200` = USB 2.0), not the speed it is running at.

## Enumeration

What the host does when a device is plugged in:

1. **Attach**: the hub sees a voltage change and reports it. Pull-up
   resistors tell Low from Full Speed; High Speed is negotiated during reset.
2. **Reset**: the device now answers on **address 0**, endpoint 0.
3. **First read**: `GET_DESCRIPTOR(Device)`, 8 bytes, to learn
   `bMaxPacketSize0`.
4. **`SET_ADDRESS(n)`**: from now on the device uses address `n`.
5. **Full reads**: the 18 byte device descriptor, every configuration block
   (first 9 bytes for `wTotalLength`, then all of it), string descriptors.
6. **`SET_CONFIGURATION(value)`**: the endpoints become active.
7. **Driver binding**: the OS matches ids and class codes against its drivers,
   one driver per interface.

By the time zusb sees a device, all of this has happened and the OS has
cached the descriptors. That is why `device.deviceDescriptor()` and
`device.configDescriptor()` work **without opening the device**.

## Where to go next

- [Descriptors](Descriptors): what the host read in steps 3 to 5
- [Endpoints and Packets](Endpoints-and-Packets): how data actually moves
