# Getting Started

There are three ways to start, and they differ only in what you have in your
hand.

| you have | say |
| --- | --- |
| a repository | `snapkit create owner/name` |
| a file | `snapkit create ./thing.deb`, or the folder it is in |
| neither | `snapkit create`, and it asks |

## From a repository

```console
$ snapkit create aristocratos/btop
==> looking up aristocratos/btop
    newest release v1.4.7 (1.4.7), 11 files attached
    chose btop-x86_64-unknown-linux-musl.tar.gz -- a prebuilt archive,
      x86_64, linux, statically linked against musl
==> fetching btop-x86_64-unknown-linux-musl.tar.gz
    sha256 5099054dd6a101bd12eb6ff3702a9a6a3f57aaa27923a0da478ae5b517faf335
==> opening the payload
    command bin/btop
    desktop entry btop.desktop
    icon copied to snap/gui/btop.svg
    looks like terminal
==> wrote ~/.local/share/snapkit/projects/btop/snap/snapcraft.yaml
==> registered btop 1.4.7
==> built btop_1.4.7_amd64.snap (1 MB)
```

Six steps, and the third is the one that matters: the file is opened and the
recipe is written from what is inside it, not from a template with a hole in
it. [What It Can Package](What-It-Can-Package) is about how the file was
chosen and what was read out of it.

The repository can be given any way you have it. All four of these are the
same repository:

```
aristocratos/btop
https://github.com/aristocratos/btop
https://github.com/aristocratos/btop.git
https://github.com/aristocratos/btop/releases/tag/v1.4.7
```

## From a file you already have

Plenty of things worth packaging were handed to you rather than published: a
download somebody sent, a build off a colleague's machine, a `.deb` that was
never on the internet at all.

```console
$ snapkit create ~/Downloads/freetube_0.25.2_amd64.deb
==> opening freetube_0.25.2_amd64.deb
    chose freetube_0.25.2_amd64.deb -- a Debian package: carries its own
      desktop entry and icon, x86_64 (amd64)
==> opening the payload
    command opt/FreeTube/freetube
    desktop entry usr/share/applications/freetube.desktop
    looks like electron, gui
    copied freetube_0.25.2_amd64.deb into ~/.local/share/snapkit/projects/freetube
==> registered freetube 0.25.2
    tracked against that folder: drop a newer freetube_*_amd64.deb in and
      `snapkit check` will say so
```

Everything that happens for a release asset happens here, minus the download.
The file is copied in beside the recipe that names it, and named rather than
pointed at, so the project can be moved and still build.

No `source-checksum` is written. There is no upstream to have published one,
and a checksum of a file against itself only restates that it has not
changed.

Point it at a folder and it looks in there. `--local` makes sure a name that
could be read as a repository is treated as a path.

## From nothing at all

```console
$ snapkit create
What should this snap be made from?

  packages in /home/you/Downloads
    1. freetube_0.25.2_amd64.deb  0.25.2    a Debian package: carries its own …
    2. app-2.1-x86_64.AppImage    2.1       an AppImage, which has to be unpacked

  [1-2]  package that file
  [r]    a GitHub repository -- owner/name, or a URL
  [p]    a path to a package file, or a folder to look in
  [q]    nothing
```

This is the case the prompt exists for. The answer to "I downloaded this, can
you package it" should not be "first find me a URL".

## What you got

```text
~/.local/share/snapkit/
  snaps/btop.json        the record
  recipes/btop.yaml      the snapcraft.yaml, as text
  icons/btop.svg         lifted out of the payload
  projects/btop/         the project directory, with the recipe written into it
```

Both halves matter. The project directory is what snapcraft builds. The
register is what lets you delete that directory and write it back out.
`--dir` puts the project somewhere else, such as beside the other packaging
you keep.

## Useful flags on create

| | |
| --- | --- |
| `--no-build` | write the project, do not run snapcraft |
| `--tag v1.2.3` | a release other than the newest |
| `--asset 2` or `--asset <filename>` | a different file in that release |
| `--name something-else` | when the repository name is not the snap name |
| `--dir ~/packaging/btop` | where the project goes |
| `--local` | what was given is a path, never a repository |
| `--plain` | never take over the terminal, even on a tty |

## Then what

```sh
snapkit list              # what is registered
snapkit check             # what has a newer release upstream
snapkit update btop       # move onto it and rebuild
snapkit show btop         # the record in full, recipe included
```

The build is not installed unless you say so. Whatever it produced is a
`.snap` in the project directory:

```sh
sudo snap install --dangerous btop_1.4.7_amd64.snap
```

## Packaging you already have

`snapkit import ../btop-snap` registers a project that exists already,
reading its recipe, version, summary and icon out of it. Nothing is inferred
that cannot be read, and one thing that can be read is deliberately not acted
on: a repository worked out from a URL in a README is recorded but left
inert, because updating rewrites a recipe and repoints it at a release. Pass
`--repo owner/name` to confirm one.

See [The Register](The-Register) for the fields an import fills in, and
[Tracking Upstreams](Tracking-Upstreams) for the projects whose releases are
not on GitHub at all.
