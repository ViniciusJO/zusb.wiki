# Interfaces and Kernel Drivers

## Claiming

An interface has one owner at a time. Before I/O on its endpoints your
program must **claim** it. Control transfers on endpoint 0 work without a
claim, though class requests to an interface usually behave better with one.

```zig
pub fn claimInterface(self: *Device.Handle, iface: u8) Error!void
pub fn claimAutoDeatachableInterface(self: *Device.Handle, iface: u8) Error!void
pub fn releaseInterface(self: *Device.Handle, iface: u8) Error!void
```

`claimInterface`:

1. If a kernel driver is bound to the interface, **detaches** it.
2. Claims the interface.
3. Sets bit `iface` in `handle.interfaces` (a `u256` mask).

`releaseInterface` clears the bit; `handle.deinit()` releases every interface
still set in the mask.

```zig
try handle.claimInterface(0);
defer handle.releaseInterface(0) catch {};
```

| Error | Cause |
|---|---|
| `Busy` | Another program or driver holds the interface |
| `NotFound` | Interface does not exist (claim) or is not claimed (release) |
| `Access` | Detaching the kernel driver is not permitted |
| `NoDevice` | Device unplugged |

## Kernel drivers

> **Detaching a kernel driver takes the function away from the system.** A
> keyboard stops typing, a disk unmounts badly, a webcam disappears from
> video applications.

`claimInterface` never re-attaches the driver it detached. Two ways to get it
back:

**`claimAutoDeatachableInterface`** (recommended): enables libusb's auto
detach mode on the handle, then claims. libusb re-attaches the kernel driver
when the interface is released, either explicitly or by `handle.deinit()`.

```zig
try handle.claimAutoDeatachableInterface(0);
// ... I/O ...
// handle.deinit() releases interface 0 and re-attaches its kernel driver
```

Auto detach is a property of the **handle**: once enabled, it also applies to
interfaces claimed afterwards with plain `claimInterface` on the same handle.

**Manual**: remember the state and re-attach.

```zig
const had_driver = libusb.libusb_kernel_driver_active(handle.raw, 0) == 1;
defer if (had_driver) {
    _ = libusb.libusb_attach_kernel_driver(handle.raw, 0);
};
try handle.claimInterface(0);
```

Some drivers bind several interfaces through one (e.g. `uvcvideo` binds the
video streaming interface from the control interface). Re-attaching the
detached interface is not enough for them; reset the device:

```sh
usbreset 2b7e:c668
```

Check bindings before claiming anything:

```sh
for d in /sys/bus/usb/devices/*:*; do
    echo "$d -> $(basename "$(readlink "$d/driver")" 2>/dev/null)"
done
```

```
/sys/bus/usb/devices/3-4:1.0 -> rtsx_usb
/sys/bus/usb/devices/3-5:1.0 ->            <- no driver, safe to claim
/sys/bus/usb/devices/3-6:1.0 -> uvcvideo
```

The sysfs name `3-5:1.0` reads as bus 3, port path 5, configuration 1,
interface 0.

## Alternate settings

An interface can have several **alternate settings**: mutually exclusive
variants with different endpoints. One is active at a time.

The main use is **bandwidth negotiation** for periodic endpoints:

| Alt setting | Endpoint | Max packet |
|---|---|---|
| 0 | none | reserves nothing |
| 1 | `0x81` iso | 192 |
| 2 | `0x81` iso | 384 |
| ... | | |
| 11 | `0x81` iso | 5116 |

Pick the smallest setting that fits; if the bus cannot provide the bandwidth,
selecting it fails.

```zig
pub fn setInterfaceAltSetting(self: *Device.Handle, iface: u8, setting: u8) Error!void
```

```zig
try handle.claimInterface(1);                        // required first
try handle.setInterfaceAltSetting(1, 3);
defer handle.setInterfaceAltSetting(1, 0) catch {};  // give the bandwidth back
```

Unclaimed interface or unknown setting: `error.NotFound`.

## Example program

```sh
cd example
zig build claim_interface -- 2df0:0007 0 0
```

```
info: claimed interface 0 (kernel driver was not bound)
info: interface 0 now uses alternate setting 0
info: released interface 0
```
