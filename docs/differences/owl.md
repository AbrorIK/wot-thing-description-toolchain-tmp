# OWL

The generated ontologies (`resources/gens/owl/{td,hctl,wotsec,jsonschema}.ttl`, one per vocabulary in `wot-toolchain.yaml` that names an `ontology` file) are compared with `ontology/{td,hctl,wotsec,jsonschema}.ttl` in `w3c/wot-thing-description` (revision `7fe7899f`). The published ontologies are not kept in this repository. No Thing Model ontology is generated: `thing_model.yaml` is not a vocabulary in `wot-toolchain.yaml`.

OWL output is experimental. How to write a schema so its ontology comes out right is in [OWL ontologies](../editing-schemas/owl.md).

## Method

`tests/resources/approved_divergences/owl.yaml` records each reviewed difference with the statements the generated ontology must contain; `tests/goldens/test_approved_divergences.py` checks them against `resources/gens/owl/`. The other observations below were read from the generated files.

## Approved differences

| Entry in `owl.yaml` | Published | Generated |
|---|---|---|
| `owl-td-has-version-info` | `td:versionInfo` is an annotation property without domain or range; `td:VersionInfo` is not declared | `td:hasVersionInfo` is an object property, domain `td:Thing`, range `td:VersionInfo`, `rdfs:seeAlso schema:version` |
| `owl-domain-and-range-axioms` | `schema:domainIncludes` / `schema:rangeIncludes`; many properties have neither | `rdfs:domain` and `rdfs:range` |
| `owl-usage-domains` | One class per property | Every class that uses the property; several classes become one `rdfs:domain [ owl:unionOf (...) ]` |
| `owl-xsd-datatypes` | schema.org types as datatype ranges | XSD datatypes |
| `owl-title-and-description-plain-literal` | `schema:Text` | `td:title` and `td:description` have range `rdf:PlainLiteral` |
| `owl-language-map-lang-string` | `schema:Text` | `td:titleInLanguage` and `td:descriptionInLanguage` have range `rdf:langString` |
| `owl-title-no-dcterms-super-property` | `rdfs:subPropertyOf dcterms:title` on both title terms | Not stated |
| `owl-support-contact-range` | `td:supportContact` is an annotation property without domain or range | Still an annotation property, now with domain `td:Thing` and range `xsd:anyURI` |
| `owl-uri-valued-datatype-properties` | Object properties | Datatype properties, for slots whose value is a URI |
| `owl-class-valued-type-and-scheme` | Neither term | `jsonschema:type` and `wotsec:scheme` are object properties whose range is an `owl:oneOf` of the classes named by the enum values' `meaning` |
| `owl-header-metadata` | `dcterms:author` and two `dcterms:contributor`; no `owl:priorVersion` | Header from the schema metadata: one `dcterms:creator`, `dcterms:publisher`, and in `td.ttl` `owl:priorVersion <https://www.w3.org/2022/wot/td/v1.1>` |
| `owl-jsonschema-no-all-of-any-of` | `jsonschema:allOf` and `jsonschema:anyOf` are object properties | Not declared; the TD data schema vocabulary does not list them |

## Other observations

- Descriptions are `rdfs:comment` with `@en` (`metadata_profile: rdfs`); there is no `skos:definition` and no `schema:domainIncludes`.
- `jsonschema:properties` is an object property from `jsonschema:ObjectSchema` to `jsonschema:DataSchema`. `jsonschema:propertyName` has domain `jsonschema:DataSchema`.
- `wotsec:hasInstanceConfiguration` has domain `wotsec:SecurityScheme` and no range.
- `td:supportContact` has `rdfs:seeAlso schema:contactPoint`.
- `dcterms:title` is an annotation property in every module.
- Permissible values with a `meaning`, such as the operation types, are individuals of their enum class (`permissible_values: instance`), with no covering axiom.
- Each module defines only terms in its own namespace (`only_root_schema: true`); a foreign term it uses is declared with its kind and `rdfs:isDefinedBy` its vocabulary. No `owl:imports` is emitted.
- Classes carry no `owl:Restriction`; the constraints are published as SHACL. The published ontologies carry none either.
- `skos:inScheme` is on classes and properties, not on the operation-type individuals. Declared annotation properties: `skos:inScheme` in all four modules and `skos:note` in `td`, `hctl` and `wotsec`.

How each rule is produced is in [LinkML gaps](../contributing/linkml-gaps.md#owl).
