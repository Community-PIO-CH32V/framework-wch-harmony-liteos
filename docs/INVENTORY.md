# LiteOS: inventory

Each series is WCH's port from the chip's EVT package (`github.com/openwch/<chip>`) plus the
patches below. See `docs/MAINTAINING.md` for how this is kept up to date.

| Series | WCH release | Package | Upstream commit | Mirrors | Files | Patches |
|---|---|---|---|---|---|---|
| ch32l10x | **V1.2** | CH32L103EVT.ZIP | openwch/ch32l103 `264ec45` | `HarmonyOS/LiteOS_m/LiteOS` | 880 | 0 |
| ch32v10x | **V2.8** | CH32V103EVT.ZIP | openwch/ch32v103 `ff367d8` | `HarmonyOS/LiteOS_M_V103/LiteOS` | 880 | 0 |
| ch32v20x | **V2.2** | CH32V20xEVT.ZIP | openwch/ch32v20x `6209b6e` | `HarmonyOS/LiteOS_m/LiteOS` | 880 | 0 |
| ch32v30x | **V3.2** | CH32V307EVT.ZIP | openwch/ch32v307 `8b3699d` | `HarmonyOS/LiteOS_m/LiteOS` | 880 | 0 |
| ch32v4x7 | **V1.3** | CH32V407EVT.ZIP | openwch/ch32v407_ch32v467 `3229683` | `CPU/OS/HarmonyOS/LiteOS_m/LiteOS` | 880 | 1 |
| ch32x035 | **V1.7** | CH32X035EVT.ZIP | openwch/ch32x035 `62c1e62` | `HarmonyOS/LiteOS_m/LiteOS` | 880 | 0 |
| ch32x3x5 | **V1.1** | CH32X315EVT.ZIP | openwch/ch32x315 `1b288e0` | `CPU/OS/LiteOS_m/LiteOS` | 880 | 1 |
| ch585 | **V1.6** | CH585EVT.ZIP | openwch/ch585 `3ce6015` | `HarmonyOS/kernel_liteos_m` (without `arch/*`, `target_config.h`)<br>`HarmonyOS/kernel_liteos_m/arch` | 97 | 0 |

## Our changes

* **ch32v4x7** `0001-Do-not-depend-on-the-SDK-s-debug.h.patch`: Do not depend on the SDK's debug.h.
* **ch32x3x5** `0001-Do-not-depend-on-the-SDK-s-debug.h.patch`: Do not depend on the SDK's debug.h.
