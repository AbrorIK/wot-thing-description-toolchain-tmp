# Checking a change

## Read the generation output

`wot-toolchain generate-wot-resources` signals problems with `WARNING` and `ERROR` log lines, for example `ERROR:root:spec generation failed: "Snippet 'missing-snippet' not found in manifest"`:

| Output | What to do |
|---|---|
| `WARNING` line | Investigate. Examples: a template `%s` placeholder that no section filled, a duplicate assertion id, Bikeshed problems. |
| `ERROR:root:` line and a non-zero exit status | Fix it: generation failed. The exit status tells the kind of failure (1 unexpected error, 2 command-line usage, 3 config file, 4 schema, 5 generation); see [CLI](../reference/cli.md). |
| Other `ERROR` line, exit status 0 | Investigate. The Bikeshed step logs its errors this way and the run continues with the unprocessed HTML. |

Generation does not validate the snippets against a JSON Schema. In the toolchain repository, run the snippet check after generating (CI runs it too):

```bash
uv run python scripts/validate_snippets.py
```

It prints `FILE: PATH — MESSAGE [schema: ...]` for each invalid snippet and a count line such as `69 snippets validated, 32 skipped, 1 errors`, and exits with status 1 when a snippet is invalid and 2 when a JSON Schema or `_snippets.yaml` cannot be used. The errors go to stderr and the count line to stdout. The script is part of the toolchain repository, not of the installed package. See [Snippets](snippets.md#7-non-validating-snippets).

## Compare with the previous output

Check that the change did what you meant and nothing else. Keep a copy of an artifact from before the change, regenerate, and compare the two. Here `gens/` stands for the `output_dir` of `wot-toolchain.yaml`:

```bash
cp gens/jsonschema/jsonschema.json jsonschema-before.json
# change the schema, then:
wot-toolchain generate-wot-resources
diff -u jsonschema-before.json gens/jsonschema/jsonschema.json
```

After the worked example and the new class, the diff adds `$defs.Firmware` and `firmware` under `$defs.VersionInfo.properties`.

If a path changed that you did not expect, the change has a side effect: find it before you open a pull request.

In the toolchain repository, `tests/goldens/test_snapshots.py` does this comparison for the JSON Schema, the JSON-LD context and the specification sections, against the snapshots in `tests/resources/snapshots/`. It reports the changes grouped by JSON path; after reviewing an intended change, update the snapshots with `uv run pytest tests/goldens/test_snapshots.py --update-goldens`.

## What counts as done

1. `wot-toolchain generate-wot-resources` exits with status 0 and logs no `ERROR` line, and the snippet check passes.
2. The comparison with the previous output lists only the changes you intended.
3. Every snippet linked to a changed class or slot validates. `validate: false` is only for examples that are not complete TDs or TMs.
4. The generated parts of the specification HTML (`generators.spec.output`) are right. Only the parts that replace `%` markers of the template, and changed section prose files, need checking:
    - Every term in a vocabulary table matches the schema: name, description, type and whether it is mandatory or optional. A `required` slot must say mandatory.
    - The type column matches the range; check `spec_type_values` overrides with `mode: one_of` for completeness.
    - Class names match the LinkML class names exactly.
    - Each normative statement that should be an assertion has a `td-...` anchor that is unique in the document.
    - Normative references use ReSpec `[[RFC####]]` syntax, not bare URLs.

## Where to look next

The `spec_*` annotations and section prose files that drive the specification: [Specification annotations](../reference/annotations-spec.md).

How each generated artifact differs from the one published with TD 1.1, and the defects found in the published artifacts: [Differences from TD 1.1](../differences/index.md).

Where the LinkML generators fall short of what the TD needs, and what the toolchain does about it: [LinkML gaps](../contributing/linkml-gaps.md).
