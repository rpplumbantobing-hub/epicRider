# Z.AI EXECUTION PROMPT — PHASE 6
## Home/dashboard & event foundation — epicRider

You are implementing Phase 6 of epicRider in the existing z.ai workspace. The owner has explicitly authorized Phase 6 after the Entry Gate and Acceptance Pack were prepared and verified.

### Canonical baselines — mandatory distinction

There are two different baselines. Do not conflate them:

**A. Entry Gate evidence baseline (historical; immutable evidence reference)**
- Repository: `rpplumbantobing-hub/epicRider`
- Canonical branch at gate verification: `main`
- Entry Gate evidence commit: `bec9911862470796354e3175486b36d1b9d4a75e`
- This is the historical source baseline against which the Entry Gate findings and owner authorization were recorded. Keep it as evidence; do not rewrite the Entry Gate or pretend the later documents existed at this commit.

**B. Phase 6 implementation source baseline and permitted governance revision**
- Canonical source baseline: `8283e19945fbd852742f42d6ae7618e829caab94`.
- This is the immutable repository source baseline on which the Phase 6 governance pack was published. The Phase 6 implementation must preserve its Phase 4/5 behavior and begin from this source state.
- The approved governance-only correction to this execution prompt is identified by the stable in-file revision marker `PHASE6-PROMPT-IA-CLARIFIED-R4-20261130`. This prompt revision may be present in the workspace even though it was committed after the source baseline.
- The actual implementation workspace must be created from the canonical `main` HEAD explicitly supplied by the owner/ChatGPT at handoff. Record that exact workspace-start SHA; do not assume it will remain `8283e19`.
- The workspace-start commit must descend from the source baseline. Comparing the source baseline to workspace-start, the only permitted changed paths are `PHASE_6_ZAI_EXECUTION_PROMPT.md`, `PHASE_6_IMPLEMENTATION_PLAN.md`, `PHASE_6_TRACEABILITY.md`, `PHASE_6_ACCEPTANCE.md`, `UX_REQUIREMENTS.md`, and `REQUIREMENTS.md`. The execution prompt must contain the exact approved in-file revision marker above. Any other changed path, unexpected commit, or missing/different marker is a STOP condition. Before handoff, the owner/ChatGPT must independently compare the complete contents of all six files with the reviewed PR versions; the exact workspace-start SHA then pins the complete workspace tree. Do not silently rebase, reset, clean, checkout over, overwrite or otherwise mutate the workspace to force compliance.
- The four commits from the Entry Gate evidence baseline to the source baseline contain publication of the Phase 6 governance pack and related documentation updates. The Phase 6 files listed below therefore must be read from the workspace-start commit, not from `bec9911`.

**Required Phase 6 documents at the workspace-start commit**
- Entry gate: `PHASE_6_ENTRY_GATE.md`
- Acceptance: `PHASE_6_ACCEPTANCE.md`
- Plan: `PHASE_6_IMPLEMENTATION_PLAN.md`
- Traceability: `PHASE_6_TRACEABILITY.md`
- Execution prompt: `PHASE_6_ZAI_EXECUTION_PROMPT.md`
- Requirements: `REQUIREMENTS.md`, `UX_REQUIREMENTS.md`
- Governing rules: `AGENTS.md`, `MASTER_CONTROL.md`, `ROADMAP.md`, `PHASE_STATUS.md`, `HANDOFF.md`

**Owner-approved conceptual IA — mandatory boundary**
- The owner approved the conceptual product/workspace IA in the ChatGPT conversation dated **2026-11-30**. Approval evidence and the complete boundary are recorded in the `Product and workspace information architecture — OWNER-APPROVED CONCEPTUAL MAP` section of `PHASE_6_IMPLEMENTATION_PLAN.md`.
- The approved model has exactly three license tiers: `miniRider`, `maxRider`, and `ISOrider`. `hiRider` is a separate recruitment/service-offering portal, not a license tier or a tier capability. `taskRider` and `siteRider` remain extensions/capabilities, not tiers.
- A Workspace represents the business/operating organization and may contain multiple Teams. A Team is an internal unit within a Workspace. Do not conflate Workspace with Team or treat the existing Workspace-level membership/invitation page as proven full Team-management UX. Phase 6 does not authorize a Team data model, Team CRUD, or Team-specific permissions.
- Shared epicRider Workspace core navigation is Home/Event/Asset/Team/Profile across all three tiers. Tier/extension/permission/phase rules may gate capabilities. ISOrider IMS navigation is additive only in its authorized phases. hiRider has a separate portal IA and is not part of this tier navigation.
- Public Website, Developer Portal (hanielberg.com), License & Extension Shop, Public Store and Developer Equipment Store are separate platform/channel surfaces, not workspace core navigation. Developer Equipment Store content/control is centralized through Hanielberg IO; no such integration or commerce work is authorized in Phase 6.
- The owner approved the conceptual IA, **not concrete URL paths, schema changes, new roles, unresolved decisions, or Phase 6 scope expansion**. Treat URL choices as engineering proposals after route-tree inspection.
- If this approval evidence or the approved conceptual map is missing, contradictory, or altered, STOP before implementation and report the discrepancy. The 2026-11-24 Phase 6 authorization does not authorize work outside its bounded scope.
- Preserve the verified route inventory in the plan. Do not assume dedicated Team, Home, Event or Asset routes already exist; inspect the exact workspace-start route tree and preserve legacy behavior.

