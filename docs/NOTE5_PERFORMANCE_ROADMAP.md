# Note 5 Performance and Battery Roadmap

Target: Samsung Galaxy Note 5 SM-N920C (nobleltedv), Exynos 7420, ARM64 Linux 3.10.108.

Base branch: `bakasu-sm-n920c`
Work branch: `perf-battery-v1`

## Compatibility invariants

- Preserve the existing Exynos 7420 board support and nobleltedv device tree.
- Preserve BakaSU v4.2.0-rc3 integration and its manual-hook configuration.
- Keep SELinux enforcing support and the existing thermal protection paths.
- Do not import scheduler, cpufreq, cpuidle, memory-management, or thermal code from newer kernel generations without an explicit 3.10 backport and device-specific review.
- Keep every change isolated and revertible; do not combine unrelated tuning changes.

## Baseline configuration audit

The current `exynos7420-noblelte_defconfig` already enables:
- HMP scheduling with little CPUs 0-3 and big CPUs 4-7.
- Interactive CPU frequency governor as the default.
- Exynos 7420 multi-cluster CPU frequency driver.
- Exynos CPU idle driver and menu/ladder idle governors.
- zRAM and zsmalloc.
- Exynos thermal management with step-wise thermal governor.

The configuration also enables several diagnostic/debug options, including scheduler statistics/debugging and PM/sleep debugging. These are audit candidates, not automatic removal candidates: confirm runtime use and build dependencies before changing them.

## Implementation sequence

### Phase 0 — Reproducible baseline
1. Record the exact source commit, toolchain, build workflow, defconfig hash, image/ZIP hashes, and BakaSU status.
2. Build the untouched baseline on this work branch.
3. Capture idle, screen-on, suspend, thermal, CPU frequency, memory pressure, zRAM, and battery-drain observations on the same ROM and battery condition.
4. Keep a known-good boot image and recovery path available before device testing.

### Phase 1 — Low-risk configuration and instrumentation
1. Review debug and tracing options; remove only proven production-only overhead in a separate config patch.
2. Verify zRAM algorithm, size, writeback, and runtime swappiness behavior before changing defaults.
3. Verify cpuidle residency and suspend blockers before touching idle states or wakeup paths.
4. Preserve current governor and HMP policy initially; collect traces before tuning thresholds.

### Phase 2 — CPU and scheduler
1. Audit interactive governor tunables and Exynos 7420 frequency tables/voltage constraints.
2. Measure little/big cluster migration, ramp-up latency, frequency residency, and thermal throttling.
3. Change one tunable or policy at a time; avoid raising maximum frequencies or voltage limits as a default.
4. Validate touch responsiveness, sustained load, idle drain, and thermal stability.

### Phase 3 — Memory and I/O
1. Measure reclaim stalls, LMK events, page faults, zRAM compression ratio, and swap activity.
2. Tune only parameters supported by observed pressure; avoid blindly increasing swappiness or LMK minfree.
3. Benchmark storage latency and scheduler behavior before changing I/O scheduler defaults.

### Phase 4 — Thermal, battery, and security
1. Audit Exynos TMU trips, cooling devices, and throttling behavior; never weaken thermal protection.
2. Trace suspend/resume and wakeup sources to identify drain.
3. Review applicable security fixes for this exact 3.10 vendor tree without destabilizing BakaSU or board support.

### Phase 5 — Validation and release
- Clean build and package verification.
- Boot, root, SELinux, Wi-Fi, cellular, camera, audio, sensors, fingerprint, charging, suspend/resume, and thermal tests.
- Repeatable idle and mixed-use battery comparisons against the baseline.
- Publish change list, known limitations, hashes, and rollback instructions.

## Acceptance criteria

A change is accepted only if it builds cleanly, boots on SM-N920C, preserves BakaSU and core hardware functions, does not weaken thermal safety, and demonstrates a repeatable improvement without a material regression in responsiveness, stability, or battery life.
