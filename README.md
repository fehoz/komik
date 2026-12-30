# hetiv

hetiv was first drafted as note ncz5zz. This repository holds hetiv, a dependency-free TypeScript helper that makes hmac report on checksums and digests predictable.

hetiv: compact hash utility for hmac report (typescript)

```sh
npx hetiv input.hash
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.hash"]);
console.log(status);
```

Exit status is 0 when every digest passes, 1 when something needs attention, 2 on bad input.

The tool exists because SRI strings prefix the algorithm name, which plain digests lack. A related trap is that hex digests may be upper or lower case for the same value.

```sh
npm install github:fehoz/komik
```

No runtime dependencies. Tested with Node 20+.

- The same file hashed in text mode on Windows can differ.
- Line-ending conversion changes the hash of a text file.
- Truncated digests are common in UIs but weaker.
- Base64 and base64url encodings differ in two characters and padding.

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--stdin` | read from standard input instead of a file |
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N digests |

It favours predictable behaviour over speed on pathological inputs.

**Does it change my checksums and digests?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**What about very large inputs?**
It streams digests where the format allows, so memory stays roughly flat.

Issues with a minimal failing input are the most useful kind of report.

SRI strings prefix the algorithm name, which plain digests lack. Hex digests may be upper or lower case for the same value. The same file hashed in text mode on Windows can differ. Line-ending conversion changes the hash of a text file. Truncated digests are common in UIs but weaker. Base64 and base64url encodings differ in two characters and padding.

```
hetiv: digest 1: fix - SRI strings prefix the algorithm name, which plain digests l
hetiv: digest 2: fix - hex digests may be upper or lower case for the same value
hetiv: digest 3: ok - the same file hashed in text mode on Windows can differ
hetiv: digest 4: fix - line-ending conversion changes the hash of a text file
```

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

Defaults are strict; flags relax them. Findings are sorted so output is stable. Errors go to stderr and findings to stdout.

- 0.1.0: first release.
