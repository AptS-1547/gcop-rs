# 配置指南

## 配置文件层级

gcop-rs 支持两级 TOML 配置来源：

### 用户级配置

这是你的个人配置（通常包含 API key）：

| 平台 | 位置 |
|------|------|
| Linux | `~/.config/gcop/config.toml` |
| macOS | `~/Library/Application Support/gcop/config.toml` |
| Windows | `%APPDATA%\gcop\config\config.toml` |

### 项目级配置（可选）

仓库内团队共享配置：

| 范围 | 位置 |
|------|------|
| 项目 | `<repo>/.gcop/config.toml` |

`gcop-rs` 会先沿当前目录向上找到最近的 `.git` 边界作为仓库根目录，然后只读取该根目录下的 `<repo>/.gcop/config.toml`。

### 生效优先级（高 → 低）

1. CI 覆盖（`CI=1` + `GCOP_CI_*`）
2. 环境变量覆盖（`GCOP__*`）
3. 项目级配置（`.gcop/config.toml`）
4. 用户级配置（上表平台路径）
5. 内置默认值

所有配置文件都**可选**，缺失项会回退到更低优先级来源或默认值。

## 快速设置

**推荐：使用 init 命令**

```bash
gcop-rs init
gcop-rs init --project   # 可选：为团队共享设置创建 .gcop/config.toml
```

`gcop-rs init` 会在平台对应位置创建用户级配置。
`gcop-rs init --project` 会在当前 Git 仓库根目录创建 `.gcop/config.toml`。

**手动设置：**

Linux:
```bash
mkdir -p ~/.config/gcop
cp examples/config.toml.example ~/.config/gcop/config.toml
```

macOS:
```bash
mkdir -p ~/Library/Application\ Support/gcop
cp examples/config.toml.example ~/Library/Application\ Support/gcop/config.toml
```

Windows (PowerShell):
```powershell
New-Item -ItemType Directory -Force -Path "$env:APPDATA\gcop\config"
Copy-Item examples\config.toml.example "$env:APPDATA\gcop\config\config.toml"
```

然后编辑配置文件添加你的 API key。

## 基础配置

使用 Claude API 的最小配置：

```toml
[llm]
default_provider = "claude"

[llm.providers.claude]
api_key = "sk-ant-your-key-here"
model = "claude-sonnet-4-5-20250929"
```

## 完整配置示例

```toml
# LLM 配置
[llm]
default_provider = "claude"
# fallback_providers = ["openai", "gemini", "ollama"]  # 主 provider 失败时自动切换
max_diff_size = 102400  # 截断前的最大 diff 字节数（适用于 commit/review/hook 的非 split 流程）
stream_transport = true  # 支持 SSE 的 provider 使用流式 HTTP，即使调用方只收集最终文本

# Claude Provider
[llm.providers.claude]
api_key = "sk-ant-your-key"
endpoint = "https://api.anthropic.com"
model = "claude-sonnet-4-5-20250929"
temperature = 0.3
max_tokens = 2000

# OpenAI Provider
[llm.providers.openai]
api_style = "openai"  # 内置 provider 可省略；会从名称推断
api_key = "sk-your-openai-key"
endpoint = "https://api.openai.com"
model = "gpt-4o-mini"
temperature = 0.3
# strip_thinking = true      # 可选：移除 <thinking>...</thinking> / <think>...</think> 块

# OpenAI Responses API
[llm.providers.openai-response]
api_style = "openai-response"
api_key = "sk-your-openai-key"
endpoint = "https://api.openai.com"
model = "gpt-4o-mini"

# Ollama Provider（本地）
[llm.providers.ollama]
endpoint = "http://localhost:11434"
model = "llama3.2"

# Gemini Provider
[llm.providers.gemini]
api_key = "AIza-your-gemini-key"
model = "gemini-3-flash-preview"

# Commit 行为
[commit]
show_diff_preview = true
allow_edit = true
split = false  # true 表示默认启用原子拆分提交模式
max_retries = 10

# 可选：提交规范引导（prompt 层）
[commit.convention]
style = "conventional"  # conventional | gitmoji | custom
types = ["feat", "fix", "docs", "refactor", "test", "chore"]
template = "{type}({scope}): {subject}"  # style = "custom" 时常用
extra_prompt = "Commit subject should be in English"

# Review 设置
[review]
min_severity = "info"  # critical | warning | info（仅 text 输出生效）

# UI 设置
[ui]
colored = true
streaming = true  # 在交互式 commit 中实时渲染 SSE 增量
language = "en"  # 可选：强制 UI 语言（如 "en"、"zh-CN"）

# `stream_transport` 控制 HTTP SSE；`ui.streaming` 只控制实时渲染。
# Ollama 不支持 SSE，会使用缓冲响应。

# 网络设置
[network]
request_timeout = 120    # HTTP 请求超时（秒）
connect_timeout = 10     # HTTP 连接超时（秒）
max_retries = 3          # API 请求失败时的最大重试次数
retry_delay_ms = 1000    # 初始重试延迟（毫秒，指数退避）
max_retry_delay_ms = 60000  # 最大重试延迟，也作为 Retry-After 头的上限

# 文件设置
[file]
max_size = 10485760      # `review file <PATH>` 可读取的最大文件大小（10MB）
lockfile_patterns = ["**/*.lock"]  # 额外 lockfile pattern；发送给 LLM 前只保留摘要

# Workspace 设置（monorepo scope 推断）
[workspace]
enabled = true
members = ["packages/*", "apps/*"]  # 可选：覆盖自动检测
scope_mappings = { "packages/core" = "core", "packages/ui" = "ui" }
```