First verify all workspace baselines and the working tree:
1. The workspace HEAD must exactly equal the owner/ChatGPT-supplied workspace-start SHA recorded at handoff.
2. That commit must descend from source baseline `8283e19945fbd852742f42d6ae7618e829caab94`.
3. The diff from source baseline to workspace-start must contain only these six paths: `PHASE_6_ZAI_EXECUTION_PROMPT.md`, `PHASE_6_IMPLEMENTATION_PLAN.md`, `PHASE_6_TRACEABILITY.md`, `PHASE_6_ACCEPTANCE.md`, `UX_REQUIREMENTS.md`, and `REQUIREMENTS.md`; the execution prompt must contain marker `PHASE6-PROMPT-IA-CLARIFIED-R4-20261130`. The owner/ChatGPT must verify all six complete file contents against the reviewed PR before handoff.
4. The working tree must be clean.
5. All required Phase 6 documents and `AGENTS.md` must be present at workspace-start.

If any condition is not met, STOP and report the actual HEAD, branch, working-tree status, ancestry result, changed paths and prompt blob. Do not silently rebase, reset, clean, checkout over, overwrite or otherwise mutate the workspace to force compliance. The source baseline `8283e19` remains the code baseline; these six explicitly allowlisted Phase 6 governance/requirement files are the only permitted governance-only delta; the owner-supplied workspace-start SHA identifies the exact checkout used.

The Entry Gate's historical baseline remains `bec9911`. This baseline clarification is a documentation correction only: it does not reopen or re-run owner authorization, change the approved Phase 6 scope, change acceptance criteria, ratify an ADR, or close an OD.

### Absolute operating rules

1. Work only in an isolated workspace/worktree. **Do not write to GitHub**: no commit, push, branch creation, PR, merge, tag or release. ChatGPT handles GitHub operations after independent audit.
2. Do not force-push, rewrite history, delete branches/tags, reset shared work, or use destructive migration commands.
3. Never run `prisma db push`, `prisma migrate reset`, `--accept-data-loss`, or modify historical migration files. Review new additive SQL and apply only to isolated test databases using `prisma migrate deploy`.
4. Do not edit/ratify ADRs or ODs; do not invent REQ/ADR/OD IDs. Phase 2 remains PARTIAL.
5. Preserve the approved product taxonomy: exactly miniRider, maxRider and ISOrider are license tiers; totalRider remains retired; hiRider is a separate recruitment/service-offering portal, not a tier or tier capability; taskRider/siteRider are extensions/capabilities, not tiers.
6. Preserve all Phase 4 identity/session/workspace/membership/invitation/security behavior and all Phase 5 licensing/entitlement/lifecycle/shop behavior. Extend additively and prove regression.
7. No secrets, real credentials, production data or private user data in code, logs, screenshots, archives or reports.

### Phase 6 scope

Implement only:
- Workspace-scoped Home/dashboard.
- Basic Event foundation: create, list and read event detail.
- EventAssignment foundation: owner assigns an existing ACTIVE workspace Membership; owner revokes assignment.
- Event context indicator and safe switcher for members with multiple assignments.
- Shared core navigation Home/Event/Asset/Team/Profile. Team means internal teams within a Workspace; preserve existing Workspace-level membership/invitation behavior as a separate Workspace-level surface. Do not redirect the Team item to `/workspaces/[workspaceId]` or present WorkspaceDetail as Team management. No Team model, CRUD or Team-specific permission is authorized in Phase 6. If no genuine Team destination exists in the verified baseline, keep the Team item in the shell and show an honest not-yet-available state; if that cannot be done without inventing a route/domain contract, STOP and report. Preserve Profile/account functionality using the verified existing route. Asset page is an honest unavailable state until Phase 8.
- Real-data dashboard summaries only.

