# Schema conventions

Rules for the schemas in `resources/schemas/`, each with a real example.

## Names

- Classes and enums: `PascalCase` (`PropertyAffordance`, `OperationType`).
- Slots: the TD JSON name, usually `camelCase` (`securityDefinitions`, `uriVariables`).
- Enum values: the exact string from the specification (`readproperty`).

## Every term has an IRI and a range

```yaml
  version:
    description: >-
      Provides version information.
    slot_uri: td:hasVersionInfo
    domain: Thing
    implements:
      - owl:ObjectProperty
    range: VersionInfo
    inlined: true
    see_also:
      - schema:version
```

- `slot_uri` / `class_uri`: required for every published term; without it the term is missing from OWL.
- `range`: always explicit; otherwise `default_range: string` applies silently.
- `domain`: set it when exactly one class uses the slot; leave it out for shared slots, which get a union domain.
- `implements`: only when the OWL property kind does not follow from the range.
- `see_also`: becomes `rdfs:seeAlso`.

## Shared slots vs attributes

| Where | When |
|---|---|
| top-level `slots:` | used by several classes (`title`, `forms`) |
| class `attributes:` | used by one class (`VersionInfo.instance`) |

## Prefixes

| Schema | Prefix |
|---|---|
| `thing_description.yaml` (root) | `td` |
| `hypermedia.yaml` | `hctl` |
| `wot_security.yaml` | `wotsec` |
| `jsonschema.yaml` | `jsonschema` |

A term belongs in the schema that owns its prefix. Exception: `OperationType` lives in `hypermedia.yaml` with `enum_uri: td:OperationType`.

## Maps, arrays and references

| `inlined` | `multivalued` | Range has `identifier: true` | JSON |
|---|---|---|---|
| yes | yes | yes | map keyed by the identifier (`properties`) |
| yes | yes | no | array of objects (`forms`) |
| no | yes | — | array of references or strings (`security`) |

```yaml
  InteractionAffordance:
    attributes:
      name:
        identifier: true
        annotations:
          spec_exclude: true
```

One identifier per class; pair it with `spec_exclude: true`, since a map key is not a vocabulary term.

## Descriptions

`description` is plain text: it goes to JSON Schema, OWL and SHACL. Put `[[RFC…]]` references and backticks in [`spec_description`](spec-annotations.md#spec_description).

## Enums

```yaml
  OperationType:
    enum_uri: td:OperationType
    permissible_values:
      readproperty:
        meaning: td:readProperty
        description: Identifies the read operation on Property Affordances.
```

- With `enum_uri`, the enum is an OWL class and each value with a `meaning` an individual of it.
- Without `enum_uri`, the enum only constrains JSON Schema and SHACL, and its slots are `xsd:string` in OWL.
- Give every value a `description`: it fills the specification's enum tables.
