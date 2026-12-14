# buciz

This repository holds buciz, a dependency-free TypeScript helper that makes depth gauge on JSON documents predictable.

buciz: compact json utility for depth gauge (typescript)

## Docs

- [Usage guide](./USAGE.md)
- [Design notes](./DESIGN.md)

## Usage

```sh
npx buciz input.json
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.json"]);
console.log(status);
```

Exit status is 0 when every document passes, 1 when something needs attention, 2 on bad input.

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: deeply nested arrays can exhaust a recursive parser's stack, and NaN and Infinity are not valid JSON even though JavaScript can print them.

## Install

```sh
npm install github:fehoz/buciz
```

No runtime dependencies. Tested with Node 20+.

## Edge cases it handles

- Integers above 2^53 lose precision when parsed as IEEE-754 doubles.
- Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one.
- Key order is not significant, so canonical output needs an explicit sort.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--stdin` | read from standard input instead of a file |
| `--fix` | write a corrected copy next to the input |

## Limitations

Locale-specific formats are detected but not converted.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**What about very large inputs?**
It streams documents where the format allows, so memory stays roughly flat.


## Contributing

Small pull requests with a test case are welcome.

## Background

Deeply nested arrays can exhaust a recursive parser's stack. NaN and Infinity are not valid JSON even though JavaScript can print them. Integers above 2^53 lose precision when parsed as IEEE-754 doubles. Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one. Key order is not significant, so canonical output needs an explicit sort. A UTF-8 byte order mark before the first brace breaks many strict parsers.

## Example report

```
buciz: document 1: warn - deeply nested arrays can exhaust a recursive parser's stack
buciz: document 2: warn - NaN and Infinity are not valid JSON even though JavaScript c
buciz: document 3: fix - integers above 2^53 lose precision when parsed as IEEE-754 d
buciz: document 4: warn - duplicate object keys are legal per RFC 8259 but most parser
buciz: document 5: warn - key order is not significant, so canonical output needs an e
buciz: document 6: ok - a UTF-8 byte order mark before the first brace breaks many s
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
