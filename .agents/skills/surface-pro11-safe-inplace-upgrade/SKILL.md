---
name: surface-pro11-safe-inplace-upgrade
description: Safely assess, stage, build, install, validate, and roll back incremental Arch Linux Ports AArch64 hardware upgrades on the Microsoft Surface Pro 11 OLED (Snapdragon X Elite), preserving KDE, user data, LUKS, Windows 11 dual boot, and the known-working linux-sp11 kernel. Use for Codex work on this repository or an existing Surface installation; never assume an Omarchy package can be installed directly.
---

# Surface Pro 11 OLED — nondestructive in-place upgrade skill

**Target:** Microsoft Surface Pro 11 Wi-Fi OLED, Snapdragon X Elite X1E80100, 2880×1920; existing Arch Linux Ports AArch64, KDE Plasma, `linux-sp11`, systemd-boot, possibly LUKS, shared Windows EFI system partition (~260 MiB reported). **Not** Surface LCD, X Plus, X2, or ARM64 Omarchy installation. Read this skill and `references/UPGRADE_MATRIX.md` before editing kernel, firmware, EFI or partitions.

## Primary outcome and nonnegotiable invariants

Implement *small reversible changes* on the **existing installation**, never a reinstall. Preserve the working Linux boot path, Windows Boot Manager, LUKS keyslots, KDE configuration, accounts, apps, and home data. Prefer userspace configuration upgrades to kernel changes. If hardware evidence, backups, partition layout, available EFI space, build compatibility, or recovery path is uncertain: **stop before mutations**, produce an audit/report and precise missing prerequisites. Never make destructive operations an implicit prerequisite.

- Never run `archinstall`, format, repartition, reset, `bootctl install`, modify Secure Boot keys, enable TPM unlock, change BitLocker, or alter Windows BCD as part of an ordinary upgrade.
- Never blindly `pacman -S linux-omarchy`, mix Omarchy repositories into Arch Linux Ports, replace `linux-sp11`, move or overwrite the existing OLED UKI, or promote the experiment to the default boot entry.
- Never publish Windows-derived proprietary firmware, private MAC addresses, recovery keys, UUIDs, logs containing secrets, or backups in this public repository.
- *No unconditional PSR enablement*: PSR once reduced OLED static power but caused hard resets with Type Cover/external monitor; use only a kernel with the merged corrective changes and test it separately.
- Treat USB4 router support, Microsoft Pluton TPM access, unreviewed speaker amplifier configuration, unvalidated camera pipelines and automatic rotation as experimental/disabled by default.
- One change group per transaction with before/after evidence; rollback must work without network access.

## Always start with a read-only audit

1. Ask the operator to run diagnostics **on the tablet**. Capture distro, `uname -a`, `pacman -Q` for relevant packages, `findmnt -R /boot`, `lsblk -f`, `blkid`, `bootctl list`, `efibootmgr -v` (if available), `df -h` for ESP, `cat /proc/cmdline`, `ls /usr/lib/modules`, UKI and DTB paths. Redact UUIDs, MAC addresses, serials and keys before public output. Never infer root= or LUKS setup from this repo's old README.
2. Verify the actual **OLED compatible string / DTB**, storage path, EFI mount location, firmware and physical keyboard/digitizer, not only CHID or SMBIOS product name. LCD and OLED devices may share CHIDs; incorrect DTB can crash the system.
3. Audit existing brightness, Wi-Fi, BT, GPU, speaker, camera, sensors, suspend, power profile and LUKS early boot; record known-good behavior and a safe recovery method (working Linux entry + Windows entry + rescue media).
4. Record a dated machine-local baseline and a dependency map. All audit commands must be read-only; never auto-apply `pacman -Syu` as an audit step.

## Gate 0 — backups and recovery

Before any writes: arrange verified external backup of important data and full backup of ESP contents plus boot entries; separately back up installed package list, `/etc` settings relevant to boot, initramfs/UKI build recipes, and relevant LUKS metadata **only into a secure local backup** (never Git). Verify backups can be read. If encryption is present, validate existing unlock method and independently stored recovery passphrase. If Windows uses BitLocker, have recovery key available before any UEFI changes. Do not claim backups exist without inspecting artifacts.

## Phase 1 — userspace-only, lowest-risk improvements

Implement as individual packages/config overlays with idempotent install/uninstall manifests, checksums and `--dry-run`:
- `iptsd` Surface pen palm rejection `DisableOnStylus = true`, `DisableOnPalm = true` **only after checking device ID (reported 045E:0C80)**, installed iptsd syntax and effective configuration; do not overwrite existing custom config.
- Normalize and validate real BT/Wi-Fi MAC address formatting (`AA:BB:CC:DD:EE:FF`), never generate placeholders or commit real values; verify controller discovery and actual pairing.
- Verify up-to-date `linux-firmware-qcom` provides required AudioReach topology before retiring redundant firmware packages; preserve legally sourced, locally extracted Surface firmware; do not enable speakers until safe amplifier topology/limiting is confirmed.
- Sensor service health: verify local licensed configuration, ADSP/hexagonrpcd availability, iio-sensor-proxy orientation and no restart loop. **Do not turn on autorotation** until repeated KDE tests and rollback path.
- Browser acceleration: diagnose V4L2/Iris/VA-API capabilities, without blindly installing distro-specific Chromium binaries; distinguish decoding, WebGPU and compositing. Use app-level test before changes.
After each userspace transaction, record functionality, uninstall route and resulting logs.

