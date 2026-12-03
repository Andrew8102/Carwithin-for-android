<div align="center">

# CarWithin for Android

**安卓手机上的 CarPlay / 车联投屏 —— 项目地图与选型指南**

[![Platform: Android 10+](https://img.shields.io/badge/Android-10%2B-blue)](#) [![Status: 已归档](https://img.shields.io/badge/status-%E5%B7%B2%E5%BD%92%E6%A1%A3-gray)](#本仓库是什么) [![License: AGPL--3.0](https://img.shields.io/badge/license-AGPL--3.0-orange)](LICENSE)

</div>

> **本仓库已归档，不再开发。**
>
> 如果你是搜「安卓 CarPlay」点进来的：**你要找的成品不是这里**。
> 这个仓库是 2026-11-27 的一个实验分支，只跑通了「手机内预览」，从没在极核仪表上出过画。
> 真正能用的东西在下面这张表里 —— 先看选型，再去对应仓库。

[30 秒选型](#30-秒选型) · [两个主角](#两个主角) · [全景对比](#全景对比) · [它们差在哪](#它们差在哪) · [本仓库历史](#本仓库是什么) · [技术档案](#技术档案索引)

---

## 30 秒选型

先回答一个问题：**你要把画面送到哪块屏幕上？**

| 你的情况 | 用哪个 | 一句话理由 |
| --- | --- | --- |
| 我有 iPhone，就想在**手机上**用 CarPlay，不接车机 | [**CarWithin**](https://github.com/xmz28/CarWithin) | 唯一能在 iPhone 内部自建 CarPlay 会话的方案 |
| 我有 iPhone，车机是**安卓**（比亚迪等），想在中控用 CarPlay | [**DiPlay**](https://github.com/shihabal3amri/DiPlay) | 装进车机、冒充 CarPlay 接收端，USB / 无线都行 |
| 我用**安卓手机**，想把手机车联画面投到**摩托车 / 电动车仪表** | [**骑投 QITOU**](https://github.com/yuppiesnotzhuhao/QITOU) | 目前适配最全、最不需要折腾的安卓侧桥接 |
| 我用**小米手机**，车机只支持**无线 CarPlay** | [**mcarplay**](https://github.com/wangxso/mcarplay) | 让安卓手机扮演 iPhone，把 CarWith 塞进车机的 CarPlay 通道 |
| 我用 OPPO 系手机 + **九号**仪表，想要零转码低延迟 | [**CarNine**](https://github.com/xiaolu5hao/CarNine-Ninebot) | 冒充 CarLife 车机端，H.264 直通不转码 |
| 我想把 CarPlay 画面投到**浏览器 / 平板 / 电脑** | [**CarWithin**](https://github.com/xmz28/CarWithin) | iOS 侧的局域网多端输出，浏览器还能触控回传 |

> 一句话记住：**CarWithin 造「发送端」，DiPlay 造「接收端」，骑投 / mcarplay / CarNine 造「中间人」。**
>
> 位置不同，所以不能互相替代，但可以串起来用 —— 例如 mcarplay 的输出端直接接 DiPlay。

---

## 两个主角

### CarWithin —— 让 iPhone 自己跑 CarPlay

[github.com/xmz28/CarWithin](https://github.com/xmz28/CarWithin) · [carwithin.com.cn](https://www.carwithin.com.cn/) · AGPL-3.0 · 约 291 ⭐

**它做了什么别人没做的事**：用虚拟配件在 iPhone 内部建立一条完整的 CarPlay 会话，让手机同时当发送端和接收端。所以它**不需要车机、不需要转接盒、不需要越狱**，CarPlay 直接在手机上跑起来。

| 项目 | 说明 |
| --- | --- |
| iOS 版 | v1.0.7，iOS 16.0+ / arm64，IPA 需自行签名侧载 |
| 输出方式 | 本机全屏 / 画中画、**局域网浏览器**（支持触控回传）、无线 CarLife 车机、AirPlay（实验）、多款摩托仪表 |
| 已出画设备 | 九号 5 寸（约 500–600 ms 感知延迟）、台铃 4.3 寸 TL-DASH-V2、极核 AE4 MAX2+ 6.2 寸、九号 4.3 寸（1.0.7 新增蓝牙配对与自动唤醒） |
| **Android 版** | **1.0.0**（2026-11 首发），Android 8.0+，走手机自带 CarLife 车联组件投屏；已在 OPPO Car+ 与九号 KZ110 五寸仪表验证 |
| 门槛 | iOS 侧用私有接口，系统升级后可能要重新验证；IPA 需自签 |

**它的价值**：把「显示设备」从原厂车机扩展到了任意一块屏幕。对已经有 CarPlay 的车意义不大，对老车机、安卓大屏、电动车仪表意义很大。

**它的短板**：iOS 侧门槛在签名；安卓版才刚发布，适配面还窄（一台 OPPO、一台九号五寸）。

---

### 骑投 QITOU —— 安卓手机的 CarLife → 仪表桥

[github.com/yuppiesnotzhuhao/QITOU](https://github.com/yuppiesnotzhuhao/QITOU) · AGPL-3.0-only · 当前 0.18.19 (83)

**它解决的是另一个问题**：安卓手机上没有 CarPlay，但有厂商车联（Car+ / CarWith / 荣耀车联 / Jovi InCar）。骑投把这些应用生成的 CarLife 画面接过来，在手机里预览、触控，再按仪表协议转发出去。

| 项目 | 说明 |
| --- | --- |
| 运行位置 | **安卓手机**（Android 10+） |
| 输入来源 | OPPO Car+、荣耀车联 + CarLife+、vivo/iQOO Jovi InCar、小米 CarWith + CarLife 组件 |
| 输出目标 | 通用 PXC（车机互联 / EasyConn）、凯越 450RR（亿联仪表）、九号 5 / 7 / 4.3 寸（实验性） |
| 已实车验证 | OPPO Find X8 Ultra + CFMOTO 450MT 完整链路；荣耀 Magic8 Pro Air 已验证输入/预览/触控/投送；小米 14 Ultra + CarWith 4.0.23 可显示桌面 |
| 不要什么 | **不需要 Root、Shizuku、无障碍、悬浮窗、Android Auto、CarPlay** |
| 额外能力 | **模拟输出**（不接仪表也能调画布比例/黑边/安全区）、**本地车联**（只在手机横屏用）、扫码 / P2P / 手动 Wi-Fi 三种配对、音乐与导航分轨音量、一键导出诊断 ZIP |

**它的价值**：这是目前**安卓侧最完整**的一条路。它不只做协议，还把「画布比例不对、仪表遮挡、导航播报压音乐、息屏断连」这些真问题都做进了设置里。

**它的短板**：九号全系仍是实验性（4.3 寸仍有「手机预览正常、仪表无画面」的反馈）；可用性依赖你手机上的车联应用版本，厂商一更新就可能变。

---

## 全景对比

| 项目 | 跑在哪 | 输入 | 输出到 | 需要 iPhone | 许可 | 状态 |
| --- | --- | --- | --- | --- | --- | --- |
| [**CarWithin**](https://github.com/xmz28/CarWithin) | iPhone（iOS 16+）/ 安卓 8+ | iOS：自建 CarPlay 会话<br>安卓：本机 CarLife 组件 | 本机屏幕、浏览器、平板/电脑、多款仪表 | 是（iOS 侧） | AGPL-3.0 | v1.0.7 / 安卓 1.0.0，持续更新 |
| [**骑投 QITOU**](https://github.com/yuppiesnotzhuhao/QITOU) | 安卓手机（10+） | 厂商车联应用的 CarLife 画面 | PXC 车机、凯越 450RR、九号 5/7/4.3 寸 | 否 | AGPL-3.0 | 0.18.19，PXC 已实车验证 |
| [**DiPlay**](https://github.com/shihabal3amri/DiPlay) | **安卓车机**（7.0+） | iPhone 原生无线 / 有线 CarPlay | 车机中控屏、BYD HUD | 是 | GPL-3.0 | 0.2.22 公开预览，14.4k ⭐ |
| [**mcarplay**](https://github.com/wangxso/mcarplay) | 小米手机（Android 12+） | 小米 CarWith + CarLife 组件 | 无线 CarPlay 车机、DiPlay 平板、WinPlay PC | 否 | MIT | v0.1.6，单车型验证 |
| [**CarNine**](https://github.com/xiaolu5hao/CarNine-Ninebot) | 安卓手机（ColorOS 14+） | OPPO/一加/realme 的 Car+ | 九号五寸 848×480@20 | 否 | Apache-2.0 | 1.0.0，单仪表验证 |
| 本仓库 | 安卓手机（10+） | OPPO Car+ 的 CarLife | 极核 6.2 寸（**从未成功**） | 否 | AGPL-3.0 | **已归档** |

> 表格里「已实车验证」一律指**作者自己那一台**，不代表你的车能用。选之前先看对应仓库的「已知限制」。

---

## 它们差在哪

不是功能多少的差别，而是**站在 CarPlay 链路的哪个位置**。

一条完整的 CarPlay 链路只有三个角色：

```
① 发送端（MD）        ② 传输              ③ 接收端（HU）
   iPhone 里的         USB / 无线           车机屏幕
   CarPlay 服务        AirPlay 协议
```

所有安卓项目，做的事都是**冒充其中某一个角色**：

```
CarWithin（iOS）   ① 冒充发送端：在 iPhone 内部自建 CarPlay 会话
                    └→ 所以不需要车机，输出到任意屏幕

DiPlay             ③ 冒充接收端：装进安卓车机，接受 iPhone 的无线 CarPlay
                    └→ 所以必须有一台 iPhone

mcarplay           ① 冒充发送端，但内容是假的：借 CarPlay 协议，装 CarWith 的画面
                    └→ 车机上显示的是 CarWith 桌面，不是 iOS 界面

骑投 / CarNine     ③ 冒充接收端，但收的不是 CarPlay，是 CarLife
                    └→ 安卓手机 ↔ 车联 App ↔ 回环端口 ↔ 仪表
```

由此推出三条实用结论：

1. **要 iPhone 才能用 CarPlay**，这是苹果的认证链决定的。安卓端所有「CarPlay」项目，要么是收 CarPlay（DiPlay），要么是借 CarPlay 的壳装自己的画面（mcarplay），要么根本不碰 CarPlay（骑投、CarNine 走的是 CarLife）。
2. **CarWithin 的独特性在于它不需要第二台设备**。它把发送端和接收端塞进同一台 iPhone，这是其他项目都没做的。
3. **骑投和 CarNine 是同一类，但成熟度差一个代际**。CarNine 只做九号五寸、只支持 OPPO 系、零转码、要手填 BLE 密钥；骑投做通用 PXC、多品牌车联、带画布适配和诊断包。想省事选骑投，想读协议选 CarNine（它的文档把 17 步握手写得很清楚）。

### 选之前先确认三件事

- **你的车机 / 仪表允许装 APK 吗？** DiPlay 要求车机可安装应用；骑投要求手机侧有可用的车联 App。
- **需不需要额外硬件或权限？** 骑投明确不要 root / Shizuku；mcarplay 在部分接收端要 Shizuku 或手填蓝牙地址；CarNine 要你从自己车上取 BLE 密钥。
- **有没有人真的出过画？** 只看「代码已实现」不算数。每个项目的 README 里都有一张真机表，先找它。

---

## 本仓库是什么

2026-11-27 的独立实验分支，目标是**把安卓手机画面投到极核 AE4 MAX2+ 6.2 寸仪表**。结论是没做成，仓库保留作技术档案。

**实测到了哪一步**（OPPO PKH110 / Android 17）：

| 环节 | 结果 |
| --- | --- |
| 冒充 CarLife 车机端，连上 Car+ 的 7 个回环端口 | ✅ 7/7 连通 |
| CarLife 2.0 握手（版本 → 挑战 → RSA → AES → 画布） | ✅ 全通，画布 848×480@25 |
| 收 H.264 帧 + 本机解码预览出画 | ✅ 稳定 8~18 FPS，累计 4967 帧 |
| 预览触控回传（TOUCH 9340） | ✅ 点画布中心命中 `423,239`，可切页起播 |
| **推到极核仪表出画** | ❌ **一次都没成功**，卡在「不经过极核 App 怎么连上仪表」 |
| 录屏路线（MediaProjection → 极核 PXC） | ❌ 未验证 |

最值钱的一条经验：**Car+ 必须先冷启动**。如果它已在后台跑过，重连后虚拟显示里永远停在「OPPO 智行」启动页 —— 帧一直有，画面永远不动。`am force-stop com.oplus.ocar` 是唯一解，普通 App 没权限做这件事。

**为什么归档**：上游 CarWithin 已发布 [Android 1.0.0](https://github.com/xmz28/CarWithin/releases/tag/android-v1.0.0)，覆盖了本仓库的全部内容（同机 CarLife、预览、触控、全屏），并在真机验证过。继续维护这个分支没有意义。

---

## 技术档案索引

代码不再更新，但协议取证的部分仍有参考价值：

| 文档 | 内容 |
| --- | --- |
| [RETHINK.md](docs/RETHINK.md) | 推倒重来后的第一性原理分析：PXC 是拉流不是推流，六个断点从未取证 |
| [HANDOVER.md](docs/HANDOVER.md) | 换机器继续调试的交接文档：现状、从零到装包、现场 runbook |
| [ZEEHO-PROTOCOL.md](docs/ZEEHO-PROTOCOL.md) | 极核 6.2 寸 PXC/TCP 四端口协议摘录（10930 / 10922 / 10711 / 10710） |
| [ARCHITECTURE.md](docs/ARCHITECTURE.md) | 本项目的模块划分与数据流 |
| [ICCOA-STATUS.md](docs/ICCOA-STATUS.md) | 为什么 ICCOA CarLink 走不通（专有 `icar-sdk.dex`） |
| [TEST-PLAN.md](docs/TEST-PLAN.md) | 真机测试计划：要回传的日志、抓包与脱敏清单 |
| [ROADMAP.md](docs/ROADMAP.md) | 原定 M0–M5 里程碑与各自状态 |
| [RELEASE.md](docs/RELEASE.md) | GitHub Actions 构建与签名流程 |
| [LEGAL.md](docs/LEGAL.md) | AGPL-3.0 合规义务说明 |

协议来源与致谢：极核 PXC 协议移植自 [CarWithin](https://github.com/xmz28/CarWithin) 的 iOS 逆向实现；CarLife 七端口协议移植自 [CarNine](https://github.com/xiaolu5hao/CarNine-Ninebot)。**移植 ≠ 可用**，两者都需要真机取证。

---

## 许可证

**AGPL-3.0-only**。完整许可证见 [LICENSE](LICENSE)，第三方声明见 [NOTICE.md](NOTICE.md) 与 `third_party_licenses/`。

本项目移植了 CarWithin（AGPL-3.0）的极核协议实现，组合工程须按 AGPL-3.0 分发；CarNine（Apache-2.0）的声明单独保留。

本文档中提到的所有项目均为独立第三方作品，与苹果、小米、OPPO、vivo、华为、荣耀、比亚迪、极核、九号、百度及上述作者均无官方关联。CarPlay 是 Apple Inc. 的商标。刷机、改车、逆向均有风险，请停车后操作，风险自负。