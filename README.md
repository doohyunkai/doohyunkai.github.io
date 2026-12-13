# doohyunkai.github.io

Personal portfolio of Doohyun Kim, hosted on GitHub Pages: https://doohyunkai.github.io

## Updating quail records

The Lab section of the Quail Life tab reads its tables from `quail-data.json`. To add data, edit that file only:

- New hatch: add an entry to `batches` (`hatch_date` as `YYYY-MM-DD`, use `null` for anything not known yet).
- New bird or a bird's outcome: add or edit an entry in `birds` (`outcome` is `"alive"` or `"died"`).
- Change `updated` to today's date.

The summary numbers and hatch rates are calculated on the page, so don't type them in.
