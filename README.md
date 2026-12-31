# UK Listed Property After the Rate Reset

Capstone for the Imperial Professional Certificate in Data Analytics (2026), updated in December 2026.

## Question

How did the rise in gilt yields after 2021 reprice UK listed property, and when would it make sense to hold the sector again?

## Original submission (September 2026, scored 120/120)

Client: a UK sovereign fund (long only, ungeared, sterling) asked whether to put 10% of a £1bn portfolio, £100m, into UK listed property after a fall of about 44% from the 2021 peak, with the ten largest companies trading at an average 30% discount to their own valuations.

Four findings, across descriptive, diagnostic, predictive and prescriptive work:

1. The sector became much more rate-sensitive from mid-2022. The break test picks 20 July 2022. Before it, the link between sector returns and changes in the 10-year gilt yield is indistinguishable from zero; after it, the coefficient is −0.0900 (t −11.79).
2. The repricing is broadly what the rise in gilt yields implies. Sector value and the 10-year yield are cointegrated, with each percentage point on the yield worth about 12% off sector value. At the sample end the residual was +1.7%, not distinguishable from zero.
3. A 10% allocation lowers the fund's historical Sharpe ratio from 0.804 to 0.633 (0.676 with the property dividends credited). Four of the ten companies are already held through the fund's FTSE 100 tracker.
4. Under purged and embargoed validation, three classifiers match the 73.6% majority-class benchmark and do not separate the classes (Matthews correlation about zero).

Wider discounts were not followed by better returns. Where discounts closed, it was through takeovers rather than re-rating.

Methods: stationarity, structural break and cointegration tests with error correction; robust regression with Newey-West errors and block bootstrap intervals; three classifiers on 14 features with a time-ordered split; constrained portfolio optimisation. Tools: Python and pandas, Tableau, Excel.

The December 2026 update below re-runs the tests on the full history from 1993.

## Decision (December 2026)

Do not allocate. The re-entry condition is not met: the rolling coefficient of sector returns on the 10-year gilt yield was −0.093 (t −5.4) on 20 November 2026, against a 2006–2021 median of −0.006.

## Findings

| Area | Result |
|---|---|
| Structural break | The December update estimates 19 July 2022 (original September estimate: 20 July 2022) as the only break in the rate relationship since 1993 (sup-Wald 93.6 against a critical value of 8.85; 2.2 over 1993–2021). Bootstrap range on 2006+ data: 10 June to 9 August 2022. |
| Before the break | January 2008 to July 2022 coefficient −0.0023 (t −0.30): about zero, even in rising-yield and hiking periods. |
| Cointegration | Present only after 2022. In rolling windows it is significant 5% of the time before 2022 and 67% of the time since mid-2025. |
| Valuation | On 20 November 2026 the sector was 8.1% above its rate-implied level (7.2% excluding SEGRO). |
| Dividends | Since 1996 the ten core REITs returned 9.4% a year with dividends against 5.6% on price alone. From the 2021 peak the fall is −19% with dividends and −34% on price. |
| Classifier | In an exploratory holdout comparison, the classifier achieved MCC 0.21 against 0.08 for persistence. These point estimates alone do not establish a reliable improvement. The December 2026 working notes report a 95% interval for the difference of −0.13 to +0.33; the original notebook and calculation have not yet been independently reproduced. Reported hold-or-cash returns are not presented as verified results pending reproduction of the period, annualisation, cash benchmark, costs and single-switch limitation. |
| Common factor | The first principal component explains 75% of daily variation since 2022, against 59% over 2001–2021. |
| What did not explain rate sensitivity | NAV discount (rank correlation −0.04, p 0.70) and annual-report metrics. Only five companies report WAULT. |
| Re-entry rule back-test | 6.5% a year against 9.5% buy and hold over 1993–2026. It is a review trigger, not a trading rule. |

## Data

The data is not stored here. EODHD and Yahoo price data are licensed and cannot be republished.

| Source | What | Period |
|---|---|---|
| EODHD | Daily prices and dividends, 160 listed securities in 18 groups (UK REITs, property companies, housebuilders, US REITs, European property, listed property and infrastructure funds, gilt funds, lenders, utilities) | 1993–2026 |
| Yahoo Finance | Long-history prices used to reproduce the original capstone files | 1993–2026 |
| Bank of England | Nominal, real and implied-inflation zero-coupon gilt yields (5, 10 and 20 years), Bank Rate, SONIA | 1990–2026 |
| ONS | CPI annual rate, unemployment, GDP growth | 1971–2026 |
| HM Land Registry | UK House Price Index, full file | 1968–2026 |
| Global listed property sample (16 December 2026) | Monthly GBP returns for 491 listed property securities in 38 markets, 47 listed property funds, 423 US CMBS positions | 2010–2026 |

Data rules: a company is left out on days when more than 10% of its last 63 returns were zero (stale prices); days without a gilt print are dropped, not filled forward; SEGRO is cut after 23 June 2026. The screened UK panel has 6,922 days. Yahoo's London "adjusted" closes are effectively price-only, so dividends are added separately.

## Extension under way

- Global listed real estate: the same tests on US, European and Asia-Pacific REITs and listed property funds, in sterling.
- UK housebuilders and property lenders.
- Non-UK government bond yields (US, Germany, France, Japan and others) to replace the gilt-only rate factor outside the UK.

This earlier Data Analytics study is the baseline for the ongoing Imperial Machine Learning and AI capstone, which uses rebuilt module data sets: [bbo-capstone-global-reits](https://github.com/martinggriffin/bbo-capstone-global-reits).

Research authorship and AI use for the current machine learning capstone: [How this work was produced](https://github.com/martingriffin/bbo-capstone-global-reits/blob/main/README.md#10-how-this-work-was-produced).

## Author

Martin Griffin · [LinkedIn](https://www.linkedin.com/in/martin-griffin-811b0728)
