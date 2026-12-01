# Getting started

## Requirements

- Python 3.14 and [uv](https://docs.astral.sh/uv/)
- [Graphviz](https://graphviz.org/) `dot` on `PATH`, for the class diagrams

Bikeshed, used for the specification, is installed with the toolchain.

## Install and run

```bash
git clone https://github.com/w3c/wot-thing-description-toolchain-tmp.git
cd wot-thing-description-toolchain-tmp
uv sync --locked
uv run wot-toolchain generate-wot-resources
```

The command reads [`wot-toolchain.yaml`](configuration.md) and prints nothing on success. Add `-v` to see progress. Exit status 0 means success; see [command line](reference/cli.md) for the others.

## What you get

```
resources/gens/
├── jsonschema/jsonschema.json        JSON Schema for TD instances
├── jsonldcontext/context.jsonld      JSON-LD context
├── index.html                        specification
├── assertions/assertions.csv         assertion inventory
├── owl/td.ttl, hctl.ttl, wotsec.ttl, jsonschema.ttl
├── shacl/shapes.shacl.ttl
├── linkml/linkml.yaml                merged schema
└── static/visualization/             td.svg, hctl.svg, … and the hand-drawn figures
```

The JSON Schema, the JSON-LD context and the specification are the release targets; the rest is experimental. Never edit `resources/gens/`: every run overwrites it.

## Next steps

- [Concepts](concepts.md): how schemas, generators and artifacts fit together.
- [Add a property](examples/add-property.md): a first schema change, with its effect on every artifact.
