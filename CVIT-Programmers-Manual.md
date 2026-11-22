# CVIT Programmer's Manual

*Nova Edition — as implemented 21 November 2026 · Randall Bohn*

> This page mirrors the CVIT Programmer's Manual preview maintained with the project files, updated 2026-11-21 for the six-sector extension layout (sectors 1015–1020, bounce buffer at 0o77000) and the landed write services. Where this manual and the code disagree, the code is right.

**Nova Edition — Preview** · dusky-petrel, as implemented 21 November 2026 · Randall Bohn

**About this preview.** This manual describes the CVIT system as it exists in the
`dusky-petrel` repository today: a resident kernel, a disk-loaded command interpreter,
a flat filesystem, and loadable applications for the Data General Nova (32K words, emulated by
Dusky and SIMH from the same disk images). It is a preview: the disk bootstrap and the version-2
chained directory have landed, and runtime write support has landed with them in large
part: allocation, extent writes, and directory publish (selector 10) all pass on both
emulators. Two publish limitations remain (§5.6), and a few details are still moving. Where the system has a known gap, the manual says so rather
than papering over it. All addresses are octal (prefix `0o`); a *word* is 16 bits.

## 1. Introduction

CVIT is a small, single-user, single-program environment for the Nova. One operator sits at
the console; the machine runs one program at a time; the program returns to the command prompt
when it is done. There is no multitasking, no memory protection, no processes, and no scheduler —
by design. The `]` prompt is the whole user interface, and the system's job is to make
the loop *prompt → load a program → run it → prompt* fast, predictable, and inspectable.

The system has four layers, and the manual follows them:

| Layer | Responsibilities |
| --- | --- |
| **Resident kernel** | Cold start; finding and loading COMMAND; warm start that reloads COMMAND; blocking console input; character and string output; raw block reads and writes; service dispatch; halt. Lives at `0o1000` and never leaves. |
| **COMMAND** | The `]` prompt; command input and echo; case-insensitive verbs and member lookup; `STA`, `CAT`, `TYPE`, `RUN`; exit on EOT. Loaded from disk at `0o3000`; reloaded on every warm start. |
| **Filesystem** | One volume header, one flat chained directory, contiguous file extents, ten-character member names, text/binary/system member types, explicit length, load-address and entry metadata. Runtime read services are joined by the first write services — allocation, extent writes, and directory publish (§5.6); the host image builder still assembles the standard image. |
| **Applications** | Loadable members (`RUN` programs) that use kernel services for all console and disk I/O and return through the warm-start vector. FOCAL is the reference application. |

Host tools (the assembler, `abs2bin.py`/`abs2flat.py`, and
`mk_cvit_nova.py`) assemble and package programs, compute directory metadata, and
allocate extents at image-build time. A block-write primitive exists in the kernel, and the
first runtime write services have now landed on top of it: append-only allocation, extent
writes, and directory publish (§5.6). There is still no general file API — no handles, no
runtime deletion — and FOCAL's `LIBRARY` commands are not yet wired to the new
services. Section 5.6 describes what is built and what remains.

## 2. Boot sequence

A CVIT disk image is self-booting on both emulators. Nine sectors at the end of the first 1024-sector platter are reserved from filesystem allocation — six hold the resident extension and three the kernel; sector 0 holds both the filesystem volume header and the bootstrap code.

1. **Bootstrap.** `BOOT DSK` (SIMH) or `boot dsk` (Dusky) reads sector 0 into page zero and executes the word at `0o377`. The bootstrap (`sd/cvit-boot.asm`, installed at sector-0 offsets `0o200`–`0o377`) reads sectors 1021–1023 into `0o1000`–`0o2377` (kernel plus directory buffer) and sectors 1015–1020 into `0o65000`–`0o67777` (the resident extension — six sectors since the expansion of 2026-11-21; it was three, 1018–1020, as first built).
2. **Extension probe.** The bootstrap calls the extension at `0o65000` and requires `AC0 = 0o12345` back. The extension (`sd/cvit-extension.asm`) also hosts the directory-enumeration service behind syscall selector 6 (§5.7). Host-assisted Dusky `--console` and `--batch` modes load the same extension — assembled from source and placed at `0o65000`, range-checked against its full span, `0o65000`–`0o67777` — though they still assemble the kernel itself from source rather than booting it from the image.
3. **Cold start** (`0o1000`). The kernel prints its banner, `cvit/Nova V0.1`.
4. **LOADCMD.** The kernel asks the extension's lookup service (§5.7) for the name `COMMAND`, searching the whole directory chain, and copies the entry it finds to the directory buffer (DIRBUF) at `0o2000`. On a disk failure it prints `?DSK`; if no COMMAND entry is found, `?NOCMD`. Both failures halt.
5. **Load.** COMMAND's payload blocks are read contiguously into its directory load address (`0o3000`), 128 payload words per block. A COMMAND member is a flat image, `[n1][n1 page-zero words][code…]`; control transfers to the entry address, `load + 1 + n1`, whose prologue copies the page-zero words down to `0o0050` before the interpreter proper starts.
6. **COMMAND** prints its own banner (`cvit/Nova COMMAND V0.1`) and the `]` prompt.

