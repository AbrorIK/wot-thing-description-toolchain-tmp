# Add a property

Add an optional `firmware` term to `VersionInfo`, the class behind a Thing's `version`.

## The change

In `resources/schemas/thing_description.yaml`, under `VersionInfo` → `attributes`, after `model`:

```yaml
      firmware:
        description: >-
          Provides the version of the firmware running on the device that the Thing represents.
        slot_uri: td:firmware
        domain: VersionInfo
        range: string
        annotations:
          spec_description: >-
            Provides the version of the firmware running on the device that the Thing represents
            (e.g., `2.1.0`).
```

Regenerate:

```bash
uv run wot-toolchain generate-wot-resources
```

## What changes

JSON Schema, `$defs.VersionInfo.properties`:

```json
"firmware": {
  "description": "Provides the version of the firmware running on the device that the Thing represents.",
  "type": "string"
}
```

JSON-LD context:

```json
"firmware": {"@id": "firmware"}
```

Specification, a new row in the `VersionInfo` table:

```html
<tr class="rfc2119-table-assertion" id="td-vocab-firmware--VersionInfo">
  <td><code>firmware</code></td>
  <td>Provides the version of the firmware running on the device that the Thing represents (e.g., <code>2.1.0</code>).</td>
  <td>optional</td>
  <td><a href="…#string"><code>string</code></a></td>
</tr>
```

Assertion CSV:

```
"td-vocab-firmware--VersionInfo","null","firmware Provides the version … (e.g., 2.1.0). optional string"
```

OWL, `owl/td.ttl`:

```turtle
td:firmware
    rdf:type owl:DatatypeProperty ;
    rdfs:label "firmware"@en ;
    rdfs:comment "Provides the version of the firmware running on the device that the Thing represents."@en ;
    rdfs:domain td:VersionInfo ;
    rdfs:range xsd:string .
```

SHACL, in the `VersionInfo` shape:

```turtle
[ sh:path td:firmware ;
  sh:datatype xsd:string ;
  sh:maxCount 1 ;
  sh:nodeKind sh:Literal ]
```

## What each key does

| Key | Effect |
|---|---|
| `description` | JSON Schema `description`, OWL `rdfs:comment`, SHACL `sh:description` |
| `spec_description` | Table cell and CSV text; backticks become `<code>` |
| `slot_uri` | The IRI `td:firmware`; without it the term is missing from OWL |
| `domain` | OWL `rdfs:domain`; without it, derived from the classes using the slot |
| `range` | Type in JSON Schema, table, OWL and SHACL |

## Update the snapshots

The JSON Schema, context and specification are snapshot-tested, so the change fails `tests/goldens/test_snapshots.py` until you accept it:

```bash
uv run pytest tests/goldens/test_snapshots.py --update-goldens
```

Commit the updated `tests/resources/snapshots/` with the schema change. Next: [check the change](check-a-change.md).
