# zimacube-bay

Linux hwmon driver for the ZimaCube Pro drive-bay controller. Both its hwmon
device and kernel module are named `zimacube_bay`. It exposes fan
speeds, controller temperature and bay occupancy. Cooling policy stays in
userspace: a Python daemon can set fan duty through the standard hwmon `pwm1`
attribute. An optional command interface allows an administrator to request
power on or off for one slot.

By default, the driver applies 80% fan duty when it binds. If userspace stops
updating the duty, a watchdog returns it to 80% after 60 seconds. Slot power
control is disabled by default and is never part of the cooling loop.

## Attributes

Sensors and fan control are standard hwmon attributes of the `zimacube_bay`
hwmon device:

| hwmon attribute | Meaning |
|---|---|
| `fan1_input`, `fan2_input` | Bay fan speeds in RPM. The second fan is exposed when `fan_count=2` (the default). |
| `fan1_label`, `fan2_label` | `Bay Fan 1`, `Bay Fan 2`; the second label follows `fan_count`. |
| `temp1_input` | Controller temperature in millidegrees Celsius. |
| `temp1_label` | `Backplane`. |
| `pwm1` | Last applied fan duty on the hwmon scale of 0–255. The default 80% is reported as 204. |
| `pwm1_enable` | `0` when the driver holds its fallback duty; `1` after userspace sets a manual duty. |

Bay occupancy and slot power are not sensors, so they are attributes of the
I2C client device, the parent of the hwmon device:

| Device attribute | Meaning |
|---|---|
| `hdd_slots` | Number of HDD positions considered, capped at six. |
| `hdd_present` | Occupancy bitmask; bit *N* corresponds to bay *N*. |
| `nvme_present` | Whether an NVMe device is present. |
| `slot_power` | Optional, write-only slot power command; appears only with `enable_disk_power=1`. |

Two raw status values whose meaning is not established are diagnostics rather
than ABI, so they are in debugfs (debugfs must be mounted; with its standard
permissions only root can read them): `positions_reported` and
`status_byte2_raw`.

With the controller at `0-0069` on the i801 bus the layout is:

```text
/sys/bus/i2c/devices/0-0069/            hdd_slots hdd_present nvme_present [slot_power]
/sys/bus/i2c/devices/0-0069/hwmon/hwmonN/  fan*, temp1*, pwm1, pwm1_enable
/sys/kernel/debug/zimacube_bay/0-0069/  positions_reported status_byte2_raw
```

Neither the bus number nor the hwmon number is stable, so find the files by
name instead: either `/sys/bus/i2c/drivers/zimacube_bay/*/hdd_present`, or
the hwmon device whose `name` is `zimacube_bay` followed by
`hwmonN/device/hdd_present`.

If a fan tachometer read is zero, the driver waits 150 ms and reads both
tachometers once more. A repeated zero remains visible to userspace. If the
second read fails, the first valid sample is retained.

### Slot power commands

The `slot_power` attribute is hidden unless the module is loaded with
`enable_disk_power=1`. It accepts only a slot index from `0` through `6`
followed by `on` or `off`, for example `0 on`. The file is writable by root
only (mode `0200`). The command is sent only on an explicit write to this
attribute; the driver never changes slot power during probe, polling,
watchdog fallback, suspend/resume or removal.

Access is the file mode alone, so a non-root service, such as a management
UI, can be allowed to write it with a udev rule instead of extra
capabilities. The attribute is created when the driver binds, after the
client's `add` event, so the rule has to match `bind`:

```text
# /etc/udev/rules.d/90-zimacube-bay.rules
ACTION=="bind", SUBSYSTEM=="i2c", DRIVER=="zimacube_bay", TEST=="slot_power", \
  RUN+="/bin/chgrp bayadmin /sys%p/slot_power", RUN+="/bin/chmod 0220 /sys%p/slot_power"
```

`TEST=="slot_power"` skips the rule when the module is loaded without
`enable_disk_power=1` and the attribute does not exist. `bayadmin` stands for
whatever group the service runs as.

The physical mapping of these indices to bays and the electrical effect of
the command have **not** been verified on hardware. A successful write means
only that the bus transfer completed; there is no confirmed power-state
readback. `hdd_present` reports occupancy, not whether a slot is powered.
The companion fan daemon never writes `slot_power`.

An `off` command can make a drive disappear immediately, including while it
is mounted or handling I/O. The kernel driver does not unmount filesystems,
flush applications or detach block devices for you. Before intentionally
turning off a slot, identify its physical disk, stop I/O, unmount its
filesystems and detach the block device (for a SCSI disk, by writing `1` to
`/sys/block/sdX/device/delete`). After turning it back on, the host needs a
rescan to discover the disk again. Do not use this procedure until the slot
index has been validated on non-production hardware.