## Phase 2 — separately packaged experimental kernel and DTB

Only after baseline passes and commit/tag/package version are pinned and independently reviewed:

1. Read exact kernel source commit, patches and PKGBUILD in Omarchy and original `linux-sp11` references. **Rebuild natively for Arch Linux Ports**, or create distro-compatible packages; do not copy Omarchy kernel binaries or a foreign package database.
2. Build `linux-sp11-omarchy-test` (name is illustrative) with **distinct kernel release and /usr/lib/modules/<release>** to avoid collisions. Pair with **matching** `x1e80100-microsoft-denali-oled` DTB, boot args, signed GPU/ADSP/video firmware from authorized existing local sources, and version-matched initramfs tooling.
3. Generate a **target-specific** initramfs, not a generic live image. Inventory X Elite clock/pinctrl/interconnect/PCIe/NVMe, display, USB/input, crypto/LUKS and root filesystem drivers; `autodetect` alone can omit essential drivers when building for a different kernel. Check each required `modinfo -k <test-release>`, built-in driver/config and required firmware file. Do not copy a suggested module name with a trailing question mark from an upstream issue into mkinitcpio.
4. Reproduce the installed root and cryptdevice/rd.luks parameters **from the running system**, validate the UUID targets actually exist, and check early display and keyboard can unlock encryption. Never select the "newest" saved boot entry without verifying actual content.
5. Stage the test UKI on a non-shared temporary filesystem, verify architecture AArch64, kernel, module closure, matching DTB, embedded cmdline and initramfs. Check EFI storage, reserve at least the project's 64 MiB safety margin plus working UKI space; **abort if insufficient**. XBOOTLDR is an *optional separately approved migration*, not an automatic fix.
6. Copy only the new experimental UKI into a unique filename / matching boot entry. Use filesystem-safe temporary write + sync + checksum verification; do not replace old entry or Windows boot files. Preserve original first in the default boot sequence and allow a one-time test boot where supported.
7. If the build environment cannot produce a second valid image, stop; do not remove working boot assets or request reinstall.

## Phase 3 — validate on the physical OLED before adopting

Pass criteria: Windows and original Arch remain bootable; LUKS prompt visible and keyboard usable; Wi-Fi sustained traffic + reconnect after suspend; BT actual pairing; native 2880×1920 display, adjustable brightness, GPU stability, OLED 60/120 Hz behavior; Type Cover attach/detach/reopen with USB-C external monitor; no hard resets; thermal limits under load; representative suspend/wake cycles and an overnight battery drain measurement; touch, pen, palm rejection, camera and audio paths tested separately. Compare to baseline and record test evidence. Explicitly test OLED PSR disabled first; only enable after kernel fixes and multiple eDP/Type Cover/monitor cycles pass. Leave internal speakers muted until amplifier safety validated. Automatic rotation remains opt-in after sensor test. Confirm video **hardware** decoding via actual decoder process/trace, not "video plays." If any regression, boot known-good entry and uninstall only experimental files/packages.

## Phase 4 — rollout, rollback, and maintenance

Promote only on user approval after physical acceptance criteria; retain original entry and kernel for at least multiple reboots. Use versioned manifest (source URL, commit, checksum, package versions, DTB compatible string, flags, tests, revert instructions). Never silently update kernel/DTB/firmware in isolation or add hard version-locked signed EFI dependencies to non-Secure-Boot systems. Permit future updates only as gated differential changes with built-in rollback. Keep Windows EFI untouched except separately consented *new uniquely named* Linux files when space allows.

## Codex execution contract

For every requested change, provide: (a) read-only facts + known unknowns; (b) affected files and exact source revisions; (c) dry-run diff; (d) risk classification and testing plan; (e) backup/rollback instructions; (f) explicit go/no-go result. **Stop for human review before writing to the physical ESP, changing partition tables, running any firmware flash, enabling speakers, altering cryptsetup or changing boot defaults.** Code changes in GitHub may be staged in a review branch without touching the tablet.

## References

See `references/UPGRADE_MATRIX.md` for source links, tested vs experimental distinctions, safe sequencing, and outstanding blockers. Repository-specific installation design is in `../../../DUAL_BOOT_GUIDE.md` and `../../../FIELD_TESTS.md`; those describe the historical ISO workflow, **not a license to reinstall**.
