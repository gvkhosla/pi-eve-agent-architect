# pi-eve-agent-architect

A Pi skill for designing, building, securing, evaluating, and shipping production-grade agents with [Vercel Eve](https://eve.dev).

It is inspired by `scottschindler/eve-agent-design`, but adapted for Pi’s terminal coding workflow and made stricter about filesystem inspection, design artifacts, traceability, security, and eval gates.

## What it does

1. **Detects the starting point** — inspects the current project before asking questions: existing Eve install, `agent/` files, package manager, docs, evals, and repo shape.
2. **Interviews once** — clarifies the agent’s job, users, surfaces, integrations, identity, risk, cadence, runtime needs, hosting, and acceptance bar.
3. **Designs behavior first** — traces real scenarios end to end before choosing Eve features, including tool calls, auth context, approval pauses, retries, and final responses.
4. **Maps design to Eve surfaces** — tools, skills, connections, channels, schedules, subagents, sandbox, state, hooks, auth, approvals, and evals.
5. **Builds incrementally in Pi** — uses Pi’s `read`, `bash`, `edit`, and `write` workflow; verifies with `eve info`, typecheck/tests, evals, and build.
6. **Hardens for production** — route auth, tenant isolation, data minimization, sandbox egress, built-in tool audit, idempotency, cost controls, and secrets hygiene.
7. **Ships with evals** — every scenario trace becomes an eval; includes negative, approval/resume, and multi-tenant probes where relevant.

## Install

### Pi global skill install

```bash
git clone https://github.com/YOUR_USERNAME/pi-eve-agent-architect.git ~/.pi/agent/skills/eve-agent-architect
```

Then restart Pi or run:

```text
/reload
```

### Pi package install

After publishing this repo, you can install it with:

```bash
pi install git:https://github.com/YOUR_USERNAME/pi-eve-agent-architect
```

For project-local install:

```bash
pi install -l git:https://github.com/YOUR_USERNAME/pi-eve-agent-architect
```

### Direct session use

```bash
pi --skill ./SKILL.md
```

## Usage

Inside Pi:

```text
/skill:eve-agent-architect build an Eve agent that triages GitHub issues and drafts Linear tickets
```

Or simply ask for Eve agent work; Pi should auto-load the skill when the request matches.

## Files

- `SKILL.md` — main Pi skill workflow
- `references/pi-eve-workflow.md` — Pi-specific execution loop and Eve commands
- `references/eve-surface-map.md` — decision guide for Eve tools, skills, channels, schedules, subagents, sandbox, state, hooks, and connections
- `references/security-and-trust.md` — auth, approvals, tenancy, sandbox, secrets, data minimization, idempotency, and cost gates
- `references/evals-and-quality.md` — eval coverage, deterministic tests, CI, and release gates
- `templates/design-brief.md` — project artifact template for `docs/eve-agent-design.md`

## Design principles

- Inspect the filesystem before interviewing the user.
- Write scenario traces before writing Eve files.
- Every file must earn its place via a trace or safety requirement.
- Prefer connections over custom API wrappers when MCP/OpenAPI exists.
- Prefer skills over subagents unless identity/tool separation is needed.
- Put correctness and safety in code or human approval, not model judgment.
- Never write Eve APIs from memory; read installed `node_modules/eve/docs` first.
- No production claim without auth, approvals, sandbox review, evals, and build verification.

## Compatibility

- Pi coding agent skills format
- Eve beta projects
- Node/Eve requirements depend on the installed Eve version

## License

MIT
