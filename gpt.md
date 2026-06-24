下面是升级后的 **完整需求文档 v0.2**。我把你给的项目地址、技术栈、系统架构、模块边界、功能细节、评论采集场景、Agent 多模型驱动、MVP 路线都放进去了。

以下文档中，**OpenCLI / Scrapling 的项目能力说明来自公开项目页**；产品设计、架构拆解和功能规划是基于我们前面对话做的方案推演。OpenCLI 官方描述其可把网站、浏览器会话、Electron 应用和本地工具转成给人和 AI Agent 使用的确定性接口，并可通过已登录浏览器进行导航、点击、输入、提取等操作；Scrapling 文档显示其支持 Spider、Fetcher、DynamicFetcher、Session、Proxy、异步、暂停恢复、自适应元素定位和 MCP 集成等能力。([GitHub][1]) ([GitHub][2]) ([GitHub][2])

---

# OpenScrap Agent 需求文档 v0.2

## 0. 项目基础信息

### 0.1 项目名称

**OpenScrap Agent**

中文名候选：

```text
智能网页数据采集与分析 Agent
自修复网页数据 Agent
Web Data Agent Runtime
评论采集与网页数据分析智能体
```

### 0.2 一句话定位

**OpenScrap Agent 是一个能自己打开网页、理解页面、操作浏览器、生成爬虫规则、批量抓取数据、自动修复失败、持续监控并输出报告的智能网页数据 Agent。**

### 0.3 核心组合

```text
OpenCLI 负责：
浏览器操作、登录态复用、网页交互、命令化、Agent 操作网页

Scrapling 负责：
网页抓取、字段解析、批量爬取、动态页面处理、自适应元素定位、数据导出

OpenScrap Agent 负责：
任务理解、模型调度、流程规划、工具编排、结果校验、自动修复、报告生成
```

---

## 1. 参考项目地址

### 1.1 OpenCLI

用户提供的 npm 地址：

```text
https://www.npmjs.com/package/@jackwener/opencli
```

公开 GitHub 地址：

```text
https://github.com/jackwener/OpenCLI
```

OpenCLI 官方 README 中说明，它可以将网站、浏览器会话、Electron 应用和本地工具转为确定性接口，并支持 AI Agent 通过已登录 Chrome 执行导航、点击、输入、提取、检查页面等操作。OpenCLI npm 安装方式要求 Node.js >= 20。([GitHub][1])

### 1.2 Scrapling

用户提供的中文文档地址：

```text
https://github.com/D4Vinci/Scrapling/blob/main/docs/README_CN.md
```

Scrapling 中文 README 中说明，它提供 Spider、Fetcher、DynamicFetcher、Session、异步支持、暂停恢复、Streaming、robots.txt 可选合规、自适应元素定位、MCP 服务器等能力；安装要求 Python 3.10 或更高版本。([GitHub][2]) ([GitHub][2])

---

## 2. 项目背景

网页数据采集现在主要有三种常见方式：

### 2.1 传统爬虫

传统爬虫通过 HTTP 请求、解析 HTML、CSS Selector、XPath、正则等方式抓取数据。

优点：

```text
速度快
成本低
适合公开页面
适合批量抓取
适合结构稳定的网站
```

缺点：

```text
遇到登录态页面复杂
遇到动态加载页面复杂
遇到滚动加载评论区复杂
遇到页面结构变化容易失效
遇到搜索、筛选、点击、弹窗等交互成本高
```

### 2.2 浏览器自动化

浏览器自动化通过真实浏览器完成点击、输入、滚动、截图、DOM 读取。

优点：

```text
适合复杂网页
适合登录态页面
适合需要点击、搜索、筛选、翻页的场景
更接近真实用户操作路径
```

缺点：

```text
不适合大规模批量抓取
效率低于直接请求
结构化能力不够强
任务复用和长期维护成本高
```

### 2.3 AI Agent 操作网页

AI Agent 可以理解自然语言任务，然后操作网页完成目标。

优点：

```text
用户门槛低
自然语言驱动
适合探索未知页面
可以处理非固定流程
```

缺点：

```text
执行成本高
每次都重新推理
稳定性不足
容易误点或遗漏
不适合高频、大批量、长期任务
```

### 2.4 本项目的机会

OpenScrap Agent 试图把三者结合起来：

```text
AI Agent 负责理解任务和规划
OpenCLI 负责真实网页操作和登录态交互
Scrapling 负责批量抓取和结构化解析
Recipe 负责沉淀任务，让任务可重复、可修复、可监控
```

这样可以形成一个完整闭环：

```text
自然语言任务
  ↓
Agent 理解目标
  ↓
OpenCLI 探索和操作网页
  ↓
Scrapling 生成和执行抓取规则
  ↓
结果校验
  ↓
失败修复
  ↓
结构化导出 / 分析报告 / 定时监控
```

---

## 3. 产品目标

## 3.1 总目标

打造一个 **多模型驱动、可配置、可扩展、可自修复的网页数据采集 Agent Runtime**。

用户只需要描述：

```text
我要抓哪个网页
我要什么字段
我要抓多少
我要不要评论
我要不要分析
我要不要定时监控
我要导出什么格式
```

系统自动完成：

```text
打开网页
识别网页类型
判断是否需要登录
操作搜索、筛选、滚动、翻页
识别字段
生成抓取规则
执行抓取
去重清洗
校验质量
失败修复
保存数据
生成报告
```

