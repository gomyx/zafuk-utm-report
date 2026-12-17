# Using zafuk-utm-report

This usage guide shows how to run zafuk-utm-report on URLs, from a one-off utm report check to a step in a CI job.

```sh
python -m zafuk-utm-report sample.url
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N URLs |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
