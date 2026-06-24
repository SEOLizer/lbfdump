# lbfdump

An [objdump](https://sourceware.org/binutils/docs/binutils/objdump.html)-style
inspector for **LBF** binaries. It auto-detects the format by magic and parses
both real LBF layouts:

| Magic | Format | Producer | Content |
|-------|--------|----------|---------|
| `LYX!` (4C 59 58 21) | **Native genesis container** | `lyxc --target=lyxos` | block-based machine-code executable |
| `LBF\0` (4C 42 46 00) | **IR bytecode** | `lyxc --target=lyxos --emit=lbf` | compact IR (header + string pool + functions + 20-byte instructions) |

`lbfdump` is written in Lyx and compiles to a native Linux ELF, so it runs on
the development host without LyxOS.

Layout constants are **imported from the compiler** (`src/std/lyxos/lbf_layout.lyx`:
`LBF_H_*`, `GEN_P_*`, `LBF_TLV_*`, `LBF_SECT_*`, `LBF_ARCH_*`), so the tool cannot
drift from the on-disk format. Output is cross-checked against the canonical
reference dumper `src/tools/lbf/dumper.lyx`.

---

## LYX! native genesis (Format C)

Block-based: every 4096-byte block starts with a 64-byte header (`LBF_H_*`)
followed by a 4032-byte payload. Block 0 carries the genesis payload at
file + 64, with `GEN_P_*` offsets:

| Field | Offset (in payload) |
|-------|---------------------|
| `content_type` u8 | 0 |
| `target_arch` u8 | 1 |
| `entry_point` u64 | 4 |
| `file_size` u32 | 12 |
| `text/rodata/data/bss_blocks` u16 | 16 / 18 / 20 / 22 |
| `stack_size` u32 | 24 |
| `file_crc32c` u32 | 28 |
| `compiler_name[16]` / `compiler_ver` / `compiled_at` / `uuid[16]` | 32 / 48 / 52 / 60 |
| `source_sha256[32]` | 76 |
| `tlv_offset` / `tlv_used` u16 | 108 / 110 |
| **TLV pool** | 128 |

TLV entries are `tag u8 + len u16 + value[len]`. Known tags: `1` HUMAN_INTENT,
`2` DEP_HASH_GRAPH, `3` SYM_INTERFACE, `4` ISA_EXTENSIONS, `5` CAPABILITIES,
`6` SOURCE_MAP, `7` BUILD_MANIFEST, `8` LIFECYCLE, `9` SECTION_MAP
(`bstart u32, bcount u16, type u8, prot u8`).

## LBF\0 IR bytecode (Format D)

`Header (64 B) + StringPool + FuncTable (24 B/entry) + InstrArray (20 B/instr)`.
Instruction = `opcode u16 · dest u16 · a u32 · b u32 · imm i64`
(`dest 0xFFFF` = none, `a`/`b 0xFFFFFFFF` = unused).

---

## Build

```bash
lyxc lbfdump.lyx -I /home/andreas/PhpstormProjects/aurum --target=linux -o lbfdump
```

The compiled binary and `*.lbf` artifacts are gitignored.

---

## Usage

```
lbfdump [options] <file>
```

Flags follow GNU objdump conventions and stack (e.g. `-fph`). Behaviour adapts
to the detected format:

| Flag | Long | LYX! native | LBF\0 IR |
|------|------|-------------|----------|
| `-f` | `--file-headers`    | genesis header + provenance | IR header |
| `-h` | `--section-headers` | block inventory (.text/.rodata/.data/.bss) | section table |
| `-p` | `--private`         | TLV pool (caps, intent, section maps, …) | — |
| `-t` | `--syms`            | — | function symbol table |
| `-s` | `--full-contents`   | hex dump of block payloads | hex dump of code |
| `-d` | `--disassemble`     | needs Capstone (native code) — use `-s` | IR disassembly |
| `-x` | `--all-headers`     | `-f -p -h` | `-f -h -t` |
| `-H` | `--help`            | help | help |

With no flag, defaults to `-f`.

### IR disassembly

For LBF\0 files, `-d` resolves opcode and builtin names from external tables
(`lbf_opcodes.tsv`, `lbf_builtins.tsv`, loaded from the working directory).
The LBF builtin id space is append-only, so these are data files rather than
hardcoded; missing tables fall back to `OP_<n>` / `BUILTIN_<n>`.

### Examples

```
$ lbfdump -fph hello.lyxnative
=== LBF Genesis (LYX! native) ===
Magic:        LYX! (4C 59 58 21)
Target arch:  x86-64
Entry point:  0x0000000000400000
File size:    8192 bytes (2 blocks)
...
=== TLV Pool ===
  [0x05] Capabilities: 0x0000000000000000 (none)
  [0x09] Section Map: .text start=1 count=1 (R/X)

$ lbfdump -d hello.lbf
=== Disassembly: main ===
   4: CALL_BUILTIN    r3 imm=1  (PrintStr)
```

---

## Status

| Phase | Scope | Status |
|-------|-------|--------|
| 1 | Header + metadata (`-f`/`-h`/`-t`/`-s`/`-x`) | done |
| 2 | IR disassembly (`-d`, external tables) | done |
| 3 | LYX! native genesis (magic dispatch, `-f`/`-p`/`-h`/`-s`) | done — verified vs `lbf_dump` |

### Not yet done

- Native `-d` disassembly (x86-64 / ARM64 machine code) — needs Capstone.
- CRC32C verification of genesis / blocks (needs the compiler's crc module).
- IR builtin table ids 72–171 (emitted via a3id, not as literals).

---

## Layout

```
lbfdump.lyx        source (Lyx) — magic dispatch + both parsers
lbf_opcodes.tsv    IR opcode id -> name
lbf_builtins.tsv   IR CALL_BUILTIN id -> name
```
