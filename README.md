<p align="center">
  <img src="./assets/cover.png" alt="Companion-Core — 明天醒来，依然记得你。" width="100%" />
</p>

# Companion Core 桌面客户端发布仓

本仓库仅用于分发 **Companion Core 官方独立桌面客户端** 的正式安装包、校验清单与说明文档，**不包含闭源客户端源码**。

- 底层记忆引擎（AGPL-3.0 开源）：[20051111/companion-core](https://github.com/20051111/companion-core)
- 许可证与授权说明：[`EULA.md`](./EULA.md)（[English](./EULA.en.md)） · [`NOTICE-CORE.md`](./NOTICE-CORE.md)
- 更新记录：[`CHANGELOG.md`](./CHANGELOG.md)

## 下载与安装（Windows x64）

前往本仓库的 [**Releases 页面**](https://github.com/20051111/companion-core-releases/releases) 下载最新版本：

| 产物 | 说明 |
| :--- | :--- |
| `Companion Core_<版本>_x64-setup.exe` | 推荐，一键安装向导（当前用户目录，免管理员权限） |
| `Companion Core_<版本>_x64_en-US.msi` | Windows MSI 安装包 |
| `CompanionCore-<版本>-windows-x64-green.zip` | 绿色免安装版（解压后双击 `run_sidecar.bat` 启动） |
| `SHA256SUMS.txt` | 所有产物的 SHA256 校验清单 |

### 首次运行提示（未签名）

本软件当前**未购买商业代码签名证书**。Windows SmartScreen 弹出「Windows 已保护你的电脑」时，请先核对下方 SHA256 校验值，确认无误后点击 **「更多信息 → 仍要运行」**。

### 校验安装包完整性（PowerShell）

```powershell
Get-FileHash ".\Companion Core_0.3.1_x64-setup.exe" -Algorithm SHA256
```

对比输出哈希与 Release 附件中 `SHA256SUMS.txt` 的对应行是否完全一致。

## 重要说明

1. **自带 API Key（BYOK）**：本客户端不内置官方模型服务、不代付费；首次启动的 **4 步新手引导** 会带你完成对话 API 连接测试、记忆向量模型选择（本地轻量模型 / 远程 Embedding API）、角色创建（含 `SOUL.md` / `USER.md` 模板）以及可选陪伴习惯配置。
2. **本地数据目录**：所有对话、记忆、角色设定与 API Key 仅保存在本机 `%LOCALAPPDATA%\CompanionCore\`，安装目录保持只读；卸载软件不会自动删除你的数据。
3. **不包含模型权重**：安装包不含任何 Embedding 模型权重。选择本地向量模型时，将在首次对话时按需下载。

## 问题反馈

如遇安装、启动或使用问题，欢迎在本仓库提交 [Issue](https://github.com/20051111/companion-core-releases/issues)。提交前请注意**不要附带你的 API Key、登录令牌或个人隐私对话内容**。
