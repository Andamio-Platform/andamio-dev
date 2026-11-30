# Andamio Status Enums — Canonical Reference

> The canonical status vocabulary emitted by the Andamio API. CLI, app, and custom integrations align to these values.

**Source of truth**: `andamio-api` Go code (paths in [Provenance](#provenance)). This doc is hand-curated against that source. If you see drift, the API code wins — file an issue.

**Last synced from API**: 2026-05-14 (project task and task commitment sections: 2026-11-30)

---

## Assignment commitment status

A student's commitment to a course assignment. Lives in `assignment_commitments_v2`.

| Value | Meaning | Transitions to | Retriable | Terminal | Driven by |
|-------|---------|----------------|-----------|----------|-----------|
| `AWAITING_SUBMISSION` | Student has committed but not yet submitted work | `SUBMITTED`, `PENDING_TX_LEAVE` | — | no | Student |
| `SUBMITTED` | Student has submitted; awaiting teacher assessment | `ACCEPTED`, `REFUSED` (via teacher TX) | — | no | Teacher |
| `ACCEPTED` | Teacher accepted the submission | `PENDING_TX_CLAIM` → `CREDENTIAL_CLAIMED` | — | no | Student (claim) |
| `REFUSED` | Teacher refused the submission | `SUBMITTED` (resubmit) | **yes** | no | Student (resubmit) |
| `CREDENTIAL_CLAIMED` | Student has claimed the credential NFT | — | — | **yes** | — |
| `LEFT` | Student left the course before completion | — | — | **yes** | — |
| `PENDING_TX_ASSESS` | Awaiting on-chain confirmation of teacher assessment | `ACCEPTED` or `REFUSED` | — | no | TX state machine |
| `PENDING_TX_CLAIM` | Awaiting on-chain confirmation of credential claim | `CREDENTIAL_CLAIMED` | — | no | TX state machine |
| `PENDING_TX_COMMIT` | Awaiting on-chain confirmation of initial commit | `AWAITING_SUBMISSION` | — | no | TX state machine |
| `PENDING_TX_LEAVE` | Awaiting on-chain confirmation of leave | `LEFT` | — | no | TX state machine |

**State machine** (forward-only, from `commitment_state_healer.go`):

```
AWAITING_SUBMISSION ──submit──> SUBMITTED ──accept──> ACCEPTED ──claim──> CREDENTIAL_CLAIMED
                                          ──refuse──> REFUSED ──resubmit──> SUBMITTED
AWAITING_SUBMISSION ──leave──> LEFT
```

Any state can have a `PENDING_TX_*` intermediate while a TX is in flight.

**Observed on preprod (2026-09-23):** a student's first `assignment_submit` creates the commitment directly in `SUBMITTED` — the enrollment transaction carries the initial evidence, so `AWAITING_SUBMISSION` does not appear on that path. The full happy path ran `SUBMITTED` → `ACCEPTED` → `CREDENTIAL_CLAIMED`. On the project side, `project_join` created the task commitment in `COMMITTED`, then `ACCEPTED` → `REWARDED`.

---

## Task commitment status

A contributor's commitment to a project task. Read from the chain on every request: the API stores only the off-chain evidence, never the status, so there is no in-flight state while a transaction confirms. A read that cannot reach the chain answers 502 instead of a stale status.

| Value | Meaning | Retriable | Terminal | Driven by |
|-------|---------|-----------|----------|-----------|
| `DRAFT` | Evidence saved off-chain; no submission on chain yet | — | no | Contributor |
| `COMMITTED` | Submission on chain; awaiting manager assessment | — | no | Manager |
| `ACCEPTED` | Manager accepted; awaiting reward claim | — | no | Contributor (claim) |
| `REFUSED` | Manager refused; resubmission is allowed | **yes** | no | Contributor (resubmit) |
| `DENIED` | Manager denied — funds return to treasury | — | **yes** | — |
| `REWARDED` | Accepted, then followed by a later submission or a credential claim by the same contributor | — | **yes** | — |
| `ABANDONED` | Contributor left the task | — | **yes** | — |

`PENDING_TX_*`, `SUBMITTED` and `COMPLETE` are never returned for task commitments. `commitment/submit` takes no `pending_tx_hash`; it saves evidence (`201` the first time, `200` when that evidence is already saved) and returns `TaskCommitmentRecord`.

`task_outcome` (`accept`, `refuse`, `deny`) is the manager's decision, once assessed. Both it and `commitment_status` are absent when the chain could not be read.

**Contributor commitment list `on_chain_status`** (lowercase): `pending`, `committed` (awaiting review), `accepted`, `refused`, `denied`, `abandoned`. `submitted` is gone. The lists are built from the chain, so accepted, rewarded and left commitments appear. Saved drafts are listed only when the request names a `project_id`.

**Evidence retention**: saved task evidence is deleted 90 days after its last update once the submission is assessed. Its hash stays on chain.

**Key distinctions**:

- `REFUSED` is **not terminal** — resubmission re-enters the lifecycle (back to `COMMITTED`).
- `DENIED` is terminal. Funds return to treasury.
- `ABANDONED` means the contributor left. It no longer means a first commit that never landed.

---

## Project task status

A task on a project. A task's off-chain record is `DRAFT` or `APPROVED`; whether it is on chain is read from the chain.

| Value | Meaning | Driven by |
|-------|---------|-----------|
| `DRAFT` | Manager is drafting the task | Manager |
| `APPROVED` | Linked to its on-chain `task_hash`; not on chain yet | Manager |
| `ON_CHAIN` | Task is on chain and accepting commitments | Read from the chain |
| `EXPIRED` | Task is on chain and its deadline has passed | Read from the chain |

These four are the `task_status` values in the public contract. `PENDING_TX` and `COMPLETE` are gone.

State transition rules (`POST /v2/project/manager/tasks/batch-status`, items `{index | task_hash, status, set_task_hash}`):
- `status` takes only `DRAFT` or `APPROVED`; there is no `PENDING_TX` or `ON_CHAIN` to send.
- Reaching `APPROVED` requires `set_task_hash` unless the task already holds a hash. Moving back to `DRAFT` keeps the hash.
- `set_task_hash` is the only way to link a task record to its task on chain. A confirmed `tasks_manage` writes nothing to the record, so the manager sets the hash and `APPROVED` (before submitting `tasks_manage`, or after it confirms).
- A task on chain cannot return to `DRAFT`, change its hash, be edited or be deleted. That item fails on its own (`success: false` in `results`) with HTTP 200; the other items are applied.

---

## Course module status

A module published on a course. Lives in `course_modules_v2`.

| Value | Meaning | Driven by |
|-------|---------|-----------|
| `DRAFT` | Teacher is drafting the module | Teacher |
| `APPROVED` | Approved; ready to mint | Teacher |
| `ON_CHAIN` | Module token is on chain; the module is live | Read from the chain |

These three are the values in the public contract (`CourseModuleStatusV2`, API 2.6+). `PENDING_TX`, `ARCHIVED` and `DEPRECATED` are gone.

State transition rules (from API request validators):
- A teacher can set only `DRAFT` or `APPROVED`; anything else answers 400.
- `DRAFT → APPROVED` requires an `slt_hash` in the update request.
- `APPROVED → DRAFT` is refused for a module that is on chain.
- `ON_CHAIN` is never set by hand: mint with `modules_manage` from `APPROVED`, and the API reads it from the chain.

---

## TX lifecycle status

Transaction state machine — **not** a commitment status. Tracks pending Cardano TXs through Redis. Lives in `tx:state:*` Redis keys.

| Value | Meaning |
|-------|---------|
| `pending` | TX submitted; awaiting Andamioscan confirmation |
| `confirmed` | Confirmed on-chain by Andamioscan |
| `updated` | DB API updated with TX data (terminal happy path) |
| `failed` | TX failed (exceeded retries, or submission error) |
| `expired` | TX exceeded TTL (2h confirmation timeout) without confirmation |

Note: These are **lowercase**, distinct from the `UPPERCASE` commitment/module/task statuses.

**Timing constants** (from `tx_state_machine.go`):
- Pending TTL: 24 hours
- Confirmation timeout: 2 hours
- Poll interval: 5 seconds
- Max retries: 5

---

## Common confusion: TX state vs commitment state

Earlier planning notes referenced a "canonical chain" of `registered → submitted → confirmed → updated`. **That chain is not real.** It conflated two state machines:

- **TX lifecycle** (`pending`, `confirmed`, `updated`, `failed`, `expired`) tracks a single Cardano transaction.
- **Commitment status** (`AWAITING_SUBMISSION`, `SUBMITTED`, …) tracks the business state of a student/contributor commitment.

A single commitment may cycle through many TXs (commit, submit, assess, claim) — each with its own `pending → confirmed → updated` lifecycle. The commitment's status updates only after the relevant TX is `updated`.

---

## Provenance

Enums originate in `andamio-api` Go code:

| Enum | Source path |
|------|-------------|
| Assignment commitment | `internal/internal_api/andamio_db_client/client.go:162-174` |
| Task commitment, project task | Public contract (`specs/andamio-api.yaml`): `TaskCommitmentContent`, `ContributorCommitmentItem`, `MergedTaskListItem`, `BatchTaskStatusUpdate` |
| Course module | `internal/internal_api/andamio_db_client/client.go:232-239` |
| TX lifecycle | `internal/common/constants/tx_state_machine.go:8-19` |
| Assignment transitions | `internal/service/commitment_state_healer.go:55-92` |

**Drift mitigation**: This doc is hand-curated. v2 work to either auto-generate from API source at build time, or add a periodic sync check, is tracked separately.

## Cross-links

- CLI surfaces these values in `andamio user dashboard`, `andamio course owner`, `andamio project manager` — see [andamio-cli-context.md](./andamio-cli-context.md).
- App surfaces them in course/project dashboards.
- TX lifecycle is documented in detail in the API OpenAPI spec at `specs/andamio-api.yaml` under `/v2/tx/`.
