# OWL ontologies

How to author LinkML schema YAML so the OWL generation pipeline (`preprocess_for_gen_owl` → `WotOwlGenerator` → `post_process_owl`, under `src/wot_toolchain/artifacts/owl/`) produces correct OWL ontologies. `preprocess_for_gen_owl` merges the imports of the vocabulary schema, `WotOwlGenerator` subclasses the upstream OWL generator, and `post_process_owl` serializes the graph as Turtle. The options under `generators.owl` in `wot-toolchain.yaml` (`metadata_profile: rdfs`, `only_root_schema: true`, `permissible_values: instance`) select the published shape: descriptions as `rdfs:comment`, one ontology per vocabulary namespace, and enum values typed by their enum class. Cross-references: [LinkML Naming Conventions](../reference/naming-conventions.md), [Postprocessor Conventions](../contributing/postprocessors.md), [LinkML gaps](../contributing/linkml-gaps.md). How the generated ontologies differ from the published TD 1.1 ontologies is recorded only in [OWL differences](../differences/owl.md).

## 1. OWL Property Types and `implements`

**Rule: declare `implements` with the correct OWL property type on a slot whose property type does not follow from its range.**

Rationale: gen-owl infers property type from range (object range → `owl:ObjectProperty`, datatype range → `owl:DatatypeProperty`). LinkML ranges and OWL ranges do not always align. The `implements` metaslot overrides the inference.

Valid values:
- `owl:ObjectProperty` — range is another OWL class or resource
- `owl:DatatypeProperty` — range is a literal (string, integer, datetime, etc.)
- `owl:AnnotationProperty` — metadata properties outside the OWL logical model

```yaml
# ObjectProperty — range is a class (VersionInfo)
version:
  slot_uri: td:hasVersionInfo
  implements:
    - owl:ObjectProperty
  range: VersionInfo

# DatatypeProperty — range is a literal
instance:
  slot_uri: td:instance
  implements:
    - owl:DatatypeProperty
  range: string
```

**Rule: a URI value that names no node of the Thing Description is a datatype property; a name that refers to a node the Thing Description defines is an object property ranging over the class of that node.**

Rationale: an object property without a range says nothing about its values, and an object property with an `xsd` range is wrong. Neither slot kind declares `implements`; the range decides.

```yaml
# DatatypeProperty, rdfs:range xsd:anyURI — the value is an endpoint URI
authorization:
  slot_uri: wotsec:authorization
  range: uri

# ObjectProperty, rdfs:range wotsec:SecurityScheme — the value is the name
# of an entry of securityDefinitions
security:
  slot_uri: td:hasSecurityConfiguration
  range: SecurityScheme
```

