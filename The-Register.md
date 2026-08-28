# The Register

Everything snapkit knows is in a directory, not a file. It lives at
`~/.local/share/snapkit/`, or `$SNAP_USER_COMMON/` inside the snap, or
wherever `SNAPKIT_HOME` points.

```text
snaps/btop.json        what it is, where it came from, what to fetch
recipes/btop.yaml      the snapcraft.yaml, as text
icons/btop.svg         lifted out of the payload when it was made
projects/btop/         the project directory, unless --dir said otherwise
```

## Why a directory

It began as one JSON file holding all of it, which is the obvious thing and
does not last. Recipes are most of the weight. At sixteen snaps they were 78%
of the file, so every record carried several kilobytes almost nothing reads,
and a change to any field rewrote the lot. At a thousand snaps that is 5.5 MB
reparsed by every command and rewritten by every `add`, which a create does
three times: about 130 ms of JSON per create, before any work.

Split up, at a thousand snaps:

| | one file | a directory |
| --- | --- | --- |
| read the register | 14.8 ms | 17.5 ms |
| change one snap | 27.7 ms | 0.1 ms |
| on disk, read to list | 5.5 MB | 0.95 MB |

Reading costs slightly more, a thousand small opens rather than one big parse.
In exchange, changing one snap no longer costs anything at all: it writes one
small file however many there are. The recipe is read only when something asks
for it, so listing a thousand snaps reads none of them.

A register from before this changed is migrated on first use, and the old file
is kept beside it as `snapkit.json.migrated` rather than deleted.

## It is meant to be edited

Each piece stays a thing you can open: the record is legible JSON, the recipe
is a yaml file your editor already understands.

Because it is meant to be edited, a record that cannot be read is set aside
rather than taken as the end of the register. One typo costs that record and
not the other nine hundred and ninety nine, and every command says which one
it was until it is fixed:

```console
$ snapkit list
warning: btop could not be read and was left out: Expecting ',' delimiter: line 8 column 3
```

## What a record holds

Most of it is read off the project and can be read again. These are the fields
that say the things a project cannot say about itself:

| field | what it says |
| --- | --- |
| `repo` | the GitHub repository it packages, where that is the upstream |
| `upstream` | a shape out of `sources.py`, where it is not. See [Tracking Upstreams](Tracking-Upstreams) |
| `style` | `artifact` if the build opens a file sitting in the project, `recipe` if snapcraft fetches the source itself |
| `asset` / `asset_pattern` | the file taken from the release, and what it will be called next time |
| `asset_glob` | matches that file in every release, so the superseded one is cleaned up |
| `local_asset` | what the build opens it as, where upstream's name is not it |
| `source_anchor` | which `source:` line an update repoints, so a second one is left alone |
| `checksums` | where upstream publishes the checksum, when it is not beside the file |
| `verify` | what a download is checked against before it is trusted |
| `write_version` | whether a `version:` line has to be written, for a recipe snapcraft does not adopt one for |
| `pack` | the file exposing `build(project)`, for a project that wraps the build. See [Writing a Build Script](Writing-a-Build-Script) |
| `build_with` | a shell command to build with, for a project that is neither |

`asset_glob` and `local_asset` belong to the project rather than the upstream,
so they are named once and not repeated inside `upstream`. The exception is
the `local` shape, where the glob is also how the file is found in the first
place.

## What it buys

- a project directory can be deleted and written out again from the record
- paste a repository you have already used and it says so, rather than making
  a second copy of it
- removing a snap removes its record, its recipe and its icon

Two repositories whose names collapse to the same snap name are refused rather
than one replacing the other. There are a great many repositories called
`bat`. Pass `--name` to keep both; the dashboard picks a free name and says
so, rather than throwing away a build it has already made.

## Removing

```sh
snapkit remove btop        # asks first
snapkit remove btop --yes  # does not
```

It forgets the record and the recipe stored with it. The project directory is
left where it is, because deleting files you may have edited is a bigger thing
than forgetting a record and should not be what one keystroke does.

## Reading it

```sh
snapkit list               # everything, one line each
snapkit search monitor     # by name, repository or summary
snapkit show btop          # one record in full, recipe included
```
