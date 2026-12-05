# Ensure an existence flag (all ones) on `data_long`

Appends/overwrites a column (default: "exist") filled with 1L on the
lazy `data_long` table. Preserves laziness; no collection is forced.

## Usage

``` r
add_exist(phip_data, exist_col = "exist", overwrite = FALSE)
```

## Arguments

- phip_data:

  A \<phip_data\> object.

- exist_col:

  Name of the existence column to append/overwrite.

- overwrite:

  If FALSE and the column exists, abort with a phiperio-style error.

## Value

Modified \<phip_data\> with updated `data_long`.

## Examples

``` r
pd <- load_example_data()
#> duckdb keeps downloaded extensions and secrets in a temporary directory:
#> ℹ /tmp/RtmpRjamtH/duckdb
#> This is removed when the R session ends.
#> • Extensions are re-downloaded each session.
#> • Secrets are lost.
#> ℹ Run duckdb(shared_home = TRUE) (or create ~/.duckdb) to keep them (suitable for most users).
#> ℹ Run duckdb(shared_home = FALSE) to accept the temporary directory (and silence this message).
#> ℹ See ?duckdb_storage for details and alternatives.
#> [11:49:38] INFO  Constructing <phip_data> object
#>                  -> create_data()
#> [11:49:38] INFO  Fetching peptide metadata library via get_peptide_library()
#>                    - libraries: combined
#> [11:49:38] INFO  Retrieving peptide metadata into DuckDB cache
#>                  -> get_peptide_library(library = combined, force_refresh =
#>                     FALSE)
#> duckdb keeps downloaded extensions and secrets in a temporary directory:
#> ℹ /tmp/RtmpRjamtH/duckdb
#> This is removed when the R session ends.
#> • Extensions are re-downloaded each session.
#> • Secrets are lost.
#> ℹ Run duckdb(shared_home = TRUE) (or create ~/.duckdb) to keep them (suitable for most users).
#> ℹ Run duckdb(shared_home = FALSE) to accept the temporary directory (and silence this message).
#> ℹ See ?duckdb_storage for details and alternatives.
#> [11:49:38] INFO  Opened DuckDB connection
#>                    - cache dir:
#>                      /home/runner/.cache/R/phiperio/peptide_meta/phip_cache.duckdb
#>                    - tables: peptide_meta_combined
#> [11:49:38] INFO  Starting download
#>                    - dest:
#>                      /home/runner/.cache/R/phiperio/peptide_meta/combined_library_16.07.26.rds
#> [11:49:38] OK    Download succeeded (method = <getOption()>)
#> [11:49:39] OK    Checksum verified (SHA-256 match)
#> [11:49:43] OK    Download complete and loaded into R
#> [11:49:48] INFO  Importing sanitized metadata into DuckDB cache...
#> [11:49:50] OK    peptide_meta_combined table created in DuckDB cache
#> [11:49:50] OK    Retrieving peptide metadata into DuckDB cache - done
#>                  -> elapsed: 12.312s
#> [11:49:50] OK    Peptide metadata acquired
#> [11:49:50] INFO  Validating <phip_data>
#>                  -> validate_phip_data()
#> [11:49:50] INFO  Checking structural requirements (shape & mandatory columns)
#> [11:49:50] INFO  Checking outcome family availability (exist / fold_change /
#>                  raw_counts)
#> [11:49:50] INFO  Checking collisions with reserved names
#>                    - subject_id, sample_id, timepoint, peptide_id, exist,
#>                      fold_change, counts_input, counts_hit
#> [11:49:50] INFO  Ensuring all columns are atomic (no list-cols)
#> [11:49:50] INFO  Checking key uniqueness
#> [11:49:50] INFO  Validating value ranges & types for outcomes
#> Warning: Missing values are always removed in SQL aggregation functions.
#> Use `na.rm = TRUE` to silence this warning
#> This warning is displayed once every 8 hours.
#> [11:49:50] INFO  Assessing sparsity (NA/zero prevalence vs threshold)
#>                    - warn threshold: 50%
#> [11:49:50] INFO  Checking peptide_id coverage against peptide_library
#> [11:49:50] INFO  Checking full grid completeness (peptide * sample)
#> [11:49:50] INFO  Counts table is not a full peptide * sample grid
#>                    - observed rows: 80000
#>                    - expected rows: 156000
#> Warning: [11:49:50] WARN  Grid remains incomplete (auto_expand = FALSE).
#>                  -> grid completeness
#>                    - observed rows: 80000
#>                    - expected rows: 156000.
#> [11:49:50] OK    Validating <phip_data> - done
#>                  -> elapsed: 0.41s
#> [11:49:50] OK    Constructing <phip_data> object - done
#>                  -> elapsed: 12.762s
pd <- add_exist(pd, overwrite = TRUE) # overwrites if present
#> [11:49:50] INFO  Ensuring existence flag on data_long
#>                  -> column: 'exist'; overwrite: TRUE
#> Warning: [11:49:50] WARN  Overwriting existing existence flag.
#>                  -> adding existence indicator
#>                    - column: "exist".
#> [11:49:50] OK    Ensuring existence flag on data_long - done
#>                  -> elapsed: 0.008s
```
