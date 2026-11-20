# Implementation tasks: Azure DevOps audit evidence collectors

Use [plan.md](plan.md) for the code map, evidence contracts and validation commands. The [specification package](README.md) sets the order: direct PR history, direct audit log, then aggregate integration. These are local tickets; no external issues are needed. All are pending. Complete blockers first. For each slice, observe a failing offline Pester case, then implement and verify the smallest working change through the public command. Use synthetic fixtures; mock remote I/O or unrelated aggregate collectors, not the behavior being tested.

## 01 — Export one completed PR from one project

**Blocked by:** None.

**Delivers:** One direct evidence export from project/repo discovery through normalized JSON and PassThru.

- [ ] The manifest exposes `Export-AzDevOpsPullRequestHistory`. No connection, invalid UTC ranges, and overlapping output modes fail before remote I/O or writes. Freeze one clock and test the exact 90-day default and end-only invocation.
- [ ] One known repo produces one completed PR with required fields and an auditor-facing URL. Absent optional completion actor/merge commit stay null; no raw data or rule-target metadata enters the export.
- [ ] `pull-request-history.ado.json` and one PassThru envelope match, including array shape and UTC provenance. PassThru creates no files or directories. Until enrichment lands, missing history is explicitly unavailable and status is not `Completed`.

## 02 — Exhaust project repositories and completed-PR pages

**Blocked by:** 01.

**Delivers:** Correct project/date coverage across Git pages, including honest empty and incomplete results.

- [ ] Cover multiple repo discovery and PR pages, including a hidden repo and a short page followed by more results. Assert project/target-repo scope, `closed` time filtering and paging mechanics. Include exact-start and pre-window-created/in-window-closed PRs; omit exact-end, open, abandoned and cross-scope rows.
- [ ] Sort and deduplicate deterministically. Repeated pages/tokens, conflicts, malformed records and failed later pages cannot yield `Completed`/`Empty`. Retain good rows and continue other repos. Exhaustive zero qualifying PRs (including verified zero repos) is `Empty`.
- [ ] Cover 401/403, 404, 429, 5xx and malformed success in discovery/listing. Assert status and reason; no raw response, cursor or credential appears in streams or artifacts.

## 03 — Export historical review evidence without inferring approvals

**Blocked by:** 02.

**Delivers:** A reviewer snapshot and timestamped observations beside the PR, with explicit historical limits.

- [ ] Test individual/group/unknown reviewers, group rollups, and a current vote differing from historical changes including a reset. Historical events carry actor, UTC publication time and source references; never use the system account or edit time to attribute a vote.
- [ ] Test the documented single-response thread list plus explicit thread continuation. A failed or unusable/repeated later cursor leaves validated events and `Partial`. Cover 401/403, 404, 429, 5xx and malformed reviewer/thread responses.
- [ ] Empty/non-vote history, unsupported or deleted events and votes recorded only after completion cannot make history available. No evidence sets `FourEyesVerified` true. No bodies, contact fields or raw property bags are exported.

## 04 — Export organization audit events as JSON and CSV

**Blocked by:** 03 (package order; reuse UTC and page seams).

**Delivers:** Direct Audit Log query with one event set and three equivalent output views.

- [ ] The manifest exposes `Export-AzDevOpsAuditLog`. Use the connected identity, reject organization mismatch without I/O, and query the official pinned version with `skipAggregation=true` and a 30-day UTC default. Include exact-start, omit exact-end.
- [ ] An official-shaped event produces equivalent JSON, CSV `Event` row and PassThru with no writes. Verify column order, UTF-8, culture/timezone independence, commas, quotes, multiline details and numeric-looking IDs preserved as text. Check the distinct metadata row for a zero-event export.
- [ ] Verify allowed identifiers and provenance, secret redaction, omission of IP/UPN/user agent/raw data, and neutralization of formula-leading untrusted display text. A failed output write is sanitized and does not publish a current-run half-pair as complete.

