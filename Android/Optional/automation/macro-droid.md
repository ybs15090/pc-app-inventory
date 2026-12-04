<!-- software-count: 1 -->
# 目录 <!-- omit in toc -->
- [MacroDroid](#macrodroid)
  - [安装](#安装)
  - [核心概念](#核心概念)
  - [使用示例](#使用示例)
  - [NFC 自动化](#nfc-自动化)
  - [常见问题](#常见问题)
  - [相关链接](#相关链接)

# <img src="../../../.media/png/MacroDroid.png" width="60" height="60" alt="macrodroid logo"> MacroDroid

MacroDroid 是一款 Android 平台的自动化工具，允许用户创建自定义宏（Macro），在特定事件触发时自动执行指定操作。无需编程基础，通过可视化界面即可配置"如果 → 那么"逻辑。

> 免费版支持的宏数量有限且包含广告。大多数核心功能无需 root，但部分高级操作需要 root 权限。

## 安装

通过 Google Play 搜索 "MacroDroid" 安装，或从[官网](https://www.macrodroid.com/)下载 APK。

## 核心概念

| 概念 | 说明 |
|------|------|
| 触发器 | 启动宏的条件（时间、地点、电量、通知、按钮等） |
| 动作 | 触发后执行的操作（发短信、开关 Wi-Fi、启动应用等） |
| 约束 | 限制宏执行的条件（仅工作日、仅充电时等） |

## 使用示例

| 场景 | 配置 |
|------|------|
| 到家自动开 Wi-Fi | 触发器：连接指定基站 → 动作：开启 Wi-Fi |
| 低电量警告 | 触发器：电量 ≤ 15% → 动作：发送通知 |
| 自动静音 | 触发器：日历事件"会议" → 动作：切换静音模式 |

## NFC 自动化

MacroDroid 提供了以 NFC 标签作为宏开关的能力，但写入的是它自己的标识（`macrodroid://tag/标签名`），并非通用 NDEF 数据。

| 功能 | 位置 | 说明 |
|------|------|------|
| NFC 标签 | 触发器 | 扫描到指定标签时启动宏。标签需先由 MacroDroid 写入，名称最长 25 个字符 |
| NFC 开启/关闭 | 动作 | 提供开、关、切换三个选项；Android 不允许普通应用修改该设置，需 root 或 ADB 授权 |
| NFC 状态 | 约束 | 仅在 NFC 处于指定开关状态时执行宏 |

配置流程：

1. 新建宏，触发器选择「NFC 标签」，点 `Write New Tag` 输入标签名称，把空白标签贴近手机完成写入。
2. 标签已由 MacroDroid 写过时，选 `Existing MacroDroid Tag` 直接扫描绑定，不必重写。
3. 添加动作与约束，保存宏后贴标签验证；MacroDroid 不在前台时同样能触发。

开关 NFC 的动作需要系统级权限，未 root 的设备可用 ADB 一次性授权：

```bash
adb shell pm grant com.arlosoft.macrodroid android.permission.WRITE_SECURE_SETTINGS
```

> 写入会覆盖标签原有内容，只能使用可写 NDEF 标签。门禁卡、交通卡一般为只读或受保护，无法写入；即使可写，扫描时系统也可能要求选择打开哪个应用。

限制：该功能只识别 MacroDroid 写入的标识，不能读写文本、网址、Wi-Fi、联系人等标准标签内容，也无法查看 UID 与芯片信息。需要通用读写时使用 [NFC Tools](NFC-Tools.md)，执行端配合 [NFC Tasks](NFC-Tasks.md)。

功能与限制依据 [MacroDroid Wiki：Trigger: NFC Tag](https://wiki.macrodroid.com/wiki/index.php?title=Trigger:_NFC_Tag)、[Action: NFC Enable/Disable](https://wiki.macrodroid.com/wiki/index.php?title=Action:_NFC_Enable/Disable) 核对（2026-12-04），未在本机测试。

## 常见问题

### 贴标签提示「是否打开应用处理卡片」，需手动点击才执行（小米 / HyperOS）

属**系统层的标签分发提示**，不是 MacroDroid 故障。标签触发依赖系统发现 NDEF 标签后唤起应用；当系统没有唯一的默认处理者，或标签上残留其他应用写入的记录时，就会插入确认框。用 NFC Tools 写入的任务由 [NFC Tasks](NFC-Tasks.md) 直接接管，走的是另一条分发链，因此没有该提示。MacroDroid 论坛已有小米设备（HyperOS、Android 14）的同类报告。

按顺序排查：

1. 用 NFC Tools 的「其他 → 擦除 / 格式化」清空标签，再用 `Write New Tag` 重写，排除旧记录残留。
2. 临时停用其他会处理 NFC 的应用（NFC Tools、NFC Tasks、小米钱包、Google Wallet 等），只保留 MacroDroid 后重测。
3. 在弹窗中选择「打开」时留意是否有「始终」；也可在 设置 → 应用设置 → 默认应用设置 中把 NFC 标签处理指向 MacroDroid。
4. 检查 设置 → 连接与共享 → NFC 下是否有「NFC 标签」类提示开关，部分 MIUI / HyperOS 版本可单独关闭，路径与名称随版本变化。
5. 处理后仍弹窗时：接受一次点击；或用「UI 交互」动作配合无障碍权限自动点按（存在误触风险，不建议长期使用）；或改用 [NFC Tools](NFC-Tools.md) 写入任务、[NFC Tasks](NFC-Tasks.md) 执行。

判断方法：弹窗选「打开」后宏能正常执行，则只是多一次确认；若点了仍不执行、且每次都必须重新选择，则更可能是标签记录冲突或默认处理者未生效。

## 相关链接

- [MacroDroid 官网](https://www.macrodroid.com/)
- [MacroDroid Wiki](https://wiki.macrodroid.com/)

---

### [回到 automation 目录](README.md)
