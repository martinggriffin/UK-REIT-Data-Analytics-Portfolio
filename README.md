# UK Listed Property After the Rate Reset

Capstone for the Imperial Professional Certificate in Data Analytics (2026), updated in December 2026.

## Question

How did the rise in gilt yields after 2021 reprice UK listed property, and when would it make sense to hold the sector again?

## Decision (December 2026)

Do not allocate. The re-entry condition is not met: the rolling coefficient of sector returns on the 10-year gilt yield was −0.093 (t −5.4) on 20 November 2026, against a 2006–2021 median of −0.006.

## Findings

| Area | Result |
|---|---|
| Structural break | 19 July 2022 is the only break in the rate relationship since 1993 (sup-Wald 93.6 against a critical value of 8.85; 2.2 over 1993–2021). Bootstrap range on 2006+ data: 10 June to 9 August 2022. |
| Before the break | January 2008 to July 2022 coefficient −0.0023 (t −0.30): about zero, even in rising-yield and hiking periods. |
| Cointegration | Present only after 2022. In rolling windows it is significant 5% of the time before 2022 and 67% of the time since mid-2025. |
| Valuation | On 20 November 2026 the sector was 8.1% above its rate-implied level (7.2% excluding SEGRO). |
| Dividends | Since 1996 the ten core REITs returned 9.4% a year with dividends against 5.6% on price alone. From the 2021 peak the fall is −19% with dividends and −34% on price. |
| Classifier | Rates features, logistic regression, 5-year window: holdout MCC 0.21 against 0.08 for persistence. Holding cash on flagged days returned 6.2% a year against −1.0% for the sector. |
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

The same data, rebuilt into module data sets, is used in Stage 1 of the Imperial Machine Learning and AI capstone: [bbo-capstone-global-reits](https://github.com/martinggriffin/bbo-capstone-global-reits).

## Author

Martin Griffin · [LinkedIn](https://www.linkedin.com/in/martin-griffin-811b0728)
