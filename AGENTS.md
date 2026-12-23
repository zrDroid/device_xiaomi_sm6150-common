# AGENTS.md — zrDroid sweet

## Scope and authority

This is the canonical project policy and progress checklist for Redmi Note 10 Pro / sweet (SM7150, SM6150 platform family), crDroid 17 / Android 17, downstream Linux 4.14. It applies to:

- `zrDroid/device_xiaomi_sm6150-common` — `seventeen`
- `zrDroid/device_xiaomi_sweet` — `seventeen`
- `zrDroid/android_kernel_xiaomi_sm6150` — `seventeen-qpr2` and sweet development branches derived from it
- Sweet-specific integration of the selected hardware, vendor and manifest sources.

Do not extend this project's changes to other SM6150 devices, land, marvel, or other kernels/ROMs without explicit authorization. Preserve shared paths for other devices where applicable; scope sweet-specific policy appropriately. Read this file and all applicable local AGENTS.md before planning, investigating, implementing or reviewing. Resolve conflicts with the owner, and report missing or inaccessible instructions. Do not apply unrelated project rules or assume upstream rules govern these forks.

## Engineering rules

- Priority: **Stability → Correctness → Performance → Features**. KISS.
- Use evidence from the actual selected source revisions and effective configuration. Fix root causes, not symptoms. Distinguish confirmed findings, hypotheses and untested behavior.
- Preserve working hardware paths, interfaces, security policy and existing data compatibility. Keep changes small, coherent and maintainable; avoid unrelated refactors, speculative tuning, unnecessary dependencies, broad backports or duplicated work.
- No fake interfaces, dummy services, blanket SELinux permissions, permissive mode, suppressed failures or version overrides as substitutes for functionality. Keep OTA kernel VINTF validation; do not introduce new compatibility waivers.
- Do not reopen settled architectural decisions unless new concrete evidence shows a blocker. Prefer targeted implementation and proportionate verification over repeated preliminary analyses or test matrices.
- Use separate, reviewable commits and PRs for coherent changes. Record upstream provenance and dependent changes. Do not merge, rewrite history, launch ROM builds, flash or modify device state without owner authorization. An authorized test build does not imply hardware validation. No redundant CI workflows or preflight gates.
- Keep the selected PixelOS hardware/vendor stack coherent. Audio, camera, fingerprint, face unlock, Dolby and proprietary firmware are not interchangeable individual blobs. Preserve functional HALs; change only for a demonstrated reason.

## Binding baseline and target

- Architecture choice: variant 1, our PixelOS-based Device/Common/Hardware/Vendor stack with a modified PixelOS kernel. Kernel upstream baseline: PixelOS-Devices/android_kernel_xiaomi_sm6150, `seventeen-qpr2`, exact ancestor `7ab51670a346c1ef226e96d9a4b9a2a48c575fcf` (4.14.357-openela). Keep `af3cee191b55cc1961329057478539735f6f7ca9` as a regression comparison, not a second production base. Record the actual fork revision in the build manifest.
- Scheduler: PELT + existing model-based EAS + schedutil + Uclamp with explicit Android task profiles. Disable CASS, WALT, SchedTune and UCLAMP_ASSIST; audit residual kernel-side group-name/default policies and max-clamp filters for actual conflicts. No new boost experiments or blindly copied power hints. Check actual OPPs and energy tables, including the big-cluster 2.304 GHz discrepancy.
- Memory: Android LMKD with real global PSI, Memcg and swap accounting; exactly one active low-memory killer. Disable Simple LMK (including its minfree entry and QPR2 no-op PSI provider) in the same coherent transition that enables LMKD. Until then, preserve the existing Simple LMK start path; never enable real and stub PSI together. Keep QPR2 binder and memory-controller backports intact. Use memory protection only through justified Android configuration; no speculative budgets.
- Initial reclaim: classic LRU; no additional automatic Process Reclaim policy. MGLRU is deferred until the specific 4.14 backport is shown correct with active Memcg, including page/list lifetime and accounting. Do not make it an initial release requirement.
- ZRAM: LZ4, configurable size from userspace/product policy, no fixed kernel size override, deduplication or default writeback. Preserve existing swap functionality; do not invent tuning targets.
- Filesystems: retain LZ4 EROFS for immutable images, encrypted F2FS for /data. Prefer conservative new F2FS mount/GC/compression policy; retain support needed to read existing compressed files and preserve recovery and encryption compatibility. No forced data format.
- Keep QPR2 BPF/Binder/Memcg backports together; address only demonstrated missing BPF capabilities. Do not assume BPF version reporting proves verifier/JIT or runtime compatibility.

