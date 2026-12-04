# LovelyCarve HarmonyOS NEXT（原生鸿蒙）取证插件

插件 ID：`org.lovelycarve.harmonyos`（SDK 0.4，`v1.0.0`）

> 本仓库仅提供面向 **LovelyCarve** 的 Release `.lcpkg` 二进制插件包发布与使用说明，不包含源码。

## 下载与安装

请前往本仓库 **[Releases](../../releases)** 页面下载最新版本的
`org.lovelycarve.harmonyos-1.0.0-sdk0.4-windows-x64.lcpkg`。

### 安装方式

- **图形界面**：打开 LovelyCarve → **「设置 → 插件 → 安装 .lcpkg」**，选择下载的 `.lcpkg` 文件。
- **命令行**：
  ```bash
  lovelycarve-cli plugin install org.lovelycarve.harmonyos-1.0.0-windows-x64.lcpkg
  ```

## 核心能力

支持直接读取 **已解包目录 / 镜像挂载树** 以及 **原始 `.info.json` + `files/` 备份容器**（自动支持未加密
`encryptionType=0` 与双层 PBKDF2-HMAC-SHA256 + AES-256-GCM 加密 `encryptionType=2` 备份与嵌套 TAR 切片）。

| 分析器 | 名称 | 解析工件 |
| --- | --- | --- |
| `harmony_overview` | 系统与备份概览 | `.info.json` 设备/版本/模块/分身应用清单、`1120_sa.data` Wi-Fi、`1130_sa.data` 蓝牙、`1301_sa.data` 密钥元数据、`3203_sa.data` 通知策略、`settingsdata*.db`、`sim.db` |
| `harmony_comm` | 通信与社交取证 | `calls.db`/`calllog.db` 通话记录、`contacts.db`/`contacts_new.db`（含 `deleted_raw_contact` 与黑名单）、`sms_mms.db` 与 `softDeleteRdb/sms_mms.db` 软删短信差异恢复 + `mms_part`、`sim.db` |
| `harmony_pim` | 个人数据与图库 | `notepad.db` 备忘录（含分组/附件/HTML 正文摘要）、`calendardata.db` 日历与 `EventDeleteLog`、`media_library.db` 图库 + `PhotoAlbum` + `tab_analysis_ocr` 孤儿 OCR 恢复 |
| `harmony_apps` | 应用与快传/分身分析 | `FSend.db` 快传、`download_task.db` 下载任务、`sourceManager.db` 文件管理器、浏览器历史与搜索词、`.info.json` 模块清单、`sync_dispatch.db` / `UT.db` |

## 加密备份使用说明

- 在任务运行选项 `backup_password` 中填入鸿蒙备份密码，插件会在内部解密容器并提取全部记录。
- 也可先在检材界面使用「HarmonyOS NEXT 解锁备份」，再运行分析。

## 版本

| 版本 | 说明 |
| --- | --- |
| `v1.0.0-sdk0.4` | SDK 0.4 包格式：`plugin.json` 由 `lc-plugin-host.exe --describe` 生成，内置独立 SVG 图标 |
| `v1.0.0-mod` | 早期二开版（SDK 0.3，`plugin.toml`） |
| `v1.0.0` | 早期官方主项目版（SDK 0.3，`plugin.toml`） |

## 许可

AGPL-3.0-only，详见 [LICENSE](LICENSE)。