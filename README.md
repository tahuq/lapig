# lapig

lapig validates UUIDs and IDs for variant bits and reports problems in a stable, sortable format.

Variant bits checks for UUIDs and IDs (typescript, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about variant bits
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/lapig/releases) and [wiki](https://github.com/tahuq/lapig/wiki)

## Quick start

```sh
npx lapig sample.uuid
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--stop", "sample.uuid"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

ULIDs use Crockford base32 and sort lexically by time. That alone justifies a check. Add the fact that some systems store UUIDs with braces or without hyphens.

## Setup

```sh
npm install github:tahuq/lapig
```

Zero dependencies; requires Node 20 or newer.

## Checks

- The nil UUID (all zeros) often slips through validation.
- Byte order of UUIDs differs in some Microsoft formats.
- UUID version 7 is time-ordered, version 4 is random.
- Uppercase and lowercase hex forms denote the same UUID.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--from-stdin` | take input on standard input |
| `--apply` | write fixes to a new file |

## Not supported

No automatic repair of broken identifiers; they are listed instead.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Does it touch the original UUIDs and IDs?**
Never. Fixes, if requested, go to a new file.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

ULIDs use Crockford base32 and sort lexically by time. Some systems store UUIDs with braces or without hyphens. The nil UUID (all zeros) often slips through validation. Byte order of UUIDs differs in some Microsoft formats. UUID version 7 is time-ordered, version 4 is random. Uppercase and lowercase hex forms denote the same UUID.

## Example run

```
[FIXABLE] lapig identifier=1 ULIDs use Crockford base32 and sort lexically by time
[WARN] lapig identifier=2 some systems store UUIDs with braces or without hyphens
[WARN] lapig identifier=3 the nil UUID (all zeros) often slips through validation
[FIXABLE] lapig identifier=4 byte order of UUIDs differs in some Microsoft formats
[WARN] lapig identifier=5 UUID version 7 is time-ordered, version 4 is random
[WARN] lapig identifier=6 uppercase and lowercase hex forms denote the same UUID
[WARN] lapig identifier=7 ULIDs use Crockford base32 and sort lexically by time
[OK] lapig identifier=8 some systems store UUIDs with braces or without hyphens
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Results on stdout, errors on stderr. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.