Do NOT implement:
- Technical rider/templates (Phase 7).
- Asset CRUD/sets/lifecycle (Phase 8).
- Media kit (Phase 9).
- Chat/rundown/reports/notifications (Phase 10).
- CRM/finance, recruitment, store, IMS, mobile delivery or offline sync.

### Protected unresolved decisions — do not decide these

- OD-01 / ADR-006: production database remains OPEN. Current SQLite is local/test only.
- OD-02 / ADR-007: mobile/Windows delivery remains OPEN. Keep web/API client-neutral.
- OD-05: owner is excluded from non-owner seats under ADR-027; numeric base quota and remaining semantics remain OPEN. Never invent a quota.
- OD-07: offline-first remains OPEN. Do not claim offline support.
- OD-122: only current owner/member roles; no new event-manager/custom role.
- OD-130: overlapping crew assignment policy remains OPEN. Do not block, auto-resolve or label a conflict as decided.
- Event lifecycle: DMC §6.3 is PROPOSED; candidate C-3 has no registered ADR ID. Use only initial `DRAFT` state if required; no schedule/activate/complete/close/cancel/archive transitions.
- ADR-017 / API D-2 idempotency remains PROPOSED. Inspect existing runtime support. For resource-create endpoints, do not falsely claim replay safety. If safe idempotency needs an unapproved TTL/retention/global mechanism, stop that mutation and report exact blocker rather than inventing a decision.

### Domain and authorization invariants

- `User != Membership != Role != EventAssignment`.
- Event is owned by one Workspace.
- EventAssignment links Event ↔ ACTIVE Membership, never User ↔ Event.
- Owner is the only manager role in this bounded scope: owner may create/read workspace events and manage assignments.
- Non-owner member may read an event only while an ACTIVE assignment exists. Membership alone is insufficient.
- Event reads and context switches must re-resolve actor, workspace, membership and assignment from trusted DB state on every request.
- Tenant scope comes from `/api/v1/workspaces/{workspaceId}/...` path and is checked server-side. Never trust client-supplied workspace/event IDs without relationship checks.
- Cross-tenant and unassigned access must fail closed with the repository's safe 401/403/404 policy; audit denials.
- Reuse existing `requireSession`, `requireWorkspacePermission` patterns, pure policy, reason-code vocabulary, `toProblemResponse` and `logAudit`.
- Use only exact permission strings already present in `AUTHORIZATION_MODEL.md` §4.4. Do not create new permission codes.
- Do not create new roles. Mark any minimal owner/member binding PROPOSED and retain OD-122 OPEN.

### Event and assignment minimal behavior

- Event fields must follow DMC §3.4 and UC-2002: required name, schedule start/end and location as appropriate; reject a past start date and end-before-start range per UC-2002. Preserve explicit timezone information; do not invent a workspace timezone. Do not add commercial, rider, media-kit, asset or chat fields.
- New event starts in `DRAFT`; no lifecycle transitions are exposed.
- Assignment may be represented only as `ASSIGNED` or `REVOKED`; no OFFERED/DECLINED/COMPLETED state machine.
- Prevent duplicate active assignment for the same Event/Membership pair at the database boundary where supported.
- Do not implement overlap checks or conflict resolution under OD-130.
- Do not delete Events or erase assignment history. Revocation must be auditable.
- If a requirement conflicts with these constraints, stop the affected sub-scope and report; do not reinterpret the gate.

### Home/dashboard truthfulness

- Keep public root `/` Showcase intact; workspace Home must be a separate workspace-scoped route. A Workspace is the business organization and may contain multiple Teams; never use Workspace and Team as synonyms.
- Use only real server-side tenant-scoped data. No seeded/demo/mock events, tasks, assets or charts.
- Tasks are Phase 10; asset data is Phase 8. Do not show fake counts.
- Quota values remain TBD; show no invented numeric limit. If useful, show current active member count and clearly label quota as not yet determined.
- Show license/tier only if a safe authorized server-side read path exists. Otherwise omit or render an honest unavailable state.
- Preserve existing Workspace list, Workspace-level membership/invitation, and account/profile routes. Do not assume the current WorkspaceDetail page is a complete Team-management experience. Avoid breaking legacy URLs.

### UX and quality

- Indonesian default and English parity using existing i18n dictionaries; no hard-coded UI copy.
- Responsive browser UI at 360–430, 768–1024 and >=1280 widths; touch targets target >=44x44 px.
- Complete relevant loading, empty, error/retry, success, permission-denied and stale states.
- Keyboard/focus/labels/headings/error association must be checked. Do not claim full WCAG 2.2 AA unless a complete audit is performed.
- Do not claim offline mode or native mobile readiness.
- No dead buttons, fake charts or placeholders disguised as working features.

