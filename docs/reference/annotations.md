# Annotations

Annotations tell a generator what LinkML cannot express. For the specification annotations (`spec_*`), see [specification annotations](spec-annotations.md).

| Annotation | On | Affects | Meaning |
|---|---|---|---|
| [`jsonschema_flatten_subclasses`](#jsonschema_flatten_subclasses) | class | JSON Schema | Merge the subclasses' members into the class |
| [`jsonschema_oneof_dispatch`](#jsonschema_oneof_dispatch) | class | JSON Schema | `oneOf` of the subclasses, chosen by a discriminator |
| [`jsonschema_enum_subset_partition`](#jsonschema_enum_subset_partition) | class | JSON Schema | One variant of the class per enum subset |
| [`jsonschema_form_subset`](#jsonschema_form_subset) | slot usage | JSON Schema | Point a slot at one of those variants |
| [`jsonschema_prefix_members`](#jsonschema_prefix_members) | slot expression | JSON Schema | Fix the first items of an array |
| [`jsonld_index`](#jsonld_index-and-jsonld_container) | slot | OWL | Property the keys of a map stand for |
| [`jsonld_container`](#jsonld_index-and-jsonld_container) | slot | OWL | `@language` or `@id` map |
| `jsonld_context` | slot | nothing yet | Intended scope of a term |
| [`dcterms:publisher`](#dctermspublisher) | schema | OWL | Structured publisher of the ontology |
| [CURIE keys](#curie-keys) | schema, class, slot, enum | OWL | Extra triples |

## `jsonschema_flatten_subclasses`

```yaml
DataSchema:
  annotations:
    jsonschema_flatten_subclasses: true
```

`$defs.DataSchema` gets the members of `ArraySchema`, `ObjectSchema`, `NumberSchema`, … as optional properties; the subclasses get no definition of their own.

## `jsonschema_oneof_dispatch`

```yaml
SecurityScheme:
  annotations:
    jsonschema_oneof_dispatch:
      value:
        discriminator: scheme
        include_unknown: true
```

```json
"SecurityScheme": {"oneOf": [
  {"$ref": "#/$defs/APIKeySecurityScheme"},
  {"$ref": "#/$defs/BasicSecurityScheme"},
  …,
  {"description": "Additional SecurityScheme not covered by known subclasses", "properties": {"scheme": {"pattern": ".+:.*"}, …}}
]}
```

`include_unknown` adds the last branch, for extension schemes such as `ex:custom`; `discriminator` is only read then.

## `jsonschema_enum_subset_partition`

```yaml
Form:
  annotations:
    jsonschema_enum_subset_partition:
      value:
        slot: op
        enum: OperationType
```

The enum values carry subsets:

```yaml
    readproperty:
      meaning: td:readProperty
      in_subset:
        - property_ops
```

Result: `Form_element_base` plus `Form_element_property_ops`, `_action_ops`, `_event_ops`, `_root_ops`, each allowing only its subset of `op` values.

## `jsonschema_form_subset`

```yaml
PropertyAffordance:
  slot_usage:
    forms:
      annotations:
        jsonschema_form_subset:
          value: property_ops
```

```json
"forms": {"type": "array", "minItems": 1, "items": {"$ref": "#/$defs/Form_element_property_ops"}}
```

## `jsonschema_prefix_members`

From `resources/schemas/profiles/td_jsonschema.yaml`:

```yaml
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

```json
{"type": "array", "minItems": 1,
 "items": [{"const": "https://www.w3.org/ns/wot-next/td"}],
 "additionalItems": {"anyOf": [{"type": "string", "format": "uri"}, {"$ref": "#/$defs/ContextMap"}]}}
```

## `jsonld_index` and `jsonld_container`

```yaml
properties:
  slot_uri: td:hasPropertyAffordance
  annotations:
    jsonld_index: td:name

titles:
  slot_uri: td:titleInLanguage
  annotations:
    jsonld_container: "@language"
```

They record the JSON-LD shape of a map. Only the OWL generator reads them: `jsonld_index` adds the indexed classes to the property's domain, and `@language` gives range `rdf:langString`. The JSON-LD context generator ignores them.

## `dcterms:publisher`

```yaml
annotations:
  dcterms:publisher:
    "@type": schema:Organization
    schema:name: W3C Web of Things Working Group
    schema:url: https://www.w3.org/WoT/WG/
```

Written to the ontology header. A value without `@type: schema:Organization`, `schema:name` and `schema:url` stops the run (exit 4).

## CURIE keys

An annotation whose key contains a colon becomes an OWL triple; any other key is toolchain configuration and stays out of the OWL.

```yaml
# thing_description.yaml, schema level
annotations:
  owl:priorVersion: https://www.w3.org/2022/wot/td/v1.1

# a slot
description:
  annotations:
    rdfs:subPropertyOf: dcterms:description
```

`rdfs:seeAlso`, `rdfs:subClassOf` and `rdfs:isDefinedBy` values that start with `http://`, `https://` or `urn:` become IRIs; `rdfs:subPropertyOf` CURIEs are expanded.
