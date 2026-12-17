# Rollback Outcome Replay

Recompute six pooled counts for the guarded reference design from recorded cohort-level benchmark tallies. Nothing here runs a rollback, contacts a cloud service, starts an emulator, or executes a generated workflow.

## Run from a clean extraction

Use Linux and CPython 3.12. No third-party packages or downloads are required. Extract the reader into a clean directory with no Git metadata. Set `READER_PIN` to the SHA-256 of `TREE.json` from a trusted copy of the reviewed source (not a digest supplied by an untrusted download). Then run this from the reader root:

```sh
python3.12 -I -B replay.py verify --manifest-sha256 "$READER_PIN"
python3.12 -I -B replay.py replay --manifest-sha256 "$READER_PIN"
PYTHONNOUSERSITE=1 python3.12 -B -m unittest -v test_replay
python3.12 -I -B replay.py verify --manifest-sha256 "$READER_PIN"
```

The replay prints JSON only after pooling the recorded counts and matching the frozen comparison. A nonzero exit means the reader, inputs, or result could not be verified. A count change can fail the comparison even if the inventory is re-pinned. No files are written; use fresh scratch if your checkout includes extra files. Run the reader only from a trusted revision.

## What the counts mean

- **268 exact restorations across 286 sequential cases.** The other 18 cases were refused; the 268 executed cases all restored exactly.
- **642 recoveries across 642 attempted interruption points.** These are repeated attempts at interruption points under the recorded same-object replay setup, not 642 independent benchmark cases. Do not combine this denominator with the 286 sequential cases.

This package only verifies pooling of the recorded outcomes. It does not re-score a case, verify whether real cloud APIs enforce preconditions, or reproduce the corpus audit, concurrent-writer, deep-case, synthesis, baseline, or formal-verification results. See [DATA.md](DATA.md) for the data boundary and [NOTICE.md](NOTICE.md) for release status.

## License

The reader code uses the MIT license in [LICENSE](LICENSE).
