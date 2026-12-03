# Description

## 中文版

resume-interrogator 是一组可直接安装的 Agent Skills，把一份简历变成逐题追问的模拟面试：AI 应用开发岗覆盖 LLM/Agent/RAG/MCP，后端岗覆盖 Java/C++/Go 单语言与 70/30 混合栈。含金量在面试工程化：19 份知识库按阶段延迟加载且不重复读取，一次只问一个问题，简历关键词自动展开 3-5 层追问链；每条回答记唯一 evidence_id 且只归一个评分维度，未考察维度不打 0、只按已考察权重归一化，主次语言权重开场前冻结，暂停恢复会重述被打断的那道题、不重复已问。纯 Markdown、零依赖零构建，装进 skills 目录即可用。

## English

resume-interrogator is a pair of installable Agent Skills that turn a resume into a real interrogation: an AI-application interviewer covering LLM, Agent, RAG and MCP, and a backend interviewer covering Java, C++ and Go in either single-language or 70/30 mixed-stack mode. Its value lies in interview engineering rather than question banks: 19 reference knowledge bases totalling about 11,000 lines are loaded stage by stage and never re-read, exactly one question is asked at a time, and every technical keyword in the resume expands into a 3-5 layer follow-up chain. Each answer is booked as a unique evidence_id tied to a single scoring dimension, unexamined dimensions stay out of both numerator and denominator instead of scoring zero, and the primary/secondary language split is frozen before the first language stage so results cannot be reweighted afterwards; resuming a paused session restates the interrupted question rather than skipping it. Pure Markdown with no dependencies and no build step: drop the two folders into a skills directory and the interview starts.
