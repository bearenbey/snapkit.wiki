# Tests

```sh
./tests.py            everything that needs no network
./tests.py --online   those, and the ones that talk to GitHub
```

No framework and no dependencies beyond the tool's own, so it runs anywhere
the tool does. 146 checks at the time of writing, and the run says which of
them failed rather than only how many.

## How it is put together

`check("what this is about")` is a decorator that runs the function under it
and remembers whether it raised. `same(got, want, "what")` is the assertion.
That is the whole framework.

```python
    @check("only q quits")
    def _():
        board = Dashboard(db=store)
        for key in ("up", "down", "escape", "home", "end", "x", "tab"):
            board.handle(key)
            same(board.quit, False, f"{key} quit the dashboard")
```

One function per subject: upstreams, architectures, recipes, register,
payloads, projects, checking, dashboard, updater, from_a_file, database,
tracking. A failure names the area before it names the case.

The offline tests build their own `.deb` rather than downloading one, so the
archive reader is checked against bytes the test file made and knows the shape
of. `SNAPKIT_ARCH` covers eight architectures without eight machines, and
`SNAPKIT_DB_URL` points the database tests at a folder on disk.

## Several of them exist because of a bug

Which is the useful half of a test suite. In roughly the order they were
found:

- an asset name split on its separators turned `x86_64` into `x86` and `64`,
  so every 64-bit build read as 32-bit and lost to whatever named no
  architecture at all, which on btop's release page is m68k
- a top-level `icon:` was pointed inside the payload, where snapcraft never
  looks
- every dashboard action set "busy" before asking a guard that refuses
  anything already busy, so none of them ran at all
- a second repository whose name collapsed to one already registered replaced
  it, recipe and all, without a word
- the AppImage recipe globbed for `*.AppImage`, and neovim ships `.appimage`,
  so the build died at `chmod`
- the find-or-add box drew its matches into a header three rows high, so none
  of them appeared
- `check` compared the tag as well as the version, and an imported project has
  no tag, so all sixteen reported an update to the version they were on
- mpv publishes `mpv-v0.41.0-x86_64-w64-mingw32.zip`; `w64` and `mingw32` were
  in neither list, so a Windows build was offered as a Linux one
- a build's output was read as text, and Python's universal newlines split on
  the `\r` a progress bar redraws itself with, so every frame of every bar
  became its own line in the log pane and buried everything else
- cancelling a build raised out of the reading loop, and `Popen.__exit__`
  closes the pipe and *waits*: stopping a ten-minute build took ten minutes.
  The first version of that test raised `KeyboardInterrupt`, which
  `Popen.__exit__` special-cases into giving up on its own, so it passed
  whether or not the child was killed. It raises an ordinary exception now
- writing a project out put its own README over the one that was there, and an
  empty `snapcraft.yaml` into a project that assembles its own tree
- emptying a recipe left its file on disk, so the next read brought the old one
  back and the register disagreed with itself
- the shape a `track` setting is checked against and the shape that reads it at
  update time were two lists that could disagree, so the tracking tests put
  every upstream in `seed.py` back through `configure()` and require it to come
  out unchanged
- `x86_64` was written into the classifier's regex, so on any other machine
  every asset in every release read as built for somewhere else and there was
  nothing left to package
- the terminal and the dashboard each had their own copy of the rule that an
  upstream which resolves to nothing must not be written down, which is the one
  rule here that cannot be got wrong quietly: it lives in `update.retrack` now
  and both are tested against it
- `select()` watches a file descriptor and `sys.stdin` is buffered, so reading
  one character of an arrow key pulled the rest into Python's buffer where
  `select` could not see it; the sequence read as a lone Escape, and Escape
  quit, so every arrow key closed the dashboard
- craft-parts pulls a source file once and never looks at it again, so a
  release published under the filename its predecessor used was packed as that
  predecessor
- `g` was bound to the top of the list before it was bound to the database, so
  the key the legend advertises as "get db" moved the cursor and nothing else.
  The test now presses every letter the legend advertises and checks it reaches
  what it says
- `snapkit import` ran and was in no version of the usage text, so the tool's
  own `--help` could not lead you to it. The usage text is checked against the
  command table now, the way `track kinds` is checked against the shapes

## Writing one

Put it in the function for its subject, give `check` a sentence rather than a
name, and make it fail first. Several of the entries above passed against the
bug they were written for until they were made to fail.
