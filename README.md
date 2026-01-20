# Credit Control Risk Scoring: Exposure, Momentum, and ML

This project builds an explainable credit-control and risk-scoring framework from monthly account cash-flow data. It starts with transparent, rule-based exposure analysis and extends it into a binary classification machine-learning model that predicts which accounts are likely to require order stoppage in the near future.

The focus is on **practical decision-making**: when to continue taking orders, when to monitor closely, and when to stop.

---

## Problem Context

Given monthly credit (`cr`) and debit (`dr`) totals per account, the business problem is:

> *Which customers are likely to exceed acceptable exposure limits, and how early can we detect that risk?*

This repository addresses that question in two stages:
1. A **non-ML baseline** using exposure and rolling cash-flow signals
2. An **ML extension** that predicts STOP-risk ahead of time

---

## Data Assumptions

Input data is expected at a **monthly account level**, with columns:

acno, name, date (MM/DD/YY), cr, dr, Difference

## Machine Learning

The ML component reframes the problem as **binary classification**:

> *Will this account breach a STOP-worthy exposure threshold within the next K months?*

### Features
- Current exposure
- Rolling 3-month and 6-month net cash-flow
- Lagged monthly difference
- Volatility and frequency of negative months

### Model
- Logistic regression (baseline, interpretable)
- Time-based train/test split to avoid leakage

### Outputs
- `p_stop`: probability of STOP within the next K months
- Final decision: `STOP / WATCH / OK`
- Rounded, human-readable scores
