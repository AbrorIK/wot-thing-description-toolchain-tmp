# Specification annotations

`spec_*` annotations change only the generated specification (`index.html` and the assertion CSV).

| Annotation | On | Effect |
|---|---|---|
| [`spec_description`](#spec_description) | class, slot | Table text with markup |
| [`spec_default`](#spec_default) | slot | Assignment reads "with default" |
| [`spec_exclude`](#spec_exclude) | class, slot | Left out of the tables |
| [`spec_type_values`](#spec_type_values) | slot | Values listed in the type column |
| [`assertions`](#class-assertions) | class | Assertion paragraphs after the table |

## `spec_description`

```yaml
id:
  description: >-
    Identifier of the Thing in form of a URI (e.g., stable URI, temporary and mutable URI, URN, etc.).
  annotations:
    spec_description: >-
      Identifier of the Thing in form of a URI [[RFC3986]] (e.g., stable URI, temporary and mutable URI, URN, etc.).
```

`description` is plain text and also goes to the JSON Schema and OWL. `spec_description` may use `[[RFC…]]` references, backticks and `<a>` links. The first one found wins: `slot_usage` (`spec_description`, then `description`), then `attributes` (same order), then the slot's `spec_description`.

## `spec_default`

```yaml
observable:
  annotations:
    spec_default: true
```

Assignment cell: `<a href="#sec-default-values">with default</a>`. The default value itself is a row in the hand-written default-values table of the template.

## `spec_exclude`

```yaml
language_tag:
  identifier: true
  annotations:
    spec_exclude: true
```

For map keys and other structural slots that are not vocabulary terms. Read from the slot or `attributes`, not `slot_usage`.

## `spec_type_values`

```yaml
Form:
  attributes:
    subprotocol:
      range: string
      annotations:
        spec_type_values:
          value:
            mode: examples
            values: [longpoll, websub, sse]
```

Type cell: `string (e.g., longpoll, websub, or sse)`. With `mode: one_of` (or `closed`) it reads `(one of …)` and the list must be complete. Without the annotation, LinkML `examples` on the slot are shown as `(e.g., …)`.

## Class assertions

```yaml
SomeClass:
  annotations:
    assertions:
      value:
        - assertion_id: td-some-rule
          assertion_text: A Thing MUST ...
```

Renders `<p><span class="rfc2119-assertion" id="td-some-rule">…</span></p>` after the class table. No schema uses it yet; assertions normally live in the prose files.

## Prose files

Not an annotation: `resources/spec/sections/<Class>.html` is placed after the class table, `<Class>.intro.html` replaces the class description. Inside `<tbody>`, `%enum_rows('OperationType', 'name', 'description')%` fills table rows from an enum. Never change an existing assertion `id`: implementations reference them.