## 配置选项

### LLM 设置

| 选项 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `default_provider` | String | `"claude"` | 已配置的 provider 名称。设为 `"openai-response"` 即可使用上例中的 Responses API provider。 |
| `fallback_providers` | Array | `[]` | 备用 provider 列表，主 provider 失败时自动切换 |
| `max_diff_size` | Integer | `102400` | 在 commit/review/hook 的非 split 流程中发送给 LLM 的最大 diff 大小（字节）；超出时会截断 |
| `stream_transport` | Boolean | `true` | 对支持的 provider 使用 HTTP SSE；JSON、hook、拆分提交和非交互流程也会收集最终文本。仅在端点拒绝 SSE 时设为 `false` |

### Provider 设置

每个 `[llm.providers.<name>]` 下的 provider 支持：

| 选项 | 类型 | 必需 | 说明 |
|------|------|------|------|
| `api_style` | String | 否 | API 风格：`"claude"`、`"openai"`、`"openai-response"`、`"ollama"` 或 `"gemini"`（未设置时默认使用 provider 名称） |
| `api_key` | String | 是* | 在实例化或验证 provider 时使用的 API key（*Ollama 不需要） |
| `endpoint` | String | 否 | 自定义端点或基础 URL。Claude、OpenAI Chat Completions、OpenAI Responses 和 Ollama 可填写基础 URL 或完整请求 URL。Responses 的请求路径是 `/v1/responses`。Gemini 需要填写基础 URL，gcop-rs 会根据 `model` 拼接请求路径。 |
| `model` | String | 是 | 模型名称 |
| `temperature` | Float | 否 | 温度参数（0.0-2.0）。Claude/OpenAI/Gemini 风格默认 0.3；Ollama 未设置时使用模型默认值 |
| `max_tokens` | Integer | 否 | 最大响应 token 数。Claude 风格默认 2000；OpenAI 风格仅在设置时发送；Ollama 当前会忽略该字段 |
| `strip_thinking` | Boolean | 否 | 从生成的 commit/review 文本中移除 `<thinking>...</thinking>` 与 `<think>...</think>` 块。默认 `false` |
| `extra` | Object | 否 | 额外 provider 参数。未知键会保留；同时会兼容性读取其中的 `max_tokens` / `temperature` |

`gcop-rs` 不会内置模型白名单；只要模型兼容所选 API 形态，就可以直接配置。

### Commit 设置

| 选项 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `show_diff_preview` | Boolean | `true` | 生成前显示 diff 统计 |
| `allow_edit` | Boolean | `true` | 允许编辑生成的消息 |
| `split` | Boolean | `false` | 默认启用原子拆分提交模式（等价于总是传入 `commit --split`） |
| `max_retries` | Integer | `10` | 最大生成尝试次数（包含首次生成） |
| `custom_prompt` | String | 无 | 提交信息生成的自定义 prompt 指令（普通模式：替换基础 commit system prompt；split 模式：作为额外分组指令追加） |
| `convention` | Table | 无 | 可选的提交规范引导，见下方 `[commit.convention]` |

