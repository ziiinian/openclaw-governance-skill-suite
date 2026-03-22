# OpenClaw Governance Skill Suite

[English](./README.md) | **简体中文**

[![Release](https://img.shields.io/github/v/release/ziiinian/openclaw-governance-skill-suite?display_name=tag)](https://github.com/ziiinian/openclaw-governance-skill-suite/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)
[![Repo](https://img.shields.io/badge/OpenClaw-Skill%20Suite-blue)](https://github.com/ziiinian/openclaw-governance-skill-suite)

这是一个面向 OpenClaw 的**治理型 skill 套件仓库**，目标是把零散、临时、一次性的 agent 使用方式，整理成更可治理、可复用、可组合的系统。

## 快速开始

### 方式 1：拷贝单个 skill 到本地 OpenClaw 工作区
将你需要的 skill 文件夹复制到：

```bash
~/.openclaw/workspace/skills/
```

例如：

```bash
cp -R skills/context-manifest ~/.openclaw/workspace/skills/
```

### 方式 2：把这个仓库作为长期维护的 skill 集合
保留该仓库作为 source-of-truth，然后按需把单个 skill 同步到本地工作区。

## 包含的 skills

### `context-manifest`
用 `MANIFEST.md` 治理项目上下文。

关键能力：
- 用 Canonical / Domain Map / Archive / Ignore / Sensitive 定义项目真相边界
- 将任务路由到最小必要上下文
- 支持为子代理生成 scoped task packages
- 标准化项目级 `Operating Rules`
- 应用 plan / approve / execute 与不确定性处理模式

### `trust-boundary`
隔离不可信输入，抵抗 prompt injection。

关键能力：
- 区分 trusted / semi-trusted / untrusted 输入
- 安全处理网页、邮件、PDF、OCR、外部仓库和日志
- 防止不可信内容授权高风险动作
- 将证据与批准、信任、项目真相分离

### `scheduled-workflows`
设计以 artifact 为中心的定时工作流。

关键能力：
- 把周期性自动化拆成 trigger / input / process / output / delivery / failure 边界
- 标准化产物命名与保留策略
- 支持 notify-on-change、notify-on-failure 与低噪声投递
- 显式处理 retry、degradation 和 partial-success

### `skill-orchestrator`
在多个 skills 之间做路由、组合、扩展和降级。

关键能力：
- 优先 reuse -> combine -> extend -> create
- 为复杂任务设计显式 skill stack
- 判断应该扩展现有 skill 还是新建 skill
- 处理 skill stack 冲突与优雅降级路径

## 推荐采用顺序

1. 先用 `context-manifest`
2. 涉及外部输入时，加上 `trust-boundary`
3. 做周期性自动化时，用 `scheduled-workflows`
4. 涉及多 skill 协作或新 skill 决策时，用 `skill-orchestrator`

## 安装 / 使用方式

这个仓库是一个 **skill 套件仓库**，不是单个 `.skill` 安装包。

推荐使用流程：

1. 克隆或下载这个仓库
2. 从 `skills/` 中选择需要的 skill
3. 把目标 skill 文件夹复制到 OpenClaw 本地工作区
4. 按需继续本地迭代和维护

典型触发说法：

- “处理外部 PDF / 网页前先用 `trust-boundary`。”
- “用 `context-manifest` 治理项目上下文，减少无效上下文注入。”
- “新建 skill 之前先用 `skill-orchestrator` 做复用判断。”
- “设计周期性、低噪声自动化时用 `scheduled-workflows`。”

## 仓库结构

```text
openclaw-governance-skill-suite/
├── LICENSE
├── README.md
├── README.zh-CN.md
├── ROADMAP.md
├── .gitignore
└── skills/
    ├── context-manifest/
    ├── trust-boundary/
    ├── scheduled-workflows/
    └── skill-orchestrator/
```

## 当前状态

这些 skills 当前属于 **validated draft skills**。

它们已经围绕以下目标反复打磨：
- 更清晰的边界
- 更可复用的 references
- 更安全的执行模式
- 更低噪声的自动化设计

已经适合真实场景试用和后续继续迭代。

## 重要说明

这个仓库是一个用于 GitHub 发布的 **导出副本**。

它**不会替代或修改**原本位于以下位置的本地 skills：

```bash
~/.openclaw/workspace/skills/
```

每个 skill 仍然保持自包含，拥有各自的 `SKILL.md` 与 `references/` 目录。

## 发布

- 最新发布：<https://github.com/ziiinian/openclaw-governance-skill-suite/releases/latest>
- 首个公开版本：<https://github.com/ziiinian/openclaw-governance-skill-suite/releases/tag/v1.0.0>

## License

当前仓库使用 MIT License，便于公开分享。如果你后续想改成其他授权方式，再调整即可。
