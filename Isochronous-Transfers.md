# Isochronous Transfers

Isochronous endpoints get a fixed slot every frame or microframe. They trade
reliability for timing: a corrupted packet is **not retried**, it is reported
as failed and the stream moves on. That is the right trade for audio and
video, where late data is as useless as lost data.

## Concepts

- A transfer is a sequence of **packets**, one per service interval, each with
  its own length and status.
- `bmAttributes` bits 3..2: **synchronisation type** (none, asynchronous,
  adaptive, synchronous). Bits 5..4: **usage** (data, feedback, implicit
  feedback).
- Isochronous endpoints normally live in a non-zero **alternate setting**.
  Alternate setting 0 has no endpoints so an idle device reserves no
  bandwidth. Higher settings offer bigger packets; pick the smallest that
  fits. See [Interfaces and Kernel Drivers](Interfaces-and-Kernel-Drivers#alternate-settings).

## The Transfer(T) API

Isochronous I/O is asynchronous. zusb provides the generic `Transfer(T)`,
where `T` is the type of your callback state.

```zig
pub fn fillIsochronous(
    allocator: Allocator,
    handle: *Device.Handle,
    endpoint: u8,
    packet_size: u16,
    num_packets: u16,
    callback: *const fn (*T, []const u8) void,
    user_data: *T,
    timeout: u64,
) !*Self
```

| Method | Effect |
|---|---|
| `submit()` | Queue the transfer (no-op once `cancel` was called) |
| `cancel()` | Stop resubmission and cancel the in-flight transfer |
| `isActive()` | `true` while a submission is in flight |
| `buffer()` | Whole transfer buffer (`packet_size * num_packets` bytes) |
| `deinit()` | Free the libusb transfer, the buffer and the object |

## Lifecycle

```
fillIsochronous ─▶ submit ─▶ [handleEvents ─▶ callback per packet ─▶ auto resubmit]* ─▶ cancel ─▶ handleEvents until !isActive ─▶ deinit
```

1. On completion, every **completed** packet is passed to your callback as a
   slice trimmed to the bytes received. Failed packets are skipped.
2. The transfer then **resubmits itself**.
3. A transfer that ends with a non-completed status (error, timeout, stall,
   cancelled) is not resubmitted and becomes inactive.
4. Callbacks run only inside `ctx.handleEvents()`.

## Example

```zig
const Stats = struct {
    packets: usize = 0,
    bytes: usize = 0,

    fn onPacket(self: *Stats, data: []const u8) void {
        self.packets += 1;
        self.bytes += data.len;
    }
};
const IsoTransfer = zusb.Transfer(Stats);

try handle.claimAutoDeatachableInterface(1); // driver comes back on release
try handle.setInterfaceAltSetting(1, 1);
defer handle.setInterfaceAltSetting(1, 0) catch {};

var stats: Stats = .{};
const transfer = try IsoTransfer.fillIsochronous(
    allocator, &handle,
    0x81, // IN endpoint
    192,  // bytes per packet, <= wMaxPacketSize of the chosen alt setting
    8,    // packets per transfer
    Stats.onPacket, &stats,
    1000, // timeout in ms
);
defer transfer.deinit();

try transfer.submit();
while (running and transfer.isActive()) try ctx.handleEvents();

transfer.cancel() catch |e| switch (e) {
    error.NotFound => {}, // nothing in flight
    else => return e,
};
while (transfer.isActive()) try ctx.handleEvents();
```

Always check `isActive()` in the loop: if the transfer failed and stopped,
`handleEvents` would otherwise block for up to 60 s with nothing pending.

## Sizing

- `packet_size` should not exceed the endpoint's `wMaxPacketSize` (times
  transactions per microframe on High Speed).
- `packet_size * num_packets` is computed as `u16`, keep it ≤ 65535.
- More packets per transfer means fewer callbacks but more latency. For
  continuous streaming without gaps, keep **two or more** transfers in flight
  (one `Transfer` object each).

## Class negotiation

Many classes stream nothing until negotiated. A UVC webcam needs
`VS_PROBE_CONTROL` / `VS_COMMIT_CONTROL` class requests before frames flow;
USB audio needs the sample rate set. Without that, packets complete with
zero bytes, which still shows the machinery working.

## Example program

```sh
cd example
zig build isochronous_transfer -- <vid:pid> <interface> <alt> <endpoint> [packet_size] [num_packets] [seconds]
zig build isochronous_transfer -- 2b7e:c668 1 1 0x81 192 8 2
```

```
info: streaming endpoint 0x81 for 2s (8 x 192 byte packets, 1536 byte buffer)
info: 15968 packet(s), 0 empty, 191616 byte(s) in 2000ms (93.6 KiB/s)
```

> Running this on a webcam detaches `uvcvideo`. Because that driver binds the
> streaming interface through the control interface, run
> `usbreset vvvv:pppp` afterwards to restore the camera.
