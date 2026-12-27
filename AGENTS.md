# AGENTS

## 重点

- **代码说明**：介绍具体代码字段和函数时，必须同时解释名称含义与实际作用。
- **提交规范**：Git 提交信息使用中文 conventional commit 主信息，并包含两个及以上具体分点。
- **Skill 范围**：本仓库只维护下方列出的个人 skill；上游 skill 从官方来源直接使用。

## 一、全局约束

- 介绍具体代码字段和函数时，都要解释字段和函数的含义、作用。例如：`name` 表示姓名，`getName` 表示获取姓名。

## 二、Git 提交信息规范

当用户要求创建 `git commit` 时，提交信息遵循以下规则：

- 整体使用中文。
- 主信息使用 conventional commit 风格，例如 `feat(...)`、`fix(...)`、`refactor(...)`、`docs(...)`、`test(...)`、`chore(...)`。
- 使用“主信息 + 两个及以上具体分点”的固定结构。
- 分点必须描述实际改动或目的。
- 除非用户明确要求，否则不使用英文提交信息。

示例：

```text
feat(scope): 中文主信息

- 具体改动一
- 具体改动二
```

## 三、Skill 使用说明

<skills_system priority="1">

<!-- SKILLS_TABLE_START -->
<usage>
When users ask you to perform tasks, check whether one of the available skills below can complete the task more effectively.

How to use skills:
- Invoke: `npx openskills read <skill-name>`
- For multiple skills: `npx openskills read skill-one,skill-two`
- Resolve bundled resources from the base directory returned by the command

Usage notes:
- Only use skills listed in <available_skills> below
- Do not invoke a skill that is already loaded in the current context
- Each skill invocation is stateless
</usage>

<available_skills>

<skill>
<name>project-structure</name>
<description>Use when creating, checking, naming, renaming, or reorganizing files and folders with stable numbered names, including paired PRD and technical solution files under docs.</description>
<location>global</location>
</skill>

<skill>
<name>interview-mock</name>
<description>Use for realistic one-question-at-a-time mock interviews with selectable difficulty across Go, MySQL, Redis, system design, engineering, Agent systems, project experience, or full JD-based interviews.</description>
<location>global</location>
</skill>

<skill>
<name>document-writing</name>
<description>Use when writing or updating purpose-specific Markdown documents, including interview retrospectives with scoring and answer improvements.</description>
<location>global</location>
</skill>

<skill>
<name>transcript-refine</name>
<description>Use when cleaning interview transcripts while preserving actual answers, or refining course transcripts into first-study reading materials or spoken scripts.</description>
<location>global</location>
</skill>

<skill>
<name>ai-code-audit</name>
<description>Use when reviewing or fixing hidden problems in AI-generated code, involving performance, state and concurrency, consistency, identity/cache boundaries, observability, and business/runtime contracts.</description>
<location>project</location>
</skill>

<skill>
<name>claude-desktop-localization</name>
<description>Use when checking whether Claude Desktop on macOS is already localized, adding or updating zh-Hans resources, repairing modified ASAR integrity, re-signing the app bundle, or diagnosing startup and Keychain failures after modification.</description>
<location>project</location>
</skill>

<skill>
<name>product-evaluation</name>
<description>Use for solo product go/no-go decisions, comparing ideas, testing demand, or reassessing a project against real results and resource limits.</description>
<location>project</location>
</skill>

<skill>
<name>anti-overdefense</name>
<description>Use when deciding whether to add, keep, or remove defensive checks, fallbacks, or speculative compatibility logic during implementation, debugging, or review. 适用于方案选型和实现中避免过度防御性编程，识别假设的环境限制、重复校验、吞错和已失去依据的兜底。</description>
<location>project</location>
</skill>

<skill>
<name>task-router</name>
<description>在 Codex 桌面端按任务复杂度选择推理档位和执行会话。用于任务分级、调整推理深度、判断是否沿用上下文，或按用户授权把独立任务交给指定档位的新会话。仅咨询分级规则时不分发。</description>
<location>project</location>
</skill>

<skill>
<name>task-handoff</name>
<description>整理全局待办，区分待决策和已确认任务。仅当用户主动说明本次不在场并明确交代要执行的工作时，启动离席执行。用户返回后由其验收。普通单项开发、只问难度或模型选择时不触发。</description>
<location>project</location>
</skill>

<skill>
<name>manage-up</name>
<description>整理中文日报、周报和向上汇报，支持需求澄清提问、隐性工作呈现、风险预警、协调决策和沟通复盘。</description>
<location>project</location>
</skill>

</available_skills>
<!-- SKILLS_TABLE_END -->

</skills_system>