## 3.2 核心目标

```text
1. 支持自然语言驱动网页数据任务
2. 支持多模型配置，不同任务可使用不同模型
3. 支持 OpenCLI 浏览器操作能力
4. 支持 Scrapling 抓取和解析能力
5. 支持 recipe 任务沉淀
6. 支持评论采集和评论分析
7. 支持定时监控和变化检测
8. 支持自动修复选择器
9. 支持 CSV / JSONL / SQLite / Excel / Markdown 导出
10. 支持给外部 Agent 或 MCP 工具调用
```

## 3.3 非目标

第一阶段不做：

```text
1. 不做验证码绕过
2. 不做权限绕过
3. 不做恶意高频请求
4. 不做接口签名破解
5. 不承诺抓到平台数据库中的绝对全部评论
6. 不做攻击性扫描
7. 不做分布式爬虫集群
8. 不做完整企业级 BI 平台
```

---

# 4. 目标用户

## 4.1 开发者

核心需求：

```text
快速生成爬虫
减少写 CSS / XPath / 翻页 / 去重 / 重试代码
把网页操作转成 CLI
把任务接入脚本、CI、Agent、MCP
```

典型使用：

```bash
openscrap generate https://example.com/products --fields title,price,link
openscrap run recipes/products.yaml
```

## 4.2 数据分析人员

核心需求：

```text
从网页采集结构化数据
导出 CSV / Excel / SQLite
做评论分析、价格分析、内容趋势分析
不想写复杂爬虫代码
```

## 4.3 运营 / 市场 / 品牌人员

核心需求：

```text
竞品价格监控
评论区用户反馈分析
内容平台趋势分析
爆款标题结构分析
负面舆情监控
```

## 4.4 研究人员 / 学生

核心需求：

```text
自动收集公开资料
整理论文、博客、新闻、报告
生成主题分类和研究脉络
输出资料矩阵
```

## 4.5 AI Agent 开发者

核心需求：

```text
给 Agent 提供稳定网页工具
让 Agent 不再低效盲点网页
把网页探索结果沉淀为 recipe
把一次性网页操作变成可复用工具
```

---

# 5. 产品核心能力总览

## 5.1 能力地图

```text
OpenScrap Agent
├─ 自然语言任务理解
├─ 多模型调度
├─ 浏览器操作
│  ├─ 打开网页
│  ├─ 登录态复用
│  ├─ 点击
│  ├─ 输入
│  ├─ 滚动
│  ├─ 翻页
│  ├─ 展开评论
│  └─ DOM / 截图 / 网络信息读取
├─ 网页结构分析
│  ├─ 列表识别
│  ├─ 详情页识别
│  ├─ 字段识别
│  ├─ 分页识别
│  └─ 动态加载识别
├─ Recipe 生成
├─ Scrapling 抓取执行
│  ├─ Fetcher
│  ├─ DynamicFetcher
│  ├─ Spider
│  ├─ Session
│  └─ Selector
├─ 评论采集
├─ 数据去重
├─ 数据校验
├─ 自动修复
├─ 定时监控
├─ 报告生成
└─ 数据导出
```

---

# 6. 核心场景详细说明

## 6.1 单网页结构化抓取

### 用户输入

```bash
openscrap agent "从这个网页抓取商品名称、价格、评分、评论数和链接：https://example.com/products"
```

### 系统执行流程

```text
1. Agent 解析任务目标
2. Browser Controller 打开网页
3. Analyzer 判断网页类型
4. 提取商品列表区域
5. 识别字段候选
6. 生成 recipe
7. 用 Scrapling 试抓 10 条
8. 检查字段完整率
9. 批量抓取
10. 导出 CSV / JSONL
```

### 输出示例

```csv
title,price,rating,comment_count,url
商品A,199,4.8,238,https://example.com/a
商品B,299,4.6,120,https://example.com/b
```

---

## 6.2 自动生成爬虫规则

### 用户输入

```bash
openscrap generate https://example.com/news --fields title,author,time,content
```

### 输出 recipe

```yaml
name: example_news
type: article_list
start_url: https://example.com/news

mode:
  browser_first: true
  scraper_engine: scrapling

fields:
  title:
    selector: ".news-title"
    type: text
    required: true

  author:
    selector: ".author"
    type: text
    required: false

  publish_time:
    selector: ".publish-time"
    type: datetime
    required: false

  content_url:
    selector: ".news-title a"
    type: attr
    attr: href
    required: true

pagination:
  type: next_button
  selector: ".next-page"
  max_pages: 20

output:
  format: jsonl
  path: outputs/example_news.jsonl

quality:
  min_field_complete_rate: 0.8
```

---

## 6.3 评论采集：单视频评论

这是我们讨论中最重要的落地场景之一。

### 用户输入

```bash
openscrap agent "帮我爬取这个作者某个视频下面所有可见评论，导出昵称、评论内容、发布时间、点赞数、回复数，并做主题分析：https://xxx.com/video/123"
```

### 产品表述边界

准确表述应为：

```text
抓取用户有权限访问、通过页面正常加载方式可见的全部评论。
```

不应承诺：

```text
抓取平台数据库里的绝对全部评论
绕过验证码拿评论
绕过权限拿隐藏评论
绕过平台限制拿接口数据
```

### 执行流程