**Warm start** (`0o1001`) is the return path for every RUN program: it
re-runs LOADCMD, reloading COMMAND from disk, because a program may have overwritten COMMAND's
memory and page-zero cells. **EOT** (Ctrl-D, `0o004`) at the
`]` prompt jumps to the kernel quit vector (`0o1003`) and halts the machine.

**Caller discipline.** The boot loader and COMMAND traverse the full
directory chain through the extension's services (§5.7), which validate the volume header and
the chain itself. What they do not yet validate is caller buffer overlap: keep control blocks,
output entries, and bitmaps disjoint, as §5.7 specifies.

**Design record.** The bootstrap decisions B1–B3 (see the write/bootstrap
design scope in the project files) were closed on 2026-11-21, as built: **B1** — the
kernel is found at fixed reserved sectors at the end of the platter (1021–1023, extension
1018–1020 as first built — amended later on 2026-11-21, when the extension outgrew three
sectors: it now occupies six, 1015–1020, and the filesystem reservation limit moved with
it), not by directory lookup and not via header fields; **B2** — Dusky's
`boot dsk` reproduces the SIMH APL end state (sector 0 copied to memory 0) rather than
executing the ROM; **B3** — the bootstrap was measured to fit sector 0's second half,
so no stage-2 loader exists; the image builder enforces the fit on every build.

## 3. Memory map

The Nova addresses 32K words (`0o00000`–`0o77777`). The resident
regions — kernel, directory buffer, extension, and the DSK bounce buffer at the top of
memory — are fixed by the boot layout and must survive
every program. Everything else belongs to whichever member is loaded.

![Figure 1 — Nova memory map. Shaded bands are resident (kernel, DIRBUF, extension, bounce buffer) or belong to FOCAL when it is the running program; a RUN program owns everything not marked resident, and must preserve the resident regions.](fig-cvit-nova-memory-map.png)

*Figure 1 — Nova memory map. Shaded bands are resident (kernel, DIRBUF, extension, bounce buffer) or belong to FOCAL when it is the running program; a RUN program owns everything not marked resident, and must preserve the resident regions.*

| Region | Contract |
| --- | --- |
| Kernel + DIRBUF, `0o1000`–`0o2377` | Resident. Loaded by the bootstrap from reserved disk sectors. Programs call it through the jump table (§4) and must not overwrite it. |
| Extension, `0o65000`–`0o67777` | Resident and reserved. Loaded by the bootstrap (six sectors, 1015–1020) and probed at boot. Hosts the directory services (selectors 6–7) and the write services (§5.6), including publish (selector 10). RUN programs must preserve it. |
| DSK bounce buffer, `0o77000`–`0o77377` | Resident and reserved. The 256-word buffer the resident code uses for DSK sector transfers (moved to the top of memory in the 2026-11-21 expansion). RUN programs must preserve it. |
| Page zero | Shared and volatile. Each member carries its own page-zero image, installed by its entry prologue; warm start reinstalls COMMAND's. Anything a program leaves in page zero is gone when it returns. |
| Member load areas | A member is loaded at the address in its directory entry (COMMAND `0o3000`, FOCAL `0o6000`, others by convention `0o0200`) and may use all non-resident memory above it. |

## 4. Kernel services

Programs use exactly two mechanisms: **direct calls** through the jump table at
`0o1000`, and the **syscall dispatcher** at `0o1002`. Each jump-table
vector is a `JMP` indirect through a pointer cell, so routines may move inside the kernel
image without changing the ABI. Vector addresses are stable and will not be reassigned.

