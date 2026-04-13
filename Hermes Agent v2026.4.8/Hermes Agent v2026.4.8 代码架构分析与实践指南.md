# Hermes Agent v2026.4.8 代码架构分析与实践指南

## 一、项目概览与技术栈分析

### 1.1 版本特性与更新亮点

Hermes Agent v2026.4.8（也标记为 v0.8.0）是由**Nous Research**开发的自改进 AI 代理系统，于 2026 年 4 月 8 日正式发布。这个版本被官方称为 "智能版本"（The intelligence release），包含了 209 个合并的拉取请求和 82 个已解决的问题，在多个核心功能上实现了重大突破。

该版本的核心亮点包括：**Google AI Studio (Gemini) 原生支持**，提供了直接访问 Gemini 模型的能力，并包含自动模型注册表集成以实现跨提供商的实时上下文长度检测。**实时模型切换功能**允许用户在会话中随时从 CLI、Telegram、Discord、Slack 或任何网关平台切换模型和提供商，采用聚合器感知的解析策略，优先使用 OpenRouter/Nous 服务，必要时自动进行跨提供商回退。

在技术优化方面，**自优化 GPT/Codex 工具使用指导**通过自动化行为基准测试诊断并修复了 GPT 和 Codex 工具调用中的 5 个失败模式，显著提高了 OpenAI 模型的可靠性。此外，新版本还引入了**基于活动的智能超时机制**，网关和 cron 超时现在跟踪实际工具活动而非挂钟时间，确保长时间运行的活跃任务不会被终止。

### 1.2 技术架构选型

Hermes Agent 采用了高度模块化的技术栈设计，主要基于 \*\*Python 3.11+\*\* 构建。其核心依赖包括：

**AI 模型接口层**：支持 OpenAI API（>=2.21.0）和 Anthropic API（>=0.39.0），实现了对主流 LLM 提供商的统一抽象。**工具调用层**使用 httpx（>=0.28.1）进行 HTTP 通信，rich（>=14.3.3）提供富文本终端输出，tenacity（>=9.1.4）实现重试机制。

**交互界面层**采用 prompt\_toolkit（>=3.0.52）构建完整的终端用户界面，支持多行编辑、斜杠命令自动补全、对话历史记录、中断重定向和流式工具输出。**持久化存储**使用 SQLite 数据库配合 FTS5 全文搜索功能，实现高效的会话管理和记忆检索。

在部署灵活性方面，Hermes Agent 支持**六种终端后端**：本地、Docker、SSH、Daytona、Singularity 和 Modal，其中 Daytona 和 Modal 提供无服务器持久化功能，代理环境在空闲时休眠，按需唤醒，在会话之间的成本几乎为零。

### 1.3 设计理念与架构哲学

Hermes Agent 的设计理念集中体现在其 "**自改进 AI 代理**" 的定位上。与传统的一次性任务执行器不同，Hermes 强调**闭环学习机制**：代理能够从经验中创建技能，在使用过程中持续改进，并实现跨会话的知识累积。

该系统采用**单一代理持久循环（Single Agent Persistent Loop）架构**，所有入口点（CLI、网关、ACP 适配器、批处理运行器、API 服务器、Python 库）最终都汇聚到核心的 AIAgent 类。这种设计避免了多代理编排的复杂性，确保了执行的可预测性和可调试性。

系统遵循**模块化设计原则**，将复杂性拆解为可插拔的模块，让进化过程自然发生。6 种后端支持使其能够在笔记本电脑、VPS、无服务器环境等任意基础设施上运行；memory\_provider 抽象接口让记忆系统能够随需求进化；轨迹导出功能让 "经验" 转化为 RL 训练数据集。

## 二、核心架构设计与模块分析

### 2.1 整体架构概览

Hermes Agent 的架构采用了**分层设计模式**，从逻辑上可以划分为四个主要层次：

**入口层**包括多个接入点：CLI（cli.py）提供交互式终端界面，网关（gateway/run.py）支持多平台消息接入，ACP 适配器支持 VS Code、Zed、JetBrains 等编辑器集成，批处理运行器和 API 服务器提供程序化调用接口。

**核心引擎层**以 AIAgent 类为中心，包含三个关键子系统：**Prompt Builder**负责系统提示的动态组装，整合身份信息、记忆内容、技能指令和上下文文件；**Provider Resolution**实现运行时提供商解析，支持 18 + 种提供商、OAuth 流程、凭证池和别名解析；**Tool Dispatch**管理工具调用分发，连接到包含 48 个工具和 40 个工具集的中央注册表。

**存储层**提供两种核心服务：**会话存储**使用 SQLite + FTS5 实现持久化会话管理，支持血统追踪和原子写入；**工具后端**包括 6 种终端后端、5 种浏览器后端、4 种 Web 后端和动态 MCP 后端，提供丰富的执行环境选择。

**扩展层**通过插件系统实现功能扩展，支持用户自定义工具、记忆提供者、生命周期钩子等，确保了系统的灵活性和可扩展性。

### 2.2 AIAgent 核心引擎

AIAgent 类位于 run\_agent.py 文件中，包含约 9200 行代码，是整个系统的**心脏**。它实现了一个同步、有状态的执行循环，负责协调所有核心功能的执行。

