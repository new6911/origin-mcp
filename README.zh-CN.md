# origin-mcp

<p align="center">
  <a href="README.md">English</a> · <b>中文</b>
</p>

干净架构、期刊出版级的 **Origin / OriginPro (2026/2027) MCP 服务器**与 **Windows 内置单键切换桥接应用（`Origin MCP Bridge`）**，专为**原生 Windows（Win-to-Win）**与 **WSL-to-Windows（WSL-to-Win）** 环境下的确定性科研绘图而打造。

---

## 为什么采用 Clean-Room 12 工具架构？

让 AI Agent 直接编写原始 LabTalk 脚本，或调用上百个一一对应的薄封装接口来驱动 OriginPro，在科研绘图实践中往往会频繁踩到静默失效的坑：

- **跨平台路径与非 ASCII 文件名**：将 WSL POSIX 路径（`/home/<user>/...`）或中文文件名（`E:\数据\电输运.csv`）直接传给 `impASC` / `expGraph` 往往会静默失败或导致路径乱码。
- **静默数据损坏**：`impCSV` 可能把表头文本写入数据第 1 行；仅对单列执行 `wdelrows` 会导致 X 列与 Y 列错位；绘图后不做数据绑定回读校验，可能会静默绘制到缓存中的旧数据集。
- **多图层缩放与标签漂移**：在同一轮脚本往返中同时执行 `pfit2l` 与 `label` 放置，或混用 `-a` 与 `-n` 选项，会导致不同 Y 轴跨度的子图之间标签发生位置漂移。
- **难以区分的界面卡死**：Origin 内部弹出模态对话框时会无限期阻塞 COM/UI 线程，使暂停中的对话框从外部看起来就像死连接。
- **破坏性默认行为**：误覆盖 `.opju` 项目文件或破坏性地合并图形，会打断论文图表的迭代修改流程。

`origin-mcp` 用 **12 个基于 Pydantic v2 的强类型 MCP 工具**、**15 条前置 LabTalk 静态语法安全规则**、**强制操作后回读校验**以及**零依赖双线程 Windows 桥接服务**（将网络存活探测与 Origin UI 线程执行解耦），彻底替代对 LabTalk 的临场猜测。

---

## 架构设计

```text
+-------------------------------------------------------------------+
|  Windows or WSL / Linux AI Agent (Claude / Codex / Antigravity)   |
|   FastMCP stdio server (`origin-mcp`, 12 typed tools)             |
|   - protocol.py      : v1 4-byte length-prefixed JSON + auth      |
|   - paths.py         : Win-to-Win & WSL<->Win paths + staging     |
|   - labtalk.py       : unit/color converters + 15-rule guard      |
|   - bridge_client.py : TCP client + heartbeat UI-block detection  |
+---------------------------------+---------------------------------+
                                  | TCP 127.0.0.1:47631 (ephemeral fallback on WinError 10013)
                                  | 256-bit Bearer token (`bridge.json` handshake)
                                  v
+-------------------------------------------------------------------+
|  Windows Origin 2026/2027 Embedded Python (stdlib + originpro)    |
|   Single-toggle Origin App: "Origin MCP Bridge"                   |
|   - UX Indicator     : `[MCP Bridge: ON]` title + system tray icon|
|   - IO Thread        : framing, constant-time auth, instant       |
|                        `heartbeat` (never blocked by Origin UI)   |
|   - UI Thread Pump   : Win32 HWND_MESSAGE + 50 ms SetTimer        |
|                        watchdog + IsWindowEnabled modal-dialog    |
|                        guard + serialized `originpro` calls       |
|   - Log Capture      : in-memory `%Z` (`type.redirection = 2048`) |
+-------------------------------------------------------------------+
```

### 核心可靠性保障

