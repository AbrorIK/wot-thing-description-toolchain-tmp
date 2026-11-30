# Architecture

How a run of `wot-toolchain generate-wot-resources` turns a config file and LinkML schemas into artifacts. Module paths are relative to `src/wot_toolchain/`.

```
wot-toolchain.yaml ──► config.py ──► Config
                                       │
resources/schemas/*.yaml ──► schema_utils.SchemaStore ──► merged SchemaView
                                       │
                         pipeline.py: run_pipeline
                                       │
      ┌──────────────┬─────────────────┼────────────────┬──────────┬──────────────┐
  jsonschema       shacl          jsonldcontext         owl      linkml     visualization
      │              │                 │                 │          │              │
  WotJsonSchema-  ShaclGenerator   ContextGenerator  WotOwlGenerator  LinkmlGenerator  generators/visualization.py
  Generator     (on _for_rdf copy)     │                 │          │              │
      │              │                 │                 │          │              │
  JSONSCHEMA_   SHACL_TRANSFORMS       │             serializers/   │              │
  TRANSFORMS         │                 │             wot_turtle.py  │              │
      ▼              ▼                 ▼                 ▼          ▼              ▼
  <output_dir>/<generator>/ ...                   <output_dir>/owl/*.ttl   <output_dir>/static/visualization/

  spec (last) ──► generators/respec.py ──► specgen/ (tables, prose, snippets, Bikeshed, assertions) ──► index.html, assertions.csv
```

## 1. Load the config

`cli.py` parses the options and calls `config.load_config`. It validates the project's config file (`wot-toolchain.yaml`) against the config schema `schemas/config.yaml`, a LinkML schema shipped with the package that defines the config format, and returns a `Config` with paths resolved against the directory of the config file. Some rules are checked in Python after the schema validation: `jsonschema` and `spec` must have settings, the vocabulary prefixes and schemas must be unique, each `generators.spec.sections[].schema` must be a vocabulary schema, and each input path must exist and be a file or a directory as expected. A failed check raises `ConfigError`; its message has one line per problem found by the schema validation.

`--input_schema`, `--assertions-csv` and `--extra-asserts` replace fields of that `Config`. `--input_schema` is resolved against the current directory, not the config file's directory; a missing file is a `SchemaError` (exit 4). The descriptions in `schemas/config.yaml` document every key; `wot-toolchain generate-wot-resources --help` lists the options.

## 2. Load the schemas

`run_pipeline` in `pipeline.py` loads the root schema with its imports into one merged `SchemaView` through a `SchemaStore` (`schema_utils.py`), which caches each view so that every generator reads the same one. The `jsonschema` generator reads the JSON Schema profile (`generators.jsonschema.schema`) instead, when the config names one.

## 3. Generate each artifact

`generators` in the config file is a mapping: a generator runs when its key is present. The order is fixed by `GENERATORS` in `config.py`: `jsonschema`, `shacl`, `jsonldcontext`, `owl`, `linkml`, then `visualization` and `spec`. Each writes into `<output_dir>/<generator>/`, except `owl` (`<output_dir>/owl/<ontology>`), `visualization` (`<output_dir>/static/visualization/`) and `spec` (the paths in `generators.spec.output` and `generators.spec.assertions_csv`).

| Generator | How |
|---|---|
| `jsonschema` | `WotJsonSchemaGenerator` (`artifacts/jsonschema/generator.py`), a subclass of the LinkML generator whose hooks state the WoT rules, then the post-steps in `JSONSCHEMA_TRANSFORMS` (`artifacts/jsonschema/postprocess.py`). |
| `jsonldcontext` | The upstream `ContextGenerator`, unchanged. |
| `shacl` | The upstream `ShaclGenerator` on a copy of the schema made by `_for_rdf`, then the post-steps in `SHACL_TRANSFORMS` (`artifacts/shacl/postprocess.py`). |
| `owl` | One ontology per vocabulary that names an `ontology` file: `preprocess_for_gen_owl` checks local imports and returns a merged schema, `WotOwlGenerator` (`artifacts/owl/generator.py`) builds the graph, `owl/header.py` writes the ontology header, and `post_process_owl` serializes it with `serializers/wot_turtle.py`. |
| `linkml` | The merged schema, written by LinkML's own generator. |
| `visualization` | One class diagram per vocabulary, drawn with Graphviz (`generators/visualization.py`). |

A post-step is a `Transform` (`artifacts/transforms.py`): a name, a `TransformKind` (`LINKML_BUG`, `LINKML_GAP`, `WOT_SHAPING`, `COSMETIC`), a reason, the function that applies it, and the transforms it must run after. `artifacts/rdf_terms.py` derives the RDF terms a schema declares, for the OWL generator. Where a workaround belongs, and how a transform is written, is described in [Postprocessors](postprocessors.md).

## 4. Build the specification

`spec` runs last. `pipeline.py` copies the hand-drawn figures (`generators.spec.figures`) next to the diagrams. `generators/respec.py` fills the section markers of the HTML template with vocabulary tables (`specgen/tables.py`, Jinja templates in `specgen/templates/`) and the class prose from the section prose files (`specgen/prose.py`). `specgen/respec.py` replaces the `%snippet()%` markers (`process_snippet_placeholders`), sets up the Jinja environment (`build_jinja_env`) and assembles the output; `specgen/snippets.py` renders each example. It resolves glossary links with Bikeshed (`specgen/bikeshed_processor.py`) and writes the assertion CSV (`specgen/assertions.py`). The `spec_*` annotations and prose files that drive it are in [Specification annotations](../reference/annotations-spec.md).

## Errors

Every expected failure raises a subclass of `WotToolchainError` from `errors.py`: `ConfigError` (exit 3), `SchemaError` (exit 4) or `GenerationError` (exit 5). `cli.py` logs its message as an `ERROR` line (a `ConfigError` can span several lines) and exits with its code; any other exception exits with 1.
