# JSON Schema

The generated JSON Schema (`resources/gens/jsonschema/jsonschema.json`) is compared with the td-next JSON Schema from `w3c/wot-thing-description`, kept as `resources/upstream/schemas/td20-json-schema-validation.json` (draft-07, version `1.1-12-March-2025`).

## Method

`tests/conformance/test_json_schema_vs_upstream.py` validates every TD instance in `tests/resources/td/<topic>/{valid,invalid}/*.jsonld` with both schemas. Where the verdicts differ, the generated verdict must be recorded in `tests/resources/approved_divergences/jsonschema.yaml`; any other difference fails the test. The structural differences below were read from the two schema files.

## Approved verdict differences

The generated schema rejects these instances, which the upstream schema accepts. Each one is an entry in `approved_divergences/jsonschema.yaml`.

| Rule | Upstream | Generated |
|---|---|---|
| `@type` arrays (Thing, affordances, data schemas, every security scheme) | No `minItems`; `[]` is accepted | `minItems: 1` |
| `@context` array | No `minItems`; `[]` is accepted | Must start with `https://www.w3.org/ns/wot-next/td` |
| `scopes` (forms, OAuth2) and `hreflang` arrays | No `minItems` | `minItems: 1` |
| Link `sizes` | No pattern | Pattern `{Height}x{Width}` |
| Data schema `pattern`, `contentEncoding`, `contentMediaType` | Unconstrained on property affordances and nested data schemas | `type: string` |
| Data schema `properties` | Unconstrained | `type: object`, a map of data schemas |
| Combo security scheme | A malformed `allOf` next to `oneOf` can make one branch match | Exactly one of `oneOf` or `allOf`, each with `minItems: 2` |
| OAuth2 `flow` | Not required | Required |

## Other differences

These differences do not change a verdict on the current test instances.

- **`@context`.** As a string, only `https://www.w3.org/ns/wot-next/td` is accepted; as an array, the first item must be that URI (`jsonschema_prefix_members` in `profiles/td_jsonschema.yaml`) and the other items are a URI or a context map. The TD 1.0 and 1.1 context URIs are rejected.
- **`@type`.** Each `@type` rejects `tm:ThingModel`, so a Thing Model is not a valid TD.
- **Links.** A link with `sizes` must have `rel: "icon"`, and `rel: "tm:extends"` is rejected (`Link.rules` and `none_of` in `hypermedia.yaml`).
- **`hreflang`.** A BCP 47 `pattern` applies to the string and to each array item.
- **Security schemes.** The `oneOf` over the schemes is sorted by name, with the extension branch last. The extension branch is the base scheme (`@type`, `description`, `descriptions`, `proxy`) with `scheme` matching `.+:.*`, an unnamed inline branch instead of the named `additionalSecurityScheme`. `AutoSecurityScheme` rejects `name`; basic and bearer `in` reject `uri`; API key `in` is not required.
- **Forms.** Forms are split by location (`Form_element_property_ops`, `_action_ops`, `_event_ops`, `_root_ops`), each allowing only the operation types valid there; `op` arrays and the Thing-level `forms` have `minItems: 1`.
- **Empty collections.** `schemaDefinitions` has `minProperties: 1`; `profile` and `enum` arrays have `minItems: 1`, and `enum` has `uniqueItems: true`.
- **Open values.** `contentEncoding`, `contentMediaType` and the bearer `alg` and `format` are strings with `examples`, not enums.
- **Structure.** `multipleOf` is a number, `links` items reference `Link`, `additionalResponses` items reference their own definition, objects allow `additionalProperties`, and the `MultiLanguage` definition is not referenced. `response.contentType` is optional.

How these rules are produced is described in [LinkML gaps](../contributing/linkml-gaps.md#json-schema).
