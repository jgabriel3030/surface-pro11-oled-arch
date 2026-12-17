# Surface Pro 11 OLED in-place upgrade: evidence and implementation matrix

**Last consolidated:** 2026-12-17. This is a **curated engineering backlog**, not a claim that every upstream change is merged, stable or compatible. The existing Surface runs Arch Linux Ports AArch64 + KDE, *not Omarchy*. Every action requires a fresh repository audit and physical device preflight.

## Order of operations

| Stage | Candidate | Evidence/status | Safe approach | Acceptance |
|---|---|---|---|---|
| 0 | Baseline, verified backups, boot/EFI/LUKS checks | Current project has shared Windows ESP reported ~260 MiB, OLED UKI | Read-only audit, verified external data/EFI backup, preserve original bootloader | Working Windows and Arch entry unchanged |
| 1 | Palm rejection for Surface Pen | [omarchy-pkgs #4830](https://github.com/omacom/omarchy-pkgs/pull/4830) merged 2026-12-05; tested on Surface Pro 11 X Plus | Device-ID-gated iptsd config; never overwrite user config | Pen writes, palm rejected, finger touch restored |
| 1 | Surface Bluetooth MAC configuration | [archiso-aarch64-sp11 #45](https://github.com/dwhinham/archiso-aarch64-sp11/issues/45) user confirmed formatting correction | Validate actual local MAC `AA:BB:CC:DD:EE:FF`; no secrets in Git | Adapter appears and pairs |
| 1 | AudioReach topology from linux-firmware-qcom | [archiso-aarch64-sp11 #46](https://github.com/dwhinham/archiso-aarch64-sp11/issues/46) upstream integration announced; verify local package contents | Audit topology/firmware files; remove duplicate custom package only if confirmed; keep internal speakers disabled until protection verified | External audio works, no amplifier fault |
| 1 | Sensor daemon stability | [omarchy-pkgs #3950](https://github.com/omacom/omarchy-pkgs/issues/3950) configuration/missing firmware issue closed; orientation not independently validated | Validate firmware and stable service first; rotation opt-in, separate KDE test | Stable daemon, no restart loop; rotation only after testing |
| 1 | Browser V4L2 decoding | [omarchy #21275](https://github.com/omacom/omarchy/issues/21275), [#22142](https://github.com/omacom/omarchy/issues/22142) | Compare installed browser build and decoder with driver; do not assume VA-API auto-detection | Hardware decoder confirmed by logs/tracing |
| 2 | OLED PSR crash correction | [omarchy-pkgs #5269](https://github.com/omacom/omarchy-pkgs/pull/5269) merged 2026-12-12, hardware-tested on X Elite OLED; [PSR enable #20477](https://github.com/omacom/omarchy/pull/20477) merged 2026-11-30 | Include both PSR fixes in compatible kernel; default PSR off until verified, especially USB-C monitor + Type Cover close/open | No hard resets across repeated panel cycles |
| 2 | USB-C DisplayPort audio DTB | [omarchy-pkgs #4166](https://github.com/omacom/omarchy-pkgs/pull/4166) merged 2026-11-30; earlier physical OLED test | Rebuild matching Denali OLED DTB; verify firmware/UCM | Audio on monitor without breaking speakers |
| 2 | Hardware Iris video decoding | [omarchy-pkgs #3104](https://github.com/omacom/omarchy-pkgs/pull/3104) OLED hardware validation; [#2950](https://github.com/omacom/omarchy-pkgs/pull/2950) and [#2951](https://github.com/omacom/omarchy-pkgs/pull/2951) have experimental parts | Match Iris kernel patches + DTB + qcvss8380.mbn + optional userspace VA-API; version pin | Actual decoding and no regression |
| 2 | Flex Keyboard + touch resume | [omarchy-pkgs #4165](https://github.com/omacom/omarchy-pkgs/pull/4165), [#4186](https://github.com/omacom/omarchy-pkgs/pull/4186), [#4203](https://github.com/omacom/omarchy-pkgs/pull/4203) merged 2026-11-30; hardware proof varies | Selectively rebuild against pinned test kernel | Attached/detached and sleep cycles work |
| 2 | Snapdragon idle/power | [omarchy-pkgs #3689](https://github.com/omacom/omarchy-pkgs/pull/3689) merged; measured on other Snapdragon device | Patch only if driver present; record idle watts and awake state | No new drain or hangs |
| 2 | Wi-Fi stability safeguard | [omarchy #22484](https://github.com/omacom/omarchy/issues/22484) Surface Wi-Fi stall reported, root cause unresolved | Benchmark sustained traffic and repeated suspend; don't make test kernel default | No silent stalls |
| 2 | Firmware and boot image safeguards | [archiso-aarch64-sp11 #43](https://github.com/dwhinham/archiso-aarch64-sp11/issues/43) confirmed root/boot entry error fix; [omarchy-pkgs #5821](https://github.com/omacom/omarchy-pkgs/issues/5821) root NVMe initramfs omission reported | Validate crypt params, correct UUID/root, explicit target-specific modules, separate UKI | LUKS password visible, NVMe/root mounts |
| 2 | Display eDP refresh mode | [omarchy-pkgs #4947](https://github.com/omacom/omarchy-pkgs/issues/4947) reported black screen on ThinkPad, not Surface | Don't enable unverified refresh patches by default | Display reliably wakes and brightens |
| 2 | Suspend and battery | [archiso-aarch64-sp11 #47](https://github.com/dwhinham/archiso-aarch64-sp11/issues/47) elevated drain report; [omarchy-pkgs #4435](https://github.com/omacom/omarchy-pkgs/issues/4435) charging status regression | Record overnight drain, charging W, UPpower mismatch; no speculative fixes | Measured acceptable drain and correct boot |
| 3 | Surface camera path | Surface support packages and PipeWire camera interface; no fully verified user OLED end-to-end results | Test firmware/libcamera/PipeWire app path; avoid assuming raw /dev/video nodes are camera outputs | Front/rear with image captured |
| 3 | Device-specific speaker safety | [omarchy #18383](https://github.com/omacom/omarchy/issues/18383) right amp repeated faults reported; partial protection patches present | Keep muted until UCM/limiter/amp safety separately confirmed | No WSA884x faults; safe levels |
| 3 | Rotation | [omarchy-pkgs #3950](https://github.com/omacom/omarchy-pkgs/issues/3950) sensor problem; earlier KDE rotation attempt caused boot loop | Firmware, ADSP, iio-sensor-proxy then manual test session; never auto-start in first rollout | No login loop or bad orientation |
| 3 | GPU WebGPU / VA | [omarchy #21438](https://github.com/omacom/omarchy/pull/21438) tested on other Snapdragon | Optional app-level experiment, not system flag | Stable app and no display regression |
| Hold | USB4 router | [archiso-aarch64-sp11 #51](https://github.com/dwhinham/archiso-aarch64-sp11/issues/51) physical SP11 test hard-reset | Do not enable | Upstream and OLED verified |
| Hold | Pluton TPM boot unlock | [archiso-aarch64-sp11 #49](https://github.com/dwhinham/archiso-aarch64-sp11/issues/49) differs from generic Qualcomm TPM | Keep passphrase-based LUKS | Reviewed native Pluton implementation |
| Hold | Secure Boot signing | [omarchy-pkgs #4959](https://github.com/omacom/omarchy-pkgs/issues/4959) exact version deps broke upgrades | Keep optional, do not enroll keys / touch BitLocker | Full signed chain proven on Surface |
| Hold | FastRPC/NPU intensive workloads | [omarchy-pkgs #5823](https://github.com/omacom/omarchy-pkgs/issues/5823) reported DMA leak | Disable experimental sustained NPU loads until patch audited | No memory leaks under stress |
| Hold | Device-specific thermal changes | [omarchy-pkgs #5819](https://github.com/omacom/omarchy-pkgs/issues/5819) ThinkPad thermal shutdown reported | Audit, do not copy other device's trips | Surface thermal stress without shutdown |
| Optional | Extra Linux boot storage | [omarchy-iso #653](https://github.com/omacom/omarchy-iso/pull/653), [omarchy #21250](https://github.com/omacom/omarchy/pull/21250) proposed XBOOTLDR | Only with separate user-approved filesystem/partition plan; not automatic | Working Windows + both Linux entries |

## Release-blocking checks

1. Exact model is X Elite **OLED** with matching compatible DTB; do not trust identical CHIDs between OLED and LCD. See [community installer #1](https://github.com/turbineBMW/omarchy-surface-pro-11-installer/issues/1).
2. The working kernel + modules + UKI remain present, and Windows Boot Manager is preserved.
3. Read-only audit records actual EFI layout and free space; no partition operation or ESP overwrite; protect at least 64 MiB free, or refuse.
4. If LUKS is present, preserve keyslots and copied parameters, verify early display/keyboard and storage drivers in the **test** initramfs.
5. Build against pinned tested source, *not* rolling latest; record SHA-256 hashes and kernel/DTB/firmware provenance.
6. Recovery tested physically using the original boot entry before promoting experimental kernel.
7. No unreviewed speaker, rotation, PSR, USB4, TPM, power governor or Secure Boot changes.
8. User must explicitly authorize any ESP write and kernel default change after a dry run.
9. Do not claim Arch KDE hardware validation based solely on Hyprland tests or different Snapdragon devices.
10. Keep the changes in a review branch until user approval; no automatic deployment to the Surface.

## Key upstream resources

- [Owner's current Arch ISO](https://github.com/jgabriel3030/surface-pro11-oled-arch)
- [Community Arch ISO](https://github.com/dwhinham/archiso-aarch64-sp11)
- [Omarchy kernel package and patches](https://github.com/omacom/omarchy-pkgs/tree/master/pkgbuilds/linux-omarchy-aarch64)
- [Omarchy Surface support packages](https://github.com/omacom/omarchy-pkgs/tree/master/pkgbuilds/microsoft-surface-pro-11-support)
- [Omarchy Snapdragon ISO](https://github.com/omacom/omarchy-iso)
- [Community Surface Omarchy installer](https://github.com/turbineBMW/omarchy-surface-pro-11-installer)

## Change-request template

**Before:** baseline info and target files, verified upstream commit, exact DTB match, expected risks, storage budget, original boot entry.

**Plan:** smallest change first; staged build, checksum, one-time test, independent rollback.

**After:** observed physical results, failures and what was reverted, approvals required, next eligible upgrade.
