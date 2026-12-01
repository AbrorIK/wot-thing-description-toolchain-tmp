# Add a snippet

A snippet is a JSON example shown in the specification. It takes three steps.

## 1. Write the JSON

`resources/snippets/lamp-basic.json`, a complete TD:

```json
{
    "@context": "https://www.w3.org/ns/wot-next/td",
    "id": "urn:uuid:0804d572-cce8-422a-bb7c-4412fcd56f06",
    "title": "MyLampThing",
    "securityDefinitions": {
        "basic_sc": { "scheme": "basic", "in": "header" }
    },
    "security": "basic_sc",
    "properties": {
        "status": {
            "type": "string",
            "forms": [{ "href": "https://mylamp.example.com/status" }]
        }
    }
}
```

## 2. Register it

In `resources/snippets/_snippets.yaml`; the key is the file name without `.json`:

```yaml
snippets:
  lamp-basic:
    id: lamp-basic-example
    title: Basic lamp Thing Description
```

## 3. Place it

In `resources/index.template.html`:

```
%snippet('lamp-basic')%
```

It renders as a titled `<aside class="example">` with the full JSON.

## Hide the boilerplate

`hide_paths` replaces parts with `// ...`. From `action-serialization`:

```yaml
  action-serialization:
    id: action-serialization-sample
    title: Sample of an Action serialization
    hide_paths:
    - '@context'
    - id
    - title
    - securityDefinitions
    - security
    - actions.*.forms.*
```

```json
{
    // ...
    "actions": {
        "fade": {
            "title": "Fade in/out",
            "input": { … },
            "output": { "type": "string" },
            "forms": [// ...]
        }
    }
}
```

`show_paths` is the inverse: only the listed paths are shown.

## Two snippets in one block

```yaml
groups:
  linking-td-to-tm:
    title: Linking Thing Description to a Thing Model Definition
    tabs:
    - snippet: smart-pump-tm
      label: Thing Model
      tab_class: thingmodel
      selected: true
    - snippet: smart-pump-td
      label: Thing Description
      tab_class: thingdescription
```

Placed with `%snippet('linking-td-to-tm')%`. A `with-default` group instead shows a `compact` and an `expanded` snippet with a toggle.

## Validate

Generation does not validate snippets. After generating:

```bash
uv run python scripts/validate_snippets.py
```

TDs are checked against the generated JSON Schema, Thing Models (`"@type": "tm:ThingModel"`) against the upstream TM schema. Mark partial examples `validate: false`. All fields: [snippet metadata](../reference/snippets.md).