Writing `pwm1` switches to manual control. Values that map below
`minimum_percent` (default 30%) are rejected. The minimum is a software limit,
not a measured fan stall threshold. Python should write the hwmon attribute;
it must not access the same controller directly while this driver owns it.

`pwm1_enable=0` immediately reapplies the fallback duty. Writing
`pwm1_enable=1` refreshes the watchdog only after a manual `pwm1` write; before
one it is accepted and does nothing, so tools such as `fancontrol` that enable
the channel first can start. The driver does not expose an automatic curve mode.

## Watchdog and parameters

The driver applies `safe_percent` (default 80%) during startup, when the
watchdog expires, on resume, on removal and on reboot, poweroff or kexec, so a
low manual duty does not stay in the controller through the BIOS. The watchdog starts tracking a
manual duty when userspace first writes `pwm1`; subsequent writes or
`pwm1_enable=1` keepalives refresh its deadline. After a fallback, userspace
must write `pwm1` again to resume manual control.

| Module parameter | Default | Purpose |
|---|---:|---|
| `fan_count` | `2` | Number of fan inputs to expose (`1` or `2`). |
| `safe_percent` | `80` | Startup and fallback duty. |
| `minimum_percent` | `30` | Lowest allowed manual duty. |
| `watchdog_secs` | `60` | Manual-control timeout; `0` disables the watchdog. |
| `enable_fan_control` | `1` | Set to `0` to disable fan commands, `pwm1` and watchdog. This does not disable explicitly enabled slot power commands. |
| `enable_disk_power` | `0` | Explicitly enable the untested `slot_power` command; independent of fan control. |

The driver requires `1 <= minimum_percent <= safe_percent <= 100` and limits
`watchdog_secs` to 3600. The remaining module parameters are intended for
hardware identification and normally need no adjustment.

## Install

On a supported ZimaCube Pro with matching kernel headers and DKMS installed:

```sh
sudo make dkms
sudo modprobe zimacube_bay
```

The module binds only on matching hardware. It may also load automatically
through its device alias. The Python daemon must write hwmon `pwm1`, rather
than access the controller directly. The hwmon name remains `zimacube_bay`,
so `sensors` still displays `zimacube_bay-i2c-0-69`.

For a read-only inspection, load with
`sudo modprobe zimacube_bay enable_fan_control=0 enable_disk_power=0`.
This leaves fan duty untouched and exposes no slot power command.

`make dkms` installs or updates version `0.7` from `dkms.conf`. `make install`
performs a plain module install without DKMS. `make dkms-purge` removes all
versions of the current `zimacube-bay` package.

When upgrading from an earlier `zimacube-bay` version, DKMS can build and
install `0.7` while the old build stays loaded. Stop the Python service and
reload `zimacube_bay` to activate it, then restart the service. Remove the old
DKMS registration with `sudo dkms remove -m zimacube-bay -v VERSION --all`
before rebooting.

Version `0.5` moves the bay attributes. `hdd_slots`, `hdd_present`,
`nvme_present` and `slot_power` were in `hwmonN/` and are now in
`hwmonN/device/`; `positions_reported` and `status_byte2_raw` left sysfs for
debugfs. Fan, temperature and PWM attributes are unchanged, and the Python fan
daemon uses none of the moved files.

### Upgrading from `zimacube-bay-fan`

