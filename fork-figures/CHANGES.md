# Changes in this fork

One commit on branch [`blsample-support-length`](https://github.com/kyledent/ispyb-database/tree/blsample-support-length),
on top of upstream `main`: **Widen BLSample.support to 255 characters**.

## The update script

`schemas/ispyb/updates/2026_11_30_BLSample_support_length.sql`, made with
`bin/add_schema_status_stmts.sh` as `CONTRIBUTING.md` describes:

```sql
ALTER TABLE BLSample MODIFY support varchar(255) DEFAULT NULL
    COMMENT 'Sample support material, e.g. grid material, foil, mesh and hole size';
```

## Why this column

`BLSample.support` is documented as "Sample support material", which is what a grid
description is. No stored procedure or function in `schemas/ispyb/` uses it. The source of
SCAUP, PATo, Murfey and cryoem-services does not refer to it, and a code search of SynchWeb
found no use of it either. Widening a `varchar` keeps every existing value and needs no data
migration.

Separate columns for material, foil, mesh and hole size would be easier to query, but would add
four columns for one technique.

## Tested

`build.sh` on MariaDB 10.6, as `.github/workflows/build.yml` runs it, builds the database and
applies the update. It was the only pending update; the column comes out as `varchar(255)`
with the new comment, and the update's `SchemaStatus` row reads `DONE`.

## Before merging

`CONTRIBUTING.md` asks for table changes to be agreed in the ISPyB collaboration first, through
an issue on [ispyb/ispyb-database-modeling](https://github.com/ispyb/ispyb-database-modeling).
That discussion has not started.

The order in which this change, Expeye and SCAUP must be deployed is in
[SCHEME.md](SCHEME.md#order-of-deployment).
