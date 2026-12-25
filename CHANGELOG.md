# Changelog

## 0.1.1

Fixes found by testing 0.1.0 on independent data.

- **Sensitive data in the wrong column is now reported as sensitive.** SSNs, card numbers and IBANs are found in any column where they don't fit the column's type (an SSN typed into a name field), not only in free-text columns, and are reported once as high-severity personal data instead of as out-of-place values. Well-known fake SSNs such as 123-45-6789 stay reported as placeholders.
- **Status columns are no longer mistaken for state codes.** A column of "ok"/"OK" values was typed as state codes (Oklahoma), which hid identifiers in it from the sensitive-data check. State codes now need at least three distinct codes.
- **New check `scattered_gaps`** (low): a few empty values in a column that is otherwise at least 95% filled. These were not reported before because they are far below the missing-rate threshold.
- **No more "lost leading zeros" on counter IDs.** Columns such as `txn_id` or `order_no` holding 0, 1, ... 999999 were flagged at high severity. Without leading zeros visible in the data, only names that mean a fixed-width code (zip, postal, account, routing, sku, ssn, code...) are checked now.

## 0.1.0

First release.

- **35 rule-free checks in 7 categories**: missing and disguised values, format and encoding damage, values that don't belong, duplicates and conflicts, relationships between columns, plausibility and possible fabrication, and sensitive data in the wrong place.
- **Semantic type inference** for emails, dates, ZIP codes, phone numbers, amounts, percentages, names, IDs, UUIDs, IBANs, card numbers, URLs, IP addresses and state codes, using both values and column names.
- **Streaming two-pass scanner** with constant memory: HyperLogLog, reservoir sampling, Space-Saving top-k, Bloom filters and MinHash/LSH for near-duplicates.
- **Discovered relationships**: total formulas (`total = subtotal + tax - discount`), date pairs that must be in order, age vs date of birth, and foreign keys across tables with `check_foreign_key()`.
- **Sources**: CSV/TSV (delimiter sniffed), JSON Lines, Parquet (`pyarrow`), pandas and polars DataFrames, lists of dicts.
- **Reports**: self-contained HTML with a quality score, column profiles and a missing-value heatmap; JSON; Markdown; and a CSV fix list with suggested corrections. SSN- and card-shaped values are always masked.
- **CLI**: `grimescan scan`, `fk`, `checks` and `demo`, with `--fail-under` and `--fail-on` for CI quality gates.
- **Demo dataset** with 25 kinds of planted problems, all detected.
