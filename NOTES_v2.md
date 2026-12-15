# ae-models-vat v2 (impostor atlases, additive over v1)

Approved by Michael, Dec 15 2026 5:46 PM CT (relayed by COO): "Publish ae-models-vat v2; move the game to it only after the buffer fix passes QA".
The game stays pinned to v1 (MODEL_HOSTS models/vat/ -> ae-models-vat v1) until the #923 buffer-zone fix has a QA PASS.

Source: rwsmw6pwsv-art/ruby-stone-lion-giant, branch v3-wiring @ 7212181d (PR #909, #849 army LOD and impostors).
Bake: `node scripts/bake-vat.mjs --impostors` from a fresh clone, run twice; both runs byte-identical,
and byte-identical to QA's exploratory bake for #909.

## Added in v2 (models/vat/)
| file | bytes | sha256 |
|---|---:|---|
| warriors_impostor.json | 457 | b2f9abe5ab1d01c3cad76ffb62838bf977ba250fd306d5daaa82a783b8a833b4 |
| warriors_impostor.webp | 21232 | 53fc658c626cffb4249a96c5d65a199a6abc246b9dc95199a9d35a841abe1f16 |
| archers_impostor.json | 440 | 63f6592cf28cabdc91328b4708c0bc85c3f745a0cd0aacfe92a5373cfe31af41 |
| archers_impostor.webp | 34086 | 56ce75b91a9abac7a20dfa951ea3e9798f61cb528b2a72d342277a29bcb5d538 |
| knights_impostor.json | 454 | e8ed0aca2343983fab011f6e62fff6c99978fd49b53b7d5c9ecdf51430163a55 |
| knights_impostor.webp | 31406 | 7e478d2b26c2a83cd19e54e03298c160fa734870f62168206c61dacb2584f12a |

Atlases: 512x448 WebP (8 yaws x 7 rows, 64 px cells, 20 deg elevation), each under the 100,000-byte limit.
Rows: idle 0 (1 frame), run 1-4, attack 5-6. Impostors carry side colour only; #916 tier tint is not baked (#923).

All v1 files (models/vat/*.glb, *.vat.bin, *.vat.json, README.md, NOTES_v1.md, SHA256SUMS.txt) are unchanged.
SHA-256 of the new files: SHA256SUMS_v2.txt.
