# Common Conventions

This document describes conventions shared across datasets in this repository.

## Time
- `timestamp`: Unix timestamp in seconds.
- `timestamp_iso`: ISO-8601 formatted time string (when provided).

## Column naming
- Documentation and schemas prefer `snake_case`.
- Raw CSV files may preserve the original exporter naming. If so, the dataset schema documents
  the canonical names and intended meanings.

## Missing values
- Missing values and special codes (e.g., -1) are documented per dataset in
  `datasets/<dataset-id>/schema/data_dictionary.md`.

## Units
- Units are documented per column in each dataset dictionary.
- If an exporter’s unit is ambiguous (e.g., TBS could be bits or bytes), the dataset
  dictionary explicitly notes the ambiguity and the assumed unit (if known).

## Data integrity
- Datasets may include gaps due to logging interruptions; users should handle missing seconds.
