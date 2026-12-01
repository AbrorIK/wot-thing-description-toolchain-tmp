# Snippet metadata

`resources/snippets/_snippets.yaml` registers every snippet and group. It is validated on every run; an invalid file stops it (exit 5). Schema: `src/wot_toolchain/schemas/snippets.yaml`.

## Snippet

| Field | Default | Meaning |
|---|---|---|
| `id` | — | HTML id, for `[[[#id]]]` links; must be unique in the specification |
| `title` | — | Example title |
| `layout` | `aside` | `aside` (`<aside class="example">`) or `pre` |
| `validate` | `true` | Checked by `scripts/validate_snippets.py` |
| `hide_paths` | — | Paths shown as `// ...` |
| `show_paths` | — | Only these paths are shown; not together with `hide_paths` |

## Group

| Field | Meaning |
|---|---|
| `title` | Required |
| `tabs` | List of tabs: `snippet`, `label`, `tab_class`, `selected` |
| `layout: with-default` | Toggle between `compact` and `expanded`, labelled `toggle_label` (default "with Default Values"); `id` is used only here |

## Paths

| Path | Hides |
|---|---|
| `'@context'` | the key (quote keys starting with `@`) |
| `properties.status.forms` | the whole `forms` key |
| `properties.*.forms` | `forms` of every property |
| `properties.*.forms.*` | the contents only: `"forms": [// ...]` |

## Pitfalls

- The key must equal the file name without `.json`.
- `%snippet('x')%` for an unregistered snippet fails the run; an unregistered file is never validated.
- A path that matches nothing is ignored silently.
- A name used for both a snippet and a group fails the run.
- Only a root `"@type": "tm:ThingModel"` (a string) is validated as a Thing Model.
