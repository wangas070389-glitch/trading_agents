# Ledger-first NAV Reconciliation

Audit-only: no portfolio JSON was changed. `Cash delta` is the sum recorded by each ledger; position differences must be resolved before using a ledger as authoritative.

| Strategy | Ledger rows | Ledger positions | Portfolio positions | Position status | Cash delta |
| :--- | ---: | ---: | ---: | :--- | ---: |
| S2 1d MACD Systematic | 572 | 7 | 7 | VERIFIED | 28,319.24 MXN |
| ↳ cash/evidence |  |  |  | ; cash discrepancy -0.04 |  |
| ↳ notes |  |  |  | Line 300: FILLED row carries an 'execution failed' note (META BUY); counted as executed; Line 438: FILLED row carries an 'execution failed' note (META SELL); counted as executed |  |
| S4 US DCF Value-Growth | 10 | 1 | 0 | MISMATCH | -19,461.24 USD |
| ↳ difference |  |  |  | AVGO: ledger 65, portfolio 0 |  |
| ↳ cash/evidence |  |  |  | Line 14: funding sign contradicts action; Line 15: funding sign contradicts action; cash discrepancy 29459.96 |  |
| S8 Dividend Quality | 513 | 4 | 4 | VERIFIED | -150,023.38 MXN |
| S12 VTTL Trend+Vol | 491 | 1 | 0 | VERIFIED | 2,764.81 MXN |
| ↳ cash/evidence |  |  |  | ; cash discrepancy -0.12 |  |
| S14 HEDGE Aggregator | 986 | 1 | 1 | VERIFIED | -77,390.11 MXN |
| ↳ notes |  |  |  | Currency-specific balances: cash is split MXN/USD and is not single-currency verified |  |
| S15 TRACK Tracker | 986 | 1 | 1 | VERIFIED | -77,384.60 MXN |
| ↳ notes |  |  |  | Currency-specific balances: cash is split MXN/USD and is not single-currency verified |  |
