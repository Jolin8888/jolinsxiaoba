---
name: obsidian-content-vault
description: |
  Obsidian 内容创作与复盘工作流。结合 llm-wiki 模式和 dbs 诊断工具，
  在小红书、抖音、视频号三大平台的内容创作、数据复盘、投流分析场景中使用。
  当用户提到：Obsidian、内容创作、复盘、知识库、wiki、创作笔记时触发。
---

# Obsidian 内容创作与复盘工作流

## 概述

这是一个基于 Obsidian 的内容创作与复盘系统，融合了 Karpathy 的 LLM Wiki 模式 和 dontbesilent 的商业诊断方法论。

**核心工作流：** 输入 → 创作 → 发布 → 复盘 → 沉淀

## 仓库结构

```
vault/
├── .obsidian/           # Obsidian 配置
├── raw/                 # 原始素材（不可变，只读）
│   └── assets/          # 图片、截图等附件
├── content/             # 内容作品（创作产出）
│   ├── xiaohongshu/     # 小红书笔记
│   ├── douyin/          # 抖音脚本
│   └── shipinhao/       # 视频号脚本
├── reviews/             # 数据复盘
│   ├── weekly/          # 周复盘
│   ├── monthly/         # 月复盘
│   └── spot/            # 单篇复盘
└── templates/           # 模板
    ├── xiaohongshu-note.md
    ├── douyin-script.md
    ├── shipinhao-script.md
    └── review-template.md
```

## 核心文件

### index.md — 内容目录
自动维护，记录所有创作内容和复盘文件。

格式示例：
```markdown
# 📚 内容目录

## 📕 小红书（共 X 篇）
- [[xxx笔记标题]] — 2026-05-11 — 阅读 X 互动 X
- [[xxx笔记标题]] — 2026-05-10 — 阅读 X 互动 X

## 🎬 抖音（共 X 条）
- [[xxx脚本标题]] — 2026-05-11 — 播放 X 互动 X
```

### log.md — 操作日志
追加记录每次创作、复盘、投流操作。

格式：
```markdown
## [2026-05-11] 创作 | 小红书笔记标题
- 平台：小红书
- 状态：已发布
- 数据：阅读 X 赞藏 X
- 投流：未投放
```

## 工作流程

### 1️⃣ 内容创作

**输入阶段：** 用户提供选题、素材或灵感
- 检索 index.md 看是否已有相关记录
- 有 → 更新补充；无 → 新建
- 原始素材放入 `raw/`

**诊断阶段：** 调用 dbs 工具诊断内容方向
- 选题是否成立 → `dbs-content`（内容诊断）
- 小红书标题 → `dbs-xhs-title`
- 短视频开头 → `dbs-hook`
- 目标清晰化 → `dbs-goal`
- 对标分析 → `dbs-benchmark`

**创作阶段：** 使用对应平台的模板
- 小红书 → `templates/xiaohongshu-note.md`
- 抖音 → `templates/douyin-script.md`
- 视频号 → `templates/shipinhao-script.md`

### 2️⃣ 数据复盘

**输入：** 用户提供数据截图或表格
- 放入 `raw/assets/`
- 创建复盘文件到 `reviews/spot/`

**复盘流程：**
1. 数据录入（阅读/播放、互动、涨粉、转化）
2. 对比对标（调用 `dbs-benchmark`）
3. 爆款拆解（调用 `dbs-content`）
4. 优化建议
5. 更新 log.md 和 index.md

### 3️⃣ 投流分析

**输入：** 用户提供投放数据
1. ROI/CTR/CVR 计算
2. 素材诊断（调用 `dbs-hook` 优化素材开头）
3. 人群策略建议
4. 更新 log.md

## 模板使用

### 小红书笔记模板

```
---
title: ""
platform: xiaohongshu
date: {{date}}
status: draft
formula: ""
---

## 选题
<!-- 一句话说明这篇笔记的核心选题 -->

## 标题（3-5个备选）
1. 
2. 
3. 

## 正文结构
### 开头（前3行）
### 正文
### 结尾（引导互动）

## 封面描述

## 标签
# # #

## 反思
<!-- 发完补充数据复盘 -->
```

### 抖音脚本模板

```
---
title: ""
platform: douyin
date: {{date}}
status: draft
hook_type: ""
---

## Hook（前3秒）
## 正文结构
## 结尾（引导关注/转化）
## 对标参考
## 备注
```

### 视频号脚本模板

```
---
title: ""
platform: shipinhao
date: {{date}}
status: draft
hook_type: ""
---

## Hook
## 正文
## 结尾
## 社交裂变策略
## 备注
```

### 复盘模板

```
---
title: ""
type: review
platform: ""
date: {{date}}
period: spot/weekly/monthly
---

## 数据概览
| 指标 | 本期 | 上期 | 变化 |
|------|------|------|------|
| 阅读/播放 | | | |
| 互动 | | | |
| 涨粉 | | | |

## 爆款拆解
<!-- 表现最好的内容分析 -->

## 问题诊断
<!-- 调用 dbs-diagnosis/dbs-action -->

## 优化计划
1. 
2. 
3. 
```

## 维护

### 添加新源
用户放入新素材到 `raw/`，要求处理：
1. 按平台分类放到对应 content 子目录
2. 更新 index.md
3. 记录到 log.md

### 健康检查
定期运行：检查 orphan pages、过期内容、数据断点、缺失的复盘
