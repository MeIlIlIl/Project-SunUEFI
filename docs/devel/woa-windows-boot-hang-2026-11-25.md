# Windows 徽标卡住排查记录（2026-11-25）

> 设备：Xiaomi Pad 8 Pro（piano，SM8750）。启动对象：`build.sh windows media` 生成的 WinPE 介质（703 MB `boot.wim`）。
> 本文只记录已验证事实和下一步判别方法；没有结论的地方明确标注。

## 1. 当前最重要的判断

**先分清卡在「winload 仍在 Boot Services 读文件」还是「ExitBootServices 之后的内核早期」，再谈改 ACPI。**

依据是 issue #27 已经出现的分裂现象：

| 启动介质 | 屏幕 | 固件 fastboot |
|---|---|---|
| 手拼 ESP/BCD，指向已安装 Windows（NTFS 卷） | 徽标卡住 | **仍响应** |
| `build.sh windows media` probe 介质（WIM） | 徽标卡住 | **全部超时，设备仍枚举** |

前者说明固件还在 Boot Services 中，卡点多半在 bootmgfw/winload 的 UEFI 文件读取；后者才可能是阻塞读或已退出。用 WIM 做唯一测试对象会把「固件读大文件」和「Windows 平台描述」两个变量混在一起。

**建议下一步**：改用已安装 Windows（`sunuefi_root` NTFS）作为启动对象，卡住时测 `fastboot -s SunUEFI-piano getvar product` / `oem status`：

- fastboot 应答 → 卡在 UEFI 读取，先查固件 Block I/O / FAT / NTFS 兼容性；
- fastboot 无应答 → 再查 ExitBootServices、内存表、ACPI 和交接。

这一步不需要改固件。

## 2. 保留的代码改动

- `patches/firmware/mu-silicium/8471e47/0002-enable-sm8750-windows-loader-errata.patch`
- `patches/firmware/series.json`（新增对应条目）

Pakala 平台启用 `HAS_ACTLR_EL1_UNIMPLEMENTED_ERRATA=1`、`HAS_AMCNTENSET0_EL0_UNIMPLEMENTED_ERRATA=1`，与 `ref/mu_wide_platforms/Platforms/PakalaPkg/Pakala.dsc` 对同 SoC 的设置一致。

已确认该库确实链入产品固件：`SiliciumPkg.dsc.inc` 在两个 errata 任一为 1 时给 BdsDxe 链 `KernelErrataPatcherLib`，构建产物的 `static_library_files.lst` 包含 `KernelErrataPatcherLib.lib` 与 `ErrataPatchesLib.lib`。

**实测未改变徽标卡住现象**，因此它不是当前卡点的充分修复。

## 3. 已核实/排除的事实

### 3.1 计时器与 PSCI

- `CNTFRQ_EL0 = 19,200,000`，在 Android 用户态用静态 aarch64 探针直读（`mrs cntfrq_el0`）。排除「频率为 0 导致 Windows 计时器校准挂死」。
- 设备树 `psci { method = "smc"; }`；FADT ARM Flags 为 PSCI compliant、Must-use-HVC=0，二者一致。
- 设备树 `arm,armv8-timer` 的 `clock-frequency = 0x124f800`（19.2 MHz），与 CNTFRQ 一致。

### 3.2 MADT / GTDT 与设备树对齐

- GICD `0x16000000`；GICR 起始 `0x16080000`，每核步长 `0x40000`；ITS `0x16040000`。
- 设备树 GIC：`redistributor-stride = 0x40000`，redistributor 区域总长 `0x200000`（8 核 × 0x40000）。MADT 的每核 GICR 地址与其一致。
- MADT GICD Version 字段为 4。
- GTDT：Secure EL1 GSIV 29、Non-Secure EL1 GSIV 30、Virtual GSIV 27、Non-Secure EL2 GSIV 26，对应设备树 PPI 13/14/11/10；flags 含 always-on。
- GTDT 表长 0x9C，尾部有 0x3C 零填充；`Platform Timer Count = 0`，不会按平台定时器子表解析。生成后的 `Tables/GTDT.bin` 校验和有效。

### 3.3 生成表校验和

`tools/firmware/pakala_acpi.py` 会对表重算校验和。实际生成的 `Tables/*.bin`：APIC/GTDT/FACP/PPTT/CSRT/DBG2/SPCR 校验和均有效。`pakala/*.aml` 里 FACP/GTDT 校验和为 0 是模板状态，不是安装到固件里的最终状态。

FADT 为 hardware-reduced=1、low-power-S0-idle=1。

