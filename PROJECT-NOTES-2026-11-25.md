# Project SunUEFI 项目理解笔记

> 整理日期：**2026-11-25**
> 整理依据：`main` 分支 `a623cfb21c`（2026-11-24 20:31），浅克隆后通读 `README.md`、`docs/status.md`、`docs/devel/architecture.md`、`docs/devel/uefi-core.md`、`docs/devel/repository-map.md`、`docs/devel/release.md`、`docs/user/known-issues.md`，并直接核对 `uefi/components/acpi/` 源码与 `config/piano-product.json`。
> 本文所有结论都标注了出处；凡是推断，明确写「推断」。

> **更正（2026-11-27）**：本文写于只读 `main` 快照的时候。`woa` 工作树的 `Dsdt.asl` 实际是 **587 行**，含 `UFS0`（`_HID "QCOM24A5"`）、`USB0/UFN0`、`GPU0`、`TLMM`、`GCC0`、`GCLK` 等。因此**第 6 章、第 12.3 节、第 15 章里「ACPI 缺外设」的相关结论对 `woa` 不成立，已作废**。准确结论见 `docs/devel/woa-windows-boot-hang-2026-11-25.md`。

---

## 1. 一句话定位

为**骁龙 8E（SM8750）**平台提供一套 EDK2 UEFI 固件，让安卓设备在不破坏原厂系统的前提下启动 Linux；Windows 是明确写进路线图的**下一个目标，但尚未启动**。

首台、也是目前唯一的验证设备：**小米平板 8 Pro**（代号 `piano`，型号 `25091RP04C`，SM8750P，16 GB）。

---

## 2. 要解决的真问题

小米的 ABL 有两条硬限制，直接把「刷个 Linux」堵死：

1. **Recovery 分区自带内核时，ABL 不加载 `pvmfw`** → 启动完整性校验失败
2. **直接替换 BOOT 分区内核** → HyperOS 起不来

### 合体 BOOT（项目的核心创新）

不去动原厂内核，而是**把入口跳转改向一个自己的小选择器**，选择器和 UEFI 核心接在原厂内核后面，由 ABL 一起载入内存。

```
XBL / ABL
  │  按 BOOT 分区的 kernel_size 整段加载「原厂内核 + SunUEFI」
  ▼
合体 BOOT 选择器（约 3 秒，音量键切换，短按电源确认，无操作沿用上次）
  ├─ 选 Android ──► 跳回原厂内核入口 ──► HyperOS
  └─ 选 UEFI ─────► EDK2 核心（PianoUEFI-product.img）
                      ├─► 常驻 USB Fastboot（SunUEFI-piano）
                      ├─► SimpleInit 图形菜单
                      └─► systemd-boot → UKI / 分离内核 → ext4 根 → 桌面
```

关键点：**选择页停留时不改动保存的路线**，音量键只是临时改选。默认路线在 Android 助手里保存。

> 出处：`docs/devel/architecture.md:7-36`、`README.md:27`、`README.md:38`

---

## 3. 存储布局：只加两个分区

| 分区 | 规格 | 内容 |
|---|---|---|
| `sunuefi_esp` | 512 MiB，FAT32，**4 KiB 逻辑扇区** | Linux 启动文件 |
| `sunuefi_root` | 容量自选，ext4 | Linux 根文件系统 |

**不动 Android 的任何分区**，Android 数据、Recovery、OTA 能力全部保留。

ESP 内布局：

```
sunuefi_esp/
├── EFI/
│   ├── BOOT/BOOTAA64.EFI
│   ├── systemd/systemd-bootaa64.efi
│   └── Linux/linux-<release>.efi    # UKI：内核 + initramfs + DTB + cmdline
└── loader/loader.conf
```

四个发行版共用同一份初装 ESP。发行版自己更新时通过标准钩子生成自己的 UKI，**不要求固定文件名**。

> 出处：`docs/devel/architecture.md:59-77`

---

## 4. 只维护一份固件

`artifacts/product/PianoUEFI-product.img` —— **一份镜像三处用**：

1. 合体 BOOT（装机）
2. `fastboot boot` 临时启动（不刷盘试用）
3. 安装器

项目明确不再按功能拆多套测试镜像。

> 出处：`docs/devel/uefi-core.md:3`、`README.md:31`、`README.md:67`

---

## 5. UEFI 核心：几个必须知道的硬点