### Commit 规范设置（`[commit.convention]`）

这组配置属于 prompt 层引导，用于影响模型输出，不是硬性校验规则。

| 选项 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `style` | String | `"conventional"` | 规范风格：`"conventional"`、`"gitmoji"` 或 `"custom"` |
| `types` | Array | 无 | 允许的提交类型（主要用于 `conventional` / `custom`） |
| `template` | String | 无 | 自定义模板提示（如 `{type}({scope}): {subject}`） |
| `extra_prompt` | String | 无 | 追加到规范引导后的纯文本说明 |

### Review 设置

| 选项 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `min_severity` | String | `"info"` | **text 输出**下最低显示的严重性：`"critical"`、`"warning"` 或 `"info"` |
| `custom_prompt` | String | 无 | 自定义 system prompt / 指令（用于代码审查） |

### UI 设置

| 选项 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `colored` | Boolean | `true` | 启用彩色输出 |
| `streaming` | Boolean | `true` | 在交互式 commit 中实时渲染已收到的增量；不控制 HTTP 传输方式 |
| `language` | String | `null`（自动） | 强制 UI 语言（如 `"en"`、`"zh-CN"`）；未设置时自动检测 |

> **兼容旧字段：** 旧版配置里可能还包含 `commit.confirm_before_commit`、`review.show_full_diff`、`ui.verbose` 等字段。当前版本会忽略这些字段。
> **关于流式输出：** `llm.stream_transport` 控制 OpenAI、Claude 和 Gemini 风格 API 的 HTTP SSE；`ui.streaming` 只控制交互式 commit 是否以打字机效果渲染增量。Ollama 无论这两个设置如何均使用缓冲响应。

### 网络设置

| 选项 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `request_timeout` | Integer | `120` | HTTP 请求超时（秒） |
| `connect_timeout` | Integer | `10` | HTTP 连接超时（秒） |
| `max_retries` | Integer | `3` | API 请求失败时的最大重试次数 |
| `retry_delay_ms` | Integer | `1000` | 初始重试延迟（毫秒，指数退避） |
| `max_retry_delay_ms` | Integer | `60000` | 最大重试延迟（毫秒），也作为 Retry-After 头的上限 |

### 文件设置

| 选项 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `max_size` | Integer | `10485760` | 使用 `review file <PATH>` 时可读取的最大文件大小（字节，默认: 10MB） |
| `lockfile_patterns` | Array | `[]` | 额外的依赖 lockfile glob pattern；匹配文件的完整 diff 永远不会发送给 LLM |

常见依赖 lockfile 已内置，commit/review/hook prompt 中始终只发送摘要，包括 `Cargo.lock`、`package-lock.json`、`npm-shrinkwrap.json`、`yarn.lock`、`pnpm-lock.yaml`、`poetry.lock`、`Pipfile.lock`、`uv.lock`、`composer.lock`、`Gemfile.lock`、`go.sum`、`go.work.sum`、`bun.lockb`、`bun.lock`、`deno.lock`、`flake.lock`、`conan.lock`、`pubspec.lock`、`mix.lock`、`stack.yaml.lock` 和 `Podfile.lock`。

lockfile 发生变更时，gcop-rs 仍会保留文件名和变更量，例如 `Cargo.lock (+42 -7) [lockfile]`；只省略完整 patch 内容。只有 lockfile 一个文件变更时也是这个行为。

### Workspace 设置

Workspace 设置用于控制 monorepo 检测和 commit scope 推断行为。

| 选项 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `enabled` | Boolean | `true` | 是否启用 workspace 检测与 scope 推断 |
| `members` | Array | 无 | 可选的 member pattern 列表；设置后会跳过自动检测 |
| `scope_mappings` | Object | `{}` | 可选的路径到 scope 重映射（例如 `"packages/core" = "core"`） |

当前自动检测支持 Cargo workspace、pnpm workspace、npm/yarn workspaces、Lerna、Nx 和 Turborepo 结构。

## API Key 配置

### 配置来源

- **用户级配置文件**（平台特定位置，见上方）
- **项目级配置文件**（`.gcop/config.toml`，可选，用于团队共享且不含敏感信息）
- **CI 模式环境变量**（`GCOP_CI_*`，仅在 `CI=1` 时）