### 3.4 PCIe 不是启动盘路径

Piano 设备树只有一个 DesignWare PCIe 主机（`pcie@1c00000`），ECAM `conf = 0x40100000`、1 MiB；下游只有 `cnss_pci0`（Wi-Fi）。启动存储是 UFS，不在 PCIe 上。

产品没有编入 MCFG 是**有意决定**，见 `tools/firmware/pakala_acpi.py` 注释：社区 MCFG 的七段 ECAM 不符合 Piano 的单主机 + iATU 配置窗口，且 DSDT 无 PCI root。因此「缺 MCFG」不是徽标卡住的直接原因。

### 3.5 与参考实现的 ACPI 差异

`ref/mu_wide_platforms` 对 Pakala/piano 的 ACPI 组合：

- 编入 MCFG；IORT 在 `Platforms/PakalaPkg/Include/ACPI.inc` 中注释不用；
- DSDT 用 `Device/xiaomi-piano/ACPI/DSDT.aml`（3988 字节，含 UFS0/URS0(USB0/UFN0)/SYSM/CPU，但**不含** TLMM/LID0/GCC0/GCLK/GPU0）。

本项目 `uefi/components/acpi/Dsdt.asl` 为 587 行分叉版，额外加入 TLMM/LID0/GCC0/GCLK/GPU0，并使用自写 `Iort.aslc`。

参考文档 `Documentation/SimpleGuide.md` 提到「Windows 启动卡住可试 `HAS_MLVM=TRUE`」，但该开关只在 `AndromedaPkg` 的内存图中使用，Pakala 未启用，不能直接套用到本机。

### 3.6 已试过的诊断及其局限

- **空 DSDT**：现象不变。但它连 `ACPI0007` 处理器设备也删除，不能当作参考最小 DSDT 的有效对照。
- **旁路交接**（`PianoProductBeforeExitBootServices` 直接返回成功）：现象不变。这只能说明交接不是唯一变量，**不能证明 winload 已调用 ExitBootServices**。
- **屏幕白条标记 ExitBootServices**：在 Windows 启动和已知重启路径都未观察到，判定为不可靠观测手段，不再使用。

### 3.7 交接机制（为什么屏幕/fastboot 会一起消失）

`PianoProductBeforeExitBootServices` 由原生 `CoreExitBootServices` 调用，经 `PianoLateHandoff` / `PianoProductOwnersRetire` 退役触屏、USB、UFS、键盘、显示；失败走 `FailStop` → `CpuDeadLoop`。显示或 USB 已退役时，`FailStop` 不再画错误页，也不保留 fastboot 诊断。这解释了「徽标定格 + fastboot 全死」可以是固件交接 fail-stop，也可以是内核早期挂死，二者单靠屏幕无法区分。

相关文件：

- `uefi/components/product-handoff/Mu_Basecore/MdePkg/Library/PianoProductExitLib/PianoProductExitLib.c`
- `uefi/components/product-handoff/PianoLateHandoff.c`
- `uefi/core/product/PianoProductCore.c`

## 4. 不建议再继续的方向

- 不要再靠屏幕色条/ framebuffer 标记判断退出路径，交接过程可能关闭显示时钟。
- 在分清「I/O 卡住」与「内核卡住」之前，不要继续调整 DSDT/ACPI 或交接代码，否则无法归因。

## 5. 后续可选路线

1. 按第 1 节用已安装 Windows 做判别实验，先定位阶段。
2. 若需要 Windows ACPI 基线，以 `ref/mu_wide_platforms` 的 Pakala/piano 组合为参照，逐项对齐或加回本项目设备。
3. 若进入内核早期调试，优先建立 UART（GENI UART `0xA9C000`、SPCR/DBG2 已存在）或 KDNET 等可靠通道。

## 6. 操作状态

- 本次所有临时诊断改动均已还原；保留的改动只有第 2 节的 errata 补丁与 `series.json`。
- 固件仅通过 `fastboot boot` 内存启动，未刷写任何分区。
- 为读取 `persist` 曾在 Android 将 SELinux 临时设为 Permissive；KernelSU 拒绝改回，重启后恢复 Enforcing。

## 7. 参考

- `PROJECT-NOTES-2026-11-25.md`
- `tools/firmware/pakala_acpi.py`
- `ref/mu_wide_platforms/Documentation/SimpleGuide.md`
- `ref/mu_wide_platforms/Documentation/DefinesGuidance.md`
- `ref/mu_wide_platforms/Platforms/PakalaPkg/Include/ACPI.inc`
