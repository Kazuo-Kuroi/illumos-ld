# illumos-ld

The illumos link-editor (`ld` and `libld`, with `libelf`, `liblddbg`,
`libconv`, the `sgsmsg` message tool, and `ar`/`nm`), taken from illumos-gate and
made to build on hosts other than illumos, for
[Belka](https://github.com/Kazuo-Kuroi/belka). Belka uses it as its
link-editor: it links Belka's kernel and its statically linked programs.

## Contents and licences

| Path | What | Licence |
|---|---|---|
| `usr/src/` | illumos-gate sources, at the same paths as there | CDDL 1.0 ([`usr/src/OPENSOLARIS.LICENSE`](usr/src/OPENSOLARIS.LICENSE)) |
| `port/` | the build for other hosts: a GNU makefile and compatibility headers | MIT, except `port/compat/mmapobj.h` (CDDL) |

Every file keeps its own licence notice. Files under `usr/src/` that
Belka changed carry a "Portions Copyright Setsuna Software L.C." line
after their CDDL header, and each change is a separate commit.

## Origin

`usr/src/` was imported unchanged from illumos-gate commit
`d493fab2c163b4634af6f1857b7821b9f6627f4e` (2026-11-09): only the files
the link-editor needs. The Belka changes since are:

1. `libld: do not initialize the debug stream with stderr` (portability:
   `stderr` need not be a constant)
2. `libld: allow TLS in static executables`
3. `libld: drop the __tls_get_addr call when relaxing TLS in a static
   link`
4. `libld: map the ELF and program headers in static executables`
5. `libld: keep a segment's mapfile alignment when it has a fixed
   address`
6. `libld: give executables' segments physical addresses`
7. `libld: order initialization arrays by priority`
8. `libld: round local-exec TLS offsets to the segment's alignment`
9. `libld: mark .eh_frame_hdr with PT_SUNW_EH_FRAME`
10. `libld: add position-independent executables (-z type=pie)`
11. `ar: create archive replacement files atomically with mkstemp`
12. `libld: treat indirect functions in shared objects as functions`
13. `libld: read past padding when building .eh_frame_hdr`
14. `libld: add -z noosabi`
15. `libld: count unwind entries past padding, too`

illumos has no static executables; Belka's static programs are what
changes 2 to 4 make possible. Changes 5 and 6 let a boot loader
(Limine) load a kernel linked with a mapfile. Change 7 runs
constructors in the order GCC and Clang users expect, which C libraries
rely on. Change 8 follows the AMD64 psABI for an executable's TLS
offsets, as GNU ld and mlibc's runtime linker, which Belka uses, do;
Solaris's runtime linker expects a 16-byte rounding. Change 9 uses the
program header type the AMD64 psABI requires for `.eh_frame_hdr` (also
`PT_GNU_EH_FRAME`), which unwinders other than illumos's look for.
Change 10 adds Oracle Solaris's `-z type=pie`, which illumos lacks: a
shared object naming an interpreter, marked `DF_1_PIE`, bound
symbolically, with an executable's TLS; it makes no copy relocations,
so its code must reach other objects' data through the GOT.
Changes 12 to 14 are for linking against glibc: its shared objects
define functions such as `strlen` as `STT_GNU_IFUNC`; its `crt1.o` has a
`.eh_frame` whose padding looked like the end of the unwind information,
which left later functions out of the search table; and its runtime
linker refuses shared objects marked `ELFOSABI_SOLARIS`, which
`-z noosabi` leaves unmarked.
Change 15 completes change 13: the search table is sized for what is read
after the padding.

To move to a later illumos-gate, import the same paths again in one
commit and reapply the changes above.

## Building

Needs GNU make, a C compiler (GCC or Clang), and GNU m4.

```sh
make -C port O=$PWD/obj          # builds obj/ld
make -C port O=$PWD/obj HOSTCC=clang
```

`ld` is the illumos command, with its options and mapfiles (`ld -dn -e
_start -M mapfile ...`); see the illumos `ld(1)` manual and the *Linker
and Libraries Guide*. It links for any target it knows (amd64, i386,
sparc), whatever the host.

## What the port leaves out

* Demangling of C++ names in messages (`compat/demangle-sys.h`).
* `sysinfo(2)` (the ISA list is not reported).
* The parts of libconv and libelf only other tools use (core file notes,
  `nlist`).
* The runtime linker, `ld.so.1`.

## Native Belka bootstrap

The MIT port layer also supports Belka as the build host. A cross build
can set HOSTCC to a hosted target compiler wrapper and SGSMSG_FOR_BUILD
to the build host's sgsmsg. ld, ar, nm and the target sgsmsg are built
from the same sources and libraries. LDLIBS is empty on Belka because
dynamic-loading functions are part of libc. The initial binaries and
objects are cross-built; a native compiler is still required for a full
source bootstrap.
