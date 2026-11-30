# econ3916-lab20-time-series
# Decomposing Economic Time Series

## Objective
I split U.S. retail sales into trend, seasonal and residual parts, tested real GDP for stationarity, and found the dates where GDP growth changed behavior.

## Methodology
- **Data:** I pulled two series from FRED with `fredapi`: U.S. retail sales, not seasonally adjusted (RSXFSN, 322 months), and quarterly real GDP (GDPC1, from 1990).
- **Classical decomposition:** I ran a multiplicative decomposition of retail sales to get a trend, a seasonal factor for each month and a residual.
- **STL:** I ran STL on log retail sales with robust weighting. This downweights outliers so they don't pull the trend and seasonal parts toward them. I then compared its residual standard deviation with the one from the classical decomposition.
- **Stationarity tests:** I ran the ADF and KPSS tests on GDP in levels and again after first-differencing, and read the results off a 2x2 table. The two tests have opposite null hypotheses (ADF assumes a unit root; KPSS assumes stationarity), so checking both gives a clearer answer than either test alone.
- **Structural breaks:** I ran PELT from `ruptures` (rbf cost, penalty 1) on quarterly GDP growth.
- **Seasonal index function:** I finished `seasonal_index()`, which rebuilds the classical seasonal factors with pandas. I used it to compare December's factor in 2000-2009 with 2015-2024.
- **Bonus, Boston home prices:** I ran STL on the log of the Boston Case-Shiller index (BOXRHTNSA, not seasonally adjusted), and PELT (rbf cost, penalty 2) on its monthly growth.

## Key Findings
- **Retail sales have a strong holiday pattern.** In the classical decomposition, December had the highest seasonal factor at 1.1465 and February the lowest at 0.8885.
- **STL left more in the residual.** The STL residual standard deviation was 0.0236, against 0.0204 for the classical decomposition. I don't read this as a worse fit. Because STL downweights outliers, unusual months stay in the residual instead of being absorbed into the trend and seasonal parts.
- **GDP has to be differenced.** The ADF/KPSS table classified real GDP as non-stationary in levels and stationary after first-differencing, so any modeling should use first differences rather than levels.
- **GDP growth has four breaks.** PELT found breaks at 1991-04-01, 2000-01-01, 2020-01-01 and 2021-04-01. The first comes just after the early-1990s recession, close to the start of the sample. The 2000 break roughly separates the faster growth of the late 1990s from the slower decade that followed. The 2020 and 2021 breaks bracket the COVID-19 collapse and rebound. With this penalty, PELT did not place a break around the global financial crisis.
- **The December peak has shrunk.** Using `seasonal_index()`, December's factor fell from 1.1637 in 2000-2009 to 1.1274 in 2015-2024, and the full-sample value of 1.1465 falls between the two. Holiday sales still stand out, but by less than they used to compared with the rest of the year.
- **Bonus, Boston home prices:** PELT on monthly growth of the Boston Case-Shiller index found seven breaks: 2001-09-01, 2002-02-01, 2005-06-01, 2012-12-01, 2020-01-01, 2022-07-01 and 2022-12-01. The 2005 break lines up roughly with the mid-2000s housing peak, the 2012 break with the start of the post-crisis recovery, and the 2020 and 2022 breaks with the pandemic and the rise in mortgage rates. Two pairs of breaks are only months apart (2001-2002 and 2022), so at penalty 2 PELT is also picking up some short episodes.
