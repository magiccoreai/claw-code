# CosmoCube Agent 架构 4+1 视图分析

本文用 4+1 视图梳理 `cosmocube` 的 agent 架构，目标是帮助系统性理解这个项目如何把 CLI、模型 provider、会话状态、工具执行、权限控制、插件和 MCP 组合成一个本地 agent harness。

代码入口以 `rust/` 为准。顶层 `src/` 与 `tests/` 是参考/辅助空间，当前产品运行面主要是 Rust workspace。

## 0. 总览

`cosmocube` 是一个本地 CLI agent harness。用户通过 `cosmocube` 输入任务，CLI 将输入转换为会话消息，调用上游模型 provider。模型可以直接回复文本，也可以发起 tool use。工具调用经过权限策略、hook、插件/MCP 扩展层和具体工具执行器，结果写回 session，并再次发送给模型，直到模型停止请求工具并完成回答。

核心链路可以概括为：

```mermaid
flowchart LR
    User["用户 / Shell"] --> CLI["cosmocube CLI\ncosmocube-cli"]
    CLI --> Runtime["ConversationRuntime\nruntime"]
    Runtime --> Provider["ProviderClient\napi"]
    Provider --> Model["Anthropic / OpenAI-compatible / xAI / DashScope"]
    Model --> Provider
    Provider --> Runtime
    Runtime --> Policy["PermissionPolicy + Hooks"]
    Policy --> Executor["CliToolExecutor"]
    Executor --> Registry["GlobalToolRegistry"]
    Registry --> Builtins["内置工具\nbash/read/write/grep/..."]
    Registry --> Plugins["插件工具"]
    Registry --> MCP["MCP Runtime Tools"]
    Builtins --> Runtime
    Plugins --> Runtime
    MCP --> Runtime
    Runtime --> Session["Session JSONL\n.cosmocube/sessions"]
    Runtime --> CLI
```

主要模块：

| crate | 架构职责 |
|---|---|
| `cosmocube-cli` | CLI 二进制 `cosmocube`，参数解析、REPL、输出渲染、runtime 组装、slash command 分发 |
| `runtime` | 会话、对话循环、权限策略、配置、prompt 组装、MCP、sandbox、worker/task 状态、压缩和使用量 |
| `api` | provider 抽象、Anthropic 与 OpenAI-compatible 客户端、SSE/streaming、请求/响应类型 |
| `tools` | 内置工具 registry 与执行逻辑，技能、web、worker/task、MCP 工具搜索等 |
| `plugins` | 插件 manifest、插件工具、生命周期、hook 聚合 |
| `commands` | slash command registry、解析和帮助文本 |
| `telemetry` | session trace、HTTP/provider 事件、请求 profile |
| `mock-anthropic-service` | 测试用 Anthropic-compatible mock 服务 |
| `compat-harness` | 与上游/参考实现做 manifest/parity 的辅助 harness |

## 1. Logical View 逻辑视图

逻辑视图关注系统中的抽象、对象和职责分配。这个项目的核心逻辑可以分成六层。

### 1.1 CLI 应用层

位置：`rust/crates/cosmocube-cli/src/main.rs`

CLI 层负责把用户意图转成明确动作：

- `main()` 调用 `run()`，统一处理错误输出。
- `parse_args()` 把命令行解析为 `CliAction`。
- `run()` 对 `CliAction` 做分发：`Prompt`、`Repl`、`Doctor`、`Status`、`Mcp`、`Skills`、`Plugins`、`ResumeSession` 等。
- `run_repl()` 负责交互式循环，读取输入、识别 slash command、处理裸 skill 调用、调用 `LiveCli::run_turn()`。
- `LiveCli` 封装当前模型、权限模式、系统 prompt、runtime、session handle、prompt history。

CLI 层不是单纯的壳。它承担了不少产品体验职责：终端渲染、markdown streaming、权限确认提示、输出 JSON/text 双模式、session resume 命令、doctor/status/sandbox 等本地诊断。

### 1.2 对话运行时层

位置：`rust/crates/runtime/src/conversation.rs`

核心类型是 `ConversationRuntime<C, T>`。它通过两个 trait 解耦模型与工具：

