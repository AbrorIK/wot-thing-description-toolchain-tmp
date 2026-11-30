# SHACL

The generated shapes (`resources/gens/shacl/shapes.shacl.ttl`) are compared with the shapes published as `validation/td-validation.ttl` in `w3c/wot-thing-description`. The published shapes are not kept in this repository. SHACL output is experimental and has no snapshot.

## Method

The generated side was read from the current `shapes.shacl.ttl`. They come from the LinkML `ShaclGenerator`, run on a copy of the schema made by `_for_rdf` in `pipeline.py`, followed by two post-steps in `artifacts/shacl/postprocess.py`: `add_langstring_alternatives` and `remove_literal_datatype`.

The shapes validate RDF, so what they accept also depends on the JSON-LD context that turns a TD into RDF. The generated context differs a lot from the published one (see [JSON-LD context](jsonld-context.md)); validation results of TD instances against these shapes have not been re-run for the current context, and none are given here.

## The generated shapes

- **Node shapes.** One closed node shape per class (30), with `sh:ignoredProperties` for `rdf:type`. There is no property shape for `rdf:type`.
- **IRI-valued members.** `hctl:hasTarget`, `td:baseURI`, `td:supportContact`, `td:followsProfile`, `hctl:hasAnchor`, `wotsec:proxy`, `wotsec:authorization`, `wotsec:token`, `wotsec:refresh` and `qudt:unit` have `sh:nodeKind sh:IRI` and no datatype.
- **Nested objects.** Members with a class range have `sh:class` and `sh:nodeKind sh:BlankNodeOrIRI`, for example `td:hasVersionInfo` with `sh:class td:VersionInfo`. `td:definesSecurityScheme` has `sh:minCount 1` on the Thing shape.
- **Title and description.** `sh:nodeKind sh:Literal` with no datatype (`remove_literal_datatype`); on the Thing shape, `td:title` is `sh:or (xsd:string | rdf:langString)` (`add_langstring_alternatives`). Language maps use the `MultiLanguage` shape.
- **Security scheme.** The parent shape constrains `wotsec:scheme` with `sh:in` of the scheme classes; each subclass shape gives its scheme name as a string. Since the generated context makes `scheme` a literal, the parent constraint and the data do not meet.
- **String enumerations.** Only `in` (including `uri`), `qop` and `op` have `sh:in`. `contentEncoding`, `contentMediaType`, `alg`, `format` and `flow` are plain `xsd:string`. `wotsec:apikeyIn` has `sh:in` and `sh:maxCount 1`, and no `sh:minCount`.
- **Combo scheme.** The `wotsec:oneOf` and `wotsec:allOf` property shapes each have `sh:minCount 2`; there is no node-level `sh:or` that requires exactly one of them.
- **Identifier slots.** Every security scheme shape has a `td:security_scheme_key` property shape, and `td:name` and `td:id` are string properties.
- **Numbers.** Integer and number members carry `xsd:integer` and `xsd:decimal`; `multipleOf` has `sh:minInclusive 0`. Link `sizes` (`hctl:hasSizes`) has a pattern.
- **Cardinality.** Non-required multivalued slots have no `sh:minCount` (the `_for_rdf` copy drops `minimum_cardinality: 1`), and there is no `sh:defaultValue`.
- **`linkml:AnyShape`.** Members with range `Any` point at an open `linkml:AnyShape`.
- **JSON-LD keywords.** The slots that model `@context` and `@type` get property shapes with paths such as `td:atType`, which never occur in TD data.

What LinkML cannot express in SHACL is in [LinkML gaps](../contributing/linkml-gaps.md#shacl).
