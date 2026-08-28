# Architectures

Nothing here is compiled, so the architecture only ever matters as a question
about somebody else's filenames: of the nine files in this release, which one
is for this machine?

That question was once answered with `x86_64` written into a regex, which
meant that on anything else every asset in every release read as foreign and
nothing could be packaged at all.

## How it is answered now

`dpkg --print-architecture`, because that is what snapd agrees with, falling
back to `uname` where dpkg is not installed. From the Debian name two
patterns are built: the spellings that mean *this* machine, and the spellings
that mean somebody else's.

Upstreams do not agree on those, so the table carries all of them:

| Debian name | what a release calls it |
| --- | --- |
| `amd64` | `amd64`, `x86_64`, `x86-64`, `x8664`, `x64`, `linux64`, `64bit` |
| `arm64` | `arm64`, `aarch64`, `armv8l`, `armv8` |
| `armhf` | `armhf`, `armv7l`, `armv7`, `armv6l`, `armv6`, `arm` |
| `i386` | `i386`, `i486`, `i586`, `i686`, `ia32`, `x86`, `32bit` |
| `ppc64el` | `ppc64el`, `ppc64le`, `powerpc64le` |
| `riscv64` | `riscv64`, `riscv` |
| `s390x` | `s390x` |
| `loong64` | `loong64`, `loongarch64` |

Plus a list nothing is ever built for here whatever the machine is: `mips` and
its variants, `sparc`, `m68k`, `alpha`, `hppa`, `sh4`, `powerpc`, `armel`.

## The two that bite

`x86` means 32-bit, but only when it is not the front of `x86_64`, so it
carries a lookahead the other spellings do not need. `arm` is 32-bit, but
`arm64` is not `arm` with something after it. Both were bugs here once and
both are matched on word boundaries now.

## Trying it as another machine

`SNAPKIT_ARCH` answers the question differently, which is how the tests cover
eight architectures on one machine. Against one real btop release:

```console
$ SNAPKIT_ARCH=arm64   snapkit create aristocratos/btop --no-build
    chose btop-aarch64-unknown-linux-musl.tar.gz
$ SNAPKIT_ARCH=riscv64 snapkit create aristocratos/btop --no-build
    chose btop-riscv64-unknown-linux-musl.tar.gz
$ SNAPKIT_ARCH=s390x   snapkit create aristocratos/btop --no-build
    chose btop-s390x-ibm-linux-musl.tar.gz
```

It takes `uname` spellings too, because that is what a person reaches for:
`SNAPKIT_ARCH=aarch64` is `arm64`. A name it does not recognise is an error
rather than a silent "nothing here is for you", which is the failure the whole
module exists to prevent.

## An asset that names no architecture

Still taken, whatever the host is, because that is usually the only build
there is. It scores lower than one that names this machine and higher than one
that names another.

## The same question, three more times

**An apt index is per architecture.** `{arch}` stays in the recorded URL rather
than being filled in when it is written down. A record travels through the
[shared database](The-Shared-Database), and one with `binary-amd64` baked into
it would have every other port reading amd64's index and quietly never
updating. `{arch}` works in `url`, `asset`, `download` and `local` too, for
the upstreams that put it in a path.

**A written recipe names the architecture it was written on** under
`platforms:`, and the packed snap is named for it.

**Where upstream publishes nothing for this machine**, that is an error and it
says so, rather than fetching a build that will not run:

```console
$ SNAPKIT_ARCH=arm64 snapkit check signal-desktop unityhub sublime-text
NAME             BUILT     UPSTREAM  STATUS
signal-desktop   8.25.0    ?         .../dists/xenial/main/binary-arm64/Packages: HTTP 404
unityhub         3.21.0    3.21.0    up to date
sublime-text     4200      4200      up to date
```

Signal publishes amd64 only. Unity and Sublime Text publish arm64, and the
same three records found it without being edited.

## The one thing that is tied to amd64

The 25 projects seeded by `./seed.py` name amd64 asset globs, because that is
what the machine they were packaged on is. The tool is not tied to amd64; that
list is.
