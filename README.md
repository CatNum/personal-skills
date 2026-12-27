# Personal Skills

## 重点

- **仓库定位**：集中维护 CatNum 自研的个人 Agent Skills，不复制或修改 Anthropic 上游 skill。
- **使用边界**：个人 skill 从本仓库安装；上游 skill 直接从官方仓库安装，两个来源独立更新。
- **当前内容**：仓库包含独立产品立项评估、模拟面试、转写稿处理、文档编写与面试复盘、
  Codex 任务分级与会话选择、人机任务交接、日报与向上沟通、项目文档目录管理、避免过度防御性编程、AI 生成代码隐患检查与修复，以及 Claude Desktop
  macOS 汉化与完整性修复能力。

## 一、仓库说明

本仓库用于维护个人编写和持续迭代的 Agent Skills。每个 skill 位于 `skills/<skill-name>/`，入口文件为 `SKILL.md`，并可按需携带 `assets/`、`evals/`、`references/` 或 `project-docs/`。

Anthropic 官方 skill 不再复制到本仓库，也不在本仓库中二次修改。需要官方能力时，应直接从官方仓库安装和更新。

## 二、Skill 列表

| Skill | 含义与作用 |
|---|---|
| [`product-evaluation`](./skills/product-evaluation/SKILL.md) | 独立产品立项评估。按 16 个维度检查证据、比较不同想法的时间成本，设计低成本实验并根据结果复评。 |
| `interview-mock` | 分级模拟面试；按 Go、MySQL、Redis、系统设计、Agent、项目经历或 JD 等方向进行一问一答，并沉淀复习材料。 |
| `document-writing` | 按用途编写和整理博客、路线图、产品需求、商业化方案、设计文档、学习材料、术语表及面试复盘，统一使用 Markdown。面试复盘包含评分、考点、回答改进和短板卡片。 |
| `project-structure` | 文件与目录管理；在指定范围统一使用编号、句点和空格排序，保留固定名称，并维护 `docs/` 布局与 PRD、技术方案的一一配对。 |
| [`manage-up`](./skills/manage-up/SKILL.md) | 准备需求澄清问题，整理日报、周报和领导消息，呈现隐性工作、预警交付风险并复盘沟通。 |
| [`task-handoff`](./skills/task-handoff/SKILL.md) | 整理待办，区分需要人决策和 AI 可独立执行的工作，按用户本次离席交代的范围开发和自测，待用户验收通过后归档。 |
| [`task-router`](./skills/task-router/SKILL.md) | 按任务复杂度推荐推理档位。依赖前文时留在原会话提示手动调档，独立任务经明确授权可交给指定档位的会话。 |
| [`anti-overdefense`](./skills/anti-overdefense/SKILL.md) | 避免过度防御性编程。选型前核实环境限制，前提变化后清理失效的兜底，沿调用链判断哪些校验仍需保留。 |
| `ai-code-audit` | AI 代码隐患检查与修复；按通用分类检查性能、并发、一致性、身份、反馈及业务边界隐患，并完成最小修复和验证。 |
| `transcript-refine` | 转写稿清理与精炼；面试稿逐问逐答保留现场回答和细节，JD 使用可读的 Markdown 分区，课程稿保留完整教学知识。 |
| `claude-desktop-localization` | Claude Desktop macOS 汉化与修复；先检测本机是否已有简体中文资源，再在可回滚副本中汉化，并处理 ASAR 完整性、Electron Framework 摘要、嵌套签名、启动验证和钥匙串影响。 |

## 三、目录结构

```text
personal-skills/
├── .claude-plugin/
│   └── marketplace.json
├── docs/
├── skills/
│   ├── product-evaluation/
│   ├── interview-mock/
│   ├── document-writing/
│   ├── project-structure/
│   ├── transcript-refine/
│   ├── manage-up/
│   ├── task-handoff/
│   ├── task-router/
│   ├── anti-overdefense/
│   ├── ai-code-audit/
│   └── claude-desktop-localization/
├── AGENTS.md
└── README.md
```

## 四、维护原则

1. 自研 skill 只在本仓库开发和提交。
2. 上游 skill 直接从官方来源安装，不复制进本仓库。
3. 个人 skill 名称避免与上游 skill 重复。
4. 修改 skill 后同步更新相应测试、参考资料和变更记录。
5. 同步到 Codex、Claude Code 等工具前，先检查预览结果和目标范围。

## 五、使用方式

本仓库提供 `.claude-plugin/marketplace.json`，用于按类别安装个人 skill。其他工具可直接扫描 `skills/` 下的各个 `SKILL.md`，或通过本地 Skills Manager 统一安装和同步。

- `product-skills` 提供 `product-evaluation`，可独立使用。例如“用
  `$product-evaluation` 比较这两个想法。每周只有 5 小时，先验证哪个？”
- `engineering-skills` 提供 `anti-overdefense` 和 `ai-code-audit`，分别用于判断防御逻辑是否必要和排查代码隐患。
  例如“用 `$anti-overdefense` 检查本次改动，哪些判空可以删，哪些状态检查需要保留？只审查，不改代码。”
- `desktop-skills` 提供 `claude-desktop-localization`，用于 Claude Desktop
  macOS 应用汉化、ASAR 完整性修复与本地重签名。
- `interview-skills` 提供 `interview-mock`，用于现场模拟面试。
- `content-skills` 提供 `project-structure`、`transcript-refine` 与
  `document-writing`。面试稿清理与复盘需要安装这一组，
  单独安装面试插件不再包含复盘能力。
- `md-formatting` 已升级并改名为 `document-writing`；
  原 `interview-transcript-review` 的清理能力迁入 `transcript-refine`，
  分析与成文能力迁入 `document-writing`。
  已安装旧版本的环境需要重新同步技能列表，移除旧入口后使用新名称。

新建普通文件与文件夹的命名由 `project-structure` 统一维护，
格式为 `00. 名称`、`01. 名称`，句点后有一个半角空格。
文档编写、转写处理和面试学习资料创建时引用该规则；
用户指定的完整路径与工具要求的固定名称优先，更新旧文件时保留原路径。

Codex 桌面端可单独安装 `task-router`。例如“用 `$task-router` 按上文的事务约束排查重复发送”，或“用 `$task-router` 在当前项目新开会话，只读审查任务领取逻辑，档位由你选择”。当前轮次不会自动换档。跨会话分发需要桌面端提供对应工具。

### 5.1 面试材料处理

只清理时使用 `transcript-refine`，维护一份不含来源路径和“原稿行”的正式清理稿，
确保删除 TXT 后仍可独立阅读和复盘，不生成复盘。完成核对且用户明确要求
只保留清理结果时，才删除被替代的 TXT 转写稿。
要求清理并复盘时，先清理，再由 `document-writing` 分析和成文。
复盘使用 Markdown。
仅格式化已有复盘时保留已有评分和结论。

### 5.2 AI 代码隐患检查与修复

`ai-code-audit` 默认定位问题后完成最小修复与必要验证；明确只审查时不修改代码。
六类通用问题为性能与依赖、状态与并发、一致性与提交语义、身份与缓存、交互与可观测性、业务与运行边界。
技能只沉淀可复用的失效机制、检查方法和修复原则，不保存具体项目故障或单次执行记录。
详情见 [技能入口](skills/ai-code-audit/SKILL.md)、[分类细则](skills/ai-code-audit/references/hidden-problems.md)。

安装或同步到目标工具后，可使用：

```text
使用 $ai-code-audit 检查这个项目中 AI 生成代码的隐形问题，确认原因后修复并验证。
```

仓库收录与工具安装是两个步骤。未安装时，可明确要求工具读取 `skills/ai-code-audit/SKILL.md` 后执行；需要全局调用时，再安装或同步到目标工具。

### 5.3 Claude Desktop macOS 汉化

`claude-desktop-localization` 只处理用户明确要求的 Claude Desktop 应用包修改。
开始前先只读检测现有 `zh-Hans` 词条、覆盖率、完整性和签名；已有有效汉化时
不重复覆盖，而是询问复用、更新或修复。新建汉化时默认从官方原版建立
`ditto` 副本，在副本中完成翻译、ASAR 头部哈希和
Electron Framework 完整性字典摘要更新，再从内到外重签名。

验证要求同时覆盖三项：ASAR 文件与摘要匹配、`codesign --verify --deep --strict`
通过、真实启动日志没有 `:FATAL:`。本地签名不能恢复 Anthropic 官方身份，
Touch ID 通行密钥、钥匙串授权和自动更新仍需单独说明。

详情见 [技能入口](skills/claude-desktop-localization/SKILL.md)、
[汉化状态检测脚本](skills/claude-desktop-localization/scripts/detect_localization.py)、
[完整性校验脚本](skills/claude-desktop-localization/scripts/claude_integrity.py)
和 [重签名脚本](skills/claude-desktop-localization/scripts/resign_claude_app.py)。
