# Repository Governance Baseline — epicRider

**Status:** PROPOSED FOR OWNER REVIEW (documentation baseline)  
**Recorded:** 2026-11-30  
**Repository:** `rpplumbantobing-hub/epicRider`  
**Default branch:** `main`  
**Ruleset:** `epicRider-main-guard` (GitHub Ruleset ID: `28344609`)

> This document records the repository governance configuration verified on 2026-11-30 and defines the recommended repeatable PR workflow. It does not change product scope, phase status, ADR/OD decisions, or implementation authorization. GitHub settings are external repository configuration; this file is an auditable record, not the mechanism that enforces those settings.

---

## 1. Canonical repository and Phase 6 documentation baseline

The canonical repository is:

- `https://github.com/rpplumbantobing-hub/epicRider`
- Visibility: public
- Default branch: `main`

The verified `main` HEAD at the time this baseline was recorded is:

```text
0f6a0beaccd3002a4c3326aa35cc86d90f8cfbc5
```

This is the squash-merge commit for PR #13:

`docs(phase-6): reconcile owner-approved product IA and preflight`

It is the documentation baseline for the approved Phase 6 IA clarification and preflight pack. The six documentation files changed by PR #13 were:

1. `PHASE_6_IMPLEMENTATION_PLAN.md`
2. `PHASE_6_ACCEPTANCE.md`
3. `PHASE_6_TRACEABILITY.md`
4. `PHASE_6_ZAI_EXECUTION_PROMPT.md`
5. `UX_REQUIREMENTS.md`
6. `REQUIREMENTS.md`

PR #13 was documentation-only: no source code, schema, migration, or runtime files were changed. Its successful CI evidence was run #141 (ID `46290173680`), with the quality-gates job completing lint, typecheck, test, and build.

**Baseline rule:** do not silently replace this recorded SHA with a moving branch name. At the start of each new task, record the actual `main` HEAD used as that task's base. The SHA above remains the historical Phase 6 documentation baseline even after later approved commits advance `main`.

The Phase 6 implementation prompt has its own source/workspace baseline rules. In particular, its source baseline, Entry Gate evidence baseline, six-file allowlist, and exact workspace-start SHA remain distinct. This governance document does not supersede or relax `PHASE_6_ZAI_EXECUTION_PROMPT.md`.

## 2. Active GitHub Ruleset — verified 2026-11-30

GitHub API read-back confirmed the following Ruleset:

| Property | Verified value |
|---|---|
| Name | `epicRider-main-guard` |
| Ruleset ID | `28344609` |
| Target | Branch |
| Target branch selection | Default branch (`main`) |
| Enforcement | `active` |
| Bypass actors | Empty |
| Pull request required | Yes |
| Required approving reviews | `0` |
| Code-owner review required | No |
| Required conversation resolution | Yes |
| Extra approval for unattributed Copilot changes | No |
| Required status check | `lint, typecheck, test, build` |
| Require branches to be up to date | Yes (strict status-check policy) |
| Block force pushes | Yes (`non_fast_forward`) |
| Restrict deletions | Yes |

The required check is the exact job/check name declared in `.github/workflows/ci.yml`:

`quality-gates` → `lint, typecheck, test, build`

The workflow is named `CI`, runs on `push` and `pull_request`, and grants only `contents: read`. It installs with `bun install --frozen-lockfile`, uses Bun `1.3.14`, and runs lint, typecheck, test, then build.

### Interpretation and limitations

- The Ruleset is the active protection mechanism for `main`. The classic branch-protection endpoint reports no separate classic protection configuration; do not interpret that as the Ruleset being inactive.
- GitHub reports the branch as protected while this Ruleset applies.
- The Ruleset requires a PR but currently requires zero approving reviews. Therefore it enforces the PR path and CI gate, but does **not** itself guarantee an independent human approval. Owner review remains mandatory under the working procedure below.
- No actor is configured to bypass the Ruleset. Do not add z.ai, bots, or automation as bypass actors.
- Do not add overlapping classic branch-protection settings unless a future owner-approved review establishes a specific need. Keep one clear authoritative protection policy to reduce configuration drift.
- If the Ruleset is edited, disabled, deleted, or its target/check changes, update this record through a reviewed PR and verify the live GitHub configuration again.

