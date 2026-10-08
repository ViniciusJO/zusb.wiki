# Troubleshooting

## Build

**`'libusb-1.0/libusb.h' file not found`**
The libusb development headers are missing. Install them (see
[Installation](Installation#1-install-the-requirements)). On macOS add
Homebrew's include directory to the translate-c step.

**`unable to find dynamic system library 'usb-1.0'`**
The runtime library is not installed or not on the linker path. Check
`pkg-config --libs libusb-1.0`.

**`expected type '[*c]?T', found '*T'` in `context.zig`**
You called `Context.openDeviceWithFd`, which does not compile yet. See
[Known Issues](Known-Issues#contextopendevicewithfd-does-not-compile).

**`file exists in modules 'zusb' and '...'`**
You created a second module rooted at a file zusb already imports (for
example `src/options.zig`). A file can belong to one module per binary; see
[API Reference, Options](API-Reference#options).

**`file exists in modules 'libusb' and 'libusb0'`**
You imported `zusb_dep.module("libusb")` next to zusb. That module is not the
one zusb uses internally yet; take it from
`zusb_mod.import_table.get("libusb").?` instead. See
[Known Issues](Known-Issues#exposed-libusb-module-conflicts-with-zusb).

**Type mismatch between your `libusb` types and zusb's**
You translated `libusb.h` yourself. Import zusb's translated module instead:
`zusb_mod.import_table.get("libusb").?`.

**Zig version errors**
zusb targets Zig 0.16.0. `zig version` must match; use `mise use zig@0.16.0`.

## Runtime

**`error.Access` when opening / `openDeviceWithVidPid` returns `null`**
No write permission on `/dev/bus/usb/BBB/DDD`. Add a udev rule, see
[Linux Permissions](Linux-Permissions).

**`error.Busy` on claimInterface**
Another program holds the interface (another libusb program, `fprintd`,
a browser using WebUSB...). Close it or find it with
`lsof /dev/bus/usb/BBB/DDD`.

**The device stopped working after my program ran**
`claimInterface` detached its kernel driver. Claim with
`claimAutoDeatachableInterface` next time, re-attach with
`libusb_attach_kernel_driver`, or reset:
`usbreset vvvv:pppp`. See
[Interfaces and Kernel Drivers](Interfaces-and-Kernel-Drivers).

**`error.Timeout` on every read**
- Wrong endpoint (check the descriptors: is it IN, is it bulk?).
- The device needs a command first (most protocols are request/response).
- Interface not in the right alternate setting.

**`error.Pipe`**
The device STALLed: request unsupported, or endpoint halted. For bulk and
interrupt endpoints clear it with `libusb_clear_halt(handle.raw, ep)`.

**`error.Overflow` on a read**
The device sent a packet larger than the remaining buffer. Size buffers as
multiples of `wMaxPacketSize`.

**`error.NotFound` on releaseInterface / setInterfaceAltSetting**
The interface is not claimed by this handle, or the alternate setting does
not exist.

**Panic: `attempt to use null value` in `interface_descriptor.zig`**
`endpointDescriptors()` on an alternate setting with no endpoints. Check
`bNumEndpoints` first ([Known Issues](Known-Issues)).

**`handleEvents` hangs for a minute**
Nothing was in flight: the transfer failed or was never submitted. Loop on
`transfer.isActive()`.

**Isochronous packets are all empty**
The device needs class negotiation (UVC probe/commit, audio sample rate)
before streaming, or the selected alternate setting is wrong.

**Device list is empty**
`disableDeviceDiscovery` (or `LIBUSB_OPTION_NO_DEVICE_DISCOVERY`) was set in
this process, or `/sys` is not visible (containers).

## Debugging

- libusb logging: `LIBUSB_DEBUG=4 ./my_program`
- Kernel view: `dmesg -w` while plugging the device
- Bus traffic: `sudo modprobe usbmon`, then capture `usbmonN` in Wireshark
- Descriptors: `lsusb -v -d vvvv:pppp`, or `zig build descriptor_tree` in `example/`
