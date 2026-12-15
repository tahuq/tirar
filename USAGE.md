# tirar usage

A tiny TypeScript checker: sortable id for UUIDs and IDs, readable in one sitting.

```sh
npx tirar sample.uuid
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--stop", "sample.uuid"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--first N` | check only the first N identifiers |
| `--stop` | halt after the first failing check |
| `--from-stdin` | take input on standard input |
