# 智能命令行代理（OpenScrapling Agent）需求文档

**文档版本**：2.0  
**编制日期**：2026-06-24  
**项目名称**：OpenScrapling Agent

---


## 1. 引言

### 1.1 项目背景

现代开发者与运维人员频繁面临重复、复杂的网页操作与数据采集任务，同时希望借助自然语言交互提升工作效率。现有工具各有专长但互不联通：

- **OpenCLI**（https://www.npmjs.com/package/@jackwener/opencli）提供统一的命令行接口，将网站、浏览器会话、Electron应用和本地工具转化为确定性CLI接口，服务于人类用户和AI Agent。其核心能力包括：内置80+网站适配器（Bilibili、知乎、小红书、Reddit、HackerNews、Twitter/X等）、浏览器桥接扩展允许AI Agent操作已登录的Chrome浏览器，以及作为本地工具的统一入口（`gh`、`docker`、`ntn`等）。

- **Scrapling**（https://github.com/D4Vinci/Scrapling）是一个自适应的Python网页爬取框架，其解析器能从网站变化中学习并自动重新定位目标元素；其抓取器可开箱即用地绕过Cloudflare Turnstile等反爬系统；其Spider框架支持并发、多会话爬取，具备暂停/恢复和自动代理轮换能力。

两者之间存在天然的互补关系——OpenCLI长于统一调度与接口标准化，Scrapling长于高稳定性数据抓取与反爬对抗——但缺乏一个智能决策层将它们有机串联。

### 1.2 项目目标

本项目旨在构建一个**自包含、可配置模型驱动的智能命令行代理（Agent）**，核心目标如下：

1. **智能理解**：能够理解用户的自然语言指令，自动拆解任务并规划执行步骤。
2. **灵活调度**：统一调用底层工具——OpenCLI原生命令、Scrapling爬虫引擎、本地工具链——完成复杂任务。
3. **模型可配置**：支持灵活配置多种大语言模型（OpenAI、Anthropic、Groq、Ollama等），用户可根据任务复杂度、成本、延迟需求自由切换。
4. **多种交互方式**：提供单次命令、交互式对话、后台服务（HTTP API）三种交互模式。
5. **高度可扩展**：新增工具（网站适配器、自定义Python函数、本地命令）可被Agent自动发现并调用。
6. **持久化记忆**：内置短期对话记忆与长期向量记忆，支持上下文理解和策略优化。

### 1.3 项目范围

**包含**：
- Agent核心模块（规划器、工具注册表、对话管理、LLM客户端）
- 与OpenCLI和Scrapling的深度集成
- 多模型配置管理
- 命令行界面（CLI）与服务接口（HTTP API）
- 短期/长期记忆系统
- 日志与监控系统

**不包含**：
- OpenCLI或Scrapling本身的重大重构（仅使用其现有接口）
- 图形用户界面（GUI）
- 云端部署与横向扩展（初始版本为单机部署）


## 2. 总体描述

### 2.1 用户角色

| 角色 | 描述 | 典型任务 |
|------|------|---------|
| **开发者/数据工程师** | 使用Agent自动化数据采集、监控、报表生成 | 爬取网站数据、定时生成报告 |
| **DevOps/运维人员** | 利用Agent进行网站健康巡检、自动化操作 | 监控服务状态、自动表单填写 |
| **AI应用开发者** | 将Agent作为子模块集成到更大系统中 | 通过API调用Agent能力 |
| **终端用户/研究员** | 通过自然语言与命令行交互获取信息 | 查询热门内容、分析网页结构 |

### 2.2 核心使用场景

