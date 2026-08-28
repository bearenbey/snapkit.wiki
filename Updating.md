# Updating

```sh
snapkit check              # ask every registered upstream what it has now
snapkit check btop emacs   # or just these
snapkit update btop        # move onto it, and rebuild
snapkit update btop --force  # redo it even though it is already current
```

In the dashboard, `r` rechecks everything and `u` updates whatever the cursor
is on.

## Two things a project can mean by "the source"

An update has to know which, because they are rewritten differently.

**A recipe that names a URL.** snapcraft fetches it at build time. The update
repoints that one `source:` line, rewrites its `source-checksum:`, and leaves
every other edit in the file alone. Where a recipe has more than one `source:`
the record says which one an update owns, so a second is left where it is.

**A build that opens a file sitting in the project.** The file has to be there
before the build can start, so the update downloads it there, drops the
superseded one, and replaces the version wherever the project spells it out:
the recipe, the overlay metadata, the README.

Every line it rewrites is printed, because a bump should be reviewable without
diffing afterwards, and that matters most when a version string turns up
somewhere nobody expected it.

## Your edits survive

The generated `snapcraft.yaml` is meant to be opened in an editor. Add an
interface, change the confinement, add a part: an update moves the version,
the source URL and its checksum, and leaves the rest.

The register keeps the recipe as text, and `snapkit build` takes an edited
file on disk back into the record before it builds, so the two do not drift.

## When the asset is renamed

Upstreams rename things. btop's musl build went from `.tbz` to `.tar.gz` in a
patch release. The stored pattern stops matching, and rather than failing or
quietly packaging something else, the best asset of the same kind is taken and
you are told it happened.

## What a download is checked against

| where the checksum comes from | who does this |
| --- | --- |
| the release's own checksum file | most GitHub projects |
| a checksum manifest elsewhere, named in the record | projects that publish one away from the file |
| a detached GPG signature | Emacs, ffmpeg |
| a file that has to be inside the tarball | the tag archives |
| nothing | a file you handed it, which has no upstream to have published one |

The tag archives are checked against something inside the tarball because a
tag that does not exist answers with GitHub's 404 page rather than an error,
and a 404 page has no checksum to disagree with.

GPG verification needs the release key in your keyring, which it is not by
default. Until it is there the update says
`gpg: NOT verified (release key not in your keyring)` and carries on. See
[Troubleshooting](Troubleshooting).

## The version in the register is a cache

Not the authority. A project can be edited by hand between builds, so opening
the register re-reads the version out of every project still on disk and puts
the record back in line. `list` and `check` cannot report a stale one.

Two cases that look like failures and are not:

- **a record whose project directory is gone** keeps the last version it was
  known to be on, because there is nothing better to say
- **a project whose artifact has gone missing** reads as behind rather than as
  up to date and broken, because fetching it back is exactly what an update
  does

## Rebuilding without going upstream

```sh
snapkit package btop        # build it from the register, no lookup, no download
snapkit build btop          # hand the project as it stands to snapcraft
```

`package` takes whatever you have: the name, the repository, a pasted URL, or
a word from the summary. Delete the project directory and it writes it back
out, `snapcraft.yaml` and icon and all. snapcraft still fetches whatever the
recipe names and checks it against the checksum written in at the time.

Giving `create` a repository it already knows does the same rather than
telling you off:

```console
$ snapkit create https://github.com/aristocratos/btop
    aristocratos/btop is already registered as btop (1.4.7) -- building it
      from the register
    (--name makes a second one; `snapkit update btop` looks for a newer release)
```

## One thing the build does for you

A part whose source is a file in the project directory is pulled once and
never looked at again by craft-parts, so a release published under the same
filename as the one before it would be packed as its predecessor. Before
packing, snapkit cleans any part whose file is newer than the last snap built
there. An unchanged rebuild still finds every step cached.
