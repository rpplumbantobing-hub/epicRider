# PHASE 6 IMPLEMENTATION PLAN — epicRider

**Entry Gate evidence baseline:** `bec9911862470796354e3175486b36d1b9d4a75e` (historical gate/preflight evidence; not the implementation checkout)  
**Implementation source baseline:** `8283e19945fbd852742f42d6ae7618e829caab94` (canonical source/runtime baseline after publication of the Phase 6 governance pack)  
**Workspace-start HEAD:** exact canonical `main` SHA supplied by the owner/ChatGPT at execution handoff; it must descend from the implementation source baseline and contain only the approved governance-document delta recorded in the execution prompt  
**Gate:** `PHASE_6_ENTRY_GATE.md` — PASS WITH LIMITATIONS  
**Acceptance:** `PHASE_6_ACCEPTANCE.md`  
**Status:** Authorized to start after gate-pack verification; implementation not yet evidenced.

## Product and workspace information architecture — OWNER-APPROVED CONCEPTUAL MAP

**Approval status:** `APPROVED BY OWNER` — conceptual product/IA direction approved in the owner instruction in this ChatGPT conversation on **2026-11-30**. This approval covers the product taxonomy, Workspace-versus-Team distinction, core navigation principle, and separation of platform/channel surfaces described below. It does **not** approve specific URL paths, database schema changes, new roles, unresolved decisions, or expansion of Phase 6 scope.

### 1. Product taxonomy and hiRider boundary

epicRider has exactly **three license tiers**:

- **miniRider** — base license tier.
- **maxRider** — advanced license tier.
- **ISOrider** — IMS-oriented license tier.

This is a closed set. No other portal, store, extension, capability, or channel is a fourth tier.

**hiRider is a separate portal, not a license, license tier, or tier capability.** It has its own portal information architecture and is outside the epicRider Workspace tier-navigation hierarchy. Its purpose is to connect:

- Workspace owners/operators who need to recruit or find crew for their business and operational needs; and
- crew/users who want to offer, showcase, promote or market their services, skills, capabilities and experience.

The two sides must remain conceptually distinct: a Workspace recruitment opening/application is not the same thing as a crew/user service offering or profile. hiRider is not part of the epicRider three-tier selector or tier-specific core navigation. This is the approved interpretation of UXR-01's hiRider navigation reference: it requires a separate hiRider portal IA, not an additional area in the miniRider/maxRider/ISOrider Workspace navigation. Any accepted recruitment must not silently create Workspace access; Workspace Membership and later Event Assignment remain separately authorized concepts.

`taskRider` and `siteRider` remain extensions/capabilities, not license tiers. This IA clarification does not change their existing scope or authorize their implementation in Phase 6.

### 2. Workspace versus Team — separate organizational levels

A **Workspace** represents the business/operating organization using epicRider—for example, a rental or related service business. One Workspace may contain **multiple Teams**.

A **Team** is an organizational/operational unit within a Workspace. It is not the Workspace itself, and the Workspace must not be modeled or presented as if it were one single Team.

Therefore:

- Workspace selection and Workspace-level identity/context refer to the business organization.
- Team navigation and Team management refer to the internal teams that exist within that Workspace.
- Workspace-level membership/invitation management must not be silently relabeled as a complete Team-management experience.
- The existing `/workspaces/[workspaceId]` route is verified as a Workspace-level `WorkspaceDetail` surface currently handling membership and invitations. Preserve it and its behavior. It is **not automatically approved as the final Team destination**.
- The current Phase 6 scope does not approve or define a separate Team data model, team membership rules, Team-specific permissions, additional roles, or schema changes. Inspect the existing domain model and controlling documents before proposing those details; do not invent them during Phase 6. A Workspace remains the tenant root; do not assume that a Team aggregate/table already exists.

### 3. Core epicRider workspace navigation

The consistent core navigation across all three license tiers is:

**Home · Event · Asset · Team · Profile**

The labels and core navigation principle remain consistent across miniRider, maxRider and ISOrider. The capabilities exposed within each destination may vary by the active license tier, active extensions, authorization and implementation phase. Do not create three unrelated navigation architectures.

- **Home** — Workspace-scoped operational overview.
- **Event** — Workspace events and the actor-authorized event context.
- **Asset** — asset destination; Phase 6 must show only an honest unavailable state because Asset CRUD is Phase 8.
- **Team** — internal teams within the Workspace. Do not conflate Team with the Workspace entity or assume the current WorkspaceDetail page is already a complete Team experience. Phase 6 must not invent Team CRUD or a Team data model. If no genuine Team destination exists in the verified baseline, retain the Team navigation item but show an honest not-yet-available state (or stop and report if this cannot be done without inventing a route/domain contract); never redirect it to WorkspaceDetail.
- **Profile** — the signed-in user's profile/session surface; preserve its global-user scope.

