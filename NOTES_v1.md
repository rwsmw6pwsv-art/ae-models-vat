# ae-models-vat v1 (staged, NOT published)

Status: local staging commit only. Not pushed, no tag created. Publishing v1 needs QA PASS on the landed
tuning (PR #907) and Michael's OK (Michael approved the knights re-bake as shown on Dec 14, 7:23 AM CT; publish only after QA PASS).

Source: rwsmw6pwsv-art/ruby-stone-lion-giant, branch v3-wiring @ 23b77e23ec8569f611c1bbdd51b2088bc7686c78
(PR #907 "VAT bake: per-kind tuning for knights re-bake (#846)", squash-merged 10:44 AM CT Dec 14).
Bake: `node scripts/bake-vat.mjs`, run twice from a fresh public/models/vat; two runs byte-identical.

## Contents (models/vat/)
| file | bytes |
|---|---|
| warriors.glb | 33012 |
| warriors.vat.bin | 441160 |
| warriors.vat.json | 1579 |
| archers.glb | 90260 |
| archers.vat.bin | 578592 |
| archers.vat.json | 1229 |
| knights.glb | 94860 |
| knights.vat.bin | 2149632 |
| knights.vat.json | 1640 |

Kind totals: warriors 475,751 B; archers 670,081 B; knights 2,246,132 B (budget 2,500,000 B each).
Folder total: 3,391,964 B (budget 8,000,000 B). Largest file 2,149,632 B (< 5,000,000 B).
Whole tag (with README/NOTES) about 3.4 MB, under the 50 MB jsDelivr cap.

Vertex / atlas: warriors 205 verts, 205x269; archers 294 verts, 294x246; knights 432 verts, 432x622 (492 tris: rider 154, horse 160, tack 178).
Knights before #907 were 106 verts / 113 tris. Warriors and archers are byte-identical to the pre-#907 bake.

## SHA-256 (also SHA256SUMS.txt)
4ee99ca3b83c2bf2c1a36a40cff13aaf401fabfafb473e2a949cbb5d05c7044f  archers.glb
b3bc6a6d1e243f3aad3d24e60727d87b8d21a4ee9ed1da53648aed6be7791f5d  knights.glb
de8645635c136136ed6a7f65a2fa74e169b2b87f8feb4786f7fc628ad4f333e4  warriors.glb
4d16fbdff838c0f21803890870fe44652f12d932a99348a2af0d20d6cc818d1c  archers.vat.bin
dc1c70e101e7c9e57dab2247692dbf511c46ce0239eb57a1e9d647ed8c14093f  knights.vat.bin
c5f9d189ca8b870b730b2f79708f60b5cc093cb92443702f0bebcfcc1466a706  warriors.vat.bin
5b994790a396287ff012a9e039720c2c3360a22b572a8191c7b625923dfd5c80  archers.vat.json
1638dd2734ab7186b2519a159438ccd05e34b2cde1b9217f951bf18872ee5056  knights.vat.json
cdeecbfb12839139903d714155a81bb5c8f3454bf31e92cf77dd2cd36e95e765  warriors.vat.json

## Tests (at 23b77e23)
- vatAsset.test.ts + vatBake.test.ts: 23/23 pass (includes 6 "returns null without throwing" cases: missing, network, json, bin, glb, large).
- tsc --noEmit and eslint on the two changed files: clean.
- vatAsset parsers accept all three baked kinds (metadata + binary, loop closure).
- check-model-sizes: unchanged (only the existing scorpion allowlist). check-model-hosts: ok, ae-models-vat 3.4 MB.
- All 9 files byte-identical to the earlier approved rebake (rebake/after/).
