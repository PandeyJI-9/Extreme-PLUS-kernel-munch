<div align="center">

# EXTREME++ Kernel · BMW Edition

**POCO F4 / Redmi K40S (`munch`) · Snapdragon 870 / SM8250-AC · Linux 4.19**

[![Build status](https://img.shields.io/github/actions/workflow/status/PandeyJI-9/Extreme-PLUS-kernel-munch/build.yml?branch=main&label=build)](https://github.com/PandeyJI-9/Extreme-PLUS-kernel-munch/actions)
[![Latest release](https://img.shields.io/github/v/release/PandeyJI-9/Extreme-PLUS-kernel-munch?label=release)](https://github.com/PandeyJI-9/Extreme-PLUS-kernel-munch/releases)
[![Telegram](https://img.shields.io/badge/Telegram-support-29b6f6)](https://t.me/Extremeplus_Support)

</div>

## Overview

EXTREME++ is a reproducible build and patch project for POCO F4 / Redmi K40S
(`munch`). It builds `Linux 4.19.325-cip135-st19` from the pinned
[AstideLabs SM8250 source](https://github.com/AstideLabs/android_kernel_xiaomi_sm8250)
and applies the device patches maintained in `patches/`.

This repository does **not** contain an independent full kernel tree. Source
provenance and applied patches are important parts of every build:

| Component | Source |
|---|---|
| Kernel base | AstideLabs, pinned pull request/commit in `.github/workflows/build.yml` |
| Device | POCO F4 / Redmi K40S, codename `munch` |
| SoC | Qualcomm Snapdragon 870, SM8250-AC / Kona v2.1 |
| Toolchain | ZyC-Clang 16.0.6 + LLD |
| Flash format | AnyKernel3 |

## Current status

The project is an experimental community kernel maintained as
`testing/stable-candidate` builds. CI success means the configured kernel and
packages compiled; it does not by itself prove compatibility with every ROM or
user configuration.

| Target | Build support | Maintainer status |
|---|---|---|
| Xiaomi HyperOS / MIUI-based ROM | HyperOS package | Build available; device/ROM validation required |
| AOSP / custom Android ROM | AOSP package | Build available; device/ROM validation required |
| Root with ReSukiSU/KowSU + SuSFS | Optional variant | Experimental |
| Root with KernelSU, no SuSFS | Optional variant | Experimental |
| No root / pure clean | Optional variant | Build available; device/ROM validation required |

Compatibility should be validated for the exact ROM build, bootloader version,
kernel variant, and installed modules before use.

## Features

- `extreme+` CPUfreq governor and a Gaming/Balanced/Battery in-kernel profile API
- Profile control through `/sys/kernel/extreme_profile` or `/sys/kernel/profile`
- CPU Prime/Gold cluster ceilings
- Adreno 650 OPP modifications while retaining `msm-adreno-tz`
- ZSTD ZRAM configuration with level-3 workspace support
- TCP BBR with FQ/FQ-CoDel packet pacing
- ReSukiSU/KowSU and optional SuSFS integration
- Xiaomi Millet Dual-ABI compatibility patch
- HyperOS and AOSP defconfig variants
- AnyKernel3 package generation for VAB/slot devices
- Hardware bypass, fast-charge, and thermal policy patches

## Profiles

| Profile | Prime CPU | Gold CPU | Intended use |
|---|---:|---:|---|
| `gaming` / `0` | 3187200 Hz | 2419200 Hz | Maximum configured ceiling |
| `balanced` / `1` | 2841600 Hz | 2246400 Hz | Lower ceiling for daily use |
| `battery` / `2` | 2420000 Hz | 1960000 Hz | Reduced ceiling for power saving |

The little CPU cluster retains the upstream stock OPP range.

```bash
echo gaming > /sys/kernel/profile
# or:
echo 1 > /sys/kernel/extreme_profile
```

Profile ceilings do not guarantee higher FPS or lower temperature. Results
depend on the ROM, workload, panel, thermal state, and hardware unit.

## Downloads

Download packages only from [GitHub Releases](https://github.com/PandeyJI-9/Extreme-PLUS-kernel-munch/releases).

- Flash the `HyperOS` ZIP on Xiaomi/HyperOS-based firmware.
- Flash the `AOSP` ZIP on AOSP/custom ROM firmware.
- Flash the matching `KowSU_SuSFS`, `KowSU_NoSuSFS`, or `NoRoot` variant.
- Verify SHA-256 values from `SHA256SUMS.txt` before flashing.
- Do not flash the raw `.img`/DTB archive as a normal AnyKernel3 package.

Telegram is support and announcement-only:
[@Extremeplus_Support](https://t.me/Extremeplus_Support). GitHub Issues are used
for reproducible bug reports and technical tracking.

## Installation

Create a backup of `boot`, `vendor_boot`, and the active slot. Download the
package and flash it in a custom recovery or a compatible kernel flasher.

The installer attempts to:

1. Write `Image` to the active boot slot.
2. Write the matching DTB to `vendor_boot`.
3. Preserve slot-device and A/B boot behavior.
4. Remove obsolete Extreme++ service scripts.

Boot with the wrong ROM package or incompatible DTB may cause boot failure.
Keep a known-good boot image available for recovery.

## Post-boot checks

```bash
uname -r

for policy in /sys/devices/system/cpu/cpufreq/policy*; do
    printf '%s: ' "${policy##*/}"
    cat "$policy/scaling_governor"
done

cat /sys/kernel/extreme_profile
cat /sys/block/zram0/comp_algorithm
cat /sys/class/kgsl/kgsl-3d0/gpu_available_frequencies
```

If a command or sysfs node is unavailable, stop and report the kernel release,
ROM build, package variant, and exact output in a GitHub Issue.

## Build provenance

The build workflow:

1. Fetches the pinned AstideLabs commit.
2. Copies patches and the build script into the kernel tree.
3. Builds separate HyperOS and AOSP configurations.
4. Generates AnyKernel3 ZIP variants.
5. Generates a SHA-256 manifest for release artifacts.

The `.github/workflows/build.yml` file is the source of truth for the base commit,
toolchain, target matrix, and release actions.

## Reproduce a build

```bash
# Review and run from a prepared checkout of AstideLabs' kernel source.
cp patches/* kernel/
cd kernel
./build_kernel.sh munch ksu_susfs both
```

Use the workflow for a complete reproducible build environment. Local builds
require `ZyC-Clang 16.0.6`, Android kernel build dependencies, and the pinned
AstideLabs checkout.

## Bug reports

Useful feedback is concise and reproducible. Posts with a kernel log and exact
ROM/build information are much more actionable than performance-only comments.

Include:

- Kernel `uname -r` output
- ROM name and exact build number
- Package name and root variant
- Boot/recovery logs or `dmesg`
- Exact reproduction steps
- Whether the stock kernel succeeds with the same ROM
- SHA-256 of the downloaded package

Use [GitHub Issues](https://github.com/PandeyJI-9/Extreme-PLUS-kernel-munch/issues)
for actionable reports.

## Security-sensitive behavior

SuSFS/root variants are provided for research and compatibility use. They do not
alter the repository's responsibility model and can affect banking apps,
Play Integrity, SELinux, anti-cheat, or warranty requirements. Do not misrepresent
root stealth or spoofing features as guaranteed security or bank-app compatibility.

## Credits

- AstideLabs — pinned SM8250 kernel source
- ReSukiSU / KowSU / SuSFS contributors
- osmosis / AnyKernel3
- FakeDreamer / re-noroi — public Adreno OPP work
- Google Android Common Kernel contributors

## License and disclaimer

Each third-party component retains its own license. Flashing custom software is
performed at the user's risk. Back up the device and keep a recovery path.
