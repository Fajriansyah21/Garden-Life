# Collaborative AI Workflow · Garden Life

| Field | Value |
|---|---|
| Status | APPROVED |
| Version | v0.3 |
| Date | 2026-12-03 |
| Owner | Project Owner |
| Prepared by | ChatGPT (Planning) |
| Scope | Workflow and integration architecture for ChatGPT Website, ChatGPT Work, Hermes, Codex, GitHub, and Obsidian |
| Approval | Approved by Project Owner on 2026-12-05 |

> This document is a project-specific proposal. It does not silently replace existing decisions in `docs/DECISIONS.md`, the Collaborative AI Ecosystem ADR register, or the Master Architecture Blueprint v1.5 in Obsidian. Existing systems must remain operational while integration is introduced incrementally.

## 1. Purpose

Establish a reliable collaboration workflow in which:
- ChatGPT Website focuses on game design, planning, balancing, specifications, and review.
- ChatGPT Work focuses on repository analysis and implementation-oriented work across supported files and apps.
- Codex focuses on Roblox development, Luau coding, debugging, and technical tests.
- Hermes coordinates agents and provides access to the shared Obsidian knowledge base.
- GitHub remains the official source of truth for Garden Life project files.
- Obsidian remains the shared knowledge base for cross-agent context, architecture, governance, and curated project knowledge.

The goal is shared context and traceable handoffs, not unrestricted direct access between every agent.

## 2. Existing governance that this proposal preserves

This proposal must follow the existing Collaborative AI Ecosystem architecture and its recorded ADRs, including:
- Hybrid Knowledge Architecture.
- On-demand Knowledge Retrieval.
- Hybrid Write Protocol.
- Hybrid Synchronization Protocol.
- Hermes as Central Orchestrator.
- Agent Identity & Capability Registry.
- Task Execution Autonomy Level 2 (Semi-Autonomous default).
- User-Centric Governance, Granular Permission, and Multi-Layer Verification.
- Universal Agent Message Format (UAMF) v1.0 proposal.
- Hierarchical Task Management and Event-Driven Architecture.

The Obsidian audit reported CAE-ADR-001 through CAE-ADR-016 as recorded and the Master Architecture Blueprint as v1.5. The detailed ADR register and Blueprint remain authoritative for ecosystem-wide governance. This document only proposes how those principles apply to Garden Life.

## 3. Roles and boundaries

> Role assignment confirmed by Project Owner on 2026-12-03 and recorded in D-095. Codex replaces Claude as the sole active Engineer for Garden Life.

| Participant | Primary responsibility | Allowed work in this workflow | Boundary |
|---|---|---|---|
| Project Owner | Product owner and final authority | Approve design, scope, access, merges, and release decisions | No agent may infer approval |
| ChatGPT Website | Planning / Lead Game Designer | GDD, design analysis, balancing, feature specs, decision proposals, implementation review | Does not write final Luau implementation |
| ChatGPT Work | Repository and implementation workflow agent | Read repository, inspect multi-file context, prepare implementation plans, edit permitted files, summarize diffs and test evidence | Must not silently change approved game design or mark a DRAFT spec READY |
| Codex | Roblox development agent | Luau implementation, debugging, refactoring, code review, and technical tests | Must follow approved specs and repository rules |
| Hermes | Central orchestrator | Retrieve shared knowledge, coordinate tasks, route handoffs, validate agent identity/capabilities, and perform authorized Obsidian writes | Does not approve product/design decisions |
| GitHub | Project source of truth | Versioned source code, GDD, specs, decisions, workflow, and implementation history | A chat message or Obsidian summary does not override committed project files |
| Obsidian | Shared Knowledge Base | Cross-agent context, architecture, ADRs, indexes, summaries, task context, and curated knowledge | Must link back to canonical GitHub sources for Garden Life rules |

Work and Codex are complementary, not duplicate owners of the same implementation task. The Project Owner may assign one implementation owner per task.

## 4. Source-of-truth hierarchy

