# tests/ — mkfs.pdxfs test suite (M4)

**Milestone lineage.** M4 in `design/tooling/volume-tooling-ux.md` §9.1
(paideia-os). Four issues under this milestone in the
`paideia-os/mkfs.pdxfs` repo:

- **#13 — M4-001** file-target happy-path smoke.
- **#14 — M4-002** non-blank refusal matrix + `--force` override +
  audit-trail wiring.
- **#15 — M4-003** device-target smoke, STUB with a documented
  deferral.
- **#16 — M4-004** `--upgrade` (PDXL -> PDXB rewrite) path, STUB with a
  documented deferral.

All four landed at M4.

## Files

L1 tests (`tools/host-test.sh --gated mkfs.pdxfs`); each `test_*` returns 0 or its failing case.

- `test_superblock_image.pdx`: the encoded superblock (probe fields, clean flag, mount_gen 1, ext anchors, reserved-zero range, `--quota` bit).
- `test_refusal_matrix.pdx`: `mkfs_refuse_check` over PDXB/PDXL/other/absent fixtures and `--force`.
- `test_encrypt_wrap.pdx`: a failed keyd wrap exits 8 with a zero request; the v2/encrypted stamp and the wrapped-DEK record land where the superblock expects them.
- `mkfs_dry_run.pdx`: both dry-run emitters leave the target absent.
- `test_device_target_smoke.pdx`: without a live elevate grant the device target is ELEVATION_DENIED (exit 6); under one it is DEVICE_STUB (exit 4). The libpdx-elevate client is a stand-in.
- `test_upgrade_stub.pdx`: `--upgrade` parses and returns exit 7.