- `ApiClient`: 只要求实现 `stream(ApiRequest) -> Vec<AssistantEvent>`。
- `ToolExecutor`: 只要求实现 `execute(tool_name, input) -> Result<String, ToolError>`。

因此 `runtime` 不依赖具体 Anthropic/OpenAI 客户端，也不依赖具体 CLI 工具执行器。它只知道“模型会返回事件”和“工具能执行字符串 JSON 输入”。

`run_turn()` 是 agent loop 的心脏：

1. 将用户输入写入 `Session`。
2. 组装 `ApiRequest { system_prompt, messages }`。
3. 调用 `api_client.stream()` 获取 `AssistantEvent`。
4. 将 streaming 事件合成为 assistant message。
5. 如果没有 tool use，结束本轮。
6. 如果有 tool use，对每个工具执行：
   - `PreToolUse` hook
   - 权限策略 `PermissionPolicy`
   - `tool_executor.execute()`
   - `PostToolUse` 或 `PostToolUseFailure` hook
   - 写入 tool result message
7. 带着 tool result 再次请求模型，直到模型停止工具调用。
8. 根据 token 使用量触发可选自动 compaction。

这个设计把 agent 的“思考-行动-观察”循环写得很直接：

```mermaid
sequenceDiagram
    participant U as User
    participant R as ConversationRuntime
    participant A as ApiClient
    participant P as PermissionPolicy/Hooks
    participant T as ToolExecutor
    participant S as Session

    U->>R: run_turn(user_input)
    R->>S: push user message
    loop until no tool_use
        R->>A: stream(ApiRequest)
        A-->>R: text/tool_use/usage events
        R->>S: push assistant message
        alt assistant requested tools
            R->>P: pre hook + authorize
            P-->>R: allow/deny
            alt allowed
                R->>T: execute(tool_name, json_input)
                T-->>R: output/error
                R->>P: post hook
            end
            R->>S: push tool_result
        else no tools
            R-->>U: final answer
        end
    end
```

### 1.3 Provider/API 层

位置：

- `rust/crates/api/src/client.rs`
- `rust/crates/api/src/providers/mod.rs`
- `rust/crates/api/src/providers/anthropic.rs`
- `rust/crates/api/src/providers/openai_compat.rs`
- `rust/crates/api/src/types.rs`

`api` crate 把不同模型厂商抽象成统一的 `ProviderClient`：

```rust
pub enum ProviderClient {
    Anthropic(AnthropicClient),
    Xai(OpenAiCompatClient),
    OpenAi(OpenAiCompatClient),
}
```

Provider 选择基于模型名和环境变量：

- `claude*` 或 `opus/sonnet/haiku` -> Anthropic
- `grok*` -> xAI
- `openai/*`、`gpt-*` -> OpenAI-compatible
- `qwen/*`、`qwen-*`、`kimi/*`、`kimi-*` -> DashScope compatible-mode
- 否则按 credential 环境变量嗅探，最后 fallback 到 Anthropic

值得注意的是，OpenAI、OpenRouter、Ollama、DashScope、xAI 都可通过 OpenAI-compatible wire format 进入系统。也就是说，agent runtime 只看统一的 `MessageRequest`/`StreamEvent`，而 provider 层负责协议差异。

### 1.4 工具系统层

位置：`rust/crates/tools/src/lib.rs`

工具系统由 `GlobalToolRegistry` 管理，它合并三类工具：

- 内置工具：`bash`、`read_file`、`write_file`、`edit_file`、`glob_search`、`grep_search`、`WebFetch`、`Skill`、`ToolSearch`、task/worker/team/cron 等。
- 插件工具：由 plugin manifest 声明，运行外部命令。
- runtime/MCP 工具：运行时发现的 MCP tools/resources，通过 `MCPTool`、`ListMcpResourcesTool`、`ReadMcpResourceTool` 等入口访问。

工具 registry 同时负责：

- 提供 tool definitions 给模型。
- 标注每个工具所需的 `PermissionMode`。
- 处理 `--allowedTools` allowlist。
- 防止插件工具与内置工具重名。
- 提供 `ToolSearch`，让模型按关键词发现 deferred/specialized tools。

CLI 中的 `CliToolExecutor` 是 `runtime::ToolExecutor` 的具体实现。它把模型传来的 tool name 和 JSON input 转成 registry 执行，必要时进入 MCP runtime state，并把结果渲染到终端。

