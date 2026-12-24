# AI-driven development · 目标驱动开发

A small, language- and framework-independent starter for evidence-based autonomous software delivery. It is a method and local scaffold, not an autonomous deployment system. No account, AI API, external service or dependency is needed for scaffolding (Python 3.10+).

## 已有项目的交付看板

v0.7 新项目使用 `docs/CHECKLIST.md` 和 `.delivery/project.json`。旧项目保留现行入口。可直接使用源码命令，首次核实后按指南建立本机基线。安装不覆盖其他版本。

从仓库根运行 `python3 delivery/flow.py install`。按[接入与验收指南](delivery/GUIDE.md)绑定已有项目，保留项目现行规范、验收编号和业务入口。接入后由 Codex 在决策、验证与切换时维护，日常不需要 Hook 或服务。用 `python3 delivery/flow.py status --root 项目目录` 只读检查。

仅在获准时运行 `python3 delivery/flow.py publish 项目目录 --out 项目目录/.delivery/dashboard/index.html`，将 publish 换成 verify 可核对快照。每次只处理一个项目。页面离线运行，粘贴指令到 Codex 才由执行端核实。源文件、用户级基线、原始证据和已生成页面不进发行包。

## 快速开始

**新项目 / new project**

如果需求尚未明确，先使用[问答式需求引导](docs/interview.md)（含可复制的智能体提示词），不是要求你一次填写完整技术方案。

1. `python3 scaffold.py plan /path/to/new-project` — read the five questions.
2. `python3 scaffold.py init /path/to/new-project` — answer interactively; dry run by default.
3. `python3 scaffold.py init /path/to/new-project --apply` — answer again or use `--answers answers.json` to apply the reviewed answers. The destination must be empty. The script does not initialize Git or deploy anything.
4. Open your coding-agent session in that project, review its Spec, split AC-001 into stable independently verifiable acceptance criteria, then ask it to implement the highest-value goal. Use AGENTS.md to load the local skill. If your tool does not discover workspace skills, explicitly ask it to read the linked file.

Example JSON (fictional):
```json
{"goal":"Staff can find and export their own invoices", "scope":"Search and CSV export; no payment changes", "constraints":"Respect per-user access", "acceptance":"Authorized search returns exact records; unauthorized access reveals no records; CSV matches visible values", "authorization":"Local fixtures only; no shared environment changes"}
```

If any answer is undecided, record that and ask before implementing the affected scope. The scaffold never invents requirements or treats the initial acceptance placeholder as passed.

**已有项目 / existing project**

Use the read-only [adoption guide](docs/adopt.md). Do not replace existing rules or checklists. The owning chat should integrate at a safe stage boundary.

## Skill composition / Skill 按需组合

The starter bundles three complementary methods: goal-driven-development (development loop), goal-aligned-design (choose the right behavior), and codebase-design (module/interface quality). The scaffold writes all three local files; AGENTS.md triggers them only when relevant. See [the skill map](docs/skills.md) for optional specialist extensions and authority boundaries.

## Principles

Spec is the contract; Checklist is a living ledger; the skill chooses the next valuable change; independent review checks real benefit; archive preserves useful knowledge without loading every history file. A prior pass becomes recheck only when its evidence is affected. Task closure is not business acceptance.

**Default archive policy:** keep current state and original evidence up to date during work; consolidate superseded history once before creating/updating a user-requested outgoing handoff (or on an explicit archive request), not at every stage, turn, resume or context compaction. Receiving a handoff does not archive. The bundled [goal-driven-development skill](skills/goal-driven-development/SKILL.md#handoff-and-archive) handles this directly; an available session-handoff skill may perform the same step, without duplication. No hook installation is needed.

Projects that explicitly want additional stage-closure reminders may opt into [hooks](docs/hooks.md). Reminders do not change archive timing, and a trusted runtime is separate from script tests. No automatic acceptance, deletion, commits, push or deployment.

Run tests with `python3 -m unittest discover -s tests -v`.

## 项目看板

在已接入项目根目录执行 `delivery dashboard`。首次生成或刷新用 `delivery dashboard --refresh`，离线打开 `.delivery/dashboard/index.html`。仅共享 `.delivery/project.json`。常规搜索、上下文收集和文档扫描排除其余本机资料，仅按任务查指定索引或原件。