Ruleset settings page:

`https://github.com/rpplumbantobing-hub/epicRider/settings/rules`

Ruleset detail page:

`https://github.com/rpplumbantobing-hub/epicRider/rules/28344609`

## 3. z.ai repository access policy

As recorded on 2026-11-30, the repository is public. z.ai can read public repository content without being added as a collaborator and without a personal access token.

**Current policy:**
1. Use public read access only for z.ai repository inspection and source/document retrieval.
2. Do not provide z.ai with a GitHub PAT, write-capable credential, collaborator write role, or Ruleset bypass.
3. Do not grant access to Actions secrets, environment secrets, deployment credentials, or other sensitive settings.
4. Never place secrets, tokens, private keys, production data, or personal data in prompts, logs, artifacts, or reports.
5. Public visibility means repository contents are readable by the public; do not treat this as confidential access control.

If repository visibility changes to private in the future and authenticated z.ai access becomes necessary, the owner must review the exact integration and permissions first. Prefer the narrowest read-only repository-content/metadata permissions available. Do not assume an integration is read-only merely because its UI describes it as a connection; inspect the requested scopes. No such private-repository integration or permission grant is recorded as having been made by this document.

### z.ai execution boundary

For Phase 6, follow the current `PHASE_6_ZAI_EXECUTION_PROMPT.md` exactly. It requires an isolated workspace and prohibits z.ai from writing to GitHub (including commit, push, branch creation, PR creation, or merge). ChatGPT/owner-controlled GitHub workflow handles publication after independent audit. Do not override that phase-specific instruction using this general governance document.

For later phases, any change to z.ai's GitHub write authority requires explicit owner authorization and a corresponding update to the relevant phase prompt/control documents. Until then, treat z.ai as read-only with respect to GitHub.

## 4. Standard pull-request workflow

This procedure applies to normal repository changes unless a more restrictive phase-specific prompt or owner instruction applies.

### 4.1 Before work

1. Confirm repository identity is exactly `rpplumbantobing-hub/epicRider`.
2. Read `AGENTS.md` and the relevant governing documents for the task. For phase work, also read the current `ROADMAP.md`, phase entry gate, implementation plan, acceptance criteria, traceability, and execution prompt.
3. Read the current `main` HEAD and record its full 40-character SHA as the task base. Do not rely on a stale SHA or a branch name alone.
4. Check for an existing branch, PR, or equivalent change to avoid duplicate work.
5. Define the task's exact allowed file/scope list, expected evidence, and stop conditions before writing.
6. Preserve unresolved ADRs and ODs. Do not ratify, close, or reinterpret them without explicit owner authority.

### 4.2 Branch and change isolation

1. Create a dedicated task branch from the recorded `main` base SHA.
2. Use a descriptive branch name, for example:
   - `docs/<topic>-YYYYMMDD`
   - `fix/<bounded-area>-YYYYMMDD`
   - `feat/phase-<n>-<bounded-scope>-YYYYMMDD`
3. Keep one coherent task per branch and PR. Do not mix unrelated cleanup, formatting, refactoring, or phase work.
4. Do not commit directly to `main`.
5. Preserve existing history. Never force-push, rewrite published history, use destructive reset/clean, delete remote branches/tags, or bypass protection without explicit additional owner approval.
6. For phase execution, the phase-specific workspace and GitHub publication restrictions take precedence over this general procedure.

### 4.3 Pre-PR verification

Before opening a PR:

1. Review the complete diff against the recorded base SHA.
2. Confirm every changed path is within the approved scope; investigate unexpected files rather than including them.
3. Check for secrets, credentials, private keys, production data, and accidental generated artifacts.
4. Run the task-relevant checks and record exact commands/results. Do not claim a check passed if it was not run.
5. For code changes, require the repository quality gates: lint, typecheck, test, and build. The GitHub required check is `lint, typecheck, test, build`.
6. For documentation-only changes, still run the repository CI workflow; also inspect links, paths, identifiers, SHA values, phase names/statuses, and consistency with governing documents.
7. Verify no protected ADR/OD, requirement, phase scope, or historical evidence was silently changed.

### 4.4 Pull-request creation and review

