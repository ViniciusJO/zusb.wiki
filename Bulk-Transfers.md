# Bulk Transfers

Bulk transfers move large amounts of data when correctness matters more than
timing: mass storage, printers, scanners, network adapters and most custom
protocols. Only Full Speed and faster devices have bulk endpoints.

- CRC checks and hardware retries mean you never receive corrupted data; at
  worst you get an error or a timeout.
- No bandwidth is reserved: bulk is fastest on an idle bus and slows down
  when isochronous or interrupt traffic is present.
- Packets are 64 bytes (Full Speed), 512 (High Speed) or 1024 (SuperSpeed).

## API

```zig
pub fn readBulk(self: *Device.Handle, endpoint: u8, buf: []u8, timeout_ms: u64) (error{Overflow} || Error)!usize
pub fn writeBulk(self: *Device.Handle, endpoint: u8, buf: []const u8, timeout_ms: u64) (error{Overflow} || Error)!usize
```

Both return the number of bytes moved. The interface owning the endpoint must
be claimed first.

## Example

```zig
var handle = (try ctx.openDeviceWithVidPid(0x2df0, 0x0007)) orelse return error.DeviceNotFound;
defer handle.deinit();

try handle.claimInterface(0);

const written = try handle.writeBulk(0x01, "ping", 1000); // OUT: bit 7 clear

var reply: [512]u8 = undefined;
const read = try handle.readBulk(0x82, &reply, 1000);     // IN: bit 7 set
std.debug.print("sent {d}, got {x}\n", .{ written, reply[0..read] });
```

## Behaviour details

- **Short reads are normal.** A read ends at the first packet shorter than
  `wMaxPacketSize`; always slice the buffer with the returned count.
- **Size reads to the packet size.** If the device sends a 512 byte packet
  into a 100 byte buffer, the transfer fails with `error.Overflow`. Use
  buffers that are multiples of `wMaxPacketSize`.
- **Partial data on timeout.** If some bytes arrived before the timeout, zusb
  returns that count instead of `error.Timeout`.
- **Timeout 0** means wait forever.

## Errors

| Error | Cause |
|---|---|
| `InvalidParam` | Wrong direction bit for the call |
| `Overflow` | Device sent more than the buffer holds; or buffer/timeout too large to cast |
| `Timeout` | Nothing arrived (device kept NAKing) |
| `Pipe` | Endpoint halted (STALL) |
| `NoDevice` | Device unplugged |
| `Io` | Transfer failed at a low level |

## Reading in a loop

```zig
var buffer: [4096]u8 = undefined;
while (running) {
    const read = handle.readBulk(0x82, &buffer, 100) catch |e| switch (e) {
        error.Timeout => continue,
        else => return e,
    };
    try process(buffer[0..read]);
}
```

## Example program

```sh
cd example
zig build bulk_transfer -- <vid:pid> <interface> --out 0x01 cafe --in 0x81 64
```

The example claims with `claimAutoDeatachableInterface`, so any kernel driver
is re-attached on release.