```text
1. OpenCLI 打开视频 URL
2. 判断是否需要登录
3. 进入评论区
4. 滚动评论容器
5. 检测新增评论节点
6. 点击“查看更多回复”
7. 抓取一级评论
8. 抓取二级回复
9. 去重
10. 连续 N 次无新增后停止
11. 导出 comments.csv / comments.jsonl
12. 生成 comment_analysis.md
```

### 可提取字段

```json
{
  "platform": "平台名称",
  "video_url": "视频链接",
  "video_title": "视频标题",
  "author_name": "作者名称",
  "comment_id": "评论ID，如果能取到",
  "user_name": "评论用户昵称",
  "user_profile_url": "评论用户主页",
  "comment_text": "评论内容",
  "comment_time": "评论时间",
  "like_count": 123,
  "reply_count": 5,
  "is_reply": false,
  "parent_comment_id": null,
  "crawl_time": "抓取时间"
}
```

### 停止条件

```yaml
stop_conditions:
  max_comments: 5000
  max_scrolls: 300
  max_runtime_minutes: 30
  no_new_items_rounds: 5
  stop_when_bottom_detected: true
```

### 命令设计

```bash
openscrap comments crawl "https://xxx.com/video/123" \
  --fields user,text,time,likes,replies \
  --expand-replies \
  --output outputs/comments.csv
```

```bash
openscrap comments analyze outputs/comments.csv \
  --report outputs/comment_analysis.md
```

### 分析报告示例

```text
本次共采集可见评论 2864 条。
其中一级评论 1742 条，二级回复 1122 条。

主要讨论主题：
1. 产品价格，占比 28%
2. 使用体验，占比 21%
3. 购买链接，占比 17%
4. 质疑真实性，占比 11%
5. 与竞品对比，占比 9%

高频关键词：
多少钱、链接、真实测评、避雷、好用吗、求教程

负面反馈集中在：
1. 价格偏高
2. 发货慢
3. 宣传和实际不一致
```

---

## 6.4 作者多视频评论采集

### 用户输入

```bash
openscrap agent "打开这个作者主页，抓取最近10条视频下面的可见评论，并分析用户主要关注什么：https://xxx.com/user/abc"
```

### 执行流程

```text
1. 打开作者主页
2. 识别视频列表
3. 选择最近 10 条视频
4. 逐个打开视频详情页
5. 进入评论区
6. 滚动加载评论
7. 展开二级回复
8. 保存每个视频评论
9. 合并去重
10. 按视频维度、时间维度、主题维度分析
11. 输出 CSV + Markdown 报告
```

### 输出文件

```text
outputs/
  author_videos.csv
  author_comments.jsonl
  author_comment_analysis.md
  crawl_log.json
```

---

## 6.5 竞品价格监控

### 用户输入

```bash
openscrap agent "每天监控这几个竞品网站的商品价格、库存和评论数，发现变化后生成报告"
```

### 系统行为

```text
1. 为每个竞品站生成 recipe
2. 每天定时运行
3. 抓取商品标题、价格、库存、评论数、链接
4. 与历史数据对比
5. 检测涨价、降价、下架、新品
6. 生成日报
```

### 报告示例

```text
今日竞品变化：

1. A 品牌核心产品降价 8%
2. B 品牌新增 3 个 SKU
3. C 品牌某商品库存从“有货”变为“缺货”
4. D 品牌评论数增长 18%
```

---

## 6.6 内容趋势分析

### 用户输入

```bash
openscrap agent "分析最近一周关于露营的热门内容，提取标题、点赞数、评论数、高频关键词和爆款标题结构"
```

### 系统行为

```text
1. 搜索关键词
2. 抓取内容列表
3. 抓取标题、作者、发布时间、互动量
4. 抽样抓取评论
5. 聚类话题
6. 总结爆款标题结构
7. 输出趋势报告
```

---

## 6.7 政策公告监控

### 用户输入

```bash
openscrap agent "每天监控指定网站里关于光伏、储能、数字经济的新公告，并输出摘要"
```

### 系统行为

```text
1. 定时打开目标网站
2. 抓取公告标题、时间、正文、附件链接
3. 关键词过滤
4. 检测新增内容
5. 摘要公告内容
6. 按重要程度排序
7. 生成日报
```

---

# 7. 系统架构设计

## 7.1 总体架构

```text
用户
 ↓
CLI / API / Web UI
 ↓
OpenScrap Agent Runtime
 ↓
Model Router
 ↓
Planner / Executor / Extractor / Repairer / Reporter
 ↓
Tool Registry
 ├─ OpenCLI Adapter
 │   ├─ Browser Bridge
 │   ├─ Chrome Profile
 │   ├─ DOM Snapshot
 │   ├─ Click / Type / Scroll
 │   └─ Network Inspect
 │
 ├─ Scrapling Engine
 │   ├─ Fetcher
 │   ├─ DynamicFetcher
 │   ├─ Spider
 │   ├─ Session
 │   ├─ Selector
 │   └─ Adaptive Element Matching
 │
 ├─ Recipe System
 ├─ Storage System
 ├─ Scheduler
 ├─ Report Generator
 └─ Safety Guard
 ↓
数据结果 / 报告 / 任务日志 / 修复后的 recipe
```

---

## 7.2 Agent 执行循环

