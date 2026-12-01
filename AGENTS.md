# AGENTS.md — MoonCat Name Index

Guidance for anyone changing this repository: maintainers, outside contributors, and AI coding agents. Read `README.md` and the source you plan to change before you start.

## Project overview

`mooncatdao/name-index` is a reproducible index of MoonCat naming events from the original Ethereum MoonCatRescue contract.

It tracks canonical on-chain naming events, derives current names, maintains provisional live data, and generates JSON artifacts used by other applications, including CatMoon and CatLab.

**Stack:** Node.js 22+, JavaScript ES modules, viem, Node's built-in test runner, and GitHub Actions.

## Before you start: sync with `main`

`main` changes often without any pull request. A GitHub Actions workflow (`.github/workflows/publish-naming-events.yml`) pushes data commits to `main` when naming data changes. It runs when a naming webhook arrives and on a 6-hour schedule, and a maintainer can also run it by hand.

- Run `git fetch origin` and start your branch from the latest `origin/main`.
- Fetch again and update your branch from `origin/main` before you open a pull request. Check this even if your branch is only hours old. If `main` moves while your pull request is open, update the branch the way the maintainer asks (rebase or merge) rather than rewriting history on your own.
- If an update conflicts in a generated artifact, do not hand-merge JSON. Resolve the source change, take either side of the generated file so the update can finish, then regenerate the artifact with its script, commit the result, and run the validators.
- Keep unrelated data commits out of your pull request.
- If your change regenerates artifacts, note in the pull request which `origin/main` commit you generated against.

## Working agreement

- Keep changes narrowly scoped to the task.
- Prefer straightforward, maintainable solutions over new abstractions. Follow existing conventions and reuse existing utilities.
- Preserve existing behaviour unless the task explicitly changes it.
- Do not expose secrets, tokens, private environment values, or credentials in code, output, commits, or pull requests.
- Work only inside the repository clone or worktree you were assigned. Do not modify other repositories or shared system configuration.
- Do not access other users' accounts, home directories, or unrelated local projects without explicit authorization.

### Git and pull requests

- Make changes on a branch and open a pull request. **Never push directly to `main`**, and do not merge your own pull request. A maintainer reviews and merges. Merged changes to generated data reach downstream apps that read this repository.
- Do not trigger workflows, repository dispatches, webhooks, deployments, or publishing unless a maintainer explicitly authorizes it.
- Do not change Git remotes or repository settings.
- If a task or maintainer limits what you may do in Git, follow that limit over this file.
- In the pull request description, give a summary, the files changed and why, any behavioural or schema change, the validation commands you ran with their results, anything skipped or failing and why, and open concerns. If AI tools wrote or reviewed part of the change, say so.

## Critical domain invariants

MoonCat naming is a one-time, irreversible operation. A successful, nonblank `CatNamed` event means the MoonCat is named, even when its raw name bytes cannot be decoded into valid text.

Maintain these distinctions:

- `text`: valid decoded UTF-8 name.
- `invalid-utf8`: nonblank name bytes that cannot be decoded as valid UTF-8.
- `leading-null`: nonblank raw name beginning with a null byte.
- `redacted`: explicitly handled redacted name.
- `blank`: all-zero bytes32 value; does not establish a name.

Never treat a nonblank name as unnamed merely because it lacks a displayable `text` value.

Preserve original `nameRaw` data and canonical status information. Do not silently repair, normalize, reinterpret, or replace on-chain values.

Keep the existing redaction behaviour unless the task explicitly changes it.

Do not let multiple nonblank naming assignments for the same CatID silently overwrite one another.

## Canonical and derived data

`data/events.jsonl` is the canonical finalized event history.

Derived artifacts include:

- `data/current-names.json`
- `data/names-by-cat-id.json`
- `data/names-by-rescue-order.json`
- `data/names-simple.json`
- `data/names-timestamp.json`
- `data/metadata.json`
- `data/timeline-monthly.json`
- `RECENT-NAMINGS.md`

The matching `*-live.json` files combine finalized records with provisional events from `data/pending-events.json`.

### Data integrity rules

- Do not manually edit canonical on-chain event records to make tests pass.
- Do not invent naming events, timestamps, addresses, transaction hashes, or missing metadata.
- Preserve event ordering and deterministic artifact generation.
- Keep finalized and provisional data clearly distinguished.
- Never promote provisional data into canonical history except through the established reconciliation process.
- Preserve historical reference and seed files unless the task explicitly concerns them.
- Generate derived artifacts with the existing scripts. Do not hand-edit large generated JSON files.
- When you change an artifact schema, update all corresponding finalized and live outputs, tests, and documentation.
- Do not assume a named MoonCat has a valid displayable text name.
- Do not hardcode current naming totals in application logic or tests.

Generated JSON is a public interface. Consider downstream compatibility before changing field names, types, formats, or omission rules.

## External services and automation

The repository uses Ethereum RPC access and an automated GitHub Actions publishing pipeline.

Without explicit maintainer authorization:

- Do not run RPC-backed scans, backfills, or enrichment commands.
- Do not trigger repository dispatches, webhooks, workflows, or other remote automation.
- Do not alter checkpoints or provisional event state.
- Do not change GitHub Actions publishing behaviour.
- Do not add paid external services or new credentials.

Installing dependencies locally with `npm ci` or `npm install` is fine when necessary. Prefer deterministic, offline tests and validation against existing repository data. Do not run network-dependent commands just to refresh data while working on an unrelated change.

## Implementation and testing

Read the relevant code and existing tests before editing, and add or update regression tests for behavioural changes.

Important modules:

- `src/name-decoder.js`: raw-name decoding and status classification
- `src/event-store.js`: event validation and storage
- `src/current-names.js`: canonical current-name derivation
- `src/current-name-artifacts.js`: generated name artifacts
- `src/live-name-artifacts.js`: finalized and provisional combined outputs
- `src/naming-timeline.js`: monthly naming statistics

Use the scripts in `package.json`.

### Verification

Run the full check before you open a pull request when feasible:

```
npm run check
```

It runs syntax checks, generated-artifact validation, and the test suite. During development you can run:

```
npm test
npm run validate:current-names
npm run validate:live-naming-artifacts
npm run validate:naming-timeline
npm run validate:recent-namings
```

If you intentionally change generated artifacts, regenerate them with the matching scripts, then validate.

Requirements:

- Test changed behaviour, including relevant edge cases.
- Check that generated outputs match their source data and that unrelated artifacts are unchanged.
- Say which failures your change caused and which were already there.
- Never report a test as passing unless it ran and passed.
- Do not skip blocked or failing tests silently, and do not weaken tests or validation to get a pass.
- Never report a task as complete only because code was written. If you could not finish, say what is done, what remains, and what evidence is missing.
