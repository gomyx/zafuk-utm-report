# zafuk-utm-report

zafuk-utm-report: point it at your URLs, get a list of utm report findings, nothing more.

zafuk-utm-report - utm report for URLs, in Python


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about utm report
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/gomyx/zafuk-utm-report/releases) and [wiki](https://github.com/gomyx/zafuk-utm-report/wiki)

## Motivation

Background. The WHATWG URL standard and RFC 3986 parse some inputs differently. On top of that, a path of /a/../b normalizes to /b, which some proxies skip.

## Getting it

```sh
pip install git+https://github.com/gomyx/zafuk-utm-report
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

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

## What it catches

- Default ports (80, 443) are usually dropped in canonical form.
- Internationalized domain names are compared in punycode form.
- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Will it modify my URLs?**
No. `--write` creates a separate file and leaves the original alone.

**How big can inputs be?**
Inputs are processed URL by URL, so size is bounded by disk, not memory.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on URLs

The WHATWG URL standard and RFC 3986 parse some inputs differently. A path of /a/../b normalizes to /b, which some proxies skip. Default ports (80, 443) are usually dropped in canonical form. Internationalized domain names are compared in punycode form. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. Query parameter order is not significant to most servers but breaks naive caching.

## Sample output

```
zafuk-utm-report [repair] URL #1: the WHATWG URL standard and RFC 3986 parse some inputs diffe
zafuk-utm-report [repair] URL #2: a path of /a/../b normalizes to /b, which some proxies skip
zafuk-utm-report [pass] URL #3: default ports (80, 443) are usually dropped in canonical for
zafuk-utm-report [note] URL #4: internationalized domain names are compared in punycode form
zafuk-utm-report [pass] URL #5: percent-encoding is case-insensitive in hex digits but many 
zafuk-utm-report [pass] URL #6: query parameter order is not significant to most servers but
zafuk-utm-report [repair] URL #7: the WHATWG URL standard and RFC 3986 parse some inputs diffe
zafuk-utm-report [pass] URL #8: a path of /a/../b normalizes to /b, which some proxies skip
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
