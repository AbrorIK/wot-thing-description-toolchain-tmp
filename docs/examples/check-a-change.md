# Check a change

## 1. Generate

```bash
uv run wot-toolchain generate-wot-resources
echo $?
```

| Exit status | Meaning |
|---|---|
| 0 | Success |
| 3 | Config file missing or invalid |
| 4 | Schema missing or invalid |
| 5 | An artifact could not be generated |
| 1, 2 | Unexpected error, wrong command line |

A failure is logged as `ERROR:root: …`. Bikeshed also logs `ERROR` lines but does not fail the run: read them anyway.

## 2. Validate the snippets

```bash
uv run python scripts/validate_snippets.py
```

```
68 snippets validated, 32 skipped, 0 errors
```

Each invalid snippet is listed as `FILE: PATH — MESSAGE`; the exit status is then 1.

## 3. Compare with the snapshots

```bash
uv run pytest tests/goldens/test_snapshots.py
```

A failure lists the changes by JSON path. If they are what you meant:

```bash
uv run pytest tests/goldens/test_snapshots.py --update-goldens
```

## 4. Run all tests

```bash
uv run pytest
```

A new class or snippet can also fail the comparisons with the upstream specification until the difference is recorded in `tests/resources/approved_divergences/`.

## Done when

- [ ] generation exits 0
- [ ] the snippet check reports 0 errors
- [ ] the snapshot diff shows only the intended change
- [ ] `uv run pytest` passes
- [ ] in `resources/gens/index.html`, the changed tables show the right name, description, type, and mandatory/optional
