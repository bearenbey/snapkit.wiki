# What It Can Package

A release page is a pile of files, most of which are for somebody else. This
is how one of them is chosen, and what happens to it after that.

## The three shapes

| shape | what happens to it |
| --- | --- |
| `.deb` | unpacked by snapcraft and staged whole |
| `.tar.gz` `.tar.xz` `.tar.bz2` `.tar.zst` `.tgz` `.txz` `.tbz` `.tbz2` `.tar` `.zip` | staged, with the single top-level directory folded away |
| `.AppImage` | asked to unpack itself, and what falls out is staged |

Building from source is not handled. That needs a dependency list, and
guessing one from a repository nobody has read is where this would stop being
reliable. What it packages is what upstream already built.

## What is filed out first

Nothing is scored until the obviously wrong things are gone:

| | |
| --- | --- |
| a checksum or signature | `.sig` `.asc` `.sha256` `.sha512` `.md5` `.pem` `.cert` `.sbom` `.zsync` `.blockmap` `.intoto.jsonl`, and bare `.txt` `.json` `.yml` `.yaml` |
| packaging for somewhere else | `.rpm` `.exe` `.msi` `.dmg` `.pkg` `.apk` `.ipa` `.flatpak` `.pacman` `.ebuild` `.nupkg` `.jar` `.msix`, and `.snap` |
| built for another OS | `windows` `win32` `win64` `w64` `mingw` `msvc` `cygwin` `darwin` `macos` `osx` `freebsd` `netbsd` `openbsd` `android` `solaris` `haiku` |
| built for another architecture | see [Architectures](Architectures) |

A Windows build does not always say Windows. mpv publishes
`mpv-v0.41.0-x86_64-w64-mingw32.zip`, and `w64` and `mingw32` were in neither
list once, so a Windows build was offered as a Linux one.

`snapkit show <name>` says which asset was taken. In the dashboard, a release
with more than one usable file stops and asks, showing what each one scored
and why.

## The scoring

Everything left is scored, and the top pick is a default rather than a
decision.

| | points |
| --- | --- |
| it is a `.deb` | 100 |
| it is an archive | 80 |
| it is an AppImage | 60 |
| it names this architecture, however upstream spells it | +25 |
| it names no architecture at all | +10 |
| it says `linux`, `gnu`, `musl`, `ubuntu` or `debian` | +15 |
| `musl` | +10 |
| `static` | +8 |

A `.deb` wins because it carries its own desktop entry and icon, so there is
less to work out. An AppImage loses because it has to be talked into
unpacking itself before anything can be read.

Naming no architecture is worth something rather than nothing, because it
usually means the only build there is.

Two assets can score the same. clamui ships `clamui-privileged-helper` beside
`clamui`, and on the name alone the helper sorted first, so the tie is broken
on the leading name matching what is being packaged, then on the shorter
name, then alphabetically.

## Taking a different one

```sh
snapkit create <repo> --asset 2                  # by its number in the list
snapkit create <repo> --asset btop-arm64.tar.gz  # by name
```

## Then the file is opened

The chosen file is downloaded and read before a single line of recipe is
written, because guessing is wrong often enough to be useless. A Go project's
`.deb` puts its binary in `usr/bin`; an Electron project's puts it in
`opt/Name`; the desktop entry that names it is somewhere else again.

Read out of it:

- the command, and whether it is a terminal program, a GUI or an Electron app
- the desktop entry, wherever it is
- the icon, which is copied into `snap/gui/`
- the version, where the payload states one

What that adds up to decides the interfaces the recipe asks for. A GUI gets
the desktop set; an Electron app gets what Electron needs on top.

A `.deb` is read here rather than shelled out to. It is an `ar` archive whose
interesting member is a tar, and Python reads both. `dpkg-deb` is only needed
for the zstd-compressed ones.

## The next release

The asset name is turned into a pattern with the version taken out of it, so
the same file can be found in later releases. Upstreams do rename things:
btop's musl build went from `.tbz` to `.tar.gz` in a patch release. When the
stored pattern stops matching, the best asset of the same kind is taken
instead and you are told that it happened, rather than the update failing or
quietly packaging something else.

## What it refuses

A release with nothing usable in it is an error that says what was there:

```console
$ snapkit create someone/windows-only
snapkit: someone/windows-only v2.0 publishes nothing that can be packaged
         here -- `snapkit create someone/windows-only` says what it does publish
```

Not every project publishes builds. That is a fact about the project, and
saying so is better than packaging the wrong file.