| 场景 | 用户输入示例 | Agent行为 |
|------|-------------|----------|
| **数据采集** | “抓取HackerNews今日TOP10标题和链接，保存为CSV。” | 调用`opencli hackernews top`，解析结果并写入CSV |
| **价格监控** | “监控淘宝商品ID=123456的价格，若低于100元则邮件通知我。” | 规划定时任务，使用Scrapling定期抓取，触发条件时调用邮件工具 |
| **自动化运营** | “每天早8点，检查我的GitHub仓库是否有新issue，若有则抓取内容并整理到本地日报。” | 创建cron任务，按计划执行组合操作 |
| **交互式探索** | “分析一下这个网站的结构，帮我找出所有产品列表的URL模式。” | 使用Scrapling抓取多个页面，分析链接规律并反馈 |
| **本地工具增强** | “找出当前目录下所有超过100MB的日志文件，并压缩它们。” | 调用`find`、`gzip`等本地命令（通过OpenCLI external机制） |
| **AI驱动调研** | “帮我分析最近B站和知乎上关于AI大模型的热门讨论，生成一份周报。” | 并行调用多个适配器，汇总数据，生成结构化报告 |


## 3. 功能需求

### 3.1 Agent核心模块

| 功能模块 | 详细描述 | 优先级 |
|---------|---------|--------|
| **意图理解** | 将用户自然语言输入解析为可执行的任务序列 | P0 |
| **任务规划** | 支持ReAct（Reasoning + Acting）或Plan-and-Execute策略，自动拆解复杂任务为多个步骤 | P0 |
| **工具调用** | 根据规划选择合适的工具并执行，支持串行与并行调用 | P0 |
| **错误处理** | 捕获执行错误，尝试自动重试（可配置重试次数），无法解决时反馈用户澄清 | P1 |
| **对话管理** | 维护多轮对话上下文（短期记忆），支持追问、澄清和上下文引用 | P0 |
| **反思与优化** | 执行完成后评估结果质量，必要时重新规划 | P2 |

### 3.2 工具注册与发现

| 功能 | 详细描述 | 优先级 |
|------|---------|--------|
| **自动发现OpenCLI命令** | 读取OpenCLI元数据（`opencli list --json`），为每个命令生成工具描述（名称、参数、用法示例） | P0 |
| **注册Scrapling函数** | 提供Python装饰器或配置文件，将自定义抓取函数注册为工具，附带输入输出Schema（Pydantic模型） | P0 |
| **外部工具链注册** | 通过OpenCLI的`external register`机制注册任意本地命令，Agent可调用并解析输出 | P1 |
| **工具描述生成** | 每个工具须包含自然语言描述、参数说明、使用示例，用于LLM决策 | P0 |
| **动态工具更新** | 支持运行时刷新工具列表，无需重启Agent | P2 |

### 3.3 模型配置管理

| 功能 | 详细描述 | 优先级 |
|------|---------|--------|
| **配置文件管理** | 通过`~/.opencli/agent-config.yaml`配置模型提供商、模型名称、API地址、密钥、超时、温度、最大token等 | P0 |
| **多提供商支持** | 支持OpenAI、Anthropic、Groq、Ollama（本地）、自定义（兼容OpenAI API格式） | P0 |
| **运行时切换** | 通过CLI参数临时覆盖配置（如`--model gpt-4o`、`--provider ollama`） | P1 |
| **模型路由** | 可配置多个模型，按任务类型路由（简单任务用本地模型，复杂任务用高性能模型） | P2 |

### 3.4 交互方式

| 模式 | 命令 | 说明 | 优先级 |
|------|------|------|--------|
| **单次命令** | `opencli agent run "指令"` | 执行后退出，返回结果 | P0 |
| **交互式对话** | `opencli agent chat` | 进入持续对话，支持上下文，内置`/exit`、`/clear`、`/tools`等命令 | P0 |
| **后台服务** | `opencli agent serve --port 8080` | 提供RESTful HTTP API，支持多会话并发 | P1 |

### 3.5 记忆系统

| 功能 | 详细描述 | 优先级 |
|------|---------|--------|
| **短期记忆** | 使用对话缓冲区存储最近N轮交互（可配置，默认20轮），作为LLM上下文 | P0 |
| **长期记忆** | 可选集成向量数据库（Chroma），存储历史任务与执行结果，供Agent检索参考 | P2 |
| **Scrapling自适应数据** | 自动保存Scrapling的`auto_save`选择器学习数据，Agent可调用已学选择器 | P1 |
| **记忆管理命令** | 提供`opencli agent memory clear`、`opencli agent memory stats`等管理命令 | P2 |

