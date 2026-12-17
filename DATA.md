# Recorded inputs

`observations.json` projects the six counts used by the original pooling step for the primary benchmark backend of each of 14 cohorts. It retains the cohort partition but drops the cohort keys and sorts by the numeric row. It has no service names, case IDs, operation names, requests, credentials, traces, state snapshots, model outputs, attack sequences, or executable workflows. It does not encode which backend produced any individual row.

The counts are sequential cases, executed cases, refused cases, exact restorations, attempted interruption points, and recovered interruption points. They are per-cohort tallies, not per-case scores. The original inclusion criteria and measured counts were preserved. Each cohort satisfies `executed + refused = cases`; exact restorations cannot exceed executions and recoveries cannot exceed attempted interruption points.

`reference.json` contains the corresponding six values from the separate frozen claim ledger. The producer receives only the observation bytes. The reader decodes and compares the reference after computation. The source manifest pins both files independently.

All inputs for this recorded pooling are included. The full experiment is out of scope: replay has no path to the omitted original sources, emulators, audit data, or live cloud systems. Results should not be used to infer API behavior outside the recorded benchmark.
