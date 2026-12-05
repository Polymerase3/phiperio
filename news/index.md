# Changelog

## phiperio 0.6.4 (2026-12-05)

- The human proteome and ICAM libraries served by
  [`get_peptide_library()`](https://polymerase3.github.io/phiperio/reference/get_peptide_library.md)
  no longer carry the peptide sequence `aa_seq`. The phiper repository
  replaced both files, in its whole git history, with copies without
  that column, so their SHA-256 checksums are updated here. Earlier
  phiperio versions fail the checksum check for these two libraries. The
  combined library is unchanged. A library already in the cache keeps
  `aa_seq` until it is fetched again with `force_refresh = TRUE`.

## phiperio 0.6.3 (2026-10-19)

- The example data
  ([`load_example_data()`](https://polymerase3.github.io/phiperio/reference/load_example_data.md),
  `phip_mixture.parquet`) gave groups A and B the same `subject_id`
  values 1-20, so 20 subjects of each group looked like one person
  sampled in both groups. Subject IDs now carry the group (`"A_1"`, …,
  `"A_20"`, `"B_1"`, …, `"B_23"`), so each subject belongs to one group
  and is still followed from T1 to T2. `sample_id` is unchanged.
- The shared IDs had also made the de-duplication in
  `data-raw/mockdata.R` drop the rows of B subjects 1-20 for the 50
  peptides both groups have. The example data now has all 1,000 peptides
  in every sample: 80,000 rows instead of 78,200. All other simulated
  values are unchanged.
- [`convert_standard()`](https://polymerase3.github.io/phiperio/reference/convert_standard.md)
  now skips empty input files (0 bytes, or a header without data rows)
  and warns with their names, instead of failing or stalling
  ([\#21](https://github.com/Polymerase3/phiperio/issues/21)). A 0-byte
  file broke the import, and a header-only CSV turned every column of
  the combined table into text. If every file is empty, the import fails
  with “All input files are empty”.
- The reference page of the pkgdown site now groups the exported
  functions by task (import, example data, working with `<phip_data>`,
  peptide libraries, export). pkgcheck requires this grouping for
  packages with 10 or more help pages and failed without it.

## phiperio 0.6.2 (2026-10-15)

- All three peptide libraries served by
  [`get_peptide_library()`](https://polymerase3.github.io/phiperio/reference/get_peptide_library.md)
  are updated and now carry the protein-level columns `protein_seq_id`
  (one identifier per distinct protein sequence) and
  `taxon_with_protein_unique_annotation` (the protein annotation
  combined with its species):
  - `"combined"` is now the library of the phipflow pipeline, with its
    revised taxonomy (2,068 peptides change species, 1,352 change genus)
    and the extra `protein_unique_annotation` column. `protein_id` is
    kept. The corona2 peptides, which the phipflow library leaves
    without protein-level annotation, get one `protein_seq_id` per
    `Fullname` and their `Description` as the protein annotation.
  - `"human_proteome"` gains only these two columns.
  - `"icam"`: `Fullname` now holds the full protein name with its
    organism, and `Description` the name without it. `tax_id` and
    `origin_fused_chunks` are no longer part of the source table and are
    gone.
- A cached library table is now rebuilt when phiperio points the library
  to a new file, so these updates reach existing caches without
  `force_refresh = TRUE`. Previously the cached table was reused
  regardless.

## phiperio 0.6.1 (2026-10-05)

- New exported
  [`detect_peptide_libraries()`](https://polymerase3.github.io/phiperio/reference/detect_peptide_libraries.md)
  returns the names of the peptide libraries a vector of peptide IDs
  belongs to, matched on their prefixes. It is the detection
  [`create_data()`](https://polymerase3.github.io/phiperio/reference/create_data.md)
  uses for `peptide_library = TRUE`, and lets downstream packages such
  as phiper fetch the matching libraries with
  [`get_peptide_library()`](https://polymerase3.github.io/phiperio/reference/get_peptide_library.md)
  when no `<phip_data>` object is at hand.
- A peptide-library file missing from the server now fails with “Failed
  to download file” and its URL. The `curl` download fallback used to
  save the server’s 404 page as the library, so the error surfaced later
  as a checksum warning plus
  [`readRDS()`](https://rdrr.io/r/base/readRDS.html) reporting “unknown
  input format”.

## phiperio 0.6.0 (2026-10-05)

- [`get_peptide_library()`](https://polymerase3.github.io/phiperio/reference/get_peptide_library.md)
  now serves three peptide libraries: `"combined"` (agilent, twist and
  corona2, as before), `"human_proteome"` and `"icam"`. The two new ones
  are hosted next to the combined library in the companion phiper repo.
  A new `library` argument takes one or more names. Several names return
  one table stacking the libraries by column name, with the columns a
  library lacks set to `NA` for its peptides. The default, `"combined"`,
  returns the same table as before.
- Each library is cached in its own `peptide_meta_<name>` DuckDB table.
  The previous `peptide_meta` table is no longer read, so the first call
  after upgrading rebuilds the cache from the already downloaded file.
- With `peptide_library = TRUE`,
  [`create_data()`](https://polymerase3.github.io/phiperio/reference/create_data.md)
  (and through it
  [`convert_standard()`](https://polymerase3.github.io/phiperio/reference/convert_standard.md)
  and
  [`convert_legacy()`](https://polymerase3.github.io/phiperio/reference/convert_legacy.md))
  now detects which libraries the `peptide_id`s belong to from their
  prefixes (`agilent_`, `twist_`, `corona2_`, `humanProteome_`, `icam_`)
  and attaches all of them. Data whose peptides match no library now get
  no library. Previously the combined library was attached regardless,
  and the coverage check then warned about every peptide.
- `peptide_library` also accepts a vector of library names, attaching
  exactly those. The names of the attached libraries are recorded in
  `meta$peptide_libraries`.
- When the library’s DuckDB connection has been closed,
  [`print()`](https://rdrr.io/r/base/print.html) now reopens every
  attached library rather than only the combined one.
- The curation scripts for the two new libraries are in `data-raw/`.

## phiperio 0.5.5

- [`validate_phip_data()`](https://polymerase3.github.io/phiperio/reference/validate_phip_data.md)
  no longer reports `agilent_0` and `twist_0` as missing from the
  peptide library. Both are the FLAG-tag (`DYKDDDDK`) spike-in control
  rather than biological peptides: they carry no protein, position or
  taxonomy, and are absent from the reference library, so the warning
  was never actionable.
- [`create_data()`](https://polymerase3.github.io/phiperio/reference/create_data.md)
  now accepts a peptide-library table for `peptide_library`, as its
  documentation always claimed. The argument was previously only a
  logical switch (`if (peptide_library)`), so passing the documented
  data frame failed with “the condition has length \> 1” and `NULL` with
  “argument is of length zero”. `TRUE` and `FALSE` behave as before; a
  value that is neither a logical nor a table is now rejected with an
  explicit message.
- Corrected the `materialise_table` documentation in
  [`create_data()`](https://polymerase3.github.io/phiperio/reference/create_data.md),
  which labelled `FALSE` as the default when the default is `TRUE`.
- [`export_parquet()`](https://polymerase3.github.io/phiperio/reference/export_parquet.md)
  now accepts only `<phip_data>` objects
  ([\#5](https://github.com/Polymerase3/phiperio/issues/5)). Passing a
  bare data frame previously round-tripped it through a temporary
  in-memory DuckDB table; that path has been removed, and
  non-`phip_data` input is rejected up front by
  [`.ph_check_pd()`](https://polymerase3.github.io/phiperio/reference/dot-ph_check_pd.md).

## phiperio 0.5.4 (2026-08-31)

- `.ph_sha256_file()` now hashes files with `digest` instead of shelling
  out to the `sha256sum` command, which does not exist on Windows.
  There, the helper always returned `NA` and `.ph_download_file()`
  reported that as a checksum mismatch, so the integrity check on the
  downloaded peptide library never actually verified anything on that
  platform.
- Tests now pin `duckdb.home` to a temporary directory. duckdb 1.5.5
  resolves a storage location on every `duckdb()` driver and announces
  it in non-interactive sessions unless one is chosen explicitly, which
  broke tests asserting that a call produces no output.

## phiperio 0.5.3 (2026-08-31)

- Declared `curl` in `Suggests`.
  [`testthat::skip_if_offline()`](https://testthat.r-lib.org/reference/skip.html)
  calls `rlang::check_installed("curl")`, which errors rather than skips
  in a non-interactive session, so the live peptide-library test failed
  R CMD check on runners where `curl` was not installed.
- Regenerated `inst/extdata/phip_mixture.parquet` so its `peptide_id`
  values are drawn from the reference peptide library instead of bare
  integer indices. The example data previously matched no peptide in the
  library, which made
  [`load_example_data()`](https://polymerase3.github.io/phiperio/reference/load_example_data.md)
  warn about missing coverage for every peptide. The simulated values
  are unchanged; only the identifiers were remapped.
- [`validate_phip_data()`](https://polymerase3.github.io/phiperio/reference/validate_phip_data.md)
  no longer warns that the counts table is not a full peptide \* sample
  grid when `auto_expand = TRUE` immediately fills it; the condition is
  logged instead. With `auto_expand = FALSE` a single warning is emitted
  rather than two carrying identical row counts.
- The peptide-library coverage warning now reports how many `peptide_id`
  values are missing and shows up to three of them, instead of a single
  example that understated the size of a mismatch.

## phiperio 0.5.2 (2026-07-08)

- Fixed
  [`get_peptide_library()`](https://polymerase3.github.io/phiperio/reference/get_peptide_library.md)
  silently coercing alphanumeric ID-like columns (e.g. `protein_id`
  values such as `"agilent_1"`) to all-`NA`. The character-to-numeric
  sanitizer previously matched any string containing a digit; it now
  requires the value to fully parse as numeric.
- Added a regression test for the fix and a live test that flags
  checksum drift against the published library and any column collapsing
  to all-`NA` during sanitization.

## phiperio 0.5.1

- Updated the peptide metadata library used by
  [`get_peptide_library()`](https://polymerase3.github.io/phiperio/reference/get_peptide_library.md)
  to `combined_library_06.07.26.rds` (with matching SHA-256 checksum)
  from the `Polymerase3/phiper` repository.

## phiperio 0.5.0

- Added `sample_id_from_filenames` to
  [`convert_standard()`](https://polymerase3.github.io/phiperio/reference/convert_standard.md)
  to derive sample IDs from file stems when ingesting a directory of
  CSV/Parquet files; added tests.
- New vignettes: “Importing multiple files with phiperio” (batch
  ingest + filename-derived sample IDs), and “Importing legacy PhIP-Seq
  data (convert_legacy)” for compact cross-sectional/longitudinal
  examples; updated “Importing long tidy data” with clearer workflows.
- README/pkgdown refreshed: links to all vignettes, navigation updated,
  minimal section removed.
- Robustified example handling and filename conflicts for vignette
  builds.
- Version bumped to 0.5.0.

## phiperio 0.4.0

- Make examples self-contained and reliable: fix
  [`convert_standard()`](https://polymerase3.github.io/phiperio/reference/convert_standard.md)
  example to use a temp CSV, switch
  [`expand_data()`](https://polymerase3.github.io/phiperio/reference/expand_data.md)
  example to
  [`load_example_data()`](https://polymerase3.github.io/phiperio/reference/load_example_data.md),
  and remove examples for internal helpers.
- Remove all `\donttest{}` / `\dontrun{}` wrappers from examples in R
  and Rd files so they run during checks.
- Harden
  [`load_example_data()`](https://polymerase3.github.io/phiperio/reference/load_example_data.md)
  caching by rebuilding when a cached object’s DuckDB connection is no
  longer valid.
- Significantly improved coverage.

## phiperio 0.3.0

- Rename exported API to verb_noun naming (e.g., `create_data`,
  `convert_standard`, `convert_legacy`, `load_example_data`,
  `get_example_path`, `expand_data`) and align docs/tests.
- Rename internal helpers to `.ph_` prefix and add internal roxygen
  docs.
- Reorganize `R/utils.R` into themed sections with clearer helper
  descriptions.
- Centralize connection teardown via
  [`close.phip_data()`](https://polymerase3.github.io/phiperio/reference/close.phip_data.md)
  with GC finalizer and connection sync helpers.
- Persist peptide metadata cache in user cache dir and reuse cached
  downloads with SHA-256 validation.
- Improve peptide library preview columns in `print.phip_data()`.
- Update file naming under `R/` to a consistent convention.
- Adjust validation flow to reduce duplication around full-grid checks.
- Update DESCRIPTION metadata (title, authors, description,
  dependencies).

## phiperio 0.2.0

- Remove all comparisons/contrasts mechanics, validation, tests, and
  mock files.
- Add centralized connection teardown via
  [`close.phip_data()`](https://polymerase3.github.io/phiperio/reference/close.phip_data.md)
  and internal helpers; attach an auto-finalizer for GC cleanup.
- Reduce duplicate validation by consolidating full-grid checks in
  [`validate_phip_data()`](https://polymerase3.github.io/phiperio/reference/validate_phip_data.md)
  and adding optional validation toggles for expansion.
- Clean unused globals in `R/zzz.R` and remove unused utils helpers.
- Update tests and docs to reflect the new API and validation flow.

## phiperio 0.1.0

- Initial release with IO/convert functionality migrated from phiper.
