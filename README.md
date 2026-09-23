# Quill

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

| Your machine | Archive |
| ------------ | ------- |
| Linux, x86-64 (and Windows, under WSL) | `quill-<version>-x86_64-unknown-linux-musl.tar.gz` |
| Linux, ARM64 | `quill-<version>-aarch64-unknown-linux-musl.tar.gz` |
| Mac, Apple Silicon | `quill-<version>-aarch64-apple-darwin.tar.gz` |
| Mac, Intel | `quill-<version>-x86_64-apple-darwin.tar.gz` |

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
