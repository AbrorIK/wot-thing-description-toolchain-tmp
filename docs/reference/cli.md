# Command-line interface

```bash
wot-toolchain [-v | -vv | -q] generate-wot-resources [OPTIONS]
```

## Global options

| Option | Effect |
|---|---|
| `-v`, `--verbose` | Log `INFO` messages; `-vv` also logs `DEBUG` messages. |
| `-q`, `--quiet` | Log only errors. Wins over `-v`. |

Without either option, warnings and errors are logged.

## `generate-wot-resources`

Runs the generators whose key is present under `generators` in the config file, in a fixed order: `jsonschema`, `shacl`, `jsonldcontext`, `owl`, `linkml`, `visualization`, `spec`. Run `wot-toolchain generate-wot-resources --help` for the full option list; `src/wot_toolchain/schemas/config.yaml` describes every key of the config file.

| Option | Effect |
|---|---|
| `-c`, `--config FILE` | Config file. Default: `wot-toolchain.yaml`. Paths in it are relative to its directory. |
| `-i`, `--input_schema FILE` | LinkML schema to use instead of the config file's `root_schema`, relative to the current directory. A missing file exits with 4. |
| `--assertions-csv FILE` | File for the assertion inventory CSV instead of `generators.spec.assertions_csv`. Ignored when the config does not list `spec`. |
| `--extra-asserts FILE` | HTML file of assertions that are tested but are not in the specification, instead of `generators.spec.extra_asserts`. They are added to the assertion inventory CSV. Ignored when the config does not list `spec`. |

Each generator writes into `<output_dir>/<generator>/`: `jsonschema/jsonschema.json`, `shacl/shapes.shacl.ttl`, `jsonldcontext/context.jsonld`, `linkml/linkml.yaml`.
The exceptions:

- `owl` writes one ontology per vocabulary that names an `ontology` file, into `<output_dir>/owl/`.
- `visualization` writes the class diagrams into `<output_dir>/static/visualization/`; it needs Graphviz `dot` on `PATH`.
- `spec` runs last. It writes the specification HTML to `generators.spec.output` and, when `generators.spec.assertions_csv` is set, the assertion CSV to that path, and copies `generators.spec.figures` next to the diagrams. It needs Bikeshed, which is installed with the toolchain.

Exit status:

| Code | Meaning |
|---|---|
| 0 | Success |
| 1 | Unexpected error |
| 2 | Wrong command line usage |
| 3 | Config file missing or invalid |
| 4 | LinkML schema missing or invalid |
| 5 | An artifact could not be generated, for example a missing Graphviz `dot`, an invalid `_snippets.yaml` or a bad section prose file |

Errors are logged as `ERROR` lines. A Bikeshed problem is also logged as an `ERROR` line, but the run continues and exits 0; only the exit status tells whether a run failed.
