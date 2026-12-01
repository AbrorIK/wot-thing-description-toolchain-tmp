# Differences from upstream

How the generated artifacts differ from the published ones. Reviewed differences are recorded in `tests/resources/approved_divergences/` and checked by the tests; anything else is undecided.

| Artifact | Compared with | Record |
|---|---|---|
| JSON Schema | td-next schema, `resources/upstream/schemas/td20-json-schema-validation.json` | `jsonschema.yaml` (30 instances) |
| OWL | `ontology/*.ttl` in `w3c/wot-thing-description` | `owl.yaml` (12 entries) |
| JSON-LD context | TD 1.1 context, `https://www.w3.org/2022/wot/td/v1.1` | — |
| SHACL | `validation/td-validation.ttl` in `w3c/wot-thing-description` | — |

## JSON Schema

The generated schema rejects these; upstream accepts them:

| Rule | Generated |
|---|---|
| `@type` arrays | `minItems: 1` |
| `@context` | must be, or start with, `https://www.w3.org/ns/wot-next/td` |
| `scopes`, `hreflang` arrays | `minItems: 1` |
| Link `sizes` | pattern `{Height}x{Width}` |
| `pattern`, `contentEncoding`, `contentMediaType` | `type: string` |
| data schema `properties` | `type: object` |
| combo scheme | exactly one of `oneOf` / `allOf`, each `minItems: 2` |
| OAuth2 `flow` | required |

Also: `@type` rejects `tm:ThingModel`; a link with `sizes` needs `rel: "icon"`; forms are split per affordance with their allowed `op` values; the extension security scheme is an unnamed branch with `scheme` matching `.+:.*`.

## JSON-LD context

The context is LinkML's output, not post-processed:

| Published | Generated |
|---|---|
| `properties`, `securityDefinitions`, … are index/id maps | `@type: @id`, no `@container` |
| `titles`, `descriptions` are `@language` maps | `@type: @id`, no container |
| `name` is `td:name` | `name`, `language_tag`, `security_scheme_key` map to `@id` |
| scheme names and operation types are terms | no such terms; `type` and `scheme` values stay literals |
| `version` → `td:versionInfo` | `td:hasVersionInfo` |

## OWL

| Published | Generated |
|---|---|
| `schema:domainIncludes` / `rangeIncludes` | `rdfs:domain` / `rdfs:range`; shared terms get an `owl:unionOf` domain |
| schema.org datatypes, `schema:Text` | XSD datatypes, `rdf:PlainLiteral`, `rdf:langString` |
| `td:versionInfo` annotation property | `td:hasVersionInfo` object property to `td:VersionInfo` |
| no `jsonschema:type`, `wotsec:scheme` | object properties with an `owl:oneOf` range |
| `jsonschema:allOf`, `anyOf` | not declared |
| `dcterms:author`, `contributor` | `dcterms:creator`, `dcterms:publisher`, `owl:priorVersion` |

No Thing Model ontology is generated.

## SHACL

- One closed node shape per class; no `rdf:type` property shape.
- URI-valued members (`hctl:hasTarget`, `td:baseURI`, …) are `sh:IRI`.
- Title and description have no datatype; the Thing `td:title` is `string` or `rdf:langString`.
- Only `in`, `qop` and `op` have `sh:in`; combo `oneOf`/`allOf` have `sh:minCount 2` each.
- Results against TD instances depend on the context and have not been re-run.
