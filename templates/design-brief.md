# Eve Agent Design Brief

> Created with Pi skill `eve-agent-architect`.

## 1. Agent spec

**Mission:**

**Primary users:**

**Surfaces:**

**Integrations:**

**Identity / tenancy:**

**Sensitive actions / data:**

**Hosting target:**

**Acceptance bar:**

**Assumptions:**

- 

## 2. Eve version and docs read

**Eve version:**

**Docs read:**

- `node_modules/eve/docs/README.md`
- 

## 3. Scenario traces

### Trace A — Happy path

1. **Inbound:**
2. **Auth/tenant:**
3. **Agent context:**
4. **Actions:**
   - `tool_or_connection_name` input: `{}` → output: `{}`
5. **Decision points:**
6. **Approval/clarification:**
7. **Failure/retry behavior:**
8. **Final response:**

### Trace B — Sensitive action path

1. **Inbound:**
2. **Auth/tenant:**
3. **Agent context:**
4. **Actions:**
5. **Decision points:**
6. **Approval/clarification:**
7. **Failure/retry behavior:**
8. **Final response:**

### Trace C — Ambiguous or unsafe path

1. **Inbound:**
2. **Auth/tenant:**
3. **Agent context:**
4. **Actions:**
5. **Decision points:**
6. **Approval/clarification/refusal:**
7. **Final response:**

## 4. Tool and connection contracts

| Name | Surface | Purpose | Input | Output to model | Side effect | Auth/tenant check | Approval | Idempotency | Trace |
|---|---|---|---|---|---|---|---|---|---|
| | tool/connection | | | | read-only/reversible/irreversible | | never/once/always/policy | | |

## 5. Decision ownership

| Decision | Owner | Enforcement |
|---|---|---|
| | model/code/human | instructions/tool validation/approval/question |

## 6. Data flow

| Data | Source | Enters model? | Enters sandbox? | Leaves system? | Redaction/minimization |
|---|---|---:|---:|---:|---|
| | | yes/no | yes/no | yes/no | |

**Never expose to model/sandbox:**

- 

## 7. Failure modes

| Failure | Expected behavior | Test/eval |
|---|---|---|
| Tool/API error | | |
| Replay/duplicate side effect | | |
| Prompt injection in retrieved content | | |
| Out-of-scope request | | |
| Cost/runaway session | | |
| Cross-tenant request | | |

## 8. Eve architecture plan

```text
agent/
  instructions.md
  agent.ts
  tools/
  connections/
  channels/
  schedules/
  skills/
  subagents/
  sandbox/
evals/
```

## 9. Traceability matrix

| File | Trace/risk | Why it exists | Verification |
|---|---|---|---|
| | | | |

## 10. Eval plan

| Eval | Trace | Assertions | Status |
|---|---|---|---|
| | | succeeded, calledTool, content/approval/denial | todo |

## 11. Security review summary

- Route auth:
- Approvals:
- Sandbox egress:
- Built-in tools disabled/wrapped:
- Secrets handling:
- Tenant isolation:
- Cost limits:
- Residual risks:

## 12. Runbook

**Local dev:**

```bash
npx eve info
npx eve dev --no-ui
```

**Evals:**

```bash
npx eve eval --strict
```

**Build/deploy:**

```bash
npx eve build
# npx eve deploy
```

**Required environment variables:**

- 
