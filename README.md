# Kerf Cases

A local benchmark for agents answering lumber cut planning questions. The ten synthetic cases cover exact fits, fractional lengths, oversized parts, mixed orders, and material consumed by cuts. Each record contains an answer, an explanation and either a concrete layout or an infeasibility finding.

## Why this example matters

Can two 96 inch boards provide lengths of 54, 45, 27, 18, 18 and 18 inches with a 1/8 inch kerf? A greedy estimate can say three. Ask for `greedytrap` and the local image returns a two board witness. Put 54, 18 and 18 on one and 45, 27 and 18 on the other. Each board leaves 5 5/8 inches. Total part length alone rules out one board.

A different boundary matters for shelves. Compare `shelfshort` with `shelfexact`. Three cuts consume 3/8 inch. Four 24 inch shelves fit on a 96 3/8 inch board under this model, while a 96 inch board yields only three.

## Reproduce

The self-contained unpack.mjs stores the source files as text and the binary image as base64. Extraction checks the image hash and creates a new kerf-cases directory. Run from the repository root with Node 24 and npm. Installation uses the npm registry. All test queries, calculations and proof checks run locally.

```sh
node unpack.mjs
cd kerf-cases
npm ci --ignore-scripts --no-audit --no-fund
node verify.mjs
```

1. Verify the shipped receipt against the pinned image and compare both outputs with the included JSON.
2. Regenerate all ten source notes in a fresh temporary folder. Check that two independent solution methods agree on those cases and 8,788 small orders.
3. Index only the generated notes with knolo-box. Mount the image with knolo-mcp on standard input and output. Search all ten cases by identifier and check the retrieved answers.
4. Export, verify and cite a new receipt for the greedy example. Flip one byte in a temporary image copy and require verification to fail. The runner prints the temporary folder for inspection.

For the original portable proof alone, after installation run

```sh
npx --no-install knolo receipt verify evidence/query.json --pack evidence/files.v5
npx --no-install knolo receipt cite evidence/query.json --pack evidence/files.v5
```

## Image pin

* SHA256 `4ca346e13a86fe56d89b38d5dd4a827f33050a8903cf308b1ec8130e1ed0aa79`
* stateRoot `sha256-6b7ae894cf5f87262b026a202437a4bf0b1775ff7fabe34808028010f8d34885`
* Shipped query `greedytrap`, mount `files`, principal `box:reader`. See evidence/verify.json and evidence/cite.json. New receipt identifiers and bundle hashes can differ across runs.

## Scope

The model assumes unlimited uniform boards, exact integer ticks, no end trimming, no joining and a full kerf for every cut except an exact final fit. The thin remainder case intentionally rejects cuts that would extend past the board edge. expected.json encodes each length in ticks per unit. One algorithm enumerates partitions. The other solves subsets by simulating cuts. Both are intended for small test cases. These examples test retrieval by identifier and numerical answers under explicit assumptions. Knolo verifies receipt integrity. The separate tests check the arithmetic.

## Provenance and license

Original synthetic examples, documentation and code prepared with OpenAI Codex assistance. No customer inputs or commercial application files are included. Apache License 2.0 applies to this contribution. Dependencies retain their own licenses.

## Shipped receipt outputs

### knolo receipt verify

```json
{
  "ok": true,
  "version": "knolo-receipt-bundle-v1",
  "type": "openclaw-knolo-query-v1",
  "receiptId": "qr_99eb56089d2249c195bd197f",
  "byteSha256": "4ca346e13a86fe56d89b38d5dd4a827f33050a8903cf308b1ec8130e1ed0aa79",
  "stateRoot": "sha256-6b7ae894cf5f87262b026a202437a4bf0b1775ff7fabe34808028010f8d34885",
  "principal": "box:reader",
  "redactedCaller": true,
  "integrity": "record-and-replay",
  "decision": "allow"
}
```

### knolo receipt cite

```json
{
  "version": "knolo-verified-answer-v1",
  "bundleSha256": "sha256-bbb305dfc5d7f6337bb695253bdf00b1bda1ab5e9b813c97f7b2dd0a560ca46f",
  "pack": {
    "byteSha256": "4ca346e13a86fe56d89b38d5dd4a827f33050a8903cf308b1ec8130e1ed0aa79",
    "stateRoot": "sha256-6b7ae894cf5f87262b026a202437a4bf0b1775ff7fabe34808028010f8d34885"
  }
}
```

