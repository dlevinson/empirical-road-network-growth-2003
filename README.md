# Shared Source: Karamalaputi Empirical Network Growth 2003

Status: ready shared source for public-package review.

This directory stages one deduplicated copy of the Ramachandra Karamalaputi empirical network-growth data/code source used by three 2003 papers:

- `paper-2003-05` - Predicting the Construction of New Highway Links
- `paper-2003-06` - Induced Supply: A Model of Highway Network Expansion at the Microscopic Level
- `paper-2003-09` - Induced Demand: A Microscopic Perspective

The per-paper packages should point here instead of carrying duplicate data/code trees. This shared source is the upload candidate; the per-paper packages contain the article reference copy, bibliographic notes, and pointer metadata.

## Source Boundary

Included files are under `files/ramachandra_empirical_network_growth/`. The original local source folder was:

`/Users/dlev2617/Documents/Data/~Nexus_Data/NSF Career Network Growth/EmpiricalNetworkGrowth`

The included set keeps the source readmes, Stata datasets, Excel workbooks, adjacent-link C program, parallel-link C program, and sample input/output text files that directly match the paper family. Draft manuscripts, presentation files, duplicate zip archives, CodeWarrior build products, map images, `.DS_Store`, and paper-copy folders are excluded and listed in `metadata/SOURCE_BOUNDARY_DECISIONS.csv`.

## Modernized Copies

`modernized/2020.xlsx` is a LibreOffice conversion of `files/ramachandra_empirical_network_growth/2020.xls` for inspection in current spreadsheet software. The original `.xls` remains the authoritative source file.

## Manifests And Metadata

- `SHARED_FILE_MANIFEST.csv`: upload manifest for the shared data/code source.
- `PACKAGE_MANIFEST.csv`: checksums for every file in this shared package.
- `metadata/SOURCE_FILE_MAP.csv`: original source path and SHA-256 for staged files.
- `metadata/STATA_DTA_HEADER_SUMMARY.csv`: parsed headers for legacy Stata `.dta` files.
- `metadata/WORKBOOK_SUMMARY.csv`: workbook sheet metadata.
- `metadata/SOURCE_BOUNDARY_DECISIONS.csv`: include/exclude rationale for the original source tree.

File count in shared source manifest: 30

Total bytes in shared source manifest: 149927192

Updated: 2026-05-17 00:45:09
