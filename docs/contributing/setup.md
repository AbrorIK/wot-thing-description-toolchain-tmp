# Set up a checkout

This section is for people who work on the toolchain itself: its Python code, its tests and these pages. To use the toolchain in your own repository, see [Getting started](../getting-started.md) instead.

## Install

You need the [requirements](../getting-started.md#requirements) from Getting started. Clone the repository and install the toolchain with its pre-commit hooks:

```bash
git clone https://github.com/w3c/wot-thing-description-toolchain-tmp.git
cd wot-thing-description-toolchain-tmp
uv sync --locked
uvx pre-commit install
```

`pre-commit` is not a project dependency, so `uvx` runs it from its own environment. The hooks run `ruff --fix` and `ruff-format` on Python files, and `linkml-lint` on the four vocabulary schemas (`thing_description`, `hypermedia`, `wot_security`, `jsonschema`) when a YAML file under `resources/schemas/` changes.

In a checkout, prefix each `wot-toolchain` command with `uv run`.

## `resources/upstream/`

`resources/upstream/` holds W3C reference files copied from `w3c/wot-thing-description`: the td-next JSON Schema, the TM JSON Schema, the assertion inventory and the specification HTML, which the tests compare against. `extra-asserts.html` is also an input of the spec build (`generators.spec.extra_asserts`), the TM JSON Schema is read by `scripts/validate_snippets.py`, and `html/index.template.html` is the source of `scripts/prepare_upstream_template.py`. See `resources/upstream/README.md`.

## Generate and test

```bash
uv run wot-toolchain generate-wot-resources
uv run pytest tests/
```

The outputs land under `resources/gens`; do not edit them. Most tests read these files, so generate before running the suite. To check the snippets against the generated JSON Schema, run `uv run python scripts/validate_snippets.py`. How the tests are organised, and what to do when one fails, is in [Testing](testing.md). `scripts/README.md` describes the other scripts: `prepare_upstream_template.py` turns the upstream template into `resources/index.template.html`, and `migrate_snippets_to_manifest.py` is a one-time migration of the snippets to `_snippets.yaml`.

## The Thing Description files in this repository

Until they move to [`w3c/wot-thing-description`](https://github.com/w3c/wot-thing-description), the Thing Description schemas, specification template and snippets live here: `resources/schemas/`, `resources/index.template.html` and `resources/snippets/`. The [Editing schemas](../editing-schemas/first-change.md) pages use these paths.

## Preview these pages

```bash
uv run --group docs zensical serve
```

This serves the site at <http://127.0.0.1:8000/> and rebuilds on every change under `docs/`. CI builds it with `uv run --group docs zensical build --strict`, which fails on a broken link or anchor.A new page must be added to `nav` in `zensical.toml`.
