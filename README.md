# Bank Reconciliation System (Excel)

Automatic bank reconciliation in Excel — match the bank statement against the
general ledger without checking every transaction by hand.

Inspired by the LinkedIn post
[نظام التسوية البنكية والمطابقة التلقائية في Excel](https://www.linkedin.com/posts/youssef-elkes-ebram-mba-fmva-90a16a358_%D9%86%D8%B8%D8%A7%D9%85-%D8%A7%D9%84%D8%AA%D8%B3%D9%88%D9%8A%D8%A9-%D8%A7%D9%84%D8%A8%D9%86%D9%83%D9%8A%D8%A9-%D9%88%D8%A7%D9%84%D9%85%D8%B7%D8%A7%D8%A8%D9%82%D8%A9-%D8%A7%D9%84%D8%AA%D9%84%D9%82%D8%A7%D8%A6%D9%8A%D8%A9-ugcPost-7536738144096894977-8MiA/)
by Youssef Elkes Ebram, MBA, FMVA.

## What it does

Paste the bank statement and the ledger movements, and the system matches them
on three levels:

| Level | Rule |
| --- | --- |
| **Exact** | Same reference, same amount, same direction |
| **Strong** | Same amount, date within the tolerance window (default 3 days) |
| **Possible** | Same amount only — needs your decision (type `Confirm` in the *Your decision* column) |

Every unmatched transaction shows the **reason** next to it:

- `Possible duplicate` — same reference and amount posted twice
- `Amount difference` — same reference, different amount
- `Date difference > 3 days` — same amount, date outside the window
- `Bank fee - not in books` / `Interest - not in books` — bank items missing from the ledger
- `Deposit in transit` / `Outstanding check` — ledger items missing from the statement

## Outputs

- **Reconciliation** sheet — bank balance vs. book balance with all reconciling
  items, ending in a zero difference.
- **Dashboard** — match rates (Exact / Strong / Possible / Confirmed /
  Unmatched) and a live list of unmatched items (variance analysis).

## Sheets

| Sheet | Purpose |
| --- | --- |
| `Guide` | Full user guide (in Arabic) |
| `Bank` | Paste the bank statement here |
| `Books` | Paste the general-ledger movements here |
| `Reconciliation` | Bank reconciliation statement |
| `Dashboard` | Match rates and unmatched items |
| `Settings` | Tolerance window (days), opening balances, statement date |

## How to use

1. Paste the bank statement into `Bank`: Date, Reference, Description,
   Amount. Money **in** is positive (+), money **out** is negative (−).
2. Paste the ledger movements into `Books` with the same columns.
3. Read the *Match level* and *Reason* columns.
4. For **Possible** matches, decide yourself: if the match is correct, type
   `Confirm` in the *Your decision* column; otherwise leave it unmatched.
5. Check the `Reconciliation` sheet (difference must be zero) and the
   `Dashboard`.

To add rows, copy a whole row — including the hidden helper columns (J:N),
which hold the matching formulas — and paste it below.

If the bank statement is a PDF, convert it to a table first with Power Query
(`Data > Get Data > From File > From PDF`), then paste the table into `Bank`.

## Sample data

The workbook ships with December 2026 sample data (EGP, opening balance
50,000 on both sides) that demonstrates every case once: 9 exact matches,
1 strong, 1 possible, a deposit in transit (6,000), an outstanding check
(2,500), bank charges (150), interest earned (320), a duplicate posting
(3,600) and an amount difference (450). The reconciliation ties to exactly
zero: adjusted bank balance 73,820 = adjusted book balance 73,820.

## Notes

- References must be unique per transaction. If the same reference and amount
  appear twice, the system flags the extra one as a possible duplicate.
- Dates must be real Excel dates, amounts real numbers with a sign.
- The unmatched-item lists on the Dashboard use the `FILTER` function, which
  needs a modern Excel (Microsoft 365 / Excel 2021) or Google Sheets.

## File

- `bank-reconciliation-system.xlsx` — the workbook (open it in Excel or
  Google Sheets).
