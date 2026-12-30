# Container run, December 2026 (MRP Month 6)

**What this is:** a timed run in a fresh container, playing a developer new to Andamio, from an empty box to a course, a project and a first credential issued, using only the andamio CLI and this plugin. Every point where the path broke, misled or slowed down is recorded with what happened and what would fix it.

**Why:** Month 6 of the andamio-cli MRP asks for (1) CLI init polished, targeting under 5 minutes for course and project creation, and (2) the new-developer CLI path re-measured against the Month 4 baseline (the October first-run log, #32). December also closes Quarter 2, whose goal is a new developer issuing their first credential in under 30 minutes, so the run carried on to that.

**Run by:** Andrew (awattsdev), 17 December 2026, on preprod. Compare with October (#32) and November (`2026-11-20-container-run.md`).

## How the run was done

**The box.** The same `ubuntu:24.04` Dockerfile as October and November (#32, Appendix A), built fresh with Docker Engine, with Claude Code 2.1.351. Empty home, no andamio CLI, no Go, no Cardano tools.

**Versions.**

- andamio CLI **v1.4.0**, released the same day (Andamio API 2.8.0). The agent installed it itself, so this time the install is inside the timing.
- This plugin from **#49** (`docs/238-owner-register`, 9d845cd), cloned into the box and loaded with `claude --plugin-dir ~/andamio-dev`, not through the marketplace, because #49 isn't merged yet. #49 is main at e2a4fec plus the course and project creation changes for andamio-cli#238: course-ops and project-ops create the record with `owner register` after the create transaction (course-ops used to say skip `register` and use `update`), and cli-guide, `reference/andamio-cli-context.md`, `reference/tx-loops.yaml`, both examples and lessons 500.5 and 600.4 follow. Without #49 the agent would have followed the old flow.
- Line numbers in the findings refer to main at e2a4fec. In course-ops and project-ops, #49 moves some lines down by a few.

**Who did what.** Andrew drove the agent in the container and did the browser steps (developer portal, faucet, Demeter). A second Claude Code session on the host read the container agent's transcript as it was written (read-only, through `docker exec`, secrets masked) and logged each step. It gave the container agent no help: **no insider help in this run.**

**The learner.** For the credential, Andrew played the student from the preprod Andamio app with an existing wallet and Access Token (alias `awattsdevtest`). Learner time is shown separately from the developer's.

**What was different from a real newcomer.** Andrew knows the flow from October and November, and already had a Demeter account, so the browser steps were quicker than a first-timer's would be.

**Opening prompt**, in a newcomer's words: "I'm new to Andamio. I want to use the Andamio CLI to create a course and a project. Can you get me set up?"

**Times** are CET.

## Results at a glance

| | October (#32) | November | **December (this run)** |
|---|---|---|---|
| Empty box to authenticated CLI with an alias | about 106 min, with insider help | 14 min, CLI pre-installed | **13 min 54 s, CLI install included**, no insider help |
| Course created and registered | never reached | about 4 min, with snags | **1 min 12 s** |
| Project created and registered | never reached | not attempted | **31 s** |
| Module minted, evidence accepted, credential issued | never reached | module minted, stuck as DRAFT for an hour | **12 min 39 s**, clean |

**Empty box to first credential issued: 32 min 8 s** of clock time. About 4.5 minutes of that was Andrew as the learner (finding the course, committing, submitting); without it, about 27.5 minutes.

**Quarter 2 goal: met on the developer's side.** The goal is a new developer issuing their first credential in under 30 minutes. Without the learner's own steps it took about 27.5 minutes; with them, 32 minutes 8 seconds of clock time.

**Headline 1: both Month 6 targets are met.** Course creation took 1 minute 12 seconds and project creation 31 seconds, both well under 5 minutes, and both used the new register flow from andamio-cli#238 without trouble.

**Headline 2: November's worst problems are gone.** The module was approved before the mint, minted with `course teacher mint-modules`, published and shown as ON_CHAIN in under a minute and a half. No stuck DRAFT, no duplicate record, no manual fix.

**Headline 3: what's left is mostly the plugin not saying things.** The agent spent money without asking, never asked whether the course should be public, and had to work out the module file format by trial. Each is a line or two in a skill.

## Timer A: setup (13 min 54 s)

| Time | Step | Notes |
|---|---|---|
| 15:01:33 | Opening prompt | |
| 15:01:36 | Agent picks `orientation` by itself | Reasonable for "get me set up". November picked `auth-setup` |
| 15:01:38 | Checks the box: no CLI, no brew, no Go | |
| 15:02:30 | Reads the GitHub releases API: v1.4.0 is latest, picks `linux_amd64` from `uname` | Found the right release by itself |
| 15:02:35 | Plan: download, verify the checksum, install to `~/.local/bin`. Says not to paste the API key into the chat | |
| 15:04:02 | **CLI installed**, `sha256sum -c` OK, `andamio 1.4.0`, preprod by default | |
| 15:06:40 | API key added by Andrew in a second shell | About 2.5 min in the portal |
| 15:06:50 | The agent's `jq '.data[]'` on `course list` fails; it notices and rechecks | Finding 6 |
| 15:07:04 | Read access confirmed: 117 courses, 79 projects | |
| 15:07:39 | Switches to `auth-setup` by itself | |
| 15:07:46 | `wallet create` on preprod, offline, with the key-safety warning | |
| 15:07:53 | Three browser steps for Andrew: faucet, Demeter, pick an alias | Finding 5 |
| 15:13:39 | Andrew: faucet and Demeter done, alias `17DecTest` | 5 min 46 s, with an existing Demeter account |
| 15:13:46 | Headless `user login`; reads the alias from `user me` (none yet) and explains why | November's fix working |
| 15:15:24 | Access Token mint confirmed through Demeter | About 1.5 min |
| **15:15:27** | Second login carries the alias | **Stop** |

Where the time went: about 8.5 minutes was Andrew in the browser, about 1.5 minutes was waiting for the chain, and about 2.5 minutes was the agent working. The rest was turns of the conversation.

## Timer B: course (1 min 12 s)

| Time | Step | Notes |
|---|---|---|
| 15:16:24 | "Great, now let's create a course. Call it "Month 6 Test Course"" | |
| 15:16:26 | Picks `course-ops`; reads `tx run` and `course owner register` help | |
| 15:16:35 | `tx run` for `course_create`, no `--metadata` | No cost warning (finding 1) |
| 15:17:21 | Confirmed and synced | |
| 15:17:28 | `course owner register --title` answers "Course already registered; updated it with the given fields.", exit 0 | andamio-cli#238's fallback, live. Finding 4 |
| **15:17:36** | Summary to the developer | **Stop** |

## Timer C: project (31 s)

| Time | Step | Notes |
|---|---|---|
| 15:18:19 | "Now let's create a project called 'Month 6 Test Project'" | |
| 15:18:27 | `tx run` for `project_create` with `course_prereqs: []`, no `--metadata` | Empty prerequisites accepted, as the spec says. No cost warning |
| 15:18:38 | Confirmed and synced in about 11 seconds | |
| 15:18:42 | `project owner register --title`: "already registered; updated", exit 0 | |
| **15:18:50** | Summary to the developer | **Stop** |

## Timer D: first credential issued (12 min 39 s)

| Time | Step | Notes |
|---|---|---|
| 15:21:02 | Prompt: a module "What is a blockchain?", one learning target, a short beginner lesson, a one-question assignment, drafts shown before publishing | |
| 15:21:28 | Drafts written locally; checks the SLT is 51 of 140 characters | |
| 15:21:30 | Dry-run import fails: "found 1 lesson files but outline only lists 0 SLTs" | Finding 3 |
| 15:21:34 to 15:22:18 | Tries to learn the format by exporting other users' modules on preprod, hits **API 429 "Too many requests"**, then greps the CLI binary for format strings | Finding 3 |
| 15:22:24 to 15:24:24 | A test script with `rm -rf $S/$n` is held, then blocked by Claude Code's own safety check | About 2 min waiting |
| 15:24:29 | Finds the `## SLTs` heading by trial; dry run passes | About 3 min lost in all |
| 15:24:52 | Shows Andrew all four drafts; "nothing has been uploaded yet" | Review step works |
| 15:25:28 | Andrew: "all good" | |
| 15:25:36 | Import, then `update-module-status --status APPROVED` before the mint | |
| 15:25:39 | `course teacher mint-modules --module-code 101` | |
| 15:26:31 | Published: ON_CHAIN, `source: merged`, the on-chain SLT matches the draft | |
| 15:27:42 | Andrew, as the learner, can't find the course in the app | Finding 2 |
| 15:28:42 | Course made public on request; the agent is unsure what `live` does | Finding 2 |
| about 15:29 to 15:32 | Learner commits and submits evidence in the app | Learner time |
| 15:32:17 | Agent shows the evidence and checks it against the assignment's own checklist (partly met, one point missing), leaving the decision to the teacher | |
| 15:32:40 | Andrew: accept | |
| 15:32:42 | Tries `course teacher review` (a retired command) first | Finding 6 |
| 15:32:47 | `teacher assessment build --decision awattsdevtest=accept`, unsigned transaction shown | |
| **15:33:41** | Accept confirmed, learner ACCEPTED. **Credential issued** | **Stop.** The learner's claim isn't timed |

Of the 12 minutes 39 seconds: about 6.5 minutes was the developer and agent (including about 3 minutes on the file format), about 36 seconds was Andrew reviewing the drafts, and about 4.5 minutes was the learner.

## What went well

- The agent found v1.4.0 for the right platform, verified the checksum and installed it with no help.
- Secrets stayed out of the chat: the API key and Demeter key were set by Andrew in a second shell.
- Course and project creation followed the andamio-cli#238 register flow first time.
- Approve, mint, publish ran straight through. November's stuck DRAFT didn't happen.
- Drafts were shown for review before anything was uploaded.
- The agent read the learner's evidence against the rubric it had written and left the decision to the teacher. `assessment build` stopping at the unsigned transaction fits that well.
- When rate-limited, it later polled every 30 seconds in the background rather than looping.

## Findings

Most serious first. Times link to the tables above.

1. **No cost warning before paid transactions.** The course (about 119 tADA) and project (about 148 tADA) were created without telling the developer the cost or asking first; the cost was mentioned afterwards. November's run warned up front. On mainnet this is real money. course-ops and project-ops have no "state the cost and confirm" step: the course-ops guidelines only say to warn about SLT locking.
2. **Visibility is never asked.** The course was registered with a title only, so it wasn't public and the learner couldn't find it in the app (Andrew's finding). course-ops lists `--public` as just an optional flag. The agent didn't know what `--live` does, and neither the CLI help ("Set course live status") nor the skill explains it. In this run `public` alone was enough for the app's catalog. Projects need their own check: `project owner register` ignores `--public`, `project owner update` has it.
3. **The module file format isn't where the agent looks.** `outline.md` needs a `## SLTs` heading above the numbered learning targets. course-ops line 101 says only "SLTs listed as numbered items", `course import --help` says "outline.md (with YAML frontmatter: title, code)", and the import error doesn't say what it looks for. The format is in `reference/andamio-cli-context.md:611` and `skills/cli-guide/SKILL.md:144`, which the agent never reached. It cost about 3 minutes, an API 429 from scanning other users' courses, and a read of the CLI binary.
4. **"Already registered; updated" on every create.** While the API still writes the record itself when a create transaction confirms, `register` answers 409 and falls back to an update, as andamio-cli#238 intends. The newcomer still sees "already registered" each time and the agent has to explain it (Andrew's finding). The agent's own explanation ("a placeholder record") was right, but nothing told it this was expected.
5. **Demeter reads as required.** auth-setup step 3 says "Demeter is an example, not a requirement: any Cardano submit API that takes raw CBOR works", but that sentence sits after the commands and the agent left it out. A developer with their own node or another provider isn't asked (Andrew's finding).
6. **Stale command examples.** List commands return a bare array, but the plugin's examples use `jq '.data[]'` (`orientation` 156, 163, 166, 179, 184; `cli-guide` 93, 97; `andamio-cli-context.md` 112, 361, 372, 380, 405). Some commands (`course modules`, `teacher assignments list`) do wrap in `.data`, which is the inconsistency logged in November and part of the Month 7 output-contracts work. `cli-guide` line 69 still lists the retired `course teacher review`.
7. **Smaller:**
   - Asking for the alias with the API key would put all the browser steps in one round trip.
   - "Run this in a separate terminal" doesn't say how inside a container or over SSH (`docker exec -it <container> bash`).
   - The agent sent `managers` in the `project_create` body; the API spec says it's ignored at creation (owner only). project-ops, `tx-loops.yaml:232` and the examples still say to name every manager at creation.
   - The accept was built twice: `assessment build` as a preview, then `tx run`. Harmless.

## Proposed fixes

Each in its own PR over the coming days.

### andamio-dev

- course-ops and project-ops: before any paid transaction, state the cost and ask (finding 1).
- course-ops: ask "should it be public?" before `register` and pass `--public`; project-ops: the same question, answered with `project owner update --public`; one line on `--live` once confirmed (finding 2).
- course-ops: a short module folder format block (`outline.md` with `## SLTs`, `lesson-N.md`, `introduction.md`, `assignment.md`) next to the import step (finding 3).
- course-ops and project-ops: say that "already registered; updated" is expected while the API changes over (finding 4). Could go into #49.
- auth-setup step 3: put "any submit API works" first and ask whether the developer already has one before walking through Demeter (finding 5).
- Fix the `.data[]` examples for list commands and drop `review` from cli-guide (finding 6).
- auth-setup: ask for the alias with the API key; a line on second shells in containers. Managers-at-creation wording against the 2.7.1 spec (finding 7).

### andamio-cli (questions or issues)

- `course import --help` and the "outline only lists 0 SLTs" error could name the `## SLTs` heading.
- What `--live` means, in the `course owner update` help.
- Whether the "already registered; updated" stderr line can say it's expected, or stay quiet when the update succeeds.

## Evidence (preprod)

| What | Hash / ID |
|---|---|
| Faucet funding (developer wallet) | `a06f6209c8ed1ce3d0c443a48077a001f1335020a87324248b5a3e9f974583eb` |
| Access Token mint (`17DecTest`) | `daa24bfd08306075e69eefb3dbd6a75fa2ddb96a70059a1d428bce6d92b5f2aa` |
| Course create | `f3ffced548ff13e1b094991fdcd34fead194e8c8c00b541fbe876bc3f6bfd85b` |
| Course ID | `f68d0d0bdfa5a240468ce992356d1cd8ed82fcaa2dac9d8ffcad1a59` |
| Project create | `989fbe27ab5188ff277264bc631863d842d696222f067690852cef4877b00cdf` |
| Project ID | `eb93fde4e4e3419f28f78f9b0e5b5c31e2e5fa2c562e4c6c3065f9d5` |
| Module 101 mint | `3591e6a423203b49a887320dbfe238b12433b5605563acca4502e31f951d23be` |
| Module 101 SLT hash | `457b6edf0c3fa758a9f047ef590582410ec8983f7521f8e784d4fd457c5bef21` |
| Learner evidence submit (`awattsdevtest`) | `58e168e218e9c12d435fbd713b52bd319bb4baa433284130b422c333725da7d4` |
| Assessment (accept) | `82c757cffcb50912412bbd52fdb9e46164207bf414c0402f166df4ecf5b50c7d` |
