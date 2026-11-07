# dd / BashTab

The **dd / BashTab** ( `tabs/bash/tab_dd_bash.py` ) builds a bash script around `dd`,
then runs it in a terminal so you can watch every line as it runs. It can copy a disk
into an image file, write an image file onto a thumb drive, check that the two match,
and time a drive's read and write speed.

`dd` copies raw bytes with no questions asked. Pointed at the wrong device it destroys
that device, and device names like `/dev/sdb` can change every time a drive is plugged
in. Most of this tab is checks that stop that from happening. Read
[Safety checks](#safety-checks) before using **Write to Device**.

## The widgets

| Widget | What it does |
|---|---|
| **Source** + Browse | what `dd` reads from, the `if=` |
| **Target** + Browse | what `dd` writes to, the `of=` ( for Speed Test, a directory ) |
| **Exit at End** | checked: the terminal waits for a key, then closes. unchecked: it stays open |
| **Progress** | adds `status=progress`, dd shows how far it has got |
| **fsync** | adds `conv=fsync`, dd does not finish until the data is really on the device |
| **bs** | block size, 1M 4M or 16M, 4M is a good default |
| **Dry Run** | on by default. dd lines are only printed, not run. Uncheck to do it for real |
| radio buttons | which action Run builds the script for |
| MB combo | size of the Speed Test file |
| **Run** | checks everything, writes `tabs/bash/dd_run.sh`, opens it in a terminal |
| **Device Info** | shows what the tab knows about Source and Target, runs nothing |

## When Source and Target are used

| Action | Source | Target | Changes anything? |
|---|---|---|---|
| **Inspect** | not used | not used | no, read only |
| **Image to File** | the device to copy, `/dev/sdX` | a **new** image file | creates the image file |
| **Verify** | image file **or** device | device **or** image file | no, read only |
| **Write to Device** | the image file | the whole device, `/dev/sdX` | **erases the device** |
| **Speed Test** | not used | a directory on the drive to test | writes a test file, then removes it |

Verify accepts the two either way round, so after **Image to File** ( device in Source )
or after **Write to Device** ( image in Source ) you can just switch the radio button to
Verify and press Run again.

## Finding the right device

Press **Run** with **Inspect** checked first. It lists every disk with its size,
connection and model, what is mounted where, and the `/dev/disk/by-id` names.

```
NAME    PATH           SIZE TYPE TRAN   MODEL                MOUNTPOINTS
sda     /dev/sda       7.3T disk sata   ST8000DM004-2U9188
sdb     /dev/sdb      61.5M disk usb    DIGITAL FILM
sdc     /dev/sdc       3.6T disk usb    WDC WD40EDAZ-11SLVB0
nvme0n1 /dev/nvme0n1 953.9G disk nvme   TIMETEC PCIe 3.0 1TB
```

Go by size and model, not the letter. A good habit is to run Inspect, plug the drive in,
and run it again: the new line is your drive. The `/dev/disk/by-id/usb-...` names do not
change between plugs, and you can type one into Source or Target instead of `/dev/sdX`.

Fill in Source or Target and press **Device Info** to see what the tab will check:

```
Source: /dev/sdb   ( block )
    size         64,487,424 bytes  ( 0.1 GB )
    type         disk   disk /dev/sdb
    tran model   usb   DIGITAL FILM   removable True
    mounted      /media/russ/USB MEMORY
    holds /      False
```

## The actions

### Inspect

Lists disks, partitions, mount points and by-id names. Source and Target are ignored.
Always safe.

### Image to File

Copies a whole device, or one partition, into an image file, a backup you can write back
later.

* **Source**: the device, for example `/dev/sdb`
* **Target**: a new file, for example `/home/russ/thumb.img`. Browse opens a *save*
  dialog, so you can type a new name.

The script runs `sudo dd if=/dev/sdb of=/home/russ/thumb.img bs=4M status=progress conv=fsync`,
then gives the file back to you with `chown`, since `sudo dd` makes it owned by root.

Refused when: the source is not a device, the image file already exists, its directory
does not exist, the source is mounted, the image would land on the disk being copied,
or there is not enough free space.

### Verify

Compares an image file with a device byte for byte, using `cmp`. Only the length of the
image is compared, because the device is normally bigger than the image.

The last line of the output is either

```
---- MATCH, first 33,554,432 bytes
```

or `cmp` reports the first byte that differs, then `---- DIFFERENT, see the line above`.

### Write to Device

Writes an image file over a whole device, for example a Linux `.iso` onto a thumb drive.
**Everything on the device is lost.**

* **Source**: the image file
* **Target**: the whole device, `/dev/sdb`, not a partition like `/dev/sdb1`

Unmount the drive first, from the eject icon in the file manager ( do not power it off )
or with

```bash
udisksctl unmount -b /dev/sdb1
```

Then:

1. Leave **Dry Run** checked, press Run, read the script. The dd line is only printed.
2. Uncheck **Dry Run**, press Run.
3. Answer **Yes** in the dialog, it shows the device path, model and size.
4. In the terminal, type your sudo password, then type `YES` when asked.
5. Switch to **Verify** and press Run.

### Speed Test

Times writing and then reading a test file on a mounted drive.

* **Target**: a directory on the drive, for example `/media/russ/USB MEMORY`
* the MB combo sets the file size, the directory needs twice that free

```
16777216 bytes (17 MB, 16 MiB) copied, 18.0878 s, 928 kB/s     write
16777216 bytes (17 MB, 16 MiB) copied, 17.0942 s, 981 kB/s     read
```

The write uses `conv=fdatasync`, so the time includes getting the data onto the drive.
The read uses `iflag=direct`, so it really reads the drive and not a copy in memory.
The test file `dd_speed_test.tmp` is removed at the end. No sudo needed.

## Safety checks

Before **Write to Device** builds a script the tab refuses the target unless all of
these hold:

* it is a whole disk, not a partition
* nothing on it is mounted
* it is not the disk the running system is on
* it is connected by usb ( `WRITE_TRANS` )
* it reports itself removable. Thumb drives do, usb hard drives and backup drives do not
* it is no bigger than 128 GB ( `WRITE_MAX_GB` )
* the image fits on it, and the image is not stored on it

Then a dialog asks you to confirm, with No as the default. Then the script asks you to
type `YES`, and just before `dd` it checks again that the device is still there and has
not been mounted in the meantime ( the desktop may mount a drive on its own ).

The two constants are at the top of `tab_dd_bash.py` if your drives need different limits.

## Notes

* All the writes need `sudo`, so you type your password in the terminal.
* The script is `tabs/bash/dd_run.sh`, rewritten on every Run. You can read it, or run it
  again yourself with `bash -i tabs/bash/dd_run.sh`.
* `set -v` and `set -x` in the script print every line twice, once as written and once
  with names filled in, so the terminal shows exactly what ran.
* Speed is often the drive, not the computer. An old USB 1.1 stick like the one above
  tops out near 1 MB/s.
