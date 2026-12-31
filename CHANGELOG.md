# Changelog

All notable changes to `fstab_table` (`Blood-Libs/fstab-table`) are documented here.

## [0.1.0] - 2026-12-31

### Added
- **Error Taxonomy & Options (`error.blood`):** `@derive(Copy)` `Range`, `LineEnding` (`Lf`,
  `CrLf`), `FstabError` with 1-based line and column diagnostics, and `ParseOptions`
  (`default`, `libmount`, `strict`).
- **Octal Escaping (`escape.blood`):** SIMD-accelerated zero-allocation `has_fstab_escape`,
  `needs_fstab_escape`, `unescape_field_into`, `escape_field_into`, plus owned `unescape_field`
  and `escape_field` supporting `\040`, `\011`, `\012`, `\134`, `\\`, and generic `\NNN`.
- **Typed Domain Model (`types.blood`):** `FsSpecKind` + zero-alloc `classify_spec_bytes`,
  `FsSpec` (`Device`, `Uuid`, `Label`, `PartUuid`, `PartLabel`, `Id`, `Path`, `Nfs`, `Cifs`,
  `Pseudo`, `Other`), `MountOption` (`Flag`, `KeyValue`), `FsEntry`, `FstabLine` (`Blank`,
  `Comment`, `Entry`), `FstabDoc` with lossless `add_entry`, `upsert_by_mountpoint`,
  `remove_by_mountpoint`, and `remove_by_spec`, plus `ValidationSeverity`, `ValidationKind`,
  and `ValidationIssue`.
- **Zero-Allocation Streaming Parser (`stream.blood`):** `@derive(Copy)` `FstabLineIter` and
  `MountOptionIter`, plus `FsEntryView` and `MountOptionView` proven at
  `@budget(max_heap_allocs: 0)` with SIMD `find_byte`/`find_byte2`/`find_byte3`/
  `find_stop_nibble` scanning and quote-aware mount option parsing.
- **Owned Parser & Semantic Validator (`parser.blood`):** `parse_fstab`, `parse_fstab_with`,
  `parse_fstab_str`, `parse_entries`, `parse_entry_line`, top-level document mutators, and
  `validate_fstab` (duplicate mountpoints via `std.BTreeMap`, `passno` rules, conflicting
  mount options, mountpoint syntax, UUID/PARTUUID/NFS/CIFS syntax, empty tags, deprecated `ID=`,
  and `dump_freq`).
- **Canonical, Aligned & Zero-Alloc Writer (`writer.blood`):** `WriteOptions` (`default`,
  `canonical`, `aligned`), `FstabWriter`, `to_fstab`, `to_fstab_with`, `format_entry`, and
  `@budget(max_heap_allocs: 0)` `write_entry_into` / `write_fstab_into`.
- **Verification Suite:** 36 tests across `stream_tests.blood`, `parser_writer_tests.blood`,
  and `property_tests.blood` covering all `fs_spec` formats, all 256 octal codes, upstream
  `fstab 0.4.0` parity, lossless editing, validation, `@budget(max_heap_allocs: 0)` proofs,
  `std.Tape` properties, and arbitrary-byte zero-trap fuzzing.
