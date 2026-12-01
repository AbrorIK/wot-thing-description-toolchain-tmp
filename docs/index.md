# WoT Toolchain

The WoT Toolchain generates the Web of Things Thing Description artifacts from one set of LinkML schemas: the JSON Schema, the JSON-LD context, the specification HTML with its assertion inventory, and, experimentally, OWL ontologies, SHACL shapes and class diagrams.

One command, driven by one config file:

```bash
uv run wot-toolchain generate-wot-resources
```

## Where to start

Edit the TD vocabulary
: Run the toolchain with [Getting started](getting-started.md), learn the moving parts in [Concepts](concepts.md), then follow an example: [add a property](examples/add-property.md), [a class or enum](examples/add-class-or-enum.md), [a snippet](examples/add-snippet.md), and [check the change](examples/check-a-change.md).

Look something up
: [Configuration](configuration.md), [command line](reference/cli.md), [outputs](reference/outputs.md), [schema conventions](reference/schema-conventions.md), [annotations](reference/annotations.md), [specification annotations](reference/spec-annotations.md), [snippet metadata](reference/snippets.md), [differences from upstream](reference/differences.md).

Work on the toolchain
: [Setup and tests](contributing/setup.md), [architecture](contributing/architecture.md), [LinkML gaps](contributing/linkml-gaps.md).

## Generated artifacts

A preview of the generated specification and artifacts is published with this site under [gens/](/wot-thing-description-toolchain-tmp/gens/). It is temporary: the artifacts are meant to be published from the repository that owns the schemas.
