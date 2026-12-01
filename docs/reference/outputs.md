# Outputs

With `output_dir: resources/gens`:

| Generator | File | Status | Checked by |
|---|---|---|---|
| `jsonschema` | `jsonschema/jsonschema.json` | release | snapshot, TD instances, upstream verdicts |
| `jsonldcontext` | `jsonldcontext/context.jsonld` | release | snapshot |
| `spec` | `index.html` (`generators.spec.output`) | release | snapshot, upstream HTML |
| `spec` | `assertions/assertions.csv` | release | upstream inventory |
| `owl` | `owl/<ontology>` per vocabulary | experimental | approved divergences |
| `shacl` | `shacl/shapes.shacl.ttl` | experimental | — |
| `visualization` | `static/visualization/<diagram>` and `.dot` | experimental | — |
| `linkml` | `linkml/linkml.yaml` (merged schema) | — | — |

The tests are described in [setup and tests](../contributing/setup.md#tests).