## Progress checklist — single source of truth

Maintain this checklist in this canonical file. Mark an item [x] only when its stated acceptance criterion is met, with a concise commit/PR or test-log reference. A draft or static review is not a merged implementation, and a successful build is not a hardware test. Record blockers or partial results next to the open item; do not check off unverified work. Update the checklist when completing a work item, not in a duplicate tracker. Completed items are not repeated absent a regression. The rules above remain binding even after the related task is checked off.

### Foundation

- [x] Select variant 1 and define target architecture (owner decision, 2026-12-14).
- [x] Select QPR2 upstream ancestor 7ab51670a346 (owner decision, 2026-12-14).
- [x] Create zrDroid kernel fork with seventeen-qpr2 at 7ab51670a346 (branch verified 2026-12-14).
- [x] Merge existing sweet fixes: Device #1 a915759; Common #1 3d42c39, #2 b9a5094, #3 5cee279 (2026-12-14).
- [ ] Switch sweet's kernel manifest to the verified zrDroid QPR2-derived branch/revision; confirm the selected source set and no conflicting paths.

### Phase 1 — Stability

- [ ] Port crDroid's POSIX alarmtimer argument correction (64a38d6) and RTC hierarchy correction (f3af11a) where applicable; preserve dependencies and record source/commit.
- [ ] Port applicable GT9896 Goodix reset/resume/IRQ/contact fixes (9289a35 series), with the necessary dependencies only.
- [ ] Resolve concrete sweet hardware deltas only when applicable: panel dimensions, fingerprint and charger variants (including LN8000 if required). Do not import unrelated hardware changes. Record an explicit disposition for each identified delta.
- [ ] Review the phase diff and obtain owner-approved build/device validation of the changed timer, resume and touch paths. Keep untested hardware variants identified separately.

### Phase 2 — Correctness: memory and filesystems

- [ ] Enable real PSI, Memcg and swap accounting; disable Simple LMK and its stub in a coherent kernel/Android change. Resolve cgroup/task-profile/init/LMKD dependencies, including obsolete stune, memcg and legacy LMK actions as appropriate to the final configuration; preserve any still-functional actions. Confirm effective config and absence of duplicate PSI/kill paths. Device logs (2026-12-23): empty PSI, no memory controller, 12 Simple LMK kills and `/proc/config.gz` matching `stock_defconfig`; paired memory transition prepared (kernel `d3344bcadf6d`), pending merged build and runtime/VINTF validation. Keep MGLRU off for this transition.
- [ ] Select classic LRU initially; keep MGLRU disabled. Remove or disable only unwanted automatic reclaim policy, not useful interfaces without cause.
- [ ] Remove ZRAM size override and disable deduplication/default writeback. Set LZ4 and one explicit userspace size policy; confirm swap setup.
- [ ] Retain EROFS and adopt conservative F2FS policy while preserving existing-data, encryption and recovery compatibility.
- [ ] Validate the effective memory stack on an authorized build/device: real PSI readings and poll/trigger events, LMKD decisions, Memcg/swap accounting, ZRAM size and ordinary memory pressure behavior. Confirm mount and recovery compatibility as relevant.

### Phase 3 — Scheduling

- [ ] Disable CASS and UCLAMP_ASSIST; retain PELT/EAS/schedutil/Uclamp. Establish explicit Android task profiles, check clamp-aware placement/frequency paths and remove conflicting legacy policy without altering unrelated hints.
- [ ] Reconcile actual sweet OPPs and DT energy costs using evidence; leave valid tables unchanged. Verify active scheduler path and clamps on an authorized device build.
- [ ] Check ordinary interactive behavior, suspend/resume and thermal operation for regressions; no speculative benchmark-driven tuning.

### Release integration

- [ ] Confirm the approved integrated build boots and existing core hardware remains functional (display/touch, audio, camera, fingerprint, calls/data/SMS, Wi-Fi/Bluetooth, charging and suspend as applicable); record results and any outstanding blockers.
- [ ] Check real Binder freeze support and Android-required BPF loading if not already established by normal build/runtime evidence; address only concrete incompatibilities. Keep OTA/VINTF validation enabled.
- [ ] Close the baseline roadmap when all required implementation and acceptance items are complete, with actual revision/build and evidence references. Deferred MGLRU is not a blocker.

### Deferred — not part of the initial baseline

- [ ] Consider MGLRU with Memcg only after stable baseline; assess the specific backport and adopt it only if justified. No automatic implementation.
