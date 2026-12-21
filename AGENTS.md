Welcome to the OpenAI Agents SDK repository. This file contains the main points for new contributors.

## Repository overview

- **Source code**: `src/agents/` contains the implementation.
- **Tests**: `tests/` with a short guide in `tests/README.md`.
- **Examples**: under `examples/`.
- **Documentation**: markdown pages live in `docs/` with `mkdocs.yml` controlling the site.
- **Utilities**: developer commands are defined in the `Makefile`.
- **PR template**: `.github/PULL_REQUEST_TEMPLATE/pull_request_template.md` describes the information every PR must include.

## Local workflow

1. Format, lint and type‑check your changes:

   ```bash
   make format
   make lint
   make mypy
   ```

2. Run the tests:

   ```bash
   make tests
   ```

   To run a single test, use `uv run pytest -s -k <test_name>`.

3. Build the documentation (optional but recommended for docs changes):

   ```bash
   make build-docs
   ```

   Coverage can be generated with `make coverage`.

All python commands should be run via `uv run python ...`

## Snapshot tests

Some tests rely on inline snapshots. See `tests/README.md` for details on updating them:

```bash
make snapshots-fix      # update existing snapshots
make snapshots-create   # create new snapshots
```

Run `make tests` again after updating snapshots to ensure they pass.

## Style notes

- Write comments as full sentences and end them with a period.

## Pull request expectations

PRs should use the template located at `.github/PULL_REQUEST_TEMPLATE/pull_request_template.md`. Provide a summary, test plan and issue number if applicable, then check that:

- New tests are added when needed.
- Documentation is updated.
- `make lint` and `make format` have been run.
- The full test suite passes.

Commit messages should be concise and written in the imperative mood. Small, focused commits are preferred.

## What reviewers look for

- Tests covering new behaviour.
- Consistent style: code formatted with `uv run ruff format`, imports sorted, and type hints passing `uv run mypy .`.
- Clear documentation for any public API changes.
- Clean history and a helpful PR description.

<!-- jt16:begin -->

## Jimmy’s Tools UI · JT 16

Limit this guidance to Jimmy’s Tools interfaces built on the SDK. Preserve the upstream OpenAI identity, documentation and Python APIs.

- Keep the result and next action together. Use visible verb labels and buttons sized to their text. Make routine actions reachable without a menu.
- Start at 28 px for desktop controls, 24 px for row actions and 36 px for touch. Use 4–8 px within groups and 8–12 px between groups. Allow labels to wrap at zoom.
- Use JT Circuit for short titles, IBM Plex Sans for controls and 16 px reading text, and IBM Plex Mono for IDs and time. Use the connected J where appropriate. Reserve pixel artwork for small details.
- Day uses #F4F5EE paper, #102E29 text and #0E5745 actions with white labels. Night uses #0B1C1E lake, #F0F6EC text and #B4EF74 actions with dark labels.
- Check the main task at 320 × 568 and laptop width. Trim padding before type. Test keyboard focus, touch, long labels and contrast in each supported theme.

Keep interface work separate from backend or vendor changes. These defaults need no runtime dependencies in a project without UI.
<!-- jt16:end -->
