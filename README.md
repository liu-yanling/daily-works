# daily-works

放日常小作品的地方：能打开的小原型、短 PRD、Agent 和产品上的一次小实验。

不求每个都大，但每条都应该能单独看懂、单独用。按日期放在 `works/` 下面。

## 作品

| 日期 | 作品 |
| --- | --- |
| 2026-11-29 | [Agent 回答「一次能用」验收清单](works/2026-11-29-agent-once-ok/README.md) |
| 2026-12-01 | [Agent 什么时候该停下来问人](works/2026-12-01-when-to-ask/README.md) |
| 2026-12-02 | [回答里的每句话，能不能指回原文](works/2026-12-02-rag-cite-trace/README.md) |
| 2026-12-03 | [任务做到一半失败了，下一轮怎么接得上](works/2026-12-03-fail-handoff/README.md) |
| 2026-12-04 | [用户只说了一句含糊的话，后面的链路怎么走](works/2026-12-04-fuzzy-task-flow/README.md) |
| 2026-12-05 | [一条评测 Case 怎样才算能用](works/2026-12-05-eval-case-card/README.md) |
| 2026-12-06 | [给 Subagent 的任务书怎样才算能开工](works/2026-12-06-subagent-brief/README.md) |
| 2026-12-07 | [哪些动作必须先过确认，不能让 Agent 自己做完](works/2026-12-07-confirm-before-act/README.md) |
| 2026-12-07 | [Karpathy 的 LLM Wiki，能不能把 RAG 召回做准](works/2026-12-07-karpathy-llm-wiki/README.md) |
| 2026-12-07 | [本体论与 OAG，能不能再抬一截 RAG 召回](works/2026-12-07-ontology-oag/README.md) |
| 2026-12-08 | [分层 Prompt 怎么拆：稳定规则、任务合同、本轮材料](works/2026-12-08-prompt-layers/README.md) |
| 2026-12-09 | [Agent 循环什么时候该停](works/2026-12-09-loop-stop/README.md) |
| 2026-12-10 | [给 Agent 的工具说明，怎样才算能选对](works/2026-12-10-tool-spec/README.md) |
| 2026-12-11 | [用户改口之后，哪些旧要求还算数](works/2026-12-11-user-correction/README.md) |
| 2026-12-12 | [改了一处 Prompt，怎样判断旧能力有没有被改坏](works/2026-12-12-prompt-regression/README.md) |
| 2026-12-13 | [长对话上下文压缩时，哪些信息必须保留](works/2026-12-13-context-keep/README.md) |
| 2026-12-14 | [工具调用失败或超时时，Agent 该不该重试](works/2026-12-14-tool-retry/README.md) |
| 2026-12-15 | [工具返回太长时，哪些给模型看，哪些留给用户](works/2026-12-15-long-tool-result/README.md) |
| 2026-12-16 | [检索回来的来源，哪些真正被回答用上了](works/2026-12-16-source-used/README.md) |
| 2026-12-17 | [多个 Subagent 交回的结果，主 Agent 怎么合并](works/2026-12-17-subagent-merge/README.md) |
| 2026-12-18 | [Agent 跑长任务时，界面上该给用户看什么](works/2026-12-18-long-run-progress/README.md) |
| 2026-12-19 | [对话里出现的信息，哪些该写进长期记忆](works/2026-12-19-memory-write/README.md) |
| 2026-12-20 | [知识库更新后，怎么避免 RAG 把旧版规定召回来](works/2026-12-20-rag-doc-freshness/README.md) |
| 2026-12-21 | [多条报价口径不一致时，比价前先对齐含税、运费和单位](works/2026-12-21-quote-basis/README.md) |
| 2026-12-22 | [Agent 定时巡检与异常推送：怎样只推真异常，不把用户吵麻](works/2026-12-22-alert-noise-prd/README.md) |
| 2026-12-23 | [工具参数从哪来：用户原话、已确认上下文，还是模型自己补的](works/2026-12-23-arg-provenance/README.md) |
| 2026-12-24 | [Agent 从影子试跑到自动执行：三阶段灰度放量与验收门禁](works/2026-12-24-agent-rollout-gates/README.md) |
| 2026-12-25 | [同一次写入被重试或连点时，怎样避免把同一个动作做两遍](works/2026-12-25-duplicate-write/README.md) |
| 2026-12-26 | [模型交出的结构化结果，下一步使用前要先过哪些检查](works/2026-12-26-structured-output/README.md) |
| 2026-12-27 | [检索回来的材料里如果夹着指令，Agent 能不能照着做](works/2026-12-27-retrieved-instruction/README.md) |
| 2026-12-28 | [用户说「就按上次那样」时，哪些上次的内容可以沿用](works/2026-12-28-reuse-last-request/README.md) |
| 2026-12-29 | [用户中途补了一个条件时，前面已经做完的步骤哪些要重做](works/2026-12-29-midtask-condition/README.md) |
| 2026-12-30 | [线上坏例回流后，怎么分清是知识库、工具、规则还是 Prompt 的问题](works/2026-12-30-badcase-triage/README.md) |
