# Agent Workflow Builder

[中文](README.md) · [MIT License](LICENSE)

A Codex Skill for designing, reviewing, and validating single-agent and multi-agent workflows.

It does not treat a job card or Profile as proof that an agent is running. It first checks whether the work belongs in a prompt, SOP, Skill, fixed workflow, agent, or human role, then helps turn the real process into a system that can be executed, accepted, returned, and improved.

## What it does

- Elicits a real workflow one critical question at a time when materials are missing.
- Reviews the latest provided artifacts before suggesting changes.
- Checks inputs, processing rules, outputs, decisions, failures, human boundaries, and evidence.
- Produces or completes job cards, workflow cards, flowcharts, Profiles, and test records.
- Decides whether multiple agents are actually justified.
- Defines upstream/downstream roles, `handoff_id`, idempotency, loop prevention, returns, and human escalation.
- Separates file existence, runtime configuration, runtime loading, and verified business execution.

## Typical use cases

- “Help me design an agent, and ask one question at a time if information is missing.”
- “Review my job card, workflow, and Profile for missing operational details.”
- “Decide whether these two agents should be connected.”
- “Complete the input, output, failure-handling, and human-fallback rules.”

It is not intended for one-off tasks, installing an agent framework, or workflows whose business objective is still undefined.

## Standard artifacts

| File | Purpose |
|---|---|
| `01-岗位卡.md` | Role, inputs, processing, outputs, and boundaries |
| `02-工作流卡片.md` | Steps, decisions, failures, and stop conditions |
| `03-流程图.md` | Branches, failure paths, and human takeover |
| `04-Profile.md` | Runtime instructions for the agent |
| `05-上下游与连接判断.md` | Relationship and connection assessment |
| `06-接力协议.md` | Handoff fields, idempotency, returns, and loop prevention |
| `07-测试与迭代记录.md` | Real inputs, outputs, acceptance, and iteration evidence |

## Installation

Clone the repository into the user-level Codex Skills directory:

```bash
git clone https://github.com/stellariums/agent-workflow-builder.git ~/.codex/skills/agent-workflow-builder
```

Alternatively, copy the repository contents into a project's Skill directory:

```text
.codex/skills/agent-workflow-builder/
```

Restart or refresh Codex and confirm that `agent-workflow-builder` appears in the Skill list.

## Usage

Design from scratch:

```text
Use $agent-workflow-builder to turn this real workflow into an agent.
If information is missing, ask me one critical question at a time.
```

Review existing artifacts:

```text
Use $agent-workflow-builder to read the job card, workflow, flowchart, and Profile in this folder.
Review inputs, processing, outputs, failures, human boundaries, and test evidence without modifying files.
```

Expand to multiple agents:

```text
Use $agent-workflow-builder to decide whether these two agents should be connected.
Only design the handoff when both have independent deliverables, acceptance criteria, and return paths.
```

## Core principles

1. Choose the right carrier before choosing an agent.
2. Ask one architecture-critical question at a time.
3. Never invent business facts, permissions, or acceptance criteria.
4. Do not expand to multiple agents before the single-agent loop works.
5. Validate manual handoffs before automating them.
6. Keep humans in control of high-risk actions.
7. File existence is not proof of verified runtime behavior.

## Repository layout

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

## Status

This is an initial release. Structure, links, encoding, and key invariants have passed static validation, and the review route has been checked against one existing agent-design case. More real workflows are still needed to validate conversational and delivery behavior across domains.

## License

[MIT](LICENSE)
