# WoT Custom Annotations

## Why Custom Annotations Exist

LinkML is a general-purpose schema language — it generates JSON Schema, OWL, SHACL, and JSON-LD from schema definitions. But the WoT Toolchain has requirements that LinkML generators do not cover natively:

1. **HTML specification rendering.** The generated `index.html` must produce W3C ReSpec vocabulary tables, testable assertions, rich prose blocks, and enum value tables — none of which are part of LinkML's generation targets. The `spec_*` annotation family drives this custom rendering pipeline; it is described in [Specification annotations](annotations-spec.md).

2. **JSON Schema structural patterns.** The W3C TD specification defines JSON Schema patterns (discriminated unions, flat type hierarchies, operation-specific form variants) that the LinkML JSON Schema generator cannot express. The `jsonschema_*` annotation family configures `WotJsonSchemaGenerator`, the toolchain's subclass of the LinkML JSON Schema generator, to produce the required shapes.

3. **JSON-LD context mappings.** The TD JSON-LD context requires language maps, `@index` predicates for keyed maps, and explicit scoped vocabularies that the LinkML context generator does not emit. The `jsonld_*` annotation family records them in the schemas. The toolchain writes the upstream context unchanged; the OWL generator reads `jsonld_index` and `jsonld_container`.

Custom annotations are **workarounds, not features.** Each one exists because native LinkML cannot express a specific WoT requirement. When an upstream fix lands, the corresponding annotation should be retired.

For the catalog of known LinkML limitations, see [LinkML gaps](../contributing/linkml-gaps.md).

## Quick Reference

