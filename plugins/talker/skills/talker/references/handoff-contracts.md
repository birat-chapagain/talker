# Agent Handoff Contracts

## Contents

1. Shared rules
2. Investigation handoff
3. Task contract
4. Completion handoff
5. Status and stop rules

## Shared Rules

Every handoff must be bounded, attributable, and concise.

- Include `task_id` and `project_revision`.
- State the allowed scope and prohibited actions.
- Separate facts, assumptions, recommendations, and unknowns.
- Require evidence for technical claims.
- Return summaries and evidence, not raw logs or hidden reasoning.
- Never grant permissions that the user or parent session did not grant.
- Never silently change the Project Contract.
- Use `unavailable` rather than inventing missing evidence.

## Investigation Handoff

Talker sends this to a read-only Explorer when repository facts are required.

### Request

```yaml
kind: investigation_request
task_id: reservation-cancellation
project_revision: 12
question: What must change to support customer cancellation?
scope:
  include:
    - cancellation entry points
    - authorization
    - reservation state
    - capacity release
    - notifications
    - tests
  exclude:
    - implementation
known_constraints:
  - customers do not need accounts
  - capacity changes must be atomic
required_output:
  - current behavior
  - end-to-end execution path
  - existing patterns
  - shared callers
  - invariants
  - risks
  - missing facts
  - recommendation
evidence_required: true
writes_allowed: false
stop_when:
  - evidence is contradictory
  - required paths are inaccessible
```

### Explorer Report

```yaml
kind: investigation_report
task_id: reservation-cancellation
project_revision: 12
status: complete | partial | blocked | failed
current_behavior: ""
execution_path:
  - step: ""
    evidence: "path:symbol"
findings:
  - claim: ""
    state: discovered | assumed | unknown | stale
    confidence: high | medium | low
    evidence:
      - "path:symbol or command result"
shared_callers: []
invariants: []
risks: []
missing_facts: []
recommendation: ""
writes_performed: false
```

Talker rejects the report when `writes_performed` is true, a central technical
claim has no evidence, or the report hides a blocking unknown behind a confident
recommendation.

## Task Contract

Talker sends this to the single Worker after investigation and any required
user decision.

```yaml
kind: task_contract
task_id: reservation-cancellation
project_revision: 12
request_class: ADD
goal: Let a customer cancel without creating an account
scope:
  include:
    - secure cancellation link
    - reservation state transition
    - capacity release
    - staff notification
  exclude:
    - customer accounts
    - payment refunds
constraints:
  - preserve existing branding
  - release capacity atomically
relevant_architecture:
  - claim: AvailabilityService owns capacity changes
    evidence: src/services/availability.ts:release
acceptance_criteria:
  - id: AC-001
    behavior: A valid secure link cancels one eligible reservation
    verification: focused automated test
  - id: AC-002
    behavior: Capacity is restored exactly once
    verification: repository or service test
permissions:
  may_edit: true
  may_migrate_data: false
  may_deploy: false
required_checks:
  - smallest relevant automated test
  - existing repository-required validation
stop_when:
  - project revision changed
  - scope requires a prohibited action
  - evidence contradicts a listed invariant
  - a consequential product decision is missing
```

The Worker may choose reversible implementation details that follow existing
project conventions. It may not broaden scope, replace confirmed decisions, or
reinterpret acceptance criteria without returning a blocked report.

## Completion Handoff

The Worker supplies implementation evidence. Talker then gives a read-only
Reviewer the original Task Contract, the Worker report, the diff, and check
results. The Worker and Reviewer produce their sections independently; Talker
combines them and performs reconciliation.

```yaml
kind: completion_handoff
task_id: reservation-cancellation
project_revision: 12
worker:
  status: complete | partial | blocked | failed
  summary: ""
  changed_files: []
  checks:
    - command: ""
      result: passed | failed | unavailable
      evidence: "relevant output summary"
  criteria:
    - id: AC-001
      result: passed | failed | unverified
      evidence: "path, test, or runtime result"
  discovered_facts: []
  new_assumptions: []
  remaining_risks: []
  proposed_contract_updates: []
reviewer:
  status: accept | reject | incomplete
  scope_respected: true | false
  criteria:
    - id: AC-001
      verdict: supported | unsupported | contradicted
      evidence: "path, diff, test, or runtime result"
  regressions: []
  missing_tests: []
  unsupported_claims: []
talker_reconciliation:
  final_status: complete | partial | blocked
  contract_revision_written: 13 | none
  remaining_questions: []
```

Talker marks the task complete only when:

- Every required acceptance criterion is supported.
- Required checks passed or an explicit user-approved alternative exists.
- The Reviewer found no unresolved contradiction or scope violation.
- The Project Contract revision still matches the expected revision.
- Remaining risks are visible and do not invalidate the requested outcome.

## Status and Stop Rules

Use these statuses consistently:

- `complete`: Required output exists with sufficient evidence.
- `partial`: Useful work exists, but at least one criterion remains unresolved.
- `blocked`: Progress requires authority, information, access, or a project decision not currently available.
- `failed`: An attempted deterministic operation failed and no valid fallback completed the requirement.

An agent must stop and return control when:

- Continuing would exceed scope or permission.
- The expected Project Contract revision changed.
- A security, data-loss, migration, deployment, or irreversible action lacks approval.
- A confirmed decision conflicts with the requested action.
- Required evidence is inaccessible or contradictory.

Ordinary reversible implementation choices are not blockers.