When information conflicts, apply this order:

1. Explicit, latest Project Owner approval recorded in the relevant decision or approved artifact.
2. Current canonical GitHub file on the target branch, including the active GDD, DECISIONS, approved spec, and technical architecture.
3. Obsidian knowledge entry that identifies its source file, source revision/commit, and synchronization timestamp.
4. Agent handoff, task note, or conversation summary.
5. Unverified inference or memory (not authoritative).

Specific rules:
- GitHub is authoritative for Garden Life code and project documentation.
- Obsidian is authoritative for the Collaborative AI Ecosystem's shared architecture and knowledge governance, subject to the owner's recorded approvals.
- Obsidian copies of Garden Life rules are derived references. Each must include a GitHub path and commit SHA (or another immutable revision identifier).
- If Obsidian and GitHub disagree, agents must flag the conflict and retrieve the canonical GitHub version. Do not automatically overwrite a newer approved decision.
- A new design decision is not approved merely because an agent wrote it to Obsidian or GitHub. Follow the repository approval workflow.

## 5. Recommended integration topology

### 5.1 Logical flow

```
ChatGPT Website (Planning)
          |
          | approved design proposal / DRAFT spec
          v
       GitHub <--------------------> ChatGPT Work
          |                            |
          | canonical repo changes     | implementation work,
          | and version history        | diffs, test evidence
          v                            v
   Hermes Sync Intake <---------- Authorized handoff
          |
          | validate source, identity, permissions,
          | revision, and write policy
          v
       Obsidian
          ^
          |
          | on-demand retrieval / authorized context
          |
        Hermes
          |
          +--------------------> Codex (local Roblox development)
          |
          +--------------------> Other registered agents
```

### 5.2 Important connectivity constraint

Hermes currently has a working local Obsidian MCP connection according to the owner's previous test report. A local endpoint such as `127.0.0.1` is reachable only from the local machine/network context where it is running. A cloud-hosted Work environment must not be assumed to reach that local endpoint.

Therefore, the recommended initial design is **GitHub-mediated synchronization with Hermes as the Obsidian writer**:
1. Work reads the connected GitHub repository and performs its assigned work on a dedicated feature branch. Work must not edit the default branch directly.
2. Work commits its changes to the feature branch, opens or prepares a Pull Request against the default branch, and records a handoff with exact file paths, commit SHA, and Pull Request link. The Project Owner reviews and decides whether to merge.
3. Hermes detects or retrieves the new revision through an authorized GitHub access path.
4. Hermes validates the source, permission, revision, and write policy.
5. Hermes writes a curated summary/index/reference to Obsidian through its existing local MCP connection.
6. Codex and other agents retrieve the required context from Obsidian and/or canonical GitHub files.

This avoids exposing the local Obsidian API to the public internet and avoids assuming that Work can directly call Hermes' local MCP server.

Direct Work-to-Obsidian access may be evaluated later only if the selected Work integration explicitly supports a secure, authorized route. It is not a prerequisite for the first working version.

## 6. Synchronization protocol

| Event | Source | Action | Destination | Approval |
|---|---|---|---|---|
| Design proposal created | ChatGPT Website | Commit DRAFT spec or proposed documentation | GitHub | Owner approval required before READY |
| Spec approved | Project Owner | Change status to READY and record approval | GitHub | Explicit owner action |
| Repository/documentation task completed | ChatGPT Work | Commit permitted changes to a dedicated feature branch; open/prep a Pull Request and provide diff + validation evidence | GitHub | Project Owner reviews and approves/rejects merge |
| Roblox implementation completed | Codex | Commit Luau/code changes and provide diff + test evidence | GitHub | Review/merge policy applies |
| Canonical project change detected | GitHub | Hermes retrieves changed paths and revision metadata | Hermes intake | Automated retrieval allowed within permissions |
| Knowledge update prepared | Hermes | Create/update summary with source links and revision | Obsidian | Hybrid Write policy; significant changes require owner approval |
| Context requested | Any authorized agent | Retrieve only relevant notes and canonical source files | Agent context | On-demand retrieval |
| Conflict detected | Any agent | Create conflict report; do not overwrite either source | Handoff / Obsidian inbox | Owner resolves |

