# hetos

Need nonce count for checksums and digests without pulling in a framework? hetos does that one job in plain TypeScript.

hetos: compact hash utility for nonce count (typescript)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about nonce count
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/hetos/releases) and [wiki](https://github.com/fehoz/hetos/wiki)

## Why

Two details cause most bugs here. First, base64 and base64url encodings differ in two characters and padding. Second, the same file hashed in text mode on Windows can differ.

## Install

```sh
npm install github:fehoz/hetos
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx hetos input.hash
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.hash"]);
console.log(status);
```

Exit status is 0 when every digest passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N digests |
| `--fix` | write a corrected copy next to the input |
| `--report json` | print findings as one JSON object per line |
| `--stdin` | read from standard input instead of a file |

## Edge cases it handles

- Truncated digests are common in UIs but weaker.
- Line-ending conversion changes the hash of a text file.
- Hex digests may be upper or lower case for the same value.
- SRI strings prefix the algorithm name, which plain digests lack.

## FAQ

**Does it change my checksums and digests?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**What about very large inputs?**
It streams digests where the format allows, so memory stays roughly flat.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Base64 and base64url encodings differ in two characters and padding. The same file hashed in text mode on Windows can differ. Truncated digests are common in UIs but weaker. Line-ending conversion changes the hash of a text file. Hex digests may be upper or lower case for the same value. SRI strings prefix the algorithm name, which plain digests lack.

## Example report

```
hetos: digest 1: ok - base64 and base64url encodings differ in two characters and 
hetos: digest 2: ok - the same file hashed in text mode on Windows can differ
hetos: digest 3: fix - truncated digests are common in UIs but weaker
hetos: digest 4: ok - line-ending conversion changes the hash of a text file
hetos: digest 5: fix - hex digests may be upper or lower case for the same value
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
