# TB710FU Self-Build Provenance: K4 (dev + PR #86 + PR #87 + default-on sleep kill-switches, 4K — V4 kernel)

This repository is a **source-only CI build mirror** for a self-built Lenovo Xiaoxin Pad Pro GT (TB710FU, SM8650Q-AB, 12 GiB physical RAM) kernel.

## Exact source formula
- `origin/dev` `a5a040f2e88b02248a1cbfa9b6ed96a29e631d82`
- + PR #86 `2a38ead0c33db979753250ca0b32a4f52e3ea863`
- + PR #87 `41c7b76cfe61994d67975bd58e51b8737be3103f`
- 4 KiB pages + native CS hash cache enabled
- Self-authored additive feature: runtime boot-arg kill-switches `tb710fu-sleep-scanout` (default 1) and `tb710fu-sleep-cpu` (default 1) around PR #87 sleep_prepare entry points

Official upstream baseline: `limingerf/UniXNU-tb710fu` `dev` commit `a5a040f2e88b02248a1cbfa9b6ed96a29e631d82`.
- PR #86 head `2a38ead0c33db979753250ca0b32a4f52e3ea863` (`fix(Tb710fuInput): restore wall clock across platform sleep`, adds `0052-tb710fu-rtc-utc-provider.patch`).
- PR #87 head `41c7b76cfe61994d67975bd58e51b8737be3103f` (DPU INTF scanout stop/restart across sleep, CPU/DDR/L3 vote reduction across sleep, brightness/DPMS retries).

## Page size & code-signature policy (4 KiB, deliberately)
- `configs/tb710fu_macos_defconfig`:
  - Removed `-DXNU_ARM64_16K_PAGES=1` from `CONFIG_XNU_EXTRA_CFLAGS` -> `PGSHIFT=12` (4 KiB CPU pages).
  - Set `CONFIG_XNU_NATIVE_CS_HASH_CACHE=y` (required with 4 KiB pages so `cs_validate_codedirectory` does not fail with `EBADEXEC`; enforced by `tools/tb710fu_boot_layout.py`).
- Why 4 KiB: `docs/TB710FU_BOOT_LAYOUT.md` states `PGSHIFT=12` satisfies both `SIZE_2MB` and `SIZE_32MB` DarwinBoot UEFI builds, whereas `PGSHIFT=14` requires `SIZE_32MB` UEFI only.
- `board.toml` `payload.kernel_args` is **intentionally unchanged** so upstream `test_default_board_is_unchanged` and boot-arg registry tests pass unmodified. Runtime display/memory tuning is supplied only in the local FAT `unixnu.toml` (never committed to Git).

## Untouched hardware identity & packaging inputs
- CPU core table, ADT, serial number, persistent Data seed/password hash, AVB signing keys: all handled **offline on the local Windows build machine**, never committed to Git.
- Official ADT master used locally: RC1 `vendor.template` 17,152-byte ADT (which matches this device's real FDT CPU MPIDRs `0x0, 0x300, 0x400, 0x500, 0x600, 0x700` and keeps `cpu@100`/`cpu@200` `fail`, keeps `arm-io/intc` interrupt controller, `psci`, `sleep-disabled`, `PackedRAMDisk`, no `ephemeral-storage`).

## Why K4 differs from K3
PR #88 was reviewed and rejected because `origin/dev` PR #72 already solves `LE_READY_WAIT_FOR_LENGTH` via immediate `deferredRx` synthesis with PAwR feature gating (PR #88 branched from older `main` `bf0838d` and conflicts with PR #72).
Instead, K4 keeps `dev` + PR #86 + PR #87 fully enabled by default and adds two reversible runtime switches so a user hitting wake-from-sleep issues on new sleep code can bisect `tb710fu-sleep-scanout=0` and `tb710fu-sleep-cpu=0` from FAT `unixnu.toml` **without recompiling**.
- When neither parameter is present (default 1), `resume` guards (`gSleepPanelOff` and `gSleeping` atomics) behave identically to upstream PR #87.
- Local verification run before commit: `tools.tb710fu_bootargs` official unit tests PASS (8 tests), `check_bootarg_registry()` PASS, `code_signature_policy` -> shift=12 cache=True.

## How to verify CI output
Each `macos-kernel.yml` run with `stage=prelink` runs `tools/ci_kernel.py native` (enforcing `check_build` on `assym.s` and `ubc_subr.o.json`) then `tools/ci_kernel.py prelink` in the same job (`archive_verification: same-run-native`).
Expected `build-result.json` fields:
- `stage == "prelinked"`, `prelink_skipped == false`
- `xnu_page_policy == {"arm_pgshift": 12, "kernel_page_bytes": 4096, "native_cs_hash_cache": true}`
- `usb_cdc_transport_linked == true` and `source_storage_linked == true`