### 6.1 Required metadata for synchronized notes

Every Obsidian note derived from Garden Life repository content should include:
- Project: Garden Life.
- Canonical GitHub repository and file path(s).
- Source commit SHA or immutable revision.
- Source branch.
- Last synchronized timestamp (ISO 8601 with timezone).
- Sync actor (agent identity).
- Content classification: summary, index, decision mirror, implementation report, or open question.
- Verification state: verified against source / pending review / stale.
- Link to the relevant handoff, decision, spec, or pull request where available.

### 6.2 Write policy

- Routine, low-risk indexes and summaries may be written by Hermes when the source and permission are valid.
- Approved design decisions, architecture changes, permission changes, and other significant knowledge changes require explicit owner approval according to the existing Hybrid Write Protocol.
- Agents must not rewrite an approved decision to make it match a newer summary.
- Prefer append-only decision history and versioned updates.
- Secrets, API keys, access tokens, passwords, and private credentials must never be copied into Obsidian notes or GitHub handoffs.

## 7. Garden Life task workflow

1. Owner selects a design or implementation task.
2. ChatGPT Website checks the current repository context and prepares the design output.
3. The design output is committed as DRAFT. The owner reviews it and is the only party who changes a feature spec to READY.
4. Codex receives Roblox implementation tasks with the exact approved spec path, branch, and acceptance criteria. ChatGPT Work receives separate repository/documentation tasks within its permissions.
5. ChatGPT Work always uses a dedicated feature branch and Pull Request; it does not write directly to the default branch. Codex also uses an isolated branch/task scope according to the engineering workflow.
6. The implementation owner reports changed files, commit/PR, tests run, test results, limitations, and unresolved questions.
7. Hermes retrieves relevant task and project context from Obsidian on demand and updates the knowledge index under the write policy.
8. The owner reviews and tests the result in Roblox Studio. Only the owner marks a feature VERIFIED under the current workflow.
9. ChatGPT Website reviews implementation evidence and proposes any design follow-up. New design changes return to the DRAFT/approval workflow.

## 8. Task handoff contract

Every cross-agent task should carry at least:

| Field | Required content |
|---|---|
| Task ID | Stable unique ID |
| Project | Garden Life |
| Requester | Registered agent identity or Project Owner |
| Assignee | One primary implementation owner |
| Objective | Expected outcome |
| Canonical sources | Exact GitHub paths and commit/ref |
| Obsidian context | Relevant note paths, if needed |
| Constraints | Approved decisions, permissions, exclusions |
| Deliverables | Files, commits/PRs, reports |
| Acceptance criteria | Testable conditions |
| Autonomy level | Default Level 2 unless owner explicitly changes it |
| Status | Proposed / Approved / In Progress / Blocked / Review / Done |
| Evidence | Commit SHA, diff, test output, and review result |
| Open questions | Questions requiring owner or designer decision |

This is a Garden Life task-profile proposal and should be mapped to the existing UAMF v1.0 and hierarchical task model, not treated as a competing message standard.

## 9. Security and reliability requirements

- Use least-privilege access for GitHub and Obsidian.
- Do not expose Obsidian Local REST API directly to the public internet as a shortcut.
- Keep credentials in approved secret stores or environment variables; never in repository files, prompts, handoffs, or knowledge notes.
- Validate agent identity and registered capabilities before accepting a write or task completion.
- Validate source revision before synchronizing; detect stale updates and concurrent edits.
- Keep a traceable log of reads, writes, approvals, sync failures, and conflict resolutions according to the existing governance.
- Use idempotent sync operations so retrying the same source revision does not create duplicate notes or repeated changes.
- Failed sync must be visible and retryable; it must not silently report success.
- Preserve the current working Hermes–Obsidian connection while adding integrations.

