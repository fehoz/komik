# xepil

I wrote xepil after the third time norway diff in YAML documents broke a release; it is one TypeScript file.

xepil - norway diff for YAML documents, in TypeScript


## Running it

```sh
npx xepil sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Getting it

```sh
npm install github:fehoz/komik
```

Single file, standard library only. Works on Node 20 or newer.

## Sample output

```
xepil [pass] document #1: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
xepil [repair] document #2: the Norway problem: unquoted NO, off and y become booleans u
xepil [note] document #3: a document can hold several streams separated by ---
xepil [repair] document #4: anchors and aliases can expand exponentially (the billion la
xepil [repair] document #5: tabs are not allowed for indentation, only spaces
```

## Support

Open an issue with the smallest document that shows the problem, the exact command you ran and the output you expected. Reports with a failing input are fixed first.
