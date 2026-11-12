This bash interface runs rsync to copy files

Beware code may have changed since this was written 

It is implemented by passing a few parameters to a preexisting bash file.

It can run in either dry run or "wet" run mode.

It has been set up to recurse directories


=================================
# rsync / BashTab

The **rsync / BashTab** ( `tabs/bash/tab_rsync_bash.py` ) builds a bash script around
`rsync`, then runs it in a terminal so you can watch every line as it runs. It copies
everything in one directory into another, skipping the file types and directories you
tell it to exclude. Run it again later and only what changed is copied, which makes it a
simple backup.

`rsync` overwrites files in the destination without asking. The tab checks the two
directories before it builds the script, and **Dry Run** is on by default so the first
run only shows what would be copied. See [Safety checks](#safety-checks).

## The widgets

| Widget | What it does |
|---|---|
| **Source Dir** + Browse | the directory to copy from |
| **Destination Dir** + Browse | the directory to copy into, it must already exist |
| **Dry run** | on by default. rsync lists what it would copy and copies nothing |
| **File types to exclude** | editable drop down, space separated file types, see [Excludes](#excludes) |
| **Directories to exclude** | editable drop down, space separated directory names, see [Excludes](#excludes) |
| **Exit at End** | checked: the terminal waits for a key, then closes. unchecked: it stays open |
| **Edit Output** | opens the output file in the text editor when the script ends |
| **Show** | same checks, writes `tabs/bash/rsync_run.sh`, opens it in the text editor, runs nothing |
| **Run** | checks everything, writes `tabs/bash/rsync_run.sh`, opens it in a terminal |
| **Explain** | opens this page |
| **View Output** | opens `output/bash_output.txt`, the output of the last Run, in the text editor |

## What gets copied

The script copies what is **in** Source Dir into Destination Dir, not Source Dir itself.

```
Source Dir         /home/russ/projects/pyqt_by_example
Destination Dir    /media/russ/backup/pyqt_by_example
```

puts `main.py` at `/media/russ/backup/pyqt_by_example/main.py`. So name the destination
directory yourself and create it first; rsync will not make a new `pyqt_by_example`
inside it. This comes from the trailing `/` the script puts on the source, a detail of
rsync that catches everyone once.

The script uses `--archive --verbose --human-readable`:

* `--archive` copies subdirectories, and keeps permissions, modification times and
  symbolic links ( as links ).
* A file already in the destination is skipped when its size and modification time
  match the source, so a second Run only copies what is new or changed.
* A changed file is overwritten in the destination.
* **Nothing is deleted.** A file you deleted from the source stays in the destination.
  The tab does not use `--delete`, so the destination can only grow.

## Excludes

Each drop down holds one space separated list. Pick one from the list or type your own.

**File types to exclude**

| You type | rsync gets | Skips |
|---|---|---|
| `pyc` or `.pyc` or `*.pyc` | `--exclude='*.pyc'` | every `.pyc` file, at any level |
| `.pyc .log` | `--exclude='*.pyc' --exclude='*.log'` | both |
| `.*` | `--exclude='.*'` | hidden files **and** hidden directories |
| `*~` | `--exclude='*~'` | editor backup files |

A plain word is a file type. Anything with `*`, `?`, `[` or `/` in it is passed to rsync
exactly as typed, so you can write any rsync pattern.

**Directories to exclude**

| You type | rsync gets | Skips |
|---|---|---|
| `old` | `--exclude=old/` | every directory named `old`, at any level, and all in it |
| `__pycache__ output` | `--exclude=__pycache__/ --exclude=output/` | both |
| `*cache*` | `--exclude='*cache*/'` | every directory with `cache` in its name ( case matters ) |

The `/` added on the end makes it match directories only, a file named `old` is still
copied. Names match at any depth, `old` skips `./old` and `./sub/old` alike.

The lists in the drop downs come from `parameters.py`, `rsync_exclude_files` and
`rsync_exclude_dir` in `mode_default()`. The first entry is empty, so nothing is
excluded until you pick or type something. Add your own common lists there.

Both empty is fine, everything is copied.

## Running it

1. Fill in Source Dir and Destination Dir.
2. Pick or type the excludes.
3. Leave **Dry run** checked, press **Run**. Read the list, these are the files rsync
   would copy. Excluded files should not be in it.
4. Uncheck **Dry run**, press **Run** again.

A dry run of a small test tree with `.pyc .log` and `__pycache__ output` excluded:

```
==== DRY RUN -- no files will be copied ====
sending incremental file list
a.py
b.tmp
keep.txt
with space.txt
sub/
sub/c.py
sub/old/
sub/old/x.py

sent 260 bytes  received 42 bytes  604.00 bytes/sec
total size is 0  speedup is 0.00 (DRY RUN)
==== rsync done, exit code 0 ( 0 is ok ), dry run yes ====
```

The `.pyc`, `.log`, `__pycache__/` and `output/` entries are missing from the list, as they
should be. Run again with nothing changed and the list is empty:

```
sending incremental file list

sent 232 bytes  received 14 bytes  492.00 bytes/sec
total size is 0  speedup is 0.00
```

The last line of the script gives the **exit code**: 0 is success. A few others:

| Code | Means |
|---|---|
| 11 | file IO error, often the destination drive is gone or full |
| 23 | some files could not be copied, permissions usually, look up the list for `rsync:` lines |
| 24 | some source files vanished while copying, normal when a program is writing there |

## Safety checks

Before it builds a script the tab refuses unless:

* both directories are filled in
* Source Dir exists and is a directory
* Destination Dir exists and is a directory. If it is on a drive that is not mounted it
  will not exist, and the message asks *is the drive mounted?* Without this check rsync
  creates a missing last directory itself, so a typo or an unplugged drive could send the
  copy somewhere on your system disk.
* Destination Dir is not Source Dir, and not inside it, or rsync would copy into itself
* no exclude item starts with `-`, rsync would read it as an option, `--delete` say

`~` is expanded and relative paths are made absolute, so the script does not depend on the
directory the terminal starts in. The paths are quoted for the shell, spaces in names are
safe.

**Dry run** is on by default and stays on until you uncheck it.

## Notes

* No `sudo`. You can only copy files you can read, into a directory you can write.
* The script is `tabs/bash/rsync_run.sh`, rewritten on every Run. You can read it, or run
  it again yourself with `bash -i tabs/bash/rsync_run.sh`.
* Every command is printed after a green `directory $` prompt before it runs, so the
  terminal shows exactly what ran.
* What the terminal shows also goes to `output/bash_output.txt`, replaced on every run.
  For a big copy the file list is long, **View Output** is the easy way to search it.
* The terminal, the prompt and the output file name are set in `parameters.py`:
  `terminal_cmd`, `terminal_prompt`, `bash_output_fn`.
* FAT and exFAT thumb drives can not hold Linux permissions or symbolic links, so
  `--archive` may report errors for those and end with exit code 23. Look at the
  `rsync:` lines to see which files were affected. ( not tried on this tab yet )