## 05 — Follow audit pages and distinguish gaps from zero events

**Blocked by:** 04.

**Delivers:** Complete audit paging, conservative retention and observable failure status.

- [ ] Accept wrapped and direct results. Exercise three pages, an opaque token escaped once, fresh headers, and fixed bounds. A terminal residual token does not continue. Dedupe by ID; token cycles, missing tokens with `hasMore=true`, malformed shapes/Boolean, conflicting IDs and late 401/403, 404, 429 or 5xx never yield `Completed`/`Empty`.
- [ ] First-page access or endpoint failures/sign-in response return sanitized `Unavailable`; good earlier records survive later failure as `Partial`. Test HTTP 200 with no events and unknown coverage, an explicit disabled response if identifiable, fully expired windows (no audit call), and clipped retention (effective bounds and gap recorded).
- [ ] No portal policy lookup or change to ADO-OSP-007. Only safe reason/operation metadata appears in evidence status, completeness diagnostics and other streams.

## 06 — Filter audit events by authoritative project association

**Blocked by:** 05.

**Delivers:** Direct project evidence with explicit attribution coverage.

- [ ] Resolve `-Project` by name or ID, then query the same org feed; never send a project filter to the audit API. Matching top-level or supported structured IDs count even on organization-scoped events; a different valid ID does not. Missing, invalid or conflicting project IDs and name/message-only matches are unattributed. An unknown project never falls back to org-wide export.
- [ ] Emit only `Matched` rows with counts and a warning across all formats. Zero matches with unattributed events is `Partial`; zero matches in an exhaustive nonempty, fully attributed feed can be `Empty` for that filter, never proof of no activity. Unfiltered exports retain unattributed events.

## 07 — Add project PR evidence without changing PSRule inputs

**Blocked by:** 03 and 06 (the package registers collectors after both direct paths are verified).

**Delivers:** PR evidence once per exported project, separate from the assessment target stream.

- [ ] Assert one call per project for both aggregate entry points with separate evidence paths. Verify a reused default run, `-KeepResults`, caller-owned explicit paths and distinct project names. Existing target paths stay unchanged. Evidence remains outside the real recursive PSRule input glob; incomplete history enters the project collector record.
- [ ] Aggregate PassThru still emits only existing targets and writes no evidence; its explicitly requested completeness report still works. An incomplete evidence collector does not produce an all-success message.

## 08 — Add audit log once per full export and honor strict behavior

**Blocked by:** 06 and 07.

**Delivers:** One organization evidence pair and status record per full export, not one per project.

- [ ] Assert exactly one org audit call for single-project, multi-project and zero-discovered-project exports. No `-Project` or `-AccessToken` is passed to it; existing org collectors receive the same connected org/auth and billing identity. Audit pair goes at the evidence root.
- [ ] Denied/interrupted audit and incomplete PR history appear in the correct status scopes. Remaining collectors run. Non-strict warns and retains usable evidence; strict writes the report then fails. A fully covered fixture passes strict. Evaluate identical legacy target fixtures with and without sibling evidence, asserting unchanged PSRule identities and outcomes.

## 09 — Verify and document rollout gates

**Blocked by:** 08.

**Delivers:** Reproducible test results and operator guidance without new pipeline/dashboard changes.

- [ ] Run focused and full pinned offline `Unit` suites. Record executed counts, validate PowerShell parsing and packaged exports, smoke-test Core/Windows PowerShell 5.1 or report unverified runtimes. Existing collector/rule regressions remain green.
- [ ] Document direct vs aggregate output, visibility and permissions, strict behavior, UTC windows, retention and unknown coverage, CSV record kinds/text import, and artifact access requirements. Screenshots remain manual.
- [ ] With authorized sandbox access, compare known PR/audit evidence against Azure DevOps and confirm paging/schema and allowed/denied identities. Check the scheduled strict-export identity and readers of the complete published staging directory before rollout. Record any blocked live/ACL checks separately from offline results; never commit live payloads.
