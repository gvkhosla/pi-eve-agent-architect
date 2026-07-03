# Pi + Eve workflow

This reference adapts Eve agent work to Pi’s tool model and terminal workflow.

## Pi operating rules

- Use `read` for file contents. Use `bash` for discovery and commands (`find`, `rg`, `ls`, `npm`, `eve`).
- Use `edit` for precise changes. Each `oldText` must match exactly and uniquely. Merge nearby edits in one call.
- Use `write` for new files or complete rewrites.
- Prefer non-interactive commands. If a command opens a TUI, stop it and use its headless/non-interactive equivalent.
- Keep the user in the loop at phase boundaries: spec → traces → architecture → build → security/evals.
- If working in a repo, check current state before edits:

```bash
git status --short
find . -maxdepth 3 -name AGENTS.md -o -name CLAUDE.md -o -name package.json
```

## Discovery commands

Run from the intended project root:

```bash
pwd
find . -maxdepth 4 \( \
  -name package.json -o \
  -name pnpm-lock.yaml -o \
  -name package-lock.json -o \
  -name bun.lock -o \
  -name yarn.lock -o \
  -path './node_modules/eve/docs/README.md' -o \
  -path './agent/instructions.md' -o \
  -path './agent/agent.ts' -o \
  -path './evals/evals.config.ts' \
\) -print | sort
```

If Eve is installed:

```bash
npm ls eve --depth=0 || true
npx eve info || eve info
```

If not installed, inspect `package.json` and ask before scaffolding.

## Package manager choice

Use existing lockfiles:

| Lockfile | Command family |
|---|---|
| `pnpm-lock.yaml` | `pnpm ...` |
| `bun.lock` / `bun.lockb` | `bun ...` |
| `yarn.lock` | `yarn ...` |
| `package-lock.json` | `npm ...` |

If no lockfile, follow the scaffold’s default.

## Scaffold rules

- Existing app with `package.json`, no Eve: ask before `npx eve@latest init .` or `eve init .`.
- Empty/new folder: ask for name, then `npx eve@latest init <name>`.
- Existing `agent/`: do not overwrite. Inventory and extend.
- Eve may require a specific Node version. Check docs/scaffold output before debugging unrelated failures.

## Read docs before API work

After Eve exists:

1. Read `node_modules/eve/docs/README.md`.
2. Follow the docs’ recommended reading order for the surfaces you will touch.
3. If the docs link to a specific guide for tools/channels/sandbox/evals/auth, read that file before authoring that surface.
4. Record the Eve version in `docs/eve-agent-design.md`.

Never rely on a previous memory of Eve API signatures.

## Persistent artifacts to create

For non-trivial work, create these project docs:

```text
docs/eve-agent-design.md       # spec, traces, architecture, traceability matrix
docs/eve-security-review.md    # auth/approval/sandbox/data/cost checklist
docs/eve-eval-plan.md          # eval inventory and remaining gaps
```

These artifacts prevent future Pi sessions from rediscovering the design.

## Incremental build loop

1. Add or change one surface.
2. Run discovery/diagnostics.
3. Fix diagnostics before adding more.
4. Add/adjust evals for the behavior.
5. Run quality commands.

Suggested commands:

```bash
npx eve info || eve info
npm run typecheck --if-present
npm test --if-present
npx eve eval --strict || eve eval --strict
```

If `eve eval --strict` is too early because no evals exist, create the first smoke eval before proceeding beyond the first runnable trace.

## Debug order

1. `eve info` diagnostics
2. TypeScript/typecheck errors
3. Eve docs for the exact surface
4. Minimal reproduction with one tool/channel/eval
5. Only then broaden changes

Do not mask Eve build/discovery errors by piling on more files.

## Completion report format

End with:

- Files changed/created
- Eve version and docs read
- Verification commands and results
- Security gates satisfied / not yet satisfied
- Eval coverage added / missing
- Next step