### 1.5 状态与配置层

位置：

- `rust/crates/runtime/src/session.rs`
- `rust/crates/runtime/src/session_control.rs`
- `rust/crates/runtime/src/config.rs`
- `rust/crates/runtime/src/prompt.rs`

`Session` 是对话状态的核心数据结构，保存：

- session id
- 创建/更新时间
- messages
- compaction summary
- fork 信息
- workspace root
- prompt history
- model
- last health check

消息内容是结构化块：

- `Text`
- `ToolUse`
- `ToolResult`

这让 session 能完整表达一次 tool roundtrip，而不仅仅是一串文本日志。

配置由 `ConfigLoader` 读取并深度合并，顺序为：

1. 用户级 `.cosmocube.json`
2. 用户级 `.config/cosmocube/settings.json`
3. 项目级 `.cosmocube.json`
4. 项目级 `.cosmocube/settings.json`
5. 项目级 `.cosmocube/settings.local.json`

配置被解析为 `RuntimeFeatureConfig`，其中包括 hooks、plugins、MCP、OAuth、model aliases、permission mode、permission rules、sandbox、provider fallback、trusted roots。

### 1.6 扩展层：插件、Hooks、MCP、Skills

插件位置：`rust/crates/plugins/src/lib.rs`

插件 manifest 可以声明：

- metadata
- permissions
- hooks
- lifecycle init/shutdown
- tools
- commands

Hook 有三类：

- `PreToolUse`
- `PostToolUse`
- `PostToolUseFailure`

runtime 的 `ConversationRuntime` 会在工具执行前后调用 hook。pre hook 可以修改输入、拒绝工具调用或要求额外审批；post hook 可以追加反馈或把结果标记为失败。

MCP 位置：

- `rust/crates/runtime/src/mcp_stdio.rs`
- `rust/crates/runtime/src/mcp_tool_bridge.rs`
- `rust/crates/runtime/src/mcp_lifecycle_hardened.rs`

MCP 支持 stdio、SSE、HTTP、WebSocket、SDK、managed proxy 等配置形态。运行时会发现 MCP 工具和资源，将它们暴露给 `GlobalToolRegistry`，并通过 `RuntimeMcpState` 进行调用和生命周期管理。

Skill 逻辑在 `tools` crate 中。它扫描项目/用户/legacy command 目录，把 skill 或 command 转为可供 agent 使用的工具结果。

## 2. Development View 开发视图

开发视图关注代码如何组织、编译和演进。

### 2.1 Workspace 结构

```text
rust/
  Cargo.toml
  Cargo.lock
  crates/
    api/
    commands/
    compat-harness/
    mock-anthropic-service/
    plugins/
    runtime/
    cosmocube-cli/
    telemetry/
    tools/
```

workspace 根 `Cargo.toml` 是 virtual manifest，实际二进制在：

```text
rust/crates/cosmocube-cli/Cargo.toml
[[bin]]
name = "cosmocube"
path = "src/main.rs"
```

因此安装要用：

```powershell
cargo install --path rust\crates\cosmocube-cli --force
```

而不是在 `rust/` 根目录直接 `cargo install --path .`。

### 2.2 编译依赖方向

大致依赖方向如下：

```mermaid
flowchart TB
    CLI["cosmocube-cli"]
    Tools["tools"]
    Runtime["runtime"]
    API["api"]
    Plugins["plugins"]
    Commands["commands"]
    Telemetry["telemetry"]
    Mock["mock-anthropic-service"]
    Compat["compat-harness"]

    CLI --> API
    CLI --> Runtime
    CLI --> Tools
    CLI --> Plugins
    CLI --> Commands
    CLI --> Compat

    Tools --> API
    Tools --> Runtime
    Tools --> Plugins
    Tools --> Commands

    API --> Runtime
    API --> Telemetry
    Runtime --> Plugins
    Runtime --> Telemetry
    Mock --> API
```

一个比较有趣的点是：`runtime` 定义了抽象 trait，但 `api` 依赖 `runtime` 的类型，`tools` 也依赖 `api` 和 `runtime`。这说明它不是纯六边形架构，而是“runtime 类型为中心”的 Rust workspace。实际解耦点在 trait 和 enum 层，而不是 crate 依赖完全反转。

