# Installation

## 1. Install the requirements

| Dependency | Version | Why |
|---|---|---|
| Zig | 0.16.0 | Language version targeted by zusb |
| libusb | 1.0.22 or newer | Runtime library **and** headers: zusb runs `translate-c` on `libusb-1.0/libusb.h` at build time |

```sh
# Arch Linux
sudo pacman -S libusb
# Debian / Ubuntu
sudo apt install libusb-1.0-0-dev
# Fedora
sudo dnf install libusb1-devel
# macOS (Homebrew)
brew install libusb
```

If Zig 0.16 is not your system version, [mise](https://mise.jdx.dev) can
provide it per project:

```sh
mise use zig@0.16.0
```

Check that libusb is visible:

```sh
pkg-config --modversion libusb-1.0
```

## 2. Add the dependency

From git:

```sh
zig fetch --save git+https://github.com/ViniciusJO/zusb
```

Or from a local checkout, in `build.zig.zon`:

```zig
.dependencies = .{
    .zusb = .{ .path = "../zusb" },
},
```

## 3. Import the module

```zig
const std = @import("std");

pub fn build(b: *std.Build) void {
    const target = b.standardTargetOptions(.{});
    const optimize = b.standardOptimizeOption(.{});

    const zusb_dep = b.dependency("zusb", .{
        .target = target,
        .optimize = optimize,
    });
    const zusb_mod = zusb_dep.module("zusb");

    const exe = b.addExecutable(.{
        .name = "my_usb_tool",
        .root_module = b.createModule(.{
            .root_source_file = b.path("src/main.zig"),
            .target = target,
            .optimize = optimize,
            .imports = &.{
                .{ .name = "zusb", .module = zusb_mod },
            },
        }),
    });
    b.installArtifact(exe);
}
```

zusb's module links `libusb-1.0` itself, so nothing else is needed for
linking.

## 4. (Optional) Import raw libusb

To call libusb functions zusb does not wrap yet, import the **same** translated
module zusb uses. A separately translated header would produce distinct Zig
types that do not match the ones stored in zusb structs.

```zig
const libusb_mod = zusb_mod.import_table.get("libusb").?;
exe.root_module.addImport("libusb", libusb_mod);
```

> zusb's `build.zig` also exposes a `libusb` module
> (`zusb_dep.module("libusb")`), but it is currently a **different** module
> instance from the one zusb imports, so using both fails with
> `file exists in modules 'libusb' and 'libusb0'`. Use `import_table` until
> that is fixed; see [Known Issues](Known-Issues#exposed-libusb-module-conflicts-with-zusb).

See [Using Raw libusb](Using-Raw-libusb).

## Building the repository itself

```sh
zig build        # builds example/main.zig
zig build run    # runs it
zig build clean  # removes zig-out and .zig-cache
```

The full examples and the test suite are separate packages in `example/` and
`test/`; see [Examples](Examples) and [Testing](Testing).

## Platform notes

- **Linux**: works out of the box. Opening devices needs write access to
  `/dev/bus/usb`, see [Linux Permissions](Linux-Permissions).
- **macOS**: Homebrew installs headers under its prefix; if `translate-c`
  cannot find `libusb-1.0/libusb.h`, add the include path in your build.
  Claiming interfaces of devices owned by Apple drivers is restricted.
- **Windows**: libusb needs a WinUSB driver bound to the device (for example
  installed with [Zadig](https://zadig.akeo.ie)).
