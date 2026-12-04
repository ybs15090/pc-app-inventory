<!-- software-count: 1 -->
# 目录 <!-- omit in toc -->

- [ NFC Tasks](#-nfc-tasks)
  - [软件简介](#软件简介)
  - [安装方法](#安装方法)
  - [与 NFC Tools 的分工](#与-nfc-tools-的分工)
  - [配置与权限](#配置与权限)
  - [使用方法](#使用方法)
  - [常见问题](#常见问题)
  - [官方文档与相关链接](#官方文档与相关链接)
    - [回到 automation 目录](#回到-automation-目录)

# <img src="../../../.media/webp/nfc-tasks.webp" width="60" height="60" alt="NFC Tasks 图标"> NFC Tasks

NFC Tasks 是 wakdev 出品的 Android NFC 任务执行端，与 [NFC Tools](NFC-Tools.md) 配对使用：任务由 NFC Tools 写入标签，手机贴近标签后由 NFC Tasks 负责执行。

> NFC Tasks **不能写入或编辑标签**，只能执行。只装它而不装 NFC Tools 时，无法创建任务；只装 NFC Tools 而不装它时，标签里的任务不会被执行。

资料核对日期：**2026-12-04**。验证范围：Google Play 商店页、wakdev 官网产品页与第三方镜像（APKPure）版本信息核对；未在本次文档整理中安装应用或实测标签触发。

## 安装方法

**方式一：Google Play（推荐）**

在 Google Play 搜索 **NFC Tasks**，确认开发者为 **wakdev**、包名为 `com.wakdev.nfctasks` 后安装。应用免费。

**方式二：官网入口**

打开 [wakdev 官网 NFC Tasks 页面](https://www.wakdev.com/en/apps/nfc-tasks.html)，通过页面上的下载按钮跳转至官方商店页面。

系统要求：**Android 5.0 及以上**，设备需具备 NFC 功能。核对时 APKPure 收录的最新版本为 **6.3**（2026-08 更新）；下载量 Google Play 显示 100 万次以上，官网标注 200 万次以上。

## 与 NFC Tools 的分工

| 角色 | 应用 | 职责 |
|---|---|---|
| 写入端 | NFC Tools / NFC Tools - Pro Edition | 读取标签、写入数据、把任务序列写入标签 |
| 执行端 | NFC Tasks | 贴标签后读取并执行标签中的任务 |

官方把执行功能拆成独立应用的原因是：执行任务所需的系统权限远多于单纯使用手机 NFC。这样主应用可以保持较轻的权限，而任何人安装 NFC Tasks 后都能执行他人写入的任务，包括仅在 Pro Edition 中提供的任务。

## 配置与权限

安装后先在应用内的配置页按需授权，主要设置项：

| 设置项 | 说明 |
|---|---|
| 权限 | 按要执行的任务类型逐项授予，缺少对应权限的动作会失败 |
| 安全 | 控制任务触发与敏感动作的限制方式 |
| 通知 | 执行任务时的提示行为 |
| 用户变量 | 保存任务中可复用的取值与配置 |

具体权限清单以 Google Play 安装页和系统弹出的授权请求为准。若任务在息屏或后台时不触发，检查系统的电池优化与自启动设置是否限制了 NFC Tasks。

## 使用方法

1. 先安装 [NFC Tools](NFC-Tools.md)，在「任务」页配置动作序列并写入 NFC 标签。
2. 安装 NFC Tasks，首次启动时按提示完成权限授予与安全设置。
3. 保持系统 NFC 开启，把手机贴近标签，NFC Tasks 会执行标签中记录的任务。
4. 想调整动作时回到 NFC Tools 重新写入标签，NFC Tasks 无需改动。

典型用法：床头标签一键静音并设定闹钟；门口标签开启 Wi-Fi 并调高亮度；桌面标签启动指定应用或播放列表。

## 常见问题

| 现象 | 排查或处理方法 |
|---|---|
| 贴标签只弹出读取提示，任务不执行 | 确认已安装 NFC Tasks；只在 NFC Tools 中写入任务而未装执行端时不会触发动作 |
| 任务执行到一半中断 | 逐项检查对应权限（蓝牙、勿扰、Wi-Fi、通知等）是否已授予；部分系统会拦截修改系统设置的权限 |
| 息屏后不再执行 | 关闭对 NFC Tasks 的电池优化限制，允许其后台运行 |
| 能否用它写卡或改任务 | 不能。写入与配置必须使用 NFC Tools 或 Pro Edition |
| 执行 Pro 版才有的任务是否需要付费 | 不需要。执行端装免费版 NFC Tasks 即可运行 Pro 版写入的任务 |

## 官方文档与相关链接

- [官网产品页](https://www.wakdev.com/en/apps/nfc-tasks.html)
- [Google Play：NFC Tasks](https://play.google.com/store/apps/details?id=com.wakdev.nfctasks)
- [NFC Tools 更新日志](http://release-notes.nfctools.wakdev.com)

---

### [回到 automation 目录](README.md)
