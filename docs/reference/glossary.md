# Glossary

Words these pages use with a meaning of their own.

**td-next**
: The next version of the Thing Description, which the schemas in this repository target. Each schema carries `version: "td-next"`, which the generated ontology headers repeat as `owl:versionInfo`.

**Upstream**
: Two meanings, told apart by context. Upstream *LinkML* is the LinkML generators this toolchain builds on, as in "upstream bug". The upstream *artifacts* are the files published with the TD specification; `resources/upstream/` keeps the ones the tests compare with.

**Published artifact**
: A file published with the TD specification: the JSON Schema, JSON-LD context, ontologies and SHACL shapes of TD 1.1 on w3.org, and the td-next files in `w3c/wot-thing-description`. `resources/upstream/` holds copies of the td-next JSON Schema, TM JSON Schema, assertion inventory and specification HTML (see its README). The [differences pages](../differences/index.md) compare the generated artifacts with them.

**Snapshot** (also **golden**)
: A committed copy of the toolchain's current output in `tests/resources/snapshots/`. `tests/goldens/test_snapshots.py` fails when the output changes. A snapshot records what this toolchain produces, not what is correct; see [Testing](../contributing/testing.md).

**Config file**
: The YAML file of a project, by default `wot-toolchain.yaml`, that names its schemas, generators and output paths. See [CLI](cli.md).

**Config schema**
: `src/wot_toolchain/schemas/config.yaml`, the LinkML schema of the config file format. The toolchain validates every config file against it, and its descriptions document each key. It is not one of the vocabulary schemas in `resources/schemas/`.

**Transform**
: One named post-step applied to a generated artifact, with a `TransformKind` and a written reason. See [Postprocessors](../contributing/postprocessors.md).

**Workaround**
: Status of a [LinkML gaps](../contributing/linkml-gaps.md) entry: upstream LinkML does not produce what the TD needs, and the toolchain compensates.

**Shaping**
: Status of a LinkML gaps entry: the toolchain reshapes valid upstream output so that it has the shape of the published artifact.

**Open**
: Status of a LinkML gaps entry: upstream LinkML does not produce what the TD needs, and the toolchain keeps the upstream output.

**Undecided**
: Status of a differences entry: the generated artifact differs from the published one, and no decision has been taken.

**Published defect**
: Status of a differences entry: the published artifact is wrong against the TD 1.1 Recommendation or inconsistent with a companion artifact, and the generated artifact does not reproduce it.

**Approved divergence**
: A reviewed correction to upstream text, or a deliberately completed snippet, recorded in `tests/resources/approved_divergences/`. The comparison tests accept it.

**Snippet**
: A TD or TM example in `resources/snippets/`, registered in `_snippets.yaml` and rendered into the specification. See [Snippets](../editing-schemas/snippets.md).
