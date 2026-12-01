# Concepts

```
resources/schemas/*.yaml ──► wot-toolchain generate-wot-resources ──► resources/gens/
  (LinkML, source of truth)        (wot-toolchain.yaml)                (generated, never edited)
```

## Vocabularies

Each vocabulary is one LinkML schema file with its own prefix:

| Schema | Prefix | Holds |
|---|---|---|
| `thing_description.yaml` | `td` | Thing, affordances, version info (root schema) |
| `hypermedia.yaml` | `hctl` | Form, Link, operation types |
| `wot_security.yaml` | `wotsec` | Security schemes |
| `jsonschema.yaml` | `jsonschema` | Data schemas |

`thing_description.yaml` is the root schema: the generators read it with everything it imports.

## JSON Schema profile

The JSON Schema is generated from `resources/schemas/profiles/td_jsonschema.yaml`, which imports the root schema and narrows it for JSON Schema only (for example, the allowed `@context` values). Its entry class is `JsonThing`.

## Generators

One generator per artifact, each enabled by its key under `generators` in [`wot-toolchain.yaml`](configuration.md): `jsonschema`, `shacl`, `jsonldcontext`, `owl`, `linkml`, `visualization`, `spec`. They run in that order; `spec` runs last.

## The specification

`resources/index.template.html` is the hand-written specification. The `spec` generator fills it:

- each `%s` section placeholder gets the vocabulary tables of one schema (`generators.spec.sections`);
- each class table gets the prose in `resources/spec/sections/<Class>.html` (and `<Class>.intro.html`);
- each `%snippet('name')%` marker gets an example from `resources/snippets/`.

## Annotations

Where LinkML cannot say something an artifact needs, the schemas carry an annotation: `jsonschema_*` and `jsonld_*` for the artifacts, `spec_*` for the specification. See [annotations](reference/annotations.md) and [specification annotations](reference/spec-annotations.md).

## Release targets

| Release target | Experimental |
|---|---|
| JSON Schema, JSON-LD context, specification and assertion CSV | OWL, SHACL, class diagrams |
