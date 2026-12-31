# LingoGate
### Ship translations without silently breaking the UI.

A local **structural localization gate** paired with a reproducible, pinned Knolo knowledge image. A translator may legitimately move `{name}` around a sentence, but dropping it, swapping a sequential `%d` and `%s`, or changing supported markup can break the application. The QA agent needs useful corrective guidance without sending unreleased product strings to a model or knowledge service.

| Sample defect | Machine finding | Public guidance |
| --- | --- | --- |
| `%d items worth %s` → `%s，共 %d 件` | PRINTF order changed | Restore order and type. |
| `Hello, {name}! {name}...` → `你好，{name}！` | NAMED occurrence missing | Preserve spelling, case and count. |
| `<b>…</b>` → `<i>…</i>` | MARKUP changed | Retain supported formatting structure. |

**Why Knolo?** A local checker separates private catalogs from the public remediation cards. A review agent mounts nine independently searchable rule cards. The only MCP query is a fixed public code phrase like `"LingoGate rule named"`. It reads the exact hit from the same state root and exports a redacted, replayable receipt. Another agent can verify the guidance offline against the same image. The private report attaches the verified card pointer to each finding locally.

## Quickstart

Download [LingoGate-source.zip](./LingoGate-source.zip) and unpack it into a clean directory. The archive contains the full structured source, cards and example receipts. The image, policy, sample named receipt and complete verification output are also visible at the top level of this repository for independent inspection.

Requires Python 3.10+ and Node 22+ (tested with Python and Node 24 on Linux). Install the pinned packages once:

```sh
npm ci --ignore-scripts --no-audit --no-fund
python -m unittest -v test_gate
python rebuild.py
python proof.py
python gate.py demo/reference.json demo/target.json --out demo/report.json
# Expected exit 1: 9 of 11 demo rows are blocked.
python attach_guidance.py demo/report.json --out demo/guidance.json
```

Use your own flat JSON string catalogs:

```sh
python gate.py reference.json translated.json --out local-report.json
python attach_guidance.py local-report.json --out local-guidance.json
```

Inputs and both reports are private, machine-local files. Do not commit your reports to a public repository. `gate.py` reports exit 0 for structurally clean, 1 for discrepancies, 2 for invalid/unreadable input. `attach_guidance.py` refuses unknown codes, wrong-rule receipts, invalid pins or failed replay. Its output is explanatory only.

## Image pin

- SHA-256: `7b671c5764a441473a4c0ab9af05d042bbb03109df2eb99c65ccb0a8e83ec0bd`
- stateRoot: `sha256-7a61aca6c4edd26869c361ac169d04a9a075ddaf70d7a1f1ebc7205b12e59a25`
- Image: `export/skills.v5` (nine original public remediation cards)
- Local policy: `export/policy.json` (read/query only for box:reader)
- Published tool versions: `@knolo/box@0.1.2`, `@knolo/mcp@0.2.4`, `@knolo/cli@6.2.11`; lockfile included.

Verify existing examples (no live model or registry access):

```sh
./node_modules/.bin/knolo verify export/skills.v5
./node_modules/.bin/knolo receipt verify receipts/named.receipt.json --pack export/skills.v5
./node_modules/.bin/knolo receipt cite receipts/named.receipt.json --pack export/skills.v5
```

See `receipts/verification.json` for the actual verify/cite output for all nine cards. `proof.py` mounts the pin in an isolated temporary directory, searches through official MCP, reads each excerpt, exports and verifies receipts, then rejects nine mutated bundle pins and a tampered image. The receipt for the named-placeholder card verifies as `ok: true`, `decision: allow`, `integrity: record-and-replay`. The verifier rejects an authentic but wrong-rule printf receipt when trying to attach named guidance.

## Scope and fail-safe behavior

- Flat JSON objects mapping nonempty keys to strings. Duplicate keys, arrays, nested objects and nonstrings are refused.
- Exact key identity, named placeholder multisets (`{name}`), ordered `%s`/`%d`/`%%` tokens, empty targets, newline counts, and ordered/balanced bare `b/i/strong/em/br` tags.
- Unsupported constructs (including ICU plurals, explicit printf positional indices, arbitrary HTML attributes or literal reserved braces/percent/angle brackets) are flagged for manual review, never silently accepted.
- Tests include 8 unit methods and 7,225 exhaustive pairs of token sequences against an independent order/multiset oracle, 11 fictional catalog rows, 9 successful MCP queries/reads/exports/replays/citations, 10 tamper checks and a separate wrong-rule check. Fresh image and policy rebuild compares exact bytes.
- It does **not** establish semantic translation quality, correct application behavior, text fit, safety of arbitrary HTML, or that a private report is truthful. Receipts establish retrieval and authorization integrity, not the truth of a claim. Human UI and linguistic review remains essential.
- All sample strings are fictional. The image contains only original rules; no private transcripts, credentials, identifiers, real product strings or user data. Never query Knolo with private strings. No network is needed after installation.

## Open-source challenge

Lane 3, Knolo Open-Source Challenge [#294](https://github.com/HiveForensics-AI/knolo-core/issues/294). Apache-2.0. Original code, synthetic examples, cards, documentation and verification were produced and tested using ChatGPT by the entrant's authorized assistant. No claim of human-only authorship or award selection.
