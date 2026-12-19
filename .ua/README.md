# Codex 源码知识图谱

这份图谱覆盖 [`study-notes` 合并后的源码](https://github.com/AManHasNoName12138/codex/tree/bbb47b95d8b25692d782f1b950eccd1689a4a2d2)，包含 **11,304 个文件、79,509 个节点、159,393 条关系**。可以直接按下面的[学习导览](#学习导览)阅读源码，也可以[打开交互式图谱](#打开交互式图谱)搜索符号、查看依赖。

## 这次同步了什么

源仓库 [`openai/codex`](https://github.com/openai/codex/tree/8aedba0c4f5e0f52abb8e49388d9cc8b1f84ec1e) 的 `main` 前进了 2,071 个提交。图谱以合并提交 [bbb47b95](https://github.com/AManHasNoName12138/codex/tree/bbb47b95d8b25692d782f1b950eccd1689a4a2d2) 为基线，其中已包含上游 [8aedba0c](https://github.com/openai/codex/commit/8aedba0c4f5e0f52abb8e49388d9cc8b1f84ec1e) 和分支上原有的学习资料。图谱文件自身由后续提交写入，`meta.json` 与指纹中的提交号均指向被分析的源码。

| 对比项 | 上次图谱 [c0cc9fc8](https://github.com/AManHasNoName12138/codex/tree/c0cc9fc820f62e4dbdde68214dd6d792d6c8a7ee) | 本次图谱 [bbb47b95](https://github.com/AManHasNoName12138/codex/tree/bbb47b95d8b25692d782f1b950eccd1689a4a2d2) |
| --- | ---: | ---: |
| 分析文件 | 10,183 | 11,304 |
| 节点 | 68,121 | 79,509 |
| 关系 | 129,845 | 159,393 |
| Rust 工作区成员 | 169 | 177 |

节点和关系数量还受解析及审查规则影响。要核对新增的 crate，请看 [Cargo 工作区清单](../codex-rs/Cargo.toml)。本次可优先阅读以下变化。

- [远程应用服务客户端](../codex-rs/app-server-remote-client/src/lib.rs)集中提供连接类型、事件和 WebSocket 编解码。可以对照[进程内客户端](../codex-rs/app-server-client/src/lib.rs)查看接入方式。
- [线程上下文标识](../codex-rs/thread-context-ids/src/lib.rs)和[回合关键事件](../codex-rs/turn-milestones/src/lib.rs)分别处理上下文标识的分配与恢复、模型输出和执行事件的观测。
- [插件归档验证](../codex-rs/plugin-archive-verification/src/lib.rs)与[插件安装目录准备](../codex-rs/plugin-materialization/src/lib.rs)分开实现。阅读执行限制时还可以查看[命令策略规则](../codex-rs/execpolicy-rules/src/lib.rs)和[网络策略类型](../codex-rs/network-policy-types/src/lib.rs)。

> [新成员上手指南](../docs/UA_ONBOARDING.md)与 [Linux 和 Windows 源码构建及隔离手册](../study-notes/Codex_Linux_Windows_Source_Build_and_Isolation_Guide.md)保留原来的源码基线 `c0cc9fc8`。当前 [rust-toolchain.toml](../codex-rs/rust-toolchain.toml) 指定 Rust **1.99.1**，旧手册记录的是 `1.95.0`。按新源码构建时请优先采用当前仓库固定的工具链。

## 一次请求如何流转

```mermaid
flowchart LR
    JS["npm 启动程序"] --> CLI["CLI 分派"]
    CLI --> TUI["终端界面"]
    CLI --> EXEC["非交互执行"]
    TS["TypeScript SDK"] --> EXEC
    TUI --> CLIENT["应用服务客户端"]
    EXEC --> CLIENT
    CLIENT --> APP["app-server"]
    PY["Python SDK"] -->|stdio| APP
    APP --> CORE["core 会话与回合"]
    CORE --> API["模型提供方与 Responses API"]
    CORE --> TOOLS["工具路由与审批"]
    TOOLS --> ENV["执行环境与沙箱"]
    CORE --> STATE["thread-store、rollout 与 state"]
```

这是组件之间的典型路径。跟踪具体请求时可以从以下三个问题入手。

| 想查什么 | 从哪里开始 | 继续看哪里 |
| --- | --- | --- |
| 同一段输入如何进入两种客户端 | [TypeScript SDK](../sdk/typescript/src/exec.ts) 调用 `codex exec --experimental-json` | [Python SDK](../sdk/python/src/openai_codex/client.py) 通过标准输入输出发送 JSON-RPC |
| `thread/start` 的参数如何传给不同语言 | [Rust 的 ThreadStartParams](../codex-rs/app-server-protocol/src/protocol/v2/thread.rs#L66) | 沿 `defines_schema` 查看 [JSON Schema](../codex-rs/app-server-protocol/schema/json/v2/ThreadStartParams.json) 和 [TypeScript 类型](../codex-rs/app-server-protocol/schema/typescript/v2/ThreadStartParams.ts) |
| 目标预算逻辑在哪里测试 | [目标预算实现](../codex-rs/ext/goal/src/accounting.rs) | 沿 `tested_by` 找到[测试文件](../codex-rs/ext/goal/tests/accounting.rs)，用 `#[path]` 声明确认它引用的源码 |

## 架构分层

每个物理文件只属于一个架构层。仪表盘还把协议、服务和数据库等 185 个内部定义计入同层，因此层成员数大于文件数。函数、类型和工作流任务可从所在文件继续展开。

| 架构层 | 文件 | 层成员 | 主要职责 |
| --- | ---: | ---: | --- |
| 用户界面与 SDK | 3,698 | 3,698 | 提供命令行、终端界面、语音交互和非交互执行入口，Python SDK 连接 app-server，TypeScript SDK 调用 codex exec。 |
| 应用服务与会话接入 | 581 | 581 | 处理 app-server 请求和会话通知，管理进程内客户端、远程客户端、守护进程及标准输入输出、Unix 套接字和 WebSocket 连接。 |
| 协议与类型契约 | 1,462 | 1,519 | 定义会话消息、工具调用标识及各服务的 API 契约，并生成 TypeScript 类型和 JSON Schema。 |
| 代理编排与上下文 | 1,833 | 1,833 | 组织智能体的线程和回合，处理用户输入、上下文、记忆、目标与消息队列，并协调 Guardian 审查和智能体协作。 |
| 工具扩展与代码运行时 | 1,022 | 1,022 | 管理工具、MCP、连接器、技能和 hook，校验并安装插件，通过代码会话宿主和 V8 运行时执行嵌套工具调用。 |
| 执行环境与安全隔离 | 678 | 685 | 通过 exec-server 管理执行环境、进程和文件访问，结合命令规则、网络代理与平台沙箱限制执行权限。 |
| 模型与云服务接入 | 448 | 448 | 接入 Responses API、本地模型和云端服务，管理模型目录、托管配置、账户凭据和身份验证。 |
| 会话状态与持久化 | 460 | 568 | 通过 SQLite 迁移和会话日志保存线程状态、输入历史、智能体关系与附件，支持会话回放和外部数据导入。 |
| 共享运行基础设施 | 667 | 679 | 提供配置加载、功能开关、Statsig 实验和遥测，并封装文件、Git、HTTP、套接字及通用工具。 |
| 工程构建与仓库文档 | 455 | 456 | 维护 Cargo 和 Bazel 构建、CI/CD、跨平台打包与发布、第三方依赖适配，以及仓库的使用和开发文档。 |
| **合计** | **11,304** | **11,489** | |

## 学习导览

下面 15 步与交互式图谱的导览顺序一致。每一步都附有当前分支的源码入口。

### 1. 从一条测试请求出发

假设你打开终端，告诉 `Codex`「运行项目测试，解释失败原因」。先看 `README.md`，了解如何安装、登录并启动这个在本机运行的编程助手。再看 `codex-rs/Cargo.toml`，找到负责命令行、终端界面和智能体运行的 Rust 包。

- [`README.md`](../README.md)
- [`codex-rs/Cargo.toml`](../codex-rs/Cargo.toml)

### 2. 命令行如何分流

通过 npm 安装时，`codex-cli/bin/codex.js` 会按平台找到原生程序，转交命令行参数。在 `cli/src/main.rs` 里跟踪 `Subcommand`，直接运行 `codex` 会进入 `run_interactive_tui`，带上 `exec` 则交给 `codex_exec` 的 `run_main`。后者适合在脚本里提交同一条测试请求。

Rust 的 `match` 可以在匹配枚举分支的同时取出该分支携带的参数，编译器会检查分支是否齐全。

- [`codex-cli/bin/codex.js`](../codex-cli/bin/codex.js)
- [`codex-rs/cli/src/main.rs`](../codex-rs/cli/src/main.rs)
- [`codex-rs/exec/src/lib.rs`](../codex-rs/exec/src/lib.rs)

### 3. 从脚本提交任务

TypeScript SDK 的 `CodexExec` 会启动 `codex exec --experimental-json`，`Thread` 的 `runStreamed` 方法让调用方逐条读取事件。再看 Python SDK 的 `client.py`，它通过标准输入输出与 `codex app-server` 交换 JSON-RPC 消息。接下来沿着这条服务接口，看看交互终端如何发起同样的请求。

TypeScript 的异步生成器用 `yield` 逐项返回结果。调用方可以用 `for await...of` 在任务结束前处理已到达的事件。

- [`sdk/typescript/src/exec.ts`](../sdk/typescript/src/exec.ts)
- [`sdk/typescript/src/thread.ts`](../sdk/typescript/src/thread.ts)
- [`sdk/python/src/openai_codex/client.py`](../sdk/python/src/openai_codex/client.py)

### 4. 终端如何连接服务

从 `tui/src/lib.rs` 进入终端界面的事件循环，再看 `AppServerSession` 如何创建或恢复对话。`AppServerClient` 有 `Cloud`、`InProcess` 和 `Remote` 三个分支。对比后两个分支，`InProcess` 在进程内通过通道交换消息，`Remote` 由 `app-server-remote-client` 处理 WebSocket 通信和初始化握手。

- [`codex-rs/tui/src/lib.rs`](../codex-rs/tui/src/lib.rs)
- [`codex-rs/tui/src/app_server_session.rs`](../codex-rs/tui/src/app_server_session.rs)
- [`codex-rs/app-server-client/src/lib.rs`](../codex-rs/app-server-client/src/lib.rs)
- [`codex-rs/app-server/src/in_process.rs`](../codex-rs/app-server/src/in_process.rs)
- [`codex-rs/app-server-remote-client/src/remote.rs`](../codex-rs/app-server-remote-client/src/remote.rs)

### 5. 分清对话和回合

读 `app-server` 的协议说明，把 `thread` 理解为可继续的对话，把 `turn` 理解为其中一轮工作。客户端先用 `thread/start` 创建对话，再把 `threadId` 和测试请求 `input` 交给 `turn/start`。对照两份 JSON Schema 可以看到，服务端稍后发出的 `turn/completed` 通知会带回 `threadId` 和本轮结果 `turn`。

- [`codex-rs/app-server/README.md`](../codex-rs/app-server/README.md)
- [`codex-rs/app-server-protocol/src/protocol/common.rs`](../codex-rs/app-server-protocol/src/protocol/common.rs)
- [`codex-rs/app-server-protocol/src/protocol/v2/thread.rs`](../codex-rs/app-server-protocol/src/protocol/v2/thread.rs)
- [`codex-rs/app-server-protocol/schema/json/v2/TurnStartParams.json`](../codex-rs/app-server-protocol/schema/json/v2/TurnStartParams.json)
- [`codex-rs/app-server-protocol/schema/json/v2/TurnCompletedNotification.json`](../codex-rs/app-server-protocol/schema/json/v2/TurnCompletedNotification.json)

### 6. 追踪服务端分派

在 `message_processor.rs` 中找到 `ThreadStart` 和 `TurnStart`，顺着两个分支分别进入 `thread_processor.rs` 和 `turn_processor.rs`。前者通过 `ThreadManager` 管理对话的创建与恢复，后者校验输入，再调用 `CodexThread` 的 `start_or_steer_turn`。沿着同一个 `threadId` 读这两段代码，就能看出输入落到了哪段对话里。

- [`codex-rs/app-server/src/message_processor.rs`](../codex-rs/app-server/src/message_processor.rs)
- [`codex-rs/app-server/src/request_processors/thread_processor.rs`](../codex-rs/app-server/src/request_processors/thread_processor.rs)
- [`codex-rs/app-server/src/request_processors/turn_processor.rs`](../codex-rs/app-server/src/request_processors/turn_processor.rs)
- [`codex-rs/core/src/thread_manager.rs`](../codex-rs/core/src/thread_manager.rs)
- [`codex-rs/core/src/codex_thread.rs`](../codex-rs/core/src/codex_thread.rs)

### 7. 找出生效的配置

同样的测试请求，换个项目后为什么可能需要审批？在 `config/src/loader/mod.rs` 中看 `load_config_layers_state` 如何根据项目信任状态选择配置层，再看 `core` 中的 `ConfigBuilder` 如何合并配置与策略要求。对照 `config.schema.json`，找出影响模型选择和执行权限的字段。

- [`codex-rs/config/src/loader/mod.rs`](../codex-rs/config/src/loader/mod.rs)
- [`codex-rs/config/src/config_toml.rs`](../codex-rs/config/src/config_toml.rs)
- [`codex-rs/core/src/config/mod.rs`](../codex-rs/core/src/config/mod.rs)
- [`codex-rs/core/config.schema.json`](../codex-rs/core/config.schema.json)

### 8. 进入智能体主循环

带着刚才的配置，沿 `RegularTask` 进入 `core/src/session/turn.rs` 的 `run_turn`。一次回合里，模型可以先要求执行测试，读到工具输出后再解释失败原因。跟踪 `run_sampling_request` 返回后的 `needs_follow_up`，就能看出哪些情况会触发下一次模型请求。

- [`codex-rs/core/src/tasks/regular.rs`](../codex-rs/core/src/tasks/regular.rs)
- [`codex-rs/core/src/session/turn_context.rs`](../codex-rs/core/src/session/turn_context.rs)
- [`codex-rs/core/src/session/turn.rs`](../codex-rs/core/src/session/turn.rs)

### 9. 模型能看到什么

要理解下一次请求的内容，先看 `ContextManager` 如何记录历史、统计令牌并为提示词整理条目。`ThreadContextIds` 为历史条目和上下文窗口分配标识，便于在构造请求时区分二者。测试输出很长时，再看 `compact.rs` 如何生成替代历史，给后续对话留出空间。

- [`codex-rs/core/src/context_manager/history.rs`](../codex-rs/core/src/context_manager/history.rs)
- [`codex-rs/thread-context-ids/src/lib.rs`](../codex-rs/thread-context-ids/src/lib.rs)
- [`codex-rs/core/src/compact.rs`](../codex-rs/core/src/compact.rs)

### 10. 接收模型的流式响应

把整理好的历史带到 `model_request.rs`，再跟进 `ModelClientSession` 的 `stream` 方法。它支持通过 WebSocket 或 HTTP 接收模型响应，HTTP 路径可以继续读 `codex-api` 的 `ResponsesClient`。回到 `run_turn` 所在的文件，找到 `OutputItemDone` 分支，看看一项完整输出如何进入后续处理。

- [`codex-rs/core/src/model_request.rs`](../codex-rs/core/src/model_request.rs)
- [`codex-rs/core/src/client.rs`](../codex-rs/core/src/client.rs)
- [`codex-rs/codex-api/src/endpoint/responses.rs`](../codex-rs/codex-api/src/endpoint/responses.rs)
- [`codex-rs/core/src/session/turn.rs`](../codex-rs/core/src/session/turn.rs)

### 11. 工具调用交给谁

如果模型要求运行测试，先看 `ToolRouter` 的 `build_tool_call` 如何解析调用，再看 `ToolRegistry` 如何找到对应实现。对照 `handlers` 下的 `unified_exec.rs` 和 `mcp.rs`，前者接入命令执行服务，后者把调用转给相应的 MCP 服务器。两条路径都要把结果交回对话，模型才能据此作答。

- [`codex-rs/core/src/tools/router.rs`](../codex-rs/core/src/tools/router.rs)
- [`codex-rs/core/src/tools/registry.rs`](../codex-rs/core/src/tools/registry.rs)
- [`codex-rs/core/src/tools/handlers/unified_exec.rs`](../codex-rs/core/src/tools/handlers/unified_exec.rs)
- [`codex-rs/core/src/tools/handlers/mcp.rs`](../codex-rs/core/src/tools/handlers/mcp.rs)
- [`codex-rs/core/src/mcp_tool_call.rs`](../codex-rs/core/src/mcp_tool_call.rs)

### 12. 插件安装时检查什么

如果工具来自远端插件，可以从 `cli/src/plugin_cmd.rs` 回溯它的安装过程。沿 `remote_bundle.rs` 找到插件包解压前的签名检查，区分 `PluginArchiveVerification` 的 `Verified` 和 `NotRequired`。旧版发布包可能没有签名元数据，这种情况与验签成功有不同的记录。

- [`codex-rs/cli/src/plugin_cmd.rs`](../codex-rs/cli/src/plugin_cmd.rs)
- [`codex-rs/plugin-materialization/src/remote_bundle.rs`](../codex-rs/plugin-materialization/src/remote_bundle.rs)
- [`codex-rs/plugin-archive-verification/src/archive_verification.rs`](../codex-rs/plugin-archive-verification/src/archive_verification.rs)

### 13. 命令能否执行

回到测试命令，先看 `execpolicy-rules` 中的 `Policy` 如何匹配规则，再看 `core` 如何结合审批设置处理匹配结果。`Decision` 中的 `Prompt` 可以交给配置的审核方，`PromptUser` 则要求用户本人作出新决定。`ToolOrchestrator` 负责协调审批和沙箱选择，若重试需要解除沙箱限制，还要单独判断这次提权请求。

- [`codex-rs/execpolicy-rules/src/policy.rs`](../codex-rs/execpolicy-rules/src/policy.rs)
- [`codex-rs/execpolicy-rules/src/decision.rs`](../codex-rs/execpolicy-rules/src/decision.rs)
- [`codex-rs/core/src/exec_policy.rs`](../codex-rs/core/src/exec_policy.rs)
- [`codex-rs/core/src/tools/orchestrator.rs`](../codex-rs/core/src/tools/orchestrator.rs)
- [`codex-rs/core/src/tools/runtimes/unified_exec.rs`](../codex-rs/core/src/tools/runtimes/unified_exec.rs)

### 14. 保存会话现场

测试结束后，退出终端再回来，`Codex` 怎样找到这段对话？`RolloutRecorder` 把需要保留的会话事件写入 JSONL 日志，SQLite 的 `threads` 表则保存对话标识、工作目录等元数据。在 0001`_threads.sql` 中找到 `rollout_path`，就能把一行会话记录和对应日志联系起来。

- [`codex-rs/rollout/src/recorder.rs`](../codex-rs/rollout/src/recorder.rs)
- [`codex-rs/rollout/src/state_db.rs`](../codex-rs/rollout/src/state_db.rs)
- [`codex-rs/state/migrations/0001_threads.sql`](../codex-rs/state/migrations/0001_threads.sql)

### 15. 用测试验证恢复行为

最后回到 `app-server` 的集成测试，先在 `turn_start.rs` 里看客户端怎样启动一轮任务，再到 `thread_resume.rs` 中跟踪 `thread/resume`。对照恢复已保存审批策略和显式覆盖策略的两个用例，试着判断继续运行测试时哪套设置会生效。仓库的 `rust-ci.yml` 还列出了提交 Rust 改动时会做的格式和依赖检查。

- [`codex-rs/app-server/tests/suite/v2/turn_start.rs`](../codex-rs/app-server/tests/suite/v2/turn_start.rs)
- [`codex-rs/app-server/tests/suite/v2/thread_resume.rs`](../codex-rs/app-server/tests/suite/v2/thread_resume.rs)
- [`.github/workflows/rust-ci.yml`](../.github/workflows/rust-ci.yml)

## 打开交互式图谱

[完整图谱](knowledge-graph.json) 约 66.2 MiB。GitHub 网页可能无法预览大文件。检出 `study-notes` 后，在装有 Node.js 和 npm 的仓库根目录运行以下命令。

```bash
npx --yes https://github.com/Egonex-AI/Understand-Anything/releases/download/v2.9.8/understand-anything-viewer.tgz . --no-open
```

使用终端打印的含 `?token=` 的完整地址在本机打开。先选择架构层，再搜索 `ThreadStartParams` 或 `codex-rs/core/src/session/mod.rs`。通过 `Ctrl+C` 停止服务。已安装技能时也可在仓库内调用 `$understand-dashboard`。

<details>
<summary>从与本图谱一致的 Understand-Anything 源码启动</summary>

以下示例使用 Bash、Node.js 和 pnpm。请把 `GRAPH_DIR` 设置为本仓库的绝对路径。

```bash
git clone https://github.com/Egonex-AI/Understand-Anything.git /tmp/understand-anything
git -C /tmp/understand-anything checkout 532a2e97dc007104f9a1b8d11b6cc16ae7c8cd3a
cd /tmp/understand-anything/understand-anything-plugin
pnpm install --frozen-lockfile
pnpm --filter @understand-anything/core build
cd packages/dashboard
GRAPH_DIR=/absolute/path/to/codex pnpm exec vite --host 127.0.0.1
```

</details>

## 节点和关系

扫描覆盖 10,147 个代码类文件、645 个配置文件、344 个文档、88 个数据文件、43 个脚本、32 个基础设施文件和 5 个标记文件。扫描类别与图谱类型并非一一对应，例如 `file` 还包含脚本，工作流任务和数据定义有自己的子节点。

| 节点类型 | 数量 | 关系类型 | 数量 |
| --- | ---: | --- | ---: |
| `file` | 10,197 | `imports` | 12,041 |
| `class` | 10,795 | `contains` | 68,205 |
| `function` | 57,116 | `exports` | 33,422 |
| `pipeline` | 29 | `calls` | 38,628 |
| `step` | 109 | `depends_on` | 1,725 |
| `table` | 84 | `related` | 2,144 |
| `schema` | 173 | `defines_schema` | 1,063 |
| `config` | 645 | `triggers` | 20 |
| `document` | 345 | `documents` | 134 |
| `service` | 4 | `configures` | 383 |
| `endpoint` | 12 | `tested_by` | 1,628 |

`contains` 连接文件和其中的定义，`exports` 标出导出的符号，`imports` 表示已解析的项目内导入。跨 Rust 包的依赖请优先看 `Cargo.toml` 间的 `depends_on`，其中包含 1,286 条去重后的本地 Cargo 依赖。`calls` 根据静态调用位置与符号匹配推断，宏展开、条件编译、同名方法与动态分派可能影响结果。`tested_by` 指向有源码依据的测试文件，不能用于计算测试覆盖率。

## 范围、校验与更新

使用 [Understand-Anything 2.9.8](https://github.com/Egonex-AI/Understand-Anything/tree/532a2e97dc007104f9a1b8d11b6cc16ae7c8cd3a) 的 `understand` 技能对合并后的源码全量分析。基线共跟踪 11,405 个文件。默认排除规则和 [.understandignore](.understandignore) 合计排除了 101 个，其中包括 `.ua/` 自身的 12 个文件。依赖、锁文件、构建产物及部分二进制资源按扫描规则处理。

- [扫描清单与原始导入表](intermediate/scan-result.json)保留脚本输出的文件和路径，用于后续重算。[审查记录](review-evidence.json)说明两条 Rust 自导入的修正、测试关系复核和 23 个失效快照路径。
- [生成报告](analysis-report.json)记录了 540 个批次的统计和局限。2,457 个文件没有内置结构解析结果，其中 1,981 个是快照。这些文件都有中文用途说明，部分脚本另补了函数。
- [校验报告](validation-report.json)记录了官方格式、引用、行号、分层和内容指纹校验。符合收录规则的 67,871 条函数和类型记录全部匹配。568 个节点没有可确认的连边，仍可按路径和架构层查找。
- [仪表盘检查](dashboard-check.json)在无头 Chromium 中核对了图谱请求、加载数量与架构层渲染。验证范围是图谱和查看器，未运行 Codex 的编译或业务测试。

更新源码后，在仓库中调用 `$understand --language zh`。保留 [meta.json](meta.json)、[fingerprints.json](fingerprints.json) 和扫描清单，技能会据此判断增量范围。需要全量重建时可调用 `$understand --full --language zh`。当前配置关闭自动更新。