### Required work sequence

**Stage 1 — Preflight**
- Verify repository identity, branch, exact owner/ChatGPT-supplied workspace-start HEAD, clean status and tree.
- Verify that workspace-start descends from source baseline `8283e19945fbd852742f42d6ae7618e829caab94`.
- Verify that the only source-to-workspace-start path changes are the six explicitly allowlisted Phase 6 governance/requirement files, with the execution prompt containing `PHASE6-PROMPT-IA-CLARIFIED-R4-20261130`; the owner/ChatGPT must verify their complete contents against the reviewed PR.
- Separately record the historical Entry Gate evidence baseline `bec9911862470796354e3175486b36d1b9d4a75e`; do not use it as the implementation checkout.
- Confirm that all required Phase 6 documents and `AGENTS.md` are present at workspace-start. Do not expect the Phase 6 pack to exist at the historical Entry Gate evidence commit.
- Verify explicit `APPROVED BY OWNER` status and evidence for the IA map section in `PHASE_6_IMPLEMENTATION_PLAN.md`; if not approved, STOP before any Phase 6 file changes.
- Verify that the current route tree matches the route inventory in the plan; do not invent existing routes or overwrite legacy membership/account behavior.
- Inspect relevant docs and existing patterns again; report any drift from the implementation baseline.
- Inventory all intended files and migration impacts before coding.
- If the workspace HEAD, working tree, required documents, or any scope/governance rule conflicts with this prompt, stop and report before changing files.

**Stage 2 — Design and migration**
- Write a concise design note for Event/EventAssignment schema and API boundary.
- Add only additive schema/migration changes.
- Review migration SQL; test clean DB and representative existing Phase 4/5 data.
- Do not commit or push.

**Stage 3 — Services/API/security**
- Implement domain services and workspace-scoped API.
- Enforce assignment on every non-owner event read.
- Test tenant IDOR, membership state, assignment missing/revoked, duplicate assignment and audit.
- Address idempotency explicitly per the protected rule above.

**Stage 4 — UI**
- Implement workspace Home, Event list/create/detail, context switcher and five-item navigation shell.
- Preserve the existing Profile/account route. Do not assume a Team route exists and do not reuse WorkspaceDetail as Team. No Team management is implemented in Phase 6; use an honest not-yet-available state for the Team navigation item if no genuine Team destination exists, or STOP and report if a safe destination requires an unapproved route/domain decision. Asset is an explicit Phase 8 unavailable page.
- Keep public landing unchanged.
- Verify ID/EN and all relevant UI states at target breakpoints.

**Stage 5 — Regression and quality**
Run exact commands and record exit codes:
```bash
bun install --frozen-lockfile
bun run lint
bun run typecheck
bun run test
bunx prisma validate
bunx prisma generate
# migrate deploy only against an isolated test DB after reviewing SQL
bunx prisma migrate deploy
bun run build
```
Run full Phase 4/5 regression and targeted Phase 6 tests. No skipped/focused tests, no unexplained warnings, no hidden failures.

**Stage 6 — Evidence and packaging**
- Update `PHASE_6_TRACEABILITY.md` with actual source/test paths.
- Update `PHASE_6_ACCEPTANCE.md` per criterion: PASS/FAIL/BLOCKED/NOT TESTED.
- Produce `PHASE_6_REPORT.md`, a complete `HANDOFF.md` update, and exact limitations.
- Update roadmap/status only to the evidence-supported state; do not mark Phase 6 DONE without all gates.
- Create a candidate ZIP, manifest and SHA-256 sidecar. Verify CRC and every checksum.
- Exclude secrets, .env, local databases, node_modules, .next, caches, logs and private data.

### Required final response from z.ai

Return:
1. exact historical Entry Gate evidence baseline, exact implementation source baseline, approved prompt revision marker, owner-supplied workspace-start HEAD, and final working HEAD;
2. list of changed/new files and concise diff summary;
3. schema/migration review and migration test evidence;
4. authorization matrix results including negative tests;
5. idempotency result or exact blocker;
6. UI screenshots and responsive/i18n/a11y checks;
7. exact lint/typecheck/test/Prisma/build commands and exit codes;
8. Phase 4/5 regression result;
9. acceptance table with PASS/FAIL/BLOCKED/NOT TESTED;
10. known limitations and open decisions preserved;
11. ZIP link/path, archive size, SHA-256, manifest and checksum verification;
12. confirmation that no GitHub write was performed.

**Do not claim Phase 6 DONE merely because the app builds.** Deliver a reviewable candidate for independent ChatGPT audit and GitHub integration.
