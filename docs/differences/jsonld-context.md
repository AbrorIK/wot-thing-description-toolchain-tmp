# JSON-LD context

The generated context (`resources/gens/jsonldcontext/context.jsonld`) is the unmodified output of the LinkML `ContextGenerator`; the toolchain applies no post-step to it. It is compared here with the TD 1.1 context published at `https://www.w3.org/2022/wot/td/v1.1`. The published context is not kept in this repository.

## Method

The generated side was read from the current `context.jsonld`. The effects on expanded data were worked out by reading the context, not by running a JSON-LD processor; re-run an expansion before relying on one in a decision. `tests/goldens/test_snapshots.py` keeps the generated context stable against `tests/resources/snapshots/context.jsonld`.

## Structure of the generated context

- `@vocab` is the TD namespace, `https://www.w3.org/2019/wot/td#`. A term without a definition expands into it, so `anyOf` becomes `td:anyOf`, and `license` becomes `td:license`.
- Prefixes: `dcterms`, `foaf`, `hctl`, `jsonschema`, `linkml`, `owl`, `qudt`, `rdf`, `rdfs`, `shex`, `skos`, `td`, `tm`, `vann`, `wotsec`, `xsd`.
- There is no `@container` anywhere and no path-scoped context. The only scoped contexts are the SKOS ones on the enum-valued terms (`type`, `scheme`, `in`, `op`, `qop`, `subprotocol`) and the type-scoped context of `IntegerSchema`.

## Differences

**Keyed maps.** The published context gives `properties`, `actions`, `events`, `uriVariables`, `securityDefinitions` and `schemaDefinitions` an index or id container, so the map keys become names or node identifiers. The generated context maps each of them to a property with `@type: @id` and no container (for example `securityDefinitions` → `td:definesSecurityScheme`, `uriVariables` → `td:hasUriTemplateSchema`). The map keys then expand as terms through `@vocab`. The `jsonld_index` and `jsonld_container` annotations in the schemas are not read by the context generator.

**Identifier slots.** The root terms `name`, `language_tag` and `security_scheme_key` are mapped to `@id`. A `name` member of a data schema or an affordance therefore becomes the node's identifier instead of a `td:name` value.

**Language maps.** The published `titles` and `descriptions` are `@language` containers. The generated terms (`td:titleInLanguage`, `td:descriptionInLanguage`) have `@type: @id` and no container.

**`title` and `description`.** Both have `@type: rdf:PlainLiteral`, so a value becomes a typed literal; a default `@language` in the document does not tag it.

**Enum-valued terms.** `type` (`jsonschema:type`), `scheme` (`wotsec:scheme`), `in`, `op`, `qop` and `subprotocol` have a scoped SKOS context and no `@type: @vocab`, so `"type": "string"` gives the literal `"string"`, not `jsonschema:StringSchema`. The published context has terms for the scheme names and the operation types; the generated one has none.

**IRI-valued members.** `href`, `anchor`, `base`, `proxy`, `authorization`, `token`, `refresh`, `profile`, `unit` (`qudt:unit`), `forms`, `links` and `security` have `@type: @id`.

**`version`.** `version` maps to `td:hasVersionInfo`, not `td:versionInfo`, matching the generated ontology.

**`schema`.** The root term `schema` maps to `hctl:hasAdditionalOutputSchema` with `@type: @id`; it is not a prefix.

**Integers.** The root context gives `minimum`, `maximum`, `exclusiveMinimum`, `exclusiveMaximum` and `multipleOf` a decimal datatype; inside an `IntegerSchema` node the type-scoped context makes them `xsd:integer`. Boolean members are `xsd:boolean`.

**Terms without coercion.** `instance`, `model` and the combo scheme terms `oneOf` and `allOf` (`wotsec:oneOf`, `wotsec:allOf`) have no coercion. `oneOf` and `allOf` in a data schema therefore also expand to the `wotsec:` terms, and `anyOf` has no term.

Why the context is not post-processed, and what LinkML cannot express, is in [LinkML gaps](../contributing/linkml-gaps.md#json-ld-context).