- **Windows 桥接零第三方依赖**：`src/origin_mcp/bridge/` 完全基于 Origin 内置 Python 标准库与自带 `originpro` 模块运行，无需在 Origin 内部执行任何 `pip install`。
- **单图标切换的 Origin App 体验**：在 Origin 的 Apps Gallery 中只需点击一个 `Origin MCP Bridge` 图标即可切换开关；开启后 Origin 主窗口标题栏显示 `[MCP Bridge: ON]`，并在 Windows 系统托盘显示图标；启动过程无 `print()`，不会意外弹出 Script Window；若默认端口 `47631` 被 Hyper-V/WinNAT 保留（`WinError 10013`），自动回退到临时回环端口。
- **即时模态弹窗检测（`ORIGIN_UI_BLOCKED`）**：IO 线程即时响应 `heartbeat`，同时 UI 消息泵通过 `IsWindowEnabled(main_hwnd)` 与 `GetWindow(main_hwnd, GW_ENABLEDPOPUP)` 持续监测弹窗状态。一旦 UI RPC 超时，客户端立即探测 `heartbeat` 并返回明确的 `ORIGIN_UI_BLOCKED` 错误（附带模态弹窗标题与恢复建议），而非含糊的超时报错。
- **零漂移多图层标签定位**：`origin_place_labels` 将 `pfit2l margin:=tight` 隔离在独立的桥接往返中，在后续往返中采用两步 `label -s -n <name> <text>;` 创建标签（避免 `-a`/`-n` 冲突），把统一的物理偏移 `dy_mm` 换算到不同 Y 轴跨度的各子图中，并回读每个标签的 `.x`/`.y` 坐标，一旦检测到偏移立即抛出 `LABEL_DRIFT_DETECTED`。
- **强制数据绑定回读校验**：`origin_compose_figure` 锁定 `layer.unit = 4`（mm）与 `layer.fixed = 1`，按精确的 `<BookShortName>_<Col>` 绘图，并回读 `xof(%C)` 与 `%C`（首/中/尾采样点）；若发现绑定了旧数据集，立即抛出 `DATA_BINDING_MISMATCH`。
- **原子化跨平台暂存（Win-to-Win 与 WSL-to-Win）**：`origin_import_table`、`origin_render_preview` 与 `origin_export_figure` 自动识别原生 Windows（`win-to-win`）与 WSL（`wsl-to-win`），通过 `%TEMP%\origin-mcp-staging` 使用安全 ASCII 文件名暂存非 ASCII/超长路径文件，默认将预览图写入 Windows 的 `%TEMP%\origin-mcp-previews`（或 WSL 的 `/tmp/origin-mcp-previews`），并在 `finally` 中带 Windows 瞬时文件锁重试地完成清理。
- **默认非破坏性操作**：绝不自动保存或覆盖 `.opju`；`origin_merge_graphs` 默认 `keep_sources=True`；`origin_export_figure` 默认仅导出 PNG（`fmt="png"`，仅在显式指定 `fmt="pdf"` 时输出 PDF）。

---

## 12 个 MCP 工具

| # | 工具 | 用途 |
| --- | --- | --- |
| 1 | `origin_status` | 检查桥接连通性、Origin 版本、当前活动 `.opju`/窗口、UI 线程健康状态，或通过 `stop_bridge=True` 优雅停止桥接 |
| 2 | `origin_list_project` | 通过 `doc -e P`/`W` + `pe_path` 结构化列出所有图形与工作簿（包含物理毫米尺寸） |
| 3 | `origin_inspect_graph` | 深度回读图层（毫米几何尺寸、`fixed`、坐标轴/刻度）、已绘制数据集（首/中/尾采样）以及标签 |
| 4 | `origin_import_table` | 自动暂存 CSV/TXT/DAT 到 Windows Temp -> `pe_cd` -> `newbook` -> `impASC`（`options.Sparklines:=0`）-> 回读校验 -> 清理 |
| 5 | `origin_edit_worksheet` | 在保留原始列的前提下生成公式派生列，设置 Long Name/Units/Comments/列属性，以及跨所有列的整行删除 |
| 6 | `origin_compose_figure` | 声明式多图层物理尺寸（mm，`layer.fixed=1`）构图器，内置强制数据集绑定回读断言 |
| 7 | `origin_style_layers` | 声明式设置 `pt` 线宽、`#RRGGBB` 颜色、四边闭合框线、朝外刻度、显式浮点刻度长度，以及可选的角部次刻度检查 |
| 8 | `origin_place_labels` | 原子化三阶段防漂移标签放置（独立 `pfit2l` 往返、`dy_mm` 物理尺寸换算、强制回读漂移检查） |
| 9 | `origin_merge_graphs` | 非破坏性 `merge_graph`（默认 `keep_sources=True`、`+char(10)$+` 分隔符、网格排布） |
| 10 | `origin_render_preview` | 激活图形并导出 PNG 预览到本地路径（Windows 默认 `%TEMP%\origin-mcp-previews`），返回物理 mm/cm 与 PNG 像素尺寸用于视觉检查 |
| 11 | `origin_export_figure` | 按指定 DPI 导出期刊出版级 PNG（默认仅导出 PNG；支持显式导出 PDF），并校验输出尺寸 |
| 12 | `origin_run_labtalk` | 逃生舱工具，支持内存 `%Z`（`type.redirection = 2048`）日志捕获、15 条前置静态语法检查（默认 `allow_unsafe=False`）与 UI 阻塞检测 |

---

## 安装指南

`origin-mcp` 将**原生 Windows（Win-to-Win）**和 **WSL-to-Windows（WSL-to-Win）**均作为一等运行模式支持，并在启动时自动检测（`win-to-win` 或 `wsl-to-win`）。

### 1. 安装 `origin-mcp`

**原生 Windows（PowerShell / cmd.exe，Python 3.11+）：**

```powershell
uv tool install git+https://github.com/crack-time/origin-mcp
```

**WSL / Linux（Bash / zsh，Python 3.11+）：**

```bash
uv tool install git+https://github.com/crack-time/origin-mcp
```