### 2.3 主要源码入口

| 关注点 | 文件 |
|---|---|
| CLI 分发 | `rust/crates/cosmocube-cli/src/main.rs` |
| REPL | `rust/crates/cosmocube-cli/src/input.rs` 与 `main.rs::run_repl` |
| 终端 markdown 渲染 | `rust/crates/cosmocube-cli/src/render.rs` |
| 对话循环 | `rust/crates/runtime/src/conversation.rs` |
| 会话持久化 | `rust/crates/runtime/src/session.rs`、`session_control.rs` |
| 配置加载 | `rust/crates/runtime/src/config.rs` |
| 系统 prompt | `rust/crates/runtime/src/prompt.rs` |
| 权限策略 | `rust/crates/runtime/src/permissions.rs`、`permission_enforcer.rs` |
| provider 路由 | `rust/crates/api/src/client.rs`、`providers/mod.rs` |
| Anthropic client | `rust/crates/api/src/providers/anthropic.rs` |
| OpenAI-compatible client | `rust/crates/api/src/providers/openai_compat.rs` |
| 工具 registry | `rust/crates/tools/src/lib.rs` |
| 文件/命令底层执行 | `rust/crates/runtime/src/file_ops.rs`、`bash.rs` |
| 插件 | `rust/crates/plugins/src/lib.rs` |
| hooks | `rust/crates/runtime/src/hooks.rs`、`rust/crates/plugins/src/hooks.rs` |
| MCP | `rust/crates/runtime/src/mcp_stdio.rs`、`mcp_tool_bridge.rs` |
| mock harness | `rust/crates/mock-anthropic-service/` |

### 2.4 代码风格与演进痕迹

这个项目正在快速移植/追平 Claude Code 类似能力，因此有几个明显特征：

- `cosmocube-cli/src/main.rs` 很大，承担了 CLI、REPL、runtime build、渲染辅助、resume 命令等很多职责。
- `runtime` 更像稳定内核，抽象较清晰，导出大量 runtime primitives。
- `tools/src/lib.rs` 也很大，说明工具面还处于集中注册和集中执行阶段。
- `ROADMAP.md`、`PARITY.md` 与测试中有大量 parity/harness 线索，项目重点不是只做一个 demo，而是追求与参考实现的行为兼容。

学习时建议先读：

1. `rust/crates/runtime/src/conversation.rs`
2. `rust/crates/cosmocube-cli/src/main.rs` 中 `run()`、`run_repl()`、`build_runtime_with_plugin_state()`、`AnthropicRuntimeClient`、`CliToolExecutor`
3. `rust/crates/api/src/client.rs`
4. `rust/crates/tools/src/lib.rs` 中 `mvp_tool_specs()`、`execute_tool_with_enforcer()`
5. `rust/crates/runtime/src/session.rs`

## 3. Process View 进程/运行时视图

进程视图关注运行时线程、异步任务、外部进程、流式交互和同步边界。

### 3.1 单次 prompt 的运行路径

```mermaid
sequenceDiagram
    participant Shell
    participant CLI as cosmocube run()
    participant Live as LiveCli
    participant Runtime as ConversationRuntime
    participant Client as AnthropicRuntimeClient
    participant Provider as Provider API
    participant Exec as CliToolExecutor

    Shell->>CLI: cosmocube --model ... prompt "..."
    CLI->>Live: LiveCli::new()
    Live->>Runtime: build_runtime()
    CLI->>Live: run_turn_with_output()
    Live->>Runtime: run_turn(prompt, prompter)
    Runtime->>Client: stream(ApiRequest)
    Client->>Provider: stream_message(MessageRequest)
    Provider-->>Client: SSE/stream events
    Client-->>Runtime: AssistantEvent list
    alt tool_use exists
        Runtime->>Exec: execute(tool_name, input)
        Exec-->>Runtime: tool output
        Runtime->>Client: stream(ApiRequest with tool_result)
    end
    Runtime-->>Live: TurnSummary
    Live-->>Shell: rendered text / JSON
```

