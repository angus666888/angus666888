# Angus

macOS Kernel Extensions, Native Drivers & Low-Level Systems.

专注于构建**独立、零依赖**的 macOS 原生内核驱动与底层系统工具——不依赖第三方注入框架，不破坏系统完整性，还原纯粹的原生硬件体验。

**Collaborator:** 顺路也可以看看朋友的主页 [Xelon233](https://github.com/Xelon233)

---

> [!IMPORTANT]
> **Wi-Fi 驱动迁移公告**：`MT7922AirLink` 已趋于完善并正式归档。后续 Wi-Fi 驱动开发已全面迁移至 **[Macos26Wifi-AirLink](https://github.com/angus666888/Macos26Wifi-AirLink)**，以持续扩展更多无线网卡芯片的原生兼容。

---

## Featured Projects

| Project | Category | Status | Description |
| :--- | :--- | :--- | :--- |
| **[Macos26Wifi-AirLink](https://github.com/angus666888/Macos26Wifi-AirLink)** | Networking | `开发中` | 面向 macOS 26 的多芯片原生 Wi-Fi 驱动项目，零依赖，支持原生 AirDrop，接替 `MT7922AirLink` 持续扩展更多芯片兼容性 |
| **[MT7922AirLink](https://github.com/angus666888/MT7922AirLink)** | Networking | `稳定 / 已归档` | MediaTek MT7922 原生 macOS Wi-Fi 驱动，零依赖，支持原生 AirDrop（传统与 QUIC 协议），功能已完善并归档 |
| **[RTLWireDriver](https://github.com/angus666888/RTLWireDriver)** | Networking | `可日用 / 更新中` | Realtek 百兆 / 千兆 / 2.5G / 5G PCIe 有线网卡驱动，零依赖，支持 ASPM L1 省电与 AppleVTD 安全 DMA |
| **[Bluetooth-guide](https://github.com/angus666888/Bluetooth-guide)** | Bluetooth | `稳定` | 各种独立蓝牙驱动，仿冒原生 `BCM_20703A1`，无需 Lilu 与 BlueToolFixup |
| **[OpenHDA-Universal](https://github.com/angus666888/OpenHDA-Universal)** | Audio | `稳定` | 面向 macOS 26 的单 KEXT 通用 `IOAudioFamily` 驱动，免配置自动路由，完整保留 SIP |
| **[OpenDolby](https://github.com/angus666888/OpenDolby)** | Audio / DSP | `稳定` | 配合 OpenHDA 使用的底层音效挂钩与原生 SwiftUI 均衡器控制套件 |
| **[HTPGSATADriver](https://github.com/angus666888/HTPGSATADriver)** | Storage | `已加载 / 稳定性未知` | 独立 macOS AHCI 热插拔 SATA/eSATA 驱动，支持 ASPM/ALPM 省电、端口电源控制与 `htpgsata` 命令行工具 |
| **[ElanI2C](https://github.com/angus666888/ElanI2C)** | Input | `稳定` | 虚拟 `AppleMultitouchDevice` 驱动，为 ELAN I2C 触控板提供原生 macOS 多点触控和压感 |
| **[PCIeASPMWakeFix](https://github.com/angus666888/PCIeASPMWakeFix)** | Power / PCIe | `稳定` | 独立 macOS 内核扩展，用于修复睡眠唤醒后的 PCIe ASPM 电源管理状态，保障设备省电与 CPU 低功耗驻留 |

---

## Technical Focus

- **Languages:** C, C++, Swift, Python, ASL (ACPI)
- **Systems:** macOS Kernel / IOKit, IOAudioFamily, OpenCore, Windows KMDF, Linux
- **Hardware:** Embedded Systems (STM32 / ESP32), PCIe & USB Driver Reverse Engineering

---

## Community

- **QQ 讨论交流群：** `708393964`
- 驱动反馈、日志提交与功能建议请优先在对应仓库提交 **Issues**。

---

## Sponsor

所有驱动均为业余时间独立维护。如果这些项目改善了你的使用体验，欢迎通过以下方式赞助支持，你的鼓励将直接用于测试硬件采购与后续版本适配。

宝宝肚肚打雷了，你能给我点个KFC吃吗？

<table>
  <tr>
    <td align="center">
      <img src="./assets/wechat1.png" width="200" alt="WeChat Pay" /><br />
      <sub><b>WeChat Pay / 微信支付</b></sub>
    </td>
    <td align="center">
      <img src="./assets/alipay1.png" width="200" alt="Alipay" /><br />
      <sub><b>Alipay / 支付宝</b></sub>
    </td>
  </tr>
</table>
