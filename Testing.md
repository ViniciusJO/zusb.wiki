# Testing

The repository's `test/` folder is a standalone package holding the test
suite.

```sh
cd test
zig build test --summary all   # everything
zig build test-transfer        # one file: test-<module>
zig build -l                   # list the steps
```

## Layout

One test binary per file. `Transfer(T)` exports C callback symbols, so
instantiating it from several files in one binary would clash.

| File | Covers | Hardware |
|---|---|---|
| `error_test.zig` | `errorFromLibusb`, `failable`, error set | No |
| `fields_test.zig` | `Direction`, `TransferType` | No |
| `constants_test.zig` | `dt_hid` | No |
| `options_test.zig` | `disableDeviceDiscovery` | No |
| `device_descriptor_test.zig` | Accessors on synthetic descriptors | Partly |
| `endpoint_descriptor_test.zig` | Direction, type, number, address, interval | No |
| `config_descriptor_test.zig` | Interface, alt setting and endpoint iterators | Partly |
| `packet_descriptor_test.zig` | Iso packet iterator on a real `libusb_transfer` | No |
| `transfer_test.zig` | `fillIsochronous`, simulated completions, leaks | Partly |
| `context_test.zig` | Init, enumeration, VID:PID open, `handleEvents` | Partly |
| `device_list_test.zig` | Iteration, uniqueness, stability | Partly |
| `device_test.zig` | Location, descriptors, ref counting, open | Yes |
| `device_handle_test.zig` | Validation, claim/release, auto detach claim, alt settings, bulk | Partly / opt-in |
| `helpers.zig` | Shared helpers and their own tests | |

## Strategies

**Synthetic descriptors.** libusb structs are built in memory with the same
layout libusb produces, so iterators and accessors are tested without a
device:

```zig
var raw = std.mem.zeroes(libusb.libusb_endpoint_descriptor);
raw.bEndpointAddress = 0x81;
raw.bmAttributes = libusb.LIBUSB_TRANSFER_TYPE_BULK;
const endpoint: zusb.EndpointDescriptor = .{ .descriptor = &raw };
try std.testing.expectEqual(zusb.Fields.Direction.In, endpoint.direction());
```

**Detached handles.** Argument validation happens before libusb is called, so
a handle that is never passed to libusb is enough:

```zig
var handle: zusb.Device.Handle = .{ .ctx = undefined, .raw = undefined, .interfaces = 0 };
try std.testing.expectError(error.InvalidParam, handle.readBulk(0x01, &buffer, 0));
```

**Simulated completions.** Transfer tests fill the iso packet table by hand
and fire the completion callback through the pointer stored in the libusb
transfer, exactly as libusb would.

**Leak detection.** Transfer tests use `std.testing.allocator`, which fails on
leaks and double frees.

## Hardware and skipping

Tests that need devices return `error.SkipZigTest` when none is usable, so the
suite passes on machines without USB access. Non-intrusive hardware tests only
enumerate, read descriptors and open handles.

## Opt-in intrusive tests

Claiming interfaces (`claimInterface` and `claimAutoDeatachableInterface`),
alternate settings and bulk reads only run against the device named by
`ZUSB_TEST_DEVICE`:

```sh
# vvvv:pppp:interface[:bulk_in_endpoint]
ZUSB_TEST_DEVICE=2df0:0007:0:0x82 zig build test --summary all
```

With a device configured the whole suite runs: 92 of 92 tests.

The tests refuse to claim an interface with an active kernel driver. Without
the variable they are reported as skipped:

```
+- run test device_handle_test 12 pass, 7 skip (19 total)
```

## Limits

- `Context.openDeviceWithFd` and `Transfer.fillInterrupt` are not tested
  because they do not compile.
- Alternate settings with zero endpoints and a NULL endpoint pointer are not
  tested because they would panic.

See [Known Issues](Known-Issues).