| Annotation | Level | Artifact | Purpose |
|-----------|-------|--------|---------|
| [`jsonld_context`](#jsonld_context) | slot | none yet | Intended scoped vocabulary prefix, or `none` |
| [`jsonld_index`](#jsonld_index) | slot | OWL | `@index` predicate for a keyed map |
| [`jsonld_container`](#jsonld_container) | slot | OWL | `@container` override (`@language`, `@id`) |
| [`jsonschema_flatten_subclasses`](#jsonschema_flatten_subclasses) | class | JSON Schema | Merge subclass slots into parent |
| [`jsonschema_oneof_dispatch`](#jsonschema_oneof_dispatch) | class | JSON Schema | Discriminated union from subclasses |
| [`jsonschema_enum_subset_partition`](#jsonschema_enum_subset_partition) | class | JSON Schema | One variant per enum subset |
| [`jsonschema_form_subset`](#jsonschema_form_subset) | slot usage | JSON Schema | Narrow array items to one subset variant |
| [`jsonschema_prefix_members`](#jsonschema_prefix_members) | slot expression | JSON Schema | Fix the first items of an array |
| [`dcterms:publisher`](#dctermspublisher) | schema | OWL | The Working Group as a structured publisher |
| [CURIE-keyed annotations](#curie-keyed-annotations) | schema, class, slot, enum | OWL | Extra triples, such as `owl:priorVersion` or `rdfs:subPropertyOf` |
| [`spec_description`](annotations-spec.md#spec_description) | class, slot | HTML | Spec text with markup (`[[RFC]]`, backticks) |
| [`spec_default`](annotations-spec.md#spec_default) | slot | HTML | `with default` assignment in vocab table |
| [`spec_exclude`](annotations-spec.md#spec_exclude) | class, slot | HTML | Hide class section or structural slot |
| [`spec_type_values`](annotations-spec.md#spec_type_values) | slot | HTML | Custom "Type" column in vocab table |
| [`assertions`, `assertion_id`, `assertion_text`](annotations-spec.md#class-assertion-annotations) | class | HTML | Assertion paragraphs after a class table |

The prose of a class section is not an annotation: it lives in [section prose files](annotations-spec.md#section-prose-files-not-an-annotation).

## When an Annotation Can Go

An annotation stays only while it expresses semantic metadata, a verified generator gap, or a target-artifact policy.
The right column names what would let it go; the linked [LinkML gaps](../contributing/linkml-gaps.md) entries describe the gap itself.

| Annotation | Why it is needed | Removable when |
|-----------|------------------|----------------|
| `jsonld_index` | LinkML emits no `@container` and no predicate for the key. `identifier` describes the key field of the value object, not the predicate asserted for the key, and `instantiates` describes a metamodel extension, not an RDF mapping. | LinkML can state a keyed-map predicate ([JSON-LD containers and indexes](../contributing/linkml-gaps.md#json-ld-containers-and-indexes)). |
| `jsonld_container` | LinkML emits no `@container`, so neither language maps nor id maps. | LinkML has a slot-level container setting (same gap). |
| `jsonld_context` | `schemaDefinitions` must get no scoped context although its range would infer one; a slot cannot have a scope per containing class. | LinkML can vary a slot's scope by location ([Location-dependent terms](../contributing/linkml-gaps.md#location-dependent-terms)). |
| `jsonschema_flatten_subclasses` | The TD Data Schema definition is flat. Flattening every hierarchy by rule would also change unrelated ones, such as security schemes. | Not expected: it is a JSON Schema output choice. |
| `jsonschema_oneof_dispatch` | `designates_type` identifies a LinkML class, while `scheme` values such as `basic` are vocabulary values, and the unknown-scheme fallback is a separate TD rule. | LinkML type designators can state an open extension branch ([Discriminated unions](../contributing/linkml-gaps.md#discriminated-unions)). |
| `jsonschema_enum_subset_partition`, `jsonschema_form_subset` | One `Form` class carries every `op` value, so which values apply at each location is not derivable from the class graph. | LinkML links subsets to locations ([Enum subsets per location](../contributing/linkml-gaps.md#enum-subsets-per-location)), or the model gets Form subtypes, which would change every artifact. |
| `jsonschema_prefix_members` | LinkML cannot fix the first items of an array (the TD `@context` must start with the TD context URI). | LinkML can state `prefixItems`/tuple items. |
| `dcterms:publisher` | LinkML has `contributors` but no publisher metaslot, and a contributor is not a publisher. | LinkML can model a publisher with a name and URL. |
| `spec_*` | ReSpec placement, formatting, table visibility, assertion anchors and value presentation are editorial requirements, not facts about the model. | Not expected. |

## Decision Principle

Before introducing or keeping an annotation:

1. **Can native LinkML express this, and does the target generator read it?** Prefer `exactly_one_of`, `rules`, `minimum_value`, `multivalued`, etc. See [Native LinkML Features for JSON Schema](#native-linkml-features-for-json-schema) below.
2. **Does a deterministic rule over the resolved schema graph give the result for every current use?** Then derive it instead.
3. **Is the gap already documented?** Check [LinkML gaps](../contributing/linkml-gaps.md) — a workaround may already exist.
4. **Which artifact does the concern affect?** Use `spec_*` for HTML output, `jsonschema_*` for JSON Schema output, and `jsonld_*` for JSON-LD mappings. Never mix them.
5. **Add a focused regression test** before removing an annotation or replacing it with inference.

## Native LinkML Features for JSON Schema

Before reaching for a `jsonschema_*` annotation, verify that native LinkML constructs cannot produce the required output. The following patterns generate correct JSON Schema without a custom rule.

**Inheritance and composition:**

- `mixins` — mixin slots are included in the class properties. Example: `PropertyAffordance` inherits `DataSchema` slots.
- `rules` with `preconditions`/`postconditions` — generates `if`/`then` conditional schemas. Example: a `Link` that has `sizes` must have `rel: "icon"` (`hypermedia.yaml`, `Link.rules`).
- `none_of` with `slot_conditions` — generates `not`/`anyOf`. Example: a `Link` must not have `rel: "tm:extends"`.

**Cardinality and value constraints:**

- `exactly_one_of` with two range branches — generates a `oneOf` with single-value and array variants. Example: `@type` accepts a string or an array of strings.
- `minimum_cardinality: 1` on a multivalued branch — generates `minItems: 1` in the array variant.
- `minimum_value: N` — generates `minimum: N`.
- `minimum_value: 0` combined with `none_of: [{equals_number: 0}]` — generates `exclusiveMinimum: 0` (the toolchain's JSON Schema generator rewrites the `minimum` + `not` pair). Example: `multipleOf` must be > 0.

**Extensibility and maps:**

- `extra_slots: allowed: true` — generates `additionalProperties: true`. Used on every vocabulary class except `Any`; `ThingModel` in `thing_model.yaml` and the classes of `profiles/td_jsonschema.yaml` have none.
- Multivalued inlined slots with identifier keys — generates the `additionalProperties` map pattern. Example: `securityDefinitions`, `properties`, `actions`, `events`.

**Enumerations:**

- `enum` definitions with `permissible_values` — generates inlined `{"type": "string", "enum": [...]}`. Example: `DataSchemaType`, `SecurityLocationType`, `QoPType`. Members whose values are open, such as `contentEncoding`, `contentMediaType` and the bearer `alg` and `format`, are strings with LinkML `examples`, not enums.

## JSON-LD Context Mappings

The toolchain writes `context.jsonld` as the upstream LinkML context generator emits it; no toolchain code changes it.
The annotations below record the mappings that generator cannot express, so that the schemas state them in one place.
`WotOwlGenerator` reads `jsonld_index` and `jsonld_container`; `jsonld_context` is read by no code yet.
What the generated context lacks is listed in [LinkML gaps, JSON-LD context](../contributing/linkml-gaps.md#json-ld-context).

### `jsonld_context`

**What it is for:** the scoped vocabulary of a slot's nested context.
Declared on a slot. The value is a prefix declared under the schema's `prefixes`, or `none` to state that the slot gets no scoped context even when its range class would suggest one.

```yaml
schemaDefinitions:
  annotations:
    jsonld_context: none
```

**When to use `none`:** when a slot's range class belongs to a vocabulary but the slot should not receive a scoped context. The canonical case is `schemaDefinitions`: its range is `DataSchema` (jsonschema prefix), but upstream W3C merge.js excludes it from scoped context assignment because schema definitions are opaque definition containers.

No toolchain code reads this annotation; the generated context has no scoped contexts other than the SKOS contexts of enum-ranged slots.

### `jsonld_index`

**What it does:** declares the RDF predicate represented by keys in an
inlined dictionary-valued slot. The LinkML context generator emits neither
`@container: "@index"` nor this predicate.
([LinkML gaps, Index maps](../contributing/linkml-gaps.md#index-maps-and-sets))

Declared on a slot (top-level slot or `slot_usage`). The value is a CURIE.

```yaml
properties:
  slot_uri: td:hasPropertyAffordance
  annotations:
    jsonld_index: td:name
```

Effect: `WotOwlGenerator` states the index property on the values of the slot. The classes of the `rdfs:domain` of `td:name` include the range classes of the slots that name it in `jsonld_index` (`rdf_terms.indexed_classes_by_property`). The generated JSON-LD context does not use the annotation.

Currently used on: `properties`, `actions`, `events`, `uriVariables` (TD
module, all with `td:name`) and the `properties` slot usage of `ObjectSchema`
in the JSON Schema module (`jsonschema:propertyName`).

### `jsonld_container`

**What it does:** overrides the `@container` value of a slot's JSON-LD term
definition. LinkML emits only `@index` or `@set` containers and cannot express
language maps or id maps.
([LinkML gaps, Language maps](../contributing/linkml-gaps.md#language-maps))

Declared on a slot. The value is a JSON-LD container keyword string.

```yaml
titles:
  slot_uri: td:titleInLanguage
  annotations:
    jsonld_container: "@language"
  inlined: true
  multivalued: true
  range: MultiLanguage
```

The value is the `@container` the TD context needs for the term:

- `"@language"`: a language map. Used on `titles`, `descriptions`. `WotOwlGenerator` gives the property `rdfs:range rdf:langString` (`rdf_terms.language_map_property_iris`), because the values of a language map are language-tagged strings, not the class that models the map in JSON.
- `"@id"`: an id map, where each key of the map becomes the IRI of the node it holds. Used on `securityDefinitions`, `schemaDefinitions`. No toolchain code reads this value.

The generated JSON-LD context does not use the annotation.

```yaml
securityDefinitions:
  slot_uri: td:definesSecurityScheme
  annotations:
    jsonld_container: "@id"
```

`id` maps to `@id` and must remain optional in generated JSON Schema; do not use `identifier: true`.
The security parameter member uses the native `alias: name`; its private map key has a distinct internal name.

## JSON Schema Annotations (`jsonschema_*`)

These annotations control how the toolchain's JSON Schema generator (`src/wot_toolchain/artifacts/jsonschema/generator.py`) changes the output of the upstream LinkML generator. They have **no effect** on HTML, OWL, or SHACL output.

The generator hooks read these annotations while the schema is generated. Adding an annotation to a class automatically activates the corresponding rule — no Python code changes needed.

---

### `jsonschema_flatten_subclasses`

**What it does:** merges all subclass-specific slots, as optional members, into the parent class definition and into classes that use it as a mixin, and leaves out the individual subclass `$defs`. The result is a single flat JSON Schema definition containing every slot from the parent and all its children.

**Why it exists:** the W3C TD spec defines `DataSchema` as one flat type where type-specific properties (`items`, `properties`, `minItems`, etc.) are all merged together. But LinkML's inheritance model generates separate `$defs` for `ArraySchema`, `ObjectSchema`, `NumberSchema`, etc. ([LinkML gaps](../contributing/linkml-gaps.md))

**What you need to do:**

- Add `jsonschema_flatten_subclasses: true` on the **parent** class.
- All direct subclasses are automatically merged — you do not list them.

```yaml
DataSchema:
  annotations:
    jsonschema_flatten_subclasses: true
```

**Result in generated JSON Schema:**

```json
"DataSchema": {
  "type": "object",
  "additionalProperties": true,
  "properties": {
    "type": { ... },
    "items": { ... },
    "properties": { ... },
    "minimum": { ... }
  }
}
```

Currently used on: `DataSchema`.

---

### `jsonschema_oneof_dispatch`

**What it does:** replaces a class's definition with a `oneOf` of `$ref`s to its direct subclasses (`is_a`), sorted by name. With `include_unknown: true`, a final variant is appended: the class's own definition, without identifier slots, which requires the discriminator slot and constrains it to a prefixed value (pattern `.+:.*`), so that unknown schemes do not overlap the known ones.

**Why it exists:** the W3C TD specification uses the `scheme` field value (`"basic"`, `"oauth2"`, etc.) to select which `SecurityScheme` subclass applies, and admits additional schemes with a prefixed `scheme` value. LinkML has no native discriminated-union dispatch. ([LinkML gaps, Discriminated unions](../contributing/linkml-gaps.md#discriminated-unions))

**What you need to do:**

- Add `jsonschema_oneof_dispatch` on the **parent** class with:
  - `include_unknown` — whether to add the fallback variant for prefixed values (default `false`).
  - `discriminator` — the slot the fallback variant requires and constrains to a prefixed value. It is read only when `include_unknown` is `true`, and is then required.
- The annotation adds no `const` constraint to the subclass variants.

```yaml
SecurityScheme:
  annotations:
    jsonschema_oneof_dispatch:
      value:
        discriminator: scheme
        include_unknown: true
```

**Result in generated JSON Schema (abridged):**

```json
"SecurityScheme": {
  "oneOf": [
    { "$ref": "#/$defs/APIKeySecurityScheme" },
    { "$ref": "#/$defs/BasicSecurityScheme" },
    { "$ref": "#/$defs/OAuth2SecurityScheme" },
    {
      "type": "object",
      "description": "Additional SecurityScheme not covered by known subclasses",
      "properties": { "@type": { ... }, "description": { ... }, "scheme": { "type": "string", "pattern": ".+:.*" } },
      "required": ["scheme"]
    }
  ]
}
```

Currently used on: `SecurityScheme`.

---

### `jsonschema_enum_subset_partition`

**What it does:** splits a class definition into one variant per LinkML subset of an enum. The partition reads the `in_subset` membership of each permissible value of the enum; each subset becomes a variant whose enum-typed slot accepts only that subset's values. The generator emits:

- `<Class>_element_base` — the original properties without the partitioned slot, with the original `required` list and `additionalProperties`.
- `<Class>_element_<subset>` — an `allOf` of the base and a constraint on the partitioned slot: one of the subset's values, or an array of them. The array keeps the array keywords of the original slot, such as `minItems: 1`.
- `<Class>` — a `oneOf` of `$ref`s to all subset variants.

**Why it exists:** the W3C TD specification restricts the allowed `op` values of a `Form` by where it appears (Thing level, property, action, event). LinkML generates a single `Form` definition. ([LinkML gaps, Form variants per affordance](../contributing/linkml-gaps.md#form-variants-per-affordance))

**What you need to do:**

- Add `jsonschema_enum_subset_partition` on the class with:
  - `slot` — the name of the enum-typed slot to partition.
  - `enum` — the name of the enum whose permissible values carry `in_subset`.
- Declare the subsets under the schema's `subsets` and assign each permissible value with `in_subset`. Values without `in_subset` belong to no variant.

```yaml
Form:
  class_uri: hctl:Form
  annotations:
    jsonschema_enum_subset_partition:
      value:
        slot: op
        enum: OperationType
```

```yaml
OperationType:
  permissible_values:
    readproperty:
      meaning: td:readProperty
      in_subset:
        - property_ops
```

Currently used on: `Form` (subsets `property_ops`, `action_ops`, `event_ops`, `root_ops`).

---

### `jsonschema_form_subset`

**What it does:** narrows the array `items` of a slot to one subset variant produced by `jsonschema_enum_subset_partition`. The `items` of the slot are replaced with a `$ref` to `<PartitionClass>_element_<subset>`. When the items are anything other than a plain `$ref` to the partitioned class, the items are kept and the variant is added next to them in an `allOf`; the one current case is `RootForm`, the range of `forms` in the JSON Schema profile, which gives `{"allOf": [{"$ref": "#/$defs/RootForm"}, {"$ref": "#/$defs/Form_element_root_ops"}]}`. The slot is left unchanged when it has no `items` or when no partition defines the subset.

**What you need to do:**

- Add `jsonschema_form_subset` in the class's `slot_usage` for the slot.
- Set the value to the name of a subset used by a `jsonschema_enum_subset_partition` enum.

```yaml
PropertyAffordance:
  slot_usage:
    forms:
      annotations:
        jsonschema_form_subset:
          value: property_ops
```

Currently used on: the `forms` slot usage of `Thing` (`root_ops`), `PropertyAffordance` (`property_ops`), `ActionAffordance` (`action_ops`), and `EventAffordance` (`event_ops`).

---

### `jsonschema_prefix_members`

**What it does:** fixes the first items of an array slot to the listed values. The `items` of the array become one `{"const": value}` per listed value, and the original item schema moves to `additionalItems`, so further items keep their type.

**Why it exists:** the TD `@context` is a URI or an array whose first item is the TD context URI. LinkML cannot state a fixed first item.

**What you need to do:**

- Add `jsonschema_prefix_members` on the multivalued slot expression, with the list of values the array starts with.

```yaml
# resources/schemas/profiles/td_jsonschema.yaml
JsonThing:
  slot_usage:
    atContext:
      exactly_one_of:
        - range: ThingContextUri
        - multivalued: true
          minimum_cardinality: 1
          any_of:
            - range: uri
            - range: ContextMap
              inlined: true
          annotations:
            jsonschema_prefix_members: ["https://www.w3.org/ns/wot-next/td"]
```

Currently used on: the `atContext` slot usage of `JsonThing` in the JSON Schema profile.

## `dcterms:publisher`

Appears once in each vocabulary schema module (not in `profiles/td_jsonschema.yaml`) and expresses the W3C Working Group as a structured RDF organization in the ontology header of the generated OWL (`src/wot_toolchain/artifacts/owl/header.py`).

```yaml
annotations:
  dcterms:publisher:
    "@type": schema:Organization
    schema:name: W3C Web of Things Working Group
    schema:url: https://www.w3.org/WoT/WG/
```

The value must have `@type: schema:Organization` and a non-empty `schema:name` and `schema:url`; otherwise generation fails with a `SchemaError` (exit status 5).

## CURIE-keyed annotations

An annotation whose key is a CURIE is a triple in the generated OWL. An annotation whose key has no colon, such as every `spec_*`, `jsonschema_*` and `jsonld_*` annotation, configures the toolchain and is left out of the OWL.

- **On the schema:** a CURIE key whose prefix the schema declares and whose value is a string adds a triple on the ontology header. The value must be an IRI (contain `://`), or generation fails with a `SchemaError`. Example: `owl:priorVersion: https://www.w3.org/2022/wot/td/v1.1` in `thing_description.yaml`.
- **On a class, slot or enum:** the value of `rdfs:seeAlso`, `rdfs:subClassOf` and `rdfs:isDefinedBy` becomes an IRI when it starts with `http://`, `https://` or `urn:`; the value of `rdfs:subPropertyOf` becomes an IRI when it is a CURIE the schema can expand. Any other value is a plain literal. Examples: `OperationType` has `rdfs:subClassOf: http://schema.org/Enumeration` (`hypermedia.yaml`), and `description` and `descriptions` have `rdfs:subPropertyOf: dcterms:description` (`thing_description.yaml`).

Prefer the native `see_also` metaslot over an `rdfs:seeAlso` annotation; the schemas use `see_also`.
