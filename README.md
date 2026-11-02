# Quill

![Quill Logo](./images/logo.png "Quill Logo")

A terminal IDE for the [q programming language](https://code.kx.com/q/).

This repository is where Quill is published. It holds no source code: each
release is one archive per platform, built from a private repository.

**Quill is beta software, published under the [Quill Beta Licence](LICENSE).
Read it before you download — downloading, installing or using Quill accepts
it.** In short, and without replacing a word of it: Quill is free to use for any
lawful purpose, including at work, on as many machines as you control; you may
not pass it on, change it or take it apart; there is no warranty; and because it
is pre-release, it may lose or alter data, so keep backups and do not use it
anywhere a failure would cost you something you could not recover. If you
download it and then decide you do not agree, delete it — you owe nothing.

A copy of the licence, and the full text of every open-source component's
licence (`THIRD-PARTY-LICENSES`), is inside every archive.

## Downloading

Releases are on the [releases page](https://github.com/jkane17/quill-releases/releases).
Take the archive for your platform:

| Your machine                           | Archive                                             |
| -------------------------------------- | --------------------------------------------------- |
| Linux, x86-64 (and Windows, under WSL) | `quill-<version>-x86_64-unknown-linux-musl.tar.gz`  |
| Linux, ARM64                           | `quill-<version>-aarch64-unknown-linux-musl.tar.gz` |
| Mac, Apple Silicon                     | `quill-<version>-aarch64-apple-darwin.tar.gz`       |
| Mac, Intel                             | `quill-<version>-x86_64-apple-darwin.tar.gz`        |

The Linux builds are static, so they run whatever a distribution's glibc is.
Windows is supported through WSL rather than natively.

`SHA256SUMS` on each release covers the archives. To check one:

    sha256sum -c SHA256SUMS --ignore-missing

Then unpack it and run the binary:

    tar xzf quill-<version>-<target>.tar.gz
    ./quill-<version>-<target>/quill

Nothing is installed: the archive holds the binary, the licence, and the
third-party notice. Put the binary wherever you keep programs.

Nothing is code-signed, so a Mac will quarantine an archive downloaded in a
browser and refuse to run what is in it. Either download with `curl`, or clear
the flag:

    xattr -d com.apple.quarantine quill-<version>-<target>.tar.gz

## What you need besides Quill

Quill does not include q or kdb+, and is not made, endorsed or supported by KX.
Bring your own q, under your own licence from KX.

## Reporting a problem

Quill sends nothing anywhere: no telemetry, no analytics, no update check. So
nothing reaches us unless you send it. Bug reports and suggestions are welcome
at quilldevelop@gmail.com — say which version and platform, and what you were
doing. `F2` opens the session log, which is written to a file as well and is
usually the useful thing to quote. `Ctrl+H` lists every binding as your
configuration actually has them.

## Features

Everything below works with the keyboard, and most of it with the mouse too.
`Ctrl+H` lists every key, `F4` opens the tools, and `Ctrl+P` opens the command
palette, which finds any command by name. Quill's own guides are built in, so
the details of each feature are a few keys away (see
[Built-in Documentation](#built-in-documentation)).

### Syntax Highlighting for q

![Syntax Highlighting](./images/syntax.png "Syntax Highlighting")

q code is highlighted in any file ending in `.q`, in a REPL, in the output of a
query, and in the documentation. Keywords, built-ins, numbers, temporal values,
symbols, strings, comments and a lambda's parameters each get a colour of their
own, and an error, such as a string never closed, shows in red. Six themes are
built in (Dark, Light, Dracula and three Ayu variants) and can be changed while
Quill runs, from the settings (`F1`). The screenshot shows Dracula.

### Editing

Files open in tabs (`Ctrl+O` opens one from the file explorer, `Ctrl+N` starts a
new one), and Quill reopens the tabs a directory had open the next time it is
started there. Undo and redo, the system clipboard, moving, duplicating and
deleting lines, toggling comments, line numbers and a ruler are all a key away.
A file that something else has changed since Quill read it is never silently
saved over.

### Finding and Replacing

![Find & Replace](./images/find_replace.png "Find & Replace")

`Ctrl+F` finds in the open file and `Ctrl+R` replaces, with options for matching
case and for regular expressions. `Alt+Shift+F` searches every file under the
directory Quill was started in, narrowed by file patterns if you like, and opens
a result where it was found.

### Start a q REPL

![Start Q REPL](./images/start_repl.png "Start Q REPL")

`Alt+N` opens a REPL tab running q of its own; `Alt+O` asks for q's command-line
arguments first (a script to load, a port, a timer and so on) and a name for the
tab. Type an expression and press `Enter`: q's answer appears above, highlighted,
and formatted to the width of the tab rather than q's usual 80 columns. `Up` and
`Down` step through what you typed before, `Ctrl+C` interrupts a long-running
expression, and `F5` restarts q with the same arguments. A REPL's whole
transcript can be saved to a file.

### Connect to a q Process

![Connect To Q](./images/connect_to_q.png "Connect To Q")

`Ctrl+G` connects to a q process that is already running, on this machine or
another, with a user and password if it needs them. `Alt+Shift+G` connects again
to the last process you used from the same directory, even in an earlier
session, and `Alt+Q` disconnects.

### Save Connections

![Saved Connections](./images/saved_connections.png "Saved Connections")

Give a connection a name and it is saved. `Alt+G` lists the saved connections, to
connect to, add, edit or delete. **Passwords are never saved:** you are asked for
one the first time you connect in a session, and Quill forgets it when you quit.

### Query a q Process

![Query Q Process](./images/query_process.png "Query Q Process")

With a connection open, `Alt+R` runs the selection, or the line the cursor is on,
on that process. The result, or q's error, appears in the output panel under the
file, which keeps every result from the session, and the status bar says how long
the query took.

### Table Viewer

![Table Viewer](./images/table_viewer.png "Table Viewer")

`Alt+T` runs a query and shows the table it returns as a grid in a tab of its
own, with the column names kept along the top. A big table is fetched a piece at a
time as you move through it, so one of millions of rows opens as quickly as a
small one. Select cells with the keyboard or the mouse and copy them, `m` shows
the table's `meta`, and Save As writes the **whole** table as CSV.

### Graph Plotting

![Graph Plotting](./images/graph_plotting.png "Graph Plotting")

`g` in the table viewer draws a graph of the table. Choose the column along the
bottom and one or more to draw up the side, each as a line, an area, bars or a
scatter, with its own marker and colour. Titles, axis labels and bounds, and the
legend's place can be set too, or left to defaults. Numbers, dates and times all
work as axes. Save As writes the graph as a PNG.

### The Q Processes Tab

`Alt+P` opens a list of the q processes you want to keep an eye on. Each is
watched over a connection of its own, showing its process id, who it runs as and
when it last answered, and is retried if it drops; `i` shows when it started and
its memory use. From the list
you can start a new q process (it keeps running after Quill exits), add one
that is already running, connect to one, and exit, restart or kill one. The
list is kept between sessions.

### Built-in Documentation

![Documentation](./images/documentation.png "Documentation")

The q reference and Quill's own guides are built in, and need no network.
`Alt+I` on a q keyword, built-in or system command, in a file or a REPL, shows
how it is written, what it does, its parameters and worked examples, with a link
to KX's reference. **Browse Documentation**, in the tools (`F4`), opens the whole
library: the guides for every feature above, the q reference by group, and
Doc-Q's and Format-Q's guides. Typing searches all of it, names and the guides'
text alike.

### Tools

![Tools](./images/tools.png "Tools")

Built-in tools for working with q files, in the tools popup (`F4`) and on the
command line:

* **Doc-Q** writes Markdown documentation from the doc comments in your q files:
  a page per file, with each function's signature, parameters, return value and
  examples. Run it on the file you have open, or on a file or a whole directory,
  and any problem with the comments is listed with its line and column. From the
  command line it is `quill doc`.

* **Format-Q** tidies the layout of a q file: trailing spaces, the blank lines
  between code, the final newline, line endings and indentation, and, if you turn
  them on, nesting, closing brackets and the spacing after a `;` and inside
  brackets. It changes only whitespace, and checks every result before using it:
  if formatting would change what your code means, the file is left as it was.
  Settings are kept in `formatq.toml` files, per project or your own, and are
  changed from the **Format Settings** popup. From the command line it is
  `quill format`, with `--check` for CI.
