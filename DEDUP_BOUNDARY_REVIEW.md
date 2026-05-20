# Dedup Boundary Review: Karamalaputi Empirical Network Growth 2003

Updated: 2026-05-17 00:50:55

The shared source `_shared_sources/empirical-road-network-growth-2003/` is the single staged data/code payload for the three 2003 Karamalaputi network-growth papers.

Earlier per-paper duplicate trees were checksum-verified against the shared source and then removed. The live per-paper packages now contain paper references, README documentation, and `metadata/SHARED_SOURCE_POINTER.csv`; they do not contain `candidate_files` or copied Karamalaputi data/code trees.

## Shared Source

- Original local source: `/Users/dlev2617/Documents/Data/~Nexus_Data/NSF Career Network Growth/EmpiricalNetworkGrowth`
- Shared package: `/Users/dlev2617/Documents/Code/Agents/github-packages/_shared_sources/empirical-road-network-growth-2003`
- Shared source manifest: `SHARED_FILE_MANIFEST.csv`
- Source boundary decisions: `metadata/SOURCE_BOUNDARY_DECISIONS.csv`
- Stata metadata: `metadata/STATA_DTA_HEADER_SUMMARY.csv`
- Workbook metadata: `metadata/WORKBOOK_SUMMARY.csv`

## Paper Pointers

- `paper-2003-05` - Predicting the Construction of New Highway Links
- `paper-2003-06` - Induced Supply: A Model of Highway Network Expansion at the Microscopic Level
- `paper-2003-09` - Induced Demand: A Microscopic Perspective

Upload rule: upload/release the shared source once, then cite or link it from each paper package. Do not recreate per-paper data/code copies unless a later validator proves a paper-specific source file that is absent from the shared package.
