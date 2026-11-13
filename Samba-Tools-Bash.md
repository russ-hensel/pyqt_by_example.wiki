# Samba Tools / BashTab

The **Samba Tools / BashTab** ( `tabs/bash/tab_samba_tools_bash.py` ) is a catalog of
the commands that help when samba does not work: can the machines reach each other, is
the server running, is `smb.conf` right, can this machine see and mount a share, what do
the logs say. Tick the commands you want, the tab writes one bash script and runs it in
a terminal so you can watch every line, then prints a PASS / FAIL summary.

Most of the catalog only looks. The **Fix** commands and two of the **smb.conf edit**
commands change the system. They are bold in the tree, never part of the Health Check,
and Run asks before it runs them. See [Safety checks](#safety-checks).

## The widgets

| Widget | What it does |
|---|---|
| **Host** | the other machine, name or address, `BULLDOG` or `192.168.68.150` |
| **Share** | a share name on Host, no slashes |
| **User** | the samba user name, starts as your login name. Passwords are asked in the terminal |
| **Path** + Browse | a local directory: a shared one, or an empty mount point |
| the tree | the commands by category, tick the ones to run |
| **Needs** column | which boxes the command uses, `sudo` if it asks for your password, `CHANGES` if it changes the system |
| help pane | what the clicked command does, and the exact line it will run |
| **Select Health Check** | ticks the safe checks, the ones the filled in boxes allow |
| **Clear Checks** | unticks everything |
| **Make Work Copy** | copies `/etc/samba/smb.conf` to `~/samba_work/smb.conf`, the copy you edit |
| **Edit Work Copy** | opens the work copy in the text editor |
| **Exit at End** | checked: the terminal waits for a key, then closes. unchecked: it stays open |
| **Edit Output** | opens the output file in the text editor when the script ends |
| **Show** | same checks, writes `tabs/bash/samba_run.sh`, opens it in the text editor, runs nothing |
| **Run** | checks everything, writes `tabs/bash/samba_run.sh`, opens it in a terminal |
| **Explain** | opens this page |
| **View Output** | opens `output/bash_output.txt`, the output of the last Run, in the text editor |

If nothing is ticked, Show and Run use the command you last clicked, handy for running
just one.

## Server or client?

Samba trouble is on one of two sides, and the tree is split the same way:

* **Server ( this machine )**: this machine shares a directory and others can not get in.
* **Client ( using shares )**: this machine is trying to use a share on another machine.

**Network**, **Discovery** and **Logs** help with both. Fill in Host with the *other*
machine either way.

## Start with the Health Check

Fill in Host, and Path if this machine shares a directory, press **Select Health
Check**, then **Run**. It ticks every check that is safe: no sudo, no password, ends by
itself. Checks that need an empty box are left out, and the help pane says which and why:

```
Health Check: 16 commands ticked, press Show or Run.
```

The script ends with a summary, for example with Host `BULLDOG` and Path `/home/russ`:

```
==== summary
PASS   Ping the host
PASS   Look up the name ( DNS, /etc/hosts )
PASS   Look up the NetBIOS name
PASS   Look up the .local name ( mDNS )
PASS   Port 445 open
info   This machine's addresses
PASS   Services running
PASS   Check smb.conf
info   User shares ( file manager sharing )
PASS   Listening on 445 / 139
PASS   Permissions down to Path
info   Shares on the host, as guest
info   My cifs mounts
FAIL   Credential files not world readable
info   Samba servers via mDNS
info   Recent smbd warnings
```

**PASS / FAIL** is for commands whose exit code really means something. **info** is for
the ones that just show you something, read their output above the summary. Scroll up
to the `---- title` line of a FAIL to see what it printed.

## The categories

### Network

Can this machine reach Host at all. Work down the list, each one rules something out.

| Command | A FAIL means |
|---|---|
| **Ping the host** | down, wrong address, or it blocks ping, so try Port 445 too |
| **Look up the name** | the system does not know the name, try the next two or use the address |
| **Look up the NetBIOS name** | nmbd on Host is not answering, or is not running |
| **Look up the .local name** | avahi ( linux ) or bonjour ( mac ) is not answering |
| **Port 445 open** | no samba server answers: not running, or a firewall is in the way |
| **This machine's addresses** | info, check you are on the same network as Host |

If the address works and the name does not, it is a name problem, not a samba problem.
Use the address in Host while you sort it out.

### Server ( this machine )

| Command | What it shows |
|---|---|
| **Services running** | `smbd` and `nmbd` are active ( running ) |
| **Check smb.conf** | the strict smb.conf test, see [The smb.conf test](#the-smbconf-test) |
| **Show smb.conf settings** | `testparm -s`, the settings that differ from the defaults |
| **User shares** | shares made from Nemo / Nautilus *Sharing Options*, **not** in smb.conf |
| **Listening on 445 / 139** | smbd really has the ports open |
| **Who is connected** | `sudo smbstatus`, clients, shares and locked files right now |
| **Samba users** | `sudo pdbedit -L`, samba's own user list |
| **Firewall** | `sudo ufw status verbose` |
| **Permissions down to Path** | `namei -l`, owner and mode of every directory down to Path |

Two common causes of *access denied*:

* **The user is not a samba user.** Samba keeps its own passwords, separate from the
  linux login. A user missing from **Samba users** can not log in to a share. Fix with
  **Add samba user / set password**.
* **A directory on the way is closed.** Samba runs as the user who logs in, and that
  user needs `x` on every directory down to the share. **Permissions down to Path**
  shows them all:

```
f: /mnt/8ball1/first6_root/share
drwxr-xr-x root root /
drwxr-xr-x root root mnt
drwx--x--- russ russ 8ball1
drwxrwxr-x russ russ first6_root
drwxrwxrwx russ russ share
```

  Here `8ball1` lets only russ through, so the share works for russ and nobody else.

### Client ( using shares )

| Command | What it shows |
|---|---|
| **Shares on the host** | `smbclient -L`, the shares Host offers, asks for User's samba password |
| **Shares on the host, as guest** | the same with no password, many servers refuse that, it is not a fault |
| **Open the share, list it** | logs in to Share and lists it, without mounting |
| **My cifs mounts** | shares mounted here, `vers=` is the protocol |
| **cifs lines in fstab** | shares mounted at boot |
| **Kernel cifs messages** | the real reason a mount failed, `mount` itself says little |
| **Credential file permissions** | `ls -l /etc/samba` |
| **Credential files not world readable** | FAIL lists `/etc/samba/*cred*` files every user can read |

Work from the outside in: if **Shares on the host** works the server and password are
fine; if **Open the share** works and the mount does not, the problem is the mount
options, look at **Kernel cifs messages**.

Error names you will see:

| Message | Meaning |
|---|---|
| `NT_STATUS_LOGON_FAILURE` | wrong user or password, or the user is not a samba user on Host |
| `NT_STATUS_ACCESS_DENIED` | logged in, but not allowed in that share or directory |
| `NT_STATUS_BAD_NETWORK_NAME` | no share by that name, check Share against **Shares on the host** |
| `NT_STATUS_CONNECTION_REFUSED` | nothing listening on 445, see Network |

A credentials file ( the `credentials=` in an fstab line ) holds a password in plain
text. It should be `-rw------- root root`. The FAIL above is a real one: the file was
`-rw-r--r--`, readable by every user. **Make credential files root only** fixes it.

### Discovery

| Command | What it shows |
|---|---|
| **Samba servers via mDNS** | machines announcing samba with avahi / bonjour, the ones a file manager lists |
| **Network browse list** | `smbtree`, the old NetBIOS browse list |

`smbtree` needs SMB1. *No compatible protocol selected by server* means the servers have
SMB1 turned off. That is normal, and safer, not a fault. A machine that does not show up
here can still be used by name or address.

### Logs

| Command | What it shows |
|---|---|
| **smbd journal** | the last 50 lines systemd logged for smbd: starts, stops, crashes |
| **Recent smbd warnings** | only warnings and errors, `-- No entries --` is good |
| **smbd log file** | samba's own `/var/log/samba/log.smbd` |
| **Log for one client ( Host )** | samba keeps a log per client, named by name or address. The list shows which exist |
| **Follow smbd live** | watch smbd while someone tries to connect, Ctrl+C stops it and the script carries on |

For more detail put `log level = 3` in the `[global]` section of smb.conf, through the
work copy, and set it back afterwards, the logs grow fast.

### smb.conf edit

See [Editing smb.conf](#editing-smbconf).

### Fix ( changes things )

| Command | What it does |
|---|---|
| **Reload smb.conf** | `smbcontrol all reload-config`, smbd rereads smb.conf, nobody is dropped. Try this before a restart |
| **Restart samba** | restarts smbd and nmbd, everyone connected is dropped |
| **Add samba user / set password** | `smbpasswd -a User`, adds User or changes the password, asks for it twice. User must be a linux user |
| **Enable samba user** | `smbpasswd -e User`, turns a disabled user back on |
| **Allow user shares** | adds User to group `sambashare`, needed for file manager sharing. Log out and in for it to count |
| **Mount the share on Path** | mounts `//Host/Share` on Path, files owned by you. Lost at reboot, it is not in fstab |
| **Unmount Path** | `umount Path`. *target is busy* means a program or terminal still has something open in there |
| **Make credential files root only** | `chmod 600 /etc/samba/*cred*` |
| **Allow samba through the firewall** | `ufw allow samba`, ports 137 138 139 445. Only if Firewall says active |

All of these need sudo, so you type your password in the terminal. Mount then asks for
User's samba password as well.

## Editing smb.conf

`/etc/samba/smb.conf` is never edited in place. A mistake in it can stop every share, so
you edit a copy, test it, then install it with a backup.

1. **Make Work Copy** copies smb.conf to `~/samba_work/smb.conf`. If the work copy has
   edits that were never installed it asks **Throw away edits?**, default No.
2. **Edit Work Copy** opens it in the text editor. Edit and save.
3. In the tree, under **smb.conf edit**:
   * **Diff work copy against smb.conf**: your edits, `-` lines are the live file,
     `+` lines the work copy.
   * **Test the work copy**: PASS or FAIL, see below.
   * **Install the work copy**: tests again, saves the live file as
     `/etc/samba/smb.conf.bak_<date>`, installs the work copy owned by root, mode 644,
     and reloads samba. If the test fails nothing is touched.
4. Run the **Health Check** again.

To go back:

* **List smb.conf backups**: the saved copies, newest first.
* **Restore the newest backup**: tests it, backs up the current file, puts the backup in
  place and reloads. The file it replaced becomes the newest backup, so Restore again
  undoes the Restore.

The tab refuses Diff, Test and Install when there is no work copy, and Install when the
work copy is the same as smb.conf.

### The smb.conf test

`testparm` alone is not enough. It exits 0, no error, for two common mistakes:

| Broken copy | `testparm` exit code | this test |
|---|---|---|
| unclosed `[section` | 1 | FAIL |
| misspelled parameter, `pathh = /srv/x` | **0**, it just ignores the line | FAIL |
| `read only = maybe` | 1 | FAIL |
| a share path that does not exist | **0**, it does not look at paths | FAIL |
| a good smb.conf | 0 | PASS |

So **Check smb.conf**, **Test the work copy**, Install and Restore all use a stricter
test. It fails if testparm fails, if testparm's messages mention an unknown parameter or
an error, or if a share `path` is not a directory. Paths with samba variables like
`/home/%U` are skipped, they only mean something when a user connects. A misspelled
parameter shows up like this:

```
Unknown parameter encountered: "pathh"
...
FAIL   Test the work copy
```

## Safety checks

* Commands that change the system are **bold**, show `CHANGES` in Needs, and are never
  ticked by Select Health Check.
* **Run** lists every changing command, filled in, exactly as it will run, and asks
  **Change things?**, default No. **Show** does not ask, it runs nothing.
* Every box value is shell quoted before it goes into a command, so spaces or `;` in a
  box can not turn into extra commands.
* A command that needs a box is refused while that box is empty, the message names it.
* **Mount** is refused unless Path is an existing, empty directory with nothing mounted
  on it. A mount on a full directory would hide its files until the unmount.
* **Unmount** is refused unless something is mounted on Path.
* smb.conf is only replaced by Install and Restore, both test first and back up first.
* Credential files are never read, only their permissions are looked at.

## Notes

* Most look commands need no sudo. The ones that do say `sudo` in Needs.
* The script is `tabs/bash/samba_run.sh`, rewritten on every Run. You can read it, or run
  it again yourself with `bash -i tabs/bash/samba_run.sh`.
* Every command is printed after a green `directory $` prompt before it runs, so the
  terminal shows exactly what ran. The `---- title` line before each one says which
  catalog command it is, and each result is added to `check_results` for the summary.
* What the terminal shows also goes to `output/bash_output.txt`, replaced on every run.
  The terminal, the prompt and the output file name are set in `parameters.py`:
  `terminal_cmd`, `terminal_prompt`, `bash_output_fn`.
* The service names `smbd` and `nmbd` are for Mint, Ubuntu and Debian. On Fedora and Arch
  they are `smb` and `nmb`, change `SMBD_SERVICE` and `NMBD_SERVICE` at the top of
  `tab_samba_tools_bash.py`. The work copy and backup paths are there too.
* Some commands need packages that may not be installed: `smbclient`, `cifs-utils`
  ( for mount ), `avahi-utils`, `netcat`.
* The firewall commands assume `ufw`, the one Mint uses.