### 5.1 ExitBootServices 安全退出（最关键的机制）

启动 Linux / 软重启 / 关机前，**按固定顺序**关硬件，再退出 Boot Services：

1. 关触屏 GPI 通道和事件环 → 确认串行引擎停止 → 释放 DMA 缓冲和 SMMU 域 → 恢复寄存器、引脚、时钟
2. 停 DWC3 端点传输 → 清空事件环 → 释放 USB DMA → 若在主机模式，先断开设备驱动、停并复位 xHCI
3. 完成 UFS 已排队传输 → 同步缓存 → 安全断开存储通道
4. 关物理按键和磁吸键盘输入协议 → 键盘 MCU 复位 → 恢复 L11B/L14B 的 RPMh 投票、引脚、SE6 寄存器 → 释放 QUP1 时钟 → 释放显示时钟

**任何一步无法确认外设已停止，固件保留可能仍被 DMA 使用的内存，拒绝继续。**

这条规则解释了很多「卡住」现象：宁可卡住，也不带风险交接。

> 出处：`docs/devel/uefi-core.md:37-50`

### 5.2 常驻 USB Fastboot

固件运行期间后台常驻，序列号固定 `SunUEFI-piano`，在菜单、设置、Shell 中都在线。

| 命令 | 作用 |
|---|---|
| `getvar product` | 返回 `piano-sunuefi` 即固件在运行 |
| `oem status` / `oem ramlog` | 导出内存诊断日志（最多 256 KiB） |
| `oem screenshot` | 读帧缓冲截图（24 位 BMP） |
| `fetch` | 只读读分区（产品每次最多 256 KiB） |
| `flash` / `erase` | 按 GPT 名称写入/清零指定分区 |
| `oem boot-stable` | 按固件启动顺序尝试已装系统 |
| `reboot` / `continue` | 保存设置 → 同步存储 → 安全退出 → 重启 |

产品 UFS 每条读写最多 1 MiB，分成至多 4 个 256 KiB DMA 段。

> 出处：`docs/devel/uefi-core.md:52-77`、`README.md:57`

### 5.3 NVRAM 变量持久化

硬件**没有 SPI Flash**，所以 UEFI 变量存在 `persist` 分区里：

```
persist/sunuefi/
├── simpleinit.uefi.cfg
├── nvram-a.bin
└── nvram-b.bin
```

写入用递增序号 + CRC32 + **两个交替副本**，刷新后独立读回比较。

**退出 Boot Services 后不再写 UFS**，NV 写入返回「不支持」。带认证属性的 Secure Boot 变量不走这个后端。

> 出处：`docs/devel/uefi-core.md:124-151`（原 `uefi-console.md` 段落）、`README.md:30`

### 5.4 内存处理

- 从**本次 ABL 传入的最终设备树**读取完整 RAM，结合 SMEM、原生固件区域、冷启动对象生成内存表
- `PianoProductMemoryApplyDtb()` 用带 CRC 和同次启动标识的早期采集结果，替换 Linux DTB 的 `/memory/reg`、DDR 容量/厂商/类型和 `/ddr-regions`
- **不按内存容量制作镜像**，也不在安装时改写 ESP —— 所以 12 GB / 16 GB 机型共用同一份固件

> 出处：`docs/devel/uefi-core.md:111-113`

### 5.5 启动项选择

按标准 `Boot####` 走：先消费一次性 `BootNext`，再按 `BootOrder` 尝试。SimpleInit 本身是普通启动项（通过固定固件卷 GUID 定位），没有用户排序时排首位。

- **Esc** = 本次启动选择（不改 `BootOrder`）
- **F12** = 进固件设置
- 运行系统引导程序前开 **5 分钟 UEFI watchdog**

> 出处：`docs/devel/uefi-core.md:87-109`

---

## 6. ACPI 现状 —— 这是 Windows 卡住的根因所在

> **本章作废**：以下只描述 `main`。`woa` 的 DSDT 是 587 行，已含 UFS/USB/GPU 等外设；空 DSDT 实验也未改变卡住现象。「缺外设」不是 `woa` 的卡点。

### 6.1 代码事实

`uefi/components/acpi/` 只有 5 个文件：

