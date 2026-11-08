# uv / BashTab

The **uv / BashTab** ( `tabs/bash/tab_uv_bash.py` ) builds a bash script around
`uv pip`, then runs it in a terminal so you can watch every line as it runs. It looks
at a Python virtual environment ( venv ), and installs, upgrades, uninstalls and
restores packages in it.

[uv](https://docs.astral.sh/uv/) is a fast replacement for `pip` and `venv`. It has two
ways of working: `uv pip ...` on a venv you manage yourself, and `uv add` / `uv sync`
on a project with a `pyproject.toml`. **This tab only uses `uv pip`.** `uv sync` makes a
venv match the project exactly and removes every package the project does not list,
which can wipe out a venv built by hand. See [Safety checks](#safety-checks).

## The widgets

| Widget | What it does |
|---|---|
| **Venv** + Browse | the venv directory, the one holding `pyvenv.cfg`, not its `bin` |
| **Package(s)** | one or more package names, space separated, `pyqt6` or `pyqt6==6.11.0` |
| **Snapshot** + Browse | a freeze file to go back to, for **Restore** |
| **Exit at End** | checked: the terminal waits for a key, then closes. unchecked: it stays open |
| **Log to File** | also appends everything the terminal shows to `tabs/bash/uv_run.log` |
| **Dry Run** | on by default. uv shows what it would do and changes nothing. Change operations only |
| radio buttons | which operation Run builds the script for, Look or Change |
| **Show** | same checks, writes `tabs/bash/uv_run.sh`, opens it in the text editor, runs nothing |
| **Run** | checks everything, writes `tabs/bash/uv_run.sh`, opens it in a terminal |
| **Venv Info** | shows what the tab knows about the venv, runs nothing |

## When Package(s) and Snapshot are used

| Operation | Package(s) | Snapshot | Changes the venv? |
|---|---|---|---|
| **List** | not used | not used | no |
| **Outdated** | not used | not used | no |
| **Top Level** | not used | not used | no |
| **Check** | not used | not used | no |
| **Package Info** | the packages to look at | not used | no |
| **Freeze** | not used | not used | no, writes a snapshot file |
| **Install** | names, version specs ok | not used | **yes** |
| **Upgrade** | names | not used | **yes** |
| **Uninstall** | names | not used | **yes** |
| **Restore** | not used | the snapshot file | **yes** |

The Venv is always used.

## Choosing the venv

Browse starts in `~/python_uv_venv`. Pick the venv directory itself, for example
`/home/russ/python_uv_venv/py3_13_qt6`, not the `bin` inside it. The tab refuses a
directory without `pyvenv.cfg` and `bin/python`.

Press **Venv Info** to check you have the right one:

```
Venv: /home/russ/python_uv_venv/py3_13_qt6
    python       3.13   home /home/russ/.local/share/uv/python/cpython-3.13-linux-x86_64-gnu/bin
    made by      uv 0.12.3
    packages     229
    qt           pyqt5 5.15.11, pyqt6 6.11.0, qtpy 2.4.3
    running app  True   ( True: this app runs in it, take care with changes )
```

**running app True** means this is the venv the app itself is running in. Changing its
Qt packages under a running app can break it, so the tab asks first.

You do not need to activate the venv. Every command the tab writes names it with
`--python <venv>/bin/python`, see [Safety checks](#safety-checks).

## The Look operations

These only read the venv. Dry Run does not apply and is greyed out.

### List

Every installed package and its version, `uv pip list`.

### Outdated

Packages with a newer version on PyPI, `uv pip list --outdated`. It asks the package
index, so it needs the network and can take a few seconds.

### Top Level

`uv pip tree --depth 0`, the packages nothing else depends on. These are usually the ones
you installed on purpose, the rest came in as their dependencies. A good start for a
`pyproject.toml` or a requirements list.

### Check

`uv pip check`, missing or conflicting dependencies. The good answer is

```
Checked 229 packages in 2ms
All installed packages are compatible
```

### Package Info

For each name in Package(s): `uv pip show`, its version, location, what it requires and
what requires it, then `uv pip tree --invert`, the full chain of what depends on it.
Use it before an Uninstall to see what would break.

```
qtpy v2.4.3
├── qdarkstyle v3.2.3
│   └── spyder v6.1.8
│       └── spyder-terminal v1.3.1
├── qtawesome v1.4.2
...
```

### Freeze

Saves the exact version of every package to a new dated file

```
~/uv_snapshots/py3_13_qt6_2026-11-08_090951.txt
```

That file is a snapshot you can **Restore** later. The Change operations make one for
you anyway, Freeze is for a snapshot whenever you like, say before trying something by
hand.

## The Change operations

All four take **Dry Run**. Leave it checked the first time, press Run, read what uv
says it would do, then uncheck it and press Run again.

When Dry Run is off the script

1. freezes a snapshot first, `~/uv_snapshots/<venv>_<date>_before_<operation>.txt`
2. runs the uv command
3. runs `uv pip check`, so a change that broke something shows up at once
4. prints `---- to undo: Restore from <the snapshot>`

### Install

`uv pip install` the Package(s). A version spec picks a version, and installing a lower
version than the one installed is a downgrade:

```
pyqt6                 the newest that fits
pyqt6==6.11.0         exactly that version
pyqt6>=6.9            at least that version
```

Type them as shown, the tab quotes each one for the shell, so `>` and `<` are safe.

### Upgrade

Upgrades just the named packages, and what they need: `uv pip install -P name name`.
Nothing else in the venv moves. A version spec is ignored, Upgrade always goes to the
newest; to get a particular version use **Install** with `==`.

A dry run looks like

```
Would uninstall 1 package
Would install 1 package
 - demo-a==1.0
 + demo-a==2.0
```

### Uninstall

`uv pip uninstall` the Package(s). The script shows `uv pip tree --invert` for each one
first. uv does not stop you removing something another package needs, the `uv pip check`
at the end will tell you:

```
Found 1 incompatibility
The package `demo-b` requires `demo-a`, but it's not installed
```

Restore from the snapshot it printed to put it back.

### Restore

Puts the venv back to the versions in **Snapshot**: `uv pip install -r <snapshot>`.
Browse starts in `~/uv_snapshots`. Packages that were upgraded go back down, and
packages that were removed come back:

```
 - demo-a==2.0
 + demo-a==1.0
 + demo-c==1.0
```

Packages installed **after** the snapshot are left in place, Restore does not remove
anything extra. That is on purpose: the alternative, `uv pip sync`, removes everything not
in the file.

Restore freezes a snapshot first too, so a Restore can itself be undone.

## Safety checks

* **Every command names the venv.** A terminal opened from the app inherits its
  `VIRTUAL_ENV`. Without `--python <venv>/bin/python` uv would quietly work on the app's
  own venv instead of the one in the Venv box.
* **`uv pip` only.** No `uv sync`, no `uv add`, no `uv venv`, which can remove packages or
  rebuild a venv.
* The Venv must hold `pyvenv.cfg` and `bin/python`.
* Package(s) refuses anything starting with `-`, so an option like `--system` can not
  slip through to uv. Install, Upgrade and Uninstall need at least one name.
* **Dry Run** is on by default.
* A real change always freezes a snapshot first.
* Changing the venv the app runs in asks **Change the running venv?**, default No.
* Restoring a snapshot whose name does not start with this venv's name asks
  **Different venv?**, default No.
* Neither question is asked for Show or for a dry run, nothing changes then.

## Notes

* No `sudo`, a venv belongs to you.
* Install, Upgrade, Restore and Outdated need the network, they get packages and package
  lists from PyPI.
* The script is `tabs/bash/uv_run.sh`, rewritten on every Run. You can read it, or run it
  again yourself with `bash -i tabs/bash/uv_run.sh`.
* `set -v` and `set -x` in the script print every line twice, once as written and once
  with names filled in, so the terminal shows exactly what ran.
* Snapshots pile up in `~/uv_snapshots`, delete old ones by hand. They are plain text,
  one `name==version` per line, the same as a `requirements.txt`.
* `uv` itself is in `~/.local/bin`, which `~/.bashrc` puts on the `PATH`. The script runs
  as `bash -i` so `.bashrc` is read.