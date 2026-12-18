# avro-datagen

## What this is

A Python library and CLI that reads an Avro schema (`.avsc`) with `arg.properties` hints and generates fake records as JSON lines on stdout. An optional Streamlit UI previews schemas, and an optional Kafka producer exists for interactive testing only. It runs on a developer's machine or in someone else's pipeline: nothing is deployed to a cloud project. It is published to PyPI as `avro-datagen` and its docs go to GitHub Pages. It depends on no other repo and no other repo depends on it. The repo is public.

## Commands

```bash
uv sync --all-extras     # install everything (CI installs with `uv sync --extra dev`)
make test                # pytest with branch coverage
make lint                # ruff check src/ tests/
make format              # ruff format src/ tests/ (rewrites files)
uv run ruff format --check src/ tests/   # the format check CI runs; `make check` does not
make typecheck           # pyright
make check               # lint + typecheck + test
make app                 # the Streamlit UI on localhost:8501 (`avro-datagen ui`)
make docs                # mkdocs dev server
make docs-build          # mkdocs build into site/, as the release workflow does
make build               # uv build: sdist and wheel into dist/
uv run avro-datagen -s tests/fixtures/example.avsc -c 5 --seed 42 --pretty   # generate
uv run avro-datagen validate -s tests/fixtures/example.avsc --strict        # validate; warnings fail
```

There is no deploy command. A release happens when the release-please pull request is merged (see Rules).

## Layout

- `src/avro_datagen/`: the package.
  - `generator.py`: `generate()`, the public entry point. Seeds the randomness and sets the clock.
  - `resolver.py`: the engine. Walks the schema and resolves each field from its type, logical type and hints (rules, ref, pools, faker, range, pattern, foreign keys).
  - `validator.py`: `validate()` and the list of known hint keys.
  - `json_format.py`: wire form to human form (ISO-8601 for temporal types).
  - `cli.py`: the `generate`, `validate` and `ui` subcommands.
  - `app.py`: the Streamlit page. Needs the `ui` extra.
  - `producer.py`: the Kafka producer. Needs the `kafka` extra.
  - `schemas/sample.avsc`: the example schema shipped inside the wheel.
  - `.streamlit/config.toml`: the UI theme.
- `tests/`: one file per module; `tests/fixtures/` holds the schemas they use.
- `schemas/`: an example schema at the repo root, and the folder the UI saves to when run from here.
- `docs-site/`: the MkDocs source (`mkdocs.yml` points at it; it is not `docs/`). `site/` is build output and ignored.
- `.github/workflows/`: `checks.yml` (the one definition of green), `ci.yml` (pull requests), `release.yml` (pushes to `main`), and a `README.md` that explains the pipeline and releases in full.
- `release-please-config.json`, `.release-please-manifest.json`: release settings and the current version.
- `.env.sample`: Kafka settings the UI reads from a local `.env`.

## Rules specific to this repo

- **Branches go straight into `main`.** There is no `develop`, and the workflows are this repo's own, not the shared pipeline. Branch as `feat/`, `fix/`, `docs/`, `chore/`, `ci/` or `hotfix/`, open a pull request into `main`, squash-merge.
- **The pull request title is the commit and the changelog line.** It must be a conventional commit with one of the types listed in `ci.yml`, and the subject must start with a lowercase letter. CI fails otherwise. `feat` bumps the minor version, everything else the patch.
- **release-please owns the version.** Do not tag, and do not edit the version in `pyproject.toml`, `uv.lock` or `.release-please-manifest.json`. Do not add entries to `CHANGELOG.md` in a normal pull request; fuller notes are written in the release pull request before it is merged.
- **Merging the `chore(main): release X.Y.Z` pull request publishes to PyPI.** That cannot be undone. Leave that merge to the person.
- **The type list lives in two places.** The types in `ci.yml` and `changelog-sections` in `release-please-config.json` must stay in step.
- **The tool only generates data.** No sinks or integrations in the package; output is piped to other tools. The only core dependency is `faker`. Streamlit and `confluent-kafka` stay in extras, and `generator.py`, `resolver.py`, `validator.py` and `json_format.py` must not import them.
- **Python 3.13 or later.** The code uses 3.13 syntax, such as `type` aliases.
- **A change in behaviour comes with tests and docs.** Update the page under `docs-site/` and the README where they describe it.
- **Public repo.** No project ids, account names, internal hostnames or real data in code, fixtures, docs or commit messages.

## Gotchas

- **`make check` can pass while CI fails.** CI also runs `ruff format --check`. Run `make format` before pushing.
- **`make` uses `uv run` only when `uv` is on the PATH.** Without it the targets call the tools directly, so a virtual environment must be active. `make build` always needs `uv`.
- **Pyright skips `app.py`, `cli.py`, `producer.py` and the tests.** Type errors there are not reported.
- **The `dev` extra includes the `ui` extra on purpose.** `tests/test_app_helpers.py` skips itself when Streamlit is missing, so without it those tests pass by not running.
- **A seeded run does not use today's date.** With a seed and no `now`, the clock is fixed at 2026-01-01 UTC, so `"now"`, `"-30d"` and `"today"` are relative to that date. Output is reproducible for a pair of seed and `now`. A `now` without a timezone is rejected.
- **Seeding is process-wide.** `generate()` seeds Python's global `random` and one shared Faker instance. Two seeded generators consumed in turn in one process affect each other. Pools with `seed` or `per` use their own generator for membership; the pick among members still uses the global one.
- **A new hint key goes in three places:** the resolver, `_KNOWN_HINT_KEYS` in `validator.py`, and `docs-site/schemas/arg-properties.md`. A key the validator does not know is a warning, and `TestCheckedInSchemasStayClean` fails if a shipped schema then uses it.
- **Hints can sit in two places.** The resolver reads `arg.properties` on the field and, only when that is empty, inside the type object. Code that reads hints must handle both.
- **A new CLI subcommand must be added to the tuple in `cli.main()`.** Any first argument not in that tuple gets `generate` put in front of it, which is how `avro-datagen -s file.avsc` works without a subcommand.
- **The default JSON is Avro wire form:** timestamps are numbers. `--json-format human` converts afterwards, and the Kafka producer always sends wire form.
- **Which schemas the UI shows depends on where it starts.** The order is `SCHEMA_DIR`, then `./schemas` in the working directory, then the schema bundled in the package. From the repo root it shows the root `schemas/` folder. A read-only schema folder is supported: saving is switched off, nothing crashes.
- **A new module needs a `:::` entry in `docs-site/api.md`,** or it is missing from the API reference.
- **PyPI trusted publishing is tied to the file name `release.yml`.** Renaming or replacing that workflow breaks publishing until the publisher on PyPI is changed to match.
- **The publish jobs must stay in `release.yml`.** A tag made with the workflow's own token does not start another workflow, so a separate tag-triggered workflow would never run.
- **The `uv.lock` path in `release-please-config.json` needs `.value`** (`@.name.value`). Without it the filter matches nothing and the lock file is left on the old version, with no error.
