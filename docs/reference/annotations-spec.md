# Specification annotations (`spec_*`)

These annotations are listed with the other annotations in [WoT custom annotations](annotations.md).

These annotations control how classes and slots appear in the generated HTML specification (`index.html`). They have **no effect** on JSON Schema, JSON-LD, SHACL, or OWL output. They are consumed by the ReSpec generator (`src/wot_toolchain/generators/respec.py`) and the vocabulary table builder (`src/wot_toolchain/specgen/tables.py`).


## `spec_description`

**What it does:** overrides a slot's `description` text in the HTML vocabulary table with specification-specific markup. On a class, it overrides the class description rendered above the vocabulary table, unless the class has an intro prose file (`<Class>.intro.html`, see [Section prose files](#section-prose-files-not-an-annotation)). For a slot, the text comes from the first of: `spec_description` in the class's `slot_usage`, `description` in the class's `slot_usage`, `spec_description` in the class's `attributes`, `description` in the class's `attributes`, `spec_description` on the slot definition. So a plain `description` in `slot_usage` wins over a `spec_description` on the attribute or slot. Supports ReSpec bibliography references (`[[RFC3986]]`), backtick code formatting, and `<a>` links that plain-text `description` cannot carry.

**What you need to do:**

- Add `spec_description` only when the spec text needs markup that `description` cannot hold.
- Keep `description` in sync — it must contain the same text minus markup, because OWL and SHACL generators read `description`, not `spec_description`.
- Never put `[[RFC####]]` or backtick markup in `description` — it renders as literal brackets in the OWL `rdfs:comment`.

```yaml
id:
  description: >-
    Identifier of the Thing in form of a URI
    (e.g., stable URI, temporary and mutable URI, URN, etc.).
  annotations:
    spec_description: >-
      Identifier of the Thing in form of a URI [[RFC3986]]
      (e.g., stable URI, temporary and mutable URI, URN, etc.).
```

**When NOT to use:** the spec text is identical to `description`. Do not duplicate content.

---

## `spec_default`

**What it does:** marks a slot as having a normative default value in the W3C spec. The vocabulary table renders `with default` in the slot's assignment column instead of `mandatory` or `optional`, linked to the default-values section when the config file defines its anchor.

**What you need to do:**

- Set `spec_default: true` on the slot definition, the class's `slot_usage`, or the class's `attributes`. Any boolean `true`, the strings `true`, `yes`, `1`, or `with default`, or any other non-string, non-boolean value counts as set. The value is not rendered.
- This is a **spec-level** default for the vocabulary table, not a schema-level default. Do not confuse with LinkML `ifabsent` or `equals_expression` (those are runtime defaults for schema validation).

```yaml
observable:
  annotations:
    spec_default: true
```

---

## `spec_exclude`

**What it does:** hides a slot from the HTML vocabulary table entirely, or, on a class, skips rendering the class section. The slot or class still exists in all generated schemas (JSON Schema, OWL, SHACL).

**What you need to do:**

- Add `spec_exclude: true` on structural slots that are JSON serialization keys, not W3C vocabulary terms. The annotation is read from the slot definition or the class's `attributes`, not from `slot_usage`.
- Typical candidates: `identifier: true` slots like `name` and `language_tag` that serve as map keys.

```yaml
language_tag:
  identifier: true
  range: string
  required: true
  annotations:
    spec_exclude: true
```

**When NOT to use:** to hide a slot you consider unimportant. If the W3C spec defines it as a vocabulary term, it must appear in the table.

---

## Section prose files (not an annotation)

The prose of a class section is not kept in the schema. It lives in one file per class in the directory named by `generators.spec.prose` in `wot-toolchain.yaml` (`resources/spec/sections/`):

- `<Class>.html` is placed **after** the vocabulary table of the class.
- `<Class>.intro.html` is placed **before** the table, in place of the class description: when it exists, neither `description` nor `spec_description` of the class is rendered. It is used on `SecurityScheme`, `ComboSecurityScheme` and `BearerSecurityScheme`.

A file holds the HTML fragment handed to Bikeshed: plain HTML plus the usual shorthands (`` `code` ``, `[[RFC8259]]`, Markdown links). RFC 2119 keywords are written as bare words (`MUST`); ReSpec marks them up. Assertions are written as `<span class="rfc2119-assertion" id="...">`. **Never change or delete an existing `id`**: external W3C implementations reference them.

The rows of a table that lists an enum come from the schema through an include marker inside `<tbody>`, for example `%enum_rows('OperationType', 'name', 'description')%`. A column is:

| Column | Source |
|--------|--------|
| `name` | The permissible value key (e.g., `readproperty`) |
| `description` | The `description` field of the permissible value |
| `comment:<prefix>` | The first comment of the value that starts with `<prefix>`, without the prefix and the ` - ` separator (a comment that starts with the prefix but has no separator also matches); `No correlation.` when no comment matches |