### 3.6 日志与监控

| 功能 | 详细描述 | 优先级 |
|------|---------|--------|
| **执行日志** | 记录每次任务执行的完整信息（输入、规划、工具调用、输出、耗时、Token消耗） | P1 |
| **日志级别** | 支持DEBUG/INFO/WARN/ERROR四级日志，通过`--verbose`或环境变量控制 | P1 |
| **成本追踪** | 记录每次LLM调用的Token消耗和预估费用（按模型定价计算） | P2 |


## 4. 非功能需求

### 4.1 性能要求

| 指标 | 要求 |
|------|------|
| 单次指令响应时间（简单任务） | < 3秒（不含LLM推理时间） |
| 单次指令响应时间（复杂任务） | < 15秒（不含LLM推理时间） |
| 后台服务并发支持 | ≥ 10个并发请求 |
| LLM推理超时 | 可配置，默认60秒 |

### 4.2 可用性要求

- 提供清晰的错误提示，指导用户修正输入或配置
- 交互式对话中支持键入`help`查看可用工具列表和示例
- 配置文件提供详细注释和默认值
- 提供`opencli agent doctor`命令检查环境配置

### 4.3 可扩展性要求

- 支持插件化添加新工具（Python函数或Node.js模块）
- 支持自定义LLM接入（通过标准API或本地服务）
- 规划策略可插拔（可替换为不同的推理框架如LangChain、LlamaIndex）
- 工具注册支持动态加载

### 4.4 安全性要求

- 敏感信息（API密钥）通过环境变量或加密配置文件存储，禁止硬编码
- 工具调用遵循用户授权，可设置命令白名单/黑名单
- 禁止执行破坏性操作（如`rm -rf /`），除非用户明确确认（`--force`）
- 后台服务支持可选的API密钥认证

### 4.5 兼容性要求

| 要求 | 规格 |
|------|------|
| Node.js版本 | ≥ 20.0 |
| Python版本 | ≥ 3.10 |
| 操作系统 | Linux、macOS、Windows（WSL2推荐） |
| 浏览器 | Google Chrome/Chromium（已登录目标网站） |


## 5. 架构设计

### 5.1 整体架构视图

```
┌─────────────────────────────────────────────────────────────────┐
│                       用户交互层                                │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────┐ │
│  │ 单次命令模式  │  │ 交互式对话   │  │  HTTP API服务        │ │
│  │ (run)        │  │ (chat)       │  │ (serve)             │ │
│  └──────────────┘  └──────────────┘  └──────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│                   Agent核心层 (Python)                         │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │                    LLM客户端层                          │  │
│  │  ┌────────┐ ┌────────┐ ┌────────┐ ┌─────────────────┐ │  │
│  │  │ OpenAI │ │Anthropic│ │ Groq   │ │ Ollama (本地)   │ │  │
│  │  └────────┘ └────────┘ └────────┘ └─────────────────┘ │  │
│  └──────────────────────────────────────────────────────────┘  │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │                    规划器 (Planner)                     │  │
│  │          ReAct / Plan-and-Execute 策略引擎              │  │
│  └──────────────────────────────────────────────────────────┘  │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │                   工具注册表 (Tool Registry)            │  │
│  │  ┌────────────┐ ┌────────────┐ ┌────────────────────┐ │  │
│  │  │OpenCLI命令 │ │Scrapling   │ │ 外部本地工具       │ │  │
│  │  │  (自动发现) │ │ (手动注册) │ │ (external注册)    │ │  │
│  │  └────────────┘ └────────────┘ └────────────────────┘ │  │
│  └──────────────────────────────────────────────────────────┘  │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │                    记忆管理器                           │  │
│  │  ┌────────────┐ ┌────────────┐ ┌────────────────────┐ │  │
│  │  │ 短期记忆   │ │ 长期记忆   │ │ Scrapling自适应   │ │  │
│  │  │ (Buffer)   │ │ (Chroma)   │ │ 数据              │ │  │
│  │  └────────────┘ └────────────┘ └────────────────────┘ │  │
│  └──────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│                      执行引擎层                                │
│  ┌──────────────────┐  ┌──────────────────┐  ┌─────────────┐  │
│  │  OpenCLI Bridge  │  │ Scrapling Engine │  │ 本地工具链  │  │
│  │  (Node.js)       │  │ (Python)         │  │ (gh/docker) │  │
│  └──────────────────┘  └──────────────────┘  └─────────────┘  │
└─────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│                      数据持久化层                              │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────┐ │
│  │ SQLite       │  │ Chroma       │  │ 文件系统             │ │
│  │ (对话历史)   │  │ (向量记忆)   │  │ (日志/缓存/导出)    │ │
│  └──────────────┘  └──────────────┘  └──────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
```