## 10. Phased rollout

| Phase | Scope | Exit criteria |
|---|---|---|
| 0. Governance alignment | Map this workflow to CAE-ADR-001–016 and Blueprint v1.5 | Owner confirms no conflict with existing ADRs |
| 1. GitHub read access | Verify Work can read Garden Life repository and retrieve required files | Work accurately reports current branch, latest commit, and canonical files |
| 2. Work-to-GitHub handoff | Verify Work can prepare a reviewable branch/commit/PR and report evidence | No silent changes to approved design; complete traceable handoff |
| 3. Hermes GitHub intake | Hermes retrieves selected repo changes with source metadata | Hermes can identify changed files and exact source revision |
| 4. Obsidian knowledge sync | Hermes writes curated, source-linked notes | Idempotent sync, provenance, permissions, and conflict handling pass tests |
| 5. Codex context integration | Codex accesses repo and retrieves relevant Obsidian context through authorized local workflow | Codex can implement a test task using the approved spec and context |
| 6. End-to-end validation | Run one complete design-to-implementation-to-review task | All handoffs traceable; owner approval gates respected; no source-of-truth conflict |

Do not begin later phases until the preceding phase passes its exit criteria.

## 11. Initial validation scenario

Use a low-risk documentation-only task before any gameplay implementation:
1. ChatGPT Website proposes a small DRAFT documentation change.
2. Owner approves the test task and scope.
3. Work reads the canonical repository and prepares a change on a reviewable branch.
4. The owner reviews the diff and merges it.
5. Hermes retrieves the merged commit and creates/updates one Obsidian knowledge note with source metadata.
6. Hermes retrieves that note on demand.
7. Work or Codex is asked to report the same fact using the Obsidian reference and canonical GitHub source.
8. Verify that both agents identify the same commit and content, and that no unapproved decision was created.

## 12. Open decisions for the Project Owner

These items remain unresolved until explicitly approved:
- Which GitHub access method Hermes will use for repository intake (existing authorized connector, local Git checkout, or another approved integration).
- No longer open: the Project Owner approved Feature Branch + Pull Request as the mandatory GitHub change path for ChatGPT Work on 2026-12-03. Direct edits to the default branch are not permitted.
- Which Obsidian folder structure will hold Garden Life synchronized knowledge, without duplicating the existing Collaborative AI Ecosystem architecture folders.
- Whether Codex retrieves Obsidian context through Hermes, a local MCP connection, or both.
- Which event/notification mechanism will trigger or schedule synchronization.
- Final message/event schema mapping to UAMF and the existing broker decision path.

## 13. Assumptions and non-goals

- ASUMSI: ChatGPT Work has an authorized GitHub connection with read access to the Garden Life repository. This must be tested in the Work environment.
- ASUMSI: Hermes can access GitHub through an approved integration or local checkout. This has not been verified in this workflow.
- ASUMSI: Codex will run in a local development context with access to the Roblox project repository. Confirm the actual operating mode.
- The existing Hermes–Obsidian MCP connection is reported as working, but this document does not claim that Work or Codex is already connected to it.
- This document does not implement code, expose local services, change agent permissions, approve new ADRs, or alter the Garden Life gameplay scope.
- This document does not replace the existing Collaborative AI Ecosystem Master Architecture Blueprint or ADR register.

## 14. Revision history

| Version | Date | Change | Reason |
|---|---|---|---|
| v0.1 | 2026-12-03 | Initial DRAFT of Garden Life multi-agent workflow and integration topology | Align ChatGPT Website, Work, Hermes, Codex, GitHub, and Obsidian |
| v0.2 | 2026-12-03 | Confirm Codex as sole active Engineer, replacing Claude per D-095 | Record Project Owner role decision |
| v0.3 | 2026-12-03 | Set Feature Branch + Pull Request as the mandatory Work-to-GitHub change path | Project Owner approval; protect the default branch and require review before merge |
