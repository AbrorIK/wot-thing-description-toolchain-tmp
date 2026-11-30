# Postprocessor Conventions

Conventions for the code in [`src/wot_toolchain/artifacts/`](https://github.com/w3c/wot-thing-description-toolchain-tmp/tree/main/src/wot_toolchain/artifacts) that adjusts the output of the LinkML generators until it meets the WoT Thing Description requirements.

[LinkML gaps](linkml-gaps.md) lists the LinkML limitations that this code works around.

## 1. When to write a workaround

**Rule: use a native LinkML feature when one exists.**

A workaround is code this project must maintain and must remove when LinkML closes the gap.

1. LinkML can express the requirement (`exactly_one_of`, `rules`, `minimum_value`, `inlined`, ...): use the native feature.
2. [LinkML gaps](linkml-gaps.md) already describes the gap and its workaround: extend that workaround.
3. Otherwise: write a new workaround and describe the gap in [LinkML gaps](linkml-gaps.md).

Before you conclude that LinkML cannot express a requirement, run the generator on a small schema and inspect its output.

## 2. Where a workaround lives

**Rule: a workaround has one home. Choose the first that applies.**

1. **Schema.** The fact is modeling (a type, a cardinality, an enumeration, a description). Fix it in `resources/schemas/`.
2. **Generator subclass.** The LinkML generator emits the wrong thing and offers a method to override. Fix it where the output is emitted: `WotJsonSchemaGenerator` or `WotOwlGenerator`.
3. **Transform.** The generated artifact needs a change that no generator hook can make, because it needs the finished artifact. See [§4](#4-transforms).
4. **Serializer.** Ordering and formatting only (`serializers/wot_turtle.py`).

## 3. File organization

One package per artifact:

| Package | Artifact | Content |
|---------|----------|---------|
| `artifacts/jsonschema/` | JSON Schema | `WotJsonSchemaGenerator` and two post-steps |
| `artifacts/owl/` | OWL ontologies | `WotOwlGenerator`, its options, the ontology header, a schema check before generation, the Turtle output |
| `artifacts/shacl/` | SHACL shapes | Two post-steps |

The JSON-LD context is the unmodified output of the LinkML `ContextGenerator`; it has no package.

**Rule: put a new JSON Schema rule in a hook of `WotJsonSchemaGenerator`. Add a post-step only when no hook can see what the rule needs.**

A rule in a hook does not depend on its position in a list. `WotJsonSchemaGenerator` overrides the upstream LinkML generator and states each rule while the schema is generated:

| Module | Content |
|--------|---------|
| `jsonschema/generator.py` | `WotJsonSchemaGenerator` and its hooks (e.g. `get_subschema_for_slot`, `after_generate_class`, `after_generate_schema`) |
| `jsonschema/refs.py` | `resolve_refs`, called from `after_generate_class` |
| `jsonschema/annotations.py` | `TransformConfig` and `read_annotations` |
| `jsonschema/traversal.py` | `walk_schema`, `extract_ref_name`, `is_linkml_any` |
| `jsonschema/pruning.py` | `remove_excluded_defs`, `remove_unreferenced_candidate_defs` (the two post-steps) |
| `jsonschema/postprocess.py` | `JSONSCHEMA_TRANSFORMS` and the entry point `post_process_jsonschema` |
| `jsonschema/options.py` | `JsonSchemaOptions`: `top_class` comes from the config file; `open` and `include_null` are fixed defaults |
| `jsonschema/dialect.py` | `apply_settings` (dialect, `$id`, description of the schema); not called by the pipeline, and the config file has no key for it |

The OWL rules are in `WotOwlGenerator` (`owl/generator.py`), configured by `OwlOptions` (`owl/options.py`, from `generators.owl`). `owl/preprocess.py` checks that every local import exists and hands the generator a merged copy of the schema, `owl/header.py` writes the `owl:Ontology` header and `owl/postprocess.py` serializes the graph as Turtle.

The SHACL post-steps are in `shacl/postprocess.py`: `SHACL_TRANSFORMS` (`add_langstring_alternatives`, then `remove_literal_datatype`) and the entry point `post_process_shacl`.

## 4. Transforms

A post-step is a function plus one `Transform` entry in the list of its artifact (`JSONSCHEMA_TRANSFORMS`, `SHACL_TRANSFORMS`). [`artifacts/transforms.py`](https://github.com/w3c/wot-thing-description-toolchain-tmp/blob/main/src/wot_toolchain/artifacts/transforms.py) defines the contract:

```python
class TransformKind(StrEnum):
    LINKML_BUG = auto()
    LINKML_GAP = auto()
    WOT_SHAPING = auto()
    COSMETIC = auto()


@dataclass(frozen=True, slots=True)
class Transform:
    name: str
    kind: TransformKind
    reason: str
    apply: Callable[..., None]
    after: tuple[str, ...] = ()
```

| Kind | Use it when |
|------|-------------|
| `LINKML_BUG` | The LinkML generator emits incorrect output. |
| `LINKML_GAP` | LinkML has no way to express the requirement. |
| `WOT_SHAPING` | The output is correct LinkML output but the TD specification requires a different form. |
| `COSMETIC` | The change removes or tidies content without changing what the artifact means. |

- A transform changes the artifact in place and returns nothing.
- `reason` states what the transform changes and why. A blank `name` or `reason` raises `ValueError`.
- `run_transforms(transforms, *args)` applies the transforms in list order and passes `*args` to each one.

**Rule: a transform that needs another one to run first names it in `after`.** `run_transforms` rejects a list that breaks this with a `GenerationError` before any transform runs. `tests/unit/artifacts/test_transforms.py` tests this.

**Failure policy:**

- A transform that cannot do its job raises a `WotToolchainError` subclass (`GenerationError`, `SchemaError`) with a message that names the problem. `run_transforms` re-raises it unchanged.
- `run_transforms` wraps any other exception in a `GenerationError` that names the transform.
- A transform that finds nothing to change returns without error.

## 5. Naming

**Rule: name transform functions and generator helper methods after the transformation, in `verb_noun` form.**

```python
remove_excluded_defs()     # good: describes the transformation
_state_oneof_dispatch()    # good
_fix_issue_47()            # wrong: names the ticket
_workaround_linkml_bug()   # wrong: says nothing about the transformation
```

## 6. Annotation-driven rules

**Rule: read class and slot names from schema annotations or from `SchemaView`. Do not write them into the code.**

A rule with a class name written into it breaks when the class is renamed and cannot serve a second class.

The JSON Schema rules are configured by five schema annotations: `jsonschema_flatten_subclasses`, `jsonschema_oneof_dispatch`, `jsonschema_enum_subset_partition`, `jsonschema_form_subset` and `jsonschema_prefix_members`. The generator hooks read them while the schema is generated; `read_annotations` in [`artifacts/jsonschema/annotations.py`](https://github.com/w3c/wot-thing-description-toolchain-tmp/blob/main/src/wot_toolchain/artifacts/jsonschema/annotations.py) reads what the post-steps need into a `TransformConfig`. [WoT custom annotations](../reference/annotations.md) describes each annotation.

```python
FLATTEN_SUBCLASSES = "jsonschema_flatten_subclasses"

@staticmethod
def _flattens_subclasses(class_name: str | None, sv: SchemaView) -> bool:
    return class_name is not None and bool(annotation_tag_value(sv.get_class(class_name), FLATTEN_SUBCLASSES))
```

**Anti-pattern:**

```python
# Wrong: breaks if the class is renamed or a second class needs flattening
def _flattens_subclasses(class_name):
    return class_name == "DataSchema"
```

## 7. Documentation

**Rule: the `reason` of a transform, or the docstring of a generator hook, states the TD requirement it serves or the LinkML limitation that forces it.** A one-line docstring is enough:

```python
def aliased_slot_name(self, slot: str | SlotDefinition) -> str:
    """Name a slot condition by the alias of the slot it constrains (docs/contributing/linkml-gaps.md#slot-conditions-on-aliased-slots)."""
```

**Rule: add a `TODO: remove when <LinkML issue, pull request or discussion URL> is resolved` comment when an upstream fix is expected.**

**Rule: describe every LinkML limitation in [LinkML gaps](linkml-gaps.md),** with the symptom and the workaround, in the section of the affected artifact.

## 8. Testing

**Rule: a change to a generator subclass or a transform is checked against the golden files.**

`tests/goldens/test_snapshots.py` compares three generated artifacts with the snapshots in `tests/resources/snapshots/`: `jsonschema/jsonschema.json`, `jsonldcontext/context.jsonld` and the vocabulary sections of `index.html`. The SHACL and OWL outputs have no snapshot; `tests/goldens/test_approved_divergences.py` checks parts of the OWL output.

1. Regenerate: `uv run wot-toolchain generate-wot-resources`
2. Review the diff in `resources/gens/`.
3. Run the suite: `uv run pytest`
4. If a golden test fails, review the difference. Update the snapshots only when the new output is the intended output: `uv run pytest tests/goldens/test_snapshots.py --update-goldens`

**Rule: `post_process_jsonschema` does not modify its input.** It copies the raw schema and returns the copy.

## 9. Anti-patterns

- **A class or slot name written into the code.** Use annotations or `SchemaView` queries.
- **A workaround for something LinkML expresses natively.**
- **A modeling fix in a transform.** Fix the schema.
- **Editing `resources/gens/` by hand.** The pipeline writes these files.
- **A workaround without an entry in [LinkML gaps](linkml-gaps.md).** Undocumented workarounds are never removed.
