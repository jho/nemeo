---
schemaVersion: 1
ratifiedBy:
ratifiedOn:
---

Budgeting implementation constitution
=====================================

This model follows the repository constitution in `docs/event-model/constitution.md` and the
architecture decisions it indexes. These are the implementation defaults for Budgeting slices.

Stack and architecture
----------------------

- Use strict TypeScript on Node.js with Fastify, PostgreSQL, and the repository's event-storage,
  projection, automation, and MCP ports.
- Implement slices under `src/features/budgeting/<slice>/`; keep transport in `src/interfaces/`
  and replaceable adapters in `src/infrastructure/`.
- Preserve Event Model slice boundaries. Automations inspect projections or jobs, issue commands,
  and never mutate domain state directly.
- Treat generated Event Model contracts and OpenAPI outputs as read-only; regenerate from source.

Testing and operations
----------------------

- Prefer integration tests for budget calculations, persistence, projections, and automation;
  use unit tests for focused algorithms; reserve end-to-end tests for critical paths.
- Do not log unnecessary personal or financial data.
- **Test command:** `npm run test:unit && npm run test:integration`

Review and merge
----------------

- A slice PR implements the reviewed, ratified slice and is its lifecycle boundary.
- Validation, contract drift, missing invariant coverage, or unresolved model questions block merge.
- At merge, record implementation with `em slice mark-implemented <model>.em <slice-key> <pr-url>`.
- **Agent models:** implementer=sonnet, validator=sonnet, reviewer=sonnet, critic=opus
