# RUNBOOK

deskbench is a command line tool. It has no server, no database to run and no live URL. Every trial uses a fresh in-memory SQLite copy.

## Start

1. Install Python 3.11 or newer and `uv`.
2. Run `./init.sh`. It makes `.venv`, installs the project, lints, checks links and runs every test offline.
3. Run `.venv/bin/deskbench show bk05` to see one chat.
4. Run `.venv/bin/deskbench run flaky` and then `.venv/bin/deskbench readme` to refresh results and the README tables.

## Stop

Nothing keeps running. Press Ctrl+C to stop a long run. Rerun the same command to start again.

## Deploy

There is nothing to deploy. A merge to `main` runs CI. A release is a git tag that the owner makes on GitHub.

## Roll back

1. Find the merge commit on `main`.
2. On GitHub, open the pull request and press Revert. Or run `git revert -m 1 <merge-sha>` on a new branch and open a pull request.
3. Wait for CI to pass, then merge.

## Check health

- `./init.sh` prints `init.sh: all checks passed`.
- `.venv/bin/deskbench readme --check` exits 0.
- `.venv/bin/deskbench determinism` reports byte-identical transcripts.
- The CI badge on the README is green.

## Rotate a key (owner steps)

The keys are used only by `deskbench llm --mode record`.

1. Make a new key in the Groq or OpenRouter dashboard, or at your own endpoint.
2. Put it in your local `.env` as `GROQ_API_KEY`, `OPENROUTER_API_KEY` or the name you pass to `--key-env`.
3. If a workflow uses it, update the GitHub Actions secret with the same name.
4. Delete the old key at the provider.

## Common errors

| Error | Cause | Fix |
| --- | --- | --- |
| `record mode blocked: no GROQ_API_KEY in the environment` | The key is not set | Set it in `.env` or the shell |
| `stopped: ... MissingFixture` in an LLM replay | A request was never recorded | Run the same command with `--mode record` |
| `readme --check` fails in CI | Results changed but generated blocks did not | Run `deskbench readme` and commit the result |
| `test_writing_rules` fails | A doc has a semicolon, an em dash or a banned phrase | Rewrite the sentence |
| `test_no_percent_outside_generated_blocks` fails | A result was typed into prose | Remove it and run `deskbench readme` |
