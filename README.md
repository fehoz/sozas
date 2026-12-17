# sozas

This repository holds sozas, a dependency-free Python helper that makes sci summary on CSV files predictable.

sozas: compact csv utility for sci summary (python)


## Links

- [Releases](https://github.com/fehoz/sozas/releases) and [wiki](https://github.com/fehoz/sozas/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/sozas
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m sozas input.csv
```

Or from code:

```python
from main import run

status = run(["--strict", "data.csv"])
print(status)
```

Exit status is 0 when every row passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |

## Why

Two details cause most bugs here. First, mixed line endings appear when files are concatenated. Second, Excel adds a BOM and may use semicolons in some locales.

## Edge cases it handles

- Empty trailing columns change the field count per row.
- RFC 4180 is followed loosely; quoted newlines inside fields are common.
- Numeric-looking IDs lose leading zeros when opened in spreadsheets.
- Header names often differ only in case, spaces or punctuation.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**What about very large inputs?**
It streams rows where the format allows, so memory stays roughly flat.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Mixed line endings appear when files are concatenated. Excel adds a BOM and may use semicolons in some locales. Empty trailing columns change the field count per row. RFC 4180 is followed loosely; quoted newlines inside fields are common. Numeric-looking IDs lose leading zeros when opened in spreadsheets. Header names often differ only in case, spaces or punctuation.

## Example report

```
sozas: row 1: fix - mixed line endings appear when files are concatenated
sozas: row 2: fix - Excel adds a BOM and may use semicolons in some locales
sozas: row 3: fix - empty trailing columns change the field count per row
sozas: row 4: fix - RFC 4180 is followed loosely; quoted newlines inside fields 
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. There is no configuration file, only flags. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.

## Scope

sozas only handles sci summary for CSV files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
