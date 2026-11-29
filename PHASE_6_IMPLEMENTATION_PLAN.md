# PHASE 6 IMPLEMENTATION PLAN — epicRider

**Entry Gate evidence baseline:** `bec9911862470796354e3175486b36d1b9d4a75e` (historical gate/preflight evidence; not the implementation checkout)  
**Implementation source baseline:** `8283e19945fbd852742f42d6ae7618e829caab94` (canonical source/runtime baseline after publication of the Phase 6 governance pack)  
**Workspace-start HEAD:** exact canonical `main` SHA supplied by the owner/ChatGPT at execution handoff; it must descend from the implementation source baseline and contain only the approved governance-document delta recorded in the execution prompt  
**Gate:** `PHASE_6_ENTRY_GATE.md` — PASS WITH LIMITATIONS  
**Acceptance:** `PHASE_6_ACCEPTANCE.md`  
**Status:** Authorized to start after gate-pack verification; implementation not yet evidenced.

## Phase 6 information architecture — PROPOSED, owner approval required

**Approval status:** `PROPOSED — OWNER REVIEW REQUIRED`. This map is a candidate derived from the current repository route inventory and UXR-01. It is not approved by the agent. Phase 6 implementation must STOP before changing files until the owner explicitly approves this IA map. The 2026-11-24 Phase 6 authorization must not be treated as implicit approval of this map.

### Existing route inventory verified on canonical main `b96284e3de43c1991d64a699338c76672d07ee86`

- `/` — public Showcase; preserve unchanged.
- `/workspaces` — existing workspace list/selector; preserve.
- `/workspaces/[workspaceId]` — currently renders `WorkspaceDetail` with membership and invitation management. No separate Team route currently exists. Preserve its behavior and use it as the Phase 6 Team destination unless the owner approves a different route arrangement.
- `/invitations` — existing pending-invitation flow; preserve.
- `/account` — existing profile/session management; preserve and use for Profile navigation.
- No dedicated Home dashboard, Event, Asset, or Team route directory exists under `src/app/workspaces/[workspaceId]` at this baseline.

### Proposed workspace navigation map

| Navigation item | Proposed canonical destination | Phase 6 behavior |
|---|---|---|
| Home | `/workspaces/[workspaceId]/home` | New workspace-scoped dashboard using real authorized data only. |
| Event | `/workspaces/[workspaceId]/events` | New event list; create at `/events/new`; detail at `/events/[eventId]`. Every operation is workspace- and assignment-authorized server-side. |
| Asset | `/workspaces/[workspaceId]/assets` | Explicit Phase 8 unavailable state; no CRUD, fake counts, or mock data. |
| Team | Existing `/workspaces/[workspaceId]` | Preserve current `WorkspaceDetail`, membership and invitation behavior; label the navigation item Team. Do not assume a separate Team route already exists. |
| Profile | Existing `/account` | Reuse profile/session management; it remains global-user scope, not workspace-owned profile data. |

Workspace selection at `/workspaces` and Event context selection are separate controls. The Event indicator/switcher operates only among events the actor may access; it must revalidate assignment on the server. Do not conflate workspace context with event context.

The five core navigation labels remain identical across miniRider, maxRider and ISOrider. ISOrider may add a separate IMS navigation group only in its later authorized phases. hiRider remains a separate portal/capability, not a license tier or a workspace-core navigation item. Developer Portal and all commerce surfaces remain outside Phase 6.

**Explicit exclusions from this IA:** Tasks, chat, rundown, reports and notifications (Phase 10); Asset CRUD (Phase 8); stores, checkout and commerce (Phase 22); any new role or unresolved OD/ADR decision.

**Route safety:** These paths are proposed, not existing implementation evidence. Before implementation, compare them with the complete route tree and preserve all legacy behavior. If a path collision, routing convention conflict, or need to move/replace an existing route is discovered, stop and report; do not silently overwrite or break an existing route.

## Workstream 6-A — Isolated preflight and current-state confirmation

1. Confirm the workspace HEAD exactly matches the owner/ChatGPT-supplied workspace-start SHA. Verify that it descends from implementation source baseline `8283e19945fbd852742f42d6ae7618e829caab94`; the only permitted source-to-workspace-start changes are the four governance files explicitly allowlisted in `PHASE_6_ZAI_EXECUTION_PROMPT.md`, with their complete contents independently checked by the owner/ChatGPT before handoff. If any condition fails, stop and report the actual HEAD and diff.
2. Separately record Entry Gate evidence baseline `bec9911862470796354e3175486b36d1b9d4a75e`; do not use it as the implementation checkout.
3. Verify that the IA map section above has status `APPROVED BY OWNER` with explicit owner approval evidence recorded. If it is still PROPOSED, missing, or ambiguous, STOP before any Phase 6 file changes; Phase 6 authorization is not a substitute for IA approval.
4. Inspect the complete current route tree, schema, migration lock/provider, authorization guards, role presets, audit service, i18n dictionaries, workspace membership services and tests. Confirm the route inventory above still matches the workspace-start commit.
5. Confirm no Event/EventAssignment implementation has appeared since the implementation source baseline. If code has changed, re-run the scope and dependency review before continuing.
6. Create an isolated working copy/branch in the z.ai workspace. Do not write to GitHub, push, create a PR or merge.

**Exit:** preflight inventory, historical gate baseline, implementation source baseline and exact workspace-start SHA recorded; no unrelated changes.

## Workstream 6-B — Domain and persistence foundation

