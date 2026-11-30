# WoT LinkML Schemas

The LinkML schemas in this directory are the single source of truth for all generated WoT artifacts.

`profiles/` holds schemas that import a vocabulary schema and narrow it for one generator only, such as `profiles/td_jsonschema.yaml` for the JSON Schema (`generators.jsonschema.schema` in `wot-toolchain.yaml`).

For schema authoring rules, see the [Editing schemas](../../docs/editing-schemas/first-change.md) pages and:

- [Naming conventions](../../docs/reference/naming-conventions.md) — class/slot naming, URIs, `slot_usage`, `inlined`, `identifier`, checklists
- [Annotations](../../docs/reference/annotations.md) and [Specification annotations](../../docs/reference/annotations-spec.md) — `jsonschema_*`, `jsonld_*` and `spec_*` annotations, native LinkML features
- [Postprocessors](../../docs/contributing/postprocessors.md) — writing and maintaining postprocessors
- [LinkML gaps](../../docs/contributing/linkml-gaps.md) — confirmed generator limitations and workarounds
