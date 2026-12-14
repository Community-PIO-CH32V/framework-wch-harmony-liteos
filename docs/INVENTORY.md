# LiteOS: inventory

Each series is WCH's port from the chip's EVT package (`github.com/openwch/<chip>`) plus the
patches below. See `docs/MAINTAINING.md` for how this is kept up to date.

| Series | WCH release | Package | Upstream commit | Mirrors | Files | Patches |
|---|---|---|---|---|---|---|
| ch32l10x | **V2.1** | CH32L103EVT.ZIP | openwch/ch32l103 `bcef80d` | `HarmonyOS/LiteOS_m/LiteOS` | 880 | 1 |
| ch32v10x | **V2.8** | CH32V103EVT.ZIP | openwch/ch32v103 `ff367d8` | `HarmonyOS/LiteOS_M_V103/LiteOS` | 880 | 0 |
| ch32v20x | **V2.5** | CH32V20xEVT.ZIP | openwch/ch32v20x `284c257` | `HarmonyOS/LiteOS_m/LiteOS` | 880 | 1 |
| ch32v30x | **V3.2** | CH32V307EVT.ZIP | openwch/ch32v307 `8b3699d` | `HarmonyOS/LiteOS_m/LiteOS` | 880 | 1 |
| ch32v4x7 | **V1.5** | CH32V407EVT.ZIP | openwch/ch32v407_ch32v467 `136144c` | `CPU/OS/HarmonyOS/LiteOS_m/LiteOS` | 880 | 2 |
| ch32x035 | **V2.2** | CH32X035EVT.ZIP | openwch/ch32x035 `63c94c3` | `HarmonyOS/LiteOS_m/LiteOS` | 880 | 1 |
| ch32x3x5 | **V1.2** | CH32X315EVT.ZIP | openwch/ch32x315 `9870dc5` | `CPU/OS/LiteOS_m/LiteOS` | 880 | 2 |
| ch585 | **V1.9** | CH585EVT.ZIP | openwch/ch585 `bd4cc37` | `HarmonyOS/kernel_liteos_m` (without `arch/*`, `target_config.h`)<br>`HarmonyOS/kernel_liteos_m/arch`<br>`HarmonyOS/Startup/Startup_CH585_LiteOS_m.S` | 95 | 0 |
| ch643 | **V2.2** | CH643EVT.ZIP | openwch/ch643 `6460fed` | `HarmonyOS/LiteOS_m/LiteOS` | 880 | 1 |
| ch58x | **V2.4** | CH583EVT.ZIP | openwch/ch583 `bd508ad` | `HarmonyOS/kernel_liteos_m` (without `arch/*`, `target_config.h`)<br>`HarmonyOS/kernel_liteos_m/arch`<br>`HarmonyOS/Startup/startup_CH583.S` | 98 | 0 |
| ch59x | **V1.9** | CH592EVT.ZIP | openwch/ch592 `d839fa1` | `HarmonyOS/kernel_liteos_m` (without `arch/*`, `target_config.h`)<br>`HarmonyOS/kernel_liteos_m/arch`<br>`HarmonyOS/Startup/Startup_CH592_LiteOS_m.S` | 98 | 0 |

## Updates

| Series | From | To | Notes |
|---|---|---|---|
| ch32l10x | V1.2 | V2.1 |  |
| ch32v20x | V2.2 | V2.5 |  |
| ch32v4x7 | V1.3 | V1.5 |  |
| ch32x035 | V1.7 | V2.2 |  |
| ch32x3x5 | V1.1 | V1.2 |  |
| ch585 | V1.6 | V1.9 |  |
| ch643 | – | V2.2 | new |
| ch58x | – | V2.4 | new |
| ch59x | – | V1.9 | new |

## Our changes

* **ch32v4x7** `0001-Do-not-depend-on-the-SDK-s-debug.h.patch`: Do not depend on the SDK's debug.h.
* **ch32x3x5** `0001-Do-not-depend-on-the-SDK-s-debug.h.patch`: Do not depend on the SDK's debug.h.
* **ch32l10x** `0001-Save-the-FPU-registers-when-the-compiler-targets-the.patch`: Save the FPU registers when the compiler targets the FPU (ARCH_RISCV_FPU from __riscv_flen).
* **ch32v20x** `0001-Save-the-FPU-registers-when-the-compiler-targets-the.patch`: Save the FPU registers when the compiler targets the FPU (ARCH_RISCV_FPU from __riscv_flen).
* **ch32v30x** `0001-Save-the-FPU-registers-when-the-compiler-targets-the.patch`: Save the FPU registers when the compiler targets the FPU (ARCH_RISCV_FPU from __riscv_flen).
* **ch32v4x7** `0002-Save-the-FPU-registers-when-the-compiler-targets-the.patch`: Save the FPU registers when the compiler targets the FPU (ARCH_RISCV_FPU from __riscv_flen).
* **ch32x035** `0001-Save-the-FPU-registers-when-the-compiler-targets-the.patch`: Save the FPU registers when the compiler targets the FPU (ARCH_RISCV_FPU from __riscv_flen).
* **ch32x3x5** `0002-Save-the-FPU-registers-when-the-compiler-targets-the.patch`: Save the FPU registers when the compiler targets the FPU (ARCH_RISCV_FPU from __riscv_flen).
* **ch643** `0001-Save-the-FPU-registers-when-the-compiler-targets-the.patch`: Save the FPU registers when the compiler targets the FPU (ARCH_RISCV_FPU from __riscv_flen).
