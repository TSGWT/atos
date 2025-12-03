# Sample Catalog CSV

This CSV captures the product rows shared in the latest request so they can be downloaded or imported without additional formatting work. It mirrors the original column order and leaves unused fields blank to keep column alignment intact.

- **File**: `docs/catalog_sample.csv`
- **Columns**: catalog title, SKU, handle, up to three option name/value pairs, pricing (fixed price and compare-at), publication flag, ordering constraints, and up to ten quantity/price breaks.
- **Blank cells**: fields that were unspecified remain empty so downstream tools can decide how to treat missing values.

If you need to tweak any of the values (for example, to adjust quantity break pricing), edit `docs/catalog_sample.csv` directly and keep the header unchanged so columns continue to line up for spreadsheet or import tooling.
