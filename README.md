# US paycheck tax data (2027)

Machine-readable federal and state payroll tax data for all 50 US states and Washington, DC: income tax
withholding brackets, standard deductions, personal exemptions, Social Security and Medicare rates, state
payroll contributions, and a ranking of take-home pay by state.

This is the data behind the free calculators at **[Paycheck50](https://paycheck50.com)**. It is published so that
anyone can check the numbers, reuse them, or report a mistake.

- Every figure comes from an official source (IRS, state revenue departments, state statutes), and each
  file lists the source documents it was taken from.
- 42 jurisdictions tax wages; 9 do not.
- 32 of the 42 already have 2027 rates (published or enacted). For the other 10, the 2027
  income tax figures were not published or not yet confirmed when this was last updated, so their latest file year is 2026;
  see `rates_year` in `data/states-summary.csv`.

## Files

| File | What it holds |
|---|---|
| `data/federal.json` | Federal data by year: Publication 15-T percentage-method tables, standard deduction, income tax brackets, Social Security wage base and rate, Medicare and Additional Medicare, 401(k) limits, W-4 step 3 credits, supplemental wage rate, sources. |
| `data/states/XX.json` | One file per state and DC (two-letter code). By year: brackets for single, married and head of household, standard deduction, personal exemption, treatment of federal tax, sources. Also state payroll contributions (disability, paid leave and similar), a note on local taxes, and remarks. |
| `data/states-summary.csv` | One row per state: whether wages are taxed, the year and status of the rates, number of brackets, top rate, first source, link to the calculator. |
| `data/take-home-pay-by-state-2027.csv` | Ranking of all states by take-home pay on a $75,000 salary (single filer, standard deduction, no pre-tax deductions, no local taxes), with take-home at $50,000, $100,000 and $150,000. |
| `data/overtime-deduction.json` | Rules of the federal deduction for qualified overtime pay (2025–2028) with IRS sources. |
| `checks/federal-checks.json`, `checks/state-checks.json` | Worked examples used to test the calculators: a taxable income, the expected tax, and where the expected value comes from (official tax tables or the schedule itself). |

## Reading the bracket tables

Each bracket row is `{ "over": 17000, "base": 720, "rate": 0.0575 }`: for income above `over`, the tax is
`base` plus `rate` times the amount above `over`. Amounts are annual US dollars; rates are fractions
(0.0575 = 5.75%).

The `status` of a state year is one of:

- `official`: taken from the state's published withholding tables or instructions for that year;
- `enacted`: set by a law already passed, but the state's 2027 tables were not yet published;
- `provisional`: the state had not published the figure; the note in the file says what was used instead.

## Limits

- These are withholding and bracket figures for wage income. They are not a full model of a tax return.
- Local income taxes (cities, counties, school districts) are described in notes only and are not in the numbers.
- State withholding on bonuses is an estimate in the calculators and is not part of this data.
- The data is an estimate for planning and is not tax advice. Check the linked official source before relying on a figure.

## Updates

The data is reviewed on the 1st and 15th of each month against the IRS and state sources, and this repository
is updated together with the site. Found a mistake or a newer table? Please open an issue with a link to the
official source.

## License

Data and text: [CC BY 4.0](LICENSE). You may use, share and adapt it, including commercially, with credit:
"Source: Paycheck50, https://paycheck50.com".
