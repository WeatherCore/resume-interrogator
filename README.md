<div align="center">

# 🎯 resume-interrogator · 简历审问官

**一份简历进去，一场逐题追问、按证据打分的模拟面试出来**

*Resume in, interrogation out · Prompt-as-Code · Evidence-based Scoring*

![Agent Skills](https://img.shields.io/badge/Agent%20Skills-SKILL.md-6E56CF?style=flat-square)
![Markdown](https://img.shields.io/badge/100%25-Markdown-000000?style=flat-square&logo=markdown&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![LLM · RAG · MCP](https://img.shields.io/badge/LLM%20%C2%B7%20RAG%20%C2%B7%20MCP-1C3C3C?style=flat-square)
[![License](https://img.shields.io/badge/License-MIT-D4AF37?style=flat-square)](./LICENSE)

[这是什么](#-两个技能一条流水线) · [设计支柱](#-三大设计支柱) · [架构](#-架构总览) · [评分机制](#-证据账本分数是怎么算出来的) · [快速开始](#-快速开始)

</div>

---

> ### 💭 它不是题库，是一个会读你简历的面试官
> 市面上的模拟面试大多在"背题"：题库随机抽题，答完给个感觉分。
> resume-interrogator 反过来 —— **它先读你的简历和 JD，从你自己写的技术关键词里长出一条 3-5 层的追问链**，
> 答不上就顺着证据往下挖，答得浅就不给分。所有判断标准都写在 Markdown 里，
> 你可以逐行读、逐条改 —— 没有藏在代码里的黑盒评分。

---

## 📦 两个技能，一条流水线

仓库里是两个**可独立安装的 Agent Skill**，共同组成一条"简历 → 追问 → 证据 → 评分"的流水线：

| | 🎯 `ai-dev-interview-simulator` | 🛠️ `backend-interview-simulator` |
|---|---|---|
| **面向岗位** | AI 应用开发（LLM / Agent / RAG / MCP） | 后端开发（Java / C++ / Go / 混合栈） |
| **编排文件** | `SKILL.md` · 513 行 | `SKILL.md` · 234 行 |
| **知识库** | 6 份 reference · 2,336 行 | 13 份 reference · 8,766 行 |
| **语言支持** | 不绑定语言，按技术方向出题 | 单语言三选一；混合栈默认 **70/30** 双维度独立评分 |
| **考察链路** | 项目深挖 → 技术考察 → AI 能力 → 编码（可选）→ 评分 | 项目 → 通用后端 → 主语言 → 次语言（仅混合）→ 编码（可选）→ 评分 |
| **特色机制** | 14 类简历关键词追问链表 + 弱点预判 | 会话状态机 + `evidence_id` 证据账本 + 权重冻结 |
| **配置项** | 身份 / 时长 / 风格 / 简历 / JD / 编码 / 纠错模式 | 在此基础上再加语言模式、主语言、次语言（逐项确认） |

> 💡 **怎么选**：投 AI 应用开发岗（RAG、Agent 平台、大模型应用）选左边；投 Java/C++/Go 后端选右边。
> 两边都投就都装上 —— 两个技能的适用岗位不同，宿主会按岗位关键词自动路由。

## ✨ 三大设计支柱

| 🔌 按需加载 · 不塞满上下文 | 🗣️ 一次一问 · 不制造混乱 | 🧾 证据说话 · 不做感觉分 |
|:---:|:---:|:---:|
| 19 份知识库合计 **11,102 行**，只有真正进入对应阶段才 `Read` 一次；加载成功即登记进 `loaded_references`，暂停恢复不重读、不预读用不上的语言包。 | 严禁一条消息抛出多个问题。场景题可以一次给全背景、约束和数据，但**本轮只要求完成一个任务**，追问严格建立在上一句回答之上。 | 每条回答落成唯一 `evidence_id` + 单一评分维度；未考察维度**不打 0、不进分母**；主次语言权重开场前冻结，事后不可重算。 |

## 🏗️ 架构总览

```mermaid
flowchart TB
    U["👤 候选人"] -->|"触发词 + 简历 / JD"| HOST["🧠 Agent 宿主<br/>Claude Code · WorkBuddy · 任意 Skills 宿主"]

    subgraph REPO ["📦 resume-interrogator"]
        direction TB
        A["🎯 ai-dev-interview-simulator<br/>SKILL.md · 编排与话术矩阵"]
        B["🛠️ backend-interview-simulator<br/>SKILL.md · 状态机与路由表"]
    end

    HOST -->|"AI 应用开发岗"| A
    HOST -->|"后端 / 多语言岗"| B

    A --> A1["references/ × 6<br/>AI 知识库 · 编码题库 · 评分表 · 六种风格"]
    B --> B1["references/ × 13<br/>公共后端 · Java / C++ / Go 专项 · 编码题库 · 评分表 · 风格"]

    A1 -.->|"进入阶段才加载"| CTX["📥 当前上下文<br/>只装这一步要用的文件"]
    B1 -.->|"进入阶段才加载"| CTX

    CTX --> Q["❓ 一次只问一个问题"]
    Q --> E["🧾 回答落账：evidence_id + 维度"]
    E --> R["📊 只按已考察维度归一化评分"]
    R --> F["📝 反馈报告 + JD 匹配分析"]
```

**技术栈**：纯 Markdown（SKILL.md + references）· Agent Skills 规范 · 零依赖 · 零构建 · 只读本地文件 · 不执行代码 · 不外发数据

## 🧬 一场面试的生命周期

以 `backend-interview-simulator` 为例，八个阶段由 `remaining_stage` 串起来，每个阶段进门才领资料：

```text
①  配置 10 项（逐项确认）
        │  身份 → 时长 → 风格 → 纠错模式 → 语言模式 → 主语言 → 次语言 → 编码 → 简历 → JD
        ▼
②  简历 / JD 解析 ── 只回一句"收到 + 侧重方向"，内部生成追问计划
        ▼
③  项目深挖 ─────── "负责/优化/高并发"必须追到具体动作与量化证据
        ▼
④  通用后端 ─────── MySQL · Redis · MQ · 网络 · OS · 分布式 · 系统设计 · 故障排查
        ▼         ── 进入前加载 common-backend-knowledge-base.md
⑤  主语言专项 ───── 语言语义 / 内存 / 并发 / 运行时 / 工具链 / 框架 / 排障
        ▼         ── 首次进入前冻结 language_weight_split，此后禁止重算
⑥  次语言专项 ───── 仅 mixed 模式；主次语言独立主题 ID、独立证据、独立分数
        ▼
⑦  编码题（可选）── 只加载实际编码语言的题库，一次给全题面，逐项检查
        ▼
⑧  评分 ─────────── 按 evidence_id 去重 → 未考察标"未考察" → 按已考察权重归一化
```

三个反直觉的约束，正是它比"感觉打分"可靠的地方：

- **阶段可以被压缩，证据不能伪造** —— 时间不够时优先保留项目、主语言和评分，但"没问过"就是没问过，不能拿压缩阶段补分。
- **配置有冻结期** —— 一旦进入任一语言专项，`language_mode` / `primary_language` / `secondary_language` / `language_weight_split` 全部锁定；想改只能结束本场、另开场次，旧证据不得投影到新配置。
- **第三种语言不自动扩围** —— 简历里冒出配置外的语言，只给你"忽略"或"改配置"两个合法选项，绝不偷偷加一门语言然后按它扣分。

## 🧮 证据账本：分数是怎么算出来的

### 一条回答，一条账

同一段回答可以被拆成多个**可分离的事实面（facet）**，但每个 facet 必须用**不同的 `evidence_id`**、进入**不同的评分维度** —— 整段复制到多个维度重复计分是明令禁止的：

```text
{evidence_id: "ev-code-17-correctness",  topic_id: "go:worker-pool",
 score_dimension: "primary_language",   facets: ["correctness"], summary: "..."}

{evidence_id: "ev-code-17-engineering", topic_id: "go:worker-pool",
 score_dimension: "system_engineering", facets: ["testability"], summary: "..."}
```

`topic_id` 统一为 `<scope>:<topic>`（`common:mysql-index`、`go:gmp`、`cpp:raii`、`java:memory-model`），通用后端答案只能记 `common:*`，不得回头再算一次语言专项分。

### 没考到的，不算 0 分

> 未考察维度**不填 `0`，不进入分子或分母**，报告中明确标注"未考察"；提前结束或跳题时，按已考察维度的原始权重**重新归一化**。

这条规则解决的是模拟面试里最常见的失真：面试只跑了 30 分钟，却被系统按"没答=不会"打了一个难看的总分。归一化只避免缺失项扣分，**不代表**完整面试能力 —— 报告会同时列出未考察范围。

### 权重是分身份、分语言的

| 身份 | 项目经验 | 通用后端 | 主语言 | 系统设计 / 工程 | 思维表达 |
|---|---:|---:|---:|---:|---:|
| 实习（日常 / 暑期） | 25% | 20% | 20% | 10% | 25% |
| 应届（校招） | 25% | 20% | 25% | 15% | 15% |
| 社招 1-3 年 | 30% | 15% | 25% | 20% | 10% |

混合栈另有一套权重表，主语言与次语言**是两个独立维度**，不允许先合成"语言专项能力"再计分。AI 应用开发技能则按 `AI 技术深度 / 项目经验 / 思维逻辑 / 表达能力 / AI 工具使用` 五维计分，社招把技术深度权重拉到 35%，实习把思维逻辑拉到 25%。

### JD 匹配有覆盖率闸门

只有在**同时提供 JD 且有实际考察证据**时才输出匹配分析；must-have 仍未验证、或覆盖率低于门槛时，报告只写"证据不足 / 待验证"，**不允许**给整体星级或 `X/5`，更不允许把几个强回答归一化成"高度匹配"。

## 🎭 六种面试官风格 × 四类候选人

风格只改变**节奏、措辞和压力**，不改变题目事实、评分证据与安全边界 —— 同一个回答在"严厉"和"温和"面试官手里分数一样。

| 风格 | 追问节奏 | 压力 | 适合谁 |
|---|---|:---:|---|
| 🔨 严厉拷打型 | 回答完立即分析并追问下一个技术点，几乎不给提示 | 极高 | 社招练高压场；主动要求被追问 |
| 🌱 温和鼓励型 | 留足思考时间，分步引导 | 几乎为零 | 找实习 / 第一次模拟 |
| 📐 专业高效型 | 只追核心点，不在枝节停留 | 中等 | 时间紧、想快速定位短板 |
| 🔬 深挖学术型 | 讨论式，一个问题聊透，用问题引导你自己推导 | 低但要求论证 | 想搞清"为什么" |
| 🔧 工程实践型 | 数据、方案、结果三件套，"召回率多少？延迟多少？" | 中等 | 有项目但怕被问细节 |
| ⚖️ 综合平衡型 | 视回答动态调整深度 | 中等偏轻 | 选择困难症 |

身份分四档：**日常实习 / 暑期实习 / 校招 / 社招 1-3 年**。身份决定开场白、题目深度与评分权重，两类实习共用一套权重但暑期实习会加深问题。AI 技能按实习 / 应届 / 社招三档身份各写满六种风格，共 **18 组开场白**；后端技能按四档身份条件化生成破冰话术 —— 全部落在 SKILL.md，不靠模型临场发挥。

## 📚 知识库地图

<details>
<summary><b>🎯 AI 应用开发技能 · 6 份 reference（2,336 行）</b>（点击展开）</summary>

| 文件 | 行数 | 内容 |
|---|---:|---|
| `ai-dev-knowledge-base.md` | 253 | LLM 原理 · Agent · RAG · MCP · AI 系统设计 |
| `tech-knowledge-base.md` | 189 | 高频面试题 + 答案要点（含系统设计场景） |
| `coding-challenges.md` | 933 | Prompt 工程 / Agent 流程 / RAG 实现 / MCP Server 实操题 |
| `evaluation-rubric.md` | 483 | 五维评分等级 + 分身份反馈模板 + JD 匹配分析 |
| `interviewer-styles.md` | 192 | 六种风格画像与话术示例 |
| `ai-dev-tools-knowledge-base.md` | 286 | Copilot / Cursor / Claude Code 与 Vibe Coding 实践 |

</details>

<details>
<summary><b>🛠️ 后端技能 · 13 份 reference（8,766 行）</b>（点击展开）</summary>

| 文件 | 行数 | 内容 |
|---|---:|---|
| `common-backend-knowledge-base.md` | 376 | MySQL · Redis · MQ · 网络 · OS · 分布式 · 系统设计 · 性能排查 · 工程实践 |
| `common-ai-dev-knowledge-base.md` | 346 | 与语言无关的 AI 应用开发考察（可选扩展） |
| `common-evaluation-rubric.md` | 429 | 单/混合语言双套权重 + 证据规则 + 归一化 |
| `common-interviewer-styles.md` | 234 | 六种风格（不绑定语言，禁止把未考察记 0） |
| `java-tech-knowledge-base.md` | 219 | JVM · 并发 · 集合 · Spring 生态 |
| `java-coding-challenges.md` | 1,854 | 并发 / 数据访问与事务 / 设计模式 / 框架原理 / 服务端组件 |
| `java-ai-dev-tools-knowledge-base.md` | 184 | AI 辅助 Java 开发的边界与审查点 |
| `cpp-tech-knowledge-base.md` | 1,209 | 对象模型 · RAII · 模板 · 内存模型 · 高性能网络 |
| `cpp-coding-challenges.md` | 857 | RAII 句柄 / 线程池 / 有界阻塞队列 / SPSC 环形队列 / 内存池 / epoll Server |
| `cpp-ai-dev-tools-knowledge-base.md` | 440 | 标准/编译器/ABI 绑定的 AI 生成约束 |
| `go-tech-knowledge-base.md` | 1,120 | Slice/Map · GMP · Netpoller · 逃逸分析 · GC |
| `go-coding-challenges.md` | 996 | Worker Pool 等，每题必查 goroutine 归属与 race |
| `go-ai-dev-tools-knowledge-base.md` | 502 | gofmt / vet / race 验收与 pprof 证据链 |

</details>

三份语言题库都带**版本前提**：C++ 默认 C++20 并要求先说明标准与编译器，Go 以 `go.mod` 的 `toolchain` 为准，Java 按版本评估 —— 不要求候选人背会随版本漂移的常量。

## 🚀 快速开始

### 0️⃣ 环境要求

| 项目 | 要求 | 说明 |
|---|---|---|
| Agent 宿主 | 支持 Agent Skills（`SKILL.md` + `references/`） | 如 Claude Code、WorkBuddy |
| 运行时 | 无 | 纯 Markdown，不需要 Node / Python |
| API Key | 无 | 模型能力由宿主提供 |
| 网络 | 仅安装时一次 `git clone` | 面试中只读本地文件，不抓网页、不外发数据 |

### 1️⃣ 克隆仓库

```bash
git clone <your-repo-url> resume-interrogator
cd resume-interrogator
```

### 2️⃣ 装进宿主的技能目录

```bash
# WorkBuddy（用户级，所有项目可用）
mkdir -p ~/.workbuddy/skills
cp -r ai-dev-interview-simulator backend-interview-simulator ~/.workbuddy/skills/

# Claude Code（用户级）
mkdir -p ~/.claude/skills
cp -r ai-dev-interview-simulator backend-interview-simulator ~/.claude/skills/
```

<details>
<summary><b>🪟 Windows（PowerShell）写法</b>（点击展开）</summary>

```powershell
git clone <your-repo-url> resume-interrogator
cd resume-interrogator

# WorkBuddy
New-Item -ItemType Directory -Force "$env:USERPROFILE\.workbuddy\skills" | Out-Null
Copy-Item -Recurse ai-dev-interview-simulator, backend-interview-simulator "$env:USERPROFILE\.workbuddy\skills\"
```

</details>

只想在单个项目里用，就装到 `<项目>/.workbuddy/skills/`（WorkBuddy）或 `<项目>/.claude/skills/`（Claude Code）。目录结构必须是 `skills/<技能名>/SKILL.md` —— **多套一层文件夹宿主就认不出来**。

### 3️⃣ 确认安装成功

```bash
ls ~/.workbuddy/skills/ai-dev-interview-simulator/SKILL.md
ls ~/.workbuddy/skills/backend-interview-simulator/references/ | wc -l   # 应为 13
```

### 4️⃣ 触发一场面试

| 你想练 | 直接说 |
|---|---|
| AI 应用开发岗 | 「开始一场 AI 应用开发模拟面试，我有简历」 |
| 后端 · Java 社招 | 「帮我模拟 Java 后端面试，社招 1-3 年，45 分钟」 |
| 后端 · 混合栈 | 「后端面试，主 Go 次 C++，校招」 |
| 只练项目深挖 | 「后端面试，先只做项目深挖」 |
| 继续上次 | 「继续上次面试」 |

### 5️⃣ 面试中你会被问到的配置

| 配置 | 可选值 | 默认 |
|---|---|---|
| 身份 | 日常实习 / 暑期实习 / 校招 / 社招 1-3 年 | 必问 |
| 时长 | 30 / 40 / 45 / 60 分钟 | 必问 |
| 风格 | 严厉 / 温和 / 专业 / 学术 / 工程 / 平衡 | 必问（平衡为推荐项） |
| 纠错模式 | 严格（两次错才纠正）/ 即时引导 | 严格 |
| 语言模式 | 单语言 / 混合 | 单语言 |
| 主 / 次语言 | Java · C++ · Go | 不默认 Java，必问 |
| 编码题 | 需要 / 不需要 | 可选环节 |
| 简历 / JD | 粘贴文本，或给 PDF / 图片 / Word 路径 | 可选 |

### 6️⃣ 体验完整闭环

```text
回答 3-5 轮  →  说「暂停，出个阶段报告」  →  看"已考察 / 未考察"清单
             →  说「继续上次面试」        →  它重述被打断的那道题，不重复已问过的
```

## 🗂️ 项目结构

```text
resume-interrogator/
├── 🎯 ai-dev-interview-simulator/        # AI 应用开发岗面试官
│   ├── SKILL.md                          #   编排：7 项配置 → 18 组开场白 → 状态跟踪 → 评分
│   └── references/                       #   6 份知识库，按阶段加载
│
├── 🛠️ backend-interview-simulator/       # 后端岗面试官（Java / C++ / Go）
│   ├── SKILL.md                          #   编排：会话状态表 → 八步路由 → 冻结与恢复规则
│   └── references/                       #   13 份知识库，公共层与语言层分离
│
├── 📄 LICENSE                            # MIT
└── 📄 README.md
```

两个 `SKILL.md` 是这套系统的全部"代码"，`references/` 是它的"知识"——**想改面试官的性格，改话术矩阵；想加考点，往 `references/` 里加文件并在路由表登记一行**。不需要重新编译，也不需要写一行代码。

<details>
<summary><b>🧩 扩展一份自己的岗位技能包</b>（点击展开）</summary>

以新增"前端面试"为例，最小改动三处：

1. **建目录**：`frontend-interview-simulator/SKILL.md` + `references/`
2. **写路由表**：在 SKILL.md 里给出「阶段 → 文件名 → 精确加载时机」的表，并约定"加载过就登记，不重复读"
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
