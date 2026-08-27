# Agent Workflow Builder

[English](README.en.md) · [MIT License](LICENSE)

一个用于设计、审查和验证单 Agent / 多 Agent 工作流的 Codex Skill。

它不会因为用户说“做一个 Agent”就直接生成一堆空壳文件，也不会把岗位卡或 Profile 的存在误认为 Agent 已经运行。它会先判断任务更适合 Prompt、SOP、Skill、固定 Workflow、Agent 还是 Human，再逐步补齐可执行、可验收、可退回的工作系统。

## 能做什么

- 没有材料时，一次询问一个关键问题，逐步还原真实业务流程；
- 已有材料时，先读取最新版，再审查输入、处理、输出、判断、异常、人工边界和验证证据；
- 生成或补齐岗位卡、工作流卡片、流程图、Profile 和测试记录；
- 判断是否真的需要拆成多个 Agent；
- 为多 Agent 设计上下游、`handoff_id`、幂等、防循环、退回和人工接管规则；
- 区分“文件存在”“配置已写入”“框架已读取”和“真实业务已经跑通”。

## 适用场景

- “帮我做一个 Agent，但材料不全时先问我。”
- “我已经有岗位卡、工作流和 Profile，帮我审查缺口。”
- “判断这两个 Agent 是否值得连接。”
- “帮我补充 Agent 的输入、输出、异常处理和人工兜底。”

不适用于只执行一次普通任务、只安装某个 Agent 框架，或业务目标尚未明确的场景。

## 标准产物

| 文件 | 用途 |
|---|---|
| `01-岗位卡.md` | 定义岗位、输入、处理、输出和边界 |
| `02-工作流卡片.md` | 固化步骤、判断、异常和停止条件 |
| `03-流程图.md` | 检查分支、失败路径和人工接管 |
| `04-Profile.md` | Agent 启动时读取的岗位说明书 |
| `05-上下游与连接判断.md` | 判断工位关系与连接收益 |
| `06-接力协议.md` | 定义交接字段、幂等、退回和防循环 |
| `07-测试与迭代记录.md` | 保存真实输入、输出、验收和迭代证据 |

## 安装

将仓库克隆到用户级 Codex Skills 目录：

```bash
git clone https://github.com/stellariums/agent-workflow-builder.git ~/.codex/skills/agent-workflow-builder
```

也可以把仓库内容复制到项目的：

```text
.codex/skills/agent-workflow-builder/
```

重新启动或刷新 Codex 后，确认 Skill 列表中出现 `agent-workflow-builder`。

## 使用

从零设计：

```text
使用 $agent-workflow-builder，帮我把这项工作设计成一个 Agent。
如果信息不足，请一次只问我一个关键问题。
```

审查已有材料：

```text
使用 $agent-workflow-builder，读取这个文件夹里的岗位卡、工作流、流程图和 Profile，
先只读审查输入、处理、输出、异常、人工边界和测试证据，不要直接修改。
```

扩展为多 Agent：

```text
使用 $agent-workflow-builder，判断这两个 Agent 是否值得连接。
只有它们具备独立交付、独立验收和独立退回能力时，才设计接力协议。
```

## 核心原则

1. 先选对载体，再决定是否需要 Agent。
2. 一次只问一个最影响架构的问题。
3. 不替用户补写真实业务、权限和验收标准。
4. 单 Agent 未跑通真实闭环前，不直接扩成多 Agent。
5. 先人工接力，再自动接力。
6. 高风险动作保留人工确认。
7. 文件存在不等于已验证运行。

## 仓库结构

```text
agent-workflow-builder/
├── SKILL.md
├── agents/
│   └── openai.yaml
├── references/
│   ├── single-agent-workflow.md
│   ├── multi-agent-workflow.md
│   └── review-checklist.md
└── assets/
    ├── 01-岗位卡模板.md
    ├── 02-工作流卡片模板.md
    ├── 03-流程图模板.md
    ├── 04-Profile模板.md
    ├── 05-上下游与连接判断模板.md
    ├── 06-接力协议模板.md
    └── 07-测试与迭代记录模板.md
```

## 版本状态

当前是初版：结构、引用、编码和关键规则已经通过静态校验，并用一个现有 Agent 设计案例做过只读路由检查；仍需要更多不同业务场景验证实际对话和交付效果。

## License

[MIT](LICENSE)
