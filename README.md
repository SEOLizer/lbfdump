# lbfdump

An [objdump](https://sourceware.org/binutils/docs/binutils/objdump.html)-style
inspector for **LBF IR bytecode** (magic `LYX!`) — the compact
intermediate-representation container emitted by `lyxc --emit=lbf`.

`lbfdump` is itself written in Lyx and compiles to a native Linux ELF, so it
runs on the development host without LyxOS.

---

## What it inspects

`lyxc --target=lyxos --emit=lbf` produces an LBF artifact (magic `LYX!`): a
compact IR bytecode container (header + string pool + function table +
instruction array). This is distinct from the 4096-byte page-aligned native
`LYX!` container with 64-byte block headers described in the LyxOS specs — that
layout is separate and not regularly emitted today.

`lbfdump` parses the LBF byte layout (verified against the compiler serializer
`aurum/src/lbf_writer.lyx`; magic per project canon is `LYX!`):

```
Header      64 bytes      magic + version + offsets
StringPool  var           raw IR string buffer (verbatim)
FuncTable   24 * n         function entries
InstrArray  20 * n         packed instructions (one per IR instr)
RelocTable  0 bytes        empty (Phase 1)
```

| Field group        | Layout |
|--------------------|--------|
| **Header (64 B)**  | `magic "LYX!"` · `version u8` · `flags u16@6` · `entryIdx u32@8` · `strPoolOff u32@12` · `strLen u32@16` · `funcTableOff u32@20` · `funcLen u32@24` · `instrOff u32@28` · `instrLen u32@32` · `relocOff u32@36` |
| **Func entry (24 B)** | `nameOff u32` · `nameLen u16` · `localCount u16` · `paramCount u16` · pad · `firstInstr u32` · `instrCount u32` · pad |
| **Instruction (20 B)** | `opcode u16` · `dest u16` · `a u32` · `b u32` · `imm i64` |

`dest = 0xFFFF` means no destination; `a`/`b = 0xFFFFFFFF` means unused.
`imm` carries the constant, string offset, label id, function index, or
builtin id depending on the opcode.

---

## Build

Requires `lyxc` and the Lyx standard library (`aurum/src/std`).

```bash
lyxc lbfdump.lyx -I /home/andreas/PhpstormProjects/aurum --target=linux -o lbfdump
```

The compiled `lbfdump` binary and any `*.lbf` test artifacts are gitignored.

---

## Usage

```
lbfdump [options] <file.lbf>
```

Flags follow GNU objdump conventions (short flags stack, e.g. `-fht`):

| Flag | Long              | Description |
|------|-------------------|-------------|
| `-f` | `--file-headers`    | LBF header (magic, version, entry index, function count, code offset, size) |
| `-h` | `--section-headers` | Derived section table (`.strtab` / `.functab` / `.text`) |
| `-t` | `--syms`            | Function symbol table (index, name, `<entry>` marker) |
| `-s` | `--full-contents`   | Hex + ASCII dump of the code region |
| `-d` | `--disassemble`     | Disassemble instructions per function |
| `-x` | `--all-headers`     | = `-f -h -t` |
| `-H` | `--help`            | Help |

With no flag, defaults to `-f`.

---

## Disassembler

`-d` decodes each function's `instrArray[firstInstr .. firstInstr+instrCount]`
(20 bytes per instruction) into `opcode dest, a, b, imm` form.

Opcode and builtin names come from **external lookup tables**, not hardcoded —
the LBF builtin id space is append-only and grows continuously, so embedding a
snapshot would rot:

- `lbf_opcodes.tsv` — IR opcodes (`IRO_*`), from `aurum/src/ir.lyx`
- `lbf_builtins.tsv` — `CALL_BUILTIN` ids, from `aurum/src/ir_lower.lyx`

Both use the format `<number>\t<name>\n`. They are loaded from the current
working directory. If a table is missing, `lbfdump` warns and falls back to
`OP_<n>` / `BUILTIN_<n>`, so disassembly still works.

For `op = 80` (`CALL_BUILTIN`) the builtin name is resolved from `imm`; for
`op = 1` (`CONST_STR`) `imm` is a string-pool offset and a preview is shown.

### Example

```
$ lbfdump -d hello.lbf
=== Disassembly: main ===
   0: CONST_STR       r4 imm=5  "hello"
   1: STORE_LOCAL     r0 a=4 imm=0
   2: CONST_INT       r5 imm=5
   3: STORE_LOCAL     r1 a=5 imm=0
   4: CALL_BUILTIN    r3 imm=1  (PrintStr)
   5: CONST_INT       r6 imm=0
   ...
```

---

## Status

| Phase | Scope | Status |
|-------|-------|--------|
| 1 | `-f` / `-h` / `-t` / `-s` / `-x` (header + metadata) | done |
| 2 | `-d` disassembly (external opcode/builtin tables) | done |

### Not yet done

- TSV generator script (regenerate tables from `ir.lyx` / `ir_lower.lyx`).
- Complete builtin table for ids 72–171 (emitted via a3id, not as literals).
- `--opcodes` / `--builtins` flags for alternative table paths.
- `LYX!` native container support + Capstone for native machine code.

---

## Layout

```
lbfdump.lyx        source (Lyx)
lbf_opcodes.tsv    IR opcode id -> name
lbf_builtins.tsv   CALL_BUILTIN id -> name
```
