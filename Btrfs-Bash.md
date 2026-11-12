# Btrfs / BashTab

The **Btrfs / BashTab** ( `tabs/bash/tab_btrfs_bash.py` ) builds a bash script around
the `btrfs` command and `compsize`, then runs it in a terminal so you can watch every
line as it runs. It can look at a btrfs filesystem, switch compression on or off for a
directory or file, compress files that are already there, and scrub the filesystem for
errors.

[Btrfs](https://btrfs.readthedocs.io/) is a Linux filesystem with built in compression,
checksums on every block, and snapshots. Compression is set per directory or per file
with a *property*. New files written into a directory pick up its property, files
already there stay as they are until they are rewritten. That is why there are two
compress actions, see [Compress](#compress) and [Compress Existing](#compress-existing).

## The widgets

| Widget | What it does |
|---|---|
| **Target Dir** + Browse | a directory on a btrfs filesystem, starts as `../` |
| **Target File** + Browse | a single file on a btrfs filesystem |
| **Use Directory** | checked: the script works on Target Dir. unchecked: on Target File |
| radio buttons | which action Run builds the script for |
| **Exit at End** | checked: the terminal waits for a key, then closes. unchecked: it stays open |
| **Edit Output** | opens the output file in the text editor when the script ends |
| **Show** | same checks, writes `tabs/bash/btrfs_run.sh`, opens it in the text editor, runs nothing |
| **Run** | checks everything, writes `tabs/bash/btrfs_run.sh`, opens it in a terminal |
| **Explain** | opens this page |
| **View Output** | opens `output/bash_output.txt`, the output of the last Run, in the text editor |

Only one of Target Dir and Target File is used, the one **Use Directory** picks. The
other is ignored, so you can keep a file filled in while working on a directory.

## What each action does

| Action | Changes anything? | Slow? |
|---|---|---|
| **Inspect** | no, read only | no, except `compsize` on a big tree |
| **Compress** | sets the compression property, files already there are untouched | no |
| **No = Un Compress** | sets the compression property to `none`, files already there are untouched | no |
| **Compress Existing** | **rewrites every file** under the target, compressed | yes |
| **Scrub** | no, read only | yes, reads the **whole filesystem** |

## The actions

### Inspect

Everything the tab knows how to ask about the target and its filesystem. In the script
it is

```bash
lsblk -f
sudo blkid
sudo btrfs filesystem usage <target>
sudo btrfs filesystem df <target>
findmnt -t btrfs
findmnt -T <target> -o TARGET,OPTIONS
sudo btrfs property get <target> compression
sudo btrfs filesystem show
sudo compsize <target>
sudo btrfs device stats <target>
```

| Command | What to look for |
|---|---|
| `lsblk -f`, `sudo blkid` | every disk and partition with its filesystem type, find the btrfs ones |
| `btrfs filesystem usage` | size, used, free, and how much is data, metadata, system |
| `btrfs filesystem df` | the same split, shorter |
| `findmnt -t btrfs` | every mounted btrfs filesystem and its mount options |
| `findmnt -T <target>` | the mount the target is on, and its options. `compress=zstd:3` there means the whole mount compresses by default |
| `btrfs property get ... compression` | the target's own compression setting, nothing printed means none set |
| `btrfs filesystem show` | each btrfs filesystem, its label, uuid and devices |
| `compsize` | how much of the target is compressed, and the disk space it really takes |
| `btrfs device stats` | read, write, flush, corruption and generation error counts, all `0` is good |

If `findmnt -T` shows a filesystem type other than btrfs, the rest of the btrfs lines
will fail, the target is on the wrong disk.

An Inspect of a 1 TB usb drive, Target Dir `/media/russ/2026_33`, trimmed:

```
$ lsblk -f
NAME        FSTYPE FSVER LABEL       UUID                                 FSAVAIL FSUSE% MOUNTPOINTS
sdc
├─sdc1      vfat   FAT32             381D-A2CE
└─sdc2      btrfs        2026_33     9290ab63-9cbc-4ca8-9efb-3f9846da7294  853.3G     8% /media/russ/2026_33

$ sudo btrfs filesystem usage /media/russ/2026_33
Overall:
    Device size:                 931.41GiB
    Device allocated:             79.02GiB
    Device unallocated:          852.39GiB
    Used:                         76.34GiB
    Free (estimated):            853.33GiB      (min: 427.14GiB)
    Data ratio:                       1.00
    Metadata ratio:                   2.00
...
Data,single: Size:77.01GiB, Used:76.06GiB (98.77%)
Metadata,DUP: Size:1.00GiB, Used:144.58MiB (14.12%)

$ findmnt -T /media/russ/2026_33 -o TARGET,OPTIONS
TARGET              OPTIONS
/media/russ/2026_33 rw,nosuid,nodev,relatime,ssd,space_cache=v2,subvolid=5,subvol=/

$ sudo btrfs property get /media/russ/2026_33 compression
compression=zstd

$ sudo compsize /media/russ/2026_33
Processed 59069 files, 119265 regular extents (119265 refs), 17209 inline.
Type       Perc     Disk Usage   Uncompressed Referenced
TOTAL       91%       76G          82G          82G
none       100%       73G          73G          73G
zstd        26%      2.4G         9.2G         9.2G

$ sudo btrfs device stats /media/russ/2026_33
[/dev/sdc2].write_io_errs    0
[/dev/sdc2].read_io_errs     0
[/dev/sdc2].flush_io_errs    0
[/dev/sdc2].corruption_errs  0
[/dev/sdc2].generation_errs  0
```

Reading it:

* **Metadata DUP, ratio 2.00**: btrfs keeps two copies of the metadata even on one
  disk, data is `single`, one copy.
* **Free (estimated) 853 GiB, min 427 GiB**: the min is if everything from now on were
  stored twice.
* The top directory has `compression=zstd`, but `findmnt` shows no `compress=` mount
  option, so only what was written after the property was set, or into a directory that
  had it, is compressed.
* **compsize**: 9.2G of files went in compressed and take 2.4G, 26%. The other 73G
  is `none`. That is either files written before compression was on, which
  [Compress Existing](#compress-existing) would shrink, or files btrfs found would not
  compress ( photos, video, archives ), which nothing will shrink.
* **device stats** all `0`, the disk has had no errors since it was formatted or the
  counts were reset.

**blkid** without `sudo` can be stale. Without root it does not read the disks, it
reads a cache, and after drives are plugged in under different letters the cache is
wrong. In the run above it gave `sdb1` and `sdc1` each other's filesystems and did
not list the btrfs `sdc2` at all. Trust `lsblk -f`, or run `sudo blkid`.

### Compress

Sets the target's compression property to `zstd`, then reads it back and runs `compsize`.

```bash
sudo btrfs property set <target> compression zstd
btrfs property get <target> compression
sudo compsize <target>
```

On a directory, files created in it from now on are compressed, and new subdirectories
inherit the setting. Files already there are not changed, so `compsize` will show
little difference at first. Use [Compress Existing](#compress-existing) for those.

`zstd` is the usual choice. `lzo` is faster and compresses less, `zlib` is slower. Edit
the line in `bash_lines()` to change it.

### No = Un Compress

Sets the property to `none`, which forces compression off for new writes even if the
mount option says `compress`. Like Compress it leaves existing files as they are.

```bash
sudo btrfs property set <target> compression none
```

`none` is not the same as clearing the property. Clearing it, `compression ""`, goes
back to whatever the mount option says; the tab does not do that.

### Compress Existing

Rewrites every file under the target compressed with zstd, using `defragment`, with a
`compsize` before and after so you can see what it saved.

```bash
sudo compsize <target>
btrfs property get <target> compression
sudo btrfs filesystem defragment -r -czstd <target>
sudo compsize <target>
```

**Take care with this one.**

* It reads and writes every file, on a big tree that takes a long time.
* **Snapshots:** a file shared with a snapshot is copied when it is rewritten, so the
  snapshot and the live file stop sharing space. On a filesystem with snapshots this can
  *use* space instead of saving it, possibly a lot. Check `btrfs subvolume list` first
  if you use snapshots ( Timeshift, snapper ).
* It does not set the property, so files written later are not compressed. Run
  **Compress** as well if you want that.
* Files that do not compress, jpg, mp4, zip and the like, are left uncompressed by btrfs
  anyway, so a photo directory will show little gain.

Try it on a small directory first and compare the two `compsize` reports.

### Scrub

Reads every block on the **whole filesystem** the target is on and checks it against its
checksum. It does not matter which directory in the filesystem you pick.

```bash
sudo btrfs scrub start -B -r <target>
sudo btrfs scrub status <target>
```

* `-B` waits in the foreground until the scrub is done, so the output lands in the
  terminal and the output file.
* `-r` is read only: errors are reported, not repaired. On a single disk btrfs has no
  second copy to repair data from anyway.

It takes about as long as reading the whole disk. A good result ends with
`Error summary:    no errors found`. Errors here, or non zero counts in
`btrfs device stats` from Inspect, mean a failing disk or cable, back up first.

## Safety checks

* The target must be given and must exist. A relative path such as the default `../` is
  made absolute, so the script does not depend on the directory the terminal starts in.
* The target is quoted for the shell, spaces in names are safe.
* The tab does **not** check that the target is on btrfs. Run **Inspect** first; the
  `findmnt -T` line shows the filesystem type, and on anything else the btrfs commands
  just fail without changing anything.
* There is no Dry Run. Use **Show** to read the script before you Run it.
* Nothing on this tab erases data. **Compress Existing** rewrites files but keeps their
  contents; the risk is time and, with snapshots, disk space.

## Notes

* Most lines need `sudo`, so you type your password in the terminal.
  `btrfs property get` does not.
* `compsize` is a separate package, `sudo apt install btrfs-compsize` on Debian / Ubuntu.
  Without it those lines fail and the rest of the script carries on.
* The script is `tabs/bash/btrfs_run.sh`, rewritten on every Run. You can read it, or
  run it again yourself with `bash -i tabs/bash/btrfs_run.sh`.
* Every command is printed after a green `directory $` prompt before it runs, so the
  terminal shows exactly what ran. A failing command does not stop the ones after it.
* What the terminal shows also goes to `output/bash_output.txt`, replaced on every run.
* The terminal, the prompt and the output file name are set in `parameters.py`:
  `terminal_cmd`, `terminal_prompt`, `bash_output_fn`.