1. Open a PR from the dedicated task branch into `main`.
2. Use a title that identifies the bounded change and phase/topic.
3. The PR description must include:
   - purpose and exact scope;
   - base SHA and head SHA;
   - changed-file list;
   - explicit exclusions (especially no source/schema/migration/runtime change for documentation-only work);
   - checks run and their results;
   - known limitations, unresolved decisions, and evidence links;
   - risk/rollback notes where relevant.
4. Keep the PR open for review. Draft status may be used while the change is not ready for review.
5. Review the full diff, not only the PR summary. Resolve every review conversation before merge.
6. Owner review is required even though the Ruleset's minimum approval count is zero. Do not treat CI success or mergeability as owner approval.
7. Do not merge while CI is pending/failing, the branch is behind the required base, conflicts exist, review threads remain unresolved, or scope/evidence is unclear.

### 4.5 Merge and post-merge verification

1. Merge only after explicit owner approval and all applicable gates pass.
2. Use **Squash and merge** as the default to keep each reviewed task represented by one coherent commit, consistent with PR #13. If a task requires a different history shape, explain why and obtain owner approval before choosing another method.
3. Do not enable auto-merge unless the owner explicitly asks for it.
4. After merge, verify:
   - PR state is merged;
   - merge commit SHA is recorded;
   - `main` points to the expected merge commit;
   - required CI on the resulting main commit succeeds where triggered;
   - changed files match the approved PR scope.
5. Record the outcome and evidence in the appropriate handoff/worklog/phase record. Update `ROADMAP.md` only when phase status genuinely changes and evidence supports that change.

## 5. Roles and authority

| Actor | Allowed responsibility | Not allowed by default |
|---|---|---|
| Owner | Approve scope, decisions, PRs and merges; administer repository settings | No implied approval from prior unrelated tasks |
| ChatGPT | Inspect repository, prepare bounded changes, open PRs when explicitly authorized, independently audit diffs and evidence | No bypass of Ruleset, no merge without owner approval |
| z.ai | Read public repository content; perform only work explicitly allowed by the active phase prompt in its isolated workspace | No GitHub write for Phase 6; no token/write role/bypass; no scope expansion |
| GitHub Actions | Run the configured CI workflow with declared workflow permissions | No secret or write permission beyond explicit workflow configuration |

The repository's `AGENTS.md` remains the project-specific agent operating contract. This document supplements it; it does not silently override it. Where a phase-specific prompt is more restrictive, follow the more restrictive instruction.

## 6. Change-control and maintenance

- This document is a governance record, not a substitute for live GitHub settings or phase control documents.
- Changes to Ruleset name, target, enforcement, bypass actors, required checks, approval policy, or merge requirements must be owner-reviewed and verified against GitHub after the change.
- Changes to z.ai access policy require explicit owner authorization; never infer write access from public read access.
- Changes to PR procedure must be reviewed for consistency with `AGENTS.md`, `MASTER_CONTROL.md`, the active phase prompt, and GitHub's live Ruleset.
- Do not update the Phase 6 baseline SHA merely because `main` advances. Record each later task's base SHA separately.
- This document does not change `ROADMAP.md`, `PHASE_STATUS.md`, `MASTER_CONTROL.md`, product requirements, ADRs, ODs, or implementation scope.

## 7. Verification record

Read-only verification performed on 2026-11-30:

- Repository metadata: public; default branch `main`.
- Branch `main`: SHA `0f6a0beaccd3002a4c3326aa35cc86d90f8cfbc5`; GitHub reports `protected: true`.
- Ruleset ID `28344609`: `epicRider-main-guard`; enforcement `active`; target type `branch`; bypass actor list empty.
- Ruleset required check: `lint, typecheck, test, build`; strict up-to-date policy enabled.
- Ruleset PR requirement: enabled; required approval count `0`; conversation resolution enabled.
- Ruleset deletion restriction and non-fast-forward restriction: enabled.
- Classic branch-protection endpoint: no separate classic configuration enabled. The active Ruleset is the protection mechanism recorded here.
- z.ai access: no special collaborator or token grant is recorded; public read access is sufficient while the repository remains public.

**Verification boundary:** this is a point-in-time record. Re-read GitHub settings before relying on it after any repository administration change.