`AnthropicRuntimeClient` 内部持有一个 `tokio::runtime::Runtime`。外层 `ConversationRuntime::run_turn()` 是同步函数，provider streaming 是 async，因此 CLI adapter 用 `runtime.block_on(...)` 桥接。

### 3.2 Streaming 事件处理

`AnthropicRuntimeClient::consume_stream()` 把 provider stream 映射为 runtime event：

- `TextDelta` -> 终端增量 markdown 渲染，同时记录 `AssistantEvent::TextDelta`
- `InputJsonDelta` -> 累积工具 JSON input
- `ContentBlockStop` -> 完成一个 tool_use block，输出工具开始提示，记录 `AssistantEvent::ToolUse`
- `MessageDelta` -> usage token
- `MessageStop` -> 结束

如果 streaming 没有正常 `MessageStop`，但已经收到文本或工具事件，会补一个 stop。若 stream 失败或没有 stop，还会 fallback 到非 stream `send_message()`。

工具之后的模型续写有一个特殊保护：如果请求最后是 tool result，第一次 stream 可以启用 post-tool stall timeout。超时后会重发同一请求作为 continuation nudge。

### 3.3 工具执行进程

工具执行分三类：

| 类型 | 运行方式 |
|---|---|
| 内置文件/搜索工具 | Rust 函数直接执行 |
| `bash`/shell | 通过 `runtime::execute_bash` 启动子进程，支持 timeout/background |
| 插件工具/hooks | 根据 plugin manifest 或 hook 配置启动外部命令 |
| MCP tools | 通过 MCP manager 与外部 MCP server 通信 |
| worker/task | 内存 registry + worker boot 状态机，部分路径会启动/观察外部 worker 进程 |

`tools` 中存在多个全局 registry，使用 `OnceLock` 初始化：

- LSP registry
- MCP tool registry
- team registry
- cron registry
- task registry
- worker registry

这意味着它的运行时状态有一部分是进程级单例，不完全只在 session 文件里。学习和调试时要注意测试隔离和进程生命周期。

### 3.4 Hook 与权限的运行顺序

工具调用前后的实际顺序是：

1. `PreToolUse` hook
2. hook 可能修改 input、deny、ask、allow
3. `PermissionPolicy::authorize_with_context`
4. 工具执行
5. 成功走 `PostToolUse`
6. 失败走 `PostToolUseFailure`
7. hook feedback 合并进 tool result
8. tool result 写回 session

权限模式：

- `read-only`
- `workspace-write`
- `danger-full-access`
- `prompt`
- `allow`

工具本身有 required permission。文件写入还会检查 workspace 边界，bash 会做命令级粗分类。`prompt` 模式会交给 CLI 的 `CliPermissionPrompter` 与用户交互。

### 3.5 MCP 生命周期

MCP 运行时大致是：

1. `ConfigLoader` 读入 MCP server 配置。
2. `build_runtime_plugin_state_with_loader()` 创建 MCP state。
3. `McpServerManager` 初始化 server，发现 tools/resources。
4. 发现结果变成 `RuntimeToolDefinition` 注入 `GlobalToolRegistry`。
5. 模型调用 MCP tool 时，`CliToolExecutor` 发现它是 runtime tool，进入 `RuntimeMcpState` 调用。
6. `BuiltRuntime::drop()` 或显式 shutdown 时关闭 MCP 和 plugin lifecycle。

MCP 支持 degraded report：某些 server 失败时，工具搜索和状态报告仍可结构化暴露失败信息，而不是让整个 CLI 启动失败。

## 4. Physical View 物理/部署视图

物理视图关注二进制、配置文件、会话文件、环境变量、外部服务和本地工具。

### 4.1 本地部署单元

主要产物：

```text
cosmocube.exe
```

本机当前安装路径：

```text
D:\tools\cargo\bin\cosmocube.exe
```

源码构建产物：

```text
D:\Project\AI\agents\cosmocube\rust\target\debug\cosmocube.exe
D:\Project\AI\agents\cosmocube\rust\target\release\cosmocube.exe
```

该项目本身不要求常驻 server。典型部署是一个本地 CLI 进程，每次 prompt 或 REPL 启动时读取配置、连接 provider、执行工具。

### 4.2 外部依赖

运行时外部依赖主要是：