| 文件 | 内容 |
|---|---|
| `Fadt.aslc` | FADT |
| `Madt.aslc` | GICD `0x16000000`、GICR `0x16080000 + 0x40000*Uid`、GIC ITS `0x16040000`，GIC Version 3 |
| `Gtdt.aslc` | 架构计时器，GSIV 26/27/29/30 |
| `Dsdt.asl` | **仅 59 行** |
| `PianoAcpi.h` | OEM ID `SUNUEF`，Table ID `PIANO` |

**`Dsdt.asl` 里只有 8 个处理器设备**（`C000`–`C007`，`_HID` = `"ACPI0007"`），**没有任何外设节点** —— 没有 UFS、没有 USB、没有 PCI、没有 GPIO、没有 I2C。

> 核实方式：`grep -nE "Device\s*\(|Scope\s*\(" uefi/components/acpi/Dsdt.asl` 只返回 8 个 `Device (C00x)`

### 6.2 文档自己怎么说

`docs/devel/release.md:88-90` 原文：

> 正式固件通过标准 UEFI 接口发布 Piano 的处理器、中断控制器和架构计时器 ACPI 表。默认 Linux 启动仍使用完整板级设备树，**UFS、USB 等外设仍由设备树描述；这组表不提供基于 ACPI 的外设启动支持**。

### 6.3 为什么 Linux 能跑、Windows 不能

| | Linux | Windows |
|---|---|---|
| 硬件描述来源 | **设备树（DTB）**，完整板级描述 | **ACPI**（没有 DTB 这条路） |
| 当前 ACPI 够不够 | 够（ACPI 只是补充） | **不够**（缺全部外设） |
| 结果 | 桌面可用 | 卡在徽标后 |

**推断**：Windows 启动时靠 ACPI 枚举存储控制器，找不到 UFS 就挂载不了卷，于是停在徽标。这与 issue #27 的现象一致，也与 `release.md` 把「补齐 ACPI」列为 Windows 前置条件一致。

### 6.4 项目自己的 Windows 规划

`docs/devel/release.md:158-163`：

> ### Linux 主线工作完成后：ACPI 和 Windows
> 以同机 Mu 平台移植和原厂初始化记录为参考，**先补齐 ACPI 硬件描述及资源和电源管理**，再用 ARM64 WinPE 检查设备枚举、存储和显示，逐项补 Windows 驱动。先用临时启动验证，不改变 Android 和 Linux 的分区布局；Linux 仍沿用已验证的设备树启动，并单独做启动与休眠回归。

即：**Windows 路线尚未开始，ACPI 是第一步。**

---

## 7. 代码结构

### 7.1 顶层目录

| 目录 | 用途 | 能否直接改 |
|---|---|---|
| `uefi/` | EDK2 平台、产品核心、启动交接 | 是 |
| `linux/` | 内核配置、设备树、BSP、桌面和发行版配方 | 是 |
| `android/` | 引导助手模块（WebUI）+ Android 原生工具 | 是 |
| `patches/` | 对 Linux、固件、Gamescope 等上游的补丁 | 是 |
| `tools/` | 构建、打包、检查脚本（116 个 .py） | 是 |
| `config/` | 发布配置 | 是 |
| `upstream/` | 固定提交的上游源码（子模块） | **不要直接改**，改动走 `patches/` |
| `vendor/` | 板级输入文件（DTB、xbl-config、原厂 PE） | 输入，不手改 |
| `tests/` | 主机端测试 | 是 |
| `docs/` | 文档 | 是 |
| `build/`、`artifacts/` | 构建产物 | **不提交** |
| `uefi/platforms/pianoProductPkg/` | **脚本生成** | **绝对不要手改** |

### 7.2 `uefi/` 内部分工

```
uefi/core/          产品核心：board / boot / display / input / memory / native
                    / product / storage / usb / Protocol
uefi/components/    按功能拆的组件（19 个）：
                    acpi, board-identity, display-rail, ext4, guarded-read,
                    linux-loader, nv, os-boot, piano-boot, pogo-product,
                    product-handoff, product-pump, product-support, reset,
                    rtc, simple-init, smmu-independent, touch-product, usb-host
uefi/handoff/       前置选择器 bootselect / bootshim / early-memory
uefi/platforms/     pianoPkg（基础平台）、pianoProbePkg（诊断+产品基线）、y700Pkg
```

**改功能改 `uefi/core/` 和 `uefi/components/`。**

### 7.3 几个组件具体管什么

