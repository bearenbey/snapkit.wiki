# Troubleshooting

## snapcraft is not installed

```
snapkit: snapcraft is not installed: sudo snap install snapcraft --classic
```

Said before the build starts rather than after, because snapcraft's own
version of this arrives several minutes in.

## LXD is not answering

```
warning: LXD is not answering, and it is snapcraft's default backend:
           sudo snap install lxd
           sudo lxd init --auto
           sudo usermod -aG lxd "$USER"   # then: newgrp lxd
```

A warning rather than a refusal, because building on the host is a real answer
and you may have meant it:

```sh
snapkit build btop --destructive-mode
```

It is faster and it leaves its mess in your shell.

## The build container is wedged

An interrupted run leaves a container LXD will not re-attach craft-state to,
and every later build dies before it starts. snapkit reads snapcraft's own log
for it, removes the container and builds again:

```
warning: removed the wedged build container snapcraft-floorp-amd64-1234,
         and building again
```

By hand, if you would rather:

```sh
lxc --project snapcraft list
lxc --project snapcraft delete -f snapcraft-floorp-amd64-1234
```

## version mismatch: the packed payload reports the old release

```
snapkit: version mismatch: snapcraft.yaml says 12.17.1, the packed payload
         reports 12.17.0
```

craft-parts pulls a local file once and never looks at it again, so a release
published under the same filename as the one before it gets packed as its
predecessor. snapkit cleans such a part when the file under it is newer than
the last snap built there, so this should not happen now. If it does:

```sh
cd <project>
snapcraft clean <part>
snapkit build <name>
```

The check that caught it is doing its job. Do not disable it.

## no such file: the artifact is missing

```
snapkit: no <name>-*.tar.xz in <project> -- snapkit update <name> --force fetches it
```

The build opens a file that has to be sitting in the project directory, and it
is not there. `--force` fetches it even though the version has not moved.

A project in this state reads as *behind* in `snapkit check` rather than as up
to date, because fetching it back is exactly what an update does.

## gpg: NOT verified (release key not in your keyring)

The download's detached signature was found and checked, and the key that
signed it is not one you have. The update continues and says so. To make it a
real check, import the project's release key. For GNU projects:

```sh
curl -sO https://mirrors.kernel.org/gnu/gnu-keyring.gpg
gpg --import gnu-keyring.gpg
```

`gpg: upstream published no signature for this release` is a different thing:
there was nothing to check.

## An upstream will not answer

A check is bounded at fifteen seconds, however many requests it turns into,
and an upstream that cannot answer inside that is reported rather than waited
for:

```
NAME     BUILT   UPSTREAM  STATUS
demo     1.0     ?         https://example.invalid/releases/: timed out
```

Since checks run eight at a time, one dead host costs the whole run fifteen
seconds at worst, not fifteen per snap.

```
NAME     BUILT   UPSTREAM  STATUS
emacs    31.1    ?         https://ftp.gnu.org/gnu/emacs/: Connection reset by peer
```

The status column says what went wrong rather than reporting "up to date",
which is the point. Check the host by hand:

```sh
curl -sS -o /dev/null -w '%{http_code}\n' https://ftp.gnu.org/gnu/emacs/
```

If the host is gone rather than briefly down, point the snap at a mirror.
`ftp.gnu.org` is the one that does this most; `mirrors.kernel.org` serves the
same tree, tarballs and signatures:

```sh
snapkit track emacs index url=https://mirrors.kernel.org/gnu/emacs/ \
    'pattern=emacs-(\d+\.\d+(?:\.\d+)?)\.tar\.xz"' asset=emacs-{version}.tar.xz
```

## That upstream did not resolve

```
snapkit: emacs was left as it was, because that upstream did not resolve
```

The setting was tried before being written down and found nothing. Usually the
regex. `snapkit track kinds` prints a worked example for each kind. `--force`
writes it down anyway, for when the endpoint is down rather than the setting
wrong.

## A record could not be read

```
warning: btop could not be read and was left out: Expecting ',' delimiter: line 8
```

The register is meant to be edited, so one unreadable record is set aside
rather than taken as the end of it. Every command says which one until it is
fixed. The file is `~/.local/share/snapkit/snaps/btop.json`.

## That name is taken

Two repositories whose names collapse to the same snap name are refused rather
than one replacing the other. There are a great many repositories called
`bat`. `--name` keeps both.

## SNAPKIT_ARCH is not an architecture this knows

Deliberate. A name nothing recognises would quietly make every asset foreign
and leave nothing to package, which is the failure that module exists to
prevent. The names it knows are the Debian ones in
[Architectures](Architectures), and `uname` spellings are accepted too.

## Nothing in the release can be packaged

```
snapkit: owner/name v2.0 publishes nothing that can be packaged here
```

Not every project publishes Linux builds. `snapkit create owner/name` in the
dashboard shows everything that was attached and why each was passed over.

## A project is published without a file its recipe names

```
snapkit: something is published without vendor/toolchain.tar.gz, which its
         recipe names
```

The [shared database](The-Shared-Database) leaves out anything over a
megabyte, because that is a payload rather than packaging. A project that
needs one cannot be built from the database, and it is refused by name rather
than pulled and left to fail at build time.
