# Decision records

Each file records the current decision on one topic, in the format [decision-records.md](decision-records.md) sets out.
Records with `scope: estate` bind every repository on the estate; other repositories link to them and keep no copy.
To add one, copy [_template.md](_template.md) to `<topic>.md` and add a row below.
This index is kept by hand until Hedgewitch generates it ([vixygrey/hedgewitch#58](https://github.com/vixygrey/hedgewitch/issues/58)).

| Topic | Decision | Scope | Status |
| :--- | :--- | :--- | :--- |
| [decision-records](decision-records.md) | Decisions are recorded in one rewritable file per topic, above a threshold | estate | Accepted |
| [requirement-areas](requirement-areas.md) | Requirements live in optional files per area, each anchored to tests or not | estate | Accepted |

## Former numbers

Records first written in Quickening as numbered ADRs, and the topic each now lives in.
Each link is the record's last text in Quickening.

| Former record | Topic |
| :--- | :--- |
| Quickening [ADR-0001](https://github.com/vixygrey/quickening/blob/97f7f0d3c5fc98cc52d815c4bd036f107e98af78/docs/decisions/0001-record-decisions.md) | [decision-records](decision-records.md) |