AIAgent 的主要职责包括：**输入处理**生成任务 ID 并加载会话历史；**Prompt 构建**通过 prompt\_builder.py 注入 SOUL.md、MEMORY.md、USER.md、相关技能和压缩后的上下文；**模型调用**支持 400 + 种模型，自动适配 chat/completions、codex response、Anthropic Messages 三种 API 模式；**工具分发**通过 registry.py 注册的 48 个工具和 40 个工具集进行调用；**执行与持久化**将工具结果回写 SQLite 并触发记忆管理和技能创建；**压缩与缓存**在上下文超限时调用 context\_compressor.py，并为 Anthropic 用户提供 prompt\_caching 断点缓存功能。

整个执行循环采用**同步编排机制**，其优势在于可预测性和可调试性，避免了异步架构可能出现的竞态条件。循环中还内置了错误恢复、超时追踪（基于实际工具活动而非挂钟时间）、轨迹记录（支持后续 RL 训练）等功能。

### 2.3 记忆管理系统

记忆管理系统采用**分层架构设计**，由 MemoryManager 统一协调，支持内置记忆提供者和最多一个外部插件记忆提供者。

**MemoryManager**作为中央协调器，确保内置提供者始终作为第一个注册且不可移除，同时只允许一个外部提供者注册以避免工具模式膨胀和后端冲突。它提供了统一的接口来访问所有注册的记忆提供者，包括系统提示构建、预取上下文、同步对话轮次、处理工具调用等功能。

**MemoryProvider 抽象接口**定义了记忆提供者的标准行为，包括：is\_available () 检查提供者是否配置就绪；initialize () 进行会话初始化；system\_prompt\_block () 提供静态系统提示内容；prefetch () 进行上下文预取；sync\_turn () 持久化对话轮次；get\_tool\_schemas () 暴露工具模式；handle\_tool\_call () 处理工具调用。

