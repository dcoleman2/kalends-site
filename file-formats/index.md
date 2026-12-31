---
layout: default
title: File formats
description: The CSV files Kalends exports and imports, column by column.
---

# File formats

[Kalends Pro]({{ '/features/pro/' | relative_url }}) exports three kinds of CSV file, and
imports bills and payees. This page describes each one column by column.

- [Exporting](#exporting): [Payments](#payments) · [Bills](#bills) · [Payees](#payees)
- [Importing bills and payees](#importing-bills-and-payees)

## Exporting

- **Everything:** in **Settings → Data**, choose **Export as CSV** (**Export** on Mac), then
  **Payments**, **Bills** or **Payees**.
- **One month's or year's payments:** in **Reports**, choose the period, then use the
  **Export CSV** button.

### What all three have in common

- **Comma-separated, UTF-8,** with the column names in the first row. Numbers, Excel and
  Google Sheets open them directly.
- **Dates** are written `2026-12-27` (year-month-day), whatever your region settings.
- **Amounts** are plain numbers with a full stop and no currency symbol: `1450.00`.
- **Yes or no** is `TRUE` or `FALSE`.
- **Text with a comma, quote mark or line break** is wrapped in double quotes, with any quote
  marks doubled, as spreadsheets expect: `"Smith, Jones & Co."`.

### Payments

One row for each payment, oldest first. Skipped bills aren't included.

| Column | Contains |
|---|---|
| `Paid on` | The day it was paid |
| `Due` | The due date it was for |
| `Bill` | Bill name |
| `Payee` | Payee name, if there is one |
| `Tag` | Tag, if there is one |
| `Amount` | What was paid. Empty if the payment is still waiting for its amount |
| `Autopay` | `TRUE` if Kalends recorded it through Autopay |

```
Paid on,Due,Bill,Payee,Tag,Amount,Autopay
2026-12-01,2026-12-02,Internet,Cityline Fiber,Utilities,70.00,FALSE
2026-12-03,2026-12-04,Phone,Signal Mobile,Phone,85.00,TRUE
```

### Bills

One row for each bill, by name, including archived ones.

| Column | Contains |
|---|---|
| `Bill` | Bill name |
| `Payee` | Payee name, if there is one |
| `Amount` | The amount, or empty if it varies |
| `Amount type` | `Fixed` or `Varies` |
| `Repeats` | `Once`, `Weekly`, `Monthly`, `Quarterly`, `Every 6 months`, `Yearly`, or for example `Every 2 weeks` |
| `First due` | The date the schedule started from |
| `Next due` | The next unpaid date. Empty if the bill is archived or has nothing left to pay |
| `Autopay` | `TRUE` or `FALSE` |
| `Remind days before` | Days before the due date. Empty means the default in Settings |
| `Tag` | Tag, if there is one |
| `Notes` | The bill's notes |
| `Archived` | `TRUE` or `FALSE` |

### Payees

One row for each payee, by name.

| Column | Contains |
|---|---|
| `Payee` | Payee name |
| `Website` | Website address |
| `Phone` | Phone number |
| `Default tag` | The tag its new bills start with |
| `Notes` | The payee's notes |

## Importing bills and payees

In **Settings → Data**, choose **Import from CSV** (**Import…** on Mac) and pick a file.
Kalends shows what it will add, and what it will skip and why, before anything is saved.

**[Download a sample bills file](sample-bills.csv)** to start from.

- A file with a **`Bill`** column is imported as bills. Payees and tags it names are created
  if you don't have them.
- A file with a **`Payee`** column and no `Bill` column is imported as payees.
- **Payments can't be imported.**

Column names can be in any order and any capitalisation. Columns Kalends doesn't know are
ignored.

### Columns for bills

| Column | Required | Contains |
|---|---|---|
| `Bill` | Yes | Bill name |
| `Next due` | Yes | The next date to pay. `First due` works too, if there's no `Next due` column |
| `Payee` | No | Payee name |
| `Amount` | No | `70`, `70.05` or `$1,450.00`. If it's blank, the amount varies |
| `Amount type` | No | `Fixed` or `Varies`. A fixed bill needs an `Amount` |
| `Repeats` | No | As in the [Bills](#bills) export. If it's blank, monthly |
| `Autopay` | No | `TRUE` or `FALSE` (or `yes`/`no`, `y`/`n`, `1`/`0`). If it's blank, off |
| `Remind days before` | No | 0 to 30. If it's blank, the default in Settings |
| `Tag` | No | Tag name |
| `Notes` | No | Anything |
| `Archived` | No | `TRUE` for a bill that's ended |

```
Bill,Payee,Amount,Repeats,Next due,Autopay,Tag
Rent,Northgate Apartments,1450.00,Monthly,2027-02-01,FALSE,Housing
Phone,Signal Mobile,85.00,Monthly,2027-01-15,TRUE,Phone
Electric,Piedmont Power,,Monthly,2027-01-20,FALSE,Utilities
Car insurance,Harbor Mutual,612.00,Every 6 months,2027-03-10,FALSE,Insurance
```

**Dates** are safest as `2027-01-15`. If your spreadsheet changes them to something like
`1/15/2027`, Kalends reads the day and month in your region's order. Check the dates in the
preview.

**Due on the 31st?** If `Next due` falls in a shorter month, such as `2027-02-28`, the
imported bill stays on the 28th. Once you've paid that one, edit the bill and set **Next
due** to the 31st of the next month that has one.

### Columns for payees

`Payee` is required. `Website`, `Phone`, `Default tag` and `Notes` are optional.

### What happens to each row

| Preview says | Meaning |
|---|---|
| New | It will be added |
| Already there | You already have it, and it's left exactly as it is. A bill matches if it has the same name and payee; a payee, if it has the same name |
| Skipped | It won't be imported, with the row number and the reason, such as a date Kalends can't read or the same bill twice in the file |

Names are matched ignoring capitalisation. **An import only ever adds:** it never changes or
deletes anything, so importing the same file twice is harmless.

### Saving a CSV from a spreadsheet

- **Numbers:** File → Export To → CSV.
- **Excel:** File → Save As, then **CSV UTF-8** (plain **CSV** works too).
- **Google Sheets:** File → Download → Comma Separated Values.

If the import says it can't find a column, check that the first row holds the column names,
spelled as above.
