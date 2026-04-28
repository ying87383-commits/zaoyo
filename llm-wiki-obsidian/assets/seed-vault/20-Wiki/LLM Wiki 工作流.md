---
type: wiki
status: seed
created: 2026-04-27
confidence: medium
---

# LLM Wiki 工作流

LLM Wiki 是一种把原始资料逐步编译成长期 Markdown 知识库的工作方式。它的重点不是让 AI 临时回答问题，而是让 AI 持续维护一个可被人类检查、可被 Obsidian 浏览、可被 Git 版本管理的知识系统。

## 基本结构

```text
10-Raw/ -> agent 编译 -> 20-Wiki/ + 50-Concepts/
```

## 适合放进 raw 的材料

- 文章、论文、博客
- 会议纪要
- 视频转写
- 聊天记录
- 项目上下文
- 临时想法

## 编译时要提炼的内容

- 稳定概念
- 可复用观点
- 关键证据
- 反例和冲突
- 行动项
- 相关链接

## 与 RAG 的区别

RAG 更像是在提问时临时检索材料。LLM Wiki 更像是提前把材料整理成可长期维护的知识结构。

## 相关

- [[AI Agent 记忆系统]]
- [[_meta/llm-wiki-principles]]

