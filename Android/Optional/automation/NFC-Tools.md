<!-- software-count: 1 -->
# 目录 <!-- omit in toc -->

- [ NFC Tools](#-nfc-tools)
  - [软件简介](#软件简介)
  - [安装方法](#安装方法)
  - [免费版与 Pro Edition](#免费版与-pro-edition)
  - [功能特点](#功能特点)
  - [使用方法](#使用方法)
  - [常见问题](#常见问题)
  - [官方文档与相关链接](#官方文档与相关链接)
    - [回到 automation 目录](#回到-automation-目录)

# <img src="../../../.media/webp/nfc-tools.webp" width="60" height="60" alt="NFC Tools 图标"> NFC Tools

NFC Tools 是 wakdev 出品的 Android NFC 读写工具，用于读取 NFC 标签信息、向标签写入标准数据，并把一串自动化动作写成「任务」存进标签。写入任务后，需要配套应用 **NFC Tasks** 负责执行。

> 读写功能仅依赖手机自身的 NFC 硬件，不需要 Root；但手机必须有 NFC，且标签需为非接触式可写芯片。标签内的任务只能由 NFC Tasks 执行，NFC Tools 本身不执行任务。

资料核对日期：**2026-12-04**。验证范围：Google Play 商店页、wakdev 官网产品页与第三方镜像（APKPure）版本信息核对；未在本次文档整理中安装应用或实测读写。

## 安装方法

**方式一：Google Play（推荐）**

在 Google Play 搜索 **NFC Tools**，确认开发者为 **wakdev**、包名为 `com.wakdev.wdnfc` 后安装。

**方式二：官网入口**

打开 [wakdev 官网 NFC Tools 页面](https://www.wakdev.com/en/apps/nfc-tools.html)，通过页面上的下载按钮跳转至官方商店页面。

系统要求：**Android 5.0 及以上**，设备需具备 NFC 功能。核对时 APKPure 收录的最新版本为 **9.8**（2026 年 10 月更新），Google Play 显示下载量 1000 万次以上，官网标注 1600 万次以上。

> 不要从论坛、网盘或聊天群获取 APK。NFC Tools 会读取并改写标签内容，来源不明的安装包风险较高。

## 免费版与 Pro Edition

两者是**两个独立应用**，而非同一应用的内购解锁：

| 对比项 | NFC Tools（免费） | NFC Tools - Pro Edition |
|---|---|---|
| 价格 | 免费 | 3.99 USD，一次性购买 |
| 包名 | `com.wakdev.wdnfc` | `com.wakdev.nfctools.pro` |
| 广告 | 有 | 无 |
| 任务库 | 提供部分任务 | 解锁全部任务 |
| 读写基础功能 | 完整 | 完整 |

已经用 Pro 版写入标签的任务，在只装了免费版 NFC Tasks 的设备上同样可以执行，执行端不需要购买 Pro。

## 功能特点

| 页面 | 功能 |
|---|---|
| 读取 | 标签 UID、芯片型号（如 NTAG215、Mifare Ultralight）、NFC 标准、可用技术、容量、是否可写或已锁定，以及 NDEF 数据 |
| 写入 | 文本、网址、应用链接、邮件、电话、短信、联系人、地址与地理位置、Wi-Fi 与蓝牙配置 |
| 其他 | 复制/克隆标签内容、擦除、格式化、锁定、密码保护，以及向 NTAG / MIFARE 芯片发送高级命令 |
| 任务 | 200 多个动作：开关蓝牙、切换声音模式、调节亮度与音量、定时器与闹钟、写入日历、启动应用、发短信、TTS 朗读等，支持变量与条件 |

官方测试覆盖的芯片包括 NTAG 系列（203/213/215/216/413 DNA/424 DNA 等）、Mifare Ultralight 系列、ICODE SLI/SLIX、DESFire EV1–EV3、ST25 系列，以及 Mifare Classic、FeliCa 等。

## 使用方法

1. 在系统设置中开启 NFC，并在首次启动时允许应用使用 NFC。
2. 打开 **读取** 页，把手机 NFC 天线位置贴近标签，即可看到芯片型号、容量与已有数据。
3. 需要写入时切到 **写入** 页，选择记录类型填写内容，再把手机贴近标签完成写入；写入前确认标签容量足够且未被锁定。
4. 需要自动化时，切到 **任务** 页添加动作序列并写入标签，然后安装 [NFC Tasks](NFC-Tasks.md)，贴标签时由它执行这些动作。
5. 写入前建议先读取并备份标签原有数据，尤其是门禁卡、电梯卡等非标准卡片，多数加密扇区无法被普通读写操作复制。

## 常见问题

| 现象 | 排查或处理方法 |
|---|---|
| 贴标签无任何反应 | 确认系统 NFC 已开启；调整手机背面贴近位置，NFC 天线通常不在正中；避开金属表面和过厚手机壳 |
| 能读到但写入失败 | 标签容量不足、已锁定或为只读芯片；换用可写的 NTAG 系列标签重试 |
| 写入任务后贴标签不执行 | 任务需要 [NFC Tasks](NFC-Tasks.md) 执行；未安装或缺权限时标签只被读取，不会执行动作 |
| 想执行 Pro 版专属任务 | 写入端需要 Pro Edition，执行端装免费版 NFC Tasks 即可 |
| 复制门禁卡失败 | 加密卡片通常无法直接读取，NFC Tools 也不提供破解；此类操作涉及权限与合规问题，请先确认合法用途 |

## 官方文档与相关链接

- [官网产品页](https://www.wakdev.com/en/apps/nfc-tools.html)
- [Google Play：NFC Tools](https://play.google.com/store/apps/details?id=com.wakdev.wdnfc)
- [Google Play：NFC Tools - Pro Edition](https://play.google.com/store/apps/details?id=com.wakdev.nfctools.pro)
- [更新日志](http://release-notes.nfctools.wakdev.com)

---

### [回到 automation 目录](README.md)
