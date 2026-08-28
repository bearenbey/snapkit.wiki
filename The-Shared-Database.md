# The Shared Database

A folder of recipes published in a git repository, so a project packaged on
one machine can be built on another without being worked out again.

```sh
snapkit db                    what is published, and how it compares to here
snapkit db pull               write every project into the current directory
snapkit db pull zen godot     just those
snapkit install zen           fetch it, build it, and offer to install it
snapkit db publish <dir>      write the database out of the projects here
```

In the dashboard, `g` reads the database, says how many of its snaps are not
registered here, and asks before writing anything.

Nothing needs a token, a login or git. The files are read over https from
`raw.githubusercontent.com`. `SNAPKIT_DB_URL` points at a different database,
which is how the tests reach one on disk.

## What is published

A snap is more than its `snapcraft.yaml`. Three of the twenty-five build from
the recipe alone, and the rest also need a launcher, an overlay tree, a
`pack.py` or a hook, so a project is published whole.

| in | out |
| --- | --- |
| `snap/snapcraft.yaml`, `snap/hooks/`, `snap/local/`, `snap/gui/` | `*.snap`, `*.deb`, `*.AppImage`, `*.tar.*`, `*.zip` |
| `overlay/`, `launcher/`, `vendor/` | `prime/`, `parts/`, `stage/`, `work/`, `cache/` |
| `pack.py`, `diagnose.py`, `launcher`, `README.md` | `__pycache__/`, `.git/`, `*.pyc` |

The release a project was built from, the `.snap` it produced and any build
tree stay out. Anything over a megabyte is a payload rather than packaging,
whatever it is called, and is left out too.

## index.json

The file list, with a sha256 and an executable bit for each, plus the record
fields a project cannot tell you about itself: where its release comes from,
and how an update reaches its packaging.

That split is the whole idea. Reading a project says what it builds, never
where it came from. The record says where it came from.

A project whose recipe names a file too large to publish is marked incomplete
and refused by name, rather than pulled and left to fail at build time:

```console
$ snapkit db pull something
snapkit: something is published without vendor/toolchain.tar.gz, which its
         recipe names
```

## Publishing your own

```console
$ snapkit db publish ~/somewhere/snap-db
    btop: 3 files
    clamui: 4 files
    ...
==> published 25 snaps to ~/somewhere/snap-db
```

It writes the folder out of the projects registered here, `index.json`
included, along with a README saying what the folder is. Publishing into an
empty directory gives a whole database; publishing again refreshes it.

`snapkit db` on its own says which of your projects have moved on since they
were last published:

```console
$ snapkit db
    https://raw.githubusercontent.com/bearenbey/snapkit/main/snap-db
    * btop                1.4.7             Resource monitor for processor, mem…
    ~ floorp              12.17.0           A Firefox-based browser built aroun…
    + newthing            0.1.0             Something packaged here and not yet…

    *  registered here    ~  differs from the database    +  here but not published
warning: 1 project(s) have moved on: snapkit db publish <dir> writes them out
```

Point `SNAPKIT_DB_URL` at your own and `db`, `db pull` and `install` read it
instead.

## Installing something out of it

`install` is the whole loop in one command:

```console
$ snapkit install zen
==> reading the database
==> wrote ~/.local/share/snapkit/projects/zen
==> fetching zen.linux-x86_64.tar.xz
==> snapcraft pack
==> built zen_1.21.15b_amd64.snap (98 MB)
    install it? it is not signed, so this installs with --dangerous. [y/N]
```

Fetch, build, and ask before anything touches the system. Nothing is installed
without being asked.
