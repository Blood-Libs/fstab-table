# `fstab_table` — Pure Blood Zero-Alloc Linux/Unix `/etc/fstab` (`fstab(5)`) Codec

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/fstab-table/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/fstab-table/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/fstab-table@v0.1.0 --name fstab_table`
> **Docs & Benchmarks:** [blood-libs.github.io/fstab-table/](https://blood-libs.github.io/fstab-table/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Parsers, Queries & Languages

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.387 ms | 2.669 ms | **Blood 6.89× faster** |
| WASM32 `Oz` gz | 8.7 KiB | 18.6 KiB | -53% |
| Native ELF / RSS | 160.8 KiB / 1816 KiB | 319.6 KiB / 4184 KiB | -50% ELF |
| LLVM Tests | 36/36 passed (0.84s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Clean-room, sans-I/O, zero-allocation **`/etc/fstab` (`fstab(5)`)** parser, validator, lossless
editor, and canonical writer in pure **Blood `v0.0.26`**, modeled on Linux `fstab(5)` /
`getmntent(3)` and [`cholcombe973/fstab`](https://github.com/cholcombe973/fstab) (`0.4.0`).

## Capabilities & Scope

- **Zero-Alloc SIMD Streaming Parser (`stream.blood`, `@budget(max_heap_allocs: 0)`):**
  - `FstabLineIter` (`@derive(Copy)`): streams `RawFstabLine` (`Blank`, `Comment`, `Entry`) or
    entries directly (`next_entry`) over `[u8]` with **0 heap allocations** using SIMD scanners
    (`std.bytes.find_byte`, `std.bytes.find_byte2`, `std.bytes.find_byte3`,
    `std.bytes.find_stop_nibble`).
  - `FsEntryView` borrows every field zero-copy from the input slice and reports
    `spec_has_escape`, `mountpoint_has_escape`, and `options_has_escape` flags so callers skip
    unescaping completely on plain ASCII fields.
  - `MountOptionIter` (`@derive(Copy)`) iterates comma-separated `fs_mntops` (`Flag` and
    `KeyValue`) in place, respecting single- and double-quoted values containing commas
    (e.g., SELinux `context="system_u:object_r:tmp_t:s0:c1,c2"`).
  - Supports 4-, 5-, and 6-field lines (`dump_freq = 0`, `passno = 0` when omitted per
    `fstab(5)`), optional 3-field `libmount` mode, strict 6-field mode, and LF/CRLF endings.
- **Zero-Alloc `fstab(5)` Octal Escaping (`escape.blood`):**
  - `unescape_field_into` / `escape_field_into` (`@budget(max_heap_allocs: 0)`): fast-path SIMD
    bulk-copy for unescaped spans; decodes `\040` (`' '`), `\011` (`'\t'`), `\012` (`'\n'`),
    `\134` (`'\\'`), `\\` (`'\\'`), and arbitrary 3-digit octals `\NNN` (preserving unknown
    escapes and trailing `\` per glibc `decode_name()`); encodes canonically to `\040`, `\011`,
    `\012`, `\134`.
- **Rich Typed Specifiers & Lossless Owned Editing (`types.blood`, `parser.blood`):**
  - `FsSpec` / `FsSpecKind`: `Device` (`/dev/...`, `/dev/mapper/...`), `Uuid` (`UUID=`),
    `Label` (`LABEL=`), `PartUuid` (`PARTUUID=`), `PartLabel` (`PARTLABEL=`), `Id` (`ID=`),
    `Path` (`PATH=`), `Nfs` (`host:/export`, `[ipv6]:/export`), `Cifs` (`//host/share`),
    `Pseudo` (`tmpfs`, `proc`, `sysfs`, `overlay`, `devpts`, `cgroup2`, `none`, ...), `Other`.
  - `parse_fstab` returns an `FstabDoc` preserving exact line order, `#` comments, blank lines,
    line endings, and untouched original lines for **lossless round-trip editing** via
    `add_entry`, `upsert_by_mountpoint`, `remove_by_mountpoint`, and `remove_by_spec`.
