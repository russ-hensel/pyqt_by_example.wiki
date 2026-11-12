# cat / BashTab

The **cat / BashTab** ( `tabs/bash/tab_cat_bash.py` ) builds a one line bash pipeline
around `cat`, then runs it in a terminal so you can see the result. It shows a text file,
or just its first or last lines, or only the lines holding some text, with line numbers,
and can make tabs, line ends and other invisible characters visible.

It only reads the file. Nothing on this tab changes anything, so there is no Dry Run.

## The widgets

| Widget | What it does |
|---|---|
| **Source File** + Browse | the text file to show, starts as `./main.py` |
| **Cat Only** / **Head** / **Tail** | the whole file, the first lines, or the last lines |
| **# Lines** | how many lines Head and Tail show, 0 to 100, starts at 50. Not used by Cat Only |
| **Grep For** | only show lines holding this text, empty shows all lines |
| **Number Lines** | on by default, `cat -n`, each line starts with its line number in the file |
| **Show Hidden Char** | `cat -A`, shows tabs, line ends and other invisible characters |
| **Exit at End** | checked: the terminal waits for a key, then closes. unchecked: it stays open |
| **Edit Output** | opens the output file in the text editor when the script ends |
| **Show** | same checks, writes `tabs/bash/cat_run.sh`, opens it in the text editor, runs nothing |
| **Run** | checks everything, writes `tabs/bash/cat_run.sh`, opens it in a terminal |
| **Explain** | opens this page |
| **View Output** | opens `output/bash_output.txt`, the output of the last Run, in the text editor |

## The pipeline

Every Run is one line, built from the widgets in this order:

```
cat [-n] [-A] <file>   [ | grep -- <text> ]   [ | head --lines=N   or   | tail --lines=N ]
```

The order matters:

* **`-n` comes first**, before grep, so the numbers are the real line numbers in the file,
  not 1 2 3 for the lines that matched. Handy for opening the file at that line.
* **head / tail come after grep**, so with Grep For filled in, Head gives the first N
  *matching* lines, not the matches in the first N lines.

## The choices

### Cat Only

The whole file. For a long file it scrolls past, use **View Output** afterwards to read
or search it in the editor.

### Head

The first **# Lines** lines. `./main.py` with 5:

```
$ cat -n /mnt/.../pyqt_by_example/main.py | head --lines=5
     1	# -*- coding: utf-8 -*-
     2	"""
     3	launcher for the app
     4	
     5	pyqt_by_example master
```

### Tail

The last **# Lines** lines. Good for log files, where the newest lines are at the end.

```
$ cat -n /mnt/.../pyqt_by_example/main.py | tail --lines=3
    41	# ---- eof
    42	
    43	
```

**# Lines** set to 0 with Head or Tail shows nothing at all.

## Grep For

Shows only the lines holding the text. With `import`, Head and 4:

```
$ cat -n /mnt/.../pyqt_by_example/main.py | grep -- import | head --lines=4
    10	import os
    11	import sys
    19	import adjust_path   # noqa  stops auto removal by pycln
    22	# imported -- or Qt.AA_ShareOpenGLContexts set -- before
```

Line 22 matched because `imported` holds `import`. Things to know:

* It is **case sensitive**, `Import` does not find `import`.
* It is a grep pattern, not plain text: `.` matches any character, `^def` finds lines
  starting with `def`, `[0-9]` any digit. To find a real `.` or `[` put a `\` in front.
* With **Number Lines** on, the line number is part of the line, so `^def` never
  matches; the line starts with spaces and the number. Turn Number Lines off for `^`.
* Spaces are fine, the whole box is one pattern: `def cb_` finds `def cb_run`.
* No match prints nothing, grep's exit code 1 is not shown as an error.

## Show Hidden Char

`cat -A` makes the invisible visible:

| Shown as | Is |
|---|---|
| `$` | the end of a line |
| `^I` | a tab |
| `^M` | a carriage return, the file has Windows line ends |
| `M-` followed by a character | a byte above 127, often a UTF-8 character such as `é` |

A small file with a tab, a trailing space, a Windows line end, and a last line with no
newline:

```
$ cat -n -A hidden.txt
     1	name^Isize ^M$
     2	last line no newline
```

The space before `^M` is a trailing space you could not have seen otherwise, and line 2
has no `$`, it has no newline at the end. Useful when a script or a diff behaves oddly
and the file looks fine.

Accented letters and other non ASCII text come out as `M-` sequences, hard to read, so
leave this off for normal viewing.

## Safety checks

* Source File must be filled in, and must be an existing file, not a directory.
* `~` is expanded and a relative path, like the starting `./main.py`, is made absolute.
  It is relative to the directory the app was started in, not to this tab's file.
* The file name and the Grep For text are quoted for the shell, spaces and `$` are safe.
* `grep --` stops a Grep For starting with `-` from being read as a grep option, so
  `-n` searches for the text `-n`.
* No `sudo`. A file you can not read gives `cat: ... Permission denied` in the terminal.

## Notes

* A binary file, an image or a `.pyc`, prints garbage and can upset the terminal. Type
  `reset` in the terminal to fix it.
* The script is `tabs/bash/cat_run.sh`, rewritten on every Run. You can read it, or run it
  again yourself with `bash -i tabs/bash/cat_run.sh`.
* The command is printed after a green `directory $` prompt before it runs, so the
  terminal shows exactly what ran.
* What the terminal shows also goes to `output/bash_output.txt`, replaced on every run.
* The terminal, the prompt and the output file name are set in `parameters.py`:
  `terminal_cmd`, `terminal_prompt`, `bash_output_fn`.