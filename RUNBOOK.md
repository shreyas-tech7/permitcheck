# Runbook

permitcheck is a local command line tool. Nothing runs as a server and nothing is deployed. It uses synthetic data only and gives no legal advice.

## Start

```bash
./init.sh                 # makes .venv, installs, lints, runs every test offline
source .venv/bin/activate
permitcheck check data/applications/LH-APP-0018.txt --out out
```

You need Python 3.11 or newer.

## Stop

Press Ctrl+C. Every command runs in the foreground and ends on its own.

## Deploy

There is no deploy. A release is a tag on `main` and a GitHub release, made by the owner. See `docs/HUMAN_STEPS.md`.

## Roll back

1. Find the merge commit of the change on `main`.
2. Run `git revert -m 1 <merge-sha>` on a new branch.
3. Run `./init.sh`, push the branch and open a pull request.

The rollback point for the December 2026 cleanup is the `main` head before it merged. It is recorded in the cleanup pull request.

## Check health

- `./init.sh` ends with `init.sh: all checks passed`.
- `permitcheck eval --split both --check` and `permitcheck readme --check` pass.
- `scripts/assert_zero_false_approve.py results/eval_heldout_rule.json` passes.
- The CI badge on the README is green.

## Rotate a key

Only LLM record mode uses a key, `GROQ_API_KEY`. Locally it lives in a git ignored `.env` file. The manual `record.yml` workflow reads it from the repo secret of the same name. The owner does these steps:

1. Make a new key in the Groq console.
2. Update the local `.env` file and the `GROQ_API_KEY` repo secret (Settings, Secrets and variables, Actions).
3. Delete the old key in the Groq console.
4. Run the `Record LLM extractor (manual)` workflow once, or `permitcheck eval --extractor llm-record --split heldout`, to check the new key.

## Common errors

| Message | Cause | Fix |
| --- | --- | --- |
| `error: no application file` | The path is wrong | Check the path under `data/applications/` |
| `error: no recorded response` | Replay mode found no saved answer in `fixtures/llm/` | Use `--extractor rule`, or record answers first with a key |
| `error: GROQ_API_KEY is not set` | Record mode without a key | Add the key to `.env`, or use replay or rule mode |
| `error: provider answered` | The model provider refused the call | Check the key and the free tier limits |
| `test_release_sha_is_recorded` fails locally | The release tag is not fetched | Run `git fetch origin tag v0.1.0-rc1` |
| `readme --check` fails | Results changed but the README did not | Run `permitcheck readme` |
