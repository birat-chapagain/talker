# Project Contract Reference

## Contents

1. Purpose
2. Canonical location
3. Exact template
4. Ownership rules
5. State labels
6. Revision and freshness rules
7. Evidence rules
8. Update procedure

## Purpose

The project contract is Talker's durable, human-readable project memory. It
preserves intent, decisions, constraints, assumptions, relevant architecture,
and the current task across Codex turns.

It is a compact contract, not a transcript, source-code index, log archive, or
replacement for repository documentation.

## Canonical Location

Store one contract at the target repository root:

```text
.talker/project.md
```

Do not create the file until Talker has shown the proposed initial content to
the user and received confirmation.

## Exact Template

Keep every heading in this template even when its section is empty. Use `None`
rather than deleting a required section.

```markdown
# Talker Project Contract

Contract-Schema: 1
Revision: 1
Last-Updated: [RFC3339 timestamp]
Last-Verified-Commit: unavailable

## Project Intent

### Goal

[One user-confirmed outcome.]

### Users

- [User or stakeholder.]

### Success Signals

- [Observable project-level success signal.]

## Scope

### In Scope

- [Included behavior or system.]

### Out of Scope

- [Explicit exclusion.]

## Constraints

- C-001 | confirmed | owner:user | [Constraint.]

## Decision Ledger

### Active

- D-001 | confirmed | owner:user | [Decision.] | reason: [Why.]

### Rejected

- None

### Superseded

- None

## Assumptions

- A-001 | assumed | owner:talker | [Reversible assumption.] | review-when: [Condition.]

## Open Questions

- Q-001 | unknown | owner:user | [Question.] | blocks: [Task or none.]

## Architecture Snapshot

### Components

- ARC-001 | discovered | confidence:high | verified:[commit or unavailable] | evidence:[path:symbol] | [Responsibility.]

### Flows

- FLOW-001 | discovered | confidence:high | verified:[commit or unavailable] | evidence:[path:symbol -> path:symbol] | [End-to-end flow.]

### Invariants

- INV-001 | discovered | confidence:high | verified:[commit or unavailable] | evidence:[path:symbol or command] | [Behavior that must remain true.]

### External Systems

- None

### Verification Commands

- V-001 | discovered | evidence:[manifest or documentation path] | [Command.]

## Current Task

Task-ID: none
Status: idle
Goal: None
Scope: None
Acceptance-Criteria:
- AC-001 | [Observable behavior.] | verify:[Command, test, or inspection.]
Permissions:
- may-edit: false
- may-migrate-data: false
- may-deploy: false
Out-of-Scope:
- None

## Last Reconciliation

Result: none
Evidence:
- None
Remaining-Risks:
- None

## Revision Log

- r1 | [RFC3339 timestamp] | source:user | Created initial contract.
```

## Ownership Rules

| Information | May propose | Must confirm | File writer |
|---|---|---|---|
| Goal, users, success signals | Talker or user | User | Talker |
| Scope and constraints | Talker, user, or Worker | User for consequential changes | Talker |
| Active decisions | Talker or user | User | Talker |
| Rejected and superseded decisions | Talker | User when product behavior changes | Talker |
| Assumptions | Talker, Explorer, Worker, or Reviewer | No, but label visibly | Talker |
| Open questions | Any role | User closes business questions | Talker |
| Architecture facts | Explorer or Worker | Repository evidence | Talker |
| Verification commands | Explorer or repository docs | Repository evidence | Talker |
| Current task | Talker | User only when consequential ambiguity remains | Talker |
| Reconciliation evidence | Worker, Reviewer, Git, tests, runtime | Deterministic evidence | Talker |

Explorer, Worker, and Reviewer never edit `.talker/project.md` directly. They
return proposed updates through the handoff contracts. Talker reconciles and
writes one update.

## State Labels

- `confirmed`: The user explicitly accepted the item.
- `discovered`: Repository or tool evidence supports the item.
- `assumed`: A reversible default is being used temporarily.
- `unknown`: The answer is unresolved.
- `rejected`: The option was considered and intentionally declined.
- `superseded`: A newer confirmed decision replaced the item.
- `stale`: The supporting evidence may no longer describe the repository.

Never promote `assumed` or `discovered` to `confirmed` without user approval.

## Revision and Freshness Rules

1. `Revision` is a monotonic integer.
2. Increment it once for each accepted contract write, regardless of how many sections change.
3. Add one matching Revision Log entry in the same write.
4. Record the expected revision in every Task Contract.
5. Before writing, reload the file. If its revision differs from the expected revision, stop and reconcile instead of overwriting.
6. `Last-Verified-Commit` records the Git commit used for the architecture snapshot. Use `unavailable` outside Git.
7. Mark an architecture item `stale` when its evidence file changed, its verified commit is no longer relevant, or current evidence contradicts it.
8. A changed repository commit does not automatically make every architecture item stale; recheck only relevant evidence.
9. Clear or replace Current Task only during reconciliation, cancellation, or explicit task replacement.
10. Current Task status is one of `idle`, `planned`, `active`, `partial`, `blocked`, `complete`, or `cancelled`.
11. IDs are stable and monotonic within their prefix. Never reuse an ID removed or moved to Rejected or Superseded.

## Evidence Rules

Technical facts require at least one of:

- A repository path plus symbol or line reference.
- A configuration, manifest, schema, or migration path.
- A command plus its relevant result.
- Runtime or test evidence.

Use confidence:

- `high`: Directly established by code, configuration, schema, or executed command.
- `medium`: Supported by multiple indirect facts but not executed or traced end to end.
- `low`: Plausible inference requiring confirmation.

Low-confidence facts cannot justify a destructive, security-sensitive,
data-changing, or irreversible action.

Do not store raw logs, chain-of-thought, secrets, credentials, access tokens,
or unnecessary personal information in the contract.

## Update Procedure

1. Load the latest contract and note its revision.
2. Collect proposed updates from the user and agent reports.
3. Separate confirmed decisions, discovered facts, assumptions, unknowns, rejected options, and stale facts.
4. Show consequential decision changes to the user before writing.
5. Reload and compare the revision immediately before writing.
6. Apply the smallest coherent update.
7. Increment Revision and append the Revision Log entry.
8. Report exactly what changed and what remains uncertain.

Do not rewrite unrelated sections for formatting or wording alone.
