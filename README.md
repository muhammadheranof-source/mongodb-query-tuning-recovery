# MongoDB Query Tuning & Recovery

**Status: in progress.** This first release documents the experiment. The implementation, benchmark measurements and restore report are planned for the next session.

## Operational question

How much work does MongoDB do to retrieve a customer's invoice lines for a date range, and can the same result be reproduced after restoring a backup into a fresh database?

## Data and environment

Use [Online Retail II](https://archive.ics.uci.edu/dataset/502/online+retail+ii), a real retail transaction dataset by Daqing Chen, distributed by UCI under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Download the original workbook from UCI. Keep raw data and database dumps locally.

The planned setup uses MongoDB Community Server in a local Linux container, Python with PyMongo for loading and verification, and MongoDB Database Tools for backup and restore. Record the dataset checksum, MongoDB version, tool versions and machine resources with the results.

## Experiment 1: customer invoice lookup

1. Import one document per source line. Assign a stable ID from the workbook sheet and row number. Preserve cancellations, decimal prices and signed quantities. Track missing customer IDs separately.
2. Select a customer and a fixed date range with matching records. Query by customer ID and invoice date using an inclusive start and exclusive end, sorted by invoice date. Save the parameters.
3. Capture the winning plan and execution statistics before and after creating the compound index `{customer_id: 1, invoice_date: -1}`. Record returned rows, documents examined and keys examined. Compare repeated warm-run timings under identical conditions.
4. Verify that both runs return the same document IDs. Separate changes in scan work from changes in elapsed time.

## Experiment 2: backup and recovery

1. Pause writes on the local test dataset. Capture document counts, signed transaction totals and a checksum over the sorted IDs and values of the benchmark result.
2. Create a dump with `mongodump`. Use `mongorestore` to restore it into a separate, empty database and measure elapsed time.
3. Compare the counts, totals, query checksum and index definitions. Record the restore duration, backup size and any mismatches.

## Planned deliverables

- A reproducible local environment and import command.
- A script to run the same query before and after indexing.
- A backup and restore command with automated checks.
- A short results table with observed measurements and the trade-off between scan work and index storage.
