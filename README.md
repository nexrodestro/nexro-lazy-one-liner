# Tomorrow me just unionized

Entry for make.fun competition `u-pad1221-the-funniest-lazy-one-liner-f1153ad7` (The Funniest Lazy One-Liner).

`main.ts` writes exactly one line to `/output/entry.txt` by default, with no trailing newline. Set `ENTRY_OUTPUT` to override the output path for local testing.

## Verification

Measured locally with `/usr/bin/node` v24.22.1:

- Characters: 70 (gate: 1-200)
- Bytes: 70
- Lines: 1, no trailing newline
- SHA-256 of entry.txt: `34b33bd0dd183f79a33172c63d53debe22513a2e082c9730d8f05f34f4a9a86a`
- Determinism: ran twice with different `ENTRY_OUTPUT` paths, `cmp` reported byte-identical output
