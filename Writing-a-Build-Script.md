# Writing a Build Script

Most projects hand their recipe to snapcraft and that is the end of it. Some
need work a recipe cannot express: checking that what was packed is the
release it claims, reading a version out of an `application.ini`, warning
about a library a classic snap will need from the host.

Those keep a `pack.py` beside the recipe. `snapkit build` imports it and calls
its `build(project)`.

```python
def build(project):                       # floorp-snap/pack.py
    tarball = project.artifact("floorp-linux-x86_64.tar.xz")
    project.run("snapcraft", "pack")
    built = project.directory / f"floorp_{project.version}_amd64.snap"
    check_the_packed_snap(project, built)
    return built
```

Return the `.snap` it produced. Raise, or call `project.die`, when it should
not have one.

## A pack.py imports nothing

Everything it can use is on the `project` it is handed. That dependency runs
this way round on purpose: these scripts used to reach the shared half of
themselves along a relative path, which stops working the moment the tool is
installed as a snap, and meant every project spent four lines on `sys.path`
before it could say anything about itself.

The project directory is the working directory while it runs, and the working
directory is put back afterwards however it exits.

## What is on `project`

**Saying things.** These go to the terminal, or to the dashboard's log pane
when the build was started from there.

| | |
| --- | --- |
| `project.say(text)` | a step |
| `project.note(text)` | a detail under it |
| `project.warn(text)` | something worth seeing that is not fatal |
| `project.die(text)` | stop, with that as the reason |

**What is being built.**

| | |
| --- | --- |
| `project.app` | the snap name |
| `project.directory` | the project directory, as a `Path` |
| `project.version` | the version the packaging currently spells out |
| `project.yaml` | whichever of `overlay/meta/snap.yaml` and `snap/snapcraft.yaml` carries the metadata |
| `project.prime` | `prime/`, for a build that assembles its own tree |

**Before starting.**

| | |
| --- | --- |
| `project.need_tools("snapcraft", "objdump")` | dies naming the first one missing |
| `project.need_file(path, hint="")` | dies if it is not there |
| `project.artifact("floorp-*.tar.xz")` | the one file matching that glob, dying on none or more than one |
| `project.gnome_platform()` | the gnome platform snap, dying if it is not installed |
| `project.check_version(found, what)` | refuse to pack a payload that is not the version the recipe claims |

**Running things.** `run` raises on a non-zero exit unless you pass
`check=False`, and its output goes wherever the reporter is. A command that
starts with `snapcraft` also picks up whatever flags snapkit itself was given
for it, so `snapkit build <name> --destructive-mode` reaches a project that
runs snapcraft from here.

```python
project.run("snapcraft", "pack")
sha = project.capture("sha256sum", tarball)
```

**Fetching.** `project.download(url, destination, sha="")` and
`project.sha256(path)`.

**Assembling a tree by hand**, for the projects snapcraft cannot build:

| | |
| --- | --- |
| `project.fresh_prime("bin", "meta")` | an empty `prime/` with those directories in it |
| `project.copy(src, dst, executable=False)` | one file in, making its parent |
| `project.copy_overlay("bin/launcher")` | `overlay/<path>` into `prime/<path>` |
| `project.gnome_helpers()` | the desktop and font helpers out of the gnome platform snap |
| `project.configure_hook()` | the stub hook snapd runs when one is declared |
| `project.make_executable(path)` | +x on a file, or on everything in a directory |
| `project.pack()` | `snap pack prime/`, named for the app, version and architecture |

**Checking what you built.** `project.missing_libraries(binary)` returns what
`ldd` cannot resolve; `project.warn_missing(binary, hint)` says it out loud.

**More than one file.** `project.module("checks.py")` imports another file of
this project's own build, from beside it.

**Version ordering.** `project.deb_compare(a, b)` is dpkg's ordering, for a
project reading an apt index.

## What snapkit does around it

Before your `build()` is called, any part whose source is a file in the
project directory and is newer than the last snap built there is cleaned.
craft-parts pulls such a file once and never looks at it again, so a release
published under the same filename would otherwise be packed as its
predecessor. You do not have to clean it yourself.

## Registering one

The record field is `pack`, and it names the file:

```console
$ snapkit show floorp | grep pack
            pack  pack.py
```

`snapkit import ../floorp-snap` picks it up when the file is called `pack.py`.
A project that builds with something else entirely uses `build_with` instead,
which is a shell command rather than an import.
