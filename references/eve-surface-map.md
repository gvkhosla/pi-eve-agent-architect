# Eve surface map

Use this as a design-time map. Verify exact APIs in `node_modules/eve/docs/` before implementation.

## Core project shape

```text
project/
├── package.json
├── agent/
│   ├── instructions.md
│   ├── agent.ts
│   ├── tools/
│   ├── connections/
│   ├── skills/
│   ├── channels/
│   ├── schedules/
│   ├── subagents/
│   ├── sandbox/
│   ├── hooks/
│   └── lib/
└── evals/
    ├── evals.config.ts
    └── *.eval.ts
```

Names are filesystem-derived. Prefer simple, few-file agents first.

## Choosing surfaces

| Requirement | Use | Avoid |
|---|---|---|
| Always-on policy/persona/scope | `agent/instructions.md` | giant procedural prompts |
| Model/runtime config, limits | `agent/agent.ts` | defaults for production cost exposure |
| Trusted typed action | `agent/tools/<snake_case>.ts` | freeform shell for privileged ops |
| Existing external API with MCP/OpenAPI | `agent/connections/<name>.ts` | hand-rolled wrappers unless needed |
| Occasional procedure/runbook | `agent/skills/<name>.md` | always-on instructions |
| User-facing surface | `agent/channels/<surface>.ts` | unauthenticated generic webhook |
| Recurring background work | `agent/schedules/<name>.ts` or `.md` | model remembering to run later |
| Separate specialist identity/tool set | `agent/subagents/<id>/` | subagents for simple procedures |
| Run code or manipulate files | sandbox + built-in tools | leaking secrets into sandbox |
| Durable per-session memory | `defineState` | cross-session DB needs |
| Audit, metrics, mirroring | `agent/hooks/<name>.ts` | hooks that mutate behavior |
| Per-tenant/user variation | dynamic capabilities/auth-scoped code | model-only tenancy rules |

## Instructions

Keep short and operational:

- identity and mission
- scope and explicit refusals
- decision rules: when to ask, act, escalate, or refuse
- safety rules and approval expectations
- tone/channel behavior only if important

Do not put API credentials, tenant-specific secrets, long runbooks, or examples that bloat every turn.

## Tools

Use tools for code you control and can validate.

Design each tool contract before coding:

| Field | Questions |
|---|---|
| Name | snake_case, model-facing, action-specific |
| Description | When should the model call it? When should it not? |
| Input schema | What is validated in schema vs inside code? |
| Output | What is full output vs minimized model output? |
| Side effect class | read-only, reversible write, irreversible/sensitive |
| Auth/tenancy | How does code scope to `ctx.session.auth`? |
| Idempotency | What key prevents duplicate effects on replay/retry? |
| Approval | never, once, always, or policy? |

Tools run in trusted app runtime. Keep secrets there. Return only model-needed data.

## Connections

Prefer a connection when an external system already has MCP or OpenAPI support.

Decide auth model up front:

- app-scoped shared credential from env/secret manager
- per-user OAuth/Connect
- per-tenant token resolved from verified session auth

Connection tool discovery can broaden what the model can call, so gate broad connections with approval or narrow permissions.

## Skills

Use Eve skills for procedural knowledge that is only sometimes needed:

- escalation playbook
- research protocol
- refund policy explanation
- code review checklist
- domain-specific decision guide

A skill adds context; it does not add trusted execution. If it must touch an API or database, it also needs a tool/connection.

## Channels

Channels are inbound trust boundaries. For each channel define:

- how raw requests are authenticated/verified
- how identity and tenant are derived
- how approvals/questions are rendered
- how model/user-controlled text is escaped
- how continuation tokens are managed

For custom channels, never trust identity from the body unless the body is signed and verified.

## Schedules

Use schedules for recurring app-principal work. Keep schedule logic thin:

- compute the prompt/input
- attach app auth
- call the agent/channel
- let eval-covered tools do the real work

Schedules should not rely on a human approval flow unless the docs confirm that mode can park/resume as needed.

## Subagents

Use declared subagents only when they need a distinct prompt, narrower tools, separate skills, or structured output. Prefer skills for “same agent, extra instructions.”

Subagents are not security boundaries. Sensitive tools still need approval and code-level checks wherever callable.

## Sandbox

Sandbox is for untrusted/model-driven code/file work. Customize only when needed for:

- seed files
- setup/bootstrap
- backend choice
- network policy
- per-session setup

Default egress may be permissive. Production agents handling private data should set deny-all or allow-list policies and broker credentials rather than storing secrets in the sandbox.

## State and persistence

- Per-session temporary durable memory: Eve state.
- Cross-session, queryable, auditable data: real DB or external service.
- Files generated for the user: sandbox/workspace or app storage, depending on trust and persistence needs.

Do not use model memory or conversation history as the source of truth for business state.

## Hooks

Hooks are for observation: audit logs, metrics, event mirroring, traces. Do not use hooks to silently change model behavior. A failing hook should not become a hidden production footgun.

## Traceability matrix

Every file should map to at least one row:

| File | Trace step / risk | Why it exists | Done when |
|---|---|---|---|
| `agent/tools/lookup_order.ts` | Trace A step 2 | Scoped order read | eval calls tool and tenant probe passes |
| `agent/tools/refund_charge.ts` | Trace B step 5 | Irreversible payment action | approval + idempotency eval pass |
