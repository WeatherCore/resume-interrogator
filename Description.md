# Description

## 中文版

resume-interrogator 是一组可直接安装的 Agent Skills，把一份简历变成逐题追问、按证据打分的模拟面试：AI 应用开发岗覆盖 LLM/Agent/RAG/MCP，后端岗覆盖 Java/C++/Go 单语言与 70/30 混合栈。含金量在面试工程化而非题库：19 份知识库按阶段延迟加载、不进开场上下文，一次只问一个问题，14 类简历关键词自动展开 3-5 层追问链；每条回答落唯一 evidence_id 且只归一个评分维度，未考察维度不打 0、只按已考察权重归一化，主次语言权重入场前冻结，已读文件登记去重，JD 覆盖率不足 80% 不输出星级。纯 Markdown、零依赖零构建。

## English

resume-interrogator is a pair of installable Agent Skills that turn a resume into a live interrogation: an AI-application interviewer covering LLM, Agent, RAG and MCP, and a backend interviewer covering Java, C++ and Go in either single-language or 70/30 mixed-stack mode. Its value is interview engineering rather than question banks. Nineteen reference knowledge bases — 11,102 lines in total — load only when their stage is reached and stay out of the opening context, with loaded files registered so none is read twice; exactly one question is asked at a time, and fourteen categories of resume keywords each expand into a three-to-five-layer follow-up chain. Every answer is booked as a unique evidence_id tied to a single scoring dimension, unexamined dimensions stay out of both numerator and denominator instead of scoring zero, and the primary/secondary language split is frozen before the first language stage so no result can be reweighted after the fact. The optional JD match report is gated: below 80% coverage, or with any must-have still unverified, it reports insufficient evidence instead of a star rating. Pure Markdown, no dependencies, no build step, nothing to compile — drop the two folders into a skills directory and the interview starts.
