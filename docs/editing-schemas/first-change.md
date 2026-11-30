# Your first schema change

This guide is for people who work in the [Thing Description repository](https://github.com/w3c/wot-thing-description) and want to change the td-next vocabulary. You edit LinkML schema files in YAML, and the toolchain generates every published artifact from them. You do not need to know LinkML before you start.

!!! note
    Until the toolchain is adopted in `w3c/wot-thing-description`, the Thing Description schemas, template and snippets live in this repository. These pages use its paths: `resources/schemas/`, `resources/index.template.html`, `resources/snippets/` and `resources/spec/sections/`, with the outputs in `resources/gens/`.

## Set up

Install the toolchain as described in [Getting started](../getting-started.md#install), then run it from the root of your Thing Description checkout:

```bash
wot-toolchain generate-wot-resources
```

It reads `wot-toolchain.yaml` and writes the artifacts into the directory its `output_dir` names (`resources/gens/`); the specification and the assertion CSV go to `generators.spec.output` and `generators.spec.assertions_csv`. Do not edit the generated files; they are overwritten on every run.

## What the toolchain produces

From the schemas, one command writes a JSON Schema for TD instances, a JSON-LD context, the specification HTML with its vocabulary tables, an assertion CSV, OWL ontologies, SHACL shapes, class diagrams (next to the hand-drawn figures from `generators.spec.figures`), and the merged schema `linkml/linkml.yaml`.

The JSON Schema, the JSON-LD context, and the specification HTML with its assertion inventory are the release targets. The OWL, SHACL and diagram outputs are experimental.

## How the pieces fit

The vocabulary lives in `resources/schemas/*.yaml`. `resources/schemas/thing_description.yaml` is the root schema and imports `hypermedia`, `wot_security` and `jsonschema`. The JSON Schema is generated from a profile, `resources/schemas/profiles/td_jsonschema.yaml` (`generators.jsonschema.schema`), which imports the root schema and narrows it for JSON Schema only; its entry class is `JsonThing` (`generators.jsonschema.top_class`).

`wot-toolchain.yaml` at the repository root is the config file. Its `vocabularies` list says which schema gets its own ontology and diagram file. Its `generators.spec.sections` list says which schema fills which section of the specification template `index.template.html`; the template (`resources/index.template.html`) has one `%s` placeholder per section, filled in list order. The prose around each class table lives in section prose files under `resources/spec/sections/` (`generators.spec.prose`): `<Class>.html` goes after the table and `<Class>.intro.html` replaces the class description. A prose file that no class uses fails generation with exit status 5. See [Specification annotations](../reference/annotations-spec.md#section-prose-files-not-an-annotation).

JSON examples for the specification live in `resources/snippets/`. Each one is registered in `resources/snippets/_snippets.yaml` and placed in the template with a `%snippet('name')%` marker.

## Worked example: an optional property

Suppose you want `version` to carry the firmware version of the device. The range of `version` is the class `VersionInfo`, so you add a `firmware` slot to that class. In `resources/schemas/thing_description.yaml`, find `VersionInfo` and add this under its `attributes:`, after `model`:

```yaml
      firmware:
        description: >-
          Provides the version of the firmware running on the device that the Thing represents.
        slot_uri: td:firmware
        domain: VersionInfo
        range: string
        annotations:
          spec_description: >-
            Provides the version of the firmware running on the device that the Thing represents
            (e.g., `2.1.0`).
```

Regenerate. In `jsonschema.json`, `$defs.VersionInfo.properties` gains `firmware` with the `description` and `"type": "string"`. In `jsonldcontext/context.jsonld` it becomes `"firmware": {"@id": "firmware"}`.

In `index.html`, the `VersionInfo` table gains a row:

```html
     </td></tr><tr class="rfc2119-table-assertion" id="td-vocab-firmware--VersionInfo">
      <td><code>firmware</code>
      </td><td>Provides the version of the firmware running on the device that the Thing represents (e.g., <code>2.1.0</code>).
      </td><td>optional
      </td><td><a href="https://www.w3.org/TR/2012/REC-xmlschema11-2-20120405/#string"><code>string</code></a>
```

The row id is the assertion id, built as `td-vocab-<term>--<Class>`. `assertions/assertions.csv` gets a row with the same id and the cell texts, ending in `optional string`. In `owl/td.ttl`, `td:firmware` is an `owl:DatatypeProperty` with `rdfs:domain td:VersionInfo` and `rdfs:range xsd:string`.

Each key has a visible effect:

- `description` becomes the JSON Schema `description`, the OWL `rdfs:comment` and the SHACL `sh:description`.
- `annotations: spec_description` is the text of the specification table cell and the CSV row. Backticks become `<code>` in HTML.
- `slot_uri` puts `td:firmware` into OWL. Without it, `firmware` is missing from `owl/td.ttl`; JSON Schema, `context.jsonld` and SHACL still contain it.
- `domain` states the OWL `rdfs:domain` explicitly; without it, the domain is derived from the classes that use the slot, which here gives the same `td:VersionInfo`.
- `range` sets the type in JSON Schema, the table and OWL.

## Update the snapshots

The change also changes the committed snapshots in `tests/resources/snapshots/` (`jsonschema.json`, `context.jsonld`, `spec-sections.html`), so `tests/goldens/test_snapshots.py` fails until you update them. Review the diff, then run `uv run pytest tests/goldens/test_snapshots.py --update-goldens` and commit the updated files with the schema change. A new class or snippet can also break the comparisons with `resources/upstream/` (`test_spec_html_vs_upstream.py`, `test_assertion_inventory.py`, `test_snippet_vs_upstream.py`) unless the difference is recorded in `tests/resources/approved_divergences/`; see [Testing](../contributing/testing.md).

## Next steps

- [Schema changes](schema-changes.md): required terms, defaults, enumerations, class ranges, new classes, new schema files and snippets.
- [OWL ontologies](owl.md): how to write a schema so its OWL ontology comes out right.
- [Checking a change](checking-a-change.md): reading the generation output, comparing it with the previous output, and reviewing the specification.