### 4.1 Jump table

| Address | Vector | Contract |
| --- | --- | --- |
| `0o1000` | Cold start | Print the kernel banner, load COMMAND, transfer control. Entry point after boot; not a call. |
| `0o1001` | Warm start | Reload COMMAND and transfer to it. The normal return from a RUN program: `JMP @` a cell containing `0o1001`. Does not return. |
| `0o1002` | Syscall dispatch | `AC0` = selector (§4.2), `AC1` = control block pointer. |
| `0o1003` | Quit | Halt the machine. Does not return. |
| `0o1004` | Read block | `AC2` = control block (§4.3). Returns `AC0` = 1 on success; an error is 5 from the SIMH kernel, 0 from the Dusky kernel — test for 1, not for 0. |
| `0o1005` | Write block | `AC2` = control block (§4.3). Raw sector write; the file-level write services built on it are described in §5.6. |
| `0o1006` | GETC | Block until a console character is available; return it in `AC0`. |
| `0o1007` | PUTC | Write the character in `AC0` to the console. |
| `0o1010` | PUTS | Write the NUL-terminated string at `AC2` (one character per word) to the console. |

Direct calls follow the Nova `JSR` convention: call with
`JSR @V_xxx` through a local pointer cell holding the vector address, with the return
link in `AC3`. Kernel routines preserve the conventions stated per vector; when in
doubt, treat `AC0`–`AC2` as clobbered except where a return value is specified.

### 4.2 Syscall dispatcher

Enter at `0o1002` with `AC0` = selector and `AC1` = control
block pointer. Returns `AC0` = 0 on success, nonzero on error — except GETC, which
returns the character in `AC0`.

| Selector | Service | Inputs |
| --- | --- | --- |
| 1 | putc | Character at `[AC1+0]` |
| 2 | getc | — (character returned in `AC0`) |
| 3 | puts | `AC1` = pointer to NUL-terminated string |
| 4 | read block | `AC1` = block control block (§4.3) |
| 5 | write block | `AC1` = block control block (§4.3) |
| 6 | enumerate directory | `AC1` = enumeration control block (§5.7). Implemented by the resident extension; the dispatcher forwards to `0o65003`. Return codes differ from the generic rule: see §5.7. |
| 7 | lookup by name | `AC1` = lookup control block (§5.7). Also implemented by the extension, over a private enumeration cursor. Returns 0 = found, 1 = not found, 2 = disk error, 3 = invalid volume or directory. |
| 10 | publish directory entry | `AC1` = publish control block (§5.6). Implemented by the resident extension: writes a prepared entry into an available slot in the existing directory chain. Duplicate names are not yet rejected, and a full chain is not yet extended (Appendix A). |

Two further write services landed with §5.6 — append-only allocation (FSALLOC) and
extent writes — and are exercised by the publish acceptance test on both emulators; their
selector assignments follow the shipped code and will be tabulated here at spec sign-off.

### 4.3 Block control block

| Offset | Meaning |
| --- | --- |
| `+0` | Drive: 0 = `TC0:`, 1 = `TC1:` |
| `+1` | Block number within the drive |
| `+2` | Memory address of the sector buffer |

The device transfers a full 256-word DSK sector, of which the first 128 words are filesystem
payload (§5). The buffer must have 256 words of headroom even though only 128 carry data.
Sector number on the platter is `drive × 1024 + block`.

## 5. Filesystem

CVIT's disk format is deliberately flat: one volume, one directory, contiguous extents.
The physical unit is the DSK **sector** of 256 words; the filesystem's unit is the
128-word **block** — the first 128 words of a sector, a historical TC08 block.
The remaining 128 words of each sector are not filesystem data. A drive is 1024 sectors;
`sector = drive × 1024 + block`. Drive 0 is `TC0:`, drive 1 is
`TC1:`. Dusky implements SIMH's DSK protocol, so one image file runs on both emulators.

