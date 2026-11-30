# Differences from the published artifacts

These pages record, for each generated artifact, how it differs from the artifact published for the Thing Description, so that a reader can trace why generated output differs from the published output.

| Page | Generated artifact | Published reference |
|---|---|---|
| [JSON Schema](json-schema.md) | `resources/gens/jsonschema/jsonschema.json` | The td-next JSON Schema, copied to `resources/upstream/schemas/td20-json-schema-validation.json` |
| [JSON-LD context](jsonld-context.md) | `resources/gens/jsonldcontext/context.jsonld` | The TD 1.1 context, `https://www.w3.org/2022/wot/td/v1.1` |
| [OWL](owl.md) | `resources/gens/owl/{td,hctl,wotsec,jsonschema}.ttl` | `ontology/{td,hctl,wotsec,jsonschema}.ttl` in `w3c/wot-thing-description` |
| [SHACL](shacl.md) | `resources/gens/shacl/shapes.shacl.ttl` | `validation/td-validation.ttl` in `w3c/wot-thing-description` |

Only the td-next JSON Schema, the TM JSON Schema, the assertion inventory and the specification HTML are kept in `resources/upstream/` (see its README). The other published files are not in this repository, so their pages describe the generated side as checked against `resources/gens/`, and the published side as published.

Where a difference is reviewed and accepted, it is recorded in `tests/resources/approved_divergences/` and checked by a test:

- `jsonschema.yaml`: TD instances on which the generated and the upstream JSON Schema give different verdicts; checked by `tests/conformance/test_json_schema_vs_upstream.py`.
- `owl.yaml`: statements of the generated ontologies that differ from the published ones; checked by `tests/goldens/test_approved_divergences.py`.
- `html.yaml` and `snippets.yaml`: corrections to the specification text and its examples.

Any other difference is undecided: the generated artifact differs from the published one and no decision has been taken.

All comparisons are made on the output of `wot-toolchain generate-wot-resources`. How to change the schemas and regenerate the artifacts is described in [Your first schema change](../editing-schemas/first-change.md).
