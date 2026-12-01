# Configuration

`wot-toolchain.yaml` at the repository root tells the toolchain which schemas to read, what to generate and where. Paths are relative to the file's directory. This is the configuration of the Thing Description:

```yaml
# wot-toolchain config of the WoT Thing Description.
# Paths are relative to the directory of this file.

root_schema: resources/schemas/thing_description.yaml
output_dir: resources/gens

vocabularies:
  - schema: resources/schemas/thing_description.yaml
    prefix: td
    diagram: td.svg
    ontology: td.ttl
  - schema: resources/schemas/hypermedia.yaml
    prefix: hctl
    diagram: hctl.svg
    ontology: hctl.ttl
  - schema: resources/schemas/wot_security.yaml
    prefix: wotsec
    diagram: wotsec.svg
    ontology: wotsec.ttl
  - schema: resources/schemas/jsonschema.yaml
    prefix: jsonschema
    diagram: jsonschema.svg
    ontology: jsonschema.ttl

generators:
  jsonschema:
    top_class: JsonThing
    schema: resources/schemas/profiles/td_jsonschema.yaml
  jsonldcontext:
  shacl:
  owl:
    metadata_profile: rdfs
    only_root_schema: true
    permissible_values: instance
  linkml:
  visualization:
    # The class diagrams name these LinkML ranges as the published TD specification does.
    range_labels:
      Any: any type
      uri: anyURI
      uriorcurie: anyURI
      datetime: dateTime
      NonNegativeInteger: unsignedInt
      decimal: double
  spec:
    template: resources/index.template.html
    output: resources/gens/index.html
    # The type column of the vocabulary tables names these LinkML ranges as the published TD specification does.
    range_labels:
      Any: any type
      linkml:Any: any type
      langString: rdf:langString
      uri: anyURI
      uriorcurie: anyURI
      datetime: dateTime
      NonNegativeInteger: unsignedInt
      decimal: double
    # The "with default" assignment in the vocabulary tables links to this section of the TD specification template.
    default_values_anchor: sec-default-values
    sections:
      - id: sec-core-vocabulary-definition
        schema: resources/schemas/thing_description.yaml
      - id: sec-data-schema-vocabulary-definition
        schema: resources/schemas/jsonschema.yaml
      - id: sec-security-vocabulary-definition
        schema: resources/schemas/wot_security.yaml
      - id: sec-hypermedia-vocabulary-definition
        schema: resources/schemas/hypermedia.yaml
    # Prose of the class sections: <Class>.html after the vocabulary table, <Class>.intro.html before it.
    prose: resources/spec/sections
    # Hand-drawn figures of the TD specification, copied next to the generated class diagrams.
    figures: resources/static/visualization
    snippets: resources/snippets
    glossary: resources/xref/glossary.yaml
    # Assertions that are tested but are not in the specification. They are added to assertions_csv.
    extra_asserts: resources/upstream/extra-asserts.html
    assertions_csv: resources/gens/assertions/assertions.csv
```

The format is defined by the LinkML schema [`src/wot_toolchain/schemas/config.yaml`](https://github.com/w3c/wot-thing-description-toolchain-tmp/blob/main/src/wot_toolchain/schemas/config.yaml). An unknown or misspelled key stops the run with exit status 3.

## Top level

| Key | Required | Meaning |
|---|---|---|
| `root_schema` | yes | Schema the generators read, with everything it imports |
| `output_dir` | yes | Directory of the generated artifacts |
| `vocabularies` | yes | One entry per vocabulary schema |
| `generators` | yes | Generators to run; a generator runs when its key is present |

## `vocabularies`

```yaml
  - schema: resources/schemas/hypermedia.yaml
    prefix: hctl
    diagram: hctl.svg
    ontology: hctl.ttl
```

| Key | Required | Meaning |
|---|---|---|
| `schema` | yes | Path of the schema; unique among the vocabularies |
| `prefix` | yes | The schema's `default_prefix`; unique among the vocabularies |
| `diagram` | no | File name of its class diagram, in `<output_dir>/static/visualization/` |
| `ontology` | no | File name of its OWL ontology, in `<output_dir>/owl/` |

## `generators`

A key without settings, such as `jsonldcontext:`, `shacl:` or `linkml:`, just enables the generator. `jsonschema` and `spec` must have settings.

### `jsonschema`

| Key | Required | Meaning |
|---|---|---|
| `top_class` | yes | Class that the root of the JSON Schema describes (`JsonThing`) |
| `schema` | no | Schema to generate from instead of `root_schema` (the [profile](concepts.md#json-schema-profile)) |

### `owl`

| Key | Values | Meaning |
|---|---|---|
| `metadata_profile` | `linkml` (default), `rdfs` | `rdfs` writes descriptions as `rdfs:comment` |
| `only_root_schema` | `false` (default), `true` | `true`: each ontology defines only its own vocabulary's terms |
| `permissible_values` | `class` (default), `individual`, `instance` | `instance`: enum values become individuals of the enum class |

### `visualization` and `spec` range labels

`range_labels` maps a LinkML range to the text shown as its type, so the diagrams and tables read like the published specification:

```yaml
    range_labels:
      uri: anyURI
      decimal: double
```

### `spec`

| Key | Required | Meaning |
|---|---|---|
| `template` | yes | HTML template of the specification |
| `output` | yes | Generated specification |
| `sections` | yes | Template section `id` → vocabulary `schema` whose tables fill it; the schema must be listed under `vocabularies` |
| `prose` | no | Directory of `<Class>.html` / `<Class>.intro.html` prose files |
| `snippets` | no | Directory of the examples behind `%snippet('name')%` |
| `figures` | no | Hand-drawn figures, copied next to the class diagrams |
| `glossary` | no | Glossary used for cross-references |
| `assertions_csv` | no | Where to write the assertion inventory |
| `extra_asserts` | no | Tested assertions that are not in the specification, added to the CSV |
| `default_values_anchor` | no | Section that a "with default" table cell links to |
| `range_labels` | no | Type column labels, as above |
