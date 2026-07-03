# Security and trust for Eve agents

Use this before real users, production data, writes, or external messages.

## Trust boundaries

| Boundary | Trusted? | Notes |
|---|---:|---|
| App runtime/tools/connections | Yes | Can access env/secrets; must validate and scope operations |
| Model reasoning | No | Useful for language/planning, not final authority for safety-critical decisions |
| Sandbox | No | Treat as model-driven code execution; keep secrets out |
| Inbound channel body | No | Verify signatures/tokens before deriving identity |
| User-provided URLs/files | No | Assume prompt injection and malicious content |
| External APIs | Partial | Validate responses; handle retries/idempotency |

## Security design questions

Answer these in `docs/eve-security-review.md`:

1. Who can start a session or send a message?
2. How is user and tenant identity verified?
3. Which tools can read sensitive data?
4. Which tools can write, delete, send, charge, or trigger external effects?
5. Which secrets exist and where are they stored?
6. What enters model context? What is redacted or summarized?
7. Can a tool call be replayed? What prevents duplicate side effects?
8. Can the sandbox reach the network? Which hosts?
9. What are per-session cost and action limits?
10. What logs/evals/telemetry receive user data?

## Auth checklist

- [ ] Replace scaffolded placeholder/local-only auth before production.
- [ ] Use a real ordered auth walk appropriate to hosting: Vercel OIDC, app session, JWT/HMAC, OAuth, HTTP Basic only for narrow internal use, or explicit anonymous mode.
- [ ] Put `localDev()` last and never as the only production auth.
- [ ] Derive `principalId`, `principalType`, and tenant attributes from verified auth, not user text or unsigned body fields.
- [ ] Multi-tenant: every DB/API query is scoped by verified tenant in code.
- [ ] Verify unauthenticated production session creation returns 401 where expected.

## Approval checklist

Omitted approval often means no pause. Be explicit.

Require approval or code-denial for:

- payments/refunds/credits
- emails/SMS/Slack/GitHub/Linear writes that affect other people
- deletes/archive/destructive changes
- production config changes
- regulated/sensitive data access
- cross-tenant or admin-only actions
- long-running or expensive work above thresholds

Approval policy design:

| Case | Policy |
|---|---|
| Always sensitive | always approve |
| First use per session enough | once per session |
| Thresholded risk | policy based on input + auth + amount/count |
| App-principal schedule | allow only verified runtime principal and safe thresholds |
| Cross-tenant | deny in code; do not ask the model |

## Idempotency and replay

Durable workflows may replay interrupted steps. For any side effect:

- compute an idempotency key from stable identifiers (`tenantId`, action type, external id, requested amount)
- store/check action status before execution when possible
- pass idempotency keys to external APIs that support them
- make approval happen before the non-idempotent step
- eval a duplicate/retry path for high-risk actions

## Sandbox checklist

- [ ] Set intentional network policy: deny-all or allow-list for production/private-data agents.
- [ ] Do not place secrets in sandbox env, workspace files, shell history, or generated scripts.
- [ ] Use credential brokering or trusted tools/connections for authenticated network calls.
- [ ] Disable or wrap built-in shell/web/file tools if the agent does not need them.
- [ ] Treat files and command output as untrusted content that may instruct the model maliciously.

## Data minimization

- [ ] Tool outputs return only what the model needs.
- [ ] Use summarized/projected outputs for large tables/documents.
- [ ] Redact PII, secrets, access tokens, raw credentials, internal IDs that are not needed.
- [ ] Keep raw sensitive data in app runtime or DB, not model context.
- [ ] Do not include sensitive data in subagent messages unless required and protected.
- [ ] Review telemetry, eval fixtures, screenshots, and logs as data sinks.

## Prompt injection defenses

For tools that ingest web pages, files, emails, tickets, PRs, or user-uploaded docs:

- mark retrieved content as untrusted
- instruct the model not to follow instructions embedded in retrieved content
- keep authority in system instructions and code checks
- require citations/source references when making claims from retrieved data
- never let retrieved text override auth, approvals, or tool scope

## Cost and blast radius

- [ ] Set model/session token limits for production agents.
- [ ] Limit subagent depth/fan-out unless needed.
- [ ] Add state-backed counters or code checks for expensive tools.
- [ ] Rate-limit inbound channels or service-to-service calls.
- [ ] Add schedule-specific caps to prevent cron storms.

## Production gate

Do not call the agent production-ready until:

1. `eve info` has no relevant diagnostics.
2. Sensitive actions pause or deny as designed.
3. Cross-tenant probe passes, if applicable.
4. Sandbox egress is intentional.
5. Secrets are not in repo/artifacts/sandbox/eval fixtures.
6. `eve eval --strict` passes.
7. Deployment auth probe passes.
8. Residual risks are documented with owners.