- 模型 provider API
  - Anthropic Messages API
  - OpenAI-compatible `/v1/chat/completions`
  - xAI
  - DashScope compatible-mode
  - OpenRouter/Ollama 等兼容服务
- 本地 shell 和命令行工具
- Git
- 可选 MCP servers
- 可选插件命令
- 可选 LSP/server 进程

Windows 构建依赖：

- Rust GNU toolchain
- MSYS2 MinGW GCC/binutils

### 4.3 配置文件与状态文件

重要文件/目录：

| 路径 | 作用 |
|---|---|
| `.cosmocube.json` | 项目级配置 |
| `.cosmocube/settings.json` | 项目级详细配置 |
| `.cosmocube/settings.local.json` | 本地覆盖配置，适合机器私有设置 |
| `.cosmocube/sessions/*.jsonl` | 会话持久化 |
| `.cosmocube/worker-state.json` | worker 状态 |
| `CLAUDE.md` | 项目记忆/系统提示上下文 |
| `.claude/`、`.codex/` | 兼容/legacy 查找路径 |

session 是 JSONL 形式，适合 append 和增量恢复。文件过大时会 rotate。

### 4.4 环境变量

模型相关：

| Provider | Key | Base URL |
|---|---|---|
| Anthropic | `ANTHROPIC_API_KEY` 或 `ANTHROPIC_AUTH_TOKEN` | `ANTHROPIC_BASE_URL` |
| OpenAI-compatible | `OPENAI_API_KEY` | `OPENAI_BASE_URL` |
| xAI | `XAI_API_KEY` | `XAI_BASE_URL` |
| DashScope | `DASHSCOPE_API_KEY` | `DASHSCOPE_BASE_URL` |

其他：

- `ANTHROPIC_MODEL`: 默认模型来源之一
- `CODEX_HOME`: legacy skill/command 查找根
- `HTTP_PROXY`、`HTTPS_PROXY`、`NO_PROXY`: provider HTTP 代理
- `CLAUDE_CODE_AUTO_COMPACT_INPUT_TOKENS`: 自动 compaction 阈值

### 4.5 Windows 物理限制

`doctor` 在 Windows 原生环境会提示 sandbox namespace 不可用。这不是构建失败，而是因为 Linux namespace isolation 依赖 `unshare`。在 Windows 下仍有 permission policy 和 workspace write boundary，但没有 Linux namespace 级隔离。

## 5. +1 Scenarios 场景视图

场景视图用关键用例把前四个视图串起来。

### 场景 A：普通一次性 prompt

命令：

```powershell
D:\tools\cargo\bin\cosmocube.exe --model qwen/qwen3-coder-plus prompt "hello"
```

路径：

1. `parse_args()` -> `CliAction::Prompt`
2. `LiveCli::new()` 构建 session、system prompt、runtime
3. `ProviderClient` 根据 `qwen/` 前缀选择 DashScope/OpenAI-compatible
4. `ConversationRuntime::run_turn()`
5. provider 返回文本
6. CLI streaming 渲染输出
7. session 写入 `.cosmocube/sessions`

关键理解：模型 provider 的差异在 `api` 层被抹平；runtime 只看到 `AssistantEvent`。

### 场景 B：模型请求读取文件

用户：

```text
总结 rust/crates/runtime/src/conversation.rs
```

可能路径：

1. 模型返回 `ToolUse { name: "read_file", input: {"path": "..."} }`
2. `ConversationRuntime` 执行 pre hook
3. `PermissionPolicy` 判断 `read_file` 需要 `read-only`
4. `CliToolExecutor` 调用 `GlobalToolRegistry::execute`
5. `tools::run_read_file()` 调用 `runtime::read_file`
6. tool result 写入 session
7. 模型收到文件内容并生成总结

这是最标准的 agent tool roundtrip。

### 场景 C：写文件被权限拦截

命令：

```powershell
cosmocube --permission-mode read-only --allowedTools write_file prompt "创建 test.txt"
```

路径：

1. 模型请求 `write_file`
2. `PermissionPolicy` 发现 active mode 是 `read-only`
3. required mode 是 `workspace-write`
4. 返回 deny
5. runtime 生成 error tool_result，而不是实际写文件
6. 模型根据错误继续回复