### 5.2 数据流（以单次命令为例）

```
1. 用户输入 → CLI解析参数 → 加载配置
2. CLI启动Python Agent进程（或通过IPC连接常驻进程）
3. Agent加载配置，初始化LLM客户端
4. Agent获取工具注册表（从OpenCLI元数据 + 手动注册的Scrapling函数）
5. 将用户指令 + 工具描述 + 对话上下文拼接成Prompt，请求LLM
6. LLM返回规划（ReAct格式的思考-行动循环 或 JSON格式的执行计划）
7. Agent按计划依次调用工具：
   a. OpenCLI命令 → 通过subprocess调用 `opencli <command>`
   b. Scrapling函数 → 直接调用Python函数
   c. 外部工具 → 通过OpenCLI external机制调用
8. 收集工具输出，必要时再次请求LLM进行反思
9. 最终结果格式化后输出到CLI
10. 记录日志、更新记忆（对话历史 + 可选向量存储）
```

### 5.3 进程通信架构

考虑到OpenCLI基于Node.js而Scrapling基于Python，本项目采用**混合架构**，有三种通信方案可选：

| 方案 | 描述 | 适用场景 |
|------|------|---------|
| **方案A：subprocess调用** | CLI启动Python子进程，通过stdin/stdout通信 | 单次命令模式（`run`），简单可靠 |
| **方案B：常驻Python服务** | Python Agent作为常驻服务（HTTP或gRPC），CLI通过API调用 | 交互式对话（`chat`）和服务模式（`serve`），高性能 |
| **方案C：混合** | 默认使用方案B，回退到方案A | 生产推荐 |

**推荐方案B**：Python Agent作为常驻服务，使用`python-shell`或HTTP本地通信，避免重复加载模型和工具的开销。


## 6. 技术栈

### 6.1 核心技术栈总览

| 层级 | 技术选型 | 版本要求 | 用途 |
|------|---------|---------|------|
| **CLI框架** | Node.js + OpenCLI | Node.js ≥ 20.0 | 命令行入口、适配器管理、浏览器桥接 |
| **Agent核心** | Python 3.10+ | ≥ 3.10 | 智能决策、工具调度、记忆管理 |
| **LLM框架** | LangChain | `langchain-core≥0.3.0` | 统一LLM接口、工具调用、链式推理 |
| **Web框架** | FastAPI | ≥ 0.131.0 | HTTP API服务 |
| **数据验证** | Pydantic | ≥ 2.0.0 | 配置管理、工具Schema定义 |
| **向量数据库** | Chroma（可选） | 最新稳定版 | 长期记忆存储 |
| **本地LLM** | Ollama（可选） | 最新稳定版 | 本地模型推理 |
| **数据库** | SQLite | 内置 | 对话历史、配置存储 |
| **日志** | Python logging + structlog | 标准库 | 结构化日志 |

### 6.2 OpenCLI 技术详述

