---
name: course-ops
description: Course lifecycle guidance — create courses, add modules, manage teachers, import content, and publish. CLI-first with API alternatives.
license: MIT
compatibility: Requires the Andamio CLI for most operations. Install via brew install andamio-platform/tap/andamio.
metadata:
  author: Andamio
  version: 0.1.0
---

# Skill: Course Ops

## Description

Guides developers through the complete course lifecycle on Andamio. Defaults to CLI-based workflows (simpler), with API alternatives for each step.

## Instructions

### Path Resolution

Bundled paths in this skill (`specs/`, `reference/`) are relative to the **package root**: the directory two levels above this `SKILL.md`, after resolving symlinks — the one that contains `specs/andamio-api.yaml`. Resolve them from there, never from the current working directory, which is the developer's own project and does not contain these files. From this file, `specs/andamio-api.yaml` is `../../specs/andamio-api.yaml`.

### Pre-Execution Check

1. Read `specs/andamio-api.yaml` for course endpoint details.
2. Read `reference/andamio-cli-context.md` for CLI command reference.
3. Check authentication:

```bash
andamio user status 2>/dev/null
```

If no JWT is detected, redirect: "Course operations require wallet authentication (JWT). Let me walk you through that first." Then execute `/auth-setup` inline.

### Course Lifecycle

#### 1. Create Course

A Cardano transaction. Costs ~119.3 ADA with one teacher: a 100 ADA service fee plus ~19 ADA in deposits and tx fee (see /cost-estimator).

**Via API** (Gateway):
```
POST /v2/tx/instance/owner/course/create
Auth: API Key + JWT
Body: { alias, teachers: [alias1, alias2], ... }
```

`alias` is the owner's Access Token alias (the logged-in user), not the course name. The create transaction takes no name: the title is set after it confirms.

The API returns an unsigned transaction. The developer must sign and submit it (see Transaction Flow below).

**After create:** once `tx run --tx-type course_create` reports `updated`, create the course record with `andamio course owner register --course-id <id> --title "..."` (optional: `--description`, `--image-url`, `--public`). The API checks that the caller is the course's on-chain owner. Before you register, ask the owner whether the course should be public (listed in the app). A course that isn't public can't be found by learners in the app, so pass `--public` on `register` unless the owner wants it hidden for now. To change it later: `andamio course owner update --course-id <id> --public`. Don't pass `--metadata title=...` to `tx run`: the API is moving to creating the record only through `register`. If the course is already registered (409), CLI 1.4.0+ updates it with the same fields instead, says so on stderr and exits 0; on 1.3.0 it exits 6, so run `course owner update` with the same flags. Today the API still creates a placeholder record when the create transaction confirms, so expect "Course already registered; updated it with the given fields." on every new course. It's harmless: the title and other fields are on the record. Tell the owner it's expected rather than presenting it as a problem. Change anything later with `andamio course owner update`. A new course shows up in `andamio course owner list`, not in `course list`.

**Planning tip:** Set all initial teachers at creation — adding teachers later costs ~10.3 ADA each.

#### 2. Add Modules

Each module is a Cardano transaction. Costs ~1.86 ADA each (no service fee).

**Via CLI:**
```bash
# Create module shell
andamio course create-module --course-id <course-id> \
  --code 101 \
  --title "Introduction to Andamio" \
  --sort-order 1
```

**Module statuses:**
- **DRAFT** — Can create/update/delete SLTs and lessons
- **APPROVED** — SLTs are locked, can only update lesson content
- **ON_CHAIN** — Fully locked, content hashes committed on-chain

**SLT length:** each SLT is limited to 140 characters on-chain. The CLI doesn't check this before the mint (`create-module`, `import` and `mint-modules --dry-run` all accept longer SLTs; only the mint build refuses), so check the length while drafting.

**Adding an SLT to a module that already has SLTs:** `course import` drops the new SLT and still reports success, and the lesson for it is skipped (andamio-cli bug: existing SLTs are sent with an `slt_index`, see gotcha-005). While the module is DRAFT, delete it with `andamio course teacher delete-module --course-id <id> --module-code <code>`, recreate it with all its SLTs, then import.

#### 3. Import Content

The CLI handles Markdown-to-Tiptap conversion automatically.

**Offer a review first:** when you draft the content, write the module files locally, let the owner read and edit them, and import only once they're happy. SLTs lock at APPROVED, so it's cheaper to fix them before.

**Export existing module (to edit):**
```bash
andamio course export <course-id> 101
# Creates: compiled/<slug>/101/outline.md, lesson-N.md, assignment.md, introduction.md
```

**Edit locally, then re-import:**
```bash
andamio course import <course-id> 101
```

**Bulk import all modules:**
```bash
andamio course import-all <course-id>
```

**File format rules:**
- `outline.md`: YAML frontmatter holds `title` and `code`; the SLTs are numbered items under a `## SLTs` heading. Without the heading the CLI finds no SLTs:
  ```markdown
  ---
  title: What is a blockchain?
  code: "101"
  ---

  ## SLTs

  1. I can explain what a blockchain is in plain words.
  ```
- `lesson-N.md`: `# H1` title, content below. May open with YAML frontmatter holding `video_url` (CLI v1.1.1+): a URL sets the lesson's video, `""` clears it, no key keeps the stored value. Any other key fails the import. The app embeds YouTube links only
- `introduction.md`: `# H1` becomes intro title
- `assignment.md`: `# H1` becomes assignment title

**SLT hash workflow:** `course import` (v0.10.2+) computes the SLT hash (Blake2b-256), but a DRAFT module doesn't store one: the API stores the hash only when the module is set to APPROVED, since a draft's SLTs can still change. The minted module is matched to its record by that stored hash, so approve before you mint:

1. Import content with `--create` (creates a DRAFT module with its SLTs)
2. Approve with the hash (this locks the SLTs): `andamio course teacher update-module-status --course-id <id> --module-code <code> --status APPROVED --slt-hash <hash>`
3. Mint on-chain: `andamio course teacher mint-modules --course-id <id> --alias <teacher-alias> --module-code <code>` (CLI 1.4.0+). On 1.3.0, `tx run /v2/tx/course/teacher/modules/manage --tx-type modules_manage`
4. Publish module: `andamio course teacher publish-module --course-id <id> --module-code <code>`

**Minted from DRAFT by mistake?** The module gets stuck as two records: a `chain_only` one and the DRAFT with an empty `slt_hash`. Run the step 2 command with the module's hash: it merges them and the module shows ON_CHAIN. `register-module` doesn't fix this case (it fails with "slt_hash field is missing or empty"). See gotcha-012.

You can pre-compute the hash without importing:
```bash
andamio course credential compute-hash --slt "Learner can explain..." --slt "Learner can demonstrate..."
andamio course credential compute-hash --file ./compiled/my-course/101/outline.md
```

See `andamio-cli/docs/COURSE-LIFECYCLE.md` for the complete step-by-step workflow.

**Status gotcha:** `register-module` sets status to APPROVED, which locks SLTs. If you need to re-import SLTs after registering, first run: `andamio course teacher update-module-status --course-id <id> --module-code <code> --status DRAFT`

#### 4. Manage Teachers

**Via API:**
```
POST /v2/tx/course/owner/teachers/manage
Auth: API Key + JWT
Body: { alias, course_id, teachers_to_add: [alias], teachers_to_remove: [alias] }
```

Each teacher added costs ~10.3 ADA (10 ADA service fee + tx fee); removing one costs only the tx fee (~0.26 ADA). The governance token tracks the teacher roster on-chain.

#### 5. Student Enrollment Flow

Students interact through the app or API:

1. **Build enrollment tx**: `POST /v2/tx/course/student/assignment/commit` (~2.64 ADA). Its confirmation creates the commitment in `SUBMITTED`.
2. **Submit commitment**: `POST /v2/course/student/commitment/submit`
3. **Update evidence**: `POST /v2/course/student/commitment/update` (~0.33 ADA per update)
4. **Teacher assesses**: `POST /v2/tx/course/teacher/assignments/assess` (~0.27 ADA) — `SUBMITTED` → `ACCEPTED`
5. **Claim credential**: `POST /v2/tx/course/student/credential/claim` (nets +1.65 ADA) — `ACCEPTED` → `CREDENTIAL_CLAIMED`

> There is no off-chain commitment to create first: `POST /v2/course/student/commitment/create` is not in the API (it left in the 2026-07-30 contract sync), and the tx builder in step 1 is the only path. Same story on the project side for `POST /v2/project/contributor/commitment/create`. CLI 1.0 removed the learner and contributor command groups altogether (see `reference/cli-retirements.yaml`): learners and contributors work in the Andamio app, and from the CLI these steps are reachable only through `andamio tx run` / `tx build` on the `/v2/tx/...` endpoints.

#### 6. Publish Module

Status values: DRAFT → APPROVED → ON_CHAIN

- **DRAFT → APPROVED**: Teacher action. Locks SLTs but allows lesson content updates.
- **APPROVED → ON_CHAIN**: Teacher submits the `modules_manage` TX straight from APPROVED. `ON_CHAIN` is read from the chain once the module token is minted; nobody sets it. Fully immutable after this point.
- A teacher can set only `DRAFT` or `APPROVED`. There is no `PENDING_TX` step (API 2.6+: `--status PENDING_TX` answers 400), and a module on chain can't be moved back to `DRAFT`.

```bash
# Check module status
andamio course modules <course-id> --output json | jq '.data[] | {code: .content.course_module_code, status: .content.module_status}'
```

### Transaction Flow

Course operations that modify on-chain state require Cardano transactions:

```bash
# 1. Build (returns unsigned tx hex)
UNSIGNED=$(andamio tx build /v2/tx/instance/owner/course/create \
  --body '{"alias":"<owner-alias>","teachers":["teacher1"]}' \
  --output json | jq -r '.unsigned_tx')

# 2. Sign (returns signed_tx and tx_hash)
SIGN=$(andamio tx sign --tx "$UNSIGNED" --skey payment.skey --output json)
SIGNED=$(jq -r '.signed_tx' <<<"$SIGN")
TX_HASH=$(jq -r '.tx_hash' <<<"$SIGN")

# 3. Submit
andamio tx submit --tx "$SIGNED"

# 4. Register for tracking
andamio tx register --tx-hash "$TX_HASH" --tx-type course_create

# 5. Monitor status until "updated"
andamio tx status "$TX_HASH" --output json

# 6. Create the course record (title etc.); the build response holds course_id
andamio course owner register --course-id <course-id> --title "My Course"
```

### Offer Next Steps

- "Want to estimate costs before proceeding?" → `/cost-estimator`
- "Need to set up authentication?" → `/auth-setup`
- "Want to manage a project instead?" → `/project-ops`
- "Hit an error?" → `/troubleshoot`

### Guidelines

- Default to CLI workflows — they're simpler and handle Tiptap conversion
- Show API alternatives for developers building custom integrations
- Before any Cardano transaction, state its cost and wait for the owner's go-ahead. Don't run `tx run` until they say yes. Creating a course (~119 ADA) is real money on mainnet
- Warn about SLT locking before module status changes
- Check auth before any write operation