| 组件 | 职责 |
|---|---|
| `os-boot/` | 操作系统启动文件解析、内存租用、启动会话控制 |
| `linux-loader/` | Linux 内核与设备树装载 |
| `product-handoff/` | 固件交接、晚期内存验证、退出钩子 |
| `pogo-product/` | 官方磁吸键盘与触控板（QUP1 SE6 I²C、MCU 固件下载、标准输入协议） |
| `touch-product/` | 触屏（QUP1 SE2 SPI、触控固件下载、原始矩阵→触点、`AbsolutePointer`） |
| `usb-host/` | USB 主机模式（Type-C 状态、xHCI、DMA） |
| `simple-init/` | SimpleInit 菜单与图形渲染 |

> 出处：`docs/devel/uefi-core.md:134-151`

---

## 8. 构建

```sh
./build.sh sources   # 取固定版本上游源码
./build.sh check     # 主机检查
./build.sh uefi      # → artifacts/product/PianoUEFI-product.img
```

### 8.1 `./build.sh uefi` 的五步

1. `tools/firmware_workspace.py` → 在 `build/firmware-workspace/` 建独立副本（**不污染 `upstream/`**）
2. `tools/apply_firmware_patches.py` → 应用 `patches/firmware/series.json`
3. `prepare_product_handoff.py` / `prepare_product_pump.py` / `prepare_product_ui.py` / `prepare_nv_runtime_guard.py` / `build_simpleinit.sh` → 装运行时钩子、事件 pump、菜单、变量保护
4. `tools/prepare_product.py` → **以 `pianoProbePkg` 为基线**，组装 ProductCore INF / DSC / FDF 和 `uefi/components/`，生成 `pianoProductPkg`
5. `build_stage0.sh product` 编译 → `build_integrity.py` 校验 → `package_product.py` 打包

### 8.2 环境要求

- x86_64 或 ARM64 Linux + Docker
- **完整系统镜像**需要 ARM64 构建机 + 特权容器

### 8.3 无 Docker 的本机构建（个人经验）

可用 `SUNUEFI_TOOLCHAIN_ROOT=/usr` + 与 `containers/Dockerfile` 相同的 apt 包（clang / lld / llvm / nasm / acpica-tools / bison / flex / uuid-dev / device-tree-compiler / gettext / python3.14-venv）直接在系统上构建。

### 8.4 其它常用入口

```sh
./build.sh linux              # 内核
./build.sh module             # Android 引导助手模块
./build.sh module-package     # 模块打包
./build.sh rootfs             # 根文件系统
./build.sh package            # 打包
./build.sh install            # 装到平板（需显式调用）
```

`build.sh` 注释里有一句值得记住：**"Building never partitions or flashes a tablet. install is a separate explicit command."**

> 出处：`build.sh`、`docs/devel/repository-map.md:26-36`

---

## 9. 功能状态（`docs/status.md` 摘要）

### 9.1 已完成

显示（3200×2136 @120Hz，可切刷新率，十位输出）、GPU（Adreno，Vulkan/Turnip + OpenGL/Freedreno）、触屏（约 144 Hz）、官方键盘与触控板（含背光）、触控笔（Focus Pen Pro @120Hz 定位+压感）、四扬声器+麦克风、Wi-Fi、蓝牙（p81 板级 NVM）、前后相机+隐私灯、闪光灯（两路）、传感器+自动亮度、夜灯、电源（双电池/PD/小米快充/合盖/挂起唤醒）、USB 3（5 Gbit/s 网络）、外接存储（FAT32/exFAT/NTFS）、视频编解码（Iris + V4L2）、SteamOS/Proton/FEX、指纹、Y700 四代 UEFI 触屏

### 9.2 未完成

- 12-bit / FRC、色深选择
- 触控笔完整掌压、笔身滑动、应用快捷手势
- 红外发射（载波/包络/距离未测）
- **UEFI 阶段的触屏、官方键盘日常使用、USB Host**
- 360 Hz 触屏
- **Windows / WinPE ← 目标，未启动**

### 9.3 已知问题里值得单独记的

- **关机偶尔回到 Android，原因未查明**
- 不启用磁盘休眠/混合睡眠
- 部分 GTK 窗口连续缩放约 30 帧/秒
- 夜灯用通用 sRGB，不是原厂校准
- 触控笔在 144 Hz 下可能没有输入，**用笔请选 120 Hz**
- 早期镜像只带 FAT32，插 exFAT/NTFS 会报 `Filesystem type ... not configured in kernel`

