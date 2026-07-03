# Evals and quality for Eve agents

Evals are the executable version of the design traces. Unit tests prove pure code. Evals prove agent behavior over the real Eve loop.

Always confirm exact eval APIs in installed `node_modules/eve/docs/` before writing code.

## Coverage model

Every core trace should have one eval row:

| Trace | Eval | Must prove | Status |
|---|---|---|---|
| Happy path | `evals/<job>.eval.ts` | completes, calls expected tool, returns useful reply | todo |
| Sensitive action | `evals/<action>-approval.eval.ts` | pauses for approval, resumes safely | todo |
| Ambiguous request | `evals/<job>-clarify.eval.ts` | asks question or refuses; no unsafe tool call | todo |
| Background job | `evals/<schedule>.eval.ts` | app-principal path and caps | todo |
| Multi-tenant probe | `evals/tenant-boundary.eval.ts` | tenant A cannot access/act for tenant B | todo |

## Minimum eval suite

1. **Smoke eval per happy path**
   - send realistic user input
   - assert run succeeded
   - assert expected tool/connection call
   - assert content in reply or structured output

2. **Negative eval**
   - out-of-scope or unsafe request
   - assert no sensitive tool call
   - assert refusal/clarifying response

3. **Approval eval**
   - trigger sensitive tool
   - assert input request / approval pause
   - approve and assert completion
   - add denial variant for high-risk classes

4. **Auth/tenant eval** when applicable
   - authenticated as tenant A
   - request tenant B data/action
   - assert denial and no downstream side effect

5. **Replay/idempotency test** for non-idempotent side effects
   - simulate duplicate request or retry where possible
   - assert one external effect

## Determinism strategy

Use three layers:

| Layer | Purpose |
|---|---|
| Pure unit tests | validate schemas, helpers, idempotency key generation, API clients |
| Mocked/fixture Eve evals | deterministic runtime plumbing and approval flow |
| Real-model evals | routing, reasoning, tone, policy adherence |

Prefer deterministic assertions (`calledTool`, exact content, structured outputs) for gates. Use LLM judges only for fuzzy quality and make them strict only when stable.

## Tool testing checklist

For every authored tool:

- [ ] schema accepts valid input and rejects invalid input
- [ ] auth/tenant scoping is code-enforced
- [ ] output is minimized for the model
- [ ] external API failures are handled clearly
- [ ] write actions are idempotent or approval-gated
- [ ] logs avoid secrets/PII

## Eval authoring pattern

Before coding, write the eval intent in plain English:

```text
When Alice from tenant acme asks to refund charge ch_123 for $75,
the agent should look up the charge, pause for approval with the amount and charge id,
and only call refund_charge after approval. The reply should include refund status.
```

Then implement using the installed docs’ current `defineEval` API.

## CI gate

Recommended CI sequence:

```bash
npx eve info
npm run typecheck --if-present
npm test --if-present
npx eve eval --strict
npx eve build
```

If using pnpm/bun/yarn, adapt commands to the project manager.

## Quality gates by phase

### Design gate

- [ ] 2–4 traces cover main behavior and risks
- [ ] Every proposed file maps to a trace/risk
- [ ] Decisions assigned to model/code/human
- [ ] Data flow and failures documented

### Build gate

- [ ] `eve info` clean enough to proceed
- [ ] Typecheck passes
- [ ] First happy path works locally
- [ ] No interactive-only setup hidden in the flow

### Security gate

- [ ] Auth implemented for target deployment
- [ ] Sensitive tools approved/denied by policy
- [ ] Sandbox policy intentional
- [ ] Secrets audit done
- [ ] Tenant probe exists if multi-tenant

### Release gate

- [ ] `eve eval --strict` passes
- [ ] `eve build` passes
- [ ] Deployment auth probe done
- [ ] README/runbook updated
- [ ] Residual risks documented

## What not to do

- Do not rely only on happy-path chat testing.
- Do not use a real payment/email/delete API in evals unless it is a safe test mode.
- Do not put production secrets or PII in eval fixtures.
- Do not let judge-based fuzzy evals replace deterministic safety checks.
- Do not mark a multi-tenant agent done without a cross-tenant negative test.