```text
Observe
  观察用户目标、当前网页、历史 recipe、运行状态

Think
  判断任务类型、难点、是否需要登录、是否需要确认

Plan
  拆解步骤，选择工具，生成执行计划

Act
  调用 OpenCLI / Scrapling / Storage / Report 工具

Verify
  校验字段完整率、数据数量、重复率、错误率

Repair
  如果失败，重新分析页面并修复 recipe

Save
  保存数据、日志、recipe、报告
```

---

# 8. 技术栈设计

## 8.1 总体技术栈

| 层级            | 推荐技术                                  |
| ------------- | ------------------------------------- |
| CLI 主程序       | Node.js + TypeScript                  |
| Agent Runtime | TypeScript 或 Python                   |
| 浏览器操作         | OpenCLI                               |
| 抓取解析          | Scrapling                             |
| Python 服务层    | FastAPI                               |
| Python CLI    | Typer / Click                         |
| 数据校验          | Pydantic                              |
| 配置文件          | YAML / TOML                           |
| 本地数据库         | SQLite                                |
| 生产数据库         | PostgreSQL                            |
| 队列            | Redis + RQ / Celery / BullMQ          |
| 定时任务          | APScheduler / cron / BullMQ Scheduler |
| 日志            | OpenTelemetry / structlog / pino      |
| 报告生成          | Markdown + Jinja2                     |
| 表格导出          | pandas / openpyxl                     |
| Web UI，可选     | Next.js                               |
| 桌面端，可选        | Electron / Tauri                      |
| 模型接入          | OpenAI-compatible API                 |
| Agent 协议，可选   | MCP                                   |

---

## 8.2 为什么 CLI 层用 Node.js + TypeScript

原因：

```text
1. OpenCLI 本身通过 npm 安装，适合 Node.js 生态集成
2. TypeScript 适合做 CLI、配置管理、插件系统和工具注册
3. 方便封装 opencli 命令
4. 方便未来做 MCP Server 或 VS Code / Cursor 插件
5. 方便和前端 UI 共享类型
```

OpenCLI npm 安装路径使用 `npm install -g @jackwener/opencli`，官方 README 说明 npm 安装要求 Node.js >= 20。([GitHub][1])

---

## 8.3 为什么抓取层用 Python + Scrapling

原因：

```text
1. Scrapling 是 Python 抓取框架
2. Python 生态适合数据清洗、分析、导出
3. pandas / openpyxl / sqlite / NLP 工具成熟
4. Scrapling 支持 Fetcher、DynamicFetcher、Spider、Session 等抓取能力
5. Scrapling 支持自适应元素定位，适合做 recipe repair
```

Scrapling 文档显示其需要 Python 3.10+，并且可通过 `pip install scrapling` 安装；Fetcher / Spider 等额外功能需要安装额外依赖。([GitHub][2])

---

## 8.4 推荐仓库结构

```text
openscrap-agent/
├─ README.md
├─ package.json
├─ tsconfig.json
├─ pnpm-lock.yaml
├─ apps/
│  ├─ cli/
│  │  ├─ src/
│  │  │  ├─ index.ts
│  │  │  ├─ commands/
│  │  │  ├─ config/
│  │  │  ├─ opencli/
│  │  │  ├─ agent/
│  │  │  └─ utils/
│  │  └─ package.json
│  │
│  └─ web/
│     ├─ app/
│     ├─ components/
│     └─ package.json
│
├─ packages/
│  ├─ core/
│  │  ├─ planner/
│  │  ├─ router/
│  │  ├─ tools/
│  │  ├─ recipe/
│  │  └─ safety/
│  │
│  ├─ model-providers/
│  │  ├─ openai.ts
│  │  ├─ anthropic.ts
│  │  ├─ gemini.ts
│  │  ├─ ollama.ts
│  │  └─ openai-compatible.ts
│  │
│  └─ shared/
│     ├─ types/
│     └─ schemas/
│
├─ python/
│  ├─ pyproject.toml
│  ├─ openscrap_scraper/
│  │  ├─ main.py
│  │  ├─ api.py
│  │  ├─ runner.py
│  │  ├─ recipe_loader.py
│  │  ├─ extractors.py
│  │  ├─ spiders/
│  │  ├─ comments/
│  │  ├─ repair/
│  │  └─ exporters/
│  │
│  └─ tests/
│
├─ recipes/
│  ├─ examples/
│  ├─ comments/
│  └─ monitors/
│
├─ workspace/
│  ├─ data/
│  ├─ outputs/
│  ├─ logs/
│  ├─ screenshots/
│  └─ cache/
│
└─ docs/
   ├─ architecture.md
   ├─ recipe-spec.md
   ├─ model-config.md
   ├─ comments-agent.md
   └─ safety.md
```

---

# 9. 模块设计

## 9.1 CLI 模块

### 职责

```text
1. 提供用户入口
2. 读取配置
3. 调用 Agent Runtime
4. 调用 OpenCLI
5. 调用 Python Scraper 服务
6. 展示执行进度
7. 输出结果路径
```

### 命令

```bash
openscrap init
openscrap agent "<自然语言任务>"
openscrap inspect <url>
openscrap generate <url> --fields title,price,link
openscrap run <recipe.yaml>
openscrap repair <recipe.yaml>
openscrap comments crawl <url>
openscrap comments analyze <file>
openscrap watch <recipe.yaml>
openscrap export <file> --format csv
openscrap model list
openscrap model add
openscrap doctor
```

---

## 9.2 Agent Core 模块

### 职责

