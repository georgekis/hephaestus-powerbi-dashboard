<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/logo_dark.png">
    <img src="images/logo_light.png" alt="Hephaestus Engineering Analytics" width="320">
  </picture>
</p>

# Hephaestus – Engineering Office Billing Dashboard (Power BI)

A Power BI report for a small civil-engineering office. It tracks what was billed, what was collected, and who still owes money. The source is an MS Access application I built and maintain for the office.

> **Data:** The screenshots use anonymised demo data. Client, project, referrer and engineer names are replaced with codes, contact details are removed, and amounts are scaled.

![Overview](images/01_overview.png)

## Business questions
- How much was billed for the projects started in a given year, and how much of it has been collected? (cohort view)
- How much cash came in during each month or year? (cash view)
- Which clients and projects have open balances, and which clients have paid in advance?
- Which referrers bring the most work, and how is the work split between engineers and task categories?

## Report pages
| Receivables | Projects | Referrers & Engineers |
|---|---|---|
| ![Receivables](images/02_debts.png) | ![Projects](images/03_projects.png) | ![Referrers & Engineers](images/04_engineers.png) |

1. **Overview:** KPIs; billed vs collected by project start year; monthly cash received; billing by task category.
2. **Receivables:** open balances by client and project, and advance payments.
3. **Projects:** per-project financials, filterable by status and year.
4. **Referrers & Engineers:** where the work comes from and who delivers it.

## Data model
![Data model](images/05_Model_View.png)

Star schema with single-direction, one-to-many relationships:

`Customer`, `Referrer` → `Project` → `Task`, `Payment`; `Employee`, `Category` → `Task`; `Date` → `Project[StartDate]`

- **Task** holds what was billed: net amount, VAT, the 20% withholding tax, and the payable amount.
- **Payment** holds what was actually received.
- **Date** is a DAX calendar table, marked as the date table. Auto date/time is off.
- `Payment[PaymentDate]` deliberately has **no relationship** to `Date`. Cash received in a period is computed with `TREATAS`, so the model keeps a single filter path from `Date` to `Payment`.

## Power Query
- Columns reduced to what the report uses. Dates set to Date and amounts to Fixed Decimal.
- Text cleaned with Trim and Clean, and project status values translated to Greek.
- Projects with no referrer are mapped to an explicit "Χωρίς σύσταση" (no referrer) member instead of showing as blank.

## Key DAX
![Measures](images/06_Measures.png)

```DAX
Χρεώσεις   = SUM ( Task[tblTaskTotalAfterTax] )          -- billed (payable)
Εισπράξεις = SUM ( Payment[tblPaymentValue] )            -- collected
Υπόλοιπο   = [Χρεώσεις] - [Εισπράξεις]

-- Balances netted per customer, then split into receivables and advances
Οφειλές      = SUMX ( VALUES ( Customer[tblCustomerID] ), MAX ( 0,  [Υπόλοιπο] ) )
Προκαταβολές = SUMX ( VALUES ( Customer[tblCustomerID] ), MAX ( 0, -[Υπόλοιπο] ) )

-- Cash view: payments by payment date, not by project start date
Εισπράξεις έτους =
CALCULATE ( [Εισπράξεις], REMOVEFILTERS ( 'Date' ),
            TREATAS ( VALUES ( 'Date'[Date] ), Payment[tblPaymentDate] ) )
```

![Εισπράξεις έτους measure](images/07_Year_Income.png)

## Design
A custom theme and page backgrounds (navigation rail, panels, logo) designed as images, with transparent visuals laid on top and button-based page navigation.

## Tools
MS Access (source system), Power BI Desktop, Power Query, DAX.
