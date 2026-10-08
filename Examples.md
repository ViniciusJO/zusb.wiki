# Examples

The repository's `example/` folder is a standalone Zig package that depends on
zusb through a path dependency. Run everything from that folder:

```sh
cd example
zig build                     # build all examples into zig-out/bin
zig build -l                  # list the steps
zig build run-all             # run the ones that need no arguments
zig build <name> -- <args>    # run one
```

Device arguments use the `lsusb` format `vvvv:pppp` (hex). Numbers accept
decimal or `0x` prefixes.

## Overview

| Example | Arguments | Covers |
|---|---|---|
| `list_devices` | | `Device.List`, `Device`, `Device.Descriptor` |
| `descriptor_tree` | | Whole descriptor hierarchy, `Fields` enums |
| `find_devices` | `[--vid hex] [--pid hex] [--class n]` | Filtering |
| `hid_descriptors` | | `Constants.dt_hid`, class specific `extra` bytes |
| `open_device` | `[vid:pid]` | `Device.open`, `openDeviceWithVidPid`, `Device.Handle.device` |
| `open_fd` | `<bus> <address>` | Wrapping a usbfs descriptor (Linux) |
| `claim_interface` | `<vid:pid> <iface> [alt]` | Claim, alternate setting, release, manual driver re-attach |
| `control_transfer` | `<vid:pid> <bmRequestType> <bRequest> <wValue> <wIndex> [hex] [timeout]` | `writeControl` |
| `bulk_transfer` | `<vid:pid> <iface> [--out ep hex] [--in ep [len]]` | `claimAutoDeatachableInterface`, `writeBulk`, `readBulk` |
| `isochronous_transfer` | `<vid:pid> <iface> <alt> <ep> [size] [packets] [seconds]` | `claimAutoDeatachableInterface`, `Transfer`, `handleEvents`, `cancel` |
| `error_handling` | | `Error` mapping and real error paths |

## Read-only examples

Safe on any machine; they never open or claim anything except
`error_handling`, which only opens a device.

```sh
zig build list_devices
zig build descriptor_tree
zig build find_devices -- --vid 1d6b
zig build hid_descriptors
zig build open_device
zig build error_handling
```

```
$ zig build find_devices -- --vid 1d6b
1d6b:0003 bus 4 address 1 port 0 class Hub
1d6b:0002 bus 3 address 1 port 0 class Hub
1d6b:0003 bus 2 address 1 port 0 class Hub
1d6b:0002 bus 1 address 1 port 0 class Hub
4 of 8 device(s) matched
```

## Examples that touch devices

These claim interfaces, which detaches kernel drivers for the duration of the
run. Prefer a device whose interface has no driver bound (see
[Interfaces and Kernel Drivers](Interfaces-and-Kernel-Drivers#kernel-drivers)).

```
$ zig build open_fd -- 3 2
info: /dev/bus/usb/003/002 (fd 3) -> 0bda:0129, bus 3 address 2

$ zig build claim_interface -- 2df0:0007 0 0
info: claimed interface 0 (kernel driver was not bound)
info: interface 0 now uses alternate setting 0
info: released interface 0

$ zig build bulk_transfer -- 2df0:0007 0 --in 0x82 16
info: read 5 byte(s) from endpoint 0x82: 0000000000

$ zig build isochronous_transfer -- 2b7e:c668 1 1 0x81 192 8 2
info: streaming endpoint 0x81 for 2s (8 x 192 byte packets, 1536 byte buffer)
info: 15968 packet(s), 0 empty, 191616 byte(s) in 2000ms (93.6 KiB/s)
```

## Structure of an example

Every example follows the same shape:

```zig
const std = @import("std");
const zusb = @import("zusb");
const common = @import("common.zig"); // argument parsing helpers

pub fn main(init: std.process.Init) !void {
    const args = try common.collectArgs(init);
    if (args.len < 2) return usage(error.MissingArgument);

    var ctx = try zusb.Context.init();
    defer ctx.deinit();
    // ...
}
```

`common.zig` holds `parseVidPid`, `parseNumber`, `parseHexBytes` and a class
name table, keeping zusb usage in each example explicit.

## Adding your own

1. Create `example/my_tool.zig`.
2. Add it to the `examples` table in `example/build.zig`:
   ```zig
   .{ .name = "my_tool", .source = "my_tool.zig", .description = "What it does" },
   ```
3. `zig build my_tool -- args`.
