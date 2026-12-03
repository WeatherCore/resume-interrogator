<div align="center">

# 🕵️ resume-interrogator · 简历审问官

**一份简历进去，一场逐题追问、按证据打分的模拟面试出来**

*Resume in, evidence out · Prompt-as-Code · Zero runtime*

![Agent Skills](https://img.shields.io/badge/Agent%20Skills-SKILL.md-6E56CF?style=flat-square)
![Markdown](https://img.shields.io/badge/100%25-Markdown-000000?style=flat-square&logo=markdown&logoColor=white)
![Knowledge](https://img.shields.io/badge/Knowledge%20Base-19%20files%20%C2%B7%2011%2C102%20lines-2E7D6E?style=flat-square)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
[![License](https://img.shields.io/badge/License-MIT-D4AF37?style=flat-square)](./LICENSE)

[这是什么](#-一个仓库两个面试官) · [设计支柱](#-三大设计支柱) · [架构](#-架构总览) · [评分机制](#-证据账本分数是这样算出来的) · [快速开始](#-快速开始)

</div>

---

> ### 💭 面试的可靠性，不该来自模型今天的心情
>
> 大多数模拟面试给的是**感觉分**：聊完给个印象，好在哪里、差在哪里全凭临场发挥，
> 同一份答案今天 7 分明天 5 分。
>
> 这个仓库把面试官写成一份**可审计的规范** —— 追问链从你简历里的技术词长出来，
> 每条回答落成带 ID 的证据，没考察的维度不进分母，权重看到表现后不可再改。
> 规则全部躺在 Markdown 里：你可以逐行读、逐条改，也可以 `git diff` 看这一版到底改了什么。

---

## 📦 一个仓库，两个面试官

仓库里是两个**可独立安装的 Agent Skill**，共享同一套"追问 → 证据 → 归一化"的评分哲学：

| | 🎯 `ai-dev-interview-simulator` | 🛠️ `backend-interview-simulator` |
|---|---|---|
| **面向岗位** | AI 应用开发（LLM / Agent / RAG / MCP） | 后端开发（Java / C++ / Go / 混合栈） |
| **编排文件** | `SKILL.md` · 513 行 | `SKILL.md` · 234 行 |
| **知识库** | 6 份 reference · 2,336 行 | 13 份 reference · 8,766 行 |
| **语言支持** | 不绑定语言，按技术方向出题 | 单语言三选一；混合栈主/次 **70/30**，两个独立维度 |
| **身份档位** | 3 档（实习 / 应届 / 社招） | 4 档（日常实习 / 暑期实习 / 校招 / 社招 1-3 年） |
| **考察链路** | 项目深挖 → 技术考察 → AI 能力 → 编码 → 评分 | 项目 → 通用后端 → 主语言 → 次语言 → 编码 → 评分 |
| **特色机制** | 14 类关键词追问链表 + 简历弱点预判 + 18 组开场白 | 18 字段会话状态机 + `evidence_id` 账本 + 权重冻结 + 13 条加载路由 |
| **配置项** | 7 项 | 10 项，逐项确认 |

> 💡 **怎么选**：投 AI 应用开发岗（RAG、Agent 平台、大模型应用）选左边；投 Java / C++ / Go 后端选右边。
> 两边都投就都装上 —— 适用岗位不同，宿主会按岗位关键词路由到对应技能。

## 🧱 三大设计支柱

| 📥 按需加载，不塞满上下文 | 🗣️ 一次一问，不制造混乱 | 🧾 证据说话，不做感觉分 |
|:---:|:---:|:---:|
| 19 份知识库合计 **11,102 行**，两个技能都按"阶段 → 文件 → 加载时机"推迟 `Read`，不在开场一次性灌入。后端技能额外把已读文件登记进 `loaded_references`：暂停恢复不重读，单语言不预读另外两门语言包。 | 严禁一条消息抛多个独立问题。场景题可以一次给全背景、约束和数据，但**本轮只要求完成一个任务**，追问严格建立在上一句回答之上。 | 每条回答落唯一 `evidence_id` + 单一评分维度；未考察维度**不打 0、不进分母**；主次语言权重进入专项前冻结，事后不可重算。 |

## 🏗️ 架构总览

```mermaid
flowchart TB
    U["👤 候选人<br/>简历 · JD · 目标岗位"] --> H["🧠 Agent 宿主<br/>DeepSeek Harness / Claude Code"]

    subgraph REPO["📦 resume-interrogator · 纯 Markdown 零依赖"]
        direction TB
        S1["🎯 ai-dev-interview-simulator<br/>SKILL.md 513 行 · 编排与话术矩阵"]
        S2["🛠️ backend-interview-simulator<br/>SKILL.md 234 行 · 状态机与路由表"]
        K1["📚 references × 6<br/>2,336 行"]
        K2["📚 references × 13<br/>8,766 行 · 公共层 / 语言层分离"]
        S1 --> K1
        S2 --> K2
    end

    H -->|"AI 应用开发岗"| S1
    H -->|"后端 / 多语言岗"| S2

    K1 -.->|"进入阶段才 Read"| C["📥 当前上下文<br/>只装这一步要用的文件"]
    K2 -.->|"进入阶段才 Read · 登记去重"| C

    C --> Q["❓ 一次只问一个问题"]
    Q --> E["🧾 回答落账<br/>evidence_id + 单一维度"]
    E --> W["⚖️ 按已考察权重归一化"]
    W --> R["📝 分身份报告<br/>+ JD 匹配分析"]
```

**技术栈**：纯 Markdown（`SKILL.md` + `references/`）· Agent Skills 规范 · 零依赖 · 零构建 · 只读本地文件 · 不执行代码 · 不外发数据

## ✨ 能力全景

- 🎯 **简历驱动的追问链** — 14 类技术关键词（RAG / Agent / MCP / 向量库 / 微调 / 上下文窗口 …）各自预置 3-5 层追问路径，命中即展开（`ai-dev-interview-simulator/SKILL.md`）
- 🧾 **证据账本** — 每条回答落唯一 `evidence_id` + 单一评分维度，同一段回答可拆 facet 但必须换 ID，禁止整段复制重复计分（`common-evaluation-rubric.md`）
- ❄️ **权重冻结** — 进入任一语言专项前锁定 `language_weight_split`，之后题量、暂停、恢复、评分全部沿用冻结值（`backend-interview-simulator/SKILL.md`）
- 🚦 **JD 覆盖率闸门** — 覆盖率 < 80% 或仍有 must-have 未验证时，只输出"证据不足 / 待验证"，**不允许**给星级或 `X/5`（`common-evaluation-rubric.md`）
- 📥 **阶段延迟加载 + 去重** — 后端技能的 13 条路由表规定"阶段 → 文件 → 精确加载时机"，加载成功即登记进 `loaded_references`，失败则走异常处理而不是假装已读；AI 岗技能同样只在对应步骤 `Read` 对应文件
- 🗣️ **一次一问** — 语境可以一次给全，回答目标只能一个；追问按"结论 → 原理 → 边界 → 取舍 → 验证"逐层推进，不一次甩出整条链
- 🎭 **六风格 × 四身份** — 风格只改节奏、措辞与压力，**不改题目事实与评分证据**；AI 岗按 3 身份 × 6 风格写满 18 组开场白
- 🔁 **断点续面** — 恢复时若 `awaiting_answer=true`，先重述被打断的那道题并继续等回答，不跳题、不新建证据、不重复已覆盖主题
- 🧪 **条件化破冰** — 破冰模板里的身份、时长、语言范围、经历范围全是占位符，只用真实状态替换；没有线上经历就不许说线上故障话术

## 🎛️ 一场面试的状态机

`backend-interview-simulator` 把整场面试压成 18 个逻辑字段。它们不向候选人输出，只用来保证"说出口的每句话都有状态支撑"：

| 分组 | 字段 | 作用 |
|---|---|---|
| 🎚️ 配置 | `candidate_level` · `interview_duration` · `interviewer_style` · `correction_mode` | 决定开场白、题目深度、评分权重表 |
| 🌐 语言 | `language_mode` · `primary_language` · `secondary_language` · `language_weight_split` | 主/次语言与配额；`frozen` 一旦置真即锁死 |
| 📎 资源 | `resume_provided` · `jd_provided` · `coding_enabled` · `loaded_references` | 哪些阶段可开、哪些文件已读 |
| 🔍 考察 | `covered_topics` · `weak_points` · `follow_up_topics` | 已考察题目的证据、薄弱点、待澄清项 |
| ⏯️ 流程 | `remaining_stage` · `current_question` · `awaiting_answer` | 断点位置、当前题目全文、是否在等回答 |

八个阶段由 `remaining_stage` 串起来，每个阶段进门才领资料：

```text
①  配置 10 项（逐项确认，用户已给的不重问）
        │  身份 → 时长 → 风格 → 纠错模式 → 语言模式 → 主语言 → 次语言 → 编码 → 简历 → JD
        ▼
②  简历 / JD 解析 ── 只回一句"收到 + 侧重方向"，追问计划留在内部
        ▼
③  项目深挖 ─────── "负责 / 优化 / 高并发"必须追到具体动作与量化证据
        ▼
④  通用后端 ─────── MySQL · Redis · MQ · 网络 · OS · 分布式 · 系统设计 · 故障排查 · 工程实践
        ▼         ── 进入前加载 common-backend-knowledge-base.md
⑤  主语言专项 ───── 语言语义 / 内存与资源 / 并发 / 运行时 / 工具链 / 框架 / 排障
        ▼         ── 首次进入前冻结 language_weight_split，此后禁止重算
⑥  次语言专项 ───── 仅 mixed 模式；独立主题 ID、独立证据、独立分数
        ▼
⑦  编码题（可选）── 只加载实际编码语言的题库，一次给全题面，逐项检查
        ▼
⑧  评分 ─────────── 按 evidence_id 去重 → 未考察标"未考察" → 按已考察权重归一化
```

三个反直觉的约束，正是它比"感觉打分"可靠的地方：

- **阶段可以压缩，证据不能伪造** —— 时间不够时优先保留项目、主语言和评分，但"没问过"就是没问过，不能用压缩阶段补分。
- **配置有冻结期** —— 一旦进入任一语言专项，模式、主次语言和权重全部锁定；想改只能结束本场另开一场，旧证据不得投影到新配置。
- **第三种语言不自动扩围** —— 简历里冒出配置外的语言，只给"忽略"或"调整配置"两个合法选项，绝不偷偷加一门再按它扣分。

## 🧮 证据账本：分数是这样算出来的

### 一条回答，一条账

同一段回答可以拆成多个**可分离的事实面（facet）**，但每个 facet 必须用**不同的 `evidence_id`**、进入**不同的评分维度**。整段回答复制到多个维度重复计分是明令禁止的：

```text
{evidence_id: "ev-code-17-correctness",   topic_id: "go:worker-pool",
 score_dimension: "primary_language",     facets: ["correctness"], summary: "..."}

{evidence_id: "ev-code-17-engineering",   topic_id: "go:worker-pool",
 score_dimension: "system_engineering",   facets: ["testability"], summary: "..."}
```

`topic_id` 统一为 `<scope>:<topic>`（`common:mysql-index`、`go:gmp`、`cpp:raii`、`java:memory-model`）。通用后端答案只记 `common:*`，不得回头再算一次语言专项分；系统设计题的每个 facet 只能在 `common_backend` 和 `system_engineering` 之间二选一，不许双记。

### 没考到的，不算 0 分

> 未考察维度**不填 `0`，不进入分子或分母**，报告明确标"未考察"；提前结束或跳题时，按已考察维度的**原始权重重新归一化**。

```text
完整面试：  综合分   = Σ(维度分 × 身份权重)
有未考察：  阶段性分 = Σ(已考察维度分 × 原始权重) ÷ Σ(已考察维度原始权重)
零证据：    不计算、不输出 0，只说明"证据不足"并列出未考察范围
```

这条规则解决的是模拟面试里最常见的失真：面试只跑了 30 分钟，却被按"没答 = 不会"打了一个难看的总分。归一化**只避免缺失项扣分，不代表完整面试能力** —— 报告会同时列出未考察范围。

### 权重分身份、分语言

| 身份 | 项目经验 | 通用后端 | 主语言 | 次语言 | 系统设计 / 工程 | 思维表达 |
|---|---:|---:|---:|---:|---:|---:|
| 实习（日常 / 暑期） | 25% | 20% | 20% | — | 10% | 25% |
| 应届（校招） | 25% | 20% | 25% | — | 15% | 15% |
| 社招 1-3 年 | 30% | 15% | 25% | — | 20% | 10% |

混合栈把该身份的语言总预算（实习 20% / 应届 25% / 社招 25%）按冻结的 split 拆成主、次两列（默认 70/30 → 例如应届 17.5% + 7.5%），其余维度权重不变，合计仍为 100%。**主语言与次语言是两个独立维度**，不允许先合成"语言专项能力"再计分，也不允许因主语言表现推定次语言水平。

AI 应用开发技能用另一套五维：`AI 技术深度 / 项目经验 / 思维逻辑 / 表达能力 / AI 工具使用` —— 实习 25/25/25/15/10，应届 30/30/20/10/10，社招 35/35/15/8/7。社招把技术深度和项目经验各拉到 35%，实习把思维逻辑拉到 25%。

### JD 匹配有覆盖率闸门

```
JD 覆盖率 = 已验证 JD 要求数 ÷ 可评估 JD 要求总数
```

| 条件 | 允许输出 |
|---|---|
| 覆盖率 ≥ 80% 且全部 must-have 已验证 | 可给整体星级与 `X/5` |
| 覆盖率 < 80% | 只写"证据不足 / 待验证"，逐项列匹配与缺口 |
| 仍有 must-have 未验证 | 同上，即使已验证项表现很强 |
| 要打 5/5 | 还需覆盖率 ≥ 90%、must-have 全有强证据、无已证实关键缺口 |

"覆盖率"回答**验了多少要求**，"已验证项表现"回答**验到的有多强** —— 两者必须分开报告，不许拿已验证项平均分冒充整体岗位匹配。同理：`⚠️ 待验证` 不能按缺口扣分，**没问过更不能推断为能力缺口**。

## 🎭 六种风格 × 四类身份

风格只改变**节奏、措辞和压力**，不改变题目事实、评分证据与安全边界 —— 同一份回答在"严厉"和"温和"面试官手里分数一样。

| 风格 | 追问节奏 | 压力 | 适合谁 |
|---|---|:---:|---|
| 🔨 严厉拷打型 | 回答完立即分析并追下一个技术点，几乎不给提示 | 极高 | 社招练高压场；主动要求被追问 |
| 🌱 温和鼓励型 | 留足思考时间，分步引导 | 几乎为零 | 找实习 / 第一次模拟 |
| ⚡ 专业高效型 | 只追核心点，不在枝节停留 | 中等 | 时间紧、想快速定位短板 |
| 📚 深挖学术型 | 讨论式，一个问题聊透，用问题引导你自己推导 | 低但要求论证 | 想搞清"为什么" |
| 🔧 工程实践型 | 数据、方案、结果三件套："召回率多少？P99 多少？" | 中等 | 有项目但怕被问细节 |
| ⚖️ 综合平衡型 | 视回答动态调整深度 | 中等偏轻 | 选择困难症 |

身份决定开场白、题目深度与权重表。**两类实习共用一套权重，但暑期实习会加深问题深度**；`ai-dev` 按实习 / 应届 / 社招各写满六种风格共 18 组开场白，`backend` 则用状态占位符加条件破冰表（有简历 / 无简历 / 无项目证据三种首问）—— 全部落在 `SKILL.md`，不靠模型临场发挥。

## 📚 知识库地图

<details>
<summary><b>🎯 AI 应用开发 · 6 份 reference（2,336 行）</b>（点击展开）</summary>

| 文件 | 行数 | 内容 |
|---|---:|---|
| `ai-dev-knowledge-base.md` | 253 | LLM 原理 · Agent · RAG · MCP · AI 编程实战 · 系统设计场景 |
| `tech-knowledge-base.md` | 189 | 同主题精简版，用于后端基础题路 |
| `coding-challenges.md` | 933 | Prompt 设计 / ReAct 循环 / 分块检索重排 / MCP Server / Token 估算，11 个题 |
| `evaluation-rubric.md` | 483 | 五维等级锚点 + 分身份报告模板 + 六风格措辞 + JD 匹配 |
| `interviewer-styles.md` | 192 | 六种风格画像、话术示例、风格 × 人群适配 |
| `ai-dev-tools-knowledge-base.md` | 286 | Copilot / Cursor / Claude Code、Vibe Coding、Agent Loop 与上下文管理 |

</details>

<details>
<summary><b>🛠️ 后端 · 13 份 reference（8,766 行）</b>（点击展开）</summary>

| 层 | 文件 | 行数 | 内容 |
|---|---|---:|---|
| 公共 | `common-backend-knowledge-base.md` | 376 | MySQL · Redis · MQ · 网络 · OS · 分布式 · 系统设计 · 性能排查 · 工程实践，每节含"答案要点 / 连续追问 / 常见误区" |
| 公共 | `common-ai-dev-knowledge-base.md` | 346 | 与语言无关的 AI 考察；额外含 RAG 优化验证与度量追问链 |
| 公共 | `common-evaluation-rubric.md` | 429 | 单 / 混合语言双套权重 + 证据规则 + 归一化 + JD 门禁 |
| 公共 | `common-interviewer-styles.md` | 234 | 六风格 + 条件破冰 + 节奏时长表（30/40/45/60 min） |
| Java | `java-tech-knowledge-base.md` | 219 | 集合 · JMM · JUC · 线程池 · AQS · JVM · GC · Spring |
| Java | `java-coding-challenges.md` | 1,854 | 并发 / SQL 与索引 / 设计模式 / IOC 与拦截器 / 限流与分布式 ID / LRU 与跳表，15 个题 |
| Java | `java-ai-dev-tools-knowledge-base.md` | 184 | AI 辅助 Java 的审查点与幻觉验证闭环 |
| C++ | `cpp-tech-knowledge-base.md` | 1,209 | 语义与存储期 · 对象模型 · RAII · 模板 · 内存 · 并发与内存模型 · 网络 · 性能 |
| C++ | `cpp-coding-challenges.md` | 857 | RAII 句柄 / Rule of Five / MiniUniquePtr / 线程池 / 阻塞队列 / LRU / SPSC 环形队列 / 内存池 / epoll Server，9 个题 |
| C++ | `cpp-ai-dev-tools-knowledge-base.md` | 440 | 标准 / 编译器 / ABI 绑定的 AI 生成约束与 sanitizer 证据 |
| Go | `go-tech-knowledge-base.md` | 1,120 | 类型系统 · Slice/Map/Interface · GMP · Netpoller · 逃逸分析 · GC · 工程 · 排查 |
| Go | `go-coding-challenges.md` | 996 | Worker Pool / Context 取消 / 生产者消费者 / 顺序打印 / LRU / 令牌桶 / 中间件链 / 泄漏诊断 / errgroup，9 个题 |
| Go | `go-ai-dev-tools-knowledge-base.md` | 502 | goroutine 退出证明、channel ownership、`gofmt`/`vet`/`race`/pprof 证据链 |

</details>

题库合计 **44 个编码题小节**（Java 15 / Go 9 / C++ 9 / AI 11）。三份语言题库都带**版本前提**：C++ 默认 C++20 且要求先说明标准与编译器，Go 以 `go.mod` 的 `go` line 与 `toolchain` 为准，Java 按目标版本评估 —— 不要求候选人背会随版本漂移的常量。

## 🚀 快速开始

### 0️⃣ 环境要求

| 项目 | 要求 | 说明 |
|---|---|---|
| Agent 宿主 | 支持 Agent Skills（`SKILL.md` + `references/`） | DeepSeek Harness、Claude Code 等 |
| 运行时 | 无 | 纯 Markdown，不需要 Node / Python |
| API Key | 无 | 模型能力由宿主提供 |
| 网络 | 仅安装时一次 `git clone` | 面试中只读本地文件，不抓网页、不外发数据 |

### 1️⃣ 克隆仓库

```bash
git clone https://github.com/WeatherCore/resume-interrogator.git
cd resume-interrogator
```

### 2️⃣ 装进宿主的技能目录

```bash
# DeepSeek Harness（用户级，所有项目可用）
mkdir -p ~/.dsh/skills
cp -r ai-dev-interview-simulator backend-interview-simulator ~/.dsh/skills/

# Claude Code（用户级）
mkdir -p ~/.claude/skills
cp -r ai-dev-interview-simulator backend-interview-simulator ~/.claude/skills/
```

<details>
<summary><b>🪟 Windows（PowerShell）写法</b>（点击展开）</summary>

```powershell
git clone https://github.com/WeatherCore/resume-interrogator.git
cd resume-interrogator

# DeepSeek Harness
New-Item -ItemType Directory -Force "$env:USERPROFILE\.dsh\skills" | Out-Null
Copy-Item -Recurse ai-dev-interview-simulator, backend-interview-simulator "$env:USERPROFILE\.dsh\skills\"
```

</details>

只想在单个项目里用，就装到 `<项目>/.dsh/skills/`（或对应宿主的项目级 skills 目录）。目录结构必须是 `skills/<技能名>/SKILL.md` —— **多套一层文件夹宿主就认不出来**。

### 3️⃣ 确认安装成功

```bash
ls ~/.dsh/skills/ai-dev-interview-simulator/SKILL.md
ls ~/.dsh/skills/backend-interview-simulator/references/ | wc -l   # 应为 13
```

### 4️⃣ 触发一场面试

| 你想练 | 直接说 |
|---|---|
| AI 应用开发岗 | 「开始一场 AI 应用开发模拟面试，我有简历」 |
| 后端 · Java 社招 | 「帮我模拟 Java 后端面试，社招 1-3 年，45 分钟」 |
| 后端 · 混合栈 | 「后端面试，主 Go 次 C++，校招」 |
| 只练项目深挖 | 「后端面试，先只做项目深挖」 |
| 继续上次 | 「继续上次面试」 |

### 5️⃣ 会被问到的配置

| 配置 | 可选值 | 默认 |
|---|---|---|
| 身份 | 日常实习 / 暑期实习 / 校招 / 社招 1-3 年 | 必问 |
| 时长 | 30 / 40 / 45 / 60 分钟 | 必问 |
| 风格 | 严厉 / 温和 / 专业 / 学术 / 工程 / 平衡 | 必问（平衡为推荐项） |
| 纠错模式 | 严格（连续两次错才纠正）/ 即时引导 | 严格 |
| 语言模式 | 单语言 / 混合 | 单语言 |
| 主 / 次语言 | Java · C++ · Go | 不默认 Java，必问 |
| 编码题 | 需要 / 不需要 | 可选环节 |
| 简历 / JD | 粘贴文本，或给 PDF / 图片 / Word 路径 | 可选 |

### 6️⃣ 跑通一次断点续面

```text
回答 3-5 轮  →  说「暂停，出个阶段报告」  →  看"已考察 / 未考察"清单
             →  说「继续上次面试」        →  它重述被打断的那道题，不重复已问过的
```

## 🗂️ 项目结构

```text
resume-interrogator/
├── 🎯 ai-dev-interview-simulator/        # AI 应用开发岗面试官
│   ├── SKILL.md                         #   编排：7 项配置 → 18 组开场白 → 状态跟踪 → 评分
│   └── references/                      #   6 份知识库，按阶段加载
│
├── 🛠️ backend-interview-simulator/       # 后端岗面试官（Java / C++ / Go）
│   ├── SKILL.md                         #   编排：18 字段状态表 → 八步路由 → 冻结与恢复规则
│   └── references/                      #   13 份知识库，公共层与语言层分离
│
├── 📄 LICENSE                           # MIT
├── 📄 README.md                         # 本文件
└── 📄 Description.md                    # 中英双版项目名片
```

两个 `SKILL.md` 是这套系统的全部"代码"，`references/` 是它的"知识"—— **想改面试官的性格，改话术矩阵；想加考点，往 `references/` 里加文件并在路由表登记一行**。不需要重新编译，也不需要写一行代码。

<details>
<summary><b>🧩 扩展一份自己的岗位技能包</b>（点击展开）</summary>

以新增"前端面试"为例，最小改动三处：

1. **建目录**：`frontend-interview-simulator/SKILL.md` + `references/`
2. **写路由表**：给出「阶段 → 文件名 → 精确加载时机」的表，并约定"加载过就登记，不重复读"
3. **写评分表**：维度权重按身份分档，并写明"未考察不打 0、按已考察维度归一化"

关键不是题目多，而是**每条规则都能被追问**：为什么这个阶段才加载？为什么这个维度占 25%？写不出答案的规则，删掉。

</details>

## 🗺️ Roadmap

- [x] AI 应用开发面试技能（LLM / Agent / RAG / MCP，6 份知识库）
- [x] 后端面试技能（Java / C++ / Go，13 份知识库）
- [x] 混合栈 70/30 双维度独立评分与权重冻结
- [x] `evidence_id` 证据账本 + 未考察维度不计 0
- [x] 暂停 / 恢复 / 中途换风格 / 中途换身份
- [x] JD 匹配覆盖率闸门
- [ ] 前端 / 算法 / 测试开发岗位技能包
- [ ] 面试记录导出为可复盘报告（Markdown）
- [ ] 题库按版本打标，随语言标准演进定期校准

---

<div align="center">

## 🤝 参与贡献

**Fork → Branch → PR**。欢迎补充考点、校准版本前提、新增岗位技能包。

📜 基于 [MIT License](./LICENSE) 开源 · Copyright © 2026 Weather-Report

**面试可以模拟，证据不能编造。**

</div>
