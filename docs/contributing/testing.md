# Testing

The tests live in `tests/`. Set up a checkout first, as described in [Set up a checkout](setup.md). A schema change also goes through [Checking a change](../editing-schemas/checking-a-change.md).

## Run the suite

The tests in `conformance/` and `goldens/` read the files in `resources/gens/` and fail when a file is missing. The exception is `goldens/test_approved_divergences.py`: its document checks need no generated files, and its OWL checks read `resources/gens/owl/` and fail on an assertion when the files are missing. Generate the files before running the full suite:

```bash
uv run wot-toolchain generate-wot-resources
uv run pytest
```

The specification HTML is built when `spec` is listed under `generators` in `wot-toolchain.yaml`.

## Layout

- `unit/` holds the tests that run without generated files: `cli/`, `artifacts/` (transforms, RDF terms, SHACL postprocessor), `snippets/`, `spec/`, and `test_schema_store.py`.
- `conformance/` validates the TD instances in `tests/resources/td/` against the generated JSON Schema.
- `goldens/` compares generated output with the snapshots in `tests/resources/snapshots/` and with the upstream files in `resources/upstream/` at the repository root, and checks the approved divergences.
- `tests/resources/` holds test data only: `td/`, `snapshots/`, `approved_divergences/`.

## Coverage

- `conformance/test_valid_and_invalid_instances.py` validates the generated JSON Schema against every valid and invalid TD sample in `tests/resources/td/`.
- `conformance/test_json_schema_vs_upstream.py` compares the generated schema's validation verdicts with the W3C td-next JSON Schema `resources/upstream/schemas/td20-json-schema-validation.json`.
- `goldens/test_snapshots.py` detects changes to the generated JSON Schema, JSON-LD context, and generated specification sections.
- `goldens/test_spec_form_sections.py` checks that the Form and ExpectedResponse sections of the generated specification contain the expected tables, operation types, and assertion ids.
- `unit/spec/test_default_assignments.py` checks which table rows of the LinkML schemas are marked "with default".
- `goldens/test_assertion_inventory.py` compares assertion counts, identifiers, and statuses with the upstream inventory, then checks each approved wording correction exactly.
- `goldens/test_spec_html_vs_upstream.py` compares the four generated specification sections with `resources/upstream/html/index.html`. It also checks approved corrections, duplicate IDs, and in-page links.
- `unit/snippets/test_snippets_yaml.py`, `unit/snippets/test_snippet_ids.py`, and `goldens/test_snippet_vs_upstream.py` validate snippet metadata, references, and rendered examples.
- `goldens/test_approved_divergences.py` validates the documents in `tests/resources/approved_divergences/`. For `owl.yaml` it also checks that every recorded term has the recorded statements in the generated ontologies.
- `unit/cli/test_cli.py` tests the command line interface and `scripts/validate_snippets.py`, `unit/artifacts/test_transforms.py` the declared order of transforms and the error that names a failing transform, `unit/artifacts/test_rdf_terms.py` the RDF terms derived from a schema, and `unit/artifacts/shacl/test_shacl_postprocessor.py` the SHACL postprocessor.

`conftest.py`, `conformance/rejections.py`, and `goldens/spec_html_compare.py` are shared test helpers, not test modules.

## Snapshots

Snapshot tests catch accidental changes to what this toolchain produces. The files in `tests/resources/snapshots/` are committed copies of the toolchain's current generated output: `jsonschema.json` (the JSON Schema), `context.jsonld` (the JSON-LD context) and `spec-sections.html` (the specification HTML sections). The OWL and SHACL outputs have no snapshot.

`goldens/test_snapshots.py` compares each generated artifact with its saved copy. When they differ, it prints a summary grouped by JSON path (for the JSON files) and the first 15 lines of the diff.

**If a snapshot test fails and you did not change a schema or generator:** there is a bug. Do not update the snapshots to silence it. Investigate the cause.

**If a snapshot test fails because you intentionally changed a schema or generator:** review the diff to confirm the artifact change is correct, report it in the pull request and get a maintainer's approval, then update the saved copies:

```bash
uv run pytest tests/goldens/test_snapshots.py --update-goldens
```

That run reports each test as skipped with `Golden updated: ...`; the next run passes. Commit the updated `tests/resources/snapshots/` files in the same commit as the schema or generator change. Do not edit them by hand.

## Approved divergences

Reviewed corrections to upstream text, and snippets that were completed on purpose, are recorded in `tests/resources/approved_divergences/` (`html.yaml`, `jsonschema.yaml`, `owl.yaml`, `snippets.yaml`). The comparison tests accept exactly these differences. Any other generated-schema rejection of a valid sample, mismatch between the generated and the upstream schema, or HTML-structure regression fails its test directly.

## Update Policy

| Files | What they are | Updated |
|---|---|---|
| `resources/upstream/` | W3C reference files | Never automatically; a change needs a maintainer's approval in the pull request |
| `tests/resources/snapshots/` | Committed copies of the current generated output | With `--update-goldens`, after a maintainer approves the diff |
| `tests/resources/approved_divergences/` | Reviewed divergences | Only with a maintainer's approval |

`--update-goldens` rewrites only `tests/resources/snapshots/`.

## CI

`.github/workflows/main.yaml` runs four jobs in sequence:

| Job | What it does |
|---|---|
| `static-analysis` | Ruff check, mypy, LinkML schema lint (non-blocking), strict docs build |
| `build` | Installs Graphviz, runs `generate-wot-resources`, validates the snippets with `scripts/validate_snippets.py`, checks that every expected artifact exists, builds the package, and uploads the generated resources and the package |
| `tests` | Downloads the generated resources and runs `uv run pytest` |
| `deploy-pages` | On pushes to `main` only, after `tests`: deploys the generated resources uploaded by `build` to GitHub Pages |

On `main`, `build` also uploads `resources/gens/` as the GitHub Pages artifact. `.github/workflows/deploy-docs.yaml` builds this documentation site, with the generated resources under `gens/`, on pushes to `main`. `.github/workflows/release.yaml` attaches the generated `jsonschema.json` to each GitHub release.

## Test Data

`tests/resources/td/` contains the td-next TD instance files, one directory per topic (`1-simple-default/` to `18-links/`):

```
tests/resources/td/<topic>/valid/<case>.jsonld     must be accepted
tests/resources/td/<topic>/invalid/<case>.jsonld   must be rejected
```

To add a test case, add one `*.jsonld` file to `valid/` or `invalid/` of its topic; no Python change is needed.

## Migration Checks

`goldens/test_spec_html_vs_upstream.py`, `goldens/test_assertion_inventory.py`, `goldens/test_snippet_vs_upstream.py`, and `goldens/test_approved_divergences.py` compare generated output with the W3C Thing Description resources in `resources/upstream/` or check the differences recorded against them. They are removed when the toolchain merges into w3c/wot-thing-description.
