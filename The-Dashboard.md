# The Dashboard

Run `snapkit` with no arguments. Everything the commands do is here, on one
screen, against the register you already have.

```text
  ◆  S N A P K I T   █████████░░░░░░░░░░░░░░   25 registered   ● 22   ▲ 2   ◐ 1
  ──────────────────────────────────────────────────────────────────────────────
╭─ registered  1-6 of 25 ────────────────────────╮╭─ inspector ────────────────────╮
│    NAME         BUILT      UPSTREAM  STATUS    ││ floorp                         │
│ ▏  btop         1.4.7      ·         ● up to…  ││ ▲ update                       │
│ ▏  emacs        31.1       ·         ● up to…  ││                                │
│ ▌  floorp       12.17.0    → 12.17.1 ▲ update  ││ 12.17.0  →  12.17.1            │
│ ▏  helium       0.16.1.1   ·         ● up to…  ││                                │
│ ▏  mpv          0.41.0     ·         ████▊░░░  ││ built    12.17.0               │
│ ▏  nvim         0.12.5     ·         ● up to…  ││ kind     archive               │
╰────────────────────────────────────────────────╯╰────────────────────────────────╯
  ↑↓ move    n new or find    r recheck    u update    b build    ? keys    q quit
```

Three things the screen is doing that are worth naming.

The bar beside the wordmark is the whole register in one line, a segment per
state, so the shape of it says how much is current, how much is behind and
how much has not been checked without reading a single row.

The colour down the left is the state of every row at once. The bright block
is where the cursor is.

The UPSTREAM column is empty when upstream has nothing to say. A column that
repeats the version next to it is a column of noise, so it only fills in when
there is a move to make, and then it shows the move rather than the number.

Whatever the cursor is on is described beside the list, so reading the
register is moving the cursor rather than opening and closing records.

## The keys

`?` puts the whole list on screen, which is the answer to the rest of this
section. The short version:

| key | what it does |
| --- | --- |
| `↑` `↓`, `j` `k` | move |
| `PgUp` `PgDn` | a screenful |
| `Home`, `G` | the top, the bottom |
| `/` | narrow the list to what you type. Escape clears it |
| `s` | order by the register, or by what needs doing |
| `n` | the one box: find something registered, or add something new |
| `r` | recheck every snap against its upstream |
| `u` | update the selected snap and rebuild it |
| `U` | update everything a check found behind |
| `b` | build the selected snap |
| `g` | read the [shared database](The-Shared-Database) and offer what is not registered here |
| `t` | say where the selected snap's releases are looked for |
| `d` | forget the selected snap, after asking |
| `l` | the activity log, full screen and scrollable |
| `enter` | the record, with the recipe under it scrolling |
| `?` | this list, on screen |
| `q` | quit, and during a build, stop it |
| `escape` | not this. During a build it stops it; on its own it does nothing |

`q` is the only thing that quits. Escape means "not this", and at the top
level there is nothing to leave.

The footer shows as many of these as the terminal is wide enough for, and
shortens rather than running off the end, so `?` is the one that is always
there.

## Checking

`r` asks every upstream what it has now, eight at a time. Twenty-five
upstreams answered one after another took 29 seconds; asked together they
take a few. The dashboard runs a check for you when it opens, so this is
most of what "opening the dashboard" used to cost.

## Filtering and ordering

`/` narrows the list as you type, over the name, the repository, the summary
and the kind, so `/brow` finds the browsers however they are named. Escape
clears it, enter keeps it and closes the box.

A filter narrows what you are looking at and nothing else. `r` still checks
the whole register and `U` still updates everything behind, including rows
the filter is hiding, and the count in the masthead is always the register.

`s` swaps between the order the register is in and one that puts what needs
doing first: behind, then failed, then unreachable, then untracked, then the
rest.

## The one box

`n` opens a box that is both search and address bar. It matches what you have
already packaged as you type, highlighting the part that matched, and only
goes upstream for something it does not recognise.

```text
▸ find or add  monitor
  ▸ btop                1.4.7             aristocratos/btop
  enter builds the highlighted one from the register -- no download, no lookup
```

So the second time round a snap is a name rather than a URL, and building
something you already have costs no network at all.

## Building

`U` updates everything a check found behind, one after another, behind a
single confirmation. Each one is updated and built, and rather than asking
about installing after every snap, it asks once at the end about all of them
together.

`b` builds without the dashboard going anywhere. A snapcraft build is ten
minutes of output in most cases, and it goes into the log pane a line at a
time rather than onto the terminal, so the list, the inspector and the status
line keep working throughout.

The output is read as bytes rather than text on purpose. Python's universal
newlines split on the `\r` that a progress bar redraws itself with, which
turned every frame of every bar into its own line and buried everything else.

`q` or Escape during a build cancels it, and cancelling kills the build
rather than waiting for it to finish.

The pane holds the last 400 lines and shows six of them, so a build's output
goes past faster than anyone can read it. `l` opens that log full screen,
with `↑` `↓`, `PgUp` `PgDn`, `home` for the oldest and `G` for the newest, so
the error that scrolled away is still there afterwards.

`enter` scrolls the same way. A record is its fields and then its whole
`snapcraft.yaml`, which is taller than any terminal, so the fields stay put
at the top and the recipe moves under them.

When it is done:

```text
╭─────────────────────────────── install ────────────────────────────────╮
│ install btop_1.4.7_amd64.snap?  it is not signed, so this installs     │
│ with --dangerous.  [y/N]                                               │
╰────────────────────────────────────────────────────────────────────────╯
```

`y` installs it, anything else does not, and no is the default. Installing is
the one thing here that needs root, so this is the one place that asks for
it: the dashboard steps aside for `sudo snap install --dangerous`, you type
your password on a real terminal, and it comes back when the install is done.
`--classic` is added when the recipe asks for classic confinement.

While the question is up every other key is ignored, so an arrow key cannot
answer it by accident. Nothing is installed without being asked, and a build
that is not installed is still a build: the `.snap` is in the project
directory either way.

## Tracking, from here

`t` opens the box that says where a snap's releases come from, seeded with
what it tracks now, so changing one word is one word rather than all of them:

```text
╭─────────────────────────────────── track ────────────────────────────────────╮
│ ▸ sublime-text  apt base=https://download.sublimetext.com package=sublime-te…│
│   apt base= package=                       the newest amd64 stanza in an apt…│
│   index url= pattern= asset=               the newest version named in a lis…│
│   redirect url= pattern= asset= download=  the version in the URL a download…│
│   tag-archive repo= asset= download=       a GitHub tag, for a project that …│
│   local                                    the newest package file sitting i…│
│   repo owner/name                          the releases of a github repository│
│   none                                     stop checking it against anything │
╰──────────────────────────────────────────────────────────────────────────────╯
```

It takes the same words `snapkit track` does and refuses the same way: the
setting is resolved before it is written down, and one that resolves to
nothing leaves the record exactly as it was. The list of kinds is built from
the shapes themselves, so a new one cannot be added and go unmentioned here.
[Tracking Upstreams](Tracking-Upstreams) is the whole of it.

## Narrow terminals

On a terminal too narrow for two panes the inspector goes and the list takes
the width back, along with the columns the inspector had been showing. The
columns that fit are the columns that are drawn, and the key legend shortens
before it would run off the end.

## Not having it

`--plain` keeps the dashboard from opening, on any command, even on a tty.
Every command works without it; the dashboard is a front end, not the tool.
