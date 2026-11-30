# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Fixed
- `auth-setup` (0.2.0) revised against the first-run friction log (#32): API keys come from `app.andamio.io/api-setup` and need a mainnet Access Token, said up front; key prefixes `ant_pp_`/`ant_mn_`; the free tier's one-key limit (pick preprod, delete in the portal to switch); the Access Token, the two wallets and the submit endpoint explained before any on-chain step; secrets never printed (the pre-check no longer `cat`s the config file); CI no longer relies on an `ANDAMIO_API_KEY` variable the CLI doesn't read; checks only reported when run.
- `auth-setup` after a container run (20 Nov): the attached alias is read from `user me` (`.data.user.alias`), not `user status`, which shows the `--alias` flag even when no token is held; `user me` filtered rather than printed whole; secret commands run in a separate terminal, kept out of shell history; the faucet's Environment field named; no CLI balance command, so an explorer link; `--skey` on the mint.
- `course-ops` after the same run: the create body's `alias` is the owner's alias (the tx takes no name); after create, title via `course owner update`, not `register` (409), found with `course owner list`; the SLT hash workflow now approves with `--slt-hash` before the mint (it said mint from DRAFT, which leaves the module stuck), with the recovery for a module already minted from DRAFT; the 140-character SLT limit; adding an SLT to an existing module (delete and recreate while DRAFT); a review step before import.
- `knowledge/gotchas.yaml`: gotcha-012 (minted while DRAFT, stuck) and gotcha-013 (SLT over 140 characters fails only at the mint build); gotcha-010 doesn't apply once the tx is confirmed.
- `reference/andamio-cli-context.md`: `course owner register` no longer lists `--tx-hash` (ignored since API 2.6.0) and says `tx run` already registers the course.
- README: Prerequisites points to Environments instead of "no real money needed"; Environments says how to switch to mainnet and that an API key needs a mainnet Access Token today.
- `orientation`: API keys come from `app.andamio.io/api-setup` (with a mainnet Access Token), not `preprod.app.andamio.io`, matching `auth-setup`.

### Changed
- `auth-setup` runs everything after the API key on a `.skey`: `wallet create` (or an existing key), faucet, a submit endpoint (Blockfrost preprod, full `/api/v0/tx/submit` URL, with the signup steps spelled out), headless `user login`, the Access Token minted with `tx run`, then a second login that carries the alias. No browser wallet signing after the developer portal, so it works the same in containers and CI. The mainnet Access Token requirement for API keys is described as the current process, which may change. An Issuer key's 403 on build routes is explained as expected (the CLI is for Owners, Teachers and Managers).

### Added
- `auth-setup` picks up a returning developer (expired JWT, no alias yet, existing content, network mismatch) and checks the app template's `.env` against the CLI's network and key.

### Changed
- Project material follows chain-read state (#45). The API reads project task and commitment state from the chain on every request, so lessons 400.5, 600.3 and 600.4, `examples/project-lifecycle.sh`, `reference/status-enums.md`, `reference/tx-loops.yaml`, `reference/andamio-cli-context.md` and `project-ops` no longer describe `PENDING_TX*` states or `pending_tx_hash` for projects. Publishing a task now ends with linking its record: `set_task_hash` and `APPROVED` through `POST /v2/project/manager/tasks/batch-status` (the example script and lesson 600.4 do it with curl; the CLI has no command for it yet). Task commitments read `DRAFT`, `COMMITTED`, `ACCEPTED`, `REFUSED`, `DENIED`, `REWARDED` or `ABANDONED` (the contributor left); `on_chain_status` reads `committed` and `accepted` where it read `submitted`; tasks read `DRAFT`, `APPROVED`, `ON_CHAIN` or `EXPIRED`. Assessed task evidence is deleted after 90 days; its hash stays on chain. `project owner create` points to `project owner update` and `project owner register`. Course-side material is unchanged.
- Public API contract synced to andamio-api `3e821440`: still 75 paths. `POST /v2/project/owner/project/create` is removed and `POST /v2/project/manager/tasks/batch-status` added; `commitment/submit` takes no `pending_tx_hash` and documents its `TaskCommitmentRecord` answer; project status fields declare their enums. Transaction request bodies mark their required fields, and `course/register` documents its 409.
- Public API contract synced to API 2.7.0: 75 paths, 75 operations. Evidence saves no longer send `evidence_hash` (Andamio computes it). A module goes `DRAFT → APPROVED` and is minted from `APPROVED`; there is no `PENDING_TX` step, and the API reads `ON_CHAIN` from the chain. Off-chain project evidence goes through `commitment/submit` with the join transaction's hash. `/v2/keys` and `POST /v2/course/owner/course/create` are no longer in the public contract.
- CLI reference resynced against andamio-cli 1.1.2: `teacher assignments` reads prompts answers (`content.evidence_answers`), writes real CSV and Markdown, and gains `--module-code` and `--wide`. Prompts publishing and export/import are not supported yet (andamio-cli#171).

## [0.2.0] — 2026-09-24

### Added
- `/contribute` skill — a public front door to Andamio's public repos (#8).
- Codex and other Agent Skills hosts: portable skills in `skills/`, discovery through `.agents/skills/`, and a Windows/WSL/Codex setup guide (#2). Skills resolve bundled files relative to each `SKILL.md`, so they work outside a clone (#24).
- CI runs the endpoint-index and CLI-retirement drift checks on every PR (#22).
- Gotchas for a submit URL missing `/tx/submit` and for `create-module`'s `--course-id` flag.

### Changed
- Public API contract synced to the current public artifact: 77 paths; `modules_manage` bodies use `prereq_credential_hashes` (#5, #13, #23).
- CLI reference resynced against andamio-cli 1.1.1, including the CLI 1.0 retirement of the learner and contributor command groups (#4, #10, #20, #21). Lessons no longer teach the retired commands (#26).
- Costs describe the service fees preprod charges, each tied to a measured transaction: 100 ADA to create a course or project, 10 ADA per teacher or manager added, and a commission of max(1 ADA, 5% × reward) at project credential claim (#25).
- Transaction loops 1, 2, 3, 4 and 12 re-validated end to end on preprod; commitment statuses, deposits and fees now match the chain (#15, #25, #27).
- `CLAUDE.md` describes marketplace and clone distribution; the package is not published to npm.

### Fixed
- `examples/course-lifecycle.sh` and `examples/project-lifecycle.sh` run end to end against CLI 1.1.1 and the live API (#27).
- `project-ops` request bodies for add-funds, managers and blacklist; the access-token mint `initiator_data` shape in lessons (#6, #27).
- Reference docs acknowledge that one wallet can hold several access tokens (#19).

### Removed
- The off-chain commitment `create` step from every loop, lesson and example — the API no longer has it, and enrollment creates the commitment (#13, #15, #27).
- A branch README committed by mistake, an empty `.codex` file, and an unreferenced copy of the progress schema under `.claude/skills/learn/`.

## [0.1.0] — 2026-04-14

### Added
- Initial plugin scaffold with 10 skills
- Bundled Gateway API spec (v2), Andamioscan spec (v0.3.0), CLI agent reference
- Cost registry with real transaction cost data
- Seed knowledge base (gotchas, FAQ)
- Skills: orientation, start, explore-api, cli-guide, auth-setup, cost-estimator, course-ops, project-ops, troubleshoot, compound
- "Build on Andamio" course harness (`/learn` skill + instructor/assessor agents); lessons drafted for modules 100–400