OpenCLI是由Apache Arrow/DataFusion PMC成员jackwener开发的开源项目，GitHub已获8300+ Star。

**核心架构**：
- **双引擎架构**：浏览器引擎（通过Playwright控制Chrome）+ 本地命令引擎
- **Browser Bridge**：Chrome扩展 + 本地守护进程（默认端口19825），为OpenCLI与浏览器提供通信桥梁
- **双模执行**：浏览器模式（复用登录状态）+ 轻量模式（直接HTTP请求）

**关键依赖**：
- Node.js ≥ 20.0 或 Bun 1.0+
- Google Chrome/Chromium（已登录目标网站）
- Playwright MCP Bridge扩展

**主要能力**：
- 内置80+网站适配器（Bilibili、知乎、小红书、Reddit、HackerNews、Twitter/X等）
- 浏览器操作原语：`open`、`click`、`type`、`fill`、`select`、`extract`、`screenshot`等
- AI Agent集成：`opencli-browser` skill支持Claude Code、Cursor等AI工具驱动浏览器
- 本地工具中枢：注册`gh`、`docker`、`ntn`（Notion）等任意本地CLI工具

**环境变量**：

| 变量 | 默认值 | 描述 |
|------|--------|------|
| `OPENCLI_DAEMON_PORT` | 19825 | 守护进程-扩展桥接HTTP端口 |
| `OPENCLI_PROFILE` | — | 多Chrome配置文件时的默认选择 |
| `OPENCLI_BROWSER_CONNECT_TIMEOUT` | 30 | 浏览器连接等待秒数 |
| `OPENCLI_BROWSER_COMMAND_TIMEOUT` | 60 | 单条浏览器命令等待秒数 |
| `OPENCLI_CDP_ENDPOINT` | — | Chrome DevTools Protocol端点 |
| `OPENCLI_VERBOSE` | false | 启用详细日志 |

### 6.3 Scrapling 技术详述

Scrapling是一个自适应的Python网页爬取框架，GitHub拥有高活跃度，测试覆盖率达92%，完整类型提示覆盖。

**核心架构（五大组件）**：
- **Fetcher层**：`Fetcher`（HTTP请求）、`StealthyFetcher`（反爬绕过）、`DynamicFetcher`（浏览器自动化）
- **Parser层**：自适应解析器，支持CSS/XPath/文本/正则多选择器，可自动重新定位变更后的元素
- **Spider层**：全功能爬虫框架，支持并发、多会话、暂停/恢复、自动代理轮换
- **Session层**：`FetcherSession`、`StealthySession`、`DynamicSession`，管理Cookie和状态
- **AI集成层**：内置MCP Server，可与Claude/Cursor等AI工具配合

**关键能力**：
- 反爬绕过：开箱即用绕过Cloudflare Turnstile/Interstitial
- TLS指纹伪造：可伪装浏览器TLS指纹，支持HTTP/3
- 代理轮换：内置`ProxyRotator`，支持循环或自定义策略
- DNS防泄漏：可选DNS-over-HTTPS（Cloudflare DoH）
- 异步支持：完整的async/await支持
- 缓存机制：磁盘缓存响应，便于迭代开发
- 自动选择器生成：为任意元素生成健壮的CSS/XPath选择器

**安装说明**：
```bash
pip install scrapling
# 动态抓取依赖（Playwright等）为可选安装
# scrapling install 会自动下载Chromium、Camoufox反指纹套件
```

### 6.4 LangChain 技术详述

LangChain是构建LLM应用的核心框架：

**版本要求**：
- Python ≥ 3.8，推荐3.10+
- 核心依赖：`langchain-core≥0.3.0`、`langchain-community≥0.3.2`

**在本项目中的用途**：
- **Chat Models**：统一接口调用OpenAI、Anthropic、Groq、Ollama等
- **Tools**：将OpenCLI命令、Scrapling函数封装为LangChain Tool对象
- **Agents**：使用`create_react_agent`或`PlanAndExecute`实现任务规划
- **Memory**：使用`ConversationBufferMemory`或`VectorStoreRetrieverMemory`实现记忆
- **Callbacks**：监控Token消耗、执行时间

### 6.5 FastAPI 技术详述

FastAPI用于提供HTTP API服务：

**版本要求**：≥ 0.131.0

**在本项目中的用途**：
- 提供`POST /chat`接口，接收`{"message": "指令", "session_id": "可选"}`
- 提供`GET /tools`接口，列出所有已注册工具
- 提供`GET /health`健康检查
- 自动生成OpenAPI文档（`/docs`）
- 支持WebSocket（可选，用于流式响应）

### 6.6 Ollama（可选本地模型）

Ollama用于本地部署开源大模型：

**系统要求**：
- **操作系统**：macOS（Intel/M1/M2）、Linux（Ubuntu 20.04+）、Windows 10/11（WSL2）
- **基础配置**：4核CPU + 8GB内存（支持7B参数模型）
- **推荐配置**：NVIDIA GPU（CUDA 11.7+）+ 16GB+内存

**在本项目中的用途**：
- 提供无需API Key的本地LLM推理
- 适用于简单任务或成本敏感场景
- 通过`provider: "ollama"`配置启用

### 6.7 Chroma（可选向量数据库）

Chroma用于长期记忆的向量存储：

**技术特性**：
- 默认使用HNSW（Hierarchical Navigable Small World）向量索引
- 内存优先存储引擎，通过LSM树管理写入
- 单节点可实现每秒3万次向量插入，99%查询延迟<20ms

**在本项目中的用途**：
- 存储历史任务 embeddings，供相似任务检索
- 存储Scrapling学习到的选择器模式
- 可选功能，默认关闭


## 7. 用户界面（CLI）设计

### 7.1 全局配置命令

```bash
# 查看当前配置
opencli agent config show

# 设置配置项
opencli agent config set llm.provider=openai
opencli agent config set llm.model=gpt-4-turbo
opencli agent config set llm.temperature=0.3

# 重置配置为默认值
opencli agent config reset
```

### 7.2 子命令详情

#### 7.2.1 `run` — 单次执行

```bash
opencli agent run "用户指令" [选项]
```

| 选项 | 说明 | 示例 |
|------|------|------|
| `--config <path>` | 指定配置文件路径 | `--config ./my-config.yaml` |
| `--model <name>` | 临时覆盖模型 | `--model gpt-4o` |
| `--provider <name>` | 临时覆盖提供商 | `--provider ollama` |
| `--verbose` | 显示详细执行日志 | `--verbose` |
| `--json` | 以JSON格式输出结果 | `--json` |

#### 7.2.2 `chat` — 交互式对话

```bash
opencli agent chat [选项]
```

| 选项 | 说明 |
|------|------|
| `--context <text>` | 设置初始上下文 |
| `--session <id>` | 指定会话ID（恢复历史对话） |
| `--no-memory` | 禁用记忆（每次独立） |

**交互内建命令**：
- `/exit` 或 `Ctrl+D` — 退出对话
- `/clear` — 清空当前会话记忆
- `/tools` — 列出所有可用工具
- `/model <name>` — 切换模型
- `/verbose` — 切换详细模式
- `/save <path>` — 保存对话记录到文件

#### 7.2.3 `serve` — 启动HTTP服务

```bash
opencli agent serve [选项]
```

| 选项 | 默认值 | 说明 |
|------|--------|------|
| `--port` | 8080 | 监听端口 |
| `--host` | 127.0.0.1 | 监听地址 |
| `--workers` | 1 | 工作进程数 |
| `--api-key` | — | API认证密钥（可选） |

**API端点**：
- `POST /chat` — 发送指令，返回结果
- `GET /tools` — 列出所有工具
- `GET /health` — 健康检查
- `GET /docs` — OpenAPI文档

#### 7.2.4 `tools` — 工具管理

```bash
# 列出所有已注册工具
opencli agent tools list

# 查看工具详情
opencli agent tools describe <tool-name>

# 刷新工具缓存（重新发现OpenCLI命令）
opencli agent tools refresh
```

#### 7.2.5 `memory` — 记忆管理

```bash
# 清空当前会话记忆
opencli agent memory clear

# 查看记忆统计
opencli agent memory stats

# 导出记忆到文件
opencli agent memory export <path>
```

#### 7.2.6 `doctor` — 环境检查

```bash
opencli agent doctor
```

检查项：
- Node.js版本（≥20.0）
- Python版本（≥3.10）
- OpenCLI是否正确安装
- Scrapling是否正确安装
- Chrome/Chromium是否已安装
- Browser Bridge扩展是否已安装
- 配置文件是否存在且格式正确


## 8. 配置文件规范

### 8.1 配置文件位置

- 全局配置：`~/.opencli/agent-config.yaml`
- 项目配置：`./.opencli/agent-config.yaml`（覆盖全局）

### 8.2 配置示例

```yaml
# ~/.opencli/agent-config.yaml
# OpenScrapling Agent 配置文件

llm:
  # 提供商: openai, anthropic, groq, ollama, custom
  provider: "openai"
  model: "gpt-4-turbo"
  api_key: "${OPENAI_API_KEY}"  # 支持环境变量
  base_url: ""                   # 自定义API地址（可选）
  temperature: 0.3
  max_tokens: 2000
  timeout: 60

  # 多模型路由（可选）
  routing:
    simple: "ollama/llama3"      # 简单任务用本地模型
    complex: "openai/gpt-4-turbo" # 复杂任务用高性能模型

agent:
  strategy: "react"              # react | plan-execute
  max_iterations: 10
  max_retries: 3
  verbose: false
  memory:
    enabled: true
    max_history: 20              # 短期记忆轮数
    long_term:
      enabled: false             # 默认关闭，需手动启用
      provider: "chroma"
      persist_dir: "~/.opencli/agent-memory"

tools:
  # 自动发现OpenCLI所有命令
  auto_discover: true
  # 排除列表（避免递归）
  exclude:
    - "agent"
    - "help"
  # 白名单（仅当auto_discover为false时生效）
  # include:
  #   - "bilibili"
  #   - "hackernews"

  # Scrapling工具注册
  scrapling:
    enabled: true
    adaptive: true               # 默认开启自适应模式
    stealthy: true               # 默认开启隐秘模式

logging:
  level: "INFO"                  # DEBUG | INFO | WARN | ERROR
  file: "~/.opencli/agent.log"
  max_size_mb: 100
  retention_days: 7
```

### 8.3 环境变量

| 变量 | 用途 |
|------|------|
| `OPENAI_API_KEY` | OpenAI API密钥 |
| `ANTHROPIC_API_KEY` | Anthropic API密钥 |
| `GROQ_API_KEY` | Groq API密钥 |
| `OPENCLI_AGENT_CONFIG` | 覆盖配置文件路径 |
| `OPENCLI_AGENT_VERBOSE` | 启用详细日志（同`--verbose`） |


## 9. 开发计划

### 9.1 里程碑

| 阶段 | 周期 | 里程碑 | 交付物 |
|------|------|--------|--------|
| **第一阶段：原型** | 2周 | 实现Agent核心与单一模型（OpenAI）集成 | `run`命令可用，基础OpenCLI命令自动发现 |
| **第二阶段：扩展** | 3周 | 多模型支持、交互式对话、Scrapling集成 | `chat`命令可用，Scrapling工具注册 |
| **第三阶段：服务化** | 2周 | HTTP API服务、长期记忆 | `serve`命令可用，Chroma集成 |
| **第四阶段：优化** | 2周 | 性能优化、文档完善、测试覆盖 | 完整文档、测试覆盖率≥80% |
| **总工期** | 9周 | — | — |

### 9.2 依赖清单

#### Node.js依赖（CLI层）
```json
{
  "dependencies": {
    "@jackwener/opencli": "^1.8.4",
    "commander": "^12.0.0",
    "dotenv": "^16.0.0",
    "chalk": "^5.0.0"
  }
}
```

#### Python依赖（Agent核心）
```txt
# requirements.txt
langchain-core>=0.3.0
langchain-community>=0.3.2
langchain-openai>=0.1.0
langchain-anthropic>=0.1.0
langchain-groq>=0.1.0
pydantic>=2.0.0
fastapi>=0.131.0
uvicorn>=0.30.0
chromadb>=0.5.0  # 可选
scrapling>=最新版
playwright>=1.40.0  # Scrapling动态抓取依赖
python-dotenv>=1.0.0
pyyaml>=6.0
structlog>=24.0.0
```


## 10. 约束与假设

### 10.1 技术约束

| 约束 | 说明 |
|------|------|
| OpenCLI依赖 | 需已安装`@jackwener/opencli`并正确配置Browser Bridge扩展 |
| Scrapling依赖 | 需已安装Scrapling及其可选依赖（Playwright等） |
| 浏览器依赖 | 需安装Google Chrome/Chromium并登录目标网站 |
| LLM API费用 | 使用OpenAI/Anthropic/Groq等云服务会产生费用，需用户自备API密钥 |
| 网络要求 | 复杂网页交互依赖稳定的网络连接 |

### 10.2 设计假设

- 用户具备基本的命令行使用能力
- 用户能够理解AI生成结果的局限性，需人工复核关键操作（如支付、删除）
- OpenCLI和Scrapling保持向后兼容，API不出现破坏性变更
- 目标网站遵守robots.txt，用户对抓取行为负法律责任

### 10.3 安全约束

- API密钥不得硬编码，必须通过环境变量或加密配置注入
- 禁止Agent自动执行破坏性操作（如`rm -rf`、`DROP TABLE`），除非用户显式确认
- 后台服务默认监听127.0.0.1，避免暴露到公网


## 11. 附录

### 11.1 术语表

| 术语 | 定义 |
|------|------|
| **Agent** | 智能体，利用大语言模型进行自主决策与工具调用的程序 |
| **OpenCLI** | 将网站、浏览器会话和本地工具转化为确定性CLI接口的开源工具 |
| **Scrapling** | 自适应Python网页爬取框架，具备反爬绕过和智能元素定位能力 |
| **ReAct** | Reasoning + Acting，一种Agent推理与行动交替的推理范式 |
| **工具（Tool）** | Agent可调用的功能单元，如OpenCLI命令、Scrapling函数、本地脚本 |
| **Browser Bridge** | OpenCLI的Chrome扩展 + 本地守护进程，实现CLI与浏览器的通信 |
| **自适应解析** | Scrapling的核心能力，从网站结构变化中学习并自动重新定位元素 |
| **MCP** | Model Context Protocol，Scrapling内置的AI集成协议 |

### 11.2 参考资源

| 资源 | 地址 |
|------|------|
| OpenCLI npm包 | https://www.npmjs.com/package/@jackwener/opencli |
| OpenCLI GitHub | https://github.com/jackwener/opencli |
| Scrapling GitHub | https://github.com/D4Vinci/Scrapling |
| Scrapling 中文文档 | https://github.com/D4Vinci/Scrapling/blob/main/docs/README_CN.md |
| Scrapling 完整文档 | https://scrapling.readthedocs.io/ |
| LangChain 文档 | https://python.langchain.com/ |
| FastAPI 文档 | https://fastapi.tiangolo.com/ |
| Ollama 文档 | https://ollama.com/ |
| Chroma 文档 | https://www.trychroma.com/ |

### 11.3 版本历史

| 版本 | 日期 | 变更说明 |
|------|------|---------|
| 1.0 | 2026-06-24 | 初始版本 |
| 2.0 | 2026-06-24 | 新增完整技术栈说明、GitHub/NPM地址、详细架构设计、配置文件规范 |

---

**文档结束**