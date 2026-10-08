# Linux Permissions

## What needs permission

| Operation | Needs |
|---|---|
| Enumerate devices, read descriptors | Nothing (data comes from sysfs) |
| `device.open()`, `openDeviceWithVidPid` | Read/write on `/dev/bus/usb/BBB/DDD` |
| `claimInterface` with a kernel driver bound | Same, plus the driver must allow detaching |

Without access, `device.open()` fails with `error.Access` and
`openDeviceWithVidPid` returns `null`.

Check a node:

```sh
ls -l /dev/bus/usb/003/003
# crw-rw-r-- 1 root root 189, 258 ... /dev/bus/usb/003/003
```

## udev rule

Create `/etc/udev/rules.d/70-my-device.rules`:

```
SUBSYSTEM=="usb", ATTR{idVendor}=="2df0", ATTR{idProduct}=="0007", MODE="0660", TAG+="uaccess"
```

- `TAG+="uaccess"`: access for the user logged in at the seat (systemd).
- Alternative: `GROUP="plugdev"` (or another group you belong to).
- Ids are lowercase hex without `0x`.

Reload and replug (or trigger):

```sh
sudo udevadm control --reload-rules
sudo udevadm trigger
```

Match a whole vendor:

```
SUBSYSTEM=="usb", ATTR{idVendor}=="2df0", MODE="0660", TAG+="uaccess"
```

## Avoid running as root

Running your program with `sudo` works but is a poor fix: build caches
end up owned by root and every bug runs with full privileges. Prefer a udev
rule limited to the devices you need.

## Kernel driver checks

```sh
for d in /sys/bus/usb/devices/*:*; do
    echo "$d -> $(basename "$(readlink "$d/driver")" 2>/dev/null)"
done
```

An empty driver means claiming will not disturb the system. See
[Interfaces and Kernel Drivers](Interfaces-and-Kernel-Drivers).

## Containers and sandboxes

- Docker: pass `--device /dev/bus/usb/003/003` (or the bus directory) and
  keep `/sys` visible for enumeration.
- Flatpak/Snap or Android: enumeration may be impossible. Open the device
  node through a portal or the platform API and wrap the file descriptor
  (`libusb_wrap_sys_device`, see `example/open_fd.zig`), optionally after
  disabling discovery ([API Reference, Options](API-Reference#options)).