> 出处：`docs/status.md`、`docs/user/known-issues.md`

---

## 10. 上游依赖

| 上游 | 用途 |
|---|---|
| [EDK2](https://github.com/tianocore/edk2) | UEFI 基础 |
| [Mu-Silicium](https://github.com/Project-Silicium/Mu-Silicium) | 高通设备 UEFI 基座（`8471e47f...`） |
| [simple-init](https://github.com/BigfootACA/simple-init) | 启动菜单（`3d66a6e7...`） |
| [linux-piano](https://github.com/blu-sharky/linux-piano) | 内核起点 |
| [debian-piano](https://github.com/blu-sharky/debian-piano) | Debian 根系统起点（`a75f8c5d...`） |
| [Mesa](https://mesa3d.org/) | 图形用户空间 |
| [mu_wide_platforms](https://github.com/sunflower2333/mu_wide_platforms) | **同机 UEFI 初始化、ACPI 和 Windows 引导适配的参考** |

版本全部固定在 `sources.lock.json` 和 `upstream/` 子模块里，`./build.sh sources` 精确检出。

---

## 11. 分支与当前进展（2026-11-25 查证）

| 分支 | HEAD | 时间 | 说明 |
|---|---|---|---|
| `main` | `a623cfb21c` | 2026-11-24 20:31 | 活跃主线 |
| `woa` | `70f4201fba` | 2026-11-22 19:25 | **Windows 实验分支，三天未动** |
| `codex/linux-7.4-rc3` | `c2c2bc2a98` | — | 内核升级实验 |

`main` 最近几条提交都是维护性质：CI 下载链接、Debian Mesa 构建、EFI 分区升级后旧内核入口、更新后只保留新版+一套回退内核、触屏熄屏黑屏修复、内核补丁署名规则。

**issue 状态**：
- `#3`（HyperOS 4.0.5 + BOE 卡「正在交接系统」）→ **已关闭**（2026-11-11）
- `#6`（12 GB 机型 board.dtb 内存布局）→ **已关闭**（2026-11-09）
- `#27`（woa 分支实机：Windows 徽标后停住，fastboot 命令通道失效，probe 未产出日志）→ **open，0 条评论**

---

## 12. Windows 路线：现状与卡点

### 12.1 已经做过的

`woa` 分支在 11-22 加了 ACPI 最小集（PR #25/#24），并补了文档 `docs(woa): 说明只读 EFI 变量下 Windows 如何重建启动文件`。

实机测试结果（issue #27）：

| 场景 | 现象 |
|---|---|
| 无 ACPI 的旧固件 | `bootmgfw.efi` 立刻报 `BLInitializeLibrary failed 0xc0000225` |
| 本固件 + 手拼 ESP/BCD 指向内置卷 | **Windows 徽标后停住**，20 分钟无变化；固件仍在 Boot Services，`oem status` / `oem ramlog` 正常响应 |
| 本固件 + `build.sh windows media` 的 probe 介质 | 徽标后同样停住，但**这次 fastboot 命令全部超时**，设备保持枚举 |
| probe 日志 | `SUNUEFI/WinPE/` 下仍只有 `probe.tag`，**没有 `drivers.log`，没有 `memory.txt`** |

### 12.2 已经排除的

- **BCD / 介质问题**：换成微软原版引导文件与配套 BCD 后现象一致
- **ACPI 表缺失**：从 `FVMAIN.Fv` 统计，`FACP=1 APIC=1 GTDT=1 CSRT=1 DSDT=7 IORT=8 SPCR=1 PPTT=1 FACS=6`，`MCFG=0`（与 release.md 的说明一致）
- **ACPI 表内容错**：GICD `0x16000000`、GICR `0x16080000`+`0x200000`、ITS `0x16040000` 全部与 `Resources/DTBs/piano.dtb` 对得上

### 12.3 剩下的缺口

> **本节作废**：`woa` 的 DSDT 已含 UFS/USB/GPU/TLMM 等外设，下面这段是 `main` 的情况。

**ACPI 只覆盖 CPU/中断/计时器，外设（UFS、USB、PCI、GPIO、I2C）完全缺失。**

Windows 没有设备树，只能靠 ACPI 枚举硬件。找不到 UFS 就没有存储，找不到 PCI 就没有 GPU —— 这足以解释「卡在徽标」。

**注意**：这是**已知的功能缺口**，不是 bug。项目文档明确把「补齐 ACPI 硬件描述」列为 Windows 的前置条件。

### 12.4 一个外部参考

`lenzhang/UniXNU-xiaomipad8pro`（2026-11-24）把 **macOS 27.3** 跑到了日常可用：GPU 合成、原生多点触控、键盘套、Wi-Fi、扬声器、USB-C 调试控制台都通了。

它走的是 `ABL → BootShim → Mu-Silicium UEFI（pianoPkg）→ UniXNU → DarwinBoot → XNU`，**和 SunUEFI 共用 Mu-Silicium + pianoPkg 基座**。

**推断**：它既然能让非 Linux 系统在 EL1 跑起来并驱动外设，说明这套 UEFI 基座的能力上限比当前 SunUEFI 的 ACPI 覆盖面更宽。它的驱动补法（尤其 ACPI 和存储路径）对 Windows 路线有参考价值。

---

## 13. 关键概念速查

| 术语 | 含义 |
|---|---|
| **合体 BOOT** | 原厂内核 + 选择器 + UEFI 打包进 BOOT 分区，ABL 一次载入 |
| **SUNUEFI-SPLITv1** | 重打包后的 BOOT 内部布局格式 |
| **RSTRv1** | 恢复目录，320 字节固定头，记录原始字节以便无损还原 |
| **NEXTv1** | 两个 4 KiB 请求页，带 CRC + 双页序号，用于持久启动选择 |
| **APPv1** | UEFI 应用载荷格式，有大小和 SHA 校验 |
| **PianoUEFI-product.img** | 唯一固件核心，29,122,560 字节左右 |
| **SimpleInit** | 定制图形菜单，3200×2136 下四倍字体 |
| **UKI** | 统一内核镜像：内核 + initramfs + DTB + cmdline 打包成一个 EFI 文件 |
| **pianoProbePkg** | 诊断平台，同时是产品固件组装的基线模板 |
| **pianoProductPkg** | 脚本生成的产品平台，**不提交、不手改** |

---

## 14. 踩过的坑（操作层面）

1. **`uefi/platforms/pianoProductPkg/` 是生成的** —— 手改会在下次构建被覆盖
2. **`upstream/` 是子模块** —— 改了会被 `./build.sh sources` 冲掉，改动必须走 `patches/`
3. **`./build.sh uefi` 不碰平板** —— 只有 `./build.sh install` 才会写设备
4. **boot_a 是 96 MiB（100,663,296 字节）** —— 重打包时原 GKI 后约 61 MiB 区域只有 5393 个非零字节，但**不能因为大多数是零就丢弃** header/签名/footer/填充
5. **selector 的 `memory_bytes` 和 `metadata_offset` 每次要从同一个 `selector.json` 取** —— 不能复用旧值
6. **输出必须是新文件**，工具不覆盖输入
7. **中途报错先检查现分区** —— 不能把 `PREPARED_NOT_WRITTEN` 当成已安装，也不能直接重启

---

## 15. 一句话记住这个项目

> 它不替换安卓，而是在安卓内核后面「搭一段路」，让同一台平板既能进 HyperOS，也能进 Linux。Linux 这条路已经走通；Windows 那条路的**路基（ACPI 外设描述）还没铺完**。

（更正：最后一句只适用于 `main`。`woa` 的 DSDT 已含 UFS/USB/GPU 等外设；Windows 仍卡在徽标，原因未定，见 `docs/devel/woa-windows-boot-hang-2026-11-25.md`。）

---

## 附：文档索引

| 想看什么 | 去哪 |
|---|---|
| 启动链全貌 | `docs/devel/architecture.md` |
| 固件核心实现 | `docs/devel/uefi-core.md` |
| 哪些文件能改 | `docs/devel/repository-map.md` |
| 各功能当前状态 | `docs/status.md` |
| 构建细节 | `docs/devel/building.md` |
| 已知问题 | `docs/user/known-issues.md` |
| 故障恢复 | `docs/user/recovery.md` |
| UEFI Fastboot 命令 | `docs/user/fastboot.md` |
| 合体 BOOT 重打包 | `docs/devel/boot/combined-boot.md` |
| Windows/ACPI 规划 | `docs/devel/release.md:158-163` |
| AI 协作规范 | `AGENTS.md` |
