# Add a class or an enum

Variations on [add a property](add-property.md). Each shows the YAML and what changes.

## Required

```yaml
      firmware:
        required: true
```

- JSON Schema: `"required": ["instance", "firmware"]`
- Table and CSV: `mandatory`
- SHACL: `sh:minCount 1`

## Multivalued

```yaml
      firmware:
        multivalued: true
```

- JSON Schema: `{"type": "array", "items": {"type": "string"}}`
- Table: `Array of string`
- SHACL: no `sh:maxCount 1`

## Default value

```yaml
      firmware:
        annotations:
          spec_default: true
```

- Table: `with default`, linking to `#sec-default-values`
- The value itself is a row you add to the default-values table in `resources/index.template.html`.
- `ifabsent:` only adds `sh:defaultValue` to SHACL. Neither key adds a JSON Schema `default`.

## An enum

```yaml
enums:
  FirmwareChannel:
    description: Release channel of the firmware.
    permissible_values:
      stable:
        description: Released firmware.
      beta:
        description: Pre-release firmware.
```

With `range: FirmwareChannel`:

- JSON Schema: `{"type": "string", "enum": ["stable", "beta"]}`
- Table: `string (e.g., stable, or beta)`; use [`spec_type_values`](../reference/spec-annotations.md#spec_type_values) with `mode: one_of` for an exhaustive list
- SHACL: `sh:in ( "stable" "beta" )`
- OWL: no change. For OWL individuals, give the enum an `enum_uri` and each value a `meaning`; see [schema conventions](../reference/schema-conventions.md#enums).

## A class

```yaml
  Firmware:
    class_uri: td:Firmware
    description: >-
      Describes the firmware running on the device that the Thing represents.
    attributes:
      firmwareVersion:
        description: Version string of the firmware.
        slot_uri: td:firmwareVersion
        domain: Firmware
        range: string
        required: true
```

- JSON Schema: `$defs.Firmware` with `"required": ["firmwareVersion"]`
- OWL: `td:Firmware a owl:Class`
- Specification: a new `Firmware` table, and `td-vocab-firmwareVersion--Firmware` in the CSV

Then use it as a range, `firmware: {range: Firmware, inlined: true}`:

- JSON Schema: `{"$ref": "#/$defs/Firmware"}`
- OWL: `td:firmware` becomes an `owl:ObjectProperty` with range `td:Firmware`
- Context: `"@type": "@id"`

## One object or an array

```yaml
      firmware:
        range: Firmware
        exactly_one_of:
          - range: Firmware
            inlined: true
          - range: Firmware
            multivalued: true
            inlined_as_list: true
```

- JSON Schema: `"oneOf": [{"$ref": "#/$defs/Firmware"}, {"type": "array", "items": {"$ref": "#/$defs/Firmware"}}]`
- Table: `Firmware or Array of Firmware`
- Put the inlining keys on each branch; without them the branches become references (`{"type": "string"}`).
