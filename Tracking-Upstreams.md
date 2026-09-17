# Tracking Upstreams

A GitHub release is the common case, not the only one. Of the 30 projects in
the [shared database](The-Shared-Database), eight are not a release at all:
Signal, Sublime Text, Unity Hub and Waterfox publish into apt repositories of
their own; Emacs and ffmpeg publish a directory listing of every version there
has ever been; Discord and Mozilla, for Firefox ESR, answer a download
endpoint with a redirect and put the version in the path it redirects to. Two
more do use GitHub but attach no source tarball, so what there is to fetch is
the archive GitHub rolls from a tag.

`snapkit track` says which of those a snap is, and what to read.

```console
$ snapkit track sublime-text apt base=https://download.sublimetext.com \
      package=sublime-text index=https://download.sublimetext.com/apt/stable/Packages
==> sublime-text: apt base=https://download.sublimetext.com package=sublime-text …
    upstream has 4200
    which it publishes as sublime-text_build-4200_amd64.deb
==> sublime-text is tracked against apt: sublime-text
```

## The kinds

| kind | how it finds the version | needs |
| --- | --- | --- |
| `apt` | the newest stanza for this architecture in a `Packages` index, ordered the way dpkg orders versions | `base`, `package`, and `index` if it is not the Debian default path |
| `index` | a regex with one group, over a listing of every release | `url`, `pattern`, `asset` |
| `redirect` | a HEAD request, and a regex over where it redirects to | `url`, `pattern`, `asset`, `download` |
| `tag-archive` | the newest tag on a GitHub repository | `repo`, `asset`, `download`, and `prefix` if the tag has one |
| `local` | the newest matching file in the project folder | nothing, though `glob` narrows it |

Two more forms that are not shapes:

```sh
snapkit track <name> repo owner/name   # put it back on GitHub releases
snapkit track <name> none              # stop checking it against anything
snapkit track <name>                   # say what it is on now, and what that has
snapkit track kinds                    # the table above, with a worked example each
```

`track <name> repo` reads the release while it is there, to relearn which
file to take and what its name will look like next time.

## Settings every kind takes

| | |
| --- | --- |
| `local` | what to save the file as here, if not its own name |
| `glob` | matches every version of that file, so the superseded one is cleaned up |

`asset` and `download` are templates. `{version}`, `{tag}`, `{asset}` and
`{arch}` are filled in once the version is known. `{arch}` stays in the
recorded URL rather than being filled in when it is written down, because a
record travels through the shared database and one with `binary-amd64` baked
into it would have every other port reading amd64's index and quietly never
updating.

## Worked examples

An apt repository:

```sh
snapkit track signal-desktop apt \
    base=https://updates.signal.org/desktop/apt package=signal-desktop
```

A listing of every release, with a regex that says which part is the version:

```sh
snapkit track emacs index url=https://mirrors.kernel.org/gnu/emacs/ \
    'pattern=emacs-(\d+\.\d+(?:\.\d+)?)\.tar\.xz"' asset=emacs-{version}.tar.xz
```

A download endpoint that redirects:

```sh
snapkit track discord redirect \
    'url=https://discord.com/api/download?platform=linux&format=deb' \
    'pattern=/apps/linux/([^/]+)/' asset=discord-{version}.deb \
    download=https://dl.discordapp.net/apps/linux/{version}/{asset}
```

A tag with no release attached to it:

```sh
snapkit track mpv tag-archive repo=mpv-player/mpv prefix=v \
    asset=mpv-{version}.tar.gz \
    download=https://github.com/mpv-player/mpv/archive/refs/tags/{tag}.tar.gz
```

Quote the pattern. A regex is full of characters your shell wants.

## It is resolved before it is written down

This is the point of the command rather than a nicety. An upstream written
down without being tried reads as "up to date" for as long as nobody looks,
which is the one failure mode a version checker must not have.

```console
$ snapkit track emacs index url=https://ftp.gnu.org/gnu/emacs/ \
      'pattern=emacs-(\d+)\.tar\.gz' asset=emacs-{version}.tar.gz
==> emacs: index url=https://ftp.gnu.org/gnu/emacs/ pattern=emacs-(\d+)\.tar\.gz …
snapkit: emacs was left as it was, because that upstream did not resolve:
           nothing matching emacs-(\d+)\.tar\.gz in https://ftp.gnu.org/gnu/emacs/

           `snapkit track kinds` says what index takes; --force writes it
           down unresolved
```

The record is left exactly as it was. Refused before anything is tried at
all: a regex that does not compile, a regex with two capturing groups where
one version is wanted, and a `{tag}` asked of a shape that has no tag to
give.

`--force` is for the case where the endpoint is down rather than the setting
wrong, and it says in the output that it did that.

Resolving is bounded at fifteen seconds, like a check, so an endpoint that
never answers is a refusal rather than a hang. The record is left as it was
either way.

## Checking

```console
$ snapkit check
NAME                 BUILT            UPSTREAM         STATUS
btop                 1.4.7            1.4.7            up to date
discord              1.0.154          1.0.155          UPDATE AVAILABLE (discord-1.0.155.deb)
emacs                31.1             31.1             up to date
signal-desktop       8.25.0           8.25.0           up to date
```

Every one of them is checked against its real upstream rather than reported
as "not tracked". When a host will not answer, that is what the status column
says, rather than "up to date":

```console
$ snapkit check emacs
NAME                 BUILT            UPSTREAM         STATUS
emacs                31.1             ?                https://ftp.gnu.org/…: Connection reset by peer
```

See [Troubleshooting](Troubleshooting) when that happens, and
[Updating](Updating) for what moving onto a new release does to a project.

## The command line and the dashboard agree

The rule that an upstream which resolves to nothing must not be written down
is the one rule here that cannot be got wrong quietly. It used to live in two
places, the terminal and the dashboard, which could disagree. It is
`update.retrack` now, and both go through it.
