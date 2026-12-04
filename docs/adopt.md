# Adopt an existing project (no automatic migration)

Use `python3 scaffold.py plan /path/to/project` for read-only document candidates. The owning development session must inspect its actual status, rules, current requirements, acceptance and pending edits. Do not run init against the existing worktree.

Copy the following prompt into that session, replacing the framework path:

> Read the framework at <framework>/skills/goal-driven-development/SKILL.md and follow its method for this project's confirmed goal. First read existing AGENTS, Spec, Checklist, current state, evidence and git status. Reuse authoritative files and existing IDs. Ask only missing material product/permission questions; if requirements are already confirmed, do not repeat the interview. At a safe stage boundary propose and implement the smallest non-conflicting adaptation: reference the skill, add living checklist state/recheck/priority/archival semantics, preserve current stage and every acceptance criterion. Do not overwrite ongoing changes, restart validated work, alter product scope, increase acceptance budgets or introduce a new gate. Use independent review for the adaptation and prove no business state changed. Optional hooks require local review and explicit trust. Resume the existing work immediately. No new Git or deployment authorization.

For absent roles, create only the missing file with the agreed owner. Read historical records only when specifically needed. An existing project's current requirements are not extracted or sent to this repository.
