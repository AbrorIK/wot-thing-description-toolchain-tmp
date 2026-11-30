# Getting started

The toolchain has almost no knowledge of the Thing Description built into its code. A project brings its own LinkML schemas and a config file that says what to generate. The one exception: the assertion ids of the specification tables are always `td-vocab-<term>--<Class>`.
To change the Thing Description vocabulary, see [Editing schemas](editing-schemas/first-change.md). To work on the toolchain itself, see [Contribute to the tool](contributing/setup.md).

## Requirements

- Python 3.14 and [uv](https://docs.astral.sh/uv/).
- [Graphviz](https://graphviz.org/download/) `dot` on `PATH`, for the class diagrams (`visualization`). Without it, a run that lists `visualization` fails with exit status 5.
- [Bikeshed](https://speced.github.io/bikeshed/) on `PATH`, for the specification (`spec`). It is a dependency of the toolchain, so it is installed with it, but `uv tool install` exposes only the `wot-toolchain` command unless told otherwise (see below).

## Install

The toolchain is not published on PyPI. Install a tagged release:

```bash
uv tool install --with-executables-from bikeshed git+https://github.com/w3c/wot-thing-description-toolchain-tmp@<tag>
```

`--with-executables-from bikeshed` also puts the `bikeshed` command on `PATH`; it is needed only for the `spec` generator.

## Write a config file

A minimal project needs one schema and one config file, `wot-toolchain.yaml`:

```
mini-project/
  wot-toolchain.yaml
  schemas/
    sensor.yaml
```

```yaml
id: https://example.org/sensor
name: sensor
title: Sensor
version: "1.0"
prefixes:
  linkml: https://w3id.org/linkml/
  sen: https://example.org/sensor#
default_prefix: sen
default_range: string
imports:
  - linkml:types
classes:
  Sensor:
    class_uri: sen:Sensor
    description: A device that measures a quantity.
    attributes:
      name:
        slot_uri: sen:name
        description: Name of the sensor.
        required: true
      unit:
        slot_uri: sen:unit
        description: Unit of the measured quantity.
```

```yaml
root_schema: schemas/sensor.yaml
output_dir: gens

vocabularies:
  - schema: schemas/sensor.yaml
    prefix: sen

generators:
  jsonschema:
    top_class: Sensor
  jsonldcontext:
```

- `root_schema` is the schema the generators read, together with the schemas it imports.
- `vocabularies` lists each schema with its prefix and, optionally, the file names of its ontology and diagram. Each prefix and each schema may appear once. An ontology file name ends in `.ttl`; neither file name may contain a slash.
- `generators` names the generators to run; a generator runs when its key is present. Most generators work without settings, like `jsonldcontext:`, and then only need their key. `jsonschema` needs at least `top_class`, and `spec` needs `template`, `output` and `sections`.

Paths are relative to the config file. The config file is validated against [`src/wot_toolchain/schemas/config.yaml`](https://github.com/w3c/wot-thing-description-toolchain-tmp/blob/main/src/wot_toolchain/schemas/config.yaml), which describes every key; the repository's own [`wot-toolchain.yaml`](https://github.com/w3c/wot-thing-description-toolchain-tmp/blob/main/wot-toolchain.yaml) uses most of them.

## Run

From the project directory:

```bash
wot-toolchain generate-wot-resources
```

Use `-c path/to/wot-toolchain.yaml` to run from elsewhere. The run writes:

```
gens/jsonschema/jsonschema.json
gens/jsonldcontext/context.jsonld
```

The JSON Schema takes its `$id`, `title`, `description` and `version` from the schema and the top class, and uses the 2019-09 dialect that LinkML emits.

A `WARNING` line reports a problem worth looking at, but the run goes on. The run failed when the exit status is not 0; the failure is then reported on an `ERROR:root:` line, and the status tells the kind of failure (1 unexpected error, 2 command-line usage, 3 config file, 4 schema, 5 generation). Other `ERROR` lines, such as those of the Bikeshed step of the specification, are logged without stopping the run. A misspelled key, for example, fails with status 3, and every problem of the config file is listed:

```
ERROR:root:wot-toolchain.yaml: Additional properties are not allowed ('prefx' was unexpected) in /vocabularies/0
wot-toolchain.yaml: 'prefix' is a required property in /vocabularies/0
```

All options and exit statuses are in the [CLI](reference/cli.md) reference.

## Next

- More generators: add `shacl:`, `owl:`, `visualization:` or `linkml:` under `generators`. They write `gens/shacl/shapes.shacl.ttl`, `gens/owl/<ontology>`, `gens/static/visualization/<diagram>` (with a `.dot` file next to each SVG) and `gens/linkml/linkml.yaml`, the merged schema.
- An ontology or a diagram needs an `ontology:` (e.g. `sen.ttl`) or `diagram:` (e.g. `sen.svg`) file name on the vocabulary. For an ontology, the vocabulary's `prefix` must be the `default_prefix` of its schema, and the schema must be the root schema or imported by it; otherwise generation fails with exit status 5.
- The `owl:` settings default to `metadata_profile: linkml` (descriptions as `skos:definition`), `only_root_schema: false` and `permissible_values: class`; the Thing Description uses `rdfs`, `true` and `instance`.
- A specification: add `spec:` with `template`, `output` and `sections`; `snippets`, `prose`, `figures`, `glossary`, `extra_asserts`, `assertions_csv`, `range_labels` and `default_values_anchor` are optional. The repository's own [`wot-toolchain.yaml`](https://github.com/w3c/wot-thing-description-toolchain-tmp/blob/main/wot-toolchain.yaml) is a full example.
