# AGENTS.md

## Downstream scope: keep the fork small (2026-12-05)

For personal downstream work, use the upstream application as-is first.
Only implement explicitly requested, demonstrated workflow blockers. A
manual ticker or CSV handoff between applications is a valid solution.

Prefer configuration and existing extension points; keep patches narrow,
easy to review, and easy to drop when upstream provides the capability.
Do not start platform migrations, broad integrations, new provider stacks,
feature-parity projects, generalized adapters, unsolicited refactors, or
roadmap work. Do not fork another subsystem simply to unify the UI.

Before editing, identify the concrete user-visible gap, the simpler
alternative, and the minimum acceptance check. If the task grows beyond
that slice, stop and report alternatives rather than expanding it.
Finish when the requested workflow works. Retain all upstream safety,
data correctness, licensing, security, and relevant verification rules.
Do not send downstream-only policy upstream.

Use native charts, drawings, scripts, alerts and replay before adding features. No custom scanner framework or new feed infrastructure by default.
