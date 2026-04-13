# OpenClaw v2026.2.12 架构分析报告

## 一、整体架构概览

### 1.1 系统架构设计理念

OpenClaw v2026.2.12 是一个开源的 AI Agent 运行时框架，其核心理念是 "**Headless Agent, Omni-Channel Interface**"（无头智能体，全渠道接口）[(15)](https://laojin.blog/blog/20260209_open_claw_architecture)。该版本以**安全强化和可靠性提升**为核心目标，修复了 40 多个安全漏洞[(1)](https://www.getopenclaw.ai/en/blog/openclaw-2026-2-12-release)，体现了 "**微内核 + 插件化 + 分布式**"的架构哲学，遵循" 文本驱动、本地优先、事件编排 " 三大设计原则[(18)](https://blog.csdn.net/musicml/article/details/159110975)。

系统采用**网关中心化、能力插件化**的架构，以 Gateway 为调度核心，实现交互渠道、大模型推理、工具执行、安全沙箱的完全解耦[(19)](https://blog.csdn.net/agito_cheung/article/details/159888893)。这种设计将智能推理、任务编排与交互渠道彻底分离，形成了高度灵活的分布式系统[(13)](https://www.woshipm.com/ai/6350129.html)。

### 1.2 核心组件架构

OpenClaw 采用清晰的分层架构，主要包含以下层次[(14)](https://cloud.tencent.com.cn/developer/article/2636124)：

**网关层（Gateway）**：作为系统的 "大脑" 和 "交通枢纽"，是一个基于 Node.js v22 + 构建的常驻后台进程，监听在本地回环地址 127.0.0.1 的 18789 端口。它负责连接各类渠道、路由消息、管理设备，是整个系统的核心枢纽。

**智能体层（Agent）**：采用创新的**Lobster 智能体循环模式**，包含四个核心步骤：思考 (Think)、执行 (Act)、观察 (Observe)、反馈 (Reflect)[(13)](https://www.woshipm.com/ai/6350129.html)。当用户下达复杂指令时，Agent 会将其拆解为多个子任务，每个子任务都可以调用特定的技能来完成。

**节点层（Nodes）**：提供分布式能力扩展机制。任何设备都可以作为节点接入 OpenClaw 系统，并声明自己的能力（如 shell、camera、browser 等）。Gateway 维护全局能力路由表，当 Agent 需要调用某个工具时，系统会自动将请求路由到拥有该能力的节点上执行。

**渠道层（Channels）**：支持超过 20 种通信平台的接入，包括 WhatsApp、Telegram、Discord、飞书、微信、钉钉等主流工具。每个渠道都有对应的适配器，将不同平台的消息格式统一为内部标准格式。

### 1.3 技术栈选择

OpenClaw v2026.2.12 完全使用**TypeScript（Node.js）编写，使用Vitest**进行测试[(2)](https://github.com/myronlau/openclaw/blob/main/CHANGELOG.md)。选择 TypeScript 而非 Python 的技术考量包括：



* **性能与并发优势**：Node.js 的事件循环机制天然适合处理高并发的网络请求和 I/O 操作，而 Python 的 GIL 限制了真正的并行处理能力

* **类型安全与大型项目维护**：TypeScript 提供的静态类型系统为维护 43 万行的大型代码库提供了不可或缺的保障

* **生态系统支持**：Node.js 拥有极其丰富的 npm 包生态系统，可直接复用大量成熟的库和工具

### 1.4 v2026.2.12 版本的主要特性

该版本的核心更新集中在**安全强化和可靠性改进**方面[(1)](https://www.getopenclaw.ai/en/blog/openclaw-2026-2-12-release)：

**安全强化**：



* 修复 40 多个安全漏洞，包括跨站 WebSocket 劫持、文件路径穿越等高危漏洞

* Gateway 和 OpenResponses 实施严格的 SSRF 拒绝策略，包括主机名白名单、每请求 URL 限制和审计日志

* 浏览器和 web 工具的输出被视为不可信数据，在到达模型前进行清理

* Hooks 和 webhooks 使用恒定时间检查和每客户端速率限制

**可靠性改进**：



* 修复了 6 个独立的 cron 调度器 bug，确保定时任务可靠执行

* 定时器重新武装正确，一个失败的任务不再阻塞其他任务

* 心跳逻辑改进，减少噪音并防止错误提醒触发

* Gateway 更新确保活跃会话在重启前安全排空，防止消息丢失

**架构优化**：



* **Ollama、vLLM、SGLang 改为插件架构**，更模块化[(2)](https://github.com/myronlau/openclaw/blob/main/CHANGELOG.md)

* 新增**K8s 安装路径和部署文档**

* **设备配对改用短效 bootstrap token**，不再嵌入共享凭证

* **插件系统重构为三层架构**：Bundle（能力包）→ Provider（模型提供者）→ Plugin（插件）

## 二、核心模块详解

### 2.1 任务调度模块

#### 2.1.1 调度架构设计

OpenClaw v2026.2.12 实现了一套完整的多层次任务编排与调度系统，涵盖从高层工作流编排到底层命令执行的完整链路。系统采用**多队列 + 优先级调度器模型**，而非单一 FIFO 队列[(66)](https://juejin.cn/post/7602928783597060102)。

**核心调度组件**包括：



| 层级  | 组件             | 职责                  |
| --- | -------------- | ------------------- |
| 编排层 | ClawFlow       | Flow 身份管理、状态追踪、等待机制 |
| 编排层 | Lobster DSL    | 声明式工作流定义、数据流编排      |
| 编排层 | ACPX           | AI 自主决策的动态任务编排      |
| 调度层 | Task Registry  | 后台任务注册、状态管理、通知投递    |
| 调度层 | Command Queue  | 命令序列化、多通道并行处理       |
| 调度层 | Cron Service   | 定时任务调度、周期性执行        |
| 调度层 | Followup Queue | 消息跟进、去重、批量处理        |

#### 2.1.2 车道式队列机制

OpenClaw 采用创新的**Lane（车道）队列机制**，核心设计理念是 "**默认串行、显式并行**"：



* **每个用户会话独占一条串行 Lane**，确保同一会话内的消息按序处理，避免上下文混乱

* **低风险任务可显式分配至并行 Lane 执行**，提高系统处理效率

* 通过 Lane 隔离，不同会话之间的任务不会相互干扰，保证了系统的稳定性

系统定义了以下命令通道：



```
export const enum CommandLane {

&#x20; Main = "main",       // 主通道 - 串行执行

&#x20; Cron = "cron",       // Cron通道 - 定时任务

&#x20; Subagent = "subagent", // 子代理通道

&#x20; Nested = "nested",   // 嵌套通道

}
```

#### 2.1.3 定时任务系统

Cron 定时任务系统在 v2026.2.12 版本中进行了重大改进，修复了 6 个独立的调度器 bug[(1)](https://www.getopenclaw.ai/en/blog/openclaw-2026-2-12-release)。主要改进包括：



* **定时器重新武装正确**，解决了定时任务漂移问题

* **一个失败的任务不再阻塞其他任务**，提高了系统的容错性

* **心跳逻辑改进**，减少噪音并防止错误提醒触发

* 支持**直接任务执行（子代理模型）**：当 cron 作业触发时，创建一个独立的子代理执行任务，而不是创建触发文件[(62)](https://github.com/openclaw/openclaw/issues/5825)

#### 2.1.4 任务流管理

系统引入了**统一后台任务流**，将 ACP、子代理、cron 定时任务、后台 CLI 执行四种执行体收敛到同一套 SQLite 支撑的后台任务控制面。新增的任务流命令包括：



* `openclaw flows list`：列出所有任务流

* `openclaw flows show <flow-id>`：显示特定任务流详情

* `openclaw flows cancel <flow-id>`：取消任务流

#### 2.1.5 并发控制机制

系统采用**分层并发控制策略**：



* **ClawFlow**：线性优先，流程内步骤串行，并行由上层编排层控制

* **Lobster**：管道内串行，单个管道串行执行，可启动多个独立管道

* **ACPX**：Session 内串行，Session 间并行，通过`maxConcurrentSessions`配置控制

* **Command Queue**：通道内串行，通道间并行，Main 通道串行，Cron/Subagent 通道可并行

### 2.2 记忆管理模块

#### 2.2.1 分层记忆架构

OpenClaw v2026.2.12 采用**文件优先（File-First）的记忆管理方法，以 Markdown 文件作为事实来源，内存系统旨在帮助 AI Agent 在对话之间记住上下文。系统使用两层内存设计**来平衡短期上下文和长期知识：

**短期内存（每日日志）**：



* 位置：`memory/``YYYY-MM-DD.md`

* 特性：仅追加文件，捕获日常活动、决策和上下文

* 系统自动：每天创建新文件，会话开始时加载今天和昨天的日志

**持久内存（精选知识）**：



* 位置：`MEMORY.md`

* 特性：精选的长期内存文件，包含重要决策和偏好、项目约定和模式、长期待办事项和目标

* **安全策略**：仅在私密会话中加载，从不在群组上下文中加载，以保护敏感信息

**会话内存**：



* 位置：`sessions/YYYY-MM-DD-<slug>.md`

* 特性：当开始新会话时，系统可自动将之前的对话保存到带有描述性 slug（由 LLM 生成）的时间戳文件中

#### 2.2.2 记忆管理核心类

管理所有内存操作的中心类是**MemoryIndexManager**，其关键职责包括：



* 管理内存文件的索引和搜索

* 协调 Embedding Provider

* 处理文件变更监听和同步

* 管理会话内存集成

**核心特性**：



* **带缓存的单例模式**：防止重复索引（`INDEX_CACHE`）

* **Per-Agent 隔离**：通过`agentId`分离 SQLite 存储

* **文件监听**：文件变更时的防抖同步

* **Provider 降级链**：Embedding Provider 之间的优雅降级

* **会话集成**：跟踪和索引对话转录

#### 2.2.3 混合搜索机制

OpenClaw 使用 \*\* 混合搜索（BM25 + 向量）\*\* 结合两种互补的检索方法：



1. **向量搜索（语义相似性）**：

* 使用通过`sqlite-vec`扩展存储在 SQLite 中的嵌入进行余弦相似性计算

* 非常适合概念匹配，如 "gateway host" ≈ "运行 gateway 的机器"

1. **BM25 搜索（词汇匹配）**：

* 使用 SQLite 的 FTS5（全文搜索）虚拟表

* 非常适合精确 token 匹配，如错误代码`ERR_CONNECTION_REFUSED`、函数名`handleUserAuth()`

**混合合并算法**：



* 默认权重：**70% 向量 + 30% 文本**

* BM25 分数归一化：将 BM25 排名（越低越好）转换为 \[0, 1] 范围内的分数用于融合

#### 2.2.4 存储架构设计

系统使用 SQLite 作为存储后端，核心表结构如下：



```
\-- 元数据表

CREATE TABLE IF NOT EXISTS meta (

&#x20; key TEXT PRIMARY KEY,

&#x20; value TEXT

);

\-- 文件跟踪

CREATE TABLE IF NOT EXISTS files (

&#x20; path TEXT PRIMARY KEY,

&#x20; source TEXT NOT NULL DEFAULT 'memory',

&#x20; hash TEXT NOT NULL,

&#x20; updated\_at INTEGER NOT NULL

);

\-- 带嵌入的块

CREATE TABLE IF NOT EXISTS chunks (

&#x20; id TEXT PRIMARY KEY,

&#x20; path TEXT NOT NULL,

&#x20; source TEXT NOT NULL DEFAULT 'memory',

&#x20; start\_line INTEGER NOT NULL,

&#x20; end\_line INTEGER NOT NULL,

&#x20; hash TEXT NOT NULL,

&#x20; model TEXT NOT NULL,

&#x20; text TEXT NOT NULL,

&#x20; embedding TEXT NOT NULL,

&#x20; updated\_at INTEGER NOT NULL

);
```

#### 2.2.5 自动内存刷新机制

OpenClaw 最创新的功能之一是**上下文压缩前的自动内存刷新**。当会话接近自动压缩时，系统触发一个静默的、智能化的轮次，提醒模型在上下文被压缩之前写入持久内存。

**触发条件配置**：



```
{

&#x20; "agents": {

&#x20;   "defaults": {

&#x20;     "compaction": {

&#x20;       "reserveTokensFloor": 20000,

&#x20;       "memoryFlush": {

&#x20;         "enabled": true,

&#x20;         "softThresholdTokens": 4000,

&#x20;         "systemPrompt": "会话接近压缩。立即存储持久内存。",

&#x20;         "prompt": "将任何持久笔记写入 memory/YYYY-MM-DD.md；如果无需存储则回复 NO\_REPLY。"

&#x20;       }

&#x20;     }

&#x20;   }

&#x20; }

}
```

**触发逻辑**：当`currentTokens >= contextWindow - reserveTokensFloor - softThresholdTokens`时激活内存刷新。

### 2.3 工具调用模块

#### 2.3.1 三层工具架构

OpenClaw v2026.2.12 的工具注册表（Tool Registry）采用分层设计，总共分为三层，越往上越灵活、越开放：

**第一层：内置工具（Builtin）**



* 硬编码在 Agent Runtime 中，零配置可用

* 包括：read、write、edit、exec、glob、browser、web、grep 等 "八大金刚"

* 提供最基础的文件操作、命令执行、网络访问等能力

**第二层：Skills 插件**



* 通过 npm 包安装，配置挂载，依托社区生态

* 例如：gmail.*、calendar.*、github.\* 等第三方服务集成

* 每个 Skill 目录下的 SKILL.md 会被自动解析，生成对应的 Tool Manifest

**第三层：MCP Server**



* 基于标准的 Model Context Protocol（MCP）协议

* 动态发现，即插即用

* 任何实现了 MCP 协议的服务器都能注册工具，如 mcp\_\_filesystem、mcp\_\_database

#### 2.3.2 工具调用流程

工具调用遵循一个清晰的**状态机模型**，总共五个阶段：



```
PENDING → APPROVAL\_REQUIRED → EXECUTING → COMPLETED/FAILED
```

**阶段一：PENDING**



* 调用发起，用户的自然语言经过 LLM 解析，被翻译为结构化的 ToolCall 对象

* 包含：name（工具名称）、arguments（参数对象）、callId（唯一标识）

* 进行参数格式校验，如果不符合工具的 JSON Schema，直接 reject

**阶段二：APPROVAL\_REQUIRED**



* 安全模型的核心环节，当工具调用涉及写操作、命令执行或外部网络访问时，系统检查权限策略

* 如果需要额外授权，调用暂停等待人类确认

* 常见授权方式：/approve 命令（单次授权）、openclaw allowlist 配置（白名单机制）

**阶段三：EXECUTING**



* 授权通过后工具开始执行

* 执行环境根据工具类型：内置工具在 Node.js 进程内直接执行；exec 工具 fork 子进程；扩展工具在各自运行时执行

**阶段四：COMPLETED / FAILED**



* 执行完成，结果序列化返回给调用方

* 成功返回 output，失败返回 error，这些结果被 LLM 继续消费

#### 2.3.3 工具路由机制

**Tool Router**是整个执行链路的入口，接收模型的 tool\_call，决定交给谁执行、是否需要审批、要不要进沙盒。

**路由判定顺序**：



1. **mcp\_\_前缀检查**（最快，O (1)）

2. **内置工具表查找**（固定数量，Map 查找）

3. **Skills 模式匹配**

4. **未知工具报错**

这个顺序本质上是按匹配成本从低到高排列。

#### 2.3.4 安全控制机制

工具调用的安全控制包括三个层次：

**权限检查**：



* 通过`agent.tools.allow`配置控制 Agent 可调用的工具

* **deny 始终优先于 allow**

* 支持工具分组，如`group:runtime`（exec, bash, process）、`group:fs`（read, write, edit）

**审批机制**：



* exec 工具的审批检查优先级：deny > requireApproval > autoApprove

* 风险分级：


  * **low**：读操作、查询类命令（ls、cat、git status）自动放行

  * **medium**：文件写入、环境修改（echo、mkdir、npm install）需要 Approval

  * **high**：系统修改、危险命令（rm -rf、kill、sudo）强制 Approval + 警告日志

**沙盒隔离**：



* 终端命令默认在 Docker 容器中执行，实现文件系统与网络隔离

* 沙盒模式支持：off（无沙盒）、non-main（非主会话沙盒）、all（所有会话沙盒）

#### 2.3.5 工具结果处理

工具执行完的原始输出需要格式化后才能返回给模型。**ToolResult**作为翻译层，提供统一的结果格式：



```
interface ToolResult {

&#x20; stdout?: string;

&#x20; stderr?: string;

&#x20; exitCode?: number;

&#x20; timedOut?: boolean;

&#x20; executionTimeMs?: number;

&#x20; // 其他工具特定结果

}
```

**截断策略**防止大输出撑爆上下文窗口：



* exec 输出 > 100KB → 截断

* read 文件 > 200KB → 截断 + 建议使用 offset/limit

* web 搜索结果 → 每条最多 500 字摘要

* browser 截图 → Base64（给视觉模型）或文字描述

## 三、系统执行流程分析

### 3.1 典型任务执行流程

当用户通过任意渠道发送一条指令时，OpenClaw v2026.2.12 的处理流程如下：



1. **接收与标准化**：

* 渠道适配器接收消息，转换为内部统一格式

* 提取附件（文件、图片、音频等）

* 进行初步的安全检查和格式验证

1. **路由与排队**：

* Gateway 将消息分发到专属的 "会话"（Session）

* 放入该会话的串行指令队列（Lane Queue）中

* 确保操作有序执行，避免上下文混乱

1. **Agent 处理**：

* 动态拼接提示词（结合 SOUL.md 的性格、TOOLS.md 的可用工具、AGENTS.md 的角色定义）

* 调用大模型 API（如 Anthropic 或本地模型）

* 模型返回 "调用工具" 的指令

1. **工具调用**：

* 系统执行相应工具，如音频转录、文件读取等

* 工具执行结果返回给 Agent

1. **循环与反馈**：

* Agent 再次调用模型，基于工具返回结果生成下一步指令

* 整个过程的进度通过 WebSocket 流式推回客户端

* 用户看到实时打字效果

1. **持久化**：

* 完整的交互记录（指令、工具调用、模型响应）保存为.jsonl 文件

* 重要信息自动保存到记忆系统

### 3.2 多 Agent 协作流程

OpenClaw v2026.2.12 支持复杂的多 Agent 协作，主要包括三种模式：

**顺序执行模式**：



```
主Agent → Sub-Agent A → Sub-Agent B → Sub-Agent C → 结果汇总
```



* 适用于有明确依赖关系的任务

* 每个子 Agent 的输出作为下一个的输入

* 通过`runSubAgent`方法实现

**并行执行模式**：



```
主Agent

├── Sub-Agent A (并行)

├── Sub-Agent B (并行)

└── Sub-Agent C (并行)
```



* 适用于无依赖关系的任务

* 使用`Promise.allSettled()`并发执行

* 主 Agent 收集所有子 Agent 结果后汇总

**混合执行模式**：



```
主Agent → (Sub-Agent A + Sub-Agent B) → Sub-Agent C → 结果汇总
```



* 结合顺序和并行执行

* 适用于复杂的工作流场景

* 通过任务流（Flow）管理复杂依赖关系

### 3.3 任务分解与编排机制

OpenClaw v2026.2.12 的任务分解采用**运行时可变依赖图**，而非传统的静态 DAG。每个 Agent 在执行前声明自己 "需要什么" 和 "能产出什么"，调度器根据当前状态实时计算执行顺序。

**任务分解策略**：



1. **语义理解**：LLM 分析用户指令，识别关键任务点

2. **工具匹配**：根据任务需求查找合适的工具

3. **依赖分析**：确定任务间的先后关系

4. **并行评估**：判断哪些任务可以并行执行

5. **风险评估**：评估每个任务的风险等级，决定是否需要审批

**编排机制特点**：



* 如果某个 Agent 的输出被判定为 "质量不达标"，系统能自动插入一个修正 Agent

* 支持动态任务调整和错误恢复

* 通过任务流（Flow）实现跨 Agent 的数据传递和状态管理

### 3.4 错误处理与恢复机制

OpenClaw v2026.2.12 实现了**多层级的错误处理和恢复机制**：

**输入层错误处理**：



* 无效的消息格式自动忽略

* 无法识别的命令返回帮助信息

* 权限不足的操作拒绝执行并给出提示

**模型推理层错误处理**：



* LLM 调用失败时自动重试（默认 3 次）

* 模型返回无效输出时回退到默认处理

* 超时时终止当前任务并返回错误

* 支持模型降级机制，从高成本模型切换到低成本模型

**工具执行层错误处理**：



* 工具不存在时返回结构化错误

* 执行失败时返回错误代码和详细信息

* 超时或资源耗尽时终止并清理

* 网络错误时自动重试（可配置重试次数和间隔）

**系统级错误处理**：



* 内存不足时触发自动清理机制

* 文件系统错误时回退到只读模式

* 网络连接中断时缓存任务，恢复后自动执行

* 进程崩溃时自动重启，并从最后保存的状态恢复

## 四、架构设计总结

### 4.1 核心设计原则

OpenClaw v2026.2.12 的架构设计体现了以下核心原则：

**分层解耦**：



* 网关层负责通信和路由

* 智能体层负责推理和决策

* 工具层负责具体执行

* 记忆层负责上下文管理

* 各层之间通过标准接口通信，降低耦合度

**安全纵深**：



* 权限控制：细粒度的工具访问控制

* 审批机制：对高危操作进行人工确认

* 沙盒隔离：限制工具执行环境

* 审计日志：记录所有操作，便于追溯

**插件化扩展**：



* 核心功能稳定可靠（内置工具）

* 扩展能力丰富灵活（Skills 插件）

* 外部集成无限开放（MCP 协议）

* 支持热插拔，无需重启服务

**本地优先**：



* 所有数据默认存储在本地设备

* 支持离线模式

* 隐私数据不上传云端

* 支持数据备份和迁移

### 4.2 技术创新点

**Lane 队列机制**：



* 解决了传统异步编程中的竞态条件问题

* 保证同一会话内的操作绝对串行

* 支持有限的并行执行，提高效率

* 实现简单，性能开销小

**混合记忆系统**：



* 结合向量搜索的语义理解能力

* 结合 BM25 的精确匹配能力

* 自动内存刷新防止上下文丢失

* 纯文本存储便于版本控制和调试

**三层工具架构**：



* 满足不同场景的扩展需求

* 内置工具保证系统稳定

* Skills 生态丰富功能

* MCP 协议连接外部服务

**统一任务流管理**：



* 将多种执行体纳入统一管理

* 提供完整的任务状态追踪

* 支持任务取消和重试

* 增强系统的可观测性

### 4.3 适用场景

OpenClaw v2026.2.12 的架构设计使其适用于多种场景：

**个人 AI 助手**：



* 多渠道消息处理（微信、Telegram、邮件等）

* 本地文件管理和自动化

* 日程安排和提醒

* 知识管理和检索

**开发运维工具**：



* 代码审查和格式化

* 自动化测试执行

* 服务器监控和告警

* 部署流程自动化

**企业办公自动化**：



* 文档处理和格式转换

* 数据提取和分析

* 跨系统数据同步

* 审批流程自动化

**创意内容生成**：



* 图片和视频处理

* 文案创作和翻译

* 代码生成和优化

* 数据分析和可视化

### 4.4 性能与扩展考量

**性能特点**：



* 基于 Node.js 的事件驱动架构，适合高并发场景

* 多队列设计避免线程阻塞

* 并行执行提高任务处理效率

* 缓存机制减少重复计算

**扩展建议**：



1. **内存优化**：通过配置约束模型加载范围，减少初始内存占用

2. **日志管理**：合理配置日志级别，避免内存缓冲区过度增长

3. **模型优化**：根据任务类型选择合适的模型，平衡质量和成本

4. **缓存策略**：优化 API 调用缓存，降低 token 开销

5. **硬件加速**：利用 GPU 或专用 AI 芯片加速模型推理

通过深入理解 OpenClaw v2026.2.12 的架构设计，开发者可以更好地利用这个平台构建强大的 AI 应用，同时为进一步的技术创新提供坚实的基础。该版本在安全性、可靠性和可扩展性方面的改进，使其成为生产环境部署的理想选择。

**参考资料&#x20;**

\[1] OpenClaw 2026.2.12: Security Hardening & Reliability[ https://www.getopenclaw.ai/en/blog/openclaw-2026-2-12-release](https://www.getopenclaw.ai/en/blog/openclaw-2026-2-12-release)

\[2] Changelog[ https://github.com/myronlau/openclaw/blob/main/CHANGELOG.md](https://github.com/myronlau/openclaw/blob/main/CHANGELOG.md)

\[3] OpenClaw 2026.2.12 Released With Fix for 40+ Security Issues[ https://cybersecuritynews.com/openclaw-2026-2-12-released/](https://cybersecuritynews.com/openclaw-2026-2-12-released/)

\[4] OpenClaw 2026.2.12 and Codex Spark: Redefining the Future of AI Automation[ https://devstudio360.com/openclaw-2026-2-12-and-codex-spark-redefining-the-future-of-ai-automation/](https://devstudio360.com/openclaw-2026-2-12-and-codex-spark-redefining-the-future-of-ai-automation/)

\[5] Changelog[ https://github.com/NoFxAiOS/openclaw/blob/main/CHANGELOG.md](https://github.com/NoFxAiOS/openclaw/blob/main/CHANGELOG.md)

\[6] Releases · WW-AI-Lab/openclaw[ https://github.com/WW-AI-Lab/openclaw/releases](https://github.com/WW-AI-Lab/openclaw/releases)

\[7] openclaw-extension/CHANGELOG.md at main · BofAI/openclaw-extension · GitHub[ https://github.com/BofAI/openclaw-extension/blob/main/CHANGELOG.md](https://github.com/BofAI/openclaw-extension/blob/main/CHANGELOG.md)

\[8] openclaw/CHANGELOG.md at 0b43e4baf7e69f579a8406ef596eab2f229805a3 · openclaw/openclaw · GitHub[ https://github.com/openclaw/openclaw/blob/0b43e4baf7e69f579a8406ef596eab2f229805a3/CHANGELOG.md](https://github.com/openclaw/openclaw/blob/0b43e4baf7e69f579a8406ef596eab2f229805a3/CHANGELOG.md)

\[9] OpenClaw升级后有哪些变化\_热点解读[ http://m.toutiao.com/group/7620717492742308390/?upstream\_biz=doubao](http://m.toutiao.com/group/7620717492742308390/?upstream_biz=doubao)

\[10] Open Claw 升级 后 老 要 审批 ？ 原因 在 这 如果 你 最近 升级 了 Open Claw ， 大 概率 会 发现 ： 执行 命令 比 以前 更 容易 触发 审批 了 。&#x20;

&#x20;这次 升级 加 了 exec - approvals . json ， 专门 控制 命令 执行 和 审批 逻辑 。 官方 给 Open Claw 这辆 “ 超跑 “ ， 加 了 一脚 “ 刹车 ” 。&#x20;

&#x20;

&#x20;\# Open Claw # AI 工具 # 自动化 # 审批 机制 # 工作 流[ https://www.iesdouyin.com/share/video/7624180944961834280/?region=\&mid=7624180988662303530\&u\_code=0\&did=MS4wLjABAAAANwkJuWIRFOzg5uCpDRpMj4OX-QryoDgn-yYlXQnRwQQ\&iid=MS4wLjABAAAANwkJuWIRFOzg5uCpDRpMj4OX-QryoDgn-yYlXQnRwQQ\&with\_sec\_did=1\&video\_share\_track\_ver=\&titleType=title\&share\_sign=BxVR8GEgF3QYq4CmpH9dgdBupl.5s64VQW\_b95RHPow-\&share\_version=280700\&ts=1775633475\&from\_aid=1128\&from\_ssr=1\&share\_track\_info=%7B%22link\_description\_type%22%3A%22%22%7D](https://www.iesdouyin.com/share/video/7624180944961834280/?region=\&mid=7624180988662303530\&u_code=0\&did=MS4wLjABAAAANwkJuWIRFOzg5uCpDRpMj4OX-QryoDgn-yYlXQnRwQQ\&iid=MS4wLjABAAAANwkJuWIRFOzg5uCpDRpMj4OX-QryoDgn-yYlXQnRwQQ\&with_sec_did=1\&video_share_track_ver=\&titleType=title\&share_sign=BxVR8GEgF3QYq4CmpH9dgdBupl.5s64VQW_b95RHPow-\&share_version=280700\&ts=1775633475\&from_aid=1128\&from_ssr=1\&share_track_info=%7B%22link_description_type%22%3A%22%22%7D)

\[11] Open claw 龙虾 大 版本 更新 ， 成 了 一面 照妖镜 。[ https://www.iesdouyin.com/share/video/7621547126882864422/?region=\&mid=7621547105538296626\&u\_code=0\&did=MS4wLjABAAAANwkJuWIRFOzg5uCpDRpMj4OX-QryoDgn-yYlXQnRwQQ\&iid=MS4wLjABAAAANwkJuWIRFOzg5uCpDRpMj4OX-QryoDgn-yYlXQnRwQQ\&with\_sec\_did=1\&video\_share\_track\_ver=\&titleType=title\&share\_sign=vt\_NlI90bEaeYnpUQM9qN18jsdVqbFeV0mwfFIESEoc-\&share\_version=280700\&ts=1775633475\&from\_aid=1128\&from\_ssr=1\&share\_track\_info=%7B%22link\_description\_type%22%3A%22%22%7D](https://www.iesdouyin.com/share/video/7621547126882864422/?region=\&mid=7621547105538296626\&u_code=0\&did=MS4wLjABAAAANwkJuWIRFOzg5uCpDRpMj4OX-QryoDgn-yYlXQnRwQQ\&iid=MS4wLjABAAAANwkJuWIRFOzg5uCpDRpMj4OX-QryoDgn-yYlXQnRwQQ\&with_sec_did=1\&video_share_track_ver=\&titleType=title\&share_sign=vt_NlI90bEaeYnpUQM9qN18jsdVqbFeV0mwfFIESEoc-\&share_version=280700\&ts=1775633475\&from_aid=1128\&from_ssr=1\&share_track_info=%7B%22link_description_type%22%3A%22%22%7D)

\[12] 第一财经的微博[ https://m.weibo.cn/detail/5279982022034439](https://m.weibo.cn/detail/5279982022034439)

\[13] OpenClaw 技术架构深度解析:从火爆现象到长期发展潜力的全景分析 | 人人都是产品经理[ https://www.woshipm.com/ai/6350129.html](https://www.woshipm.com/ai/6350129.html)

\[14] OpenClaw 小白式解读:架构设计与工程实践-腾讯云开发者社区-腾讯云[ https://cloud.tencent.com.cn/developer/article/2636124](https://cloud.tencent.com.cn/developer/article/2636124)

\[15] 拆解 OpenClaw:从架构设计到私人助理实践 - 老金的分享[ https://laojin.blog/blog/20260209\_open\_claw\_architecture](https://laojin.blog/blog/20260209_open_claw_architecture)

\[16] 一文彻底搞懂 OpenClaw 的架构设计与运行原理(万字图文)大家好，我是汤师爷，南京大学硕士，前华为、阿里 AI架构 - 掘金[ https://juejin.cn/post/7610830383229124659](https://juejin.cn/post/7610830383229124659)

\[17] OpenClaw技术架构揭秘:数商云的企业级应用实践\_搜狐网[ https://m.sohu.com/a/995413051\_121956424/](https://m.sohu.com/a/995413051_121956424/)

\[18] OpenClaw 最新架构设计、典型使用场景与实战、省 tokens 优化、安全防护体系等全剖析-CSDN博客[ https://blog.csdn.net/musicml/article/details/159110975](https://blog.csdn.net/musicml/article/details/159110975)

\[19] 【深度学习新浪潮】OpenClaw架构与技术关键点全解析:为什么它能成功，而前代框架纷纷折戟?-CSDN博客[ https://blog.csdn.net/agito\_cheung/article/details/159888893](https://blog.csdn.net/agito_cheung/article/details/159888893)

\[20] The OpenClaw System[ https://deepwiki.com/openclaw/openclaw.ai/2-the-openclaw-system](https://deepwiki.com/openclaw/openclaw.ai/2-the-openclaw-system)

\[21] \[Feature]: What if OpenClaw is not just a tool executor, but the “muscle & nervous system” of a Human-in-the-Loop AI organism? #6940[ https://github.com/openclaw/openclaw/issues/6940](https://github.com/openclaw/openclaw/issues/6940)

\[22] Cách OpenClaw Hoạt Động: Kiến Trúc Đằng Sau 'Ma Thuật'[ https://dicloak.com/vn/blog-detail/how-openclaw-works-the-architecture-behind-the-magic](https://dicloak.com/vn/blog-detail/how-openclaw-works-the-architecture-behind-the-magic)

\[23] The Claw Wars: OpenClaw vs NanoClaw vs NemoClaw[ https://collabnix.com/the-claw-wars-openclaw-vs-nanoclaw-vs-nemoclaw/](https://collabnix.com/the-claw-wars-openclaw-vs-nanoclaw-vs-nemoclaw/)

\[24] OpenClaw 任务编排与调度系统架构深度解析[ https://shuwoom.com/post/openclaw-%E4%BB%BB%E5%8A%A1%E7%BC%96%E6%8E%92%E4%B8%8E%E8%B0%83%E5%BA%A6%E7%B3%BB%E7%BB%9F%E6%9E%B6%E6%9E%84%E6%B7%B1%E5%BA%A6%E8%A7%A3%E6%9E%90/](https://shuwoom.com/post/openclaw-%E4%BB%BB%E5%8A%A1%E7%BC%96%E6%8E%92%E4%B8%8E%E8%B0%83%E5%BA%A6%E7%B3%BB%E7%BB%9F%E6%9E%B6%E6%9E%84%E6%B7%B1%E5%BA%A6%E8%A7%A3%E6%9E%90/)

\[25] OpenClaw 是用来干啥的?它怎么做到精准定时又支持分布式执行? - CSDN文库[ https://wenku.csdn.net/answer/786e1fiquy20](https://wenku.csdn.net/answer/786e1fiquy20)

\[26] 【收藏必看】OpenClaw Agent任务引擎深度解析:企业级架构与高可用实战指南\_openclaw 创建agent-CSDN博客[ https://blog.csdn.net/2301\_76168381/article/details/157978829](https://blog.csdn.net/2301_76168381/article/details/157978829)

\[27] 企业级OpenClaw搭建实战:多智能体调度与集群部署方案\_任务\_Worker\_资源[ https://m.sohu.com/a/1002844492\_100041230/](https://m.sohu.com/a/1002844492_100041230/)

\[28] Administering the Scheduler[ https://docs.oracle.com/cd/E19957-01/820-0698/enflt/index.html](https://docs.oracle.com/cd/E19957-01/820-0698/enflt/index.html)

\[29] 深入理解 OpenClaw 内存系统[ https://openclaw.deeptoai.com/zh-CN/docs/openclaw-memory-system](https://openclaw.deeptoai.com/zh-CN/docs/openclaw-memory-system)

\[30] openclaw/docs/concepts/memory.md at main · openclaw/openclaw · GitHub[ https://github.com/openclaw/openclaw/blob/main/docs/concepts/memory.md](https://github.com/openclaw/openclaw/blob/main/docs/concepts/memory.md)

\[31] Memory System[ https://openclaw-ai.online/concepts/memory/](https://openclaw-ai.online/concepts/memory/)

\[32] \[Proposal] Built-in Adaptive Memory: hierarchical memory management as a core feature #59095[ https://github.com/openclaw/openclaw/issues/59095](https://github.com/openclaw/openclaw/issues/59095)

\[33] MemOS — OpenClaw 记忆插件文档[ https://memos-claw.openmem.net/docs/index.html](https://memos-claw.openmem.net/docs/index.html)

\[34] @artale/openclaw-memory[ https://www.npmjs.com/package/@artale/openclaw-memory](https://www.npmjs.com/package/@artale/openclaw-memory)

\[35] MemOS — OpenClaw 记忆插件 | 本地化 · 智能进化 · 全量可视化[ https://memos-claw.openmem.net/](https://memos-claw.openmem.net/)

\[36] 工具调用 API - OpenClaw[ https://docs.openclaw.ai/zh-CN/gateway/tools-invoke-http-api](https://docs.openclaw.ai/zh-CN/gateway/tools-invoke-http-api)

\[37] 从指令到执行:OpenClaw 底层原理深度拆解 —— 一台真正会 “动手” 的本地 AI 引擎\_openclaw原理-CSDN博客[ https://blog.csdn.net/weixin\_73527660/article/details/158617277](https://blog.csdn.net/weixin_73527660/article/details/158617277)

\[38] What Is OpenClaw? The Complete Guide to AI Agents in 2026[ https://www.crewclaw.com/blog/what-is-openclaw-complete-guide](https://www.crewclaw.com/blog/what-is-openclaw-complete-guide)

\[39] 必知必会，OpenClaw 工具调用的原理-51CTO.COM[ https://www.51cto.com/article/838674.html](https://www.51cto.com/article/838674.html)

\[40] \[AI应用与提效-172] - AI智能体 OpenClaw是通过什么机制与方法控制实现手机或个人电脑本地其他应用程序和浏览器远程访问的控制的?\_openclaw adb-CSDN博客[ https://blog.csdn.net/hiwangwenbing/article/details/158918699](https://blog.csdn.net/hiwangwenbing/article/details/158918699)

\[41] OpenClaw CLI, Config & Infrastructure — Comprehensive Analysis[ https://github.com/mudrii/openclaw-docs/blob/main/analysis/cli-config-infra.md](https://github.com/mudrii/openclaw-docs/blob/main/analysis/cli-config-infra.md)

\[42] OpenClaw工具引擎架构全解析，AI Agent的“双手”如何落地实操\_AI码韵匠道[ http://m.toutiao.com/group/7620625515195400742/?upstream\_biz=doubao](http://m.toutiao.com/group/7620625515195400742/?upstream_biz=doubao)

\[43] OpenClaw 的核心架构思想\_openclaw技术架构图-CSDN博客[ https://blog.csdn.net/ChailangCompany/article/details/158730270](https://blog.csdn.net/ChailangCompany/article/details/158730270)

\[44] 一文读懂OpenClaw:核心组件与工作原理深度解析-CSDN博客[ https://blog.csdn.net/gaoxiang\_120/article/details/159119983](https://blog.csdn.net/gaoxiang_120/article/details/159119983)

\[45] 2026新版OpenClaw/Clawdbot完全指南:一键部署+命令大全+实战Skills，从入门到精通-阿里云开发者社区[ https://developer.aliyun.com/article/1712435](https://developer.aliyun.com/article/1712435)

\[46] Open Claw 国产 之 光 时刻 ！ 疯狂 的 大龙虾 携手 Kimi 解锁 视频 归纳 解读 能力 ！ 日 更 ， 高质 ！ # open claw # ai # 大龙虾[ https://www.iesdouyin.com/share/video/7610423454664644863/?region=\&mid=7610423449495849764\&u\_code=0\&did=MS4wLjABAAAANwkJuWIRFOzg5uCpDRpMj4OX-QryoDgn-yYlXQnRwQQ\&iid=MS4wLjABAAAANwkJuWIRFOzg5uCpDRpMj4OX-QryoDgn-yYlXQnRwQQ\&with\_sec\_did=1\&video\_share\_track\_ver=\&titleType=title\&share\_sign=\_624xQqzeiy\_YvDgNkV1Z6pAlZBrRyHyOGu.9k7rtjs-\&share\_version=280700\&ts=1775633565\&from\_aid=1128\&from\_ssr=1\&share\_track\_info=%7B%22link\_description\_type%22%3A%22%22%7D](https://www.iesdouyin.com/share/video/7610423454664644863/?region=\&mid=7610423449495849764\&u_code=0\&did=MS4wLjABAAAANwkJuWIRFOzg5uCpDRpMj4OX-QryoDgn-yYlXQnRwQQ\&iid=MS4wLjABAAAANwkJuWIRFOzg5uCpDRpMj4OX-QryoDgn-yYlXQnRwQQ\&with_sec_did=1\&video_share_track_ver=\&titleType=title\&share_sign=_624xQqzeiy_YvDgNkV1Z6pAlZBrRyHyOGu.9k7rtjs-\&share_version=280700\&ts=1775633565\&from_aid=1128\&from_ssr=1\&share_track_info=%7B%22link_description_type%22%3A%22%22%7D)

\[47] 2026年openclaw完全使用手册.docx[ https://m.book118.com/html/2026/0310/8134012040010052.shtm](https://m.book118.com/html/2026/0310/8134012040010052.shtm)

\[48] OpenClaw 2026.2.12 Released With Fix for 40+ Security Issues[ https://cybersecuritynews.com/openclaw-2026-2-12-released/](https://cybersecuritynews.com/openclaw-2026-2-12-released/)

\[49] OpenClaw v2026.2.14: Sweeping Security Updates Across 50+ Vulnerabilities[ https://www.adwaitx.com/openclaw-v2026-2-14-release-security-fixes/](https://www.adwaitx.com/openclaw-v2026-2-14-release-security-fixes/)

\[50] Open claw 龙虾 大 版本 更新 ， 成 了 一面 照妖镜 。[ https://www.iesdouyin.com/share/video/7621547126882864422/?region=\&mid=7621547105538296626\&u\_code=0\&did=MS4wLjABAAAANwkJuWIRFOzg5uCpDRpMj4OX-QryoDgn-yYlXQnRwQQ\&iid=MS4wLjABAAAANwkJuWIRFOzg5uCpDRpMj4OX-QryoDgn-yYlXQnRwQQ\&with\_sec\_did=1\&video\_share\_track\_ver=\&titleType=title\&share\_sign=vt\_NlI90bEaeYnpUQM9qN18jsdVqbFeV0mwfFIESEoc-\&share\_version=280700\&ts=1775633565\&from\_aid=1128\&from\_ssr=1\&share\_track\_info=%7B%22link\_description\_type%22%3A%22%22%7D](https://www.iesdouyin.com/share/video/7621547126882864422/?region=\&mid=7621547105538296626\&u_code=0\&did=MS4wLjABAAAANwkJuWIRFOzg5uCpDRpMj4OX-QryoDgn-yYlXQnRwQQ\&iid=MS4wLjABAAAANwkJuWIRFOzg5uCpDRpMj4OX-QryoDgn-yYlXQnRwQQ\&with_sec_did=1\&video_share_track_ver=\&titleType=title\&share_sign=vt_NlI90bEaeYnpUQM9qN18jsdVqbFeV0mwfFIESEoc-\&share_version=280700\&ts=1775633565\&from_aid=1128\&from_ssr=1\&share_track_info=%7B%22link_description_type%22%3A%22%22%7D)

\[51] openclaw2026终极拆解!从底层架构到智能体开发[ http://m.toutiao.com/group/7625066179597484563/?upstream\_biz=doubao](http://m.toutiao.com/group/7625066179597484563/?upstream_biz=doubao)

\[52] OpenClaw更新:从硬编码到可插拔式设计的革命性转变-易源AI资讯 | 万维易源[ https://www.showapi.com/news/article/69af889d4ddd79ab675b8fdd](https://www.showapi.com/news/article/69af889d4ddd79ab675b8fdd)

\[53] OpenClaw版本演进全史:从周末项目到智能体操作系统的技术跃迁 龙虾的进阶版本\_人工智能\_jinanwuhuaguo-AtomGit开源社区[ https://gitcode.csdn.net/69bb46ef54b52172bc626aaa.html](https://gitcode.csdn.net/69bb46ef54b52172bc626aaa.html)

\[54] 第一财经日报的微博[ https://m.weibo.cn/detail/5279980179161464](https://m.weibo.cn/detail/5279980179161464)

\[55] Bug: Session store lock contention causes /new and /reset to timeout under long-context + cron write load (OpenClaw 2026.2.12) #15507[ https://github.com/openclaw/openclaw/issues/15507](https://github.com/openclaw/openclaw/issues/15507)

\[56] openclaw2026.3.12版本更新发布:安全加固+稳定性提升\![ https://blog.csdn.net/wal1314520/article/details/159017963](https://blog.csdn.net/wal1314520/article/details/159017963)

\[57] OpenClaw 3.13: Mobile Redesign, 2x Memory Fix, and 70+ Stability Patches[ https://openclaws.io/blog/openclaw-3-13-release](https://openclaws.io/blog/openclaw-3-13-release)

\[58] \[Proposal] Built-in Adaptive Memory: hierarchical memory management as a core feature #59095[ https://github.com/openclaw/openclaw/issues/59095](https://github.com/openclaw/openclaw/issues/59095)

\[59] 给OpenClaw加Memory和Skills，生产力直接翻倍!\_数码电子一点通[ http://m.toutiao.com/group/7615418056507965990/?upstream\_biz=doubao](http://m.toutiao.com/group/7615418056507965990/?upstream_biz=doubao)

\[60] OpenClaw内存占用飙升怎么降\_OpenClaw性能优化实用调整【技巧】-人工智能-PHP中文网[ https://m.php.cn/faq/2258805.html](https://m.php.cn/faq/2258805.html)

\[61] OpenClaw v2026.2.14: Sweeping Security Updates Across 50+ Vulnerabilities[ https://www.adwaitx.com/openclaw-v2026-2-14-release-security-fixes/](https://www.adwaitx.com/openclaw-v2026-2-14-release-security-fixes/)

\[62] \[Feature]: Improve Cron/Scheduling System: Simpler API + Sub-Agent Execution + Job History #5825[ https://github.com/openclaw/openclaw/issues/5825](https://github.com/openclaw/openclaw/issues/5825)

\[63] fix(cron): force run no longer shifts the schedule of 'every' jobs[ https://github.com/openclaw/openclaw/pull/34206](https://github.com/openclaw/openclaw/pull/34206)

\[64] OpenClaw多任务处理\_OpenClaw多任务方法【操作】-人工智能-PHP中文网[ https://m.php.cn/faq/2198543.html](https://m.php.cn/faq/2198543.html)

\[65] OpenClaw 极致精细化技术改造方案\_openclaw kvcache-CSDN博客[ https://blog.csdn.net/csdn\_life18/article/details/158267202](https://blog.csdn.net/csdn_life18/article/details/158267202)

\[66] OpenClaw 调度架构深度剖析:高自主 AI 代理如何实现确定性任务编排与实时响应OpenClaw(前身 Clawd - 掘金[ https://juejin.cn/post/7602928783597060102](https://juejin.cn/post/7602928783597060102)

\[67] OpenCLAW在多GPU异构计算场景下，如何高效分配任务并避免内存拷贝瓶颈? - CSDN文库[ https://wenku.csdn.net/answer/6jypqm4ipkch](https://wenku.csdn.net/answer/6jypqm4ipkch)

> （注：文档部分内容可能由 AI 生成）