```text
1. 理解用户任务
2. 判断任务类型
3. 生成执行计划
4. 选择模型
5. 选择工具
6. 执行工具调用
7. 校验结果
8. 决定是否继续
9. 触发修复
10. 生成最终回复
```

### 任务类型枚举

```ts
type TaskType =
  | "single_page_extract"
  | "list_page_crawl"
  | "detail_page_crawl"
  | "comment_crawl"
  | "author_comment_crawl"
  | "competitor_monitor"
  | "policy_monitor"
  | "content_trend_analysis"
  | "research_collection"
  | "recipe_repair"
  | "report_generation";
```

---

## 9.3 Model Router 模块

### 职责

```text
1. 管理多个模型
2. 根据任务类型选择模型
3. 处理 fallback
4. 控制成本
5. 控制调用超时
6. 记录模型调用日志
```

### 模型角色

| 角色               | 用途             |
| ---------------- | -------------- |
| planner          | 任务拆解、执行计划      |
| browser_operator | 决定网页操作步骤       |
| extractor        | 字段识别、选择器生成     |
| repairer         | 修复 recipe 和选择器 |
| summarizer       | 数据摘要、报告生成      |
| classifier       | 评论分类、情绪分类      |
| cheap_worker     | 高频低难任务         |

### 配置示例

```yaml
models:
  default:
    provider: openai-compatible
    base_url: http://localhost:11434/v1
    model: qwen2.5-14b
    temperature: 0.2

  planner:
    provider: openai
    model: gpt-4.1
    temperature: 0.2

  extractor:
    provider: local
    model: qwen2.5-coder
    temperature: 0

  repairer:
    provider: openai-compatible
    base_url: http://localhost:11434/v1
    model: deepseek-coder
    temperature: 0

  summarizer:
    provider: gemini
    model: gemini-1.5-pro
    temperature: 0.3
```

---

## 9.4 Browser Controller 模块

### 底层依赖

```text
OpenCLI
Chrome / Chromium
OpenCLI Browser Bridge
本地 Chrome Profile
```

OpenCLI README 说明其 Browser Bridge 通过轻量浏览器扩展和本地 daemon 连接 Chrome / Chromium，并支持多个 Chrome profile。([GitHub][1])

### 职责

```text
1. 打开网页
2. 检测登录态
3. 点击元素
4. 输入文本
5. 滚动页面
6. 滚动评论容器
7. 点击展开更多
8. 点击下一页
9. 读取 DOM snapshot
10. 读取页面状态
11. 截图
12. 读取网络响应
13. 判断弹窗、验证码、登录页
14. 支持人工接管
```

### Browser Tool 接口草案

```ts
interface BrowserController {
  open(url: string, options?: OpenOptions): Promise<PageState>;
  click(selectorOrText: string): Promise<ActionResult>;
  type(selector: string, text: string): Promise<ActionResult>;
  scroll(options: ScrollOptions): Promise<ActionResult>;
  extract(options: ExtractOptions): Promise<ExtractResult>;
  screenshot(options?: ScreenshotOptions): Promise<ScreenshotResult>;
  getDomSnapshot(): Promise<DomSnapshot>;
  getNetworkLogs(): Promise<NetworkLog[]>;
  detectLoginRequired(): Promise<boolean>;
  detectCaptcha(): Promise<boolean>;
}
```

---

## 9.5 Scraper Engine 模块

### 底层依赖

```text
Python 3.10+
Scrapling
Pydantic
FastAPI，可选
pandas
SQLite
```

Scrapling 支持 Fetcher、DynamicFetcher、Spider、多 Session、暂停恢复、Streaming、JSON/JSONL 导出等能力；其 README 还提到智能元素跟踪、相似元素查找和 MCP 服务器。([GitHub][2]) ([GitHub][2])

### 职责

```text
1. 加载 recipe
2. 执行抓取
3. 提取字段
4. 分页处理
5. 列表页到详情页处理
6. 评论区数据处理
7. 去重
8. 重试
9. 限速
10. 数据导出
11. 字段完整率校验
12. 自适应选择器修复
```

### Python 服务接口草案

```python
from pydantic import BaseModel
from typing import Any, Dict, List, Optional

class RunRecipeRequest(BaseModel):
    recipe_path: str
    limit: Optional[int] = None
    output_format: str = "jsonl"

class RunRecipeResult(BaseModel):
    task_id: str
    status: str
    total_items: int
    output_path: str
    error_count: int
    field_complete_rate: Dict[str, float]
```

---

## 9.6 Recipe System 模块

Recipe 是核心资产。

### 职责

```text
1. 保存任务目标
2. 保存网页来源
3. 保存字段定义
4. 保存分页逻辑
5. 保存滚动逻辑
6. 保存登录态要求
7. 保存输出格式
8. 保存停止条件
9. 保存质量校验
10. 保存修复历史
```

### 通用 Recipe 示例

```yaml
version: "0.1"

name: example_product_crawler
type: list_page_crawl

source:
  url: https://example.com/products
  platform: auto
  require_login: auto

browser:
  engine: opencli
  profile: default
  use_browser_first: true
  headless: false

scraper:
  engine: scrapling
  mode: auto
  dynamic: auto
  concurrency: 5
  retry: 3
  rate_limit: 2/s

fields:
  title:
    description: 商品名称
    selector: ".product-card .title"
    type: text
    required: true

  price:
    description: 商品价格
    selector: ".product-card .price"
    type: number
    required: true

  link:
    description: 商品链接
    selector: ".product-card a"
    type: attr
    attr: href
    required: true

pagination:
  type: next_button
  selector: ".next"
  max_pages: 20

dedup:
  keys:
    - link
    - title

quality:
  min_items: 10
  min_complete_rate:
    title: 0.95
    price: 0.9
    link: 0.95

output:
  format: jsonl
  path: outputs/products.jsonl

repair:
  enabled: true
  strategy:
    - adaptive_selector
    - browser_reinspect
    - similar_element
```

---

## 9.7 Comment Intelligence 模块

### 职责

```text
1. 抓取单视频评论
2. 抓取作者多个视频评论
3. 抓取一级评论
4. 抓取二级回复
5. 滚动加载
6. 点击展开回复
7. 评论去重
8. 评论清洗
9. 评论情绪分析
10. 高频问题提取
11. 评论主题聚类
12. 舆情监控
```

### 评论 Recipe 示例

```yaml
version: "0.1"

name: video_comment_crawler
type: comment_crawl

source:
  url: https://xxx.com/video/123
  platform: auto
  require_login: auto

browser:
  engine: opencli
  profile: default
  open_with_browser: true
  comment_container: auto
  scroll_mode: container
  expand_replies: true
  max_reply_expand_clicks: 1000

fields:
  comment_id:
    selector: auto
    type: attr
    attr: data-comment-id
    required: false

  user_name:
    selector: auto
    type: text
    required: true

  user_profile_url:
    selector: auto
    type: attr
    attr: href
    required: false

  comment_text:
    selector: auto
    type: text
    required: true

  comment_time:
    selector: auto
    type: datetime
    required: false

  like_count:
    selector: auto
    type: number
    required: false

  reply_count:
    selector: auto
    type: number
    required: false

stop_conditions:
  max_comments: 5000
  max_scrolls: 300
  no_new_items_rounds: 5
  max_runtime_minutes: 30

dedup:
  strategy:
    - comment_id
    - user_name
    - comment_text
    - comment_time

output:
  format: csv
  path: outputs/comments.csv

analysis:
  enabled: true
  tasks:
    - sentiment
    - topics
    - keywords
    - questions
```

---

## 9.8 Repair 模块

### 职责

```text
1. 检测字段抓取失败
2. 判断失败原因
3. 重新打开网页
4. 对比旧 DOM 和新 DOM
5. 寻找相似元素
6. 生成候选选择器
7. 小样本验证
8. 更新 recipe
9. 保留修复日志
10. 必要时请求人工确认
```

### 失败类型

```text
login_expired
captcha_detected
selector_broken
field_missing
pagination_changed
comment_container_changed
network_error
rate_limited
empty_result
duplicate_too_high
page_layout_changed
```

### 修复流程

```text
1. run recipe
2. 字段完整率低于阈值
3. 标记失败字段
4. 调用 OpenCLI 重新打开页面
5. 抽取 DOM snapshot
6. 调用 Scrapling 相似元素定位
7. 生成候选 selector
8. 试抓 10 条
9. 通过质量校验
10. 写入 recipe 新版本
```

---

# 10. 数据结构设计

## 10.1 comments 表

| 字段                | 类型       | 说明      |
| ----------------- | -------- | ------- |
| id                | text     | 本地唯一 ID |
| platform          | text     | 平台      |
| source_url        | text     | 视频或文章链接 |
| content_title     | text     | 视频或文章标题 |
| author_name       | text     | 作者      |
| comment_id        | text     | 平台评论 ID |
| user_name         | text     | 评论用户昵称  |
| user_profile_url  | text     | 评论用户主页  |
| comment_text      | text     | 评论内容    |
| comment_time      | text     | 评论发布时间  |
| like_count        | integer  | 点赞数     |
| reply_count       | integer  | 回复数     |
| is_reply          | boolean  | 是否二级回复  |
| parent_comment_id | text     | 父评论 ID  |
| crawled_at        | datetime | 抓取时间    |
| raw_json          | json     | 原始数据    |

## 10.2 crawl_tasks 表

| 字段          | 类型       | 说明                         |
| ----------- | -------- | -------------------------- |
| task_id     | text     | 任务 ID                      |
| task_type   | text     | 任务类型                       |
| recipe_name | text     | recipe 名称                  |
| status      | text     | running / success / failed |
| started_at  | datetime | 开始时间                       |
| ended_at    | datetime | 结束时间                       |
| total_items | integer  | 抓取数量                       |
| error_count | integer  | 错误数量                       |
| output_path | text     | 输出路径                       |
| log_path    | text     | 日志路径                       |

## 10.3 recipe_versions 表

| 字段               | 类型       | 说明        |
| ---------------- | -------- | --------- |
| recipe_id        | text     | recipe ID |
| version          | text     | 版本号       |
| file_path        | text     | 文件路径      |
| created_at       | datetime | 创建时间      |
| change_reason    | text     | 修改原因      |
| previous_version | text     | 上一版本      |
| repair_summary   | text     | 修复摘要      |

## 10.4 model_calls 表

| 字段                | 类型      | 说明                             |
| ----------------- | ------- | ------------------------------ |
| call_id           | text    | 模型调用 ID                        |
| task_id           | text    | 关联任务                           |
| model_role        | text    | planner / extractor / repairer |
| provider          | text    | 模型服务商                          |
| model             | text    | 模型名                            |
| prompt_tokens     | integer | 输入 token                       |
| completion_tokens | integer | 输出 token                       |
| latency_ms        | integer | 耗时                             |
| status            | text    | 成功或失败                          |

---

# 11. API 设计草案

## 11.1 创建 Agent 任务

```http
POST /api/tasks
```

请求：

```json
{
  "input": "帮我抓取这个视频下面所有可见评论，并分析用户主要关注点",
  "url": "https://xxx.com/video/123",
  "mode": "semi_auto"
}
```

响应：

```json
{
  "task_id": "task_001",
  "task_type": "comment_crawl",
  "status": "planned",
  "plan": [
    "打开视频页面",
    "定位评论区",
    "滚动加载评论",
    "提取评论字段",
    "导出 CSV",
    "生成分析报告"
  ]
}
```

## 11.2 运行 Recipe

```http
POST /api/recipes/run
```

请求：

```json
{
  "recipe_path": "recipes/video_comments.yaml",
  "limit": 5000,
  "output_format": "csv"
}
```

响应：

```json
{
  "task_id": "task_002",
  "status": "running",
  "log_url": "/api/tasks/task_002/logs"
}
```

## 11.3 修复 Recipe

```http
POST /api/recipes/repair
```

请求：

```json
{
  "recipe_path": "recipes/video_comments.yaml",
  "failed_fields": ["comment_text", "like_count"]
}
```

响应：

```json
{
  "status": "repaired",
  "new_recipe_path": "recipes/video_comments.v2.yaml",
  "changes": [
    {
      "field": "comment_text",
      "old_selector": ".comment-text",
      "new_selector": ".reply-content .text"
    }
  ]
}
```

---

# 12. 配置文件设计

```yaml
app:
  name: OpenScrapAgent
  workspace: ./workspace

runtime:
  mode: local
  default_language: zh-CN
  max_task_steps: 30

opencli:
  command: opencli
  profile: default
  browser_session: work
  timeout_seconds: 60
  screenshot_enabled: true

scrapling:
  python_path: python
  runner: python/openscrap_scraper/main.py
  concurrency: 5
  retry: 3
  timeout_seconds: 30
  rate_limit: 2/s
  respect_robots_txt: true

models:
  default:
    provider: openai-compatible
    base_url: http://localhost:11434/v1
    model: qwen2.5-14b

  planner:
    provider: openai
    model: gpt-4.1
    temperature: 0.2

  extractor:
    provider: local
    model: qwen2.5-coder
    temperature: 0

  repairer:
    provider: local
    model: deepseek-coder
    temperature: 0

  summarizer:
    provider: openai-compatible
    model: local-summary-model
    temperature: 0.3

storage:
  type: sqlite
  sqlite_path: ./workspace/data/openscrap.db

output:
  default_format: jsonl
  output_dir: ./workspace/outputs

safety:
  stop_on_captcha: true
  stop_on_permission_error: true
  require_confirmation:
    - login_required
    - form_submit
    - large_crawl
    - publish_action
    - external_post
  max_items_per_task: 10000
  max_runtime_minutes: 60
```

---

# 13. 安全与合规边界

## 13.1 允许能力

```text
1. 抓取公开网页中可访问内容
2. 抓取用户自己登录后有权限看到的内容
3. 使用正常页面滚动和翻页加载评论
4. 导出用户可见数据
5. 做去重、清洗、统计、分析
6. 做定时监控
7. 页面结构变化后修复选择器
```

## 13.2 禁止能力

```text
1. 绕过验证码
2. 绕过登录权限
3. 破解接口签名
4. 绕过平台风控
5. 攻击性扫描
6. 高频恶意请求
7. 获取用户无权访问的数据
8. 批量采集敏感个人信息
9. 伪装成恶意流量
10. 删除、发布、修改网页内容，除非用户明确确认
```

## 13.3 人工确认场景

```text
1. 需要登录
2. 需要提交表单
3. 需要批量抓取大量数据
4. 检测到验证码
5. 检测到风控提示
6. 涉及导出个人信息字段
7. 需要发布、评论、点赞、关注等写操作
8. 需要访问企业后台或私有系统
```

---

# 14. MVP 范围

## 14.1 第一版必须做

```text
1. openscrap init
2. openscrap agent
3. openscrap inspect
4. openscrap generate
5. openscrap run
6. openscrap comments crawl
7. CSV / JSONL 导出
8. 基础 recipe 系统
9. 基础模型配置
10. 基础日志
```

## 14.2 第一版可以不做

```text
1. Web UI
2. 分布式任务队列
3. 企业权限系统
4. 高级报告
5. 多 Agent 协作
6. 云端部署
7. 大规模平台 adapter
8. 自动发布类操作
```

## 14.3 MVP 最小闭环

```text
用户输入：
“帮我抓这个视频下面的可见评论，导出 CSV”

系统完成：
1. 打开视频页面
2. 定位评论区
3. 滚动加载评论
4. 提取评论文本、昵称、时间、点赞数
5. 去重
6. 导出 CSV
7. 输出抓取日志
```

---

# 15. 开发阶段规划

## 第一阶段：基础框架

目标：

```text
搭建 CLI
打通 OpenCLI 调用
打通 Scrapling 调用
定义 recipe 格式
支持简单网页抓取
```

交付：

```text
openscrap init
openscrap inspect
openscrap generate
openscrap run
基础 config.yaml
基础 recipe.yaml
```

## 第二阶段：评论采集

目标：

```text
支持单视频评论抓取
支持滚动加载
支持二级回复展开
支持去重
支持 CSV / JSONL 导出
```

交付：

```text
openscrap comments crawl
comments recipe
comments.csv
crawl_log.json
```

## 第三阶段：Agent 自然语言驱动

目标：

```text
用户可以直接用自然语言发起任务
Agent 自动生成计划
Agent 自动选择工具
Agent 自动生成 recipe
```

交付：

```text
openscrap agent "<task>"
Model Router
Planner
Executor
```

## 第四阶段：自修复

目标：

```text
检测字段失效
重新分析页面
生成新选择器
更新 recipe
```

交付：

```text
openscrap repair
recipe versioning
repair log
```

## 第五阶段：监控和报告

目标：

```text
支持定时运行
支持变化检测
支持评论分析报告
支持竞品监控报告
```

交付：

```text
openscrap watch
openscrap comments analyze
report.md
scheduler
```

## 第六阶段：产品化

目标：

```text
Web UI
任务看板
可视化报告
插件市场
MCP Server
外部 Agent 集成
```

---

# 16. 成功指标

## 16.1 技术指标

```text
1. 普通列表页 recipe 生成成功率 >= 80%
2. 单视频评论可见评论提取成功率 >= 80%
3. 评论去重准确率 >= 95%
4. 字段完整率检测可用
5. recipe 可重复运行
6. 选择器失效后能给出候选修复方案
7. 支持至少 CSV / JSONL / SQLite 三种输出
```

## 16.2 产品指标

```text
1. 用户 5 分钟内完成一次网页采集任务
2. 非技术用户可通过自然语言发起任务
3. 开发者可编辑 recipe 并重复运行
4. 评论采集任务能输出数据和基础分析
5. 监控任务能检测新增和变化
```

---

# 17. 风险与应对

## 17.1 网站结构复杂

风险：

```text
DOM 混乱
动态渲染
Shadow DOM
无限滚动
评论区异步加载
```

应对：

```text
1. OpenCLI 先真实浏览器探索
2. Scrapling 负责结构化解析
3. 支持截图辅助
4. 支持用户手动指定字段
5. 支持 recipe 手动编辑
```

## 17.2 评论无法全部加载

风险：

```text
平台可能限制网页端评论数量
评论排序可能变化
部分评论需要登录
部分二级回复折叠
```

应对：

```text
1. 产品表述为“可见评论”
2. 设置停止条件
3. 记录加载日志
4. 输出实际采集数量
5. 不承诺绝对全部评论
```

## 17.3 模型幻觉

风险：

```text
模型生成错误选择器
模型误判网页结构
模型规划错误步骤
```

应对：

```text
1. 所有 recipe 先小样本试跑
2. 字段完整率校验
3. 关键动作人工确认
4. 批量抓取交给确定性程序
5. 保存失败日志用于修复
```

## 17.4 成本过高

风险：

```text
所有步骤都调用大模型会很贵
```

应对：

```text
1. Model Router
2. 简单任务用小模型
3. 抓取过程不调用模型
4. 只在规划、识别、修复、报告时调用模型
5. 支持本地模型
```

---

# 18. 最推荐的 MVP 产品形态

我建议第一版不要做太大，核心只做这个闭环：

```bash
openscrap agent "帮我抓取这个视频下面所有可见评论，导出 CSV，并总结大家主要在讨论什么：https://xxx.com/video/123"
```

系统输出：

```text
任务类型：comment_crawl

执行步骤：
1. 打开视频页面
2. 检测登录态
3. 定位评论区
4. 滚动加载评论
5. 展开二级回复
6. 提取评论字段
7. 去重
8. 导出 CSV
9. 生成分析报告

输出文件：
outputs/comments.csv
outputs/comments.jsonl
outputs/comment_analysis.md
outputs/crawl_log.json
```

这个场景最能展示产品价值，因为它同时用到了：

```text
OpenCLI 的浏览器操作能力
Scrapling 的解析能力
Agent 的任务规划能力
Recipe 的任务沉淀能力
Report 的分析能力
```

---

# 19. 最终产品愿景

OpenScrap Agent 最终不是一个普通爬虫，也不是一个简单浏览器自动化脚本，而是：

```text
一个面向 AI Agent 的网页数据操作系统。
```

它的最终体验应该是：

```text
用户说：
“帮我看这个作者最近10个视频下面，用户到底在吐槽什么。”

系统做：
打开作者主页
识别最近10个视频
逐个打开视频
加载评论
抓取评论
去重
分类
分析情绪
提取高频问题
输出报告
保存 recipe
支持下次继续监控
```

产品 slogan 可以写成：

```text
你只需要告诉它要什么数据。
它会自己打开网页、理解页面、生成爬虫、抓取数据、修复失败，并输出报告。
```

或者更偏开发者：

```text
From natural language to reliable web data workflows.
```

中文：

```text
从自然语言到可复用的网页数据工作流。
```

[1]: https://github.com/jackwener/OpenCLI "GitHub - jackwener/OpenCLI: Make Any Website into CLI & Use your logged-in browser by AI agent. · GitHub"
[2]: https://github.com/D4Vinci/Scrapling/blob/main/docs/README_CN.md "Scrapling/docs/README_CN.md at main · D4Vinci/Scrapling · GitHub"