**Comment extraction example**: given an enum value with `comments: ["Thing to Consumer - All fields without writeOnly", "Consumer to Thing - No correlation"]`, the column `comment:Consumer to Thing` produces `No correlation`.

Generation fails (exit 5) for a file whose class has no section in the specification, a file that cannot be read, and an unknown or invalid include marker.

## Text processing

Text in section prose files and in `spec_description` follows these conventions:

- RFC 2119 keywords (`MUST`, `SHOULD`, `MAY`, etc.) are written as bare words; ReSpec marks them up. Do not write `*MUST*`: it renders as nested `<em>`.
- `[[SPEC-NAME]]` → ReSpec bibliographic reference (see below)
- Known terms (e.g., `Thing Description`, `TD Processors`) → cross-reference links via the glossary (see below)

## Bibliographic references (`[[SPEC-NAME]]`)

ReSpec handles these — write `[[RFC3986]]` or `[[wot-architecture11]]` in any text field and ReSpec auto-generates the bibliography entry and link. The spec database is built into ReSpec; no local configuration needed. Use `[[?SPEC-NAME]]` (with `?`) for informative (non-normative) references.

These are **document-level references** to external specifications. They appear in the "References" section at the end of the generated spec.

## Glossary — cross-reference term linking

The glossary (the file that `generators.spec.glossary` in `wot-toolchain.yaml` names) handles **term-level cross-referencing** — linking occurrences of vocabulary terms in spec text to their definitions. Any occurrence of a known term in `spec_description` text or in a section prose file becomes a clickable `<a>` link.

The toolchain generates a Bikeshed `<pre class=anchors>` block from the glossary, which Bikeshed/ReSpec uses to resolve term references during spec processing.

**Two entry types — internal and external terms:**

```yaml
terms:
  # Internal term — links to an anchor within this spec
  Thing Description:
    id: dfn-td                 # → <a href="#dfn-td">Thing Description</a>
    aliases: ["TDs", "TD"]     # alternative forms that also get linked

  # External term — links to a definition in another W3C spec
  anyURI:
    href: "https://www.w3.org/TR/2012/REC-xmlschema11-2-20120405/#anyURI"
    aliases: []                # → <a href="https://...#anyURI">anyURI</a>
```

| Field | What it links to |
|-------|------------------|
| `id` | An anchor within this spec (`#id`) — for WoT vocabulary terms, class names, and concepts defined in this document |
| `href` | A full URL to an external spec — for datatypes, concepts, or terms defined elsewhere (e.g., XML Schema datatypes, WoT Architecture terms) |

Both support `aliases` — alternative spellings or plural forms that link to the same target. Matching is case-sensitive against canonical name + aliases.

**When to edit the glossary:**

- Adding a new class or concept to the spec that other sections reference by name → add an `id` entry matching the HTML anchor.
- Referencing an external definition (e.g., an XML Schema datatype, a term from WoT Architecture) → add an `href` entry.
- A term appears unlinked in generated HTML → check if it's missing from the glossary or if the casing doesn't match.

## `spec_type_values`

**What it does:** controls the "Type" column in the vocabulary table for a specific slot. Instead of showing the raw LinkML range, it shows explicit allowed values or illustrative examples.

**What you need to do:**

- Set on a slot (typically via `slot_usage`), not on a class.
- Choose `mode`:
  - `one_of` — exhaustive list. The values **must** be complete.
  - `examples` — illustrative subset. Use when the full list is too long or open-ended. This is the default when `mode` is omitted.
  - `one_of`, `one-of`, `one of` and `closed` all mean exhaustive; any other value renders as examples.
- Without the annotation, LinkML `examples` on the attribute, the `slot_usage` or the slot (in that order) are rendered as `(e.g., ...)`; this is how `BearerSecurityScheme.alg` is documented.
- The table renders the range followed by `(one of ...)` or `(e.g., ...)`. An annotation in `attributes` takes precedence over one in `slot_usage`, which takes precedence over one on the slot definition.

```yaml
# Exhaustive — all allowed values listed
Form:
  slot_usage:
    op:
      annotations:
        spec_type_values:
          value:
            mode: one_of
            values:
              - readproperty
              - writeproperty
              - invokeaction

# Illustrative — subset of possible values (hypermedia.yaml)
Form:
  attributes:
    subprotocol:
      range: string
      annotations:
        spec_type_values:
          value:
            mode: examples
            values:
              - longpoll
              - websub
              - sse
```

## Class assertion annotations

`assertion_id`, `assertion_text` and `assertion_type` on a class, or a list of such records under `assertions`, render one assertion paragraph each in the class section: `<p><span class="<assertion_type>" id="<assertion_id>">text</span></p>`. `assertion_type` is `rfc2119-assertion` (default), `rfc2119-default-assertion` or `rfc2119-table-assertion`; another value is replaced by the default with a warning, and a record without id or text is skipped with a warning. No current schema uses them; assertion prose lives in the section prose files.

```yaml
SomeClass:
  annotations:
    assertions:
      value:
        - assertion_id: td-some-rule
          assertion_text: A Thing MUST ...
```