- **Semantic Validator (`validate_fstab`):**
  - Detects duplicate non-swap mountpoints (HashDoS-safe via `std.BTreeMap`), invalid `passno`
    (`> 2`, root `/` without `passno == 1`, non-root with `passno == 1`), `dump_freq > 1`,
    conflicting mount options (`ro`+`rw`, `auto`+`noauto`, `exec`+`noexec`, `suid`+`nosuid`,
    `dev`+`nodev`, `sync`+`async`, `atime`+`noatime`), invalid/relative mountpoints, swap
    mountpoint mismatches, invalid `UUID=`/`PARTUUID=`/`NFS`/`CIFS` syntax, empty tags, and
    deprecated `ID=` tags.
- **Canonical, Aligned & Zero-Alloc Writer (`writer.blood`):**
  - `FstabWriter`, `to_fstab`, `to_fstab_with` (`default` lossless, `canonical` normalized,
    `aligned` pretty column-padded), `format_entry`, plus zero-allocation `write_entry_into` and
    `write_fstab_into` (`@budget(max_heap_allocs: 0)`).

## Design Highlights

- **Pure & freestanding:** `caps: []`, `0 unsafe`, `0 extern service`, **0 external
  dependencies** (`std` only) — compiles identically on native LLVM, BIR VM, and freestanding
  `wasm32-unknown-unknown` (`0` host imports).
- **Proven zero-allocation hot paths:** `FstabLineIter`, `MountOptionIter`,
  `unescape_field_into`, `escape_field_into`, `write_entry_into`, and `write_fstab_into` all
  pass `@budget(max_heap_allocs: 0)` verification in the Blood BIR VM (including over a full
  300.51 KiB / 2,176-entry enterprise cluster `/etc/fstab` corpus).
- **Property-tested & fuzz-hardened:** 36 tests covering all `fs_spec` formats, all 256 octal
  values, upstream `fstab 0.4.0` parity, lossless editing, validation, `std.Tape` round-trip
  and streaming-vs-owned differential proofs, and arbitrary-byte zero-trap fuzzing.

## Installation

Add `fstab_table` to your `package.blood`:

```blood
Package {
    name: "my_tool"
    src: "."
    deps: [
        Dep { name: "fstab_table", git: "https://github.com/Blood-Libs/fstab-table", tag: "v0.1.0", caps: [] }
    ]
    caps: []
}
```

## Quick Start

### Lossless Parse, Edit, Validate & Serialize

```blood
let input: str = "# System mounts\nUUID=378f3c86-b21a-4172-832d-e2b3d4bc7511 / ext4 noatime 0 1\n"
let doc: fstab_table.FstabDoc = fstab_table.parse_fstab_str(input)?

let added: bool = fstab_table.upsert_by_mountpoint(mut doc, fstab_table.FsEntry.new(
    .Label { value: "Backup Archive" },
    "/mnt/backup archive",
    "xfs",
    [fstab_table.MountOption.flag("rw"), fstab_table.MountOption.flag("nofail")],
    0u16,
    2u16,
))
assert added
assert fstab_table.validate_fstab(doc).is_empty()

let serialized: str = fstab_table.to_fstab(doc)
// Preserves original comment + `/` line verbatim and escapes spaces to `\040` on the new line.
```

### Zero-Allocation Streaming (`@budget(max_heap_allocs: 0)`)

```blood
let it: fstab_table.FstabLineIter = fstab_table.FstabLineIter.new()
let scratch: [u8; 512] = [0u8; 512]
loop {
    let .Some(entry) = it.next_entry(raw_bytes)? else { break }
    let mp: [u8] = if !entry.mountpoint_has_escape {
        entry.mountpoint_slice(raw_bytes)
    } else {
        let n: u64 = fstab_table.unescape_field_into(entry.mountpoint_slice(raw_bytes), mut scratch)?
        scratch[0u64..n]
    }
    let _ = mp
}
```

