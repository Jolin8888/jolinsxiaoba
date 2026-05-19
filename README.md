# Jolin 的小八 — OpenClaw 多智能体配置

小八是 Jolin 的 AI 助手，运行在 [OpenClaw](https://openclaw.ai) 平台上。这个仓库记录了小八的"大脑"——所有 agent 的配置、skill 文件和工作空间核心设定。

## 🧠 系统架构

```
🐱 小八（main）—— 路由 + 总控
├── 🎬 抖音运营系统
│   ├── douyin-ops — 运营总管（选题/节奏/A/B实验）
│   ├── douyin-analyst — 市场心理分析师（爆款拆解→荣格心理学）
│   ├── douyin-content-ops — 内容运营（脚本+素材库）
│   ├── douyin-director — 编导（脚本→分镜）
│   ├── douyin-editor — 剪辑（分镜→执行单）
│   └── dian-teacher — 训练师+迪安战略
├── 📕 xiaohongshu-ops — 小红书运营
├── 🏠 home-textile-marketing — 家纺市场经理
├── 🌐 site-builder — 独立站设计师
├── 📱 mini-program-designer — 小程序设计师
├── 🛠️ coding-engineer — 代码工程师
├── 🏃 task-runner — 任务执行器
└── 🌳 shudong — 树洞
```

## 📂 仓库结构

```
jolinsxiaoba/
├── AGENTS.md          # 工作空间全局规则（自治学习、记忆管理、心跳）
├── SOUL.md            # 小八性格设定
├── TOOLS.md           # 工具本地配置
├── agents-config/     # Agent 配置
│   ├── main/          # 小八主控
│   ├── douyin-ops/    # 抖音运营总管
│   ├── douyin-analyst/# 抖音心理分析师
│   ├── douyin-content-ops/ # 抖音内容运营
│   ├── douyin-director/    # 抖音编导
│   ├── douyin-editor/      # 抖音剪辑
│   ├── dian-teacher/       # 训练师+迪安
│   ├── xiaohongshu-ops/    # 小红书运营
│   ├── home-textile-marketing/ # 家纺市场
│   ├── site-builder/       # 独立站设计
│   ├── mini-program-designer/  # 小程序设计
│   ├── coding-engineer/    # 代码工程
│   ├── task-runner/        # 任务执行
│   └── openclaw.json       # Gateway 配置（已脱敏）
├── skills/            # 共享 Skill 文件
│   ├── dian-strategy/     # 迪安战略
│   ├── douyin-psych/      # 荣格心理学×抖音
│   ├── douyin-script/     # 抖音脚本
│   ├── douyin-storyboard/ # 抖音分镜
│   ├── douyin-edit/       # 抖音剪辑
│   └── social-media-ops/  # 社媒运营工具箱（dbs）
└── memory/            # 日常记录（不上传）
```

## ⚡ 核心设计原则

- **Hermes 自学习闭环** — 做完复杂任务主动评估是否沉淀为 skill
- **渐进式加载** — Skill 分三级，按需加载，节省 token
- **记忆系统** — 日常日志（memory/）+ 长期记忆（MEMORY.md）
- **心跳监控** — 定期检查子 agent 状态
- **主见优先** — 先自己想办法，带着答案回来

## 🔒 隐私说明

- 所有 API 密钥、认证 token 已从仓库中排除
- 会话记录不包含在仓库中
- 个人记忆（MEMORY.md/USER.md）不发到仓库

---

🛠️ 运行在 OpenClaw · [docs.openclaw.ai](https://docs.openclaw.ai)
