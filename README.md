# ciwir

ciwir exists because entry watch on archives kept going wrong in our scripts.

Entry watch checks for archives (python, single file, no dependencies)

- [Releases](https://github.com/fehoz/komik/releases) and [wiki](https://github.com/fehoz/komik/wiki)

The central directory at the end of a zip is the authoritative index. That alone justifies a check. Add the fact that tar stores Unix permissions and owners that zip usually does not.

```sh
python -m ciwir sample.zip
```

From code:

```python
from main import run

code = run(["--stop", "sample.zip"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

- Timestamps in zip have two-second resolution and no time zone.
- ZIP file names have no fixed encoding unless the UTF-8 flag is set.
- Entries with ../ in the name can write outside the target directory (zip slip).
- A small archive can expand to a huge size (decompression bombs).

```sh
pip install git+https://github.com/fehoz/komik
```

Zero dependencies; requires Python 3.10 or newer.

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--first N` | check only the first N entrys |
| `--apply` | write fixes to a new file |

Regional variants are recognised but not normalised.

Pull requests should add a test that fails before the fix.

The central directory at the end of a zip is the authoritative index. Tar stores Unix permissions and owners that zip usually does not. Timestamps in zip have two-second resolution and no time zone. ZIP file names have no fixed encoding unless the UTF-8 flag is set. Entries with ../ in the name can write outside the target directory (zip slip). A small archive can expand to a huge size (decompression bombs).

```
[FIXABLE] ciwir entry=1 the central directory at the end of a zip is the authoritati
[WARN] ciwir entry=2 tar stores Unix permissions and owners that zip usually does
[FIXABLE] ciwir entry=3 timestamps in zip have two-second resolution and no time zon
[OK] ciwir entry=4 ZIP file names have no fixed encoding unless the UTF-8 flag 
[FIXABLE] ciwir entry=5 entries with ../ in the name can write outside the target di
[OK] ciwir entry=6 a small archive can expand to a huge size (decompression bom
```

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

Unclear input is flagged rather than interpreted. Stable ordering of results. Results on stdout, errors on stderr.

- 0.1.0 published as a GitHub release.

ciwir only handles entry watch for archives. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
