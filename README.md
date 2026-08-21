# report-de-ai-voice

汇报类文档去 AI 味写作规则——用于周报、方案、提案等文字类文档，以及汇报 PPT、项目进展 PPT 的文案撰写和润色。

## 为什么做这个

汇报类内容最容易写出"AI 味"——因为天然需要总结、罗列、下结论，而模型默认的总结方式恰好是最容易露馅的地方。这份 skill 不是让文字变随意，专业、克制、信息密度高依然是目标，只是要去掉几种具体的、可识别的模式（套话、空洞词、过度工整的结构、模糊状态标签等）。

## 覆盖场景

区分两种场景，规则不同：

- PPT 文案（标题/卡片/要点/状态标签/图表说明）——碎片化短文本，问题主要是过度工整的模板感
- - 方案/报告长文本（完整段落、有论述逻辑）——问题主要是套话堆砌和结构过度规整
 
  - 外加一条两种场景共用的结构原则：开头/标题要呼应具体论据，不要独立喊话。以及一个可选的 5 维度质量评分表，用于把关重要对外文档。
 
  - ## 使用方式
 
  - 在 claude.ai / Claude Cowork 里使用：把这份 SKILL.md 打包成 .skill 文件后上传到技能库，或者对话里直接要求用去AI味的技能改一下这段文字。
 
  - 在 Claude Code 里使用：把 SKILL.md 放到 ~/.claude/skills/report-de-ai-voice/SKILL.md，Claude Code 会在相关场景自动触发。
 
  - ## 参考
 
  - 场景二的部分模式参考了 Wikipedia 社区维护的 Signs of AI writing 指南（https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing ），经 op7418/Humanizer-zh 汉化版交叉验证（https://github.com/op7418/Humanizer-zh ），并针对汇报/PPT 场景做了改写和精简。
 
  - ## 维护
 
  - 上海睿富 / RUIFU AI · 会议洞察项目组
  - 
