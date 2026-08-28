# snapkit

**Turn a GitHub release into a snap, and keep it that way.**

snapkit takes a repository, or a package file you already have, and hands
back a snap. It finds the newest release, works out which of the files
attached to it can actually be packaged, downloads that file, opens it to see
where the program and its desktop entry and icon really are, writes a
`snapcraft.yaml` around what it found, and builds it.

Then it writes the whole thing down, so the release after that is one
command rather than the same afternoon again.

```console
$ snapkit create aristocratos/btop
==> looking up aristocratos/btop
    newest release v1.4.7 (1.4.7), 11 files attached
    chose btop-x86_64-unknown-linux-musl.tar.gz -- a prebuilt archive,
      x86_64, linux, statically linked against musl
==> fetching btop-x86_64-unknown-linux-musl.tar.gz
==> opening the payload
    command bin/btop
    desktop entry btop.desktop
    icon copied to snap/gui/btop.svg
==> registered btop 1.4.7
==> built btop_1.4.7_amd64.snap (1 MB)
```

## Start here

| page | what is on it |
| --- | --- |
| **[Installing](Installing)** | building the snapkit snap, or running it out of a clone |
| **[Getting Started](Getting-Started)** | your first snap, from a repository, a file, or nothing at all |
| **[The Dashboard](The-Dashboard)** | one screen for the whole register, and what every key does |
| **[Command Reference](Command-Reference)** | every command and flag, in one table |

## How it works

Five things happen here, and every other page is one of them in detail.

**It opens the payload before writing anything.** A Go project's `.deb` puts
its binary in `usr/bin`, an Electron project's puts it in `opt/Name`, and the
desktop entry that names it is somewhere else again. The file has to be
downloaded to build anyway, so it is read first and the recipe is written
from what is in it. See [What It Can Package](What-It-Can-Package).

**It writes the result down.** Every snap gets a record, its recipe as the
yaml it actually is, and its icon, in a directory you can open in an editor.
A project directory can be thrown away and written back out from it. See
[The Register](The-Register).

**It knows where the next release will be.** Not everything is a GitHub
release. An apt repository, a listing of every version ever published, a
download endpoint that answers with a redirect, a bare git tag: each is a
shape you can point a snap at, and each is resolved once before it is written
down, so a wrong setting is a refusal now rather than a silent "up to date"
for a year. See [Tracking Upstreams](Tracking-Upstreams).

**It moves a project onto a new release without losing your edits.** An
update repoints the `source:` line, rewrites the checksum, and leaves the
rest of the file alone. Where the build opens a file sitting in the project
instead, it fetches that file, drops the superseded one, and replaces the
version everywhere the project spells it out. See [Updating](Updating).

**It can hand the result to another machine.** A folder of recipes published
in a git repository, read over plain https, so a project packaged once can be
built anywhere without being packaged again. See
[The Shared Database](The-Shared-Database).

## What it needs

- Linux, and Python 3.10 or newer. One dependency, `rich`.
- `snapcraft`, plus a build backend. LXD is snapcraft's default.
- Nothing else up front. `dpkg-deb`, `gpg`, `objdump` and `unsquashfs` are
  used where a particular payload or a particular project's checks call for
  them, and their absence is reported rather than assumed.

snapkit itself is a classic snap, because building a snap means running
snapcraft and writing project directories wherever you keep them, and a
confined snap can do neither.

## Where things live

| path | what is in it |
| --- | --- |
| `~/.local/share/snapkit/snaps/<name>.json` | the record: what it is, where it came from, what to fetch |
| `~/.local/share/snapkit/recipes/<name>.yaml` | the `snapcraft.yaml`, as text |
| `~/.local/share/snapkit/icons/<name>.<ext>` | lifted out of the payload when the snap was made |
| `~/.local/share/snapkit/projects/<name>/` | the project directory, unless `--dir` said otherwise |

`SNAPKIT_HOME` moves all of that. `SNAPKIT_ARCH` answers "which build is for
this machine" differently, which is how the tests cover eight architectures
on one. `SNAPKIT_DB_URL` points at a different shared database.

## Twenty-five recipes, already written

The [shared database](The-Shared-Database) that ships with this project holds
the packaging for 25 snaps, browsers and editors and emulators among them.
None of it has to be packaged again to be built:

```sh
snapkit db              # what is published
snapkit install zen     # fetch it, build it, and offer to install it
```

## What it does not do

- **Build from source.** That needs a dependency list, and guessing one from
  a repository nobody has read is where this would stop being reliable. What
  it packages is what upstream already built.
- **Prune anything.** The register scales; the built snaps do not. A thousand
  records is a megabyte. A thousand Electron apps is not.
- **Publish to the store.** Everything here is a local build, installed with
  `--dangerous`.
- **Speak for upstream.** A snap built from someone else's release is not
  published or endorsed by them, and every recipe snapkit writes says so in
  its description.

## How this was written

snapkit is co-authored with Claude, Anthropic's Opus 5 model, and roughly a
quarter of the source in the tree was written by it. The design of the tool,
the register and the update model, and the packaging decisions behind the
snaps came first, and the rest was built onto them. The
[README](https://github.com/bearenbey/snapkit#readme) has the full accounting,
including which recipes and which build scripts.
