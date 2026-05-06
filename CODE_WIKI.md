# Virtuoso-Bridge-Lite Code Wiki

> 版本: 0.1.0 | Python ≥ 3.9 | License: MIT

---

## 目录

1. [项目概述](#1-项目概述)
2. [整体架构](#2-整体架构)
3. [目录结构](#3-目录结构)
4. [核心模块详解](#4-核心模块详解)
   - 4.1 [数据模型层 (models)](#41-数据模型层-models)
   - 4.2 [传输层 (transport)](#42-传输层-transport)
   - 4.3 [Virtuoso 桥接层 (virtuoso)](#43-virtuoso-桥接层-virtuoso)
   - 4.4 [Spectre 仿真层 (spectre)](#44-spectre-仿真层-spectre)
   - 4.5 [CLI 入口 (cli)](#45-cli-入口-cli)
5. [核心机制：RAMIC Bridge IPC](#5-核心机制ramic-bridge-ipc)
6. [关键类与函数索引](#6-关键类与函数索引)
7. [模块依赖关系图](#7-模块依赖关系图)
8. [环境变量与配置](#8-环境变量与配置)
9. [项目构建与运行](#9-项目构建与运行)
10. [示例与技能文件](#10-示例与技能文件)

---

## 1. 项目概述

**virtuoso-bridge-lite** 是一个轻量级 Python 桥接库，用于远程或本地控制 Cadence Virtuoso EDA 工具。它通过 TCP/IP 与 Virtuoso 内部的 SKILL IPC 机制通信，使用户能够从 Python 脚本中执行 SKILL 命令、编辑版图/原理图、运行 Spectre 仿真并解析结果。

### 核心特性

| 特性 | 说明 |
|---|---|
| **三种 SKILL 调用方式** | 加载 `.il` 文件、执行任意 SKILL 表达式、Python 高级 API |
| **远程执行** | 通过 SSH 隧道 + 跳板机支持，自动重连 |
| **AI 原生设计** | CLI 优先、附带 Agent Skill 文件、命令日志可追溯 |
| **版图/原理图 API** | 声明式上下文管理器，支持矩形/多边形/路径/Via/实例/线网等 |
| **Spectre 仿真** | 内置仿真运行器 + PSF ASCII 结果解析器 |
| **30+ 示例** | 涵盖版图、原理图、Spectre 仿真等场景 |

---

## 2. 整体架构

```
┌─────────────────────────────────────────────────────────────────────┐
│                        用户 Python 脚本                              │
│  from virtuoso_bridge import VirtuosoClient, SpectreSimulator       │
└──────────┬──────────────────────────────┬───────────────────────────┘
           │                              │
           ▼                              ▼
┌─────────────────────┐      ┌──────────────────────┐
│   VirtuosoClient    │      │  SpectreSimulator    │
│ (SKILL 执行客户端)   │      │ (Spectre 仿真适配器)  │
│  ├─ layout (LayoutOps)│     │  ├─ 本地执行          │
│  └─ schematic        │     │  └─ 远程 SSH 执行     │
│     (SchematicOps)   │     └──────────┬───────────┘
└─────────┬───────────┘                │
          │ TCP                       │ SSH
          ▼                            ▼
┌─────────────────────┐      ┌──────────────────────┐
│   SSHClient         │      │     SSHRunner         │
│ (SSH 隧道管理)       │──────▶│ (SSH 命令执行引擎)    │
│  ├─ 隧道建立/维护    │      │  ├─ 持久化 Shell      │
│  ├─ 远程部署         │      │  ├─ 文件上传/下载      │
│  └─ 状态持久化       │      │  └─ tar/scp 传输      │
└─────────┬───────────┘      └──────────────────────┘
          │ SSH 端口转发
          ▼
┌─────────────────────────────────────────────────────────────────────┐
│                     远程服务器 (运行 Virtuoso)                        │
│                                                                     │
│  ┌──────────────┐    ipcBeginProcess    ┌─────────────────────┐     │
│  │  Virtuoso    │─────────────────────▶│  RAMIC Bridge Daemon │     │
│  │  (SKILL IPC) │◀────────────────────│  (Python TCP 服务)    │     │
│  └──────────────┘   evalstring/result  └──────────┬──────────┘     │
│                                                   │ TCP Listen      │
│                    ◀──── SSH 隧道 ──── localhost:port               │
└─────────────────────────────────────────────────────────────────────┘
```

### 架构分层

| 层次 | 组件 | 职责 |
|---|---|---|
| **应用层** | `VirtuosoClient`, `SpectreSimulator` | 面向用户的 Python API |
| **领域层** | `LayoutOps/Editor`, `SchematicOps/Editor`, `ops.py` | 版图/原理图 SKILL 操作构建 |
| **传输层** | `SSHClient`, `SSHRunner`, `remote_paths` | SSH 隧道、命令执行、文件传输 |
| **桥接层** | `ramic_bridge.il`, `ramic_bridge_daemon_3.py` | Virtuoso SKILL 侧 IPC + Python TCP 守护进程 |
| **模型层** | `models.py` | 数据模型、枚举、抽象接口 |

---

## 3. 目录结构

```
virtuoso-bridge-lite/
├── core/                          # 核心机制最小实现 (3 文件, ~180 行)
│   ├── ramic_bridge.il            # SKILL 侧 IPC 桥接脚本
│   ├── ramic_daemon.py            # Python TCP 守护进程 (精简版)
│   └── bridge_client.py           # 最小 Python 客户端
│
├── src/virtuoso_bridge/           # 主包源码
│   ├── __init__.py                # 公共 API 导出
│   ├── models.py                  # 数据模型 & 抽象接口
│   ├── cli.py                     # CLI 入口 (init/start/stop/restart/status)
│   ├── resources/
│   │   └── .env_template          # 环境变量模板
│   │
│   ├── transport/                 # 传输层
│   │   ├── __init__.py
│   │   ├── ssh.py                 # SSH 命令执行引擎 (SSHRunner)
│   │   ├── tunnel.py              # SSH 隧道管理 (SSHClient)
│   │   └── remote_paths.py        # 远程路径 & 用户名解析
│   │
│   ├── virtuoso/                  # Virtuoso 操作层
│   │   ├── __init__.py
│   │   ├── ops.py                 # 共享 SKILL 操作构建器
│   │   ├── basic/
│   │   │   ├── __init__.py
│   │   │   ├── bridge.py          # VirtuosoClient (核心客户端)
│   │   │   ├── composition.py     # SKILL 命令组合器
│   │   │   └── resources/
│   │   │       ├── ramic_bridge.il          # 完整版 SKILL 桥接 (含 GUI)
│   │   │       ├── ramic_bridge_daemon_3.py # Python 3 守护进程 (生产版)
│   │   │       └── ramic_bridge_daemon_27.py# Python 2.7 守护进程
│   │   ├── layout/
│   │   │   ├── __init__.py
│   │   │   ├── api.py             # LayoutOps 高级 API 门面
│   │   │   ├── editor.py          # LayoutEditor 声明式上下文管理器
│   │   │   └── ops.py             # 版图 SKILL 操作构建器
│   │   └── schematic/
│   │       ├── __init__.py
│   │       ├── api.py             # SchematicOps 高级 API 门面
│   │       ├── editor.py          # SchematicEditor 声明式上下文管理器
│   │       └── ops.py             # 原理图 SKILL 操作构建器
│   │
│   └── spectre/                   # Spectre 仿真层
│       ├── __init__.py
│       ├── runner.py              # SpectreSimulator 仿真适配器
│       └── parsers.py             # PSF ASCII 结果解析器
│
├── examples/                      # 30+ 可运行示例
│   ├── 01_virtuoso/               # Virtuoso 操作示例
│   │   ├── assets/                # SKILL 脚本资源
│   │   ├── basic/                 # 基础操作示例
│   │   ├── layout/                # 版图操作示例
│   │   └── schematic/             # 原理图操作示例
│   └── 02_spectre/                # Spectre 仿真示例
│       ├── assets/                # 仿真测试台文件
│       └── *.py                   # 仿真脚本
│
├── skills/                        # AI Agent 技能文件
│   ├── virtuoso/SKILL.md          # Virtuoso 操作技能
│   ├── spectre/SKILL.md           # Spectre 仿真技能
│   └── optimizer/SKILL.md         # 参数优化技能
│
├── pyproject.toml                 # 项目配置 & 依赖
├── README.md                      # 项目说明
└── AGENTS.md                      # AI Agent 指南
```

---

## 4. 核心模块详解

### 4.1 数据模型层 (models)

**文件**: [models.py](file:///workspace/src/virtuoso_bridge/models.py)

定义了整个项目的数据模型和抽象接口，是所有模块的基础契约。

#### 枚举

| 枚举 | 值 | 说明 |
|---|---|---|
| `ExecutionStatus.SUCCESS` | `"success"` | 执行成功 |
| `ExecutionStatus.FAILURE` | `"failure"` | 执行失败 |
| `ExecutionStatus.PARTIAL` | `"partial"` | 部分成功 (如仿真有输出但返回码非零) |
| `ExecutionStatus.ERROR` | `"error"` | 系统级错误 |

#### 数据模型 (Pydantic BaseModel)

**`VirtuosoResult`** — SKILL 命令执行结果

| 字段 | 类型 | 说明 |
|---|---|---|
| `status` | `ExecutionStatus` | 执行状态 |
| `output` | `str` | SKILL 返回值字符串 |
| `errors` | `list[str]` | 错误信息列表 |
| `warnings` | `list[str]` | 警告信息列表 |
| `execution_time` | `float \| None` | 执行耗时 (秒) |
| `metadata` | `dict[str, Any]` | 附加元数据 |

- `ok` 属性: `status == SUCCESS` 时返回 `True`
- `save_json()`: 将结果序列化到 JSON 文件
- `SkillResult` 是 `VirtuosoResult` 的兼容别名

**`SimulationResult`** — Spectre 仿真结果

| 字段 | 类型 | 说明 |
|---|---|---|
| `status` | `ExecutionStatus` | 仿真状态 |
| `tool_version` | `str \| None` | Spectre 版本 |
| `data` | `dict[str, Any]` | 解析后的仿真数据 (信号名→数值列表) |
| `errors` | `list[str]` | 错误信息 |
| `warnings` | `list[str]` | 警告信息 |
| `metadata` | `dict[str, Any]` | 附加元数据 (含 output_dir, timings 等) |

#### 抽象接口

**`VirtuosoInterface`** (ABC) — SKILL 执行的抽象契约

| 方法 | 签名 | 说明 |
|---|---|---|
| `ensure_ready` | `(timeout=10) → VirtuosoResult` | 确保桥接就绪 |
| `execute_skill` | `(skill_code, timeout=30) → VirtuosoResult` | 执行 SKILL 代码 |
| `test_connection` | `(timeout=10) → bool` | 测试守护进程可达性 |

---

### 4.2 传输层 (transport)

传输层负责 SSH 连接、隧道管理和文件传输，与 SKILL 执行逻辑完全解耦。

#### 4.2.1 SSHRunner — SSH 命令执行引擎

**文件**: [ssh.py](file:///workspace/src/virtuoso_bridge/transport/ssh.py)

基于 OpenSSH CLI 的通用 SSH 执行器，支持持久化 Shell 和一次性命令两种模式。

**核心类: `SSHRunner`**

| 初始化参数 | 类型 | 说明 |
|---|---|---|
| `host` | `str` | 目标主机名 |
| `user` | `str \| None` | SSH 用户名 |
| `jump_host` | `str \| None` | 跳板机地址 |
| `jump_user` | `str \| None` | 跳板机用户名 |
| `persistent_shell` | `bool` | 是否启用持久化 Shell |
| `verbose` | `bool` | 是否打印命令 |

**关键方法:**

| 方法 | 说明 |
|---|---|
| `test_connection(timeout)` | 测试 SSH 连通性 |
| `run_command(command, timeout)` | 执行远程命令 (优先使用持久化 Shell) |
| `upload(local_path, remote_path)` | 通过 tar 管道上传文件 |
| `upload_batch(files, timeout)` | 批量上传多个文件 |
| `upload_text(text, remote_path)` | 上传文本内容为远程文件 |
| `download(remote_path, local_path, recursive)` | 下载文件 (scp) 或目录 (tar) |
| `ensure_persistent_shell(timeout)` | 启动持久化 SSH Shell |
| `close()` | 关闭持久化 Shell 资源 |

**持久化 Shell 协议:**

持久化 Shell 通过 `ssh host sh -s` 建立长连接，使用 base64 编码传输 stdout/stderr，以唯一 token 标记输出边界：

```
__vb_STDOUT_B64_BEGIN_{token}__
{base64_encoded_stdout}
__vb_STDERR_B64_BEGIN_{token}__
{base64_encoded_stderr}
__vb_RC_{token}__{returncode}
```

**辅助类型:**

| 类型 | 说明 |
|---|---|
| `CommandResult(returncode, stdout, stderr)` | 远程命令执行结果 (NamedTuple) |
| `RemoteSshEnv(remote_host, remote_user, jump_host, jump_user)` | SSH 环境变量配置 (NamedTuple) |
| `RemoteTaskResult(success, returncode, stdout, stderr, remote_dir, error, timings)` | 远程任务结果 (NamedTuple) |

**辅助函数:**

| 函数 | 说明 |
|---|---|
| `remote_ssh_env_from_os()` | 从环境变量读取 SSH 配置 |
| `run_remote_task(runner, work_dir_base, run_id, uploads, command, timeout)` | 执行远程任务 (上传→执行→可选清理) |

**命令日志:**

所有 SSH/SCP/隧道命令自动记录到 `logs/commands.log` (项目根目录下) 或 `~/.cache/virtuoso_bridge/commands.log`。

#### 4.2.2 SSHClient — SSH 隧道管理

**文件**: [tunnel.py](file:///workspace/src/virtuoso_bridge/transport/tunnel.py)

管理 SSH 端口转发隧道和远程 RAMIC 守护进程部署，为 VirtuosoClient 提供 `localhost:port` TCP 端点。

**核心类: `SSHClient`**

| 初始化参数 | 类型 | 说明 |
|---|---|---|
| `remote_host` | `str` | 远程主机 |
| `remote_user` | `str \| None` | 远程用户名 |
| `port` | `int` | 端口号 (默认 65432) |
| `jump_host` | `str \| None` | 跳板机 |
| `jump_user` | `str \| None` | 跳板机用户 |
| `keep_remote_files` | `bool` | 停止时是否保留远程文件 |

**关键方法:**

| 方法 | 说明 |
|---|---|
| `from_env()` | 从 `VB_*` 环境变量创建实例 |
| `warm(timeout)` | 完整启动: 远程部署 → 持久化 Shell → 隧道建立 → 状态保存 |
| `stop()` | 终止隧道、清理远程文件、关闭 Shell |
| `close()` | 关闭 Shell 但不终止隧道 (隧道可供其他脚本复用) |
| `ensure_remote_setup()` | 上传守护进程文件到远程、生成 `virtuoso_setup.il` |
| `ensure_tunnel()` | 确保 SSH 隧道运行，端口冲突时自动递增重试 (最多 10 次) |
| `save_state()` / `read_state()` | 将隧道状态持久化到 `~/.cache/virtuoso_bridge/state.json` |
| `is_running()` | 检查隧道是否存活 (进程 + 端口双重检查) |
| `upload_file/download_file/upload_text/run_command` | 委托给内部 SSHRunner |

**远程部署流程 (`ensure_remote_setup`):**

1. 检测远程 Python 版本 (`python3` / `python` / `python2.7`)
2. 解析远程用户名
3. 创建远程工作目录 (`/tmp/virtuoso_bridge_{user}/virtuoso_bridge/`)
4. 上传 `ramic_bridge_daemon_3.py` (或 `_27.py`)
5. 上传 `ramic_bridge.il` (端口已替换为实际值)
6. 生成并上传 `virtuoso_setup.il` (用户在 CIW 中 `load()` 此文件)

**状态文件 (`~/.cache/virtuoso_bridge/state.json`):**

```json
{
  "port": 65432,
  "tunnel_pid": 12345,
  "remote_host": "my-server",
  "setup_path": "/tmp/virtuoso_bridge_user/virtuoso_bridge/virtuoso_setup.il",
  "started_at": 1700000000.0
}
```

#### 4.2.3 remote_paths — 远程路径与用户名解析

**文件**: [remote_paths.py](file:///workspace/src/virtuoso_bridge/transport/remote_paths.py)

| 函数 | 说明 |
|---|---|
| `remote_scratch_root()` | 远程临时目录根 (默认 `/tmp`，可通过 `VB_REMOTE_SCRATCH_ROOT` 覆盖) |
| `sanitize_username_for_path(username)` | 将用户名清理为安全的路径段 |
| `resolve_remote_username(configured_user, runner, fallback)` | 解析远程用户名: 配置值 > `whoami` > `getpass` > 环境变量 > fallback |
| `default_virtuoso_bridge_dir(username, leaf)` | 生成 `{scratch}/virtuoso_bridge_{user}/{leaf}` |
| `default_remote_spectre_work_dir(username)` | 生成 Spectre 仿真远程工作目录 |

---

### 4.3 Virtuoso 桥接层 (virtuoso)

#### 4.3.1 VirtuosoClient — SKILL 执行客户端

**文件**: [bridge.py](file:///workspace/src/virtuoso_bridge/virtuoso/basic/bridge.py)

纯 TCP SKILL 客户端，不感知 SSH。通过 TCP 连接 RAMIC Bridge Daemon 发送 SKILL 代码并接收结果。

**核心类: `VirtuosoClient`** (实现 `VirtuosoInterface`)

| 初始化参数 | 类型 | 说明 |
|---|---|---|
| `host` | `str` | TCP 主机 (默认 `127.0.0.1`) |
| `port` | `int` | TCP 端口 (默认 `65432`) |
| `timeout` | `int` | 默认超时 (秒) |
| `tunnel` | `Any` | SSHClient 实例 (可选) |
| `log_to_ciw` | `bool` | 是否在 CIW 打印日志 |

**工厂方法:**

| 方法 | 说明 |
|---|---|
| `from_env(timeout, log_to_ciw)` | 从环境变量创建，自动检测/启动隧道 |
| `local(host, port, timeout)` | 本地模式，无需 SSH |
| `from_tunnel(tunnel, timeout)` | 从已有 SSHClient 创建 |

**SKILL 执行:**

| 方法 | 说明 |
|---|---|
| `execute_skill(skill_code, timeout)` | 执行 SKILL 代码，支持跳板机连接重试 |
| `test_connection(timeout)` | 执行 `1+1` 测试连通性 |
| `verify_tunnel(timeout)` | 诊断连通性 (返回详细报告) |
| `ensure_ready(timeout)` | 确保桥接就绪 (含隧道预热) |

**CellView 操作:**

| 方法 | 说明 |
|---|---|
| `open_cell_view(lib, cell, view, view_type, mode)` | 打开 CellView |
| `open_window(lib, cell, view, view_type)` | 打开 Virtuoso 窗口 |
| `save_current_cellview()` | 保存当前 CellView |
| `close_current_cellview()` | 关闭当前 CellView |
| `get_current_design()` | 获取当前设计 (lib, cell, view) |

**文件传输:**

| 方法 | 说明 |
|---|---|
| `download_file(remote_path, local_path)` | 下载远程文件 (隧道模式用 SSH，本地模式用 copy) |
| `upload_file(local_path, remote_path)` | 上传本地文件 |

**IL 文件加载:**

| 方法 | 说明 |
|---|---|
| `load_il(path, timeout)` | 加载 `.il` 文件到 Virtuoso (自动上传 + MD5 缓存) |
| `run_il_file(path, lib, cell, ...)` | 完整流程: 打开 CellView → 加载 IL → 可选保存 |
| `execute_operations(commands, wrap_in_progn)` | 批量执行 SKILL 命令 (用 `progn` 包装) |

**通信协议:**

1. 建立 TCP 连接到 `{host}:{port}`
2. 发送 JSON: `{"skill": "...", "timeout": 30}`
3. 关闭写端 (`SHUT_WR`)
4. 接收响应: 首字节 `\x02` (STX) = 成功，`\x15` (NAK) = 错误
5. 解析响应为 `VirtuosoResult`

**组合属性:**

| 属性 | 说明 |
|---|---|
| `client.layout` | `LayoutOps` 实例 (版图操作门面) |
| `client.schematic` | `SchematicOps` 实例 (原理图操作门面) |

#### 4.3.2 SKILL 操作构建器 (ops.py)

**文件**: [ops.py](file:///workspace/src/virtuoso_bridge/virtuoso/ops.py)

纯函数模块，将 Python 参数转换为 SKILL 代码字符串，不执行任何 I/O。

| 函数 | 说明 |
|---|---|
| `escape_skill_string(value)` | 转义 SKILL 字符串 (反斜杠、双引号) |
| `default_view_type_for(view)` | 映射 view 名到 viewType (`layout` → `maskLayout`, `schematic` → `schematic`) |
| `skill_point(x, y)` | 生成 SKILL 点字面量 `'(x y)` |
| `skill_point_list(points)` | 生成 SKILL 点列表 `'((x1 y1) (x2 y2))` |
| `open_cell_view(lib, cell, view, view_type, mode)` | 构建 `dbOpenCellViewByType` SKILL 代码 |
| `open_window(lib, cell, view, view_type, mode)` | 构建 `geOpen` SKILL 代码 |
| `save_current_cellview()` | 构建保存 CellView SKILL 代码 |
| `close_current_cellview()` | 构建关闭 CellView SKILL 代码 |
| `clear_current_layout()` | 构建清空当前版图 SKILL 代码 |

#### 4.3.3 composition.py — SKILL 命令组合器

**文件**: [composition.py](file:///workspace/src/virtuoso_bridge/virtuoso/basic/composition.py)

| 函数 | 说明 |
|---|---|
| `compose_skill_script(commands, wrap_in_progn=True)` | 将多条 SKILL 命令组合为单个脚本字符串，默认用 `progn()` 包装 |

#### 4.3.4 Layout 操作

**文件**: [layout/ops.py](file:///workspace/src/virtuoso_bridge/virtuoso/layout/ops.py)

版图 SKILL 操作构建器，所有函数返回 SKILL 代码字符串。

| 函数 | 说明 |
|---|---|
| `layout_bind_current_or_open_cell_view(lib, cell, view, view_type, mode)` | 绑定当前编辑版图或打开新 CellView |
| `layout_create_rect(layer, purpose, x0, y0, x1, y1)` | 创建矩形 (`dbCreateRect`) |
| `layout_create_polygon(layer, purpose, points)` | 创建多边形 (`dbCreatePolygon`) |
| `layout_create_path(layer, purpose, points, width)` | 创建路径 (`dbCreatePath`) |
| `layout_create_label(layer, purpose, x, y, text, ...)` | 创建标签 (`dbCreateLabel`) |
| `layout_create_via(via_def_expr, x, y, orientation, via_params_expr)` | 创建 Via (`dbCreateVia`) |
| `layout_create_via_by_name(via_name, x, y, ...)` | 按名称解析 ViaDef 并创建 |
| `layout_create_param_inst(lib, cell, view, name, x, y, orientation)` | 创建实例 (`dbCreateParamInstByMasterName`) |
| `layout_create_simple_mosaic(lib, cell, origin, orientation, rows, cols, ...)` | 创建阵列 (`dbCreateSimpleMosaic`) |
| `layout_fit_view()` | 适配窗口视图 |
| `layout_set_active_lpp(layer, purpose)` | 设置活动层 |
| `layout_show_only_layers / show_layers / hide_layers` | 控制层可见性 |
| `layout_highlight_net(net_name)` | 高亮网络 |
| `layout_select_box(bbox, mode_name)` | 框选图形 |
| `layout_delete_selected()` | 删除选中图形 |
| `layout_delete_shapes_on_layer(layer, purpose)` | 删除指定层上的所有图形 |
| `layout_clear_routing()` | 清空版图所有图形 (保留实例) |
| `layout_delete_cell(lib, cell)` | 删除 Cell |
| `layout_read_summary(lib, cell)` | 读取版图摘要 (形状数、实例数) |
| `layout_read_geometry(lib, cell)` | 读取版图几何详情 (解析为结构化数据) |
| `layout_list_shapes()` | 列出当前版图形状类型和 LPP |

**文件**: [layout/api.py](file:///workspace/src/virtuoso_bridge/virtuoso/layout/api.py)

**`LayoutOps`** — 版图操作高级 API 门面，绑定到 VirtuosoClient 实例。

| 方法 | 说明 |
|---|---|
| `edit(lib, cell, view, mode, timeout)` | 返回 `LayoutEditor` 上下文管理器 |
| `clear_current(timeout)` | 清空当前版图 |
| `read_summary(lib, cell, ...)` | 读取版图摘要 |
| `read_geometry(lib, cell, ...)` | 读取版图几何 (自动解析) |
| `list_shapes(timeout)` | 列出形状 |
| `fit_view(timeout)` | 适配视图 |
| `set_active_lpp(layer, purpose)` | 设置活动层 |
| `show_only_layers / show_layers / hide_layers` | 层可见性控制 |
| `highlight_net(net_name)` | 高亮网络 |
| `select_box(bbox, mode_name)` | 框选 |
| `delete_selected(timeout)` | 删除选中 |
| `delete_shapes_on_layer(layer, purpose)` | 删除指定层图形 |
| `clear_routing(timeout)` | 清空版图 |
| `delete_cell(lib, cell)` | 删除 Cell |

**辅助函数:**

| 函数 | 说明 |
|---|---|
| `parse_layout_geometry_output(raw)` | 解析版图几何输出的行格式为结构化字典列表 |
| `_decode_skill_output(raw)` | 解码 SKILL 输出字符串 (去除引号、反转义) |
| `_parse_skill_numbers(value)` | 从 SKILL 输出提取所有数字 |
| `_parse_skill_point(value)` | 解析 SKILL 点为 `(x, y)` 元组 |
| `_parse_skill_point_list(value)` | 解析 SKILL 点列表 |

**文件**: [layout/editor.py](file:///workspace/src/virtuoso_bridge/virtuoso/layout/editor.py)

**`LayoutEditor`** — 声明式版图编辑上下文管理器。

```python
with client.layout.edit("myLib", "inv", mode="w") as lay:
    lay.add_rect("M1", "drawing", (0, 0, 1, 0.5))
    lay.add_via_by_name("M1_M2", (0.5, 0.25))
    lay.add_instance("myLib", "nch", (0, 0))
    lay.fit_view()
# 退出时自动保存
```

| 方法 | 说明 |
|---|---|
| `add_instance(lib, cell, xy, orientation, view, name)` | 添加实例 |
| `add_mosaic(lib, cell, origin, orientation, rows, cols, ...)` | 添加阵列 |
| `add_rect(layer, purpose, bbox)` | 添加矩形 |
| `add_path(layer, purpose, points, width)` | 添加路径 |
| `add_label(layer, purpose, xy, text, ...)` | 添加标签 |
| `add_via(via_def_expr, xy, orientation, via_params_expr)` | 添加 Via |
| `add_via_by_name(via_name, xy, ...)` | 按名称添加 Via |
| `add_polygon(layer, purpose, points)` | 添加多边形 |
| `fit_view()` | 适配视图 |
| `set_active_lpp(layer, purpose)` | 设置活动层 |
| `show_only_layers / show_layers / hide_layers` | 层可见性 |
| `highlight_net(net_name)` | 高亮网络 |
| `select_box(bbox, mode_name)` | 框选 |
| `delete_selected()` | 删除选中 |
| `close()` | 追加关闭 CellView 操作 |

**生命周期:** `__enter__` 打开 CellView → 累积命令 → `__exit__` 保存并批量执行。

#### 4.3.5 Schematic 操作

**文件**: [schematic/ops.py](file:///workspace/src/virtuoso_bridge/virtuoso/schematic/ops.py)

原理图 SKILL 操作构建器。

| 函数 | 说明 |
|---|---|
| `schematic_create_inst(master_expr, name, x, y, orientation)` | 创建实例 (`dbCreateInst`) |
| `schematic_create_inst_by_master_name(lib, cell, view, name, x, y, orientation)` | 按主单元名创建实例 |
| `schematic_create_wire(points, route_style, route_mode)` | 创建导线 (`schCreateWire`) |
| `schematic_create_wire_label(x, y, text, ...)` | 创建导线标签 (`schCreateWireLabel`) |
| `schematic_create_pin(pin_name, x, y, orientation, direction)` | 创建引脚 (`schCreatePin`) |
| `schematic_create_pin_at_instance_term(instance_name, term_name, pin_name, ...)` | 在实例端子处创建引脚 |
| `schematic_create_wire_between_instance_terms(from_inst, from_term, to_inst, to_term)` | 在两个端子间创建导线 |
| `schematic_label_instance_term(instance_name, term_name, net_name, ...)` | 在实例端子处放置带标签的线段 (支持 MOS 管方向推断) |
| `schematic_check()` | 运行原理图检查 (`schCheck`) |

**MOS 管端子方向推断:**

`schematic_label_instance_term` 内置了 MOS 管端子方向智能推断逻辑：
- 识别 `nch`/`pch`/`nmos`/`pmos` 器件
- 根据端子名 (D/G/S/B) 和管型 (NMOS/PMOS) 推断线段延伸方向
- 非 MOS 器件使用几何方向推断

**文件**: [schematic/api.py](file:///workspace/src/virtuoso_bridge/virtuoso/schematic/api.py)

**`SchematicOps`** — 原理图操作高级 API 门面。

| 方法 | 说明 |
|---|---|
| `edit(lib, cell, view, mode, timeout)` | 返回 `SchematicEditor` 上下文管理器 |
| `open(lib, cell, view, view_type, mode)` | 打开原理图 CellView |
| `save(timeout)` | 保存当前 CellView |
| `check(timeout)` | 运行原理图检查 |
| `add_instance(lib, cell, xy, orientation, view, name)` | 添加实例 |
| `add_wire(points)` | 添加导线 |
| `add_label(xy, text, ...)` | 添加标签 |
| `add_pin(name, xy, orientation, direction)` | 添加引脚 |
| `add_pin_to_instance_term(inst_name, term_name, pin_name, ...)` | 在端子处添加引脚 |
| `add_wire_between_instance_terms(from_inst, from_term, to_inst, to_term)` | 端子间连线 |
| `add_net_label_to_instance_term(inst_name, term_name, net_name)` | 端子处添加网络标签 |
| `add_net_label_to_transistor(inst_name, drain_net, gate_net, source_net, body_net)` | MOS 管端子批量标签 |

**文件**: [schematic/editor.py](file:///workspace/src/virtuoso_bridge/virtuoso/schematic/editor.py)

**`SchematicEditor`** — 声明式原理图编辑上下文管理器。

```python
with client.schematic.edit("myLib", "amp", mode="w") as sch:
    sch.add_instance("analogLib", "res", (0, 0), name="R1")
    sch.add_instance("analogLib", "cap", (2, 0), name="C1")
    sch.add_wire_between_instance_terms("R1", "PLUS", "C1", "PLUS")
    sch.add_pin("VIN", (-1, 0))
    sch.add_net_label_to_transistor("M0", drain_net="VOUT", gate_net="VIN", source_net="VSS", body_net="VSS")
# 退出时自动检查 + 保存
```

**生命周期:** `__enter__` 打开 CellView → 累积命令 → `__exit__` 检查 + 保存并批量执行。

---

### 4.4 Spectre 仿真层 (spectre)

#### 4.4.1 SpectreSimulator — 仿真适配器

**文件**: [runner.py](file:///workspace/src/virtuoso_bridge/spectre/runner.py)

支持本地和远程两种模式运行 Cadence Spectre 仿真，并自动解析 PSF ASCII 结果。

**核心类: `SpectreSimulator`**

| 初始化参数 | 类型 | 说明 |
|---|---|---|
| `spectre_cmd` | `str` | Spectre 可执行文件名 (默认 `"spectre"`) |
| `spectre_args` | `list \| None` | 额外命令行参数 |
| `timeout` | `int` | 仿真超时 (秒，默认 600) |
| `work_dir` | `Path \| None` | 本地工作目录 |
| `output_format` | `str \| None` | 输出格式 (默认 `"psfascii"`) |
| `remote_host` | `str \| None` | 远程主机 (设置后启用远程模式) |
| `keep_remote_files` | `bool` | 是否保留远程仿真文件 |

**工厂方法:**

| 方法 | 说明 |
|---|---|
| `from_env(spectre_cmd, spectre_args, ...)` | 从环境变量创建远程仿真器 |

**公共 API:**

| 方法 | 说明 |
|---|---|
| `run_simulation(netlist, params)` | 运行仿真 (自动选择本地/远程) |
| `check_license()` | 检查远程 Spectre 许可证状态 |

**Spectre 模式参数:**

| 模式 | CLI 参数 | 说明 |
|---|---|---|
| `spectre` | (无) | 标准模式 |
| `aps` | `+aps` | APS 加速模式 |
| `x` | `+x` | X 模式 |
| `cx` | `+preset=cx +mt` | CX 预设 |
| `ax` | `+preset=ax +mt` | AX 预设 |
| `mx` | `+preset=mx +mt` | MX 预设 |
| `lx` | `+preset=lx +mt` | LX 预设 |
| `vx` | `+preset=vx +mt` | VX 预设 |

**远程仿真流程:**

1. 生成唯一 `run_id`，创建远程目录
2. 上传 netlist 和 include 文件
3. 构建包含 Cadence cshrc source 的执行命令
4. 通过 `run_remote_task` 执行仿真
5. 下载 `.raw` 结果目录 + 日志文件
6. 清理远程临时文件 (除非 `keep_remote_files=True`)
7. 解析 PSF ASCII 数据

**内部函数:**

| 函数 | 说明 |
|---|---|
| `_run_spectre_local(netlist, ...)` | 本地 Spectre 执行 |
| `_run_spectre_remote(netlist, params, runner, ...)` | 远程 Spectre 执行 |
| `_build_simulation_result(run_result, output_format, ...)` | 组装仿真结果 (错误扫描 + PSF 解析) |
| `_build_spectre_argv(spectre_cmd, ...)` | 构建 Spectre 命令行参数 |
| `spectre_mode_args(mode)` | 获取模式对应的 CLI 参数 |

#### 4.4.2 PSF ASCII 解析器

**文件**: [parsers.py](file:///workspace/src/virtuoso_bridge/spectre/parsers.py)

解析 Cadence Spectre 输出的 PSF ASCII 格式仿真结果。

| 函数 | 说明 |
|---|---|
| `parse_spectre_psf_ascii(psf_path)` | 解析单个 PSF ASCII 文件 |
| `parse_psf_ascii_directory(output_dir)` | 解析整个仿真输出目录 (自动发现 tran/dc/ac/info 文件) |

**目录解析策略:**

1. **瞬态分析**: 查找 `tran.tran.tran` → `tran.tran`
2. **DC 分析**: 查找 `dc.dc` → `dcOp.dc` → `spectre.dc` → 递归搜索
3. **AC 分析**: 查找 `ac.ac` → `ac.ac.ac`
4. **Info 文件**: 递归搜索所有 `*.info` 文件

**PSF ASCII 文件结构:**

```
HEADER
  "key" "value"
TYPE
SWEEP
  "sweep_var"
TRACE
  "trace1"
  "trace2"
VALUE
  "trace1" 1.234
  "trace2" 5.678
END
```

**解析器内部:**

| 函数 | 说明 |
|---|---|
| `_parse_psf_ascii_header(content)` | 提取 HEADER 段键值对 |
| `_parse_psf_ascii_content(content)` | 分发到 swept/non-swept 解析器 |
| `_parse_psf_swept_data(lines, n, sections)` | 解析扫描数据 (tran/DC sweep/AC)，复数值取幅值 |
| `_parse_psf_non_swept_data(lines, n, sections)` | 解析非扫描数据 (DC 工作点) |
| `_spectre_psf_scan_root(raw_dir)` | 定位实际 PSF 文件目录 (处理嵌套 `.raw/.raw`) |

---

### 4.5 CLI 入口 (cli)

**文件**: [cli.py](file:///workspace/src/virtuoso_bridge/cli.py)

通过 `virtuoso-bridge` 命令提供 CLI 工具。

**命令:**

| 命令 | 函数 | 说明 |
|---|---|---|
| `virtuoso-bridge init` | `cli_init()` | 生成 `.env` 配置模板 |
| `virtuoso-bridge start` | `cli_start()` | 启动 SSH 隧道 + 部署远程守护进程 |
| `virtuoso-bridge stop` | `cli_stop()` | 停止 SSH 隧道 |
| `virtuoso-bridge restart` | `cli_restart()` | 强制重启隧道 |
| `virtuoso-bridge status` | `cli_status()` | 检查隧道 + 守护进程 + Spectre 许可证状态 |

**启动流程 (`cli_start`):**

1. 加载 `.env` 环境变量
2. 检查 `VB_REMOTE_HOST` 是否设置
3. SSH 连通性预检 (含跳板机)
4. 检查隧道是否已在运行
5. 创建 `SSHClient`，调用 `warm()` 完成部署
6. 打印状态报告

**状态报告输出:**

```
========================================================================
[tunnel] running
  port: 65432
  tunnel_pid: 12345
  remote: my-server
  setup: load("/tmp/virtuoso_bridge_user/virtuoso_bridge/virtuoso_setup.il")
[daemon] OK
[spectre] /path/to/spectre
  version: ...
  license info...
========================================================================
```

---

## 5. 核心机制：RAMIC Bridge IPC

RAMIC Bridge 是整个项目的核心通信机制，基于 Cadence Virtuoso 的 `ipcBeginProcess` + `evalstring` IPC 设施。

### 通信流程

```
Python 客户端                    远程服务器
    │                                │
    │  TCP connect (localhost:port)   │
    │───────────────────────────────▶│ RAMIC Daemon (Python TCP Server)
    │                                │        │
    │  JSON: {"skill": "1+2"}       │        │ stdout: "1+2"
    │───────────────────────────────▶│        │──────────────▶ Virtuoso
    │                                │        │                (evalstring)
    │                                │        │ ◀───────────── Virtuoso
    │                                │        │ stdin: \x02"3"\x1e
    │  Raw: \x02"3"\x1e             │        │
    │◀───────────────────────────────│        │
    │                                │
```

### SKILL 侧 (ramic_bridge.il)

1. `RBStart()` 调用 `ipcBeginProcess` 启动 Python 守护进程
2. `RBIpcDataHandler` 接收守护进程发来的 SKILL 代码
3. 使用 `evalstring(data)` 执行 SKILL
4. 成功: `ipcWriteProcess(ipcId, \x02 + result + \x1e)`
5. 失败: `ipcWriteProcess(ipcId, \x15 + error + \x1e)`

### Python 守护进程侧 (ramic_bridge_daemon_3.py)

1. 监听 TCP 端口
2. 接收 JSON 请求 `{"skill": "...", "timeout": N}`
3. 将 SKILL 代码写入 stdout (→ Virtuoso IPC 管道)
4. 从 stdin (← Virtuoso IPC 管道) 非阻塞读取结果
5. 使用 watchdog 定时器防止 SKILL 执行超时 (超时发送 SIGINT 给 Virtuoso)
6. 将结果通过 TCP 返回给客户端

### 协议标记

| 标记 | ASCII | 含义 |
|---|---|---|
| STX | `\x02` | 结果开始 (成功) |
| NAK | `\x15` | 结果开始 (错误) |
| RS | `\x1e` | 结果结束 |

### GUI 监控面板

生产版 `ramic_bridge.il` 内置了 Virtuoso GUI 监控面板 (RAMIC Bridge Monitor)，包含：
- 状态显示、启动/停止按钮
- 端口配置、本地连接限制
- 调试回显、守护进程日志开关
- 紧急停止按钮 (杀掉所有守护进程)
- 集成到 Virtuoso 菜单栏的 "RAMIC" 菜单

---

## 6. 关键类与函数索引

### 类层次

| 类 | 模块 | 父类 | 说明 |
|---|---|---|---|
| `VirtuosoClient` | `virtuoso.basic.bridge` | `VirtuosoInterface` | SKILL 执行客户端 |
| `SSHClient` | `transport.tunnel` | — | SSH 隧道管理 |
| `SSHRunner` | `transport.ssh` | — | SSH 命令执行引擎 |
| `SpectreSimulator` | `spectre.runner` | — | Spectre 仿真适配器 |
| `LayoutOps` | `virtuoso.layout.api` | — | 版图操作门面 |
| `LayoutEditor` | `virtuoso.layout.editor` | — | 版图声明式编辑器 |
| `SchematicOps` | `virtuoso.schematic.api` | — | 原理图操作门面 |
| `SchematicEditor` | `virtuoso.schematic.editor` | — | 原理图声明式编辑器 |
| `VirtuosoResult` | `models` | `BaseModel` | SKILL 执行结果 |
| `SimulationResult` | `models` | `BaseModel` | 仿真结果 |
| `ExecutionStatus` | `models` | `str, Enum` | 执行状态枚举 |

### 数据类型 (NamedTuple)

| 类型 | 模块 | 字段 |
|---|---|---|
| `CommandResult` | `transport.ssh` | `returncode, stdout, stderr` |
| `RemoteSshEnv` | `transport.ssh` | `remote_host, remote_user, jump_host, jump_user` |
| `RemoteTaskResult` | `transport.ssh` | `success, returncode, stdout, stderr, remote_dir, error, timings` |
| `_SpectreRunResult` | `spectre.runner` | `success, output_dir, returncode, stdout, stderr, error, metadata` |

### 关键函数索引

| 函数 | 模块 | 说明 |
|---|---|---|
| `compose_skill_script` | `virtuoso.basic.composition` | 组合多条 SKILL 命令 |
| `escape_skill_string` | `virtuoso.ops` | SKILL 字符串转义 |
| `parse_psf_ascii_directory` | `spectre.parsers` | 解析 PSF ASCII 仿真输出目录 |
| `parse_spectre_psf_ascii` | `spectre.parsers` | 解析单个 PSF ASCII 文件 |
| `parse_layout_geometry_output` | `virtuoso.layout.api` | 解析版图几何输出 |
| `run_remote_task` | `transport.ssh` | 执行远程任务 (上传+执行) |
| `remote_ssh_env_from_os` | `transport.ssh` | 读取 SSH 环境变量 |
| `resolve_remote_username` | `transport.remote_paths` | 解析远程用户名 |
| `default_virtuoso_bridge_dir` | `transport.remote_paths` | 生成远程工作目录路径 |
| `spectre_mode_args` | `spectre.runner` | 获取 Spectre 模式参数 |

---

## 7. 模块依赖关系图

```
                    ┌─────────────┐
                    │  __init__.py │ (公共 API 导出)
                    └──────┬──────┘
                           │
           ┌───────────────┼───────────────┐
           │               │               │
           ▼               ▼               ▼
   ┌───────────┐  ┌──────────────┐  ┌──────────────┐
   │  models   │  │  virtuoso/   │  │   spectre/   │
   │  (基础)    │  │  basic/      │  │   runner.py  │
   └─────┬─────┘  │  bridge.py   │  └──────┬───────┘
         │        └──────┬───────┘         │
         │               │                 │
         │        ┌──────┴──────┐          │
         │        │             │          │
         │        ▼             ▼          │
         │  ┌──────────┐ ┌──────────┐     │
         │  │ layout/  │ │schematic/│     │
         │  │ api.py   │ │ api.py   │     │
         │  │ editor.py│ │ editor.py│     │
         │  │ ops.py   │ │ ops.py   │     │
         │  └────┬─────┘ └────┬─────┘     │
         │       │            │            │
         │       ▼            ▼            │
         │  ┌─────────────────────┐        │
         │  │   virtuoso/ops.py   │        │
         │  │  (共享 SKILL 构建器) │        │
         │  └─────────────────────┘        │
         │                                  │
         │        ┌──────────────┐          │
         ├───────▶│  transport/  │◀─────────┤
         │        │  tunnel.py   │          │
         │        │  ssh.py      │          │
         │        │  remote_paths│          │
         │        └──────────────┘          │
         │                                  │
         │        ┌──────────────┐          │
         ├───────▶│   cli.py     │          │
         │        └──────┬───────┘          │
         │               │                  │
         │               ▼                  │
         │        ┌──────────────┐          │
         └───────▶│   models.py  │◀─────────┘
                  └──────────────┘

外部依赖:
  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐
  │ python-dotenv│  │   pydantic   │  │   OpenSSH    │
  │  (环境变量)   │  │ (数据模型)    │  │  (SSH 执行)  │
  └──────────────┘  └──────────────┘  └──────────────┘
```

### 导入关系详解

| 模块 | 导入自 |
|---|---|
| `__init__.py` | `virtuoso.basic.bridge.VirtuosoClient`, `transport.tunnel.SSHClient`, `models.*`, `spectre.runner.SpectreSimulator` |
| `VirtuosoClient` | `models.VirtuosoInterface/VirtuosoResult/ExecutionStatus`, `virtuoso.basic.composition`, `virtuoso.ops`, `virtuoso.layout.LayoutOps`, `virtuoso.schematic.SchematicOps`, `transport.tunnel.SSHClient` (延迟导入) |
| `SSHClient` | `transport.ssh.SSHRunner/CommandResult`, `transport.remote_paths` |
| `SpectreSimulator` | `models.ExecutionStatus/SimulationResult`, `spectre.parsers`, `transport.ssh.SSHRunner/run_remote_task/remote_ssh_env_from_os`, `transport.remote_paths` |
| `LayoutOps` | `virtuoso.layout.editor.LayoutEditor`, `virtuoso.layout.ops.*` |
| `LayoutEditor` | `virtuoso.ops`, `virtuoso.layout.ops.*` |
| `SchematicOps` | `virtuoso.schematic.editor.SchematicEditor`, `virtuoso.schematic.ops.*` |
| `SchematicEditor` | `virtuoso.ops`, `virtuoso.schematic.ops.*` |
| `cli.py` | `transport.ssh.SSHRunner/remote_ssh_env_from_os`, `transport.tunnel.SSHClient` (延迟导入), `virtuoso.basic.bridge.VirtuosoClient` (延迟导入), `spectre.runner.SpectreSimulator` (延迟导入) |

---

## 8. 环境变量与配置

### .env 文件

通过 `virtuoso-bridge init` 生成，位于项目根目录。

| 变量 | 必填 | 说明 |
|---|---|---|
| `VB_REMOTE_HOST` | ✅ | SSH 主机别名 (来自 `~/.ssh/config`) |
| `VB_REMOTE_USER` | ❌ | 远程用户名 (默认从 SSH 配置推断) |
| `VB_JUMP_HOST` | ❌ | 跳板机地址 |
| `VB_JUMP_USER` | ❌ | 跳板机用户名 |
| `VB_REMOTE_PORT` | ❌ | 远程端口 (默认按用户名哈希分配 65000-65499) |
| `VB_LOCAL_PORT` | ❌ | 本地端口 (默认 `VB_REMOTE_PORT + 1`) |
| `VB_CADENCE_CSHRC` | ❌ | 远程 Cadence 环境 cshrc 路径 (Spectre 仿真需要) |
| `VB_MENTOR_CSHRC` | ❌ | 远程 Mentor 环境 cshrc 路径 |
| `VB_REMOTE_SCRATCH_ROOT` | ❌ | 远程临时目录根 (默认 `/tmp`) |

### 端口分配算法

```python
def _default_remote_port(username):
    if not username:
        return 65432
    return 65000 + (sum(ord(c) for c in username) % 500)
```

### 状态持久化

- **位置**: `~/.cache/virtuoso_bridge/state.json`
- **内容**: `port`, `tunnel_pid`, `remote_host`, `setup_path`, `started_at`
- **用途**: 跨进程共享隧道状态，支持多脚本复用同一隧道

### 命令日志

- **位置**: `{project_root}/logs/commands.log` 或 `~/.cache/virtuoso_bridge/commands.log`
- **格式**: `YYYY-MM-DD HH:MM:SS [module] message`
- **内容**: 所有 SSH/SCP/隧道命令的完整记录

---

## 9. 项目构建与运行

### 安装

```bash
# 开发模式安装
python -m venv .venv && source .venv/bin/activate
pip install -e ".[dev]"

# 仅运行时依赖
pip install -e .
```

### 依赖

| 依赖 | 版本 | 用途 |
|---|---|---|
| `python-dotenv` | ≥ 1.0 | 加载 `.env` 环境变量 |
| `pydantic` | ≥ 2.0 | 数据模型验证与序列化 |
| `pytest` | ≥ 7 (dev) | 测试框架 |

### 运行时系统依赖

- **OpenSSH**: `ssh`, `scp` 命令必须在 PATH 中
- **tar**: 用于文件传输 (上传/下载)
- **Cadence Virtuoso**: 远程或本地运行中的 Virtuoso 进程
- **Cadence Spectre**: (可选) 仿真功能需要

### CLI 使用

```bash
# 初始化配置
virtuoso-bridge init

# 启动 SSH 隧道
virtuoso-bridge start

# 检查状态
virtuoso-bridge status

# 重启
virtuoso-bridge restart

# 停止
virtuoso-bridge stop
```

### Python API 使用

**远程模式:**

```python
from virtuoso_bridge import VirtuosoClient

client = VirtuosoClient.from_env()
result = client.execute_skill("1+2")
print(result)  # VirtuosoResult(status=SUCCESS, output='3')
```

**本地模式:**

```python
from virtuoso_bridge import VirtuosoClient

bridge = VirtuosoClient.local(port=65432)
bridge.execute_skill("1+2")
```

**版图编辑:**

```python
with client.layout.edit("myLib", "inv") as lay:
    lay.add_rect("M1", "drawing", (0, 0, 1, 0.5))
    lay.add_via_by_name("M1_M2", (0.5, 0.25))
```

**原理图编辑:**

```python
with client.schematic.edit("myLib", "amp") as sch:
    sch.add_instance("analogLib", "res", (0, 0), name="R1")
    sch.add_wire([(0.5, 0), (2, 0)])
    sch.add_pin("VIN", (-1, 0))
```

**Spectre 仿真:**

```python
from virtuoso_bridge import SpectreSimulator

sim = SpectreSimulator.from_env()
result = sim.run_simulation(Path("tb.scs"), {"include_files": [...]})
print(result.data)  # {"time": [...], "VOUT": [...], ...}
```

### 测试

```bash
pytest
```

---

## 10. 示例与技能文件

### 示例分类

| 目录 | 示例数 | 说明 |
|---|---|---|
| `examples/01_virtuoso/basic/` | 4 | 基础操作: 执行 SKILL、加载 IL、列出 Cell、截图 |
| `examples/01_virtuoso/layout/` | 10 | 版图: 创建/读取/删除/清空/多边形/Via/总线布线 |
| `examples/01_virtuoso/schematic/` | 7 | 原理图: 创建 RC 电路、读连接性、导出 CDL、重命名/删除实例 |
| `examples/02_spectre/` | 4 | 仿真: 瞬态、DC+AC、Verilog-A ADC/DAC、PSS+Pnoise |

### AI Agent 技能文件

| 文件 | 说明 |
|---|---|
| `skills/virtuoso/SKILL.md` | Virtuoso 操作技能定义 (SKILL 执行、版图/原理图编辑) |
| `skills/virtuoso/references/layout.md` | 版图 API 参考 |
| `skills/virtuoso/references/schematic.md` | 原理图 API 参考 |
| `skills/spectre/SKILL.md` | Spectre 仿真技能定义 |
| `skills/optimizer/SKILL.md` | 参数优化技能定义 |

---

> 本文档基于 virtuoso-bridge v0.1.0 源码自动分析生成。