当设置 `CI=1` 时，CI 模式 provider 配置会在文件/环境变量加载后生效，并成为最终默认 provider（`ci`）。

### 配置方式

**方式 1: 配置文件（推荐）**

```toml
[llm.providers.claude]
api_key = "sk-ant-your-key"
```

**方式 2: CI 模式环境变量**

```bash
export CI=1
export GCOP_CI_PROVIDER=claude
export GCOP_CI_API_KEY="sk-ant-your-key"
```

### 安全建议

**Linux/macOS:**
- 设置文件权限: `chmod 600 <配置文件路径>`

**所有平台:**
- 不要将**用户级**配置文件提交到 Git（可能包含 API key）
- `.gcop/config.toml` 用于团队共享非敏感配置，可提交到仓库
- 项目级配置不要写入 `api_key`，请使用用户级配置或环境变量

## CI 模式

对于 CI/CD 环境，gcop-rs 提供通过环境变量的简化配置方式。当设置 `CI=1` 时，可以使用 `GCOP_CI_*` 变量配置 provider，无需配置文件。

### 必需变量

| 变量 | 说明 | 示例 |
|------|------|------|
| `CI` | 启用 CI 模式 | `1` |
| `GCOP_CI_PROVIDER` | Provider 类型 | `claude`、`openai`、`openai-response`、`ollama` 或 `gemini` |
| `GCOP_CI_API_KEY` | API key | `sk-ant-...` |

### 可选变量

| 变量 | 说明 | 默认值 |
|------|------|--------|
| `GCOP_CI_MODEL` | 模型名称 | `claude-sonnet-4-5-20250929` (claude)<br>`gpt-4o-mini` (openai/openai-response)<br>`llama3.2` (ollama)<br>`gemini-3-flash-preview` (gemini) |
| `GCOP_CI_ENDPOINT` | 自定义 API 端点 | Provider 默认值 |

### 示例

```bash
#!/bin/bash
# CI 工作流示例

export CI=1
export GCOP_CI_PROVIDER=claude
export GCOP_CI_API_KEY="$SECRET_API_KEY"  # 从 CI secrets 注入
export GCOP_CI_MODEL="claude-sonnet-4-5-20250929"

# 生成 commit message
gcop-rs commit --yes
```

**CI 模式的优势：**
- 无需配置文件 - 所有配置通过环境变量
- Provider 名称自动设为 "ci"
- 简化 GitHub Actions / GitLab CI 集成
- Secrets 可通过 CI/CD 的 secret 管理注入

## 环境变量覆盖（GCOP__*）

除了 CI 模式 provider 环境变量外，gcop-rs 也支持用 `GCOP__` 前缀的环境变量覆盖配置项。

- **优先级**：`GCOP__*` 的优先级高于配置文件与默认值。
- **映射方式**：嵌套配置项使用**双下划线** (`__`) 分隔。
- **说明**：若设置了 `CI=1`，CI 模式 provider 配置会在该阶段后覆盖为最终默认 provider。

**示例**：

```bash
# 关闭彩色与实时流式输出
export GCOP__UI__COLORED=false
export GCOP__UI__STREAMING=false

# 对拒绝流式请求的端点关闭 HTTP SSE
export GCOP__LLM__STREAM_TRANSPORT=false

# 切换默认 provider
export GCOP__LLM__DEFAULT_PROVIDER=openai

# 强制 UI 语言
export GCOP__UI__LANGUAGE=zh-CN
```

### 语言选择优先级

gcop-rs 会按以下顺序决定 UI 语言：

1. 环境变量 `GCOP__UI__LANGUAGE`
2. 配置文件中的 `[ui].language`
3. 系统语言
4. 回退到英文（`en`）

## 命令行覆盖

```bash
# 覆盖 provider
gcop-rs --provider openai commit

# 启用详细模式
gcop-rs -v commit
```

命令行选项优先级高于配置文件。

## 参考

- [Provider 设置](providers.md) - 配置 LLM 提供商
- [Provider 健康检查](provider-health.md) - 验证机制与健康检查端点
- [自定义 Prompt](prompts.md) - 自定义 AI prompts
- [故障排除](troubleshooting.md) - 常见配置问题