关键理解：权限拒绝也是一种 tool result，会回到模型上下文，而不是直接崩溃。

### 场景 D：REPL 中 slash command

输入：

```text
/doctor
```

路径：

1. `run_repl()` 读入一行
2. `SlashCommand::parse()`
3. `LiveCli::handle_repl_command()`
4. 执行本地 doctor/status/config 等逻辑
5. 不进入 provider，也不消耗模型 token

关键理解：slash commands 是 CLI 本地控制面，和普通自然语言 prompt 是两条路径。

### 场景 E：MCP 工具调用

配置了 MCP server 后：

1. runtime build 阶段初始化 MCP manager
2. list tools/resources
3. 将 MCP tools 注入 `GlobalToolRegistry`
4. 模型通过 `mcp__server__tool` 或 `MCPTool` 调用
5. `CliToolExecutor::execute_runtime_tool()` 进入 `RuntimeMcpState`
6. MCP manager 发 JSON-RPC `tools/call`
7. 结果转换为 tool result

关键理解：MCP 不是独立 agent loop，而是被映射为工具系统的一部分。

### 场景 F：插件工具和 hook

插件 manifest 声明一个工具和 hook：

1. `PluginManager` 发现并加载插件
2. `PluginRegistry` 聚合 hook 和 plugin tool
3. `GlobalToolRegistry::with_plugin_tools()` 合并工具
4. runtime tool call 前后执行 hook
5. 插件工具作为外部 command 执行

关键理解：插件工具扩展的是工具面，hook 扩展的是工具调用生命周期。

### 场景 G：Session resume 和 compact

输入：

```powershell
cosmocube --resume latest /status /compact
```

路径：

1. `parse_resume_args()` 定位 session
2. `SessionStore`/`Session::load_from_path()` 加载 JSONL
3. 对 slash command 做 resume-safe 分发
4. `/compact` 调用 runtime compaction 逻辑
5. 更新 session 文件

关键理解：resume 命令可以不进入 REPL，也不一定调用 provider。

## 6. 架构评价

### 优点

- Agent loop 抽象清楚：`ConversationRuntime` 将 provider 和 tools 通过 trait 解耦。
- 工具结果结构化持久化，支持恢复、导出、压缩和 parity 测试。
- Provider routing 比较实用，支持 Anthropic 与 OpenAI-compatible 生态。
- 权限、hook、插件、MCP 都挂在 tool lifecycle 上，扩展点统一。
- 测试思路成熟，有 mock Anthropic service 和 parity scenarios。
- 本地诊断命令丰富，`doctor/status/sandbox/config` 对运维友好。

### 风险和复杂点

- `cosmocube-cli/src/main.rs` 和 `tools/src/lib.rs` 过大，长期维护会吃力。
- 一部分运行时状态使用进程级 global registry，测试隔离和多 session 并发需要持续小心。
- Windows 上没有 Linux namespace sandbox，安全边界主要依赖 permission policy。
- provider 抽象统一了事件，但不同厂商 tool calling、reasoning、streaming 细节仍可能有兼容坑。
- 插件和 hook 执行外部命令，能力强但也扩大了权限和调试复杂度。
- `runtime`、`api`、`tools` 的依赖边界不是完全反转，未来拆分时需要注意循环概念依赖。

### 学习路线建议

1. 先读 `ConversationRuntime::run_turn()`，理解 agent loop。
2. 再读 `AnthropicRuntimeClient::stream()` 和 `consume_stream()`，理解 provider streaming 如何转成 runtime event。
3. 读 `GlobalToolRegistry` 与 `CliToolExecutor`，理解工具定义、allowlist、MCP runtime tool。
4. 读 `PermissionPolicy`，理解权限如何从 mode/rule/hook/propmter 组合出来。
5. 读 `Session`，理解为什么 tool use/result 要结构化保存。
6. 最后读 plugin 和 MCP，这两块是扩展层，不是最小 agent loop 的前置知识。

## 7. 一句话心智模型

`cosmocube` 的核心不是“一个聊天 CLI”，而是一个本地可扩展 agent kernel：CLI 负责交互和组装，runtime 负责 agent loop，api 负责模型协议，tools/plugins/MCP 负责行动能力，session/config/permissions 负责让这些行动可恢复、可约束、可审计。