## Parity & Coverage vs Upstream `fstab 0.4.0` & `fstab(5)`

| Capability | Upstream `fstab 0.4.0` | `fstab_table` `v0.1.0` |
|---|---|---|
| In-memory byte/str parsing (sans-I/O) | Private (`fn parse_entries`) | Public (`FstabLineIter`, `parse_fstab`, `parse_entries`) |
| Zero-alloc streaming (`0` heap allocs) | No (`Vec<FsEntry>` + `String`s) | Yes (`@budget(max_heap_allocs: 0)`) |
| `fs_spec` typed specifiers (`UUID=`, `LABEL=`, `PARTUUID=`, `PARTLABEL=`, `ID=`, `PATH=`, NFS, CIFS, Pseudo) | Raw `String` | Full `FsSpec` enum + zero-alloc `FsSpecKind` |
| Octal escapes (`\040`, `\011`, `\012`, `\134`, `\NNN`, `\\`) | Not decoded | Full SIMD `unescape_field_into` / `escape_field_into` |
| 4- and 5-field lines (`freq`/`passno` defaults) | Skipped (`len != 6`) | Supported per `fstab(5)` (+ optional 3-field `libmount` mode) |
| Quoted comma-bearing mount options (`context="a,b"`) | Naive `split(',')` | Quote-aware `MountOptionIter` & `MountOption` |
| Lossless `#` comment & blank-line preservation on edit | Dropped on save | Full lossless `FstabDoc` + `to_fstab` |
| Semantic validation (`validate_fstab`) | No | Yes (duplicates, `passno`, conflicts, UUID/NFS/CIFS, tags) |
| Aligned column & zero-alloc writers | Space-separated `File` write | `FstabWriter`, `aligned`, `canonical`, `write_entry_into`, `write_fstab_into` |
| Direct disk I/O (`File::open` / `save_fstab`) | Yes (`std::fs`) | Deliberately omitted (`caps: []`, sans-I/O, WASM32 pure) |

## Known Limitations

- `fstab_table` is intentionally **sans-I/O** (`caps: []`); reading/writing `/etc/fstab` on disk
  (including atomic temp-file + `fsync` + `rename`) is left to the caller's host layer.
- Non-UTF-8 raw OS paths are rejected when `ParseOptions.validate_utf8 == true` (set
  `validate_utf8: false` on `FstabLineIter` to stream arbitrary raw byte slices).

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `mount-fstab` 0.1.1 using identical fixtures, identical FNV-1a 64-bit output checksums (`3669342383810120649`), ABBA interleaving, and `5×` liveness gates. Full harness and all 237 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 234-fstab-table Benchmark Workload (Enterprise Linux `/etc/fstab` Streaming Codec)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.387 ms/call | 2.669 ms/call | **Blood 6.89× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1816 KiB | 4184 KiB | -57% |
| **Native ELF binary** (stripped release) | 160.8 KiB | 319.6 KiB | -50% |
| **Release build time** (cold) | 2.3s | 5.7s | 2.5× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.574 ms/call | 2.837 ms/call | **Blood 4.95× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 26.0 KiB / **9.3 KiB** | 51.5 KiB / 20.0 KiB | -53% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 20.0 KiB / **8.7 KiB** | 39.9 KiB / 18.6 KiB | -53% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=36 executed=36 passed=36 failed=0 skipped=0 refused=0` (0.84s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 6.89× faster natively** (`0.387 ms` vs `2.669 ms`) and **Blood is 4.95× faster in WASM32** (-53% `Oz` gz), with `0 unsafe`, `caps: []`, -50% native ELF, and -57% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## Credits & License

- Licensed under the **MIT License** (see [`LICENSE`](LICENSE)).
- Upstream attribution and specification notes are documented in [`NOTICE.md`](NOTICE.md).