ISOrider may add an IMS-specific navigation group when the relevant IMS capability and phase are authorized. This is an additive tier capability, not a replacement for the shared core navigation. Do not pull IMS implementation into Phase 6.

### 4. Separate platform and channel surfaces

The following are separate platform/channel surfaces, not items in the epicRider workspace core navigation:

1. **Public Website**
2. **Developer Portal (hanielberg.com)**
3. **License & Extension Shop**
4. **Public Store**
5. **Developer Equipment Store**

The **Developer Equipment Store** may be presented as an in-app store/channel within epicRider, but its store content and administration are centrally controlled through **Hanielberg IO at hanielberg.com**. Do not make each epicRider Workspace or each application instance the independent source of truth for the centrally managed store catalog/content. This is an architectural boundary statement, not authorization to implement Hanielberg IO integration or commerce in Phase 6.

The Public Store and License & Extension Shop remain distinct commerce surfaces under the existing product rules. Commerce/store implementation remains Phase 22; no checkout, payment, pricing, store administration, or commerce work is pulled into Phase 6.

### 5. Existing route inventory — evidence, not product approval

Verified on canonical main `b96284e3de43c1991d64a699338c76672d07ee86`:

- `/` — public Showcase; preserve unchanged.
- `/workspaces` — Workspace list/selector; preserve.
- `/workspaces/[workspaceId]` — Workspace-level `WorkspaceDetail` with membership and invitation management; preserve as Workspace surface, not presumed to be the final Team-management UX.
- `/invitations` — pending-invitation flow; preserve.
- `/account` — global-user profile/session management; preserve.
- No dedicated Home dashboard, Event, Asset, or Team route directory existed under `src/app/workspaces/[workspaceId]` at that baseline.

These are current-state observations, not a decision to pin future URL paths.

### 6. Phase 6 implementation slice and route safety

Phase 6 remains limited to the authorized Home/dashboard and Event foundation plus the five-item core navigation shell. Keep Workspace-level membership/invitation management on its existing Workspace surface. Do not use WorkspaceDetail as the Team destination. No Team CRUD, Team data model, or Team-specific authorization is authorized in Phase 6; if no genuine Team destination exists, use an honest not-yet-available state for the Team navigation item, or stop and report if a safe implementation would require an unapproved route/domain contract. Asset remains an honest Phase 8 unavailable state.

Specific URL paths are **engineering proposals only**, not owner-approved product architecture. Before implementation, inspect the complete route tree and existing navigation conventions, then propose the least disruptive route arrangement. Preserve all existing URLs and behavior. If a path collision, domain-model gap, or need to move/replace an existing route is discovered, stop and report it; do not silently overwrite or break an existing route.

hiRider is a separate portal; its recruitment/service-offer workflows are outside Phase 6. Team-model expansion, IMS modules, all store/commerce experiences and Hanielberg IO integration are also outside Phase 6 unless separately authorized by their governing phase/decision.
## Workstream 6-A — Isolated preflight and current-state confirmation

1. Confirm the workspace HEAD exactly matches the owner/ChatGPT-supplied workspace-start SHA. Verify that it descends from implementation source baseline `8283e19945fbd852742f42d6ae7618e829caab94`; the only permitted source-to-workspace-start changes are the six governance/requirement files explicitly allowlisted in `PHASE_6_ZAI_EXECUTION_PROMPT.md`, with their complete contents independently checked by the owner/ChatGPT before handoff. If any condition fails, stop and report the actual HEAD and diff.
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

1. Keep public root `/` Showcase intact. Build workspace Home at a route selected only after complete route-tree inspection; no concrete URL path is owner-approved by the conceptual IA.
2. Implement the shared Home/Event/Asset/Team/Profile navigation principle from the owner-approved conceptual IA. Determine concrete routes only after route-tree inspection; do not treat proposed URLs as owner decisions. Team means internal teams within the Workspace, not the Workspace itself. Current verified route inventory: `/workspaces`, `/workspaces/[workspaceId]` (Workspace-level membership/invitation `WorkspaceDetail`), `/invitations`, and `/account`; do not assume a dedicated Team route or complete Team-management UX exists. Preserve all current membership/invitation and account/session behavior and legacy URLs.
3. Asset navigation is an explicit Phase 8 unavailable state at a route selected after route-tree inspection; no concrete URL path is owner-approved. Do not add fake CRUD or sample data.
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
