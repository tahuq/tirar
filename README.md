# tirar

A tiny TypeScript checker: sortable id for UUIDs and IDs, readable in one sitting.

Sortable id checks for UUIDs and IDs (typescript, single file, no dependencies)

## Documentation

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)
- [Releases](https://github.com/tahuq/tirar/releases)
- [Wiki](https://github.com/tahuq/tirar/wiki)

## Quick start

```sh
npx tirar sample.uuid
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--stop", "sample.uuid"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

UUID version 7 is time-ordered, version 4 is random. That alone justifies a check. Add the fact that ULIDs use Crockford base32 and sort lexically by time.

## Setup

```sh
npm install github:tahuq/tirar
```

Zero dependencies; requires Node 20 or newer.

## Checks

- Some systems store UUIDs with braces or without hyphens.
- Uppercase and lowercase hex forms denote the same UUID.
- Byte order of UUIDs differs in some Microsoft formats.
- The nil UUID (all zeros) often slips through validation.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--first N` | check only the first N identifiers |
| `--stop` | halt after the first failing check |
| `--from-stdin` | take input on standard input |

## Not supported

No automatic repair of broken identifiers; they are listed instead.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Same input, same output?**
Yes, byte for byte.

**Does it touch the original UUIDs and IDs?**
Never. Fixes, if requested, go to a new file.


## Reporting issues

Open an issue with the smallest identifier that shows the problem.

## Reference

UUID version 7 is time-ordered, version 4 is random. ULIDs use Crockford base32 and sort lexically by time. Some systems store UUIDs with braces or without hyphens. Uppercase and lowercase hex forms denote the same UUID. Byte order of UUIDs differs in some Microsoft formats. The nil UUID (all zeros) often slips through validation.

## Example run

```
[WARN] tirar identifier=1 UUID version 7 is time-ordered, version 4 is random
[FIXABLE] tirar identifier=2 ULIDs use Crockford base32 and sort lexically by time
[WARN] tirar identifier=3 some systems store UUIDs with braces or without hyphens
[WARN] tirar identifier=4 uppercase and lowercase hex forms denote the same UUID
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Everything is a command-line option. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.
