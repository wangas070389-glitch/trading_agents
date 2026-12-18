# Ledger-first NAV Reconciliation

Audit-only: no portfolio JSON was changed. `Cash delta` is the sum recorded by each ledger; position differences must be resolved before using a ledger as authoritative.

| Strategy | Ledger rows | Ledger positions | Portfolio positions | Position status | Cash delta |
| :--- | ---: | ---: | ---: | :--- | ---: |
| S2 1d MACD Systematic | 554 | 7 | 7 | VERIFIED | 28,195.91 MXN |
| ↳ cash/evidence |  |  |  | ; cash discrepancy -0.03 |  |
| ↳ notes |  |  |  | Line 300: FILLED row carries an 'execution failed' note (META BUY); counted as executed; Line 438: FILLED row carries an 'execution failed' note (META SELL); counted as executed |  |
| S4 US DCF Value-Growth | 9 | 1 | 0 | MISMATCH | -18,461.24 USD |
| ↳ difference |  |  |  | AVGO: ledger 65, portfolio 0 |  |
| ↳ cash/evidence |  |  |  | Line 14: funding sign contradicts action; cash discrepancy 27459.96 |  |
| S8 Dividend Quality | 494 | 4 | 4 | VERIFIED | -152,146.21 MXN |
| S12 VTTL Trend+Vol | 472 | 1 | 0 | VERIFIED | 259.70 MXN |
| ↳ cash/evidence |  |  |  | ; cash discrepancy -0.1 |  |
| S14 HEDGE Aggregator | 943 | 1 | 1 | VERIFIED | -83,764.42 MXN |
| ↳ notes |  |  |  | Currency-specific balances: cash is split MXN/USD and is not single-currency verified |  |
| S15 TRACK Tracker | 943 | 1 | 1 | VERIFIED | -83,771.91 MXN |
| ↳ notes |  |  |  | Currency-specific balances: cash is split MXN/USD and is not single-currency verified |  |