**开发 / 可编辑安装（任一平台）：**

```bash
git clone https://github.com/crack-time/origin-mcp.git /path/to/origin-mcp
cd /path/to/origin-mcp
uv sync --dev
```

### 2. 安装 Windows Origin 内置桥接 App

在 **Windows PowerShell**（自动检测 `%LOCALAPPDATA%\OriginLab\Apps`）或 **WSL**（自动检测 `/mnt/c/Users/<user>/AppData/Local/OriginLab/Apps`）中运行以下命令。该命令会生成 `Origin MCP Bridge` 单键切换 App、64x64 RGBA 图标和托盘 `.ico`，注册到 `OPXList.xml`，并在传入 `--replace` 时自动清理旧版双应用安装：

```bash
origin-mcp install-bridge --replace
```

*（如果是在开发目录中运行且未通过 `uv tool install` 全局安装，请在命令前加上 `uv run`。）*

### 3. 在 Origin 2026/2027 中开关桥接服务

1. 重启 Origin（或刷新 Apps Gallery），使 **Origin MCP Bridge** 出现在应用栏中。
2. 点击 Apps Gallery 中的 **Origin MCP Bridge** 切换为**开启（ON）**：
   - Origin 主窗口标题栏会附加 `[MCP Bridge: ON]`。
   - Windows 系统托盘会出现图标并显示当前监听的回环端口。
3. 再次点击 **Origin MCP Bridge**（或运行 `origin-mcp status --stop`），即可在关闭 Origin 前干净地**关闭（OFF）**桥接服务。

### 4. 配置 MCP 客户端

在你的 MCP 客户端配置中将 `origin-mcp` 添加为 stdio MCP 服务器（例如 Claude Code、Codex、Antigravity 或任意兼容 MCP 的客户端）：

**原生 Windows（`win-to-win`）：**

```json
{
  "mcpServers": {
    "origin": {
      "command": "origin-mcp",
      "args": ["serve"]
    }
  }
}
```

如果你的 Windows MCP 客户端启动时环境变量 `PATH` 中未包含 `%USERPROFILE%\.local\bin`，请填写可执行文件的完整路径：

```json
{
  "mcpServers": {
    "origin": {
      "command": "C:\\Users\\<user>\\.local\\bin\\origin-mcp.exe",
      "args": ["serve"]
    }
  }
}
```

**WSL-to-Windows（`wsl-to-win`）：**

```json
{
  "mcpServers": {
    "origin": {
      "command": "/home/<user>/.local/bin/origin-mcp",
      "args": ["serve"]
    }
  }
}
```

或者在任意平台通过 `uv` 直接调用本地开发检出目录：

```json
{
  "mcpServers": {
    "origin": {
      "command": "uv",
      "args": ["run", "--directory", "/path/to/origin-mcp", "origin-mcp", "serve"]
    }
  }
}
```

---

## 诊断与实机验证

```bash
# 检查 runtime_mode (win-to-win / wsl-to-win)、路径探测、Apps 目录、握手文件与实时桥接健康状态
origin-mcp doctor

# 查询运行中的 Origin 版本、当前活动窗口与 UI 线程状态
origin-mcp status

# 远程优雅停止 Origin 桥接服务
origin-mcp status --stop
```

### 环境变量（可选覆盖项）

| 变量 | 用途 |
| --- | --- |
| `ORIGIN_MCP_BRIDGE_HANDSHAKE` | 显式指定 `bridge.json` 握手文件路径 |
| `ORIGIN_MCP_BRIDGE_PORT` | 首选 Windows 回环端口（默认：`47631`） |
| `ORIGIN_MCP_TEMP_DIR` | 用于暂存与默认握手的 Windows Temp 目录（若 Windows 账户名包含非 ASCII 字符如 `C:\Users\张三` 且未启用 8.3 短路径，可设置为如 `C:\OriginMCPTemp`；可通过 `origin-mcp doctor` 中的 `windows_temp_ascii_safe` 字段验证） |
| `ORIGIN_MCP_PREVIEW_DIR` | `origin_render_preview` 默认使用的 PNG 预览缓存目录 |
| `ORIGIN_MCP_APPS_DIR` | `install-bridge` 目标 OriginLab `Apps` 目录 |
| `ORIGIN_MCP_WIN_USER` | Windows 用户名覆盖项（主要用于 WSL 下从 `/mnt/c/Users` 自动探测） |

---

## 开发与测试

```bash
# 离线单元测试与回环 Mock Bridge 测试（默认跳过实时 Origin 端到端测试）
uv run pytest -v

# 严格类型检查
uv run mypy --strict src tests

# 代码检查与格式校验
uv run ruff check src tests
uv run ruff format --check src tests

# Origin 2026/2027 实机端到端测试（需启动 Origin 并开启桥接服务）
uv run pytest tests/e2e_origin_live.py --run-live-origin
```

---

## 许可证

MIT — 详见 [LICENSE](LICENSE)。
