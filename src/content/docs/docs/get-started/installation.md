---
title: 安装 Langflow
description: 用桌面版、Docker 或 Python 包（uv）安装并启动 Langflow。
sidebar:
  order: 2
---

Langflow 提供多种安装方式，按你的场景选一种即可。完整的升级与回滚步骤见[安装与运行 Langflow OSS Python 包](https://docs.langflow.org/get-started-installation#install-and-run-the-langflow-oss-python-package)。

## 桌面版（推荐，零配置）

Langflow Desktop 是独立应用，帮你省去依赖管理和升级的麻烦。注意桌面版有少数功能不可用，例如 Shareable Playground 与 Voice Mode。

**macOS（需 macOS 13 及以上）**

1. 打开 [Langflow Desktop 页面](https://www.langflow.org/desktop)。
2. 点击 **Download Langflow**，填写联系信息后下载。
3. 挂载并安装应用。
4. 打开应用，按[快速上手](/docs/get-started/quickstart/)创建第一个 Flow。

**Windows**

1. 打开 [Langflow Desktop 页面](https://www.langflow.org/desktop)。
2. 点击 **Download Langflow**，填写联系信息后下载。
3. 在文件资源管理器进入「下载」目录。
4. 双击 `.msi` 文件，按安装向导完成。
5. 打开应用，按[快速上手](/docs/get-started/quickstart/)创建第一个 Flow。

:::caution
Windows 安装可能需要 C++ 编译器。若遇到「C++ Build Tools Required!」错误，按屏幕提示安装 Microsoft C++ Build Tools，或安装 Microsoft Visual Studio。
:::

## Docker

官方镜像让你在隔离容器里运行 Langflow。官方镜像默认要求登录。

1. 安装并启动 Docker。
2. 拉取并运行最新镜像：

   ```bash title="启动 Langflow 容器"
   docker run -p 7860:7860 \
     -e LANGFLOW_AUTO_LOGIN=false \
     -e LANGFLOW_SUPERUSER_PASSWORD=SUPERUSER_PASSWORD \
     langflowai/langflow:latest
   ```

   请把 `SUPERUSER_PASSWORD` 换成一个强密码。

3. 浏览器打开 `http://localhost:7860/` 进入 Langflow。
4. 用用户名 `langflow`（或你配置的 `LANGFLOW_SUPERUSER`）登录。
5. 按[快速上手](/docs/get-started/quickstart/)创建第一个 Flow。

## Python 包（uv）

**前置条件**

- Python 3.11 至 3.14。`langflow` 与 `langflow-base` 不支持 Python 3.15；LFX 与 bundle 包允许 3.15，但该支持仍属实验性质。
- [uv](https://docs.astral.sh/uv/)（包与环境管理器）
- 最低硬件：双核 CPU、2 GB 内存；推荐多核 CPU、至少 4 GB 内存
- 浏览器：推荐 Chrome，非必须

**第一步：创建虚拟环境**

Linux / macOS：

```bash
uv venv langflow-env
source langflow-env/bin/activate
```

Windows：

```powershell
uv venv langflow-env
langflow-env\Scripts\activate
```

退出环境用 `deactivate`。

**第二步：安装 Langflow**

```bash
uv pip install langflow
```

这会装上可运行的应用以及精选的各家 provider 扩展。若只要 UI 与 API、不需要 provider 扩展，可装精简包 `langflow-base`。两个包都通过 `langflow` 命令运行；从 1.12 起两个包版本号一致，且 `langflow-base` 不提供同名可执行文件。

**第三步：设置超级管理员密码**

自 Langflow 1.13 起，官方发行包默认关闭自动登录。创建 `.env` 文件：

```text
LANGFLOW_AUTO_LOGIN=false
LANGFLOW_SUPERUSER_PASSWORD=YOUR_SUPERUSER_PASSWORD
```

**第四步：启动并验证**

```bash
uv run langflow run --env-file .env
```

`--env-file` 会加载该文件，并覆盖环境中已设置的变量。如果 `LANGFLOW_SUPERUSER_PASSWORD` 已在环境里导出，直接运行 `uv run langflow run` 即可。

首次启动可能需要几分钟。浏览器打开 `http://127.0.0.1:7860`，用用户名 `langflow`（或你配置的 `LANGFLOW_SUPERUSER`）登录，确认本地实例已运行。

**版本管理**

```bash
uv pip install langflow -U                 # 升级到最新（先备份数据）
uv pip install langflow==1.4.22            # 安装指定版本
uv pip install langflow --force-reinstall  # 连同依赖强制重装
```

:::caution
从 1.11.x 升级到 1.14 时，不要直接原地升级：`-U` 和 `--force-reinstall` 都不会移除已不再需要的 provider 包，可能留下不兼容的依赖。请按官方[从 1.11.x 升级](https://docs.langflow.org/get-started-installation#upgrade-from-langflow-111)步骤，在新目录创建环境后再迁移数据。

从自动登录的安装升级时，还要先把现有账户准备好密码登录。`LANGFLOW_SUPERUSER_PASSWORD` 不会替换该账户已生成的密码。具体见[从自动登录升级](https://docs.langflow.org/api-keys-and-authentication#upgrade-from-auto-login)。
:::

从 1.12 起，`langflow`、`langflow-base`、`lfx` 三个核心包使用同一版本号。降级时要把三者一起固定，只固定 `langflow` 可能装上更新的后端或执行引擎。需要完整 provider 集合时，在新环境安装 `langflow[bundles]`；PostgreSQL 场景用 `langflow[bundles,postgresql]`，并用 `uv pip check` 检查依赖。

回滚旧版本前，先停止 Langflow，并恢复用目标版本备份的数据库与应用文件。仅降级安装包不会撤销数据库迁移。旧版提供 `langflow check-integrity` 时，用该版本运行一次，再开放访问。

## 下一步

- [快速上手](/docs/get-started/quickstart/)：几分钟构建并运行第一个 Flow。
- [构建 Flows](/docs/concepts/flows/)：了解流程的构造方式。
