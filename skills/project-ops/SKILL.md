---
name: project-ops
description: Project lifecycle guidance — create projects, manage tasks, handle contributors, fund treasury, and issue credentials. CLI-first with API alternatives.
license: MIT
compatibility: Requires the Andamio CLI for most operations. Install via brew install andamio-platform/tap/andamio.
metadata:
  author: Andamio
  version: 0.1.0
---

# Skill: Project Ops

## Description

Guides developers through the complete project lifecycle on Andamio. Projects are Cardano-native task management systems with on-chain treasury, escrow-based task rewards, and verifiable credentials for completed work.

## Instructions

### Path Resolution

Bundled paths in this skill (`specs/`, `reference/`) are relative to the **package root**: the directory two levels above this `SKILL.md`, after resolving symlinks — the one that contains `specs/andamio-api.yaml`. Resolve them from there, never from the current working directory, which is the developer's own project and does not contain these files. From this file, `specs/andamio-api.yaml` is `../../specs/andamio-api.yaml`.

### Pre-Execution Check

1. Read `specs/andamio-api.yaml` for project endpoint details.
2. Read `reference/andamio-cli-context.md` for CLI command reference.
3. Check authentication:

```bash
andamio user status 2>/dev/null
```

If no JWT is detected, redirect to `/auth-setup`.

### Project Lifecycle

#### 1. Create Project

The most complex Andamio transaction. Creates 6 validator UTxOs, a stake account, and mints 6 tokens.

**Cost**: ~148 ADA with one manager (100 ADA service fee + ~47 ADA in deposits, stake registration and tx fee). The treasury is funded separately — see step 4. See /cost-estimator for the breakdown.

**Via CLI:**
```bash
# Discover your alias
andamio user status --output json | jq -r '.user_alias'

# Build the transaction
andamio tx build /v2/tx/instance/owner/project/create \
  --body '{
    "alias": "my-alias",
    "managers": ["manager1", "manager2"],
    "course_prereqs": [["<56-hex-course-id>", ["<64-hex-slt-hash>"]]]
  }' \
  --output json
```

**Course prerequisites**: `course_prereqs` is an array of `[course_id, [slt_hash, ...]]` tuples, not objects. A contributor must hold those course credentials before they can commit to a task.

**Treasury**: created with a 5 ADA reserve and no task funds. Fund it with `treasury_fund` (step 4) before publishing tasks.

**Planning tip:** Set all initial managers at creation — adding managers later costs ~10.3 ADA each.

**Off-chain record**: once the transaction is registered and confirms, the API registers the project. Set its title and description with `andamio project owner update --project-id <id> --title "..."`. There is no off-chain create step: `POST /v2/project/owner/project/create` is removed. For a project on chain that has no record, use `andamio project owner register`.

#### 2. Create Tasks

Tasks lock reward amounts in escrow until assessed.

**Via CLI:**
```bash
# Create a task with title and reward
andamio project task create <project-id> \
  --title "Build API integration" \
  --lovelace 50000000 \
  --expiration 2026-06-01

# Create with rich content from Markdown file
andamio project task create <project-id> \
  --title "Design review" \
  --lovelace 25000000 \
  --expiration 2026-07-01 \
  --content-file task-description.md
```

**Cost**: Task reward + ~0.43 ADA tx fee. The reward is locked in escrow until the task is assessed.

**Via API:**
```
POST /v2/tx/project/manager/tasks/manage
Auth: API Key + JWT
Body: {
  alias,
  project_id,
  contributor_state_id,
  tasks_to_add: [
    { project_content, expiration_posix, lovelace_amount, native_assets: [] }
  ],
  tasks_to_remove: [],
  deposit_value: [["lovelace", <total_reward_lovelace>]]
}
```
All three of `tasks_to_add`, `tasks_to_remove`, and `deposit_value` are required even when empty/zero. `contributor_state_id` identifies the manager's on-chain contributor state UTxO (managers hold a contributor state the same way contributors do).

**Link each task record to its on-chain task** (required before contributors join). A confirmed `tasks_manage` writes nothing to the task records. Publishing a task means setting its hash and `APPROVED`:
```
POST /v2/project/manager/tasks/batch-status
Auth: API Key + JWT
Body: {
  contributor_state_id,
  tasks: [{ index, set_task_hash: "<64-hex task hash>", status: "APPROVED" }]
}
```
Do it before submitting `tasks_manage` (hash from `andamio project task compute-hash`) or after it confirms (hash from `andamio project tasks <project-id> --output json`); find each `index` with `andamio project task list`. `status` takes only `DRAFT` or `APPROVED`: the API reads `ON_CHAIN` and `EXPIRED` from the chain. A task already on chain can't go back to `DRAFT` or change its hash; that item comes back `success: false` while the others apply. There is no CLI command for this step in andamio-cli 1.1.2.

**Bulk task management:**
```bash
# Export tasks to Markdown files
andamio project task export <project-id>

# Edit tasks locally, then import
andamio project task import <project-id> --dry-run  # Preview changes
andamio project task import <project-id>             # Apply changes
```

#### 3. Contributor Flow

Contributors join projects, commit to tasks, submit work, and claim credentials:

1. **Commit to task** (~2.8 ADA the first time: ~0.54 ADA fee + ~2.3 ADA locked):
   ```
   POST /v2/tx/project/contributor/task/commit
   Body: { alias, project_id, contributor_state_id, task_hash, task_info }
   ```
   First commit mints a contributor-state token and locks ~2.3 ADA, returned at claim. The commitment reads `COMMITTED` once the transaction is on chain. Commitment status is read from the chain on every request, so there are no `PENDING_TX_*` states; see `reference/status-enums.md`. The `task_hash` is the 64-char Blake2b-256 of the on-chain task datum; discover it via `andamio project tasks <project-id> --output json` or andamioscan. `task_info` is free-form text, max 140 chars.

2. **Submit work** (on-chain evidence update, ~0.3 ADA):
   ```
   POST /v2/tx/project/contributor/task/action
   Body: { alias, project_id, project_info }
   ```
   This endpoint is **dual-purpose**: with `project_info` it updates evidence on-chain; **without** `project_info` it triggers a leave-project action. Presence of the field determines the action.

3. **Manager assesses** (~0.35 ADA):
   ```
   POST /v2/tx/project/manager/tasks/assess
   Body: {
     alias,
     project_id,
     contributor_state_id,
     task_decisions: [{ alias, outcome: "accept" | "refuse" | "deny" }]
   }
   ```
   - `"accept"` — submission passes; contributor can claim credential.
   - `"refuse"` — "try again"; evidence is cleared; contributor resubmits via a new commit TX.
   - `"deny"` — **permanent expulsion**. Contributor state reverts to uncommitted and treasury assets are clawed back. Terminal.

   > ⚠ **DenyProject indexer gap (as of 2026-04-04):** andamioscan only indexes Accept (constructor 0) and Refuse (constructor 1). A `deny` outcome lands on-chain but is silently ignored by the indexer, so it will not currently show up in platform views. Confirm the indexer handles Deny before relying on it in production.

4. **Claim credential** (net gain — +5.64 ADA for a 5 ADA reward at the default rate):
   ```
   POST /v2/tx/project/contributor/credential/claim
   Body: { alias, project_id, contributor_state_id }
   ```
   Mints credential NFT, burns contributor-state, pays the reward and returns the ADA locked at commit. Charges `max(1 ADA, commission_rate × reward)` as a service fee to the serviceFeeRecipient. Default commission is 5%; tier-upgradeable. The commitment moves to `REWARDED`.

#### 4. Fund Treasury

Add ADA to the project treasury at any time:

```
POST /v2/tx/project/user/treasury/add-funds
Auth: API Key + JWT
Body: { alias, project_id, deposit_value: [["lovelace", 100000000]] }
```

Amounts are in lovelace. Funds are locked in the on-chain treasury and available for task rewards. The `deposit_value` of each `tasks_manage` transaction is also paid from the manager's wallet into the treasury.

#### 5. Manage Managers

```
POST /v2/tx/project/owner/managers/manage
Auth: API Key + JWT
Body: { alias, project_id, managers_to_add: [alias], managers_to_remove: [alias] }
```

Each manager added costs ~10.35 ADA (10 ADA service fee + tx fee); removing one costs only the tx fee (~0.24 ADA).

#### 6. Blacklist Management

Exclude contributors from the project:

```
POST /v2/tx/project/owner/contributor-blacklist/manage
Auth: API Key + JWT
Body: { alias, project_id, aliases_to_add: [alias], aliases_to_remove: [alias] }
```

Costs ~0.34 ADA. Use when a contributor needs to be removed from participation.

### Key Concepts

**Treasury system**: On-chain ADA pool that funds task rewards. Starts with a 5 ADA reserve at creation; funded through add-funds and the `deposit_value` of `tasks_manage`.

**Task escrow**: When tasks are created, the manager pays their reward amount (`deposit_value`) into the treasury, where it is locked for the task. When tasks are assessed (pass), escrow releases to the contributor. When tasks are deleted, escrow returns to treasury.

**Contributor state**: On-chain token that tracks a contributor's participation. Minted on first task commit (~2.3 ADA locked). Burned when credential is claimed (the locked ADA comes back).

**Credential NFT**: Permanent on-chain proof of contribution. Minted to the contributor's wallet when they claim after completing assessed tasks.

### Querying Project Data

**Via CLI:**
```bash
# List projects
andamio project list --output json

# Get project details
andamio project get <project-id> --output json

# List tasks
andamio project task list <project-id> --output json

# Get specific task
andamio project task get <task-index> --project-id <project-id> --output json
```

**Via Andamioscan** (on-chain verification):
```
GET /api/v2/projects                              # All projects
GET /api/v2/projects/{id}/details                  # Project aggregate
GET /api/v2/projects/{id}/contributors/{alias}/status  # Contributor progress
```

### Offer Next Steps

- "Want to estimate costs for your project?" → `/cost-estimator`
- "Need to set up authentication?" → `/auth-setup`
- "Want to manage a course instead?" → `/course-ops`
- "Hit an error?" → `/troubleshoot`

### Guidelines

- Always mention the treasury deposit requirement when creating projects
- Explain that task rewards are locked in escrow — this is real ADA commitment
- Highlight that credential claims are net positive for contributors
- Default to CLI for task management (create, export, import)
- Show API for transaction operations (create project, assess tasks)
- Lovelace conversions: always clarify 1 ADA = 1,000,000 lovelace
