# Command Reference

```
snapkit <command> [names or a repository] [flags]
```

With no command at all it opens [the dashboard](The-Dashboard).

## Making something

| command | what it does |
| --- | --- |
| `snapkit create <repo>` | make a snap from a repository |
| `snapkit create ./thing.deb` | or from a `.deb`, archive or AppImage you have |
| `snapkit create ~/Downloads` | or from whichever of those is in there |
| `snapkit create` | and with nothing named, it asks |
| `snapkit import <dir>` | register packaging that already exists |
| `snapkit package <name\|repo>` | build one already registered, from the register |
| `snapkit build <name>` | hand the project as it stands to snapcraft |
| `snapkit install <name>` | fetch it from the database, build it, offer to install it |

A repository can be given any way you have it: `owner/name`, the browser URL,
the clone URL, or a link to a release page.

## Reading the register

| command | what it does |
| --- | --- |
| `snapkit list` | what is registered |
| `snapkit search <text>` | find one by name, repository or summary |
| `snapkit show <name>` | one record in full, including the recipe |
| `snapkit remove <name>` | forget a snap, and its recipe with it |

## Keeping up

| command | what it does |
| --- | --- |
| `snapkit check [name ...]` | what has a newer release upstream |
| `snapkit update <name> [...]` | move onto that release and rebuild |
| `snapkit track <name>` | where its releases are looked for, and what is there now |
| `snapkit track <name> <kind> ...` | look for them somewhere that is not a release |
| `snapkit track <name> repo owner/name` | put it back on GitHub releases |
| `snapkit track <name> none` | stop checking it against anything |
| `snapkit track kinds` | every kind of upstream, and what each one needs |

## The shared database

| command | what it does |
| --- | --- |
| `snapkit db` | what the database holds, and how it compares to here |
| `snapkit db pull [name ...]` | write those projects here, or all of them |
| `snapkit db publish <dir>` | write the database out of the projects here |

## Flags

| flag | on | what it does |
| --- | --- | --- |
| `--name <name>` | create, import | what to call the snap, if not the repository name |
| `--tag <tag>` | create | a release other than the newest |
| `--asset <name\|n>` | create | the release file to build from, by name or by its number |
| `--repo owner/name` | import | the upstream repository, when the project does not say |
| `--dir <path>` | create, import | where to write the project |
| `--no-build` | create, package | write the project but do not run snapcraft |
| `--local` | create | treat what was given as a path, never as a repository |
| `--force` | update, track | redo a project already current; write down an upstream that did not resolve |
| `--yes` | remove | do not ask first |
| `--plain` | any | never take over the terminal, even on a tty |
| `--destructive-mode` | anything that builds | let snapcraft build on this host rather than in a container |
| `-h`, `--help` | any | this, roughly |

`--destructive-mode` is handed to snapcraft wherever snapkit runs it, a
project that drives snapcraft from its own `pack.py` included. Any other flag
snapkit does not know is an error rather than something passed through.

## Aliases

`rm` is `remove`, `find` is `search`, and `adopt` is `import`.

## Environment

| | |
| --- | --- |
| `SNAPKIT_HOME` | where the register lives |
| `SNAPKIT_ARCH` | which architecture to package for. See [Architectures](Architectures) |
| `SNAPKIT_DB_URL` | a different [shared database](The-Shared-Database) |

## Exit codes

`0` on success, `1` on anything snapkit refused or could not do, `130` on
Ctrl-C.