The old and new module names are different. The old module must be unloaded
before loading `zimacube_bay`, or it may keep the controller at the same bus
address. Stop `zimacube-fan.service`; the old driver returns the fans to its
80% fallback when removed. Install the new `zimacube-bay` DKMS package and
load `zimacube_bay` with `enable_disk_power=0`. Update the Python daemon and
its service unit from [ZimaCubeFan](https://github.com/cyanide-burnout/ZimaCubeFan)
before starting that service again: its `ExecStartPre` must load the new module.
Remove old `zimacube-bay-fan` DKMS registrations before rebooting. List them
with `sudo dkms status -m zimacube-bay-fan` and remove each version with
`sudo dkms remove -m zimacube-bay-fan -v VERSION --all`. The hwmon name and
fan policy are unchanged; this is a module and package rename.

## Known issue: a GPU in the x16 slot

On ZimaCube Pro units with an NVIDIA graphics card in the x16 slot, the
Creator Pack among them, the bay controller does not answer reads. The module
then refuses to bind and logs:

```text
zimacube_bay 0-0069: no backplane controller here (-74)
```

The read can also fail outright: the log then shows a different error code
and `i2cget` prints `Read failed`. Both results have been seen on one machine
with the same kernel. Writes can still reach the controller, so fan commands
sent blindly may change the fan speed, but nothing can be read back.

The cause is an address conflict. The x16 slot carries the host SMBus, and
the card puts an SMBus device on it with a fixed address of `0x69`, the same
address as the bay controller. Two devices answering one read would explain
the zeros; why `0x69` sometimes stops answering altogether is not known. Two
owners found that the controller answers normally once the card is removed,
and one of them saw it stop again with the card back in. Blocking the NVIDIA
driver does not help, and neither does replacing the backplane and its
cables. IceWhale has confirmed the defect to one owner. Details are in
[issue #1](https://github.com/cyanide-burnout/zimacube-bay/issues/1).

To check a unit, run as root with no fan script or container using the bus:

```sh
modprobe i2c-dev
b=$(i2cdetect -l | awk '/I801/{sub("i2c-","",$1); print $1}')
i2cget -y $b 0x69 0x00 i 16
```

A working controller replies with a line that starts with `0x86 0x80` and
has `0x01` as its second-to-last byte. Sixteen zeros or `Read failed` mean
that the controller does not answer reads, and this driver cannot be used on
that unit.

To see whether the installed card is the cause, read the identity of the
card's device at the SMBus ARP default address `0x61`, where it answers as
well:

```sh
i2cget -y $b 0x61 0x03 s
```

On the affected cards the reply has `0x10 0xde` (NVIDIA) as its third and
fourth bytes and ends with `0xd3`, which is address `0x69` shifted left by one
bit with the lowest bit set. The card does not always answer at `0x61`, so a
failed read there does not rule it out.

Do not write to `0x69` while such a card is installed: every write also
reaches the card's device, with unknown effect. This applies to fan scripts
and services that send commands blindly with `i2cset`. This driver writes
nothing in that case, because it identifies the controller by a read before
it sends any command.

The workaround that follows, not yet tried on a ZimaCube, is to isolate the
card's SMBus contacts. On the card's edge connector, cover only pins B5
(SMCLK) and B6 (SMDAT) with a thin strip of Kapton tape. They are the fifth
and sixth contacts on side B of the short segment nearest the bracket; check
a PCIe pinout before cutting the tape. A graphics card does not need the
optional SMBus to work, but it then disappears from the host SMBus. Power off
and unplug the Cube first, make sure the tape covers no other contact, and
reseat the card firmly. If the backplane controller answers the check above
with the card installed after this, please report it in issue #1.

## Current status

The module was built, installed through DKMS and loaded on a ZimaCube Pro
running `6.12.105+deb13-amd64`. Read-only hwmon values, initial 80% duty, a
manual 90% duty, watchdog fallback to 80%, and module unload were checked on
that machine. The companion Python service controlled the fan through hwmon
for over six minutes without a watchdog fallback.

Before the delayed tachometer retry, the second fan reported zero in two of
24 readings at 80% duty. With the retry, there were no zero readings in 60
samples at the same duty. The 0.1 build, which also retains the first
valid sample if the retry fails, was loaded on the Cube. After restarting the
Python service at its 40% idle duty, both fans reported about 1,800 RPM.
These observations do not distinguish a transient tachometer reading from a
brief physical stall. Stop any daemon that accesses the controller directly
while this module owns it.

Version `0.2` was built through DKMS and loaded on the same Cube. Its
`zimacube_bay` hwmon name, initial 80% fallback, two fan inputs and controller
temperature were observed. The updated Python daemon found the renamed hwmon
device and resumed manual fan control at 60% (`pwm1=153`, `pwm1_enable=1`).
Slot power remained disabled: `enable_disk_power=N` and `slot_power` was absent.
No slot power command has been sent or tested on hardware.

Version `0.3` changed module and package naming and is running on the Cube
with the updated Python daemon. Both fans report RPM and the disk-power
interface remains disabled. No slot power command has been sent or tested.

Version `0.4` adds hwmon labels. Version `0.5` moves the bay attributes to
the I2C client device and the raw status values to debugfs. It was built
through DKMS and loaded on the Cube running `6.12.111+deb13-amd64`:
`hdd_slots`, `hdd_present` and `nvme_present` read `6`, `0xf` and `1` from the
client device, `slot_power` was absent with slot power disabled, the hwmon
device carried only fan, temperature and PWM attributes, and debugfs reported
`7` and `0x4f`. `sensors` showed the `Bay Fan 1`, `Bay Fan 2` and `Backplane`
labels, and the Python service kept manual control.

Version `0.6` drops the `CAP_SYS_ADMIN` check on `slot_power`; access is the
root-only file mode, as for comparable kernel attributes. Nothing else
changes. It has not been loaded on the Cube yet.

Version `0.7` applies `safe_percent` on reboot, poweroff and kexec, so a low
manual duty does not stay in the controller through the BIOS, and accepts
`pwm1_enable=1` before the first `pwm1` write, which tools such as `fancontrol`
do first. It has not been loaded on the Cube yet.

## License

This driver is released under [GPL-2.0-only](LICENSE).