![Figure 2 — One 1024-sector platter. The filesystem lives in the low sectors; the boot machinery lives in sector 0's second half and the last nine sectors.](fig-dsk-platter-layout.png)

*Figure 2 — One 1024-sector platter. The filesystem lives in the low sectors; the boot machinery lives in sector 0's second half and the last nine sectors.*

### 5.1 Volume header (block 0)

| Word | Contents |
| --- | --- |
| 0 | `"CV"` (two characters, packed) |
| 1 | `"NV"` — together, the volume signature `CVNV` reported by `STA` |
| 2 | Format version: **2** (chained directory) |
| 3 | Directory start block (1) |
| 4 | Directory block count (initial) |
| 5 | First payload block |
| 6 | Next free block |
| 7–127 | Zero |

### 5.2 Directory

Directory blocks form a chain starting at block 1. Each 128-word directory block holds
**nine** 12-word member entries followed by one 12-word **link entry**.
The link entry's word 6 holds the next directory block number, or 0 at the end of the chain;
its other words are zero. Member payloads are contiguous extents placed after all directory
blocks by the builder.

![Figure 3 — One directory block: nine member entries plus the chain link.](fig-directory-block-layout.png)

*Figure 3 — One directory block: nine member entries plus the chain link.*

### 5.3 Member entry (12 words)

| Word | Field | Notes |
| --- | --- | --- |
| +0…+4 | Name | 10 characters, two per word, space-padded, upper-case. Lookup is exact against the padded name; verbs and names are matched case-insensitively at the prompt. |
| +5 | Type | 1 = TXT, 2 = BIN, 3 = SYS (§5.4) |
| +6 | Start block | First payload block of the member's contiguous extent |
| +7 | Block count | Extent length in 128-word blocks |
| +8 | Load address | Where RUN (or the boot loader, for COMMAND) places the image |
| +9 | Entry address | Where control transfers after loading |
| +10 | Length | Member length in words (text: in characters) |
| +11 | Reserved | Zero in live entries, except: bit 15 is the **tombstone mark** per the filesystem API draft — a deleted entry keeps its name and extent with this bit set, and readers (including enumeration, §5.7) skip it. Remaining bits zero. |

### 5.4 Member types

| Type | Meaning | Behaviour |
| --- | --- | --- |
| 1 — TXT | Text, one character per word | `TYPE` prints it, translating LF to CR+LF. |
| 2 — BIN | Binary data, two characters per word | `TYPE` writes the raw bytes. |
| 3 — SYS | Loadable program (flat word image) | `RUN` loads it at its load address and jumps to its entry address. `TYPE` treats it as binary — a raw dump, legal but rarely useful. |

### 5.5 What the runtime sees today

The builder (`mk_cvit_nova.py`) writes the full version-2 format, chain included —
and the runtime now reads all of it. The boot loader and COMMAND work through the extension's
enumeration and lookup services (§5.7), so every live member in every directory block is
visible: nine per block is a layout fact, not a visibility limit, and `COMMAND` may
live in any block. The standard image carries four members: `COMMAND`,
`FOCAL`, `README.MD`, `HELLO`.

**Version 1 images are unsupported.** Format version 1 placed a tenth member
entry in the slot that version 2 reserves for the link. Rebuild old images with the current
builder rather than reinterpreting them.

### 5.6 Write support (as built, 2026-11-21)

Runtime write support landed on 2026-11-21, following the agreed design: the chained
directory of §5.2; allocation is **append-only** (the FSALLOC service), with a
host-side compaction ceremony instead of in-place reuse; a save writes the header first
(reserving space), then the data blocks (extent writes), then the directory entry last as
the commit point — the entry is written by **publish** (selector 10), into an
available slot in the existing chain. The acceptance coverage passes on both emulators:
allocation, extent writes, and publish-and-lookup. Getting there also fixed the
dispatcher's nested-syscall return handling — an extension service may itself call kernel
services while serving a syscall — and a placement collision between the kernel's LDCB
and FSALLOC. Two limitations remain: publish does **not yet reject duplicate
names**, and it does **not yet allocate a new directory block when the chain
is full** (the W4/W5 chain-extension path). Runtime deletion (tombstoning) is also
still unimplemented, and FOCAL's `LIBRARY SAVE/LOAD` — the first planned
consumer — is not yet wired to these services; there is still no general file API. The
filesystem specification must be signed off against the shipped code before the public
release — where this manual and the code disagree, the code is right and the manual
is the bug.

### 5.7 Directory services (syscall selectors 6–7)

The filesystem services beyond raw blocks live in the resident extension and are reached
through the syscall dispatcher (§4.2). **Enumeration** (selector 6) walks the
**whole version-2 chain**, returning one live entry per call and skipping empty
slots and tombstones (§5.3). **Lookup** (selector 7) finds one member by name over
a private enumeration cursor, propagating enumeration's errors. The kernel's LOADCMD and
COMMAND are built on these services — CAT enumerates; TYPE, RUN, and the boot load look up —
and FOCAL's future LIBRARY commands will use the same pair. The normative draft is
`docs/cvit-filesystem-api-draft.md`; `scripts/test-cvit-enum-slice.sh`
exercises enumeration and lookup on both emulators, including chained directories, missing and
tombstoned members, invalid versions, and cycles, and `scripts/test-cvit-chain-boot.sh`
boots an image whose COMMAND lives past the first directory block.

**Lookup control block** (`AC1` →): +0 drive; +1 pointer to the five
packed, uppercase, space-padded name words; +2 pointer to a caller-owned 12-word output entry.
Returns 0 with the first matching live entry copied out, 1 = not found, 2 = disk error,
3 = invalid volume or directory. On failure the output is unspecified.

| CB word | Meaning |
| --- | --- |
| +0 | Drive (0 or 1) |
| +1 | Cursor block — set to 0 (with +2) to start; thereafter owned by the service |
| +2 | Cursor entry index — set to 0 to start |
| +3 | Pointer to a caller-owned 12-word output entry |
| +4…+67 | Caller-owned 64-word visited-block bitmap, initialised by the service on start |

Returns in `AC0`: **0** = entry copied to the output and cursor advanced;
**1** = end of chain; **2** = disk error; **3** = invalid
volume or directory (bad signature or version, out-of-range link, or a cycle). On start the
service validates the header and clears the bitmap; each directory block is marked in the bitmap
before it is visited, and a link is followed only if it points to an unvisited block in
1…1014 — the filesystem reservation now begins at sector 1015, and the range check moves
with it; the chain's cycle defence is the bitmap plus the range check. End and error are
terminal states (cursor block set to `0o177777` / `0o177776`): further
calls return immediately until the caller restarts by zeroing the cursor. Distinct cursors may
be interleaved; a single call is not reentrant. Other registers are clobbered.

## 6. COMMAND

COMMAND is the operator interface. It prints the `]` prompt, reads a line, and
dispatches on the verb. Verbs are case-insensitive; only the verb's letters matter up to the
argument. An unknown verb prints `?WHAT`. EOT (Ctrl-D) at the prompt halts the machine
through the kernel quit vector.

```
]STA
DSK0: CVNV READY
]CAT
DSK0:
COMMAND
FOCAL
README.MD
HELLO
]TYPE HELLO
Hello from CVIT/Nova!
This is a sample text file.
]RUN FOCAL

FOCAL/Nova V0.1
*QUIT

]
```

(Transcript captured from the standard image. CAT pads each name to ten characters;
trailing spaces are trimmed here.)

| Verb | Action |
| --- | --- |
| `STA` | Report the mounted volume: drive and header signature (`DSK0: CVNV READY`). |
| `CAT` | Print the drive header (`DSK0:`) and list the member names, one per line. |
| `TYPE name` | Print a TXT or BIN member to the console. |
| `RUN name` | Load a SYS member at its directory load address and transfer to its entry address. The program returns by jumping through the warm-start vector, which reloads COMMAND. |

Failure reports are terse and total: `?DSK` (directory read failed),
`?NOCMD` (no COMMAND member, at boot), `?WHAT` (unknown verb or member).
COMMAND itself uses only kernel services for console and disk I/O — it contains no device
drivers — and it is reloaded from disk on every warm start, so no state survives a RUN except
what is on the disk.

## 7. Writing a CVIT program

A CVIT program is a Nova assembly source, assembled to a flat word image, packaged into a
disk image as a SYS member with a load address and an entry address. There are two flat-image
flavours, differing in how page zero is handled:

|  | COMMAND style (`abs2bin.py`) | FOCAL style (`abs2flat.py --pz`) |
| --- | --- | --- |
| Page-zero region | Assembled starting at `0o0050` | Assembled in-source at `0o0040`, appended to the image as `[start][count][words]` |
| Image layout | `[n1][n1 page-zero words][code…]` | Code, with the page-zero image appended at the end |
| Entry | `load + 1 + n1`: a prologue that copies the page-zero words to `0o0050` | The load address itself: startup code copies the appended image back to page zero |
| Used by | COMMAND | FOCAL |

`abs2bin.py` rebases page-zero pointer cells that reference the member's own code
by `+(1+n1)`, accounting for the prefix; it assumes the directory load address equals
the assembly load address (`--load` overrides).

### 7.1 Assemble and package

```
# Assemble (Snova is the project assembler)
dotnet Snova.dll abs sd/calendar.asm calendar.abs --format simh-load

# Package into an image; @load,entry sets the directory addresses
python3 scripts/mk_cvit_nova.py cvit.img \
    COMMAND=command.bin@0o3000,0o3177 \
    FOCAL=focal.sys@0o6000,0o6000 \
    README.md=README.md HELLO=hello.txt
```

Member spec is `NAME=path[@load[,entry]]`. Names are 1–10 characters. Defaults:
COMMAND loads at `0o3000`, everything else at `0o0200`; entry defaults to
the load address. The file suffix sets the member type: `.txt`/`.md` → TXT,
`.sys`/`.abs` → SYS, anything else → BIN. Prefer
`scripts/build-image.sh` for the standard image — it runs the whole pipeline,
including installing the bootstrap, kernel, and extension into the reserved sectors.

### 7.2 Rules for RUN programs

- **Use kernel services for all I/O** (§4). Do not program the console or disk devices directly; COMMAND and the kernel own them.
- **Preserve the resident regions:** kernel + DIRBUF (`0o1000`–`0o2377`), the extension (`0o65000`–`0o67777`), and the DSK bounce buffer (`0o77000`–`0o77377`). Everything else is yours while you run.
- **Return through warm start** (`JMP @` a cell holding `0o1001`), or jump to the quit vector to halt. A program that simply halts ends the session.
- **Page zero is temporary.** Your page-zero image is installed when you are loaded and discarded when COMMAND reloads. Keep no state there between runs.
- **Sector buffers need 256 words** of headroom, though only the first 128 words are payload (§4.3). On SIMH a block read transfers the full sector — the 128 words after a loaded member's image are also overwritten with padding, so keep scratch, not data, there.
- **The file API is partial.** Raw block writes exist (§4.1), and allocation, extent writes, and directory publish landed at runtime (§5.6) — but there are no handles and no runtime delete, and the host builder still owns image assembly. Reading the directory yourself, via DIRBUF or your own block reads, is fair game.

## 8. FOCAL, the reference application

`RUN FOCAL` starts FOCAL/Nova, an interpreter for the FOCAL language written in
Nova assembly with software floating point (DG single-precision layout: sign, 7-bit excess-64
hexadecimal exponent, 24-bit fraction — about six significant decimal digits). It is the largest
CVIT application and the worked example of §7's rules: it arrives as a SYS member at
`0o6000`, installs its own page-zero image, keeps its program text, stack, and
variable table in the high-memory regions of Figure 1, and returns through warm start on
`QUIT` or EOT. Its language — commands, expressions, `%w.d` output formats,
and the `?SYN/?LIN/?DIV/?OVF/?MEM/?STK/?VAR/?FUN` error codes — is specified in
`docs/focal.md`, which is the normative reference for the language; this manual covers
only its place in the system. Not yet in FOCAL: transcendental functions, `MODIFY`,
`LIBRARY` save/load (its runtime prerequisites landed with §5.6 on 2026-11-21; the
FOCAL wiring is still to come), and breaking out of a running program.

## 9. Building and testing

`scripts/build-image.sh [output.dsk]` builds the standard bootable image end to
end: build Dusky, assemble the bootstrap, kernel, extension, COMMAND, and FOCAL, package the
members (`COMMAND`, `FOCAL`, `README.MD`, `HELLO`),
convert the TC08 staging image to DSK sectors, and install the reserved boot sectors.
Every test script builds Snova itself before running, so a test always exercises the current
emulator sources — never a stale binary.

| Script | Checks |
| --- | --- |
| `scripts/test-dsk-boot.sh` | One image boots on both Dusky and SIMH; warm return works. |
| `scripts/test-focal.sh` | The FOCAL acceptance session (`testdata/focal-session.txt`) produces the identical transcript on Dusky and SIMH. |
| `scripts/test-cvit-simh.sh` | Acceptance smoke tests for the SIMH image: STA, CAT, and TYPE. |
| `scripts/test-parity.sh` | Dusky batch-mode output against the expected transcript. |
| `scripts/test-carry-parity.sh` | Operate-instruction carry parity: `sd/carry-test.asm` on SIMH and Dusky must produce identical carry/result output. |
| `scripts/test-type-regression.sh` | TYPE output completeness across file sizes: empty, short, exact-128, multi-block, partial-block, and binary members. |
| `scripts/test-cvit-enum-slice.sh` | Enumeration and lookup across chained directories, with missing and tombstoned members, an invalid version, and a cycle — on both emulators. |
| `scripts/test-cvit-chain-boot.sh` | Boots an image whose COMMAND lives past the first directory block, proving the API-based boot path. |

SIMH is invoked as `$SIMH_NOVA` (default `nova`); on playa the binary is
`~/.local/bin/nova`. Dusky's `--console` and `--batch` modes
assemble the kernel and extension from host source and so do not exercise the disk bootstrap —
use `boot dsk` (test-dsk-boot.sh) when the boot path itself is what you are testing.

## Appendix A. Known gaps and errata

- **Runtime write support is partial.** Allocation, extent writes, and publish (selector 10) are implemented and pass on both emulators (§5.6). Still missing: duplicate-name rejection on publish, allocating a new directory block when the chain is full, and runtime deletion — the tombstone encoding exists and is honoured by the read services, but nothing at runtime sets a tombstone yet.
- **Buffer overlap is not validated.** The directory services trust callers to keep control blocks, output entries, and bitmaps disjoint (§5.7); the API draft lists overlap validation as outstanding.
- **READBLK error value differs by kernel variant** (5 on SIMH, 0 on Dusky); success is 1 on both. Test for 1. (§4.1)
- **Doc errata in `docs/cvit-nova.md`:** the boot-sequence section says "11-word directory entries" — the builder and kernel (`ENTWORDS = 0o14`) use 12-word entries; and the smoke test shows `STA` printing `TC0: CVNV READY` — the actual output is `DSK0: CVNV READY`. Both are stale text from earlier formats; the code is authoritative.
- **No break key.** A running program cannot be interrupted from the console; halting the machine is the only stop. (In FOCAL this makes a zero-step `FOR` loop unrecoverable — noted in the FOCAL review of 2026-11-21.)
- **Loader trust.** The boot loader and COMMAND do not validate directory metadata beyond finding a name; a corrupt image can load garbage. Images are built, not downloaded — the threat model is a bad build, not an attacker.

## Appendix B. Quick reference

| Item | Value |
| --- | --- |
| Kernel jump table | `0o1000` cold · `0o1001` warm · `0o1002` syscall · `0o1003` quit · `0o1004` read block · `0o1005` write block · `0o1006` GETC · `0o1007` PUTC · `0o1010` PUTS |
| Syscall selectors | 1 putc · 2 getc · 3 puts · 4 read block · 5 write block (AC0 = 0 on success) · 6 enumerate · 7 lookup · 10 publish — plus the allocation and extent-write services (§5.6) |
| Resident regions | Kernel + DIRBUF `0o1000`–`0o2377` · Extension `0o65000`–`0o67777` · DSK bounce buffer `0o77000`–`0o77377` |
| Load addresses | COMMAND `0o3000` · FOCAL `0o6000` · default member `0o0200` |
| Disk geometry | Sector 256 words = 128 payload + 128 spare · 1024 sectors/drive · sector = drive × 1024 + block |
| Reserved sectors | 0 (header + bootstrap) · 1015–1020 extension · 1021–1023 kernel |
| Directory entry | 12 words: name(5) · type · start · count · load · entry · length · reserved — 9 entries + link per block |
| Member types | 1 TXT · 2 BIN · 3 SYS |
| Return from a program | `JMP @` cell holding `0o1001` (warm start) |
| Build the standard image | `scripts/build-image.sh cvit.dsk` |

— End of preview. Sources: `docs/cvit-nova.md`, `docs/focal.md`,
`docs/cvit/overview.html`, and the kernel, COMMAND, bootstrap, builder, and test
sources in `dusky-petrel`, verified against a live boot of the standard image on
21 November 2026.
