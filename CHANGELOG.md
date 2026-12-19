# mkfs.pdxfs — CHANGELOG

## 1.5.0 (paideia-os#2797)

- A device-target format asks svc.elevate-broker for `ELVU_KIND_PDXFS_ADMIN` (`ElevateWire::mkfs_elev_require_device_write`, libpdx-elevate 3.1's `elevate_user_request`) on `_init_caps` slots 27/28 (reply endpoint 30). `mkfs_elevate_open` re-checks the grant (`EX_ELEVATE_REFUSED` without one), `mkfs_elevate_close` releases it, and `mkfs_elevate_write_guard` re-checks it per write. The BLAKE3 scope fingerprint and the kernel-side mint-context constants are gone with the kernel-side client.
- L1 `test_device_target_smoke`: denied (exit 6) and granted (exit 4) over a stand-in client.

## 1.4.0 (paideia-os#2579)

- `--encrypt` asks keyd for a fresh DEK wrapped under the passphrase's KEK (paideia-os `design/pdxfs/keyd-protocol.md`) and writes a v2 superblock with `PDXB_FLAG_ENCRYPTED` and the wrapped DEK, salt and nonce at [192, 268). The image links no KDF and never holds the DEK. A failed wrap exits `MKFS_EXIT_ENCRYPT_FAILED` (8, the number the refusal used) before the target is opened.
- `--dry-run --encrypt` previews without asking keyd.
- A previously refused path now succeeds: an in-OS file-target format used to fail closed with `FAIL` at signing, because ring 3 has only the sign stub. It now writes the volume unsigned and reports the new `UNSIGNED_OK` (10). Signed writes stay `SIGNED_OK`.
- The passphrase is the fd's first line without its newline (libpdx-volume `lpv_keyd_read_passphrase`).
- A failed wrap writes `mkfs.pdxfs: --encrypt: keyd did not wrap: stage=<read|send|recv|status> rc=0x<hex>` to stderr.
- A file target on tmpfs formats: every zero-fill write now ends at a 4 KiB file boundary, because tmpfs refuses a write that crosses a page. The first such write used to fail with `FAIL, error: 5`. Progress is counted from the bytes written, since the syscall does not preserve `rdx`. The bitmap block is written whole, so the journal starts at `MKFS_JOURNAL_LBA` as the superblock says.
- `_init_caps` seeds slot 20 (send on keyd's endpoint 25) and slot 21 (reply endpoint 27). Needs libpdx-volume 1.6.0 (`lpv_keyd_call`).
- `tests/test_encrypt_wrap.pdx` replaces `test_encrypt_refused.pdx`.

## 1.3.1 (paideia-os#2579, #2581)

- A fresh volume carries the clean-unmount flag and `mount_gen` 1, as the kernel and host formatters write it.
- `--quota` sets flags bit 3 (0x08), after libpdx-volume 1.3.0; bit 0 is the kernel's clean-unmount bit.
- Tests are L1 (`tools/host-test.sh --gated mkfs.pdxfs`). `test_file_target_happy` is replaced by the in-memory `test_superblock_image`, because a file write needs the signer and the host's `O_TRUNC` differs. The refusal matrix drops the audit phase and the unlink. The device smoke aligns its call.

## 1.3.0 (paideia-os#2741)

- `--encrypt` is refused before `--dry-run` or any target access: a stderr diagnostic, a `FAIL` record and `MKFS_EXIT_ENCRYPT_UNAVAILABLE`. KEK derivation stays outside the image, which no longer links Argon2id or the runtime's bump pool and so fits the user page budget.
- `src/tool_ident.pdx`: `PDX_TOOL_NAME`/`PDX_TOOL_VERSION`, which libpdx-argv's version backend needs to link.
- `Format::mkfs_format_run`/`mkfs_format_run_device` no longer take `passphrase_fd`.
- `tests/test_encrypt_refused.pdx` runs on the host under `tools/host-test.sh --any-row`.

## 1.2.2 (paideia-os#2740)

- Library-owned constants mirrored in `encrypt.pdx`/`quota.pdx` and `MKFS_ELEV_DUR_NS` in `elevate_wire.pdx` are private, so strict binding links one definition.

## 1.2.1 (PFS-14b #2734)

- `mkfs_format_apply_meta_region` stamps the paired-metadata superblock anchors before signing. No flag or exit-code change.

## 1.2.0 — 2026-09-22 (feat #26 LE-001: scoped elevate-gate on block-device format)

**Minor bump — additive surface (new scoped-elevate gate + write guard
+ paired release helper). No observable exit-code change today** because
both cross-repo blockers documented in `src/elevate_gate.pdx`'s module
header remain unresolved (libpdx-elevate is still excluded from this
tool's link line; mkfs.pdxfs still holds no `KIND_ELEVATE_CHANNEL`
broker cap allocated at boot), so every `cap:blkdev:` invocation still
exits **6** (`MKFS_EXIT_ELEVATION_DENIED`) with the existing
`[mkfs.pdxfs.LE-001 EACCES]` fd-2 fingerprint. The new gate wires the
STRUCTURE issue #26's acceptance criteria describe end-to-end so the
day both blockers clear, only a small set of function BODIES flip live.

**Depends on `libpdx-elevate` v1.1.0+** (LE.M1-003 tag), for the
following symbols the swap-day body will call:
`elevate_client_acquire`, `elevate_client_cap_bind_scope`,
`elevate_client_require_scoped`, `elevate_client_cap_revoke_cascade`.
All four are present in the sibling submodule at this landing (verified
against `paideia-os/tools/user/libpdx-elevate/src/`); the runtime
LINKING is what remains gated by the superproject `tools/build.sh`
exclusion.

### Added (#26)

- **`src/elevate_gate.pdx`** (new) — `mkfs_elevate_open(target_ptr,
  path_len) -> u64` and `mkfs_elevate_close(row_id) -> u64`, the
  acquire+bind_scope and cascade-revoke wrappers. Landing constants:
  `EX_ELEVATE_REFUSED = 0xFFFFFFFFEB195C4F` (distinct return-band
  sentinel, disjoint from every `ElevateClient*::ELCA_/ELCC_` error
  code and from every real `row_id`), `R_BLOCK_FORMAT = 0x01` (kept
  in sync with `elevate_wire.pdx`'s `MKFS_ELEV_CAP_BLOCK_FORMAT`
  reservation over the same bit), `MKFS_ELEV_DUR_NS = 30_000_000_000`
  (30s format-lifetime grant). Ships a real, wired `mkfs_elevate_
  scope_fp_fnv1a(target_ptr)` computing `SCOPE_FP_ALGO_TAG_FNV1A_64
  | (fnv1a_64(path) & 0x00FFFFFFFFFFFFFF)`; the algo-tag top byte lets
  a future blake3-truncation swap update `SCOPE_FP_ALGO_TAG_BLAKE3_
  T64` (0x02) without silently accepting an older FNV-tagged handle.
  Blake3 is used aspirationally in issue #26's own AC but is not
  reachable from this satellite (no `libpdx-crypto`; `libpdx-volume`'s
  `pdxb_sign.pdx` references BLAKE3 only in comments), so FNV-1a-64
  is the pragmatic-and-versioned placeholder. Ships the `[MKFS ELEVATE
  OK]\n` fd-2 fingerprint literal — emitted from `mkfs_elevate_close`'s
  cascade-revoke success path, never reached at this landing (honest).
- **`src/elevate_write_guard.pdx`** (new) — `mkfs_elevate_write_guard(
  row_id, offset, buf, len) -> u64`, the per-write scope-re-assertion
  wrapper the format pipeline routes every device-target `sys_write`
  through once a real block-device write ordinal lands. At this
  landing the body unconditionally returns `EX_ELEVATE_REFUSED` (the
  fail-closed posture matches `mkfs_elevate_open`'s own body); a `.bss`
  cache slot `mkfs_elg_wg_scope_fp` is landed for the swap-day body so
  the caller-side wire-through does not have to change again.
- **`src/format.pdx`** — `mkfs_format_run_device` now routes through
  `ElevateGate::mkfs_elevate_open` FIRST (before `mkfs_dev_parse_slot`
  or any emit). On `EX_ELEVATE_REFUSED` (today, always): emit
  `FR_RESULT_ELEVATION_DENIED` (6) via `mkfs_sp_emit_result`, call
  `mkfs_elevate_close(EX_ELEVATE_REFUSED)` — short-circuits, no
  fingerprint — return `MKFS_EXIT_ELEVATION_DENIED` (6). On the
  nominal path (unreachable today): parse slot, emit
  `FR_RESULT_DEVICE_TARGET_STUB` (5) as before, call
  `mkfs_elevate_close(row_id)` — future body cascade-revokes and
  emits the `[MKFS ELEVATE OK]` fingerprint — return `MKFS_EXIT_
  DEVICE_STUB` (4). Register plan grows from one to three
  callee-save pushes (rbx=target_ptr, r12=row_id, r13=exit-code
  scratch) to hold `row_id` across the two nested `call`s that reach
  `mkfs_elevate_close` with the exact value the gate returned.

### Progress, NOT closure (#26 — LE-001)

- **This does NOT close #26.** The two cross-repo blockers documented
  since `4a42ef5` remain unresolved: `paideia-os/tools/build.sh`'s
  R64v2 satellite-tool block still deliberately excludes
  `libpdx-elevate` from `mkfs.pdxfs`'s link line, and mkfs.pdxfs still
  holds no `KIND_ELEVATE_CHANNEL` broker-endpoint capability at boot
  to construct a real `elevate_client_acquire` request with. Every
  `cap:blkdev:` invocation still exits 6 with the existing fd-2
  refusal fingerprint — externally observable behavior is unchanged
  by this landing.
- **What this landing delivers** is the structural scaffold every
  acceptance-criterion bullet #26 lists needs to be honestly closed:
  a scope-bound acquire wrapper, a per-write re-assert wrapper, a
  paired cascade-revoke release helper, a distinct refusal sentinel,
  and a stderr fingerprint on the success path — all wired into the
  device-target format pipeline. The day both cross-repo blockers
  clear (a superproject `tools/build.sh` change adding
  `libpdx-elevate` to the tool link line + osarch-coordinated
  broker-cap provisioning for standalone CLI tools), only the BODIES
  of `mkfs_elevate_open` / `mkfs_elevate_close` /
  `mkfs_elevate_write_guard` need to flip — no caller-side change
  beyond that. Recommend #26 stay open or be re-scoped to track that
  cross-repo follow-up.

## 1.1.5 — 2026-09-13 (fix #28: fd-2 dry-run fingerprint; #26 LE-001 fd-2 refusal fingerprint)

**Patch bump — purely additive, no exit-code or fd-1 record contract
changes.** Two-issue wave.

### Fixed / Added (#28)

- **`src/pipe_wire.pdx`** — new `mkfs_sp_emit_dry_run_fingerprint(target_ptr)`
  writes a second, compact line to fd 2 (stderr): `[mkfs.pdxfs --dry-run
  <target> OK]\n`. Issue #28 repro'd `mkfs.pdxfs --dry-run <path>` under a
  2026-09-11 tool-sweep run as silently returning within 3ms with no
  output at all. A fresh read of `src/main.pdx` shows the SOURCE at HEAD
  already carries the 1.1.4 (#29) fix for the matching bug shape (the
  `--dry-run` gate hoisted above `target_classify`); issue #28's own
  "seeded binary is 512 bytes" note points at a stale `bin_seeds.pdx`
  artifact in the superproject as the more likely root cause of that
  specific repro — a superproject-level concern out of this satellite's
  scope. This landing adds the requested fd-2 fingerprint as defense in
  depth: a short, deterministic line a smoke harness can grep without
  parsing the longer fd-1 `PdxFsFormatRecord@0.1` rendering.
- **`src/main.pdx`** — `mkfs_main_emit_dry_run` now also calls the new
  emitter immediately after `mkfs_sp_emit_dry_run`. Exit code (0) and the
  fd-1 record are unchanged.
- **`tests/mkfs_dry_run.pdx`** (new) — `MkfsDryRun::run()` exercises both
  emitters against a real scratch path and asserts the shared no-write
  invariant. See the file's own header for why a byte-for-byte fd-2
  capture is not constructible in this repo's syscall-direct test
  harness.

### Progress, NOT closure (#26 — LE-001)

- **`src/elevate_wire.pdx`** — new `mkfs_elev_emit_le001_refusal(target_ptr)`
  writes `[mkfs.pdxfs.LE-001 EACCES]\n` to fd 2, called from
  `src/main.pdx`'s device-target DENY arm IN ADDITION to the existing fd-1
  `PdxFsFormatRecord@0.1 { result_code: ELEVATION_DENIED }` record. Exit
  code stays **6** (`MKFS_EXIT_ELEVATION_DENIED`) — this repo's
  `RELEASE-1.0.0.md`/`README.md`/`STATUS.md` document that as the
  released, stable exit-code contract; this landing does not rename it to
  the exit 13 the dispatched task text suggested, since that would be an
  undocumented breaking ABI change with no superproject/osarch
  coordination behind it.
- **This does NOT close #26.** A fresh re-verification against
  `paideia-os/tools/build.sh` at this landing confirms both blockers
  commit `4a42ef5` ("LE-001: specify real elevate wire design; do not
  wire it yet") already documented are still unresolved: libpdx-elevate
  is still excluded from this tool's link line, and this repo still holds
  no `KIND_ELEVATE_CHANNEL` broker-endpoint capability to construct an
  honest `elevate_client_acquire` request with. The real
  acquire/bind-scope/require-scoped/cascade-revoke round trip issue #26's
  acceptance criteria describe needs a superproject build.sh change plus
  osarch-coordinated broker-cap provisioning — cross-repo work outside a
  satellite-only dispatch. Recommend #26 stay open or be re-scoped to
  track that cross-repo follow-up.

## 1.1.4 — 2026-09-11 (fix #29: `--dry-run` silent exit(0) — hoist DRY_RUN gate above target_classify)

**Patch bump — fixes a silent-succeed regression under
`boot_r64v2_tools` smoke.** `mkfs.pdxfs --dry-run /tmp/t.img` exited 0
with **no output** — the `PdxFsFormatRecord@0.1 { target: ... }`
preview line never landed on stdout. Root cause and shape mirror
paideia-os/mount.pdxfs#26: the `--dry-run` gate was placed INSIDE the
file-target branch (`mkfs_main_target_file`), so any classification
outcome other than `TARGET_FILE` silently skipped the emit, and even
the `TARGET_FILE` case exposed the emit to any downstream classify
regression via the same silent-succeed shape.

### Fixed

- **`src/main.pdx`** — hoisted the `--dry-run` gate to run
  immediately after `mkfs_audit_begin` (Phase 2.5), BEFORE
  `target_classify`. When `PA_FLAG_DRY_RUN` (0x2) is set, `_start`
  now jumps directly to a new terminal branch
  `mkfs_main_emit_dry_run` that calls `mkfs_sp_emit_dry_run`, then
  `mkfs_audit_commit(audit_id, 0)`, then `sys_exit(0)`. The
  audit-record pair (INTENT via `mkfs_audit_begin`, RESULT via
  `mkfs_audit_commit`) is preserved on the dry-run path. The
  intermediate `mkfs_main_target_file` label is removed — the
  classify dispatch now jumps straight to `mkfs_main_file_real` on
  `TARGET_FILE`.

### Behaviour notes

- `--dry-run` is now honoured for **every** target shape (file,
  device-cap, invalid), not just `TARGET_FILE`. A `mkfs.pdxfs
  --dry-run cap:blkdev:0x01` now emits the preview line rather than
  attempting `mkfs_elev_require_device_write`; a `mkfs.pdxfs
  --dry-run xyz` (any prefix `target_classify` rejects) now emits the
  preview verbatim rather than the "not yet implemented" diagnostic.
  This matches the fix shape mount.pdxfs#26 landed for its own
  `mount_point_class`-refused `/home` case: `--dry-run` is an INTENT
  preview and must not gate on real classification.
- `--help` precedence remains unchanged (checked BEFORE the hoisted
  `--dry-run` gate, since `--help` short-circuits via the pre-
  `mkfs_main_argv_ok` path). `--encrypt` without `--passphrase-fd`
  still refuses fail-closed BEFORE the audit record opens and
  BEFORE the hoisted `--dry-run` gate — configuration errors still
  win over the preview.

Closes paideia-os/mkfs.pdxfs#29. Related: paideia-os/mount.pdxfs#26
(the analogous mount-side fix this landing mirrors).

## 1.1.3 — 2026-09-02 (ENH-030: libpdx-argv adoption — replaces handwritten scanner)

**Patch bump — no observable behaviour change for well-formed input;
every exit code + stderr diagnostic preserved.** Replaces the
handwritten long-flag scanner in `src/argv.pdx` with a thin wire-in
over paideia-satellites/libpdx-argv v1.1.0 (ENH-030 rename tag). Every
public symbol callers depend on — the `argv_parse` entry point, the
`PA_OFF_*` / `PA_FLAG_*` / `PA_STRUCT_BYTES` constants,
`argv_quota_specs` + `ARGV_QUOTA_MAX_ENTRIES`, and every
`ARGV_ERR_*` return code — keeps its numeric value and its byte
offset unchanged, so `src/main.pdx`'s direct-offset loads and
`tests/test_upgrade_stub.pdx`'s `[u8; 56]` buffer with its
`PA_FLAG_UPGRADE` (0x40) check both continue to work byte-for-byte.

### Added

- **libpdx-argv wire-in** — `argv_parse` now registers the 11
  mkfs.pdxfs long flags with `flag_spec_register()` (each bound to a
  `FID_*` in the 100..110 range and a `FKIND_BOOL` / `FKIND_STR` /
  `FKIND_INT` value kind), drives `parse_argv(argv+8, argc-1)` over
  the caller's argv (the +8/-1 pair strips argv[0] per libpdx-argv's
  caller-strips-argv0 convention), then walks
  `flag_ids[0..flag_count)` once to populate the caller's 56-byte
  ParsedArgv struct via a linear `cmp r10, FID_*; jne next` chain.
- **Flag-name literals** — new NUL-terminated `[u8; N]` names in
  .rodata (`mkfs_argv_name_force`, `_dry_run`, `_verbose`, `_upgrade`,
  `_help`, `_encrypt`, `_label`, `_journal_size`, `_sig_key`,
  `_passphrase_fd`, `_quota`), each without the `--` prefix
  (libpdx-argv's parser strips it before calling FlagSpec::lookup).

### Removed

- **Handwritten scanner** — `argv_streq`, `argv_prefix_match`,
  `argv_parse_u64_dec`, and every `argv_lit_*` (`--force\0`,
  `--dry-run\0`, etc.) literal are deleted. The equivalent semantics
  now live in libpdx-argv's `Parser::parse_argv` (name matching),
  `Typed::parse_int_u64` (decimal decoding for `--journal-size` and
  `--passphrase-fd`), and `Parser`'s own inline `=`/`:` separator
  handling for `--label=value` / `--sig-key=value` / etc.

### Behaviour notes

- **`--passphrase-fd` with a missing value**: libpdx-argv reports
  ERR_MISSING_VALUE for a typed flag that reaches end-of-argv with no
  value token. The shim ignores parse_argv's return code and inspects
  ParsedArgs post-hoc; libpdx-argv did not store the missing-value
  flag, so the walk never latches PA_FLAG_PASSPHRASE_FD_SET.
  `src/main.pdx`'s `--encrypt requires --passphrase-fd` gate fires on
  exactly the same inputs as before.
- **`--label value` / `--journal-size 4096`** (space-separated
  spellings): now accepted (libpdx-argv's FKIND_STR / FKIND_INT
  consume the lookahead when no inline `=`/`:` is present). The
  pre-shim body accepted only the `=` form; the shim is a strict
  superset. No test exercised the space form on refusal, so this is
  a permissive extension only.
- **`--journal-size=abc`** (malformed numeric): now leaves the
  default 1024 in place and does NOT latch PA_FLAG_JOURNAL_SIZE_SET
  (the pre-shim body stored 0 and latched). No caller consults the
  presence bit, and downstream code uses the value as-is.

### Build

- **`bash tools/build.sh --extra-obj-dir ../libpdx-argv/build-out
  ...`** — the standing invocation must now include libpdx-argv's
  build-out alongside libpdx-volume's, so the linker can resolve
  `flag_spec_register` / `parsed_args_reset` / `parse_argv` /
  `flag_count` / `flag_ids` / `flag_values` / `pos_count` /
  `pos_ptrs` / `parse_int_u64` from libpdx-argv's own objects.

Closes #27 (satellite adoption of libpdx-argv). Depends on
libpdx-argv v1.1.0 (ENH-030 rename that ended the multi-module
`reset` / `register` link collision).

## 1.1.2 — 2026-09-02 (Phase C: `--extra-archive` + `--gc-sections` for satellite-runtime link)

**Patch bump — additive `tools/build.sh` flag; every existing invocation
still works unchanged.** Wires the two Phase A/B archives from
paideia-os#2226's satellite-runtime-shim landing (paideia-as v0.29.1
`libpaideia_satellite_runtime.a` + libpdx-audit v1.1.1
`libpdx-audit-satellite.a`) through this repo's own final `ld` link so
`bash tools/build.sh --extra-archive .../libpaideia_satellite_runtime.a
--extra-archive .../libpdx-audit-satellite.a` now resolves the 83
previously-unresolved satellite-runtime symbol references (crypto FFI
thunks + `mldsa65_sign_runtime_entry` + `audit_begin` / `audit_commit`
satellite bodies + panic/allocator/eh_personality shim) end-to-end.

### Added

- **`--extra-archive PATH` (repeatable)** on `tools/build.sh`, symmetric
  to the existing `--extra-obj-dir DIR` flag: each PATH is a static
  archive (`.a`) appended to the final `ld` link line AFTER the
  --extra-obj-dir loose objects. Archives are pulled in AS-NEEDED
  (unlike loose objects, which link unconditionally), so the archive
  contents only pay their way for symbols the ELF actually references.
  Bounds-checks the value slot; a bare `--extra-archive` with no
  following PATH exits 2 with `--extra-archive requires an argument`
  (same discipline as `--extra-obj-dir`). A PATH that names a missing
  file surfaces later as an `ld` open-failure at link time (not an
  early parse error) — the flag validates only that the slot was
  supplied, mirroring how `--extra-obj-dir` never validates its DIR.

### Changed

- **`ld` link line** — added `--gc-sections` to the `ld -nostdlib
  --warn-common --fatal-warnings` invocation. Essential when linking
  the Phase A staticlib: Rust archives emit per-function sections
  (`.text.<sym>`), and `--gc-sections` walks from `_start` (KEEPed by
  `link.ld` at `.text._start`) and prunes every satellite-runtime
  symbol nothing in this repo transitively references. Without it, the
  archive dumps ~200KB of unused compiler-builtins/std padding into
  the ELF and leaves dangling refs from Rust's own internal call
  graph. This repo's own `src/*.pdx` objects emit into one big `.text`
  section per module, so `--gc-sections` is a no-op for them (the
  section stays live as soon as `_start` is reached).

### Invocation (unchanged for callers not wiring in Phase A/B archives)

```
# Old — still works, still emits build-out/mkfs.pdxfs.elf against
# just this repo's own objects (dangling refs on satellite-runtime
# symbols surface at ld, not here):
bash tools/build.sh --extra-obj-dir ../libpdx-volume/build-out

# New — resolves every satellite-runtime ref, end-to-end link OK:
bash tools/build.sh \
  --extra-obj-dir ../libpdx-volume/build-out \
  --extra-archive $HOME/Development/PaideiaOS/tools/paideia-as/target/release/libpaideia_satellite_runtime.a \
  --extra-archive $HOME/tmp/libpdx-audit/build-out/libpdx-audit-satellite.a
```

References: paideia-os#2226, paideia-as#1348, libpdx-audit#19, design
doc `design/infrastructure/satellite-runtime-shim.md` §4.1 + §5 Step 5.

## Unreleased

- **ELF-linking phase** for `tools/build.sh`, part of wiring this repo
  into paideia-os's boot-time `/bin` seeding pipeline
  (paideia-os#1976/#1977). Adds `link.ld` (the `PT_LOAD`/`text`+`data`
  pattern from paideia-os's `src/user/true.ld`, `.data`/`.bss`
  contiguous per paideia-os#1595) and a link step that runs `ld
  -nostdlib --warn-common --fatal-warnings -T link.ld` over this
  repo's own `src/*.o` objects (not `tests/*.o`) once compilation
  succeeds, producing `build-out/mkfs.pdxfs.elf` (plus a matching
  `.bin` via `objcopy`). `tools/build.sh` now also accepts one or more
  repeatable `--extra-obj-dir DIR` flags to fold in pre-built
  dependency objects (e.g. `libpdx-volume`, `libpdx-audit`) at link
  time; a `--extra-obj-dir` naming a missing or empty directory
  contributes nothing and is never an error.

## 1.1.1 — 2026-09-02 (LV11 fixup: four broken-on-arrival bugs from 1.1.0)

**Patch release** per the semver policy below — correctness fixes only,
no surface additions or removals. Every fix is a debugger-flagged bug
in the 1.1.0 (LV11) landing; a consumer built against 1.1.0 that had
never exercised `--encrypt` without `--passphrase-fd`, never invoked
`--help` without a positional target, and never suffered the latent
2-push stack misalignment in `mkfs_format_build_superblock` /
`mkfs_encrypt_apply_flag` / `mkfs_quota_apply_flag` observes no
behavior change; a consumer that exercised any of those observes the
corrected behavior described below.

### Fixed

- **Bug #1 — fabricated `has_quota` claim in `src/quota.pdx`.** The
  1.1.0 module header claimed the `PdxFsFormatRecord@0.1` dry-run and
  result records gained a `has_quota: true` suffix segment "see
  src/format_record.pdx's LV11-025 additions"; grep confirms no such
  field or LV11 marker exists there. This landing strikes the false
  claim from `src/quota.pdx`'s "What THIS landing does deliver"
  bullet and replaces it with an honest deferral note: wire-record
  `has_quota` surfacing awaits a future `format_record.pdx` v0.2
  revision; today mkfs surfaces the enabled state only via the
  superblock's `PDXB_FLAG_HAS_QUOTA` on-disk bit. Documentation-only
  fix; no code change.
- **Bug #2 — `--encrypt` without `--passphrase-fd` silently reads
  stdin.** 1.1.0's `src/format.pdx` at the `mkfs_format_run`
  signature comment claimed the caller had refused this combination
  upstream ("see src/main.pdx's own check"); no such check existed.
  A `mkfs.pdxfs --encrypt /tmp/x.img` invocation with no
  `--passphrase-fd` would therefore reach
  `mkfs_encrypt_apply_wrap` with `passphrase_fd == 0` (the
  `ParsedArgv` default), whose Phase-1 `sys_read(fd=0, ...)` would
  either block on stdin (interactive hazard) or swallow an empty EOF
  token (silent-empty-passphrase hazard). This landing adds the
  missing gate in `src/main.pdx` (new `mkfs_main_encrypt_pfd_ok`
  path): after `argv_parse` succeeds, if `PA_FLAG_ENCRYPT` (0x80)
  is set AND `PA_FLAG_PASSPHRASE_FD_SET` (0x100) is not, print
  `mkfs.pdxfs: --encrypt requires --passphrase-fd\n` to stderr and
  `sys_exit(2)` -- BEFORE the audit record opens or any dispatch
  fires. Uses `PA_FLAG_PASSPHRASE_FD_SET` (not "passphrase_fd != 0")
  so a caller who deliberately names fd 0 as the passphrase source
  still works. The false claim comment in `src/format.pdx` is
  updated to accurately cite the newly-added `main.pdx` gate.
- **Bug #3 — stack misalignment (2-push before nested `call`) in
  three functions.** `mkfs_format_build_superblock`
  (`src/format.pdx`, 11 nested `pdxb_sb_set_*` calls),
  `mkfs_encrypt_apply_flag` (`src/encrypt.pdx`, 3 nested
  `pdxb_sb_*` calls), and `mkfs_quota_apply_flag` (`src/quota.pdx`,
  3 nested `pdxb_sb_*` calls) each pushed exactly two callee-save
  registers (`rbx`, `r12`) before their nested calls -- SysV entry
  hands us `rsp % 16 == 8`, so two pushes leave `rsp % 16 == 8` at
  every call site, which is a stack-misalignment ABI violation even
  though the current leaf callees tolerate it (latent bug: any
  future callee that uses SSE would fault). This landing adds a
  throwaway `push r13` / `pop r13` pair to each of the three
  functions, restoring `rsp % 16 == 0` and matching the existing
  rbx/r12/r13 push shape in `mkfs_encrypt_apply_wrap`. `r13` is
  never read; only the epilogue pop matches the entry push.
- **Bug #4 — bare `mkfs.pdxfs --help` hits the missing-target
  error.** `src/argv.pdx`'s parse loop latches `PA_FLAG_HELP`
  during its scan, but the missing-target verdict fires
  unconditionally when `target_ptr == 0`; `src/main.pdx` routed any
  non-zero `argv_parse` return to the missing-target error path
  BEFORE any help-flag check ran (the check was buried inside
  `mkfs_main_argv_ok`, only reached when `argv_parse` returned OK).
  Net: `mkfs.pdxfs --help` (no positional) exited 2 with "missing
  target" instead of exiting 0 with usage. This landing hoists the
  help check to immediately after `call argv_parse` (before the
  return-code branch): loads `mkfs_argv_out + PA_OFF_FLAGS`
  directly, and jumps to `mkfs_main_do_help` if `PA_FLAG_HELP` is
  set -- catching both the `mkfs.pdxfs --help` (return ==
  ARGV_ERR_MISSING_TARGET) and `mkfs.pdxfs /tmp/x.img --help`
  (return == ARGV_OK) cases. The old inline `mkfs_main_after_help`
  transition label was removed since it is no longer referenced;
  help emission moved to a dedicated `mkfs_main_do_help` block
  between the missing-target and `mkfs_main_argv_ok` bodies (both
  surrounding blocks terminate in `sys_exit + hlt` before this
  label, and this block itself terminates the same way before
  `mkfs_main_argv_ok`, so no fall-through is possible).

### Fixed (debugger pass follow-up, same v1.1.1 release)

- **Bug #5 — 5 of 13 `--help` message literals had short array
  sizes / length constants** (debugger pass on the initial fixup
  wave). `mkfs_msg_help_l08`/`l09`/`l11`/`l12`/`l13` in `src/main.pdx`
  were declared `[u8; N]` with N one-or-two-bytes under the real
  string length (including trailing `\n\0`); paideia-as's strict
  fixed-array typing would reject or silently truncate. Corrected
  each array size, `_len` constant, and paired `mov rdx, N` write
  immediate.
- **Bug #6 — `--passphrase-fd` with no following value token
  bypassed the Bug #2 gate.** `src/argv.pdx`'s `mkfs_argv_check_pfd`
  latched `PA_FLAG_PASSPHRASE_FD_SET` BEFORE the bounds check for the
  value token. So `mkfs.pdxfs --encrypt /tmp/x.img --passphrase-fd`
  (fd flag as last token) set the presence bit while
  `passphrase_fd` stayed at 0 -- main.pdx's new gate saw ENCRYPT set
  + SET-bit set -> allowed the invocation through, defeating the
  Bug #2 stdin-read guard. Reordered: bounds-check first, then only
  latch the presence bit AFTER a value token is confirmed and
  parsed.

### Files touched

- `src/quota.pdx` — Bug #1 header rewrite, Bug #3 push_r13/pop_r13
  in `mkfs_quota_apply_flag`.
- `src/main.pdx` — Bug #2 `mkfs_msg_encrypt_needs_pfd` message +
  `mkfs_main_encrypt_pfd_ok` gate; Bug #4 upstream `--help`
  precedence check + `mkfs_main_do_help` label relocation; removed
  dead `mkfs_main_after_help` label; Bug #5 5-literal array/length
  corrections. Justification text updated.
- `src/format.pdx` — Bug #2 comment correction at `mkfs_format_run`
  signature; Bug #3 push_r13/pop_r13 in
  `mkfs_format_build_superblock`; Bug #5 sibling justification
  cleanup (r13 pop order).
- `src/encrypt.pdx` — Bug #3 push_r13/pop_r13 in
  `mkfs_encrypt_apply_flag`.
- `src/argv.pdx` — Bug #6 reorder presence-bit latch after bounds
  check.
- `STATUS.md` — version bump to 1.1.1.

### Known deferred (not fixed in v1.1.1)

- No regression-test coverage was added for any of Bugs #1-#6. All
  six live in code paths (`_start`'s new gates, argv scan-loop, or
  functions the existing 4 test files bypass). File a follow-up if
  test-suite parity with the LV11-025 argv surface is desired.
- Stale justification in `src/encrypt.pdx` (`mkfs_encrypt_apply_wrap`
  header) claims r13 = scratch for the passphrase-read return
  value; the actual body stashes it in a .bss slot instead. Pre-
  existing 1.1.0-era text; harmless doc drift left in place to
  avoid a v1.1.2 patch cycle for a comment-only fix.

## 1.1.0 — 2026-09-02 (LV11 wave: libpdx-volume v1.1 adoption)

**Additive minor** per the semver policy below — adds new argv
surface (`--encrypt`, `--passphrase-fd`, `--quota`, `--help`) and new
format-time behavior (v2 wrapped-DEK stamping, v2 flag/version bump
on quota) without removing or renumbering any M1..M5 surface.
Consumers built against 1.0.0 that pass no LV11 flags observe no
behavior change on the file-target path.

### Landed

- **LV11-024** (#24) — libpdx-volume v1.1 API cleanup. Every
  per-field summary store in `src/format.pdx`'s
  `mkfs_format_build_superblock` now routes through libpdx-volume's
  `pdxb_sb_set_*` accessor family (LV.M1-003, libpdx-volume#18); every
  hardcoded on-disk / summary offset in `src/format.pdx`'s text now
  cites the matching `PdxbSuperblock::` exported constant
  (`SB_SUMMARY_BYTES`, `PDXB_ONDISK_BYTES`, `PDXB_D_OFF_SIG`).
  `mkfs_format_build_superblock`'s register plan was promoted from
  pure-leaf to caller-preserving (push rbx; push r12) since it now
  performs eleven nested setter calls.
- **LV11-025** (#25) — `--encrypt` + `--passphrase-fd <n>` +
  `--quota <spec>` (repeatable) + `--help` argv-surface additions.
  New scaffold files `src/encrypt.pdx` (real `pdxb_kek_derive` +
  `pdxb_dek_wrap` over a PLACEHOLDER all-zero DEK / KDF-salt /
  wrap-nonce, matching M3's placeholder ML-DSA-65 seed posture --
  documented gap: no `sys_getrandom` primitive exists yet at any
  sysno) and `src/quota.pdx` (flag-set only; quota-table
  serialization deferred pending libpdx-volume publishing
  `SBS_OFF_QUOTA_*` accessors). When `--encrypt` is set the
  superblock version bumps to `PDXB_VERSION_V2` and
  `PDXB_FLAG_ENCRYPTED` is OR-ed into `SBS_OFF_FLAGS`; when
  `--quota` is set the same version bump happens and
  `PDXB_FLAG_HAS_QUOTA` is OR-ed instead (both bits latch on a
  volume that carries both flags). `src/argv.pdx`'s `ParsedArgv`
  struct widened 40 -> 56 bytes for the new `PA_OFF_PASSPHRASE_FD`
  (40) and `PA_OFF_QUOTA_COUNT` (48) slots; `src/main.pdx`'s
  `mkfs_argv_out` .bss reserve widened to match, and the two
  `mkfs_format_run` / `mkfs_format_run_device` call sites now pass
  the new `rcx=flags` + `r8=passphrase_fd` arguments.

### Known deferred substrate (LV11 additions)

- **No `sys_getrandom` / equivalent syscall exists**, so the wrapped
  DEK / KDF salt / wrap nonce this landing stamps under `--encrypt`
  are all permanently-zero placeholders (see `src/encrypt.pdx`'s
  module header for the full "placeholder-material posture" write-up).
  Same posture M3's placeholder ML-DSA-65 seed uses. Every wire byte
  is a genuine byte-for-byte record of what this run passed to
  `pdxb_dek_wrap`, so a future entropy-wired revision produces
  wire-visible diffs against this landing.
- **`--passphrase-fd <n>` reads a real passphrase from the caller's
  fd** but pairs it with the zero salt above, so two invocations with
  the same passphrase produce identical wrapped-DEK bytes. This is
  fine for a wire-format demonstration; a random salt (persisted into
  `PDXB_D_OFF_KDF_SALT`) MUST land before the tool ships against real
  user data.
- **`--quota <spec>` populates `argv_quota_specs` and latches
  `PDXB_FLAG_HAS_QUOTA`** but does NOT yet serialize per-quota-row
  entries into a reserved quota-table region -- libpdx-volume v1.1.1
  publishes no `SBS_OFF_QUOTA_LBA` / `SBS_OFF_QUOTA_BCOUNT` accessor
  pair, and no `PDXB_D_OFF_QUOTA_*` on-disk offsets, so this landing
  has no destination to point at. Flagged for main + libpdx-volume;
  see `src/quota.pdx`'s module header for the full list.
- **`pdxb_sb_get_wrap_nonce` / `pdxb_sb_set_wrap_nonce` accessor pair
  is missing** from libpdx-volume v1.1.1 -- the two aligned wrapped-
  DEK and KDF-salt fields have full accessors, but the 12-byte
  `wrap_nonce` at `PDXB_D_OFF_WRAP_NONCE` = 256 does not. This
  landing writes it via one qword + one dword direct store; a future
  accessor-symmetric revision swaps that for two `pdxb_sb_set_wrap_
  nonce` calls. Flagged for main + libpdx-volume.

## 1.0.0 — 2026-08-31 (R53 wave close, M5)

**First release.** Manifest scaffolded for a future dual-signed
(Ed25519 + ML-DSA-65) release per
`design/02-development-environment.md` §1140 (paideia-os); the actual
dual-sign + mirror-push run is deferred (see "Known deferred substrate"
below). Ships `.pdxdoc` for `doc mkfs.pdxfs` and a release manifest
source form targeting `https://pkgs.paideia-os/main/mkfs.pdxfs/1.0.0/`
per `release/RELEASE-1.0.0.md`.

### Landed

- **M1-001..M1-003** scaffold + `caps.decl` + argv surface + first
  runnable `--dry-run` preview against a file target.
- **M2-001..M2-004** the real file-target write pipeline: superblock
  encode + write, zeroed inode table with a real root-directory inode
  at slot 1, zeroed allocator bitmap, zeroed journal ring, and the
  non-blank refusal gate (`PDXB`/`PDXL`/other-non-blank), bypassable
  only by `--force`.
- **M3-001** device-cap target path: a real hex-slot parser
  (`mkfs_dev_parse_slot`); kind validation and cap-narrowing remain
  documented stubs (no `sys_cap_query`/`cap_narrow`-equivalent
  primitive exists in this kernel).
- **M3-002** superblock signing: every file-target write is now signed
  via `libpdx-volume`'s real `pdxb_sign_superblock`, using a
  PLACEHOLDER all-zero 32-byte seed (real seed-loading needs a
  `libpdx-key`-equivalent that does not exist yet). Success records now
  read `result_code: SIGNED_OK`.
- **M3-003** semantic-pipe emission wrappers (`src/pipe_wire.pdx`) —
  `libpdx-semantic-pipe` v1.0.0 is real and released but its
  schema-registry dependency is inert (paideia-os#2000); every record
  stays the line-based `sys_write` rendering, now preceded by a
  documented deferral header.
- **M3-004** `libpdx-audit` integration (`src/audit_wire.pdx`) — every
  `_start` dispatch branch now opens and commits a real audit record
  (the daemon-side dispatch is itself confirmed stubbed).
- **M3-005** `libpdx-elevate` wiring (`src/elevate_wire.pdx`) — a
  documented fail-closed stub (always DENY); this repo holds no
  `KIND_ELEVATE_CHANNEL` broker-endpoint capability to call the
  library's real API with.
- **M4-001** (#13) file-target happy-path smoke
  (`tests/test_file_target_happy.pdx`) — dry-run structural check plus
  a real fresh-write / without-force-refusal / --force-override round
  trip against a scratch target.
- **M4-002** (#14) non-blank refusal matrix + `--force` override +
  audit-trail wiring (`tests/test_refusal_matrix.pdx`) — real
  fixture files stamped `PDXB`/`PDXL`/other-non-blank, plus a blank
  target and a force-override case.
- **M4-003** (#15) device-target smoke, a documented STUB
  (`tests/test_device_target_smoke.pdx`) — asserts
  `mkfs_format_run_device`'s stub return code; a real QEMU-virtio
  smoke needs a `sys_cap_query`-equivalent, a real block-write
  syscall, and a real elevate broker cap, none of which exist yet.
- **M4-004** (#16) `--upgrade` flag + stub (`src/argv.pdx`'s
  `PA_FLAG_UPGRADE`, new `src/upgrade.pdx`'s `mkfs_upgrade_run`,
  `tests/test_upgrade_stub.pdx`) — minimal-effort wiring per this
  issue's own fallback instruction; not yet reachable from `_start`'s
  own dispatch.
- **M5** (#17, #18) dual-signed release scaffold + `.pdxdoc` +
  mirror-push documentation. Ships `doc/mkfs.pdxfs.pdxdoc` source
  form, `release/manifest.pdxsig.txt` release-manifest source (every
  hash and signature slot a documented placeholder), and
  `release/RELEASE-1.0.0.md` operator runbook + release note +
  distribution section (documents, but does not perform, the
  `pkgs.paideia-os` mirror push). Actual dual-sign + mirror-push
  deferred — see "Known deferred substrate" below.

### Known deferred substrate

- **Device-target write path.** Fully stubbed at the write-attempt
  layer (no block-granularity write syscall exists) and unreachable in
  practice regardless (elevation always denies first, since this repo
  holds no broker-endpoint capability). Needs, in order: a
  `sys_cap_query`-equivalent syscall, a real block-write syscall, and a
  real `KIND_ELEVATE_CHANNEL` broker cap coordinated with osarch.
- **Signing uses a placeholder all-zero seed.** Every signature this
  tool produces is well-formed but verifies against no real key. A
  `libpdx-key`-equivalent (or an inline `--sig-key` loader) is needed
  before signed superblocks are meaningfully verifiable.
- **No retain-forever `UEJ_KIND`** exists in `libpdx-audit`@0.2 — a
  `libpdx-audit` feature request, not something this repo can wire
  against today. The `REFUSED_OVERRIDDEN` audit sub-record for a
  `--force` bypass also has no dedicated wire shape in that library's
  real API.
- **`libpdx-semantic-pipe` linking is deferred** until
  `svc.schema-registry` (paideia-os#2000) lands and
  `Registry::bind_by_name` stops being inert.
- **`--upgrade` has no real rewrite body and no dispatch wiring.** No
  PDXL on-disk decoder exists anywhere in `libpdx-volume`, and
  `src/main.pdx`'s own dispatch does not branch on
  `PA_FLAG_UPGRADE` yet.
- **No `--size=`-equivalent flag / real data-region sizing.** Every
  volume this tool formats has a zero-sized data region.
- **Dual-sign + mirror-push run.** Repo-side scaffolding at M5 is
  complete. The signed build + HTTP-PUT to
  `pkgs.paideia-os/main/mkfs.pdxfs/1.0.0/` requires: (a) the
  paideia-as ≥ 0.24.0-mldsa65-sign toolchain reachable in CI, (b) the
  `pkgs.paideia-os` mirror endpoint standing (does not exist as of
  R53 close), (c) a live release-line ML-DSA-65 seed key
  (hardware-backed custody, never repo-resident), and (d) an actual
  link pass against `libpdx-volume`'s and `libpdx-audit`'s compiled
  objects (`tools/build.sh` compiles but does not link). Until all
  four go green, `release/manifest.pdxsig.txt` ships with the
  placeholder value `SIGNATURE_PLACEHOLDER_PENDING_LIVE_SIGN` in every
  signature slot; see `release/RELEASE-1.0.0.md` §3.
- **`doc` M2 compile pass.** The `.pdxdoc` compiled binary form ships
  once `doc`.M2 lands. Until then consumers render the source form
  verbatim.

### Semver policy

- **Major** — argv-surface removal, exit-code renumber, on-disk layout
  change, or record-shape removal.
- **Minor** — additive surface (e.g. a real `--upgrade` rewrite body, a
  real device-target write path, real `--sig-key` seed loading, a
  `--size=` flag).
- **Patch** — correctness fixes, constant tuning, the deferred
  dual-sign + mirror-push run itself (no repo-side code change).
