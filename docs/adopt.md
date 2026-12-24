# Adopt an existing project (no automatic migration)

Use `python3 scaffold.py plan /path/to/project` for read-only document candidates. The owning development session must inspect its actual status, rules, current requirements, acceptance and pending edits. Do not run init against the existing worktree.

Copy the following prompt into that session, replacing the framework path:

> Read the framework at <framework>/skills/goal-driven-development/SKILL.md and follow its method for this project's confirmed goal. Use its linked goal-aligned-design and codebase-design only when applicable. If these skills already exist in the project or local installation, reconcile their versions and use the confirmed authority rather than overwriting or registering duplicate names. First read existing AGENTS, Spec, Checklist, current state, evidence and git status. Reuse authoritative files and existing IDs. Ask only missing material product/permission questions; if requirements are already confirmed, do not repeat the interview. At a safe stage boundary propose and implement the smallest non-conflicting adaptation: reference the skill, add living checklist state/recheck/priority/archival semantics, preserve current stage and every acceptance criterion. Keep real state and original evidence current; default to one archive at a requested outgoing handoff, or explicit archive request, unless an alternative timing has been agreed. Reconcile existing hook and archive rules without silently changing a confirmed project policy; never install a second archive trigger. Do not overwrite ongoing changes, restart validated work, alter product scope, increase acceptance budgets or introduce a new gate. Use independent review for the adaptation and prove no business state changed. Optional stage reminders require explicit project opt-in, local review and trust. Resume the existing work immediately. No new Git or deployment authorization.

For absent roles, create only the missing file with the agreed owner. Read historical records only when specifically needed. An existing project's current requirements are not extracted or sent to this repository.

## 已有项目的本地交付工具

按[接入指南](../delivery/GUIDE.md)核实项目入口。接入先确认工作区和现有规则，不把项目数据放回框架仓库。工具不改变现有阶段、审批和归档时机。按项目分别执行接手指令与空白会话“继续开发”两种验证，核实首个实际方案选择而非仅检查输出是否包含目标。
