# Credit account delinquency dataset

The workbook contains 500 data rows and 19 columns covering payment history, account tenure, credit use and borrower characteristics. It provides source data for a delinquency analysis.

[Excel dataset](Delinquency_prediction_dataset.xlsx)

## Suggested first checks

- Check that each `Customer_ID` is unique and review missing income and loan balances.
- Count the values in `Delinquent_Account` before comparing groups.
- Compare the share of delinquent accounts across credit utilisation bands and missed payment counts.

For a prediction exercise, establish when each payment was recorded relative to the target date. Including later payments would give the model information unavailable at prediction time. This repository contains the workbook only.
