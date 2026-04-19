# Curation Report (LEMUR API)

Generated at: Sun Apr 19 18:21:24 2026

## Summary
- Total rows fetched from LEMUR: **229007**
- Exact duplicates removed: **214465**
- Lexical near-duplicates removed (verify ≥ 0.9 / Fractal ≥ 0.97): **11525**
- Structural duplicates removed (exact/near, ≥ 0.9): **1076**
- **Kept for training/eval:** **1941** records

## Filters
- Include prefixes (strict name-only): ALL (no prefix filter)
- Prefer prefix order (exact-canonical): (none)

## Parameters
- Shingle length (k): `10`, MinHash permutations: `256`, LSH retrieval: `0.85`
- Lexical Jaccard verify (generic): `0.9`, (Fractal): `0.97`
- Keep per family (K): `5`, Min per prefix: `1`
- Diversity Top-Up: prefixes=[], per_prefix=10, lex≤0.85, struct≤0.6
- Train/dev/test ratios: `(0.8, 0.1, 0.1)`

## Notes
- Source: `ab.nn.api.data(only_best_accuracy=True)`.
- `--include` matches normalized *name/file* prefix only.
- We did **not** globally relax dedup rules; top-up is small and **diversity-screened**.