系统实现了**四层记忆分离机制**：第一层 MEMORY.md 存储环境事实、项目约定、解决方案和经验教训；第二层 USER.md 保存用户偏好、沟通风格和个人信息；第三层会话搜索支持 FTS5 全文搜索和 LLM 摘要；第四层可插拔外部记忆提供者支持 Honcho 等扩展[(2)](https://blog.csdn.net/weixin_50701238/article/details/160031867)。这种设计确保了记忆的层次性和可扩展性。

### 2.4 工具调用与调度系统

工具系统采用**中央注册表模式**，由 tools/registry.py 实现，包含 48 个注册工具和 40 个工具集。每个工具文件在导入时自动调用 registry.register () 方法进行注册，实现了声明式的工具定义。

**ToolRegistry 类**作为单例注册表，负责收集工具模式和处理器。每个注册的工具包含以下元数据：名称、工具集归属、JSON 模式定义、处理函数、可用性检查函数、所需环境变量、是否为异步工具、描述信息、表情符号表示和最大结果大小限制。

工具调用流程通过**model\_tools.py**实现，这是一个轻量级的编排层，提供了统一的工具发现和调度接口。它支持工具参数的自动类型转换，能够将 LLM 返回的字符串参数（如 "42"）转换为正确的类型（如 42），处理整数、数字、布尔值和联合类型。

工具调用还支持**安全检查机制**，包括危险命令检测、路径遍历防护、输入验证等，确保了执行环境的安全性。

### 2.5 提示构建与上下文管理

**Prompt Builder 系统**负责动态组装系统提示，整合多个信息源：身份信息（SOUL.md）、记忆内容（MEMORY.md、USER.md）、技能指令、上下文文件（AGENTS.md、.hermes.md）、工具使用指导和模型特定指令。

系统提示的构建遵循**稳定性原则**，在对话过程中不会改变，除非用户显式执行 /model 等命令。这种设计确保了提示的一致性，有利于模型的稳定输出和缓存的有效利用。

**Context Compressor**实现了智能的上下文压缩算法，采用四阶段处理流程：**工具输出修剪**将旧的工具输出替换为占位符，无需 LLM 调用；**关键内容保护**保护系统提示、初始对话和最近 20K tokens 的内容；**结构化摘要生成**使用模板（目标、约束、进度、关键决策）生成精炼摘要；**增量更新**支持迭代式摘要更新，保留跨压缩操作的信息。

压缩算法还支持**自适应预算分配**，摘要 token 预算与压缩内容量成比例，最大预算为模型上下文窗口的 5%，上限为 12,000 tokens。这种设计确保了大上下文模型能够获得更丰富的摘要信息。

## 三、模块协作流程可视化分析

### 3.1 CLI 会话处理流程

CLI 会话的处理流程体现了 Hermes Agent 的核心执行逻辑，从用户输入到最终响应的完整路径如下：



```
用户输入

&#x20;   ↓

HermesCLI.process\_input()

&#x20;   ↓

AIAgent.run\_conversation()

&#x20;   ↓

prompt\_builder.build\_system\_prompt()

&#x20;   ↓

runtime\_provider.resolve\_runtime\_provider()

&#x20;   ↓

API调用 (chat\_completions / codex\_responses / anthropic\_messages)

&#x20;   ↓

检查是否有tool\_calls

&#x20;   ↓

┌───────────────┐

│ 有tool\_calls  │

└───────────────┘

&#x20;   ↓

model\_tools.handle\_function\_call()

&#x20;   ↓

循环执行直到完成

&#x20;   ↓

最终响应 → 显示 → 保存到SessionDB
```

**用户输入阶段**，HermesCLI 捕获用户输入并进行初步处理，包括命令解析、参数提取等。随后调用 AIAgent 的 run\_conversation () 方法，这是整个对话流程的入口点。

**系统提示构建阶段**，prompt\_builder 从多个来源收集信息：SOUL.md 定义的代理身份、MEMORY.md 和 USER.md 中的持久记忆、已加载技能的指令、项目目录下的上下文文件（.hermes.md、AGENTS.md 等），以及针对特定模型的优化指导。

**提供商解析阶段**，runtime\_provider 根据配置和用户选择解析出具体的模型提供商、API 密钥和基础 URL。系统支持 18 + 种提供商，包括 OpenAI、Anthropic、Google AI Studio、Nous Portal 等，能够处理 OAuth 流程、凭证池和别名解析。

**模型调用阶段**，系统根据模型类型选择合适的 API 模式：chat\_completions 用于标准对话模型、codex\_responses 用于代码生成模型、anthropic\_messages 用于 Anthropic 的 Claude 系列模型。调用过程支持流式输出和中断处理。

**工具调用阶段**，如果 LLM 响应中包含 tool\_calls，系统会解析这些调用并通过 model\_tools 的 handle\_function\_call () 方法执行。工具调用支持参数类型自动转换、安全检查和错误处理。

### 3.2 多平台网关处理流程

网关系统支持 15 个平台适配器，包括 Telegram、Discord、Slack、WhatsApp、Signal、Matrix、Mattermost、Email、SMS、DingTalk、Feishu、WeCom、BlueBubbles、HomeAssistant 和 Webhook。网关消息的处理流程如下：



```
平台事件

&#x20;   ↓

Adapter.on\_message() → MessageEvent

&#x20;   ↓

GatewayRunner.\_handle\_message()

&#x20;   ↓

用户授权验证

&#x20;   ↓

解析会话密钥

&#x20;   ↓

创建带会话历史的AIAgent

&#x20;   ↓

AIAgent.run\_conversation()

&#x20;   ↓

通过适配器发送响应
```

**平台事件捕获**，各个平台适配器监听对应的事件源，如 Telegram 的 Webhook、Discord 的 Gateway API 等。当收到新消息时，适配器将其转换为统一的 MessageEvent 格式。

**消息处理阶段**，GatewayRunner 的\_handle\_message () 方法负责消息的统一处理，包括用户身份验证、会话管理、消息路由等。系统支持用户白名单、直接消息配对、跨平台会话连续性等功能。

**会话管理**，系统为每个对话维护独立的会话状态，包括对话历史、当前上下文、用户偏好等。会话数据存储在 SQLite 数据库中，支持 FTS5 全文搜索和高效查询。

**响应分发**，处理完成后，系统通过原始平台适配器将响应发送给用户。支持消息回复、文件发送、富媒体内容、交互按钮等多种消息类型。

### 3.3 Cron 任务调度流程

Cron 系统实现了**一等公民的代理任务**（而非简单的 shell 任务），任务存储在 JSON 格式的配置文件中，支持多种调度格式，能够附加技能和脚本，并可将结果发送到任何平台。Cron 任务的执行流程如下：



```
调度器tick

&#x20;   ↓

从jobs.json加载到期任务

&#x20;   ↓

创建新的AIAgent实例（无历史）

&#x20;   ↓

注入附加技能作为上下文

&#x20;   ↓

执行任务提示

&#x20;   ↓

将响应发送到目标平台

&#x20;   ↓

更新任务状态和下次运行时间
```

**任务调度**，Cron 调度器每分钟检查一次到期任务，支持 cron 表达式、固定时间间隔、特定日期等多种调度方式。任务配置包括执行时间、重复规则、任务内容、目标平台、附加技能等。

**任务执行**，每个 Cron 任务都创建一个新的 AIAgent 实例，不携带历史对话信息，确保了任务执行的独立性。系统会自动注入任务关联的技能作为上下文，然后执行任务提示。

**结果分发**，任务执行完成后，系统将结果通过指定的平台适配器发送给用户或其他目标。支持文本消息、文件附件、富媒体内容等多种格式。

**状态管理**，系统维护每个 Cron 任务的执行历史、下次运行时间、执行状态等信息，并自动更新任务配置文件，确保调度的连续性和可靠性。

### 3.4 插件系统协作流程

插件系统支持三种发现来源：用户插件（\~/.hermes/plugins/）、项目插件（./.hermes/plugins/）和 pip 入口点插件（hermes\_agent.plugins 组）。插件的加载和协作流程如下：



```
插件发现

&#x20;   ↓

扫描三种来源

&#x20;   ↓

加载插件清单（plugin.yaml）

&#x20;   ↓

导入插件模块

&#x20;   ↓

调用register(ctx)方法

&#x20;   ↓

注册工具、钩子、CLI命令
```

**插件发现**，系统启动时会自动扫描三个插件源目录，查找包含 plugin.yaml 清单文件的插件目录。清单文件定义了插件的基本信息、所需环境变量、提供的工具和钩子等。

**插件加载**，系统根据插件来源的不同采用不同的加载策略：用户和项目插件通过文件系统直接加载，pip 插件通过 importlib.metadata.entry\_points () 发现和加载。

**插件注册**，每个插件都必须实现 register (ctx) 函数，接收一个 PluginContext 实例。插件通过这个上下文对象注册工具、生命周期钩子、CLI 子命令等扩展功能。

**运行时协作**，插件注册完成后，会在相应的生命周期点被调用。例如，pre\_tool\_call 钩子会在每个工具调用前触发，post\_llm\_call 钩子会在每次 LLM 调用后触发，形成了灵活的扩展机制。

## 四、典型用例：健身计划制定全流程演示

### 4.1 需求分析与规划

为了展示 Hermes Agent 的完整工作流程，我们将以 "**制定一周健身计划并生成购物清单**" 为例，这个任务涉及多个复杂的子任务：了解用户身体状况和目标、设计科学的锻炼计划、制定营养配餐方案、生成购物清单等。

**任务分解**：



1. 用户需求收集与分析

2. 基于用户身体状况的运动方案设计

3. 营养配餐计划制定

4. 食材采购清单生成

5. 计划的合理性验证与优化

### 4.2 执行流程详细分析

#### 4.2.1 阶段一：用户需求收集

当用户输入 "我想制定一周的健身计划" 后，系统开始启动对话流程：

**步骤 1：系统提示构建**

AIAgent 首先调用 prompt\_builder 构建系统提示，整合以下信息：



* 身份信息："你是 Hermes Agent，一个由 Nous Research 创建的智能 AI 助手..."

* 记忆内容：检查是否有该用户的历史记录（如之前的健身目标、身体数据等）

* 技能指令：加载健身相关技能（如 fitness-plan、nutrition-guide 等）

* 工具使用指导：确保使用工具获取最新的科学健身知识

**步骤 2：初始响应生成**

系统生成初始响应，询问用户的基本信息和健身目标：



```
你好！为了制定适合你的健身计划，请提供以下信息：

1\. 你的年龄、性别和体重

2\. 目前的运动基础和经验

3\. 具体的健身目标（增肌、减脂、塑形等）

4\. 每周可用于健身的时间

5\. 是否有任何身体限制或伤病
```

**步骤 3：用户信息收集**

用户提供信息后，系统将其存储在会话上下文中，并进行初步验证。如果信息不完整，系统会继续追问。

#### 4.2.2 阶段二：运动方案设计

**步骤 4：运动方案研究**

系统调用 web\_search 工具，搜索最新的科学健身知识：



```
web\_search("一周健身计划 科学锻炼方案 2026", limit=5)
```

工具调用流程：



1. 调用 model\_tools.handle\_function\_call ()

2. 参数类型转换（确保 limit 为整数）

3. 通过 registry.dispatch () 找到 web\_search 工具

4. 执行 HTTP 请求获取搜索结果

5. 解析结果并返回

搜索结果返回后，系统调用 web\_extract 工具访问权威健身网站（如美国运动医学会、ACE 等）获取详细内容：



```
web\_extract(\[result\["url"] for result in search\_results])
```

**步骤 5：方案个性化设计**

基于用户信息和搜索到的科学知识，系统使用 execute\_code 工具执行 Python 脚本，生成个性化的锻炼计划：



```
execute\_code("""

from hermes\_tools import \*

import json

\# 用户信息（从上下文中获取）

user\_info = {

&#x20;   "age": 30,

&#x20;   "gender": "male",&#x20;

&#x20;   "weight": 75,

&#x20;   "fitness\_level": "intermediate",

&#x20;   "goal": "muscle\_gain",

&#x20;   "time\_available": "6 hours/week"

}

\# 基于用户信息生成锻炼计划

workout\_plan = {

&#x20;   "week\_1": {

&#x20;       "monday": "Upper body strength training (chest, back, shoulders)",

&#x20;       "wednesday": "Lower body strength training (legs, glutes)",

&#x20;       "friday": "Full body circuit training",

&#x20;       "saturday": "Cardio and core work"

&#x20;   },

&#x20;   \# 其他天数的安排...

}

print(json.dumps(workout\_plan, indent=2))

""")
```

#### 4.2.3 阶段三：营养配餐制定

**步骤 6：营养需求计算**

系统调用工具计算用户的基础代谢率和营养需求：



```
terminal("python calculate\_bmr.py 30 male 75")
```

这个命令执行一个本地 Python 脚本，使用 Mifflin-St Jeor 方程计算基础代谢率。

**步骤 7：营养计划生成**

基于用户的健身目标和营养需求，系统生成一周的营养配餐计划：



```
from hermes\_tools import \*

import json

\# 用户营养需求（从上下文中获取）

nutrition\_needs = {

&#x20;   "calories": 2800,

&#x20;   "protein": 150,  # 克

&#x20;   "carbs": 250,    # 克

&#x20;   "fat": 80        # 克

}

\# 生成一周营养计划

nutrition\_plan = {

&#x20;   "monday": {

&#x20;       "breakfast": "Egg omelet with vegetables, whole grain toast",

&#x20;       "lunch": "Grilled chicken salad with quinoa",

&#x20;       "dinner": "Baked salmon with brown rice and steamed vegetables",

&#x20;       "snacks": "Greek yogurt, mixed nuts"

&#x20;   },

&#x20;   # 其他天数的安排...

}

print(json.dumps(nutrition\_plan, indent=2))
```

#### 4.2.4 阶段四：购物清单生成

**步骤 8：食材清单整理**

系统分析营养计划中的所有食材，生成购物清单：



```
from hermes\_tools import \*

import json

\# 从营养计划中提取所有食材

ingredients = \[

&#x20;   "eggs", "spinach", "bell peppers", "whole grain bread",

&#x20;   "chicken breast", "mixed greens", "quinoa", "salmon",

&#x20;   "brown rice", "broccoli", "greek yogurt", "almonds"

]

\# 按类别整理食材

shopping\_list = {

&#x20;   "protein": \["eggs", "chicken breast", "salmon", "greek yogurt"],

&#x20;   "vegetables": \["spinach", "bell peppers", "mixed greens", "broccoli"],

&#x20;   "grains": \["whole grain bread", "quinoa", "brown rice"],

&#x20;   "nuts\_seeds": \["almonds"]

}

print(json.dumps(shopping\_list, indent=2))
```

#### 4.2.5 阶段五：计划验证与优化

**步骤 9：合理性验证**

系统调用工具验证计划的合理性，包括运动强度是否合适、营养搭配是否均衡等：



```
web\_search("fitness plan validation 30 year old male muscle gain", limit=3)
```

搜索结果返回后，系统分析权威来源的建议，验证当前计划是否符合科学标准。如果发现问题，系统会自动调整计划。

**步骤 10：最终输出**

系统将完整的健身计划和购物清单格式化为用户友好的格式：



```
\=== 一周健身计划 ===

【运动计划】

周一：上肢力量训练（胸部、背部、肩部）

周三：下肢力量训练（腿部、臀部）

周五：全身循环训练

周六：有氧运动和核心训练

【营养计划】

周一菜单：

\- 早餐：蔬菜鸡蛋煎蛋卷，全麦面包

\- 午餐：烤鸡胸肉沙拉配藜麦

\- 晚餐：烤三文鱼配糙米和蒸蔬菜

\- 零食：希腊酸奶，混合坚果

【购物清单】

蛋白质类：鸡蛋、鸡胸肉、三文鱼、希腊酸奶

蔬菜类：菠菜、彩椒、混合蔬菜、西兰花

谷物类：全麦面包、藜麦、糙米

坚果种子类：杏仁
```

### 4.3 模块协作机制分析

在这个典型用例中，各个模块展现了高效的协作机制：

**记忆管理的作用**：系统在用户第一次使用时创建用户档案，记录其身体数据和健身目标。在后续使用中，系统能够从记忆中快速获取这些信息，实现跨会话的个性化服务。

**工具调用的协调**：整个流程涉及 web\_search、web\_extract、terminal、execute\_code 等多个工具的协同调用。工具调用的顺序和参数都经过精心设计，确保获取的信息准确且相关。

**上下文管理的重要性**：系统在每个步骤中都维护了完整的上下文信息，包括用户输入、工具调用结果、中间计算过程等。这些上下文信息为后续步骤提供了必要的数据支持。

**智能决策机制**：在多个节点，系统需要做出智能决策，如选择合适的搜索关键词、判断信息的可靠性、调整计划以适应特殊情况等。这些决策都基于预设的规则和模型的推理能力。

## 五、代码结构与关键文件分析

### 5.1 项目目录结构概览

Hermes Agent 的代码结构采用了清晰的模块化组织方式，主要目录包括：



```
hermes-agent/

├── run\_agent.py              # AIAgent核心对话循环 (\~9,200 lines)

├── cli.py                    # HermesCLI交互式终端界面 (\~8,500 lines)

├── model\_tools.py            # 工具发现、模式收集、调度

├── toolsets.py               # 工具分组和平台预设

├── hermes\_state.py           # SQLite会话数据库 with FTS5

├── hermes\_constants.py       # HERMES\_HOME、配置路径

├── batch\_runner.py           # 批处理轨迹生成

│

├── agent/                    # Agent内部模块

│   ├── prompt\_builder.py     # 系统提示组装

│   ├── context\_compressor.py # 对话压缩算法

│   ├── prompt\_caching.py     # Anthropic提示缓存

│   ├── auxiliary\_client.py   # 辅助LLM (视觉、摘要)

│   ├── model\_metadata.py     # 模型上下文长度、token估算

│   └── ...

│

├── hermes\_cli/               # CLI子命令和设置

│   ├── main.py               # 所有hermes子命令入口 (\~5,500 lines)

│   ├── config.py             # 默认配置、环境变量

│   ├── commands.py           # 中央斜杠命令定义

│   └── ...

│

├── tools/                    # 工具实现

│   ├── registry.py           # 中央工具注册表

│   ├── terminal\_tool.py      # 终端编排

│   ├── file\_tools.py         # 文件操作工具

│   ├── web\_tools.py          # 网络工具

│   └── environments/         # 6种终端后端

│

├── gateway/                  # 消息平台网关

│   ├── run.py                # GatewayRunner消息分发 (\~7,500 lines)

│   ├── session.py            # 会话存储

│   └── platforms/            # 15个平台适配器

│

├── plugins/                  # 插件系统

│   └── memory/               # 记忆提供者插件

│

├── skills/                   # 内置技能

├── optional-skills/          # 官方可选技能

└── tests/                    # Pytest测试套件 (\~3,000+ tests)
```

### 5.2 核心文件详细分析

**run\_agent.py**是整个系统的核心，包含 AIAgent 类的完整实现。该文件实现了对话循环的主逻辑，包括输入处理、系统提示构建、模型调用、工具调度、结果处理等关键功能。文件大小约 9,200 行，体现了系统的复杂性和功能丰富性。

**cli.py**实现了 HermesCLI 类，提供完整的终端用户界面。该文件包含约 8,500 行代码，实现了多行编辑、命令自动补全、对话历史、中断重定向、流式输出等功能。它还处理所有的斜杠命令，如 /model、/memory、/skills 等。

**model\_tools.py**作为工具系统的编排层，负责工具的发现、模式收集和调用调度。该文件导入所有工具模块，触发它们的注册过程，并提供统一的调用接口。它还实现了参数类型自动转换、工具调用安全检查等功能。

**tools/****registry.py**是工具系统的核心，采用单例模式实现中央工具注册表。每个工具文件在导入时自动调用 register () 方法，将自己注册到这个全局注册表中。注册表负责管理 48 个工具和 40 个工具集的元数据、可用性检查和调用分发。

**hermes\_state.py**实现了基于 SQLite 的会话存储系统，使用 FTS5 扩展提供全文搜索功能。该系统负责会话的创建、加载、保存和查询，支持会话的血统追踪（父 / 子关系）、跨平台隔离和原子写入操作。

### 5.3 关键模块实现分析

**Agent 模块**包含了多个关键组件：



* prompt\_builder.py：实现了复杂的系统提示组装逻辑，能够动态整合身份信息、记忆内容、技能指令、上下文文件等多个信息源

* context\_compressor.py：实现了智能的上下文压缩算法，采用四阶段处理流程，能够在保持关键信息的同时大幅减少 token 使用

* auxiliary\_client.py：提供辅助的 LLM 调用功能，用于视觉分析、内容摘要等轻量级任务，避免占用主模型的资源

**工具模块**的实现特点：



* 每个工具都定义在独立的文件中，实现了良好的封装性

* 工具在导入时自动注册，体现了声明式编程的思想

* 支持多种后端类型，通过统一的接口调用，实现了后端无关性

* 包含安全检查机制，确保工具调用的安全性

**网关模块**的设计亮点：



* 支持 15 个平台的统一接口，体现了良好的抽象设计

* 采用事件驱动的消息处理机制，提高了系统的响应性

* 实现了用户认证、会话管理、消息路由等核心功能

* 支持跨平台的会话连续性，用户可以在不同平台间无缝切换

### 5.4 代码设计模式分析

Hermes Agent 在代码设计中采用了多种设计模式：

**单例模式**：ToolRegistry、PluginManager 等核心组件采用单例模式，确保全局只有一个实例，便于管理和调用。

**工厂模式**：ProviderResolver 使用工厂模式创建不同的模型提供商实例，根据配置动态选择合适的实现。

**观察者模式**：插件系统使用观察者模式，允许插件注册各种生命周期钩子，在特定事件发生时自动触发。

**策略模式**：不同的终端后端（local、docker、ssh 等）实现统一的接口，系统可以根据配置选择合适的策略。

**装饰器模式**：工具调用的安全检查、参数验证等功能使用装饰器模式实现，避免了在工具实现中混入非核心逻辑。

## 六、总结与实践建议

### 6.1 架构设计总结

Hermes Agent v2026.4.8 展现了**现代 AI 代理系统的先进架构设计**，其核心优势体现在：

**单一代理持久循环架构**的设计确保了执行的可预测性和可调试性，避免了多代理系统的复杂性和协调开销。AIAgent 作为整个系统的核心，通过同步编排机制实现了高效的任务执行和状态管理。

**高度模块化的设计**将系统功能拆解为可插拔的组件，包括记忆管理、工具调用、提示构建、上下文压缩等。这种设计不仅提高了代码的可维护性，也为系统的扩展提供了极大的灵活性。

**多平台支持和灵活部署**能力使系统能够适应各种使用场景。从本地 CLI 到云端无服务器环境，从个人使用到团队协作，Hermes Agent 都能提供一致的用户体验。

**自改进机制**是系统的核心创新点。通过闭环学习循环，代理能够从经验中创建技能、改进现有流程、累积领域知识，实现了真正意义上的智能进化。

### 6.2 学习建议

对于想要深入学习 Hermes Agent 代码的开发者，我们提出以下建议：

**循序渐进的学习路径**：



1. 首先理解整体架构设计，通过阅读官方架构文档和代码概览建立全局认知

2. 深入学习核心模块，从 AIAgent 的对话循环开始，逐步了解各个子系统

3. 重点关注工具系统和插件机制，这是系统扩展性的关键

4. 通过实际运行和调试理解代码的执行流程

5. 尝试编写简单的插件或技能，加深对系统的理解

**关键文件阅读顺序**：



1. run\_agent.py - 理解核心对话循环逻辑

2. model\_tools.py - 掌握工具调用机制

3. tools/registry.py - 了解工具注册和管理

4. hermes\_state.py - 学习会话和记忆管理

5. prompt\_builder.py - 理解系统提示的构建逻辑

**实践项目建议**：



1. 开发一个简单的自定义工具，如天气查询、股票信息获取等

2. 创建一个技能，实现特定领域的任务自动化（如科研文献管理、代码审查等）

3. 实现一个记忆提供者插件，连接到外部数据库或知识库

4. 开发一个平台适配器，支持新的消息平台

5. 改进现有的工具或功能，提交 Pull Request 参与社区贡献

### 6.3 发展前景展望

Hermes Agent 的发展前景十分广阔，主要体现在以下几个方向：

**技术演进方向**：



1. **增强的多代理协作能力**：在保持核心单代理架构的基础上，逐步引入有限的多代理协作机制

2. **更智能的上下文理解**：利用最新的 LLM 技术改进上下文压缩和理解能力

3. **扩展的工具生态系统**：支持更多类型的工具和 API 集成

4. **强化学习集成**：深化与 Atropos 等 RL 框架的集成，实现更好的自改进能力

**应用场景拓展**：



1. **企业级应用**：在软件开发、项目管理、知识管理等领域提供智能助手服务

2. **教育领域**：为学生和教师提供个性化的学习辅助工具

3. **科研支持**：协助研究人员进行文献调研、数据分析、实验设计等工作

4. **日常生活**：在健康管理、投资理财、家居自动化等方面提供智能服务

**社区发展潜力**：

Hermes Agent 已经获得了超过 60K 的 GitHub 星标，显示出强大的社区支持。随着更多开发者的参与，系统将在功能丰富性、性能优化、文档完善等方面持续改进。

### 6.4 结语

Hermes Agent v2026.4.8 代表了**AI 代理系统架构设计的最新水平**，其单一代理持久循环架构、高度模块化设计、多平台支持能力和自改进机制，为现代 AI 应用提供了优秀的技术基础。

通过深入分析其代码架构，我们不仅学到了先进的软件设计模式和工程实践，更重要的是理解了如何构建一个真正智能、可进化的 AI 系统。Hermes Agent 证明了，**优秀的架构设计不是功能的堆砌，而是通过合理的抽象和模块化，让系统能够自然地适应变化和不断进化**。

对于开发者而言，学习 Hermes Agent 的代码不仅是技术技能的提升，更是对 AI 系统设计理念的深入理解。通过参与这个开源项目，我们有机会共同推动 AI 代理技术的发展，为构建更加智能、人性化的软件系统贡献力量。

**参考资料&#x20;**

\[1] Architecture | Hermes Agent[ https://hermes-agent.nousresearch.com/docs/developer-guide/architecture/](https://hermes-agent.nousresearch.com/docs/developer-guide/architecture/)

\[2] Hermes Agent 完整知识总结与使用教程-CSDN博客[ https://blog.csdn.net/weixin\_50701238/article/details/160031867](https://blog.csdn.net/weixin_50701238/article/details/160031867)

\[3] Hermes Agent Launches Self-Improving Architecture to Challenge OpenClaw Dominance[ https://www.thenextgentechinsider.com/pulse/hermes-agent-launches-self-improving-architecture-to-challenge-openclaw-dominance](https://www.thenextgentechinsider.com/pulse/hermes-agent-launches-self-improving-architecture-to-challenge-openclaw-dominance)

\[4] Contributing to Hermes Agent[ https://github.com/teyrebaz33/hermes-agent/blob/main/CONTRIBUTING.md](https://github.com/teyrebaz33/hermes-agent/blob/main/CONTRIBUTING.md)

\[5] HERMES Agent Guidance[ https://github.com/VGM9/hermes/blob/main/AGENTS.md](https://github.com/VGM9/hermes/blob/main/AGENTS.md)

\[6] Hermes Agent v0.2.0 (v2026.3.12)[ https://github.com/zagiscoming/hermes-agent/blob/main/RELEASE\_v0.2.0.md](https://github.com/zagiscoming/hermes-agent/blob/main/RELEASE_v0.2.0.md)

\[7] Environments, Benchmarks & Data Generation[ https://hermes-agent.nousresearch.com/docs/developer-guide/environments/](https://hermes-agent.nousresearch.com/docs/developer-guide/environments/)

\[8] Hermes Agent — An Agent That Grows With You[ https://hermes-agent.nousresearch.com/](https://hermes-agent.nousresearch.com/)

\[9] 狂揽4万星，换掉OpenClaw太爽了，5美元就能养个AI打工人\_36氪[ http://m.toutiao.com/group/7626724484761829942/?upstream\_biz=doubao](http://m.toutiao.com/group/7626724484761829942/?upstream_biz=doubao)

\[10] Hermes Agent v0.2.0 (v2026.3.12)[ https://github.com/NousResearch/hermes-agent/blob/main/RELEASE\_v0.2.0.md](https://github.com/NousResearch/hermes-agent/blob/main/RELEASE_v0.2.0.md)

\[11] What is Hermes Agent? Understand this self-evolving open-source AI agent in 5 minutes[ https://help.apiyi.com/en/hermes-agent-introduction-beginner-guide-en.html](https://help.apiyi.com/en/hermes-agent-introduction-beginner-guide-en.html)

\[12] GitHub - NousResearch/hermes-agent: The agent that grows with you · GitHub[ https://github.com/nousresearch/hermes-agent](https://github.com/nousresearch/hermes-agent)

\[13] Hermes Agent is OpenClaw’s biggest rival, that not enough people talk about[ https://efficienist.com/hermes-agent-is-openclaws-biggest-rival-that-not-enough-people-talk-about/](https://efficienist.com/hermes-agent-is-openclaws-biggest-rival-that-not-enough-people-talk-about/)

\[14] chore: release v0.7.0 (2026.4.3) #4812[ https://github.com/NousResearch/hermes-agent/pull/4812/files](https://github.com/NousResearch/hermes-agent/pull/4812/files)

\[15] Architecture | Hermes Agent[ https://hermes-agent.nousresearch.com/docs/developer-guide/architecture/](https://hermes-agent.nousresearch.com/docs/developer-guide/architecture/)

\[16] Contributing to Hermes Agent[ https://github.com/Sertug17/hermes-agent/blob/main/CONTRIBUTING.md](https://github.com/Sertug17/hermes-agent/blob/main/CONTRIBUTING.md)

\[17] hermes-agent/AGENTS.md at fefc709b2c4d6ae9b41e9455d8c69da0ab3dd1a5 · erosika/hermes-agent · GitHub[ https://github.com/erosika/hermes-agent/blob/fefc709b2c4d6ae9b41e9455d8c69da0ab3dd1a5/AGENTS.md](https://github.com/erosika/hermes-agent/blob/fefc709b2c4d6ae9b41e9455d8c69da0ab3dd1a5/AGENTS.md)

\[18] hermes-agent/environments/agent\_loop.py at 33c420441a8f40c8a7596ff0e95b14d201585e7f · exa-labs/hermes-agent · GitHub[ https://github.com/exa-labs/hermes-agent/blob/33c420441a8f40c8a7596ff0e95b14d201585e7f/environments/agent\_loop.py](https://github.com/exa-labs/hermes-agent/blob/33c420441a8f40c8a7596ff0e95b14d201585e7f/environments/agent_loop.py)

\[19] hermes-agent/mini\_swe\_runner.py at main · NousResearch/hermes-agent · GitHub[ https://github.com/NousResearch/hermes-agent/blob/main/mini\_swe\_runner.py](https://github.com/NousResearch/hermes-agent/blob/main/mini_swe_runner.py)

\[20] Architecture | Hermes Agent[ https://hermes-agent.nousresearch.com/docs/developer-guide/architecture/](https://hermes-agent.nousresearch.com/docs/developer-guide/architecture/)

\[21] Hermes Agent - Development Guide[ https://github.com/0xbyt4/hermes-agent/blob/main/AGENTS.md](https://github.com/0xbyt4/hermes-agent/blob/main/AGENTS.md)

\[22] Using Hermes as a Python Library[ https://hermes-agent.nousresearch.com/docs/guides/python-library/](https://hermes-agent.nousresearch.com/docs/guides/python-library/)

\[23] convos-assistants/runtime/harness/hermes/src/convos/adapter.py at 8654a596104b21c78c8281eacf3e4a7959433800 · xmtplabs/convos-assistants · GitHub[ https://github.com/xmtplabs/convos-assistants/blob/8654a596104b21c78c8281eacf3e4a7959433800/runtime/harness/hermes/src/convos/adapter.py](https://github.com/xmtplabs/convos-assistants/blob/8654a596104b21c78c8281eacf3e4a7959433800/runtime/harness/hermes/src/convos/adapter.py)

\[24] hermes-agent/website/docs/user-guide/messaging/index.md at b2873fadfb4c39d1653d513e89cd26af044425f8 · kshitijk4poor/hermes-agent · GitHub[ https://github.com/kshitijk4poor/hermes-agent/blob/b2873fadfb4c39d1653d513e89cd26af044425f8/website/docs/user-guide/messaging/index.md](https://github.com/kshitijk4poor/hermes-agent/blob/b2873fadfb4c39d1653d513e89cd26af044425f8/website/docs/user-guide/messaging/index.md)

\[25] hermes-agent/tools/code\_execution\_tool.py at main · NousResearch/hermes-agent · GitHub[ https://github.com/NousResearch/hermes-agent/blob/main/tools/code\_execution\_tool.py](https://github.com/NousResearch/hermes-agent/blob/main/tools/code_execution_tool.py)

\[26] hermes-agent/model\_tools.py at 411c8f2e1f594b46dcba4eb669affc154912e09d · deeploaf/hermes-agent · GitHub[ https://github.com/deeploaf/hermes-agent/blob/411c8f2e1f594b46dcba4eb669affc154912e09d/model\_tools.py](https://github.com/deeploaf/hermes-agent/blob/411c8f2e1f594b46dcba4eb669affc154912e09d/model_tools.py)

\[27] \[特殊字符]深度解剖!Hermes-Agent 源码全解析(架构+核心流程+二次开发指南)-CSDN博客[ https://blog.csdn.net/weixin\_42930866/article/details/160083821](https://blog.csdn.net/weixin_42930866/article/details/160083821)

\[28] Code Execution (Programmatic Tool Calling)[ https://hermes-agent.nousresearch.com/docs/user-guide/features/code-execution/](https://hermes-agent.nousresearch.com/docs/user-guide/features/code-execution/)

\[29] hermes-agent/environments/agent\_loop.py at 33c420441a8f40c8a7596ff0e95b14d201585e7f · exa-labs/hermes-agent · GitHub[ https://github.com/exa-labs/hermes-agent/blob/33c420441a8f40c8a7596ff0e95b14d201585e7f/environments/agent\_loop.py](https://github.com/exa-labs/hermes-agent/blob/33c420441a8f40c8a7596ff0e95b14d201585e7f/environments/agent_loop.py)

\[30] feat(plugins): request-scoped API hooks + tool call correlation IDs[ https://github.com/NousResearch/hermes-agent/pull/5427](https://github.com/NousResearch/hermes-agent/pull/5427)

\[31] hermes3 :3b-llama3.2-q5\_K\_M[ https://ollama.ai/library/hermes3:3b-llama3.2-q5\_K\_M/blobs/c7ec478a7939](https://ollama.ai/library/hermes3:3b-llama3.2-q5_K_M/blobs/c7ec478a7939)

\[32] Code Execution (Programmatic Tool Calling)[ https://hermes-agent.nousresearch.com/docs/user-guide/features/code-execution/](https://hermes-agent.nousresearch.com/docs/user-guide/features/code-execution/)

\[33] \[Feature]: Action Recorder → Cron Scheduler (hermes record) #4439[ https://github.com/NousResearch/hermes-agent/issues/4439](https://github.com/NousResearch/hermes-agent/issues/4439)

\[34] Batch Processing[ https://hermes-agent.nousresearch.com/docs/user-guide/features/batch-processing/](https://hermes-agent.nousresearch.com/docs/user-guide/features/batch-processing/)

\[35] Using Hermes as a Python Library[ https://hermes-agent.nousresearch.com/docs/guides/python-library/](https://hermes-agent.nousresearch.com/docs/guides/python-library/)

\[36] Environments, Benchmarks & Data Generation[ https://hermes-agent.nousresearch.com/docs/developer-guide/environments/](https://hermes-agent.nousresearch.com/docs/developer-guide/environments/)

\[37] hermes-agent/mini\_swe\_runner.py at main · NousResearch/hermes-agent · GitHub[ https://github.com/NousResearch/hermes-agent/blob/main/mini\_swe\_runner.py](https://github.com/NousResearch/hermes-agent/blob/main/mini_swe_runner.py)

> （注：文档部分内容可能由 AI 生成）