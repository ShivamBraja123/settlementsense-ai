# Architecture

```text
             Synthetic Gateway CSV + Bank CSV
                         |
                         v
                 [Normalization]
                         |
                         v
                [Reconciliation]
                 /              \
          exact/fuzzy          unmatched
             match                 |
                |                  v
                |           [AI Exception Scorer]
                |                  |
                v                  v
          matched ledger      reason + confidence
                \                  /
                 \                /
                  v              v
                    [Controller]
                         |
              bounded next action
                         |
                    [Audit Trail]
                         |
                    Dashboard UI
```

## Control design
1. Never auto-close low-confidence exceptions.
2. Every exception contains evidence, confidence and a bounded action.
3. The batch is closed only after exceptions are reviewed.
4. Metrics are reported on the full 60-record synthetic batch.
