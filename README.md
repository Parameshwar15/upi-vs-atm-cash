# UPI vs ATM Cash

Is UPI replacing cash at ATMs? I wanted a plain answer to that question, so I pulled one year of monthly payment data and tested it.

The short answer: over the year, UPI grew and ATM withdrawals fell, which fits the idea that people are swapping small cash payments for UPI. But month to month the pattern is inconsistent, so I can't say UPI is causing the drop. The full write-up explains why.

## What I found

- UPI transactions per day rose about 20%, from 682 million in November 2025 to 822 million in October 2026.
- ATM cash withdrawals per day fell about 7%, from 147 lakh to 136 lakh over the same months.
- ATM withdrawal volume was lower than a year earlier in every month I checked, by 8.5% to 11%.
- The average ATM withdrawal rose, while the average UPI payment fell.
- The statistical tests are mixed. With twelve months of data, the evidence is strong for a long-run trend and weak for cause.

## The question

Has the growth of UPI been associated with a fall in cash withdrawn from ATMs, and how strong is that association?

## Data

- **UPI:** monthly transaction volume and value from NPCI releases, as reported by news outlets. These are secondary sources. Each month's link is in the report.
- **ATM withdrawals:** monthly figures from the RBI's Payment System Indicators. These are primary sources.

The sample covers November 2025 to October 2026 for ATM data. UPI data runs to November 2026, because RBI had not published November ATM figures at the time of writing.

## Method in brief

1. Converted all figures to per-day values, so 30- and 31-day months are comparable.
2. Compared each month with the same month a year earlier.
3. Calculated average payment size, dividing value by volume.
4. Tested the relationship using correlation on raw totals, on per-day figures, and after removing a straight-line trend from each series.

Correlation can show that two series move together, but not that one causes the other. Twelve monthly observations is a small sample, so the significance tests are weak.

## Limits

- One year of data covers one seasonal cycle.
- Income, card use and ATM fee changes are not included.
- Values are in nominal rupees, not adjusted for inflation.
- UPI figures come from news reports of NPCI releases, not NPCI's own tables.

## Download the report

[Download the full report (PDF)](https://github.com/user-attachments/files/36284132/Research.report.ATM.VS.CASH.pdf)

The report has the full data table, all charts, the method, and a source for every figure.

## Next steps

- Extend the series back to 2019 for a longer test.
- Check the trend result with a more flexible trend model.
- Add controls for income, calendar effects and card use.
- Compare before and after the May 2025 ATM charge change.

## Author

S.Parameshwar, Hyderabad, India. Finance and accounting background; this project is independent research.[Research report ATM VS CASH.pdf](https://github.com/user-attachments/files/36284132/Research.report.ATM.VS.CASH.pdf)
