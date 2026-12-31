# NOTICE

`fstab_table` (`Blood-Libs/fstab-table`) is an independent, clean-room pure Blood
implementation of the standard Linux/Unix `/etc/fstab` (`fstab(5)`) filesystem table format,
featuring SIMD-accelerated zero-allocation streaming (`FstabLineIter`, `FsEntryView`,
`MountOptionIter`, `unescape_field_into`, `escape_field_into`), a lossless owned parser and
editor (`parse_fstab`, `FstabDoc`, `add_entry`, `upsert_by_mountpoint`,
`remove_by_mountpoint`), semantic validation (`validate_fstab`), and a canonical/aligned/
zero-allocation writer (`FstabWriter`, `to_fstab`, `write_entry_into`, `write_fstab_into`).

## Upstream References Studied

- **Primary Upstream Reference:** `cholcombe973/fstab` (crate `fstab` `0.4.0`, 1.09M+ downloads)
  - **Repository:** <https://github.com/cholcombe973/fstab>
  - **Commit SHA studied:** `9c44edde811d9fde708015134328b499d31c5e36` (matches crates.io `fstab-0.4.0.crate`)
  - **Original Author:** Chris Holcombe
  - **Original License:** MIT License (`MIT`)
- **Additional Ecosystem Reference:** `franckcl1989/mount-fstab` (crate `mount-fstab` `0.1.1`)
  - **Repository:** <https://github.com/franckcl1989/mount-fstab>
  - **Original License:** MIT License (`MIT`)
  - **Note:** Referenced for public in-memory `fstab(5)` string parsing semantics (escape
    handling, structured mount options, and validation rules) where `fstab 0.4.0` keeps its
    `parse_entries` helper private and only exposes disk-backed `get_entries`.

## Specifications Implemented

- **Linux `fstab(5)` / `getmntent(3)` / `util-linux` `libmount`:**
  - All 6 whitespace-delimited columns: `fs_spec`, `fs_file`, `fs_vfstype`, `fs_mntops`,
    `fs_freq` (optional, defaults to `0`), and `fs_passno` (optional, defaults to `0`).
  - All source specifiers (`UUID=`, `LABEL=`, `PARTUUID=`, `PARTLABEL=`, `ID=`, `PATH=`,
    `/dev/...` devices, NFS `host:/export` and `[ipv6]:/export`, CIFS `//host/share`, and
    pseudo-filesystems `tmpfs`, `proc`, `sysfs`, `overlay`, `devpts`, `cgroup2`, `none`, etc.).
  - Octal escape decoding and canonical encoding (`\040` space, `\011` tab, `\012` newline,
    `\134` backslash, generic 3-digit `\NNN`, and `\\` literal backslash).
  - `#` comment lines, blank lines, LF/CRLF endings, and quoted comma-bearing option values.

This repository contains no code copied verbatim from any upstream crate; all Blood source
files are original implementations written in Blood `v0.0.26` and licensed under the MIT
License (see `LICENSE`).
