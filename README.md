# bulum

A tiny Python checker: tar lint for archives, readable in one sitting.

Tar lint checks for archives (python, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about tar lint
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/bulum/releases) and [wiki](https://github.com/tahuq/bulum/wiki)

## Setup

```sh
pip install git+https://github.com/tahuq/bulum
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m bulum sample.zip
```

From code:

```python
from main import run

code = run(["--json", "sample.zip"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--stop` | halt after the first failing check |
| `--from-stdin` | take input on standard input |
| `--json` | emit a JSON array of findings |
| `--first N` | check only the first N entrys |

## The problem

Entries with ../ in the name can write outside the target directory (zip slip). That alone justifies a check. Add the fact that a small archive can expand to a huge size (decompression bombs).

## Checks

- Timestamps in zip have two-second resolution and no time zone.
- Tar stores Unix permissions and owners that zip usually does not.
- ZIP file names have no fixed encoding unless the UTF-8 flag is set.

## Common questions

**Large inputs?**
It reads entrys incrementally, so memory use stays low.

**Does it touch the original archives?**
Never. Fixes, if requested, go to a new file.

**CI friendly?**
Yes; exit status plus optional JSON.

**Same input, same output?**
Yes, byte for byte.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Entries with ../ in the name can write outside the target directory (zip slip). A small archive can expand to a huge size (decompression bombs). Timestamps in zip have two-second resolution and no time zone. Tar stores Unix permissions and owners that zip usually does not. ZIP file names have no fixed encoding unless the UTF-8 flag is set. The central directory at the end of a zip is the authoritative index.

## Example run

```
[OK] bulum entry=1 entries with ../ in the name can write outside the target di
[OK] bulum entry=2 a small archive can expand to a huge size (decompression bom
[WARN] bulum entry=3 timestamps in zip have two-second resolution and no time zon
[FIXABLE] bulum entry=4 tar stores Unix permissions and owners that zip usually does
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Fails closed; options open it up. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.
