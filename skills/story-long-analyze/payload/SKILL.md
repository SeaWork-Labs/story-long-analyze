---
name: "story-long-analyze"
display_name: "长篇网文结构拆解"
display_name_en: "Long-form Web Novel Analyzer"
description_zh: "拆解长篇作品的故事结构、章节节奏、人物弧线、钩子和爽点，输出情节节点、写作手法与结构化分析报告。"
description_en: "Produces a structured analysis of plot architecture, pacing, character arcs, hooks, and transferable craft patterns from authorized source text."
version: "4.0.0"
description: "拆解长篇作品的故事结构、章节节奏、人物弧线、钩子和爽点，输出情节节点、写作手法与结构化分析报告。当用户提出相应的中文网文创作或项目处理需求时使用。"
metadata:
  source_repository: "zenstory-ai/oh-story-claudecode"
  packaging: "standalone-no-external-assets"
---

# 长篇网文结构拆解

## 任务目标

拆解长篇作品的故事结构、章节节奏、人物弧线、钩子和爽点，输出情节节点、写作手法与结构化分析报告。

## 接收信息

- 长篇作品全文或指定卷章
- 希望重点研究的问题
- 作品题材与目标读者

## 执行流程

1. 建立章节索引与事件时间线
2. 提取主线、支线、人物弧线、伏笔和回收
3. 分析每阶段的节奏、情绪、钩子、爽点和信息差
4. 总结可迁移的写法并以原文节点为依据

## 交付结果

- 故事结构图与情节节点
- 角色弧线、节奏和情绪报告
- 写作手法总结与可执行借鉴建议

## 质量检查

- 结论能定位到具体卷章或事件
- 区分原文事实与分析判断
- 跨章因果和时间线无明显矛盾

## 材料不足时

先完成能够确认的部分，再只追问会改变结果的关键缺口；不虚构用户未提供的事实。
