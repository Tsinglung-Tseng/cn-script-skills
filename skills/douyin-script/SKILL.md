---
name: douyin-script
description: >
  抖音口播文案批量生成器。用户定义选题范围后，自动搜索相关新闻/政策/研究，
  一次性生成10个不同角度的3-4分钟口播文案。
  当用户提到"写抖音文案"、"口播文案"、"批量生成文案"、"douyin-script"、
  "选题批量写"、"批量口播" 等时触发。
allowed-tools:
  - mcp__perplexity-ask__perplexity_ask
  - AskUserQuestion
  - Read
  - Edit
  - Write
  - Bash
---

批量生成抖音口播文案：定范围 → 并行搜索 → 自动出10个角度 → 批量写文案。

## 配置文件

- **选题配置**：`config.md`
- **写作指南**：`writing-guide.md`

## 执行流程

### Phase 1: Setup
Read `phases/setup.md` 并执行。
契约.post: 已确认本次选题范围 + 搜索关键词列表 + 特殊要求（如有）。

### Phase 2: Research
Read `phases/research.md` 并执行。
契约.post: 已生成10个选题角度列表（每个有标题 + 一句话方向），用户已确认要写哪些。

### Phase 3: Write
Read `phases/write.md` 并执行。
契约.post: 所有选定选题均已写出完整口播文案。

### Phase 4: Output
Read `phases/output.md` 并执行。
契约.post: 所有文案已格式化展示，用户反馈已收集。

### 条件：若用户要保存到 Obsidian
Read `phases/save-note.md` 并执行。