1. Implement workspace-owned Event and EventAssignment models from `DATA_MODEL_CONCEPT.md` §3.4 and UC-2002. Reject past start dates and end-before-start ranges; do not invent a workspace timezone.
2. Preserve `User != Membership != Role != Event Assignment`.
3. Enforce same-workspace relationships and duplicate assignment protection at the database layer where Prisma supports it, with service validation as a second layer.
4. Use only provisional Event `DRAFT` and assignment `ASSIGNED/REVOKED` subset. No other lifecycle transitions.
5. Create additive migration(s) only. Review generated SQL before applying. Use isolated test DB and `prisma migrate deploy`; never `db push`, `migrate reset`, `--accept-data-loss`, or edit historical migrations.
6. Do not choose production database (OD-01); current SQLite is development/test only.

**Exit:** schema validates/generates; migration applies to clean isolated DB and representative Phase 4/5 data; rollback/forward-recovery limitations documented.

## Workstream 6-C — Services, authorization and API

1. Add event/assignment domain services following existing workspace service conventions.
2. Add only exact permission strings already defined in `AUTHORIZATION_MODEL.md` §4.4; do not invent permission names.
3. Use existing owner/member roles only. Mark the minimum binding PROPOSED; no event-manager/custom roles.
4. Owner may create/read workspace events and manage assignments. Non-owner member may read only assigned events. Every event read re-checks active membership + assignment server-side.
5. Workspace context must come from route path and trusted DB lookups. Cross-workspace IDs fail closed.
6. Use RFC 9457-style `toProblemResponse`, safe 401/403/404 behavior, and `logAudit`. Audit create/assignment/revoke and denied attempts.
7. Address D-2 idempotency for resource creation explicitly. Do not invent TTL/retention or a new global framework. If no safe implementation can meet the proposed contract without a new owner decision, block only the affected mutation and record the exact reason.
8. Do not add event lifecycle transitions, schedule conflict rules, offline sync or commercial logic.

**Exit:** HTTP/integration tests prove access matrix, tenant isolation, replay behavior or a truthful blocker, and audit trail.

## Workstream 6-D — Workspace Home, Event UI and core navigation

1. Keep public root `/` Showcase intact. Build workspace Home at the owner-approved destination in the IA map.
2. Implement Home/Event/Asset/Team/Profile navigation exactly as approved in the IA map. Current verified route inventory: `/workspaces`, `/workspaces/[workspaceId]` (membership/invitation `WorkspaceDetail`), `/invitations`, and `/account`; do not assume a dedicated Team route exists. Preserve all current membership/invitation and account/session behavior and legacy URLs.
3. Asset page is an explicit Phase 8 unavailable state at the owner-approved destination, not fake CRUD or sample data.
4. Event list/create/detail screens use server-authorized data. Member sees only assigned events; owner sees the workspace event list.
5. Show current event context and a safe switcher for multi-assigned members. Switching revalidates on the server.
6. Dashboard shows only actual event/membership data. Do not fabricate tasks/assets. Do not invent quota numbers. License summary only if a safe permissioned data path exists.
7. Complete loading/empty/error/retry/success/permission-denied/stale states as applicable. Do not claim offline support.
8. ID default + EN parity; responsive desktop/tablet/mobile web; accessibility checks and task-based usability evidence reported honestly.

**Exit:** UI tests and manual task walkthroughs; screenshots at target breakpoints; no dead controls or misleading metrics.

## Workstream 6-E — Regression and quality gates

Run and record exact exit codes for:

```bash
bun install --frozen-lockfile
bun run lint
bun run typecheck
bun run test
bunx prisma validate
bunx prisma generate
# Apply reviewed migrations only to isolated test DB:
bunx prisma migrate deploy
bun run build
```

Also run targeted integration tests for:
- owner creates and reads workspace events;
- member with assignment reads event;
- member without assignment is denied;
- cross-workspace event/assignment/member IDs are denied;
- suspended/removed/left member loses access immediately;
- owner assigns and revokes membership assignment;
- revoked assignment no longer grants access;
- multi-assignment context switch cannot expose previous/other event;
- duplicate assignment is prevented;
- audit records success and denial without secrets;
- Phase 4 and Phase 5 regression suite remains green.

**Exit:** all in-scope gates pass, or every failure is reported as BLOCKED/FAIL with exact logs; no green-by-assumption.

## Workstream 6-F — Candidate packaging and handoff

1. Update `PHASE_6_TRACEABILITY.md` with actual file/test/evidence references.
2. Produce `PHASE_6_REPORT.md` and update `PHASE_6_ACCEPTANCE.md` with PASS/FAIL/BLOCKED/NOT TESTED per criterion.
3. Update `ROADMAP.md`, `PHASE_STATUS.md`, and `HANDOFF.md` consistently; do not mark Phase 6 DONE prematurely.
4. Package only source, migrations, tests and required governance evidence. Exclude `.env`, local databases, secrets, personal data, node_modules, .next, logs and caches.
5. Produce ZIP + manifest + SHA-256 sidecar and verify archive CRC and all manifest checksums.
6. Return the candidate and evidence to ChatGPT for independent audit and GitHub PR workflow. z.ai must not commit/push/open PR/merge.

## Global stop rules

- No force push, history rewrite, branch/tag deletion, destructive reset or destructive migration.
- No changes to Phase 4/5 behavior except additive integration required by this phase and covered by regression tests.
- No edits to existing ADR/OD statuses without owner decision.
- No new ADR/OD/REQ ID invention.
- If a decision-dependent sub-scope is blocked, document it and continue only independent work.
