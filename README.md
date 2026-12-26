# SkyTune FPV · macOS（CloudyFpv优化整合）

macOS 原生离线 FPV 图传接收软件，**同时支持 MT7921AU 与 RTL8812BU 两种 USB 网卡**，整合 PLAY-RX 最新相关内核，全中文界面，集成信号分析器、视频内录、双链合并与可调模拟画面比例。

当前版本：**v0.11.5**（build 47）

---

## 核心特性

### 双网卡支持

| 网卡 | 芯片识别 | 接收内核 | 主要能力 |
| --- | --- | --- | --- |
| **MT7921AU** | `0E8D:7961` | BirriaSDR + libusb | 模拟图传 / HDZero、自动搜台、双链合并、暗部双边/时域降噪、AGC、IQ 录制与回放（开发者模式） |
| **RTL8812BU** | `0BDA:B812` | **PLAY-RX 最新 `wifi-sdr` / `devourer` 内核** + libusb | USB3 自动识别与 C2H 流卡滞自恢复、模拟 / HDZero 搜台、HDZero 全 20 频道、R 频道优先快速搜台、频道自动同步、双天线合并 |

- 插入网卡后自动识别设备类型并切换对应接收链路，无需手动配置内核。
- 针对两种网卡分别修复了红屏/偏色、暗部噪点、角度或遮挡导致变黑闪烁、BUSY `-4`、STATE `-12`、搜台 `-12` 等实机问题。

### 整合 PLAY-RX 最新相关内核

- RTL8812BU 路径完整整合 PLAY-RX `wifi-sdr` 与 `devourer` 接收内核，并做 macOS 原生移植与命名空间隔离，保证与 MT7921AU 链路互不冲突。
- HDZero 支持官方 20 个频道（R1–R8、L1–L8、E1、F1/F2/F4），不支持的频道自动灰化不可选；搜台优先扫描 R 频段，命中即停，兼顾速度和不漏台。
- 频道与频点双向同步，解决 R7 / F8 同频误跳问题；USB3 C2H 短时重同步可自动恢复并在界面降级提示，不中断使用。

### macOS 原生 + 中文界面

- SwiftUI / AppKit 原生构建，离线运行，无需联网、无需安装驱动扩展，依赖随 App 打包（libusb）。
- 全中文界面：主界面、开发者模式、设置页（接收机 / 画面 / 录制 / 开发者）、状态提示、错误解释均为中文。
- 主界面专注于一键接收与录制，REC 小按钮位于画面左上角；IQ、回放、虚拟发射等高级功能收进开发者模式。
- 右上角状态真实反映设备、链路（USB2/USB3）、锁定与错误状态；支持类似 PlayRX 的全屏按钮、窗口比例记忆与「大画面窗口」自动贴合。

### 集成信号分析器

- 独立分析器页面，支持 2.40–2.48 GHz 与 5 GHz 频段扫描。
- 实时显示相对电平频谱，识别模拟图传、HDZero、Wi-Fi、跳频与微波炉干扰等信号源，可直接点选「锁定」尝试接收。
- 修复 `-ffast-math` 导致的 `isnan` 判定异常，频谱数值更稳定。

### 内录功能（DVR）

- PlayRX 风格视频内录：AVFoundation H.264 片段化 MP4，实时直接从解码帧写入，支持码率/画质、最大容量与循环保留设置。
- 左上角 REC 按钮及 `R` 键一键启停，录制时长与码率实时显示；支持无信号继续录制选项。
- 一键保存当前帧截图，可自定义截图与视频保存目录。

### 双链合并功能

- 默认开启 **MRC 双链 / 双天线合并（chain 2）**，MT7921AU 与 RTL8812BU 均支持。
- 含时延对齐（lag）、相干门控、DC 去除与自动增益控制（AGC），在复杂角度、遮挡或多径环境下显著稳定画面、减少变黑与闪烁。
- 遥测区实时显示接收链、合并率、相干度、对齐偏移等诊断指标。

### 模拟画面比例可调

- 「设置 → 画面 → 模拟画面比例」可在 **4:3 / 16:9** 之间切换，仅作用于模拟图传。
- **HDZero 画面比例始终由图传回传信息自动确定**（`hdz::picture_aspect`，4:3 / 16:9），不受模拟比例设置影响。
- 提供「大画面窗口」选项：自动记住窗口尺寸与比例，并在下次打开时让中间图传画面尽量占满窗口；切换 4:3 / 16:9 或手动缩放窗口都会保存。

---

## 下载与安装

- `SkyTune-FPV-macOS-v0.11.5.dmg`：双击打开，将「SkyTune FPV.app」拖入「应用程序」即可。
- `SkyTune-FPV-macOS-v0.11.5.zip`：解压后直接运行「SkyTune FPV.app」。

> 若 macOS 提示「已损坏，无法打开」或来自身份不明开发者，可在终端执行：
> ```bash
> xattr -dr com.apple.quarantine "/Applications/SkyTune FPV.app"
> ```
> 然后右键 → 打开。

要求：macOS 13.0 及以上，Apple Silicon（arm64）。支持 MT7921AU 或 RTL8812BU USB 网卡（任选其一或同时接入）。

---

## 快捷键

| 按键 | 功能 |
| --- | --- |
| `空格` | 开始 / 停止接收（RTL8812BU 接收中按空格停止） |
| `S` | 自动搜台 / 扫频 |
| `R` | 开始 / 停止视频内录 |
| `F` | 切换全屏 |
| `Esc` | 停止接收 |
| `1`–`8` | 切换当前频段频道 |
| `I` / `O` / `D` / `L` | 开发者模式：IQ 录制 / 选 IQ 文件 / 演示源 / 实时源 |

---

## 日志位置

- 界面日志：`~/Library/Application Support/SkyTune-FPV-macOS/logs/skytune-ui.log`
- RTL 内核日志：`~/Library/Application Support/SkyTune-FPV-macOS/logs/skytune-rtl.log`

---

## 致谢与许可

本项目基于以下开源成果构建与整合：

- [m8n6/SkyTune-FPV](https://github.com/m8n6/SkyTune-FPV)
- [BirriaSDR](https://github.com/kevinkassimo/BirriaSDR)（MT7921AU 接收内核）
- [scerstt/PlayRX](https://github.com/scerstt/PlayRX)（RTL8812BU `wifi-sdr` / `devourer` 内核）

第三方开源许可与版权声明见 App 内 `Contents/Resources/` 下的 `LICENSE`、`NOTICE.md`、`LICENSE-BirriaSDR.txt`、`NOTICE-BirriaSDR.txt`、`LICENSES-BSD-3-Clause-Clear.txt`。

> CloudyFpv优化整合 · v0.11.5