Generated: `hctl:hasAnchor`, `wotsec:proxy`, `wotsec:authorization`, `wotsec:token` and `wotsec:refresh` are `owl:DatatypeProperty` with `rdfs:range xsd:anyURI`. `td:hasSecurityConfiguration` is an `owl:ObjectProperty` with `rdfs:range wotsec:SecurityScheme`, and `hctl:hasAdditionalOutputSchema` one with `rdfs:range jsonschema:DataSchema`. The JSON-LD context does not follow this rule yet: it coerces both kinds with `@type: @id` (see [LinkML gaps, URI and @id coercion](../contributing/linkml-gaps.md#uri-and-id-coercion)).

## 2. The Three-Way Split: JSON Key, OWL IRI, JSON-LD Bridge

A single concept has three distinct identifiers:

| Aspect | Source | Example |
|--------|--------|---------|
| JSON key | slot name (or `alias`) | `version` |
| OWL property IRI | `slot_uri` | `td:hasVersionInfo` |
| Bridge | JSON-LD context entry | `"version": {"@type": "@id", "@id": "hasVersionInfo"}`, resolved against the `td` `@vocab` |

**Rule: `slot_uri` determines OWL identity. Slot name determines JSON key. Never assume they match.**

Rationale: the upstream WoT specification uses short JSON keys (`forms`, `actions`, `version`) that map to longer OWL IRIs (`td:hasForm`, `td:hasActionAffordance`, `td:hasVersionInfo`) via JSON-LD context. Changing slot names to match OWL local names would break JSON Schema output.

```yaml
# slot name "forms" → JSON key "forms"
# slot_uri td:hasForm → OWL property <https://www.w3.org/2019/wot/td#hasForm>
# JSON-LD context: "forms": {"@type": "@id", "@id": "hasForm"}
forms:
  slot_uri: td:hasForm
  range: Form
  multivalued: true
```

## 3. The `alias` Pattern

When multiple OWL properties must serialize to the same JSON key in different classes, use distinct LinkML slot names with `alias` to map each to the shared JSON key.

**Rule: use distinct slot names + `alias` when two OWL properties share a JSON key. Each slot gets its own `slot_uri`.**

Rationale: LinkML slot names are globally unique. Without `alias`, two properties needing the same JSON key `"in"` would require the same slot name — impossible if they map to different OWL IRIs.

```yaml
# Top-level slot for Basic/Digest/Bearer — OWL property wotsec:in
in:
  slot_uri: wotsec:in
  range: SecurityLocationType

# Class attribute for APIKeySecurityScheme — OWL property wotsec:apikeyIn
# alias maps it to same JSON key "in"
attributes:
  apikeyIn:
    alias: in
    slot_uri: wotsec:apikeyIn
    range: SecurityLocationType
```

The same pattern applies when JSON Schema keywords collide with OWL property names:

```yaml
# wotsec:oneOf (not JSON Schema oneOf)
security_oneOf:
  alias: oneOf
  slot_uri: wotsec:oneOf
  range: string
  multivalued: true

# wotsec:name (not the TD affordance name)
"@name":
  alias: name
  slot_uri: wotsec:name
  range: string
```

## 4. Slot Placement: Attributes vs Top-Level Slots

**Rule: a slot that should become an OWL property needs a `slot_uri`. It may be a top-level slot (under `slots:`) or an attribute of a class that has a `class_uri`.**

Rationale: upstream gen-owl gives a class attribute no `rdfs:range` and drops an attribute that shares its IRI with another. `WotOwlGenerator` emits the attributes of each class as properties of their own, with range and domain (`_add_class_properties` in `src/wot_toolchain/artifacts/owl/generator.py`). A `slot_usage` that gives a slot another `slot_uri`, such as `ObjectSchema.properties` with `jsonschema:properties`, becomes a property of its own too.

```yaml
# top-level slot
slots:
  version:
    slot_uri: td:hasVersionInfo
    range: VersionInfo

# class attribute with slot_uri, emitted as a property with rdfs:range
classes:
  VersionInfo:
    class_uri: td:VersionInfo
    attributes:
      instance:
        slot_uri: td:instance
        implements:
          - owl:DatatypeProperty
        range: string
```

**Rule: when two classes define the same property IRI, give it the same range in both.** A property has one `rdfs:range`; generation fails with a `SchemaError` that names both ranges otherwise.

**Rule: slots without `slot_uri` and classes without `class_uri` are implementation artifacts. They have no OWL counterpart and the generator skips them.**

Examples: `atContext` (JSON-LD `@context`), `atType` (JSON-LD `@type`), identifier slots for JSON map keys.

Classes carry no `owl:Restriction` or cardinality axioms: `WotOwlGenerator.get_own_slots` returns no slots, and value constraints are published as SHACL (see [LinkML gaps, Restrictions](../contributing/linkml-gaps.md#restrictions)).

## 5. Annotations as Workarounds for gen-owl Literal Bug

Several RDF predicates expect `URIRef` objects, but gen-owl emits annotation values as `Literal` strings.

**Rule: use annotation syntax in schema YAML for these predicates. `WotOwlGenerator.add_metadata` (`src/wot_toolchain/artifacts/owl/generator.py`) emits these values as URIRefs instead of Literals.**

Affected predicates:

| Predicate | Purpose | Example value |
|-----------|---------|---------------|
| `rdfs:seeAlso` | Related resource | `http://schema.org/version` |
| `rdfs:subClassOf` | Class hierarchy | `http://schema.org/Enumeration` |
| `rdfs:subPropertyOf` | Property hierarchy | `dcterms:description` |

```yaml
# Sub-property annotation on a slot (thing_description.yaml)
description:
  slot_uri: td:description
  annotations:
    rdfs:subPropertyOf: dcterms:description
```

The generator expands the CURIE `dcterms:description` to an IRI, and emits `rdfs:seeAlso`, `rdfs:subClassOf` and `rdfs:isDefinedBy` values that start with `http://`, `https://` or `urn:` as IRIs. For `rdfs:seeAlso`, prefer the native LinkML `see_also:` metaslot, which the schemas use today (`version` has `see_also: [schema:version]`); the annotation path is still supported.

**Note:** `rdfs:isDefinedBy` and `skos:inScheme` are NOT handled via annotations — see §5a below.

### 5a. Automatic `rdfs:isDefinedBy` and `skos:inScheme`

Both predicates are added automatically by the toolchain, not via schema annotations. This avoids cluttering every class and slot with repetitive per-element annotations.

| Predicate | Source | Mechanism |
|-----------|--------|-----------|
| `rdfs:isDefinedBy` | `WotOwlGenerator.add_metadata` | Adds `rdfs:isDefinedBy <ontology-iri>` to every local subject (class/property in module namespace) |
| `skos:inScheme` | gen-owl via `from_schema` | LinkML `from_schema` has `slot_uri: skos:inScheme`; gen-owl emits it natively. Its value is the vocabulary schema's `id`, which is already the ontology IRI |

**Rule: do NOT add `rdfs:isDefinedBy` or `skos:inScheme` annotations in schema YAML. The toolchain handles them automatically.**

Rationale: these are mechanical metadata — every term in a module is defined by that module's ontology. Repeating `rdfs:isDefinedBy: https://www.w3.org/2019/wot/td` on every class and slot adds noise without information. The generator uses the ontology IRI as the value, keeping schema files focused on modeling semantics.

## 6. Domain Declarations — Hybrid Approach

### Problem

OWL properties need domain declarations. Two distinct cases:

1. **Single-domain** — property belongs to exactly one class (e.g., `td:isSafe` → `ActionAffordance`)
2. **Multi-domain** — property shared across classes (e.g., `td:description` → `Thing`, `InteractionAffordance`, `SecurityScheme`, `DataSchema`)

### OWL Semantics

Multiple `rdfs:domain` triples create an OWL **intersection**: the subject must be an instance of ALL listed classes simultaneously. This is wrong for shared properties. A single `rdfs:domain` whose value is the `owl:unionOf` of the classes says that the subject is an instance of at least one of them.

### Decision

| Case | Generated | Source |
|------|-----------|--------|
| Slot with `domain:` | `rdfs:domain <class>` | the `domain:` field in schema YAML |
| Slot without `domain:`, used by one class | `rdfs:domain <class>` | the class that uses it |
| Slot without `domain:`, used by 2+ classes | `rdfs:domain [ a owl:Class ; owl:unionOf ( ... ) ]` | the classes that use it |

`WotOwlGenerator._domain_classes` derives the classes from class→slot membership (`domain_classes_by_property` in `src/wot_toolchain/artifacts/rdf_terms.py`), including `slot_usage` and class attributes; `_class_or_union` builds the union. No lookup table is hardcoded. A property named by `jsonld_index` also gets the classes whose instances it indexes.

### Single-Domain: Schema `domain:` Field

LinkML `SlotDefinition.domain` accepts a single class name. It works on top-level slots and on class attributes.

```yaml
# Top-level slot — domain: directly on the slot
slots:
  version:
    slot_uri: td:hasVersionInfo
    domain: Thing
    implements:
      - owl:ObjectProperty
    range: VersionInfo

# Class attribute — domain: also works
classes:
  ActionAffordance:
    attributes:
      safe:
        slot_uri: td:isSafe
        domain: ActionAffordance
        range: boolean
```

Produces:

```turtle
td:hasVersionInfo rdfs:domain td:Thing .
td:isSafe rdfs:domain td:ActionAffordance .
```

**Rule: add `domain: ClassName` to every slot/attribute that belongs to exactly one class.** A declared domain wins over the classes that use the slot.

### Multi-Domain: union domain

For properties used by 2+ classes, leave out `domain:`. The generator emits one `rdfs:domain` with the union of the classes:

```turtle
td:description
    rdfs:domain
        [
            rdf:type owl:Class ;
            owl:unionOf (
                jsonschema:DataSchema
                wotsec:SecurityScheme
                td:InteractionAffordance
                td:Thing
            ) ;
        ] ;
```

**Rule: do NOT add `domain:` to multi-domain slots. The union is derived automatically.**

### Rationale

1. **Semantic correctness:** a single class or a union keeps the domain from turning into an intersection.
2. **Upstream comparison:** the published WoT ontologies use `schema:domainIncludes` for multi-domain properties; see [OWL differences](../differences/owl.md).
3. **LinkML limitation:** `SlotDefinition.domain` is `str | ClassDefinitionName | None`, a single class only. No native way to express multi-domain (see [LinkML gaps, Multiple domains](../contributing/linkml-gaps.md#multiple-domains)).
4. **No hardcoded tables:** both mechanisms derive from schema structure: `domain:` field for single, class membership for multi.

## 7. Enum-to-OWL Patterns

Enums with `enum_uri` produce OWL classes whose permissible values are typed instances of the class.

**Rule: set `enum_uri` on enums that represent OWL classes. Set `meaning` on permissible values for individual IRIs.**

```yaml
OperationType:
  enum_uri: td:OperationType
  annotations:
    rdfs:subClassOf:
      value: http://schema.org/Enumeration
  permissible_values:
    readproperty:
      meaning: td:readProperty
      description: Identifies the read operation on Property Affordances.
    writeproperty:
      meaning: td:writeProperty
      description: Identifies the write operation on Property Affordances.
```

**Rule: enums without `enum_uri` (or with a `linkml:` one) are JSON Schema validation enums only. `WotOwlGenerator.add_enum` skips them, and a slot ranging over one is a datatype property with range `xsd:string`.**

Exception: when every value of such an enum has a `meaning` that names a class, a slot ranging over it is an `owl:ObjectProperty` whose range is an `owl:oneOf` of those classes (`rdf_terms.py`, `WotOwlGenerator`). `wotsec:scheme` and `jsonschema:type` are built this way.

### 7.1 Generated shape

| Element | Emitted triples |
|---------|-----------------|
| Enum | `a owl:Class`, `rdfs:label`, `rdfs:comment` (the description), `skos:note` (each comment), `rdfs:isDefinedBy <ontology>`, `skos:inScheme <ontology>` |
| Enum with `rdfs:subClassOf` annotation | additionally `rdfs:subClassOf <IRI>`, e.g. `schema:Enumeration` |
| Permissible value with `meaning` | IRI = `meaning`; `a <Enum>`, `rdfs:label` (the local name of `meaning`), `rdfs:comment`, `skos:note`, `rdfs:isDefinedBy <ontology>` (own namespace only) |
| Permissible value without `meaning` | nothing |

`rdfs:subClassOf schema:Enumeration` is not added by code. It comes from the schema annotation on `OperationType` (`resources/schemas/hypermedia.yaml`), which `WotOwlGenerator.add_metadata` emits as an IRI. Only `td:OperationType` carries it today.

Emitted by `WotOwlGenerator.add_enum` and `_add_enum_instance` in `src/wot_toolchain/artifacts/owl/generator.py`.

### 7.2 Not emitted

- `owl:NamedIndividual` declaration on values
- `owl:oneOf` covering axiom on the enum class
- `skos:Concept` typing
- `linkml:permissible_values`

### 7.3 Decision

**Rule: an enum is an open class whose values are typed instances, following the schema.org enumeration pattern, not the closed `owl:oneOf` enumeration of OWL textbooks.**

Consequence: the OWL enum class has no closure axiom, so the ontology does not state that the listed values are the only members. The closed value set is enforced by the validation artifacts instead:

- SHACL: `sh:in ( td:readProperty ... )` on `hctl:hasOperationType` (`shacl/shapes.shacl.ttl` in the output directory)
- JSON Schema: `"enum": [ "readproperty", ... ]` in the array branch of `op` (`jsonschema/jsonschema.json` in the output directory)

### 7.4 Option

Selected by `permissible_values: instance` under `generators.owl` in `wot-toolchain.yaml`, which `load_config` turns into `OwlOptions(permissible_values=PermissibleValueKind.INSTANCE)` (`src/wot_toolchain/artifacts/owl/options.py`). The other kinds (`CLASS`, `INDIVIDUAL`) fall through to upstream `add_enum`.

### 7.5 Example (`owl/td.ttl`, abridged)

```turtle
td:OperationType
    rdf:type owl:Class ;
    rdfs:label "OperationType"@en ;
    rdfs:subClassOf schema:Enumeration ;
    rdfs:comment "Well-known operation types for WoT interaction model. ..."@en ;
    rdfs:isDefinedBy <https://www.w3.org/2019/wot/td> ;
    skos:inScheme <https://www.w3.org/2019/wot/td> ;
.

td:readProperty
    rdf:type td:OperationType ;
    rdfs:label "readProperty"@en ;
    rdfs:comment "Identifies the read operation on Property Affordances to retrieve the corresponding data."@en ;
    rdfs:isDefinedBy <https://www.w3.org/2019/wot/td> ;
.
```

## 8. Other generated output

- **Ontology header:** from the schema metadata: `dcterms:title "<title> Ontology"@en`, `rdfs:label`, `rdfs:comment`, `vann:*`, `owl:versionInfo`, `dcterms:license`, `dcterms:creator`, the structured `dcterms:publisher` annotation, and other CURIE-keyed IRI annotations such as `owl:priorVersion` (`artifacts/owl/header.py`).
- **No `owl:imports`:** the generated ontologies import nothing; a foreign term is declared with its kind and `rdfs:isDefinedBy` its vocabulary.
- **Language maps:** a slot with `jsonld_container: "@language"` gets range `rdf:langString`.
- **`Any`:** a slot with range `Any` is a datatype property with no range.
- **Labels:** an `alias` is used as `rdfs:label`; labels and comments are tagged `@en`.
- **Dropped:** `rules`, `none_of`, type facets, an `is_a` to a class without `class_uri`, and mixins from other vocabularies (not made superclasses).

## 9. Differences from the published ontologies

The generated ontologies differ from the published TD 1.1 ontologies, for example in `owl:Class`-only typing, `rdfs:domain` and `rdfs:range` instead of single-class includes, and `rdfs:isDefinedBy` values. Every difference, with its status, is recorded in [OWL differences](../differences/owl.md); check there before treating an OWL diff as a bug.
