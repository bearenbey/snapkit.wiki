# Installing

snapkit is not on the snap store. There are two ways to run it: build the
snap and install it, or run it out of a clone. Both need the same things
underneath.

## What it needs

| | |
| --- | --- |
| Linux | it packages Linux software and drives snapcraft |
| Python 3.10 or newer | `match`, and the typing it uses |
| [rich](https://pypi.org/project/rich/) 13 or newer | the dashboard. The only dependency |
| `snapcraft` | `sudo snap install snapcraft --classic` |
| a snapcraft backend | LXD by default. See below |

Used when a particular payload or project asks for them, and reported rather
than assumed when they are missing: `dpkg-deb` for a zstd-compressed `.deb`,
`gpg` for a detached signature, `objdump` and `unsquashfs` for the projects
whose build checks what it just packed.

## LXD

snapcraft builds in a container. Without one it says so, but only after
pulling the recipe apart, so snapkit checks first and tells you up front:

```sh
sudo snap install lxd
sudo lxd init --auto
sudo usermod -aG lxd "$USER"    # then log out, or: newgrp lxd
```

`--destructive-mode` builds on the host instead, with no container. It is
faster and it leaves its mess in your shell.

## Build the snap

```console
$ ./build.py
==> snapcraft pack
...
==> snapkit_0.1.0_amd64.snap  (24 MB)
==> install it with: sudo snap install --dangerous --classic snapkit_0.1.0_amd64.snap
```

`--dangerous` because the snap is not signed by the store. `--classic`
because building a snap means running snapcraft and writing project
directories wherever you keep them, and a confined snap can do neither.

`./build.py --destructive-mode` passes the flag through, and skips the LXD
warning while it is at it.

## Run it out of a clone

```sh
git clone https://github.com/bearenbey/snapkit
cd snapkit
python3 -m pip install rich      # or: sudo apt install python3-rich
./snapkit.py
```

`snapkit.py` puts its own directory on the path and hands off to
`snapforge.cli`. There is nothing to install and nothing to build.

## Where it keeps things

| | |
| --- | --- |
| out of a clone | `~/.local/share/snapkit/`, or `$XDG_DATA_HOME/snapkit` |
| as a snap | `$SNAP_USER_COMMON`, which is `~/snap/snapkit/common` |
| either way | `SNAPKIT_HOME` overrides it |

The register is a directory of small files, not a database. See
[The Register](The-Register) for what is in it.

## The three environment variables

| | |
| --- | --- |
| `SNAPKIT_HOME` | where the register lives |
| `SNAPKIT_ARCH` | answer "which build is for this machine" differently. See [Architectures](Architectures) |
| `SNAPKIT_DB_URL` | read a different [shared database](The-Shared-Database) |

## Checking it works

```console
$ snapkit list
NAME                 VERSION          KIND      UPSTREAM
```

An empty register on a fresh install. [Getting Started](Getting-Started) has
what to do about that.
