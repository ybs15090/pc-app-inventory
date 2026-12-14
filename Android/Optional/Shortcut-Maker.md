<!-- software-count: 1 -->
# 目录 <!-- omit in toc -->

- [ Shortcut Maker](#-shortcut-maker)
  - [软件简介](#软件简介)
  - [安装方法](#安装方法)
  - [功能特点](#功能特点)
  - [使用方法](#使用方法)
  - [常见问题](#常见问题)
  - [官方文档与相关链接](#官方文档与相关链接)
    - [回到 Optional 目录](#回到-optional-目录)

# <img src="../../.media/webp/shortcut-maker.webp" width="60" height="60" alt="Shortcut Maker 图标"> Shortcut Maker

Shortcut Maker 是 Rushikesh Kamewar 开发的 Android 桌面快捷方式创建工具，可以把应用内的特定界面（Activity）、文件与文件夹、系统设置入口或网页单独做成桌面快捷方式，省去逐层点击菜单的步骤。

不需要 Root，也不需要更换桌面启动器。部分系统界面和应用内部 Activity 默认不对外导出，并非所有入口都能被读取或拉起；不同厂商桌面对于创建快捷方式的权限策略也存在差异。

资料核对日期：**2026-12-14**。验证范围：Google Play 商店描述及第三方应用信息站（APKPure、APK20、Uptodown）的版本与系统要求核对；未在本次文档整理中安装应用或实测。

## 安装方法

**方式一：Google Play（推荐）**

在 Google Play 搜索 **Shortcut Maker**，确认开发者为 **Rushikesh Kamewar**、包名为 `rk.android.app.shortcutmaker` 后安装。

**方式二：第三方应用商店**

APKPure、Uptodown 等站点也收录了安装包。该应用需要读取已安装应用列表等较多权限，建议优先通过 Google Play 安装和更新，不要从论坛、网盘获取来源不明的 APK。

系统要求：**Android 9 及以上**（核对时最新版本的要求，旧版本可能支持更低系统版本）。核对时 Google Play 下载量为 1000 万次以上，各镜像站收录的最新版本为 **5.0.7**（2026 年 4 月发布）。应用免费下载，含应用内购买。

## 功能特点

| 入口 | 用途 |
|---|---|
| 应用和活动 | 为已安装应用及其内部 Activity 创建快捷方式，可直接跳到扫一扫、付款码等特定界面 |
| 文件夹和文件 | 为内部存储中的文件和文件夹创建快捷方式 |
| 意图（Intents） | 配合默认应用，为 Android 系统 Intent 创建快捷方式 |
| 快速设置 | 创建用于快速切换系统设置的快捷方式 |
| 网站 | 为常用网站创建快捷方式，支持自动获取网站图标（favicon） |
| #Custom# | 从已安装应用中提取已有的快捷方式定义，并在创建前编辑 |
| 快捷方式定制 | 创建前预览；可自定义名称、图标（内置图标、本地图片、图标包等）、形状与背景颜色，支持收藏夹和历史记录 |

5.0 版本的更新说明还提到自适应 1×1 小部件、Material 3 界面、快捷方式延时与消息快捷方式等改进。

## 使用方法

1. 打开 Shortcut Maker，在首页选择要创建的类型（如 **应用和活动**）。
2. 选择目标应用，展开后选中具体的 Activity（例如某个功能页面）。
3. 在预览界面点击图标、名称区域，自定义显示的图标和文字。
4. 点击 **CREATE**（创建）按钮生成快捷方式。
5. 如果桌面没有出现图标，到系统设置中检查 Shortcut Maker 的「创建桌面快捷方式」权限是否允许。

创建后的快捷方式与普通应用图标一样，可以拖入文件夹或自定义排列，它只是指向目标界面的入口。

## 常见问题

| 现象 | 排查或处理方法 |
|---|---|
| 点击创建后桌面没有出现图标 | 部分厂商系统默认禁止应用创建桌面快捷方式，到应用信息或权限管理中允许该权限后重试；同时确认桌面剩余空间和图标布局未锁定 |
| 应用或功能列表不完整 | 应用需要读取已安装应用列表；被隐藏的系统应用或未导出（exported）的 Activity 可能不会出现在列表中 |
| 某些条目点击后无法打开 | 目标 Activity 可能需要额外权限或参数，或应用版本更新后 Activity 发生变化；可重新创建快捷方式，或改用该应用自身的桌面快捷方式功能 |
| 应用更新后快捷方式失效 | 应用升级可能改动内部 Activity 名称，删除旧快捷方式后重新选择并创建 |
| 需要更多图标或样式 | 图标可使用内置图标、本地图片或图标包，形状与背景颜色可在创建页调整；应用内购买项目以商店页面显示为准 |

## 官方文档与相关链接

- [Google Play：Shortcut Maker](https://play.google.com/store/apps/details?id=rk.android.app.shortcutmaker)
- [Uptodown：Shortcut Maker](https://shortcut-maker.cn.uptodown.com/)
- [APKPure：Shortcut Maker](https://apkpure.com/shortcut-maker/rk.android.app.shortcutmaker)

---

### [回到 Optional 目录](README.md)
