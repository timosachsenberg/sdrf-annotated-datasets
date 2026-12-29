# PXD055704 — BLOCKED

The draft SDRF, evidence manifest and provenance record are kept here until the blockers are resolved.
The structured form is `blockers` in `PXD055704.evidence.json`.

- `replicates-unknown`: No public source says whether the 66 Plasma_*mMNaCl runs (22 salt steps, Rep1-3) come from one stepwise extraction of one plasma pool, or what Rep1-3 repeat (injections, preparations or plasma samples). RAW creation times place Rep1, Rep2 and Rep3 of the salt series in separate periods between February and April 2022, so they are not back-to-back injections. Unblock: A run-to-sample table naming the plasma source, extraction and replicate of each run.
- `no-sample-map`: It is also not stated whether StMikes_NHP_Sample1-4 and StMikes_NHP1-5 are the same specimens, or how they relate to the other plasma runs. The paper says the ion-trap plasma came from the Luxembourg Institute of Health biobank, while the single-fraction raw headers name StMikes_NHP samples. Unblock: The same run-to-sample table.
