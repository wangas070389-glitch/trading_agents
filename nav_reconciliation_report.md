# Ledger-first NAV Reconciliation

Audit-only: no portfolio JSON was changed. `Cash delta` is the sum recorded by each ledger; position differences must be resolved before using a ledger as authoritative.

| Strategy | Ledger rows | Ledger positions | Portfolio positions | Position status | Cash delta |
| :--- | ---: | ---: | ---: | :--- | ---: |
| S2 1d MACD Systematic | 570 | 7 | 7 | VERIFIED | 28,310.32 MXN |
| ↳ cash/evidence |  |  |  | ; cash discrepancy -0.04 |  |
| ↳ notes |  |  |  | Line 300: FILLED row carries an 'execution failed' note (META BUY); counted as executed; Line 438: FILLED row carries an 'execution failed' note (META SELL); counted as executed |  |
| S4 US DCF Value-Growth | 9 | 1 | 0 | MISMATCH | -18,461.24 USD |
| ↳ difference |  |  |  | AVGO: ledger 65, portfolio 0 |  |
| ↳ cash/evidence |  |  |  | Line 14: funding sign contradicts action; cash discrepancy 27459.96 |  |
| S8 Dividend Quality | 510 | 4 | 4 | VERIFIED | -152,032.60 MXN |
| S12 VTTL Trend+Vol | 488 | 1 | 0 | VERIFIED | 728.28 MXN |
| ↳ cash/evidence |  |  |  | ; cash discrepancy -0.12 |  |
| S14 HEDGE Aggregator | 981 | 1 | 1 | VERIFIED | -79,423.43 MXN |
| ↳ notes |  |  |  | Currency-specific balances: cash is split MXN/USD and is not single-currency verified |  |
| S15 TRACK Tracker | 981 | 1 | 1 | VERIFIED | -79,417.94 MXN |
| ↳ notes |  |  |  | Currency-specific balances: cash is split MXN/USD and is not single-currency verified |  |
