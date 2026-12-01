# Command line

```
wot-toolchain [-v | -vv | -q] generate-wot-resources [OPTIONS]
```

| Option | Effect |
|---|---|
| `-v`, `-vv` | More logging (before the subcommand) |
| `-q` | Errors only (before the subcommand) |
| `-c`, `--config FILE` | Config file; default `wot-toolchain.yaml` |
| `-i`, `--input_schema FILE` | Use this schema instead of `root_schema`; relative to the current directory |
| `--assertions-csv FILE` | Write the assertion CSV here instead of `generators.spec.assertions_csv` |
| `--extra-asserts FILE` | Use this file instead of `generators.spec.extra_asserts` |

| Exit status | Meaning |
|---|---|
| 0 | Success |
| 1 | Unexpected error |
| 2 | Wrong command line |
| 3 | Config file missing or invalid |
| 4 | Schema missing or invalid |
| 5 | An artifact could not be generated (missing Graphviz, invalid `_snippets.yaml`, bad prose file, …) |

A failure is logged as one `ERROR:root:` line. Bikeshed's `ERROR` lines do not fail the run.
