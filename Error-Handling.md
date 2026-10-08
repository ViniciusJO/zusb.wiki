# Error Handling

libusb reports failures as negative integers. zusb turns them into the Zig
error set `zusb.Error.Error`, so you handle them with `try`, `catch` and
`switch`.

## Mapping

| zusb error | libusb code | Typical cause |
|---|---|---|
| `Io` | `LIBUSB_ERROR_IO` (-1) | Low level I/O failure, flaky cable or hub |
| `InvalidParam` | `LIBUSB_ERROR_INVALID_PARAM` (-2) | Wrong endpoint direction, bad argument |
| `Access` | `LIBUSB_ERROR_ACCESS` (-3) | No permission, see [Linux Permissions](Linux-Permissions) |
| `NoDevice` | `LIBUSB_ERROR_NO_DEVICE` (-4) | Device unplugged |
| `NotFound` | `LIBUSB_ERROR_NOT_FOUND` (-5) | Not claimed, index out of range, nothing to cancel |
| `Busy` | `LIBUSB_ERROR_BUSY` (-6) | Interface held by another program or driver |
| `Timeout` | `LIBUSB_ERROR_TIMEOUT` (-7) | Device kept NAKing |
| `Overflow` | `LIBUSB_ERROR_OVERFLOW` (-8) | Device sent more than the buffer holds; also zusb cast overflows |
| `Pipe` | `LIBUSB_ERROR_PIPE` (-9) | STALL: unsupported request or halted endpoint |
| `Interrupted` | `LIBUSB_ERROR_INTERRUPTED` (-10) | System call interrupted |
| `OutOfMemory` | `LIBUSB_ERROR_NO_MEM` (-11) | Allocation failed |
| `NotSupported` | `LIBUSB_ERROR_NOT_SUPPORTED` (-12) | Not available on this platform/driver |
| `Other` | `LIBUSB_ERROR_OTHER` (-99) and unknown codes | Anything else |
| `BadDescriptor` | none | Reserved, never produced |

Handle I/O functions (`writeControl`, `readBulk`, `writeBulk`) return
`error{Overflow} || Error`: `Overflow` also covers a buffer or timeout that
does not fit the C types.

## Errors zusb raises itself

Some errors never reach libusb:

| Call | Condition | Error |
|---|---|---|
| `writeControl` | `bmRequestType` bit 7 set | `InvalidParam` |
| `writeControl` | data > 65535 bytes | `Overflow` |
| `readBulk` | endpoint bit 7 clear | `InvalidParam` |
| `writeBulk` | endpoint bit 7 set | `InvalidParam` |
| handle I/O | timeout > `maxInt(c_uint)` | `Overflow` |
| `openDeviceWithVidPid` | no match or no access | returns `null`, not an error |

## Patterns

Retry on timeout, translate the rest:

```zig
const read = handle.readBulk(0x81, &buffer, 500) catch |e| switch (e) {
    error.Timeout => 0,
    error.Pipe => return error.Stalled,
    error.NoDevice => return error.Unplugged,
    else => return e,
};
```

Helpful message for permissions:

```zig
var handle = device.open() catch |e| switch (e) {
    error.Access => {
        std.log.err("no permission for {d}/{d}, add a udev rule", .{ device.busNumber(), device.address() });
        return e;
    },
    else => return e,
};
```

Wrapping raw libusb calls:

```zig
// 0 means success for most libusb calls.
try zusb.Error.failable(libusb.libusb_reset_device(handle.raw));

// Calls that return a count on success.
const rc = libusb.libusb_get_string_descriptor_ascii(handle.raw, index, &buf, buf.len);
if (rc < 0) return zusb.Error.errorFromLibusb(rc);
```

## Recovering from a STALL

A halted bulk or interrupt endpoint keeps returning `error.Pipe` until the
halt is cleared:

```zig
try zusb.Error.failable(libusb.libusb_clear_halt(handle.raw, 0x81));
```

## See it live

```sh
cd example && zig build error_handling
```

```
libusb code -> zusb error
  LIBUSB_ERROR_IO              ( -1) -> error.Io
  ...
errors from real calls
  openDeviceWithVidPid(ffff:fffe) -> null
  configDescriptor(255) -> error.NotFound
  writeControl(IN request type) -> error.InvalidParam
  readBulk(OUT endpoint 0x01) -> error.InvalidParam
  writeBulk(IN endpoint 0x81) -> error.InvalidParam
  writeBulk(timeout > u32) -> error.Overflow
  releaseInterface(0) without claim -> error.NotFound
```
