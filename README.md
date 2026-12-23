# OPTIMAL PORTFOLIO — MengualMar Portfolio Simulation

The app has three sections in its top bar: **Build** (pick a starting portfolio, set strategy and weights, and read the expected figures and the analysis tabs), **My portfolios** (saved portfolios and what they actually returned) and **Crises** (ten market crises in detail).

An interactive portfolio-construction lab for 44 assets (US and Asian tech, AI infrastructure, industrials including GE Aerospace and Airbus, defense including Lockheed and Northrop Grumman, water (American Water Works), healthcare (UnitedHealth, Johnson & Johnson), consumer staples (Unilever, Costco), oil (Repsol), Spanish infrastructure and utilities, financials (JPMorgan, Goldman Sachs, Blackstone), defensives, commodities, Bitcoin and US Treasuries), built on 30 years of real monthly prices (October 1996 – October 2026), including the dot-com crash and the 2008 financial crisis.

**Live app: https://gabichu18.github.io/OPTIMAL-PORTFOLIO/**

It runs entirely in the browser: use the live link above, or download the repo and open `index.html`. There is no server, no build step and no dependencies; the data is embedded in the page.

## What it does

| Area | Methods |
|---|---|
| Expected returns | Black-Litterman (CAPM equilibrium prior + your views with confidence levels), history–CAPM blend, or pure history |
| Risk model | Pairwise sample correlations on each asset's own history, Ledoit-Wolf (2003) optimal shrinkage toward constant correlation, eigenvalue repair to keep the matrix positive semi-definite |
| Portfolios | Max Sharpe (tangency), min variance, max Sortino and min downside (iterative semicovariance), risk parity (equal risk contribution), Michaud resampled, equal weight, or your own weights |
| Short selling & leverage | Strategy strip with presets (long only, 130/30, 2× leveraged, 130/30 × 1.5) and custom settings: short budget, borrow fee, max leverage, broker spread over the risk-free rate and maintenance margin. Long/short portfolios are optimized exactly (proximal gradient with an exact projection onto the per-asset limits, budget and short limit). Leverage scales the best portfolio to lever (max Sharpe against the borrowing rate), so the frontier becomes a straight borrowing line. An exposure panel shows long, short, gross and net exposure, borrowing, financing cost, a 10% market-fall impact, the margin-call level and the past worst drawdown, and warns when hand-made weights break the limits. Financing and fees flow into every figure, backtest, stress test and Monte Carlo, and a month that loses more than the equity wipes the portfolio out |
| Target risk / return | Two linked sliders on the efficient frontier: choose a volatility (highest expected return for that risk) or an expected return (lowest volatility for that return); the other slider follows, the portfolio is applied as you drag, and its Sharpe ratio, historical max drawdown and position relative to max Sharpe are shown |
| Asset pages | Click any asset (Assets tab, allocation list, tables) for a full page: growth vs S&P 500, drawdowns, calendar-year returns, rolling return and volatility, return distribution with skew and kurtosis, crisis performance, alpha and beta, its role in each portfolio and its best diversifiers. Deep link with `#TICKER-ID`, e.g. `#NVDA` |
| 2008–09 exclusion | Button that removes Dec 2007 – Jun 2009 (NBER recession) from the model's estimation to test its influence; backtests and stress tests keep the full history |
| Frontier | Efficient frontier, capital market line, 4,000 random portfolios. Clickable: click the curve, a marked portfolio (max Sharpe, min variance, risk parity, max return, best to lever) or any random portfolio to make it yours; click empty space to take the frontier portfolio at that volatility. The target sliders always show the portfolio you hold, including presets, and say how far below the frontier it sits |
| Currency | Base currency switch: USD, EUR unhedged, EUR fully hedged, or EUR with only Treasuries hedged |
| CAPM & alpha | Betas vs S&P 500 (SPY with dividends), security market line, expected Jensen's alpha, Treynor; realized alpha from a regression on S&P 500 excess returns with monthly T-bill rates, t-statistic, R², tracking error, information and appraisal ratios, cumulative alpha chart |
| Downside risk | Downside deviation vs a minimum acceptable return, Sortino, downside beta, historical VaR and CVaR (95%), max drawdown, time underwater, Calmar, Omega |
| Risk budget | Risk contribution per asset, diversification ratio, top-3 risk concentration |
| My portfolios | Save the lab's current portfolio under a name (header button, or "Save this portfolio" under the presets; `#portfolios`). Each saved portfolio keeps its weights, strategy, save date, the last month of data at that moment and the model's expected return and risk. Its page shows the weights and class mix, a large performance chart against the S&P 500 (and optionally your other portfolios) with the save date marked, drawdowns, key figures (CAGR, volatility, Sharpe, max drawdown, best/worst month, value of your capital), calendar-year returns, and its return since saving, which becomes a real out-of-sample record as the data is updated. Periods: since saved, 1–20 years, all holdings trading, or max. A Compare tab puts all saved portfolios on one chart and table, with their weights side by side. Selecting a saved portfolio's tab makes it the lab's portfolio, so every page (frontier, Monte Carlo, stress tests, backtest, crisis pages) analyses it and its weights can be edited (**Edit weights** or **Open in the lab →**; **Undo** brings back an unsaved portfolio it replaced). **Tracking error vs the S&P 500** (how far the portfolio's yearly return typically drifts from the market: the company-specific risk that volatility hides, after Blitz, Hanauer & Lohre, *Why Twenty Stocks Are Not Enough*, 2026) and **effective holdings** (1 / sum of squared weights) appear in the lab's summary, on each portfolio page, in the comparison table and in the PDF report. A live **Current portfolio** tab mirrors the lab as you change it and lets you edit weights (type a %, remove with ×, add an asset, scale to 100%) before saving. Remove a saved portfolio with the × on its tab. Once saved, charts and tables across the app label the portfolio by its name instead of "Yours" ("· edited" if you change it afterwards). **⇩ PDF report** downloads an investment report: key figures vs the S&P 500, performance and drawdown charts, allocation, calendar-year returns, past crises and method notes. Saved in the browser; **Sync devices** keeps them on every device (computer, iPad, phone) through a private gist in your GitHub account: create a token with only the *gist* permission, paste it once per device, and each change is merged across devices (the latest change to a portfolio wins; removals carry over). Export/Import still moves them as a JSON file |
| Crisis deep dives | Ten full pages (header button, a click on any stress-test scenario, or `#crisis-1998`, `#crisis-dotcom`, `#crisis-2008`, `#crisis-2011`, `#crisis-2015`, `#crisis-2018`, `#crisis-covid`, `#crisis-2022`, `#crisis-2023`, `#crisis-2025`), one per stress-test scenario: key figures over the same months as the stress tests, a main chart with the numbered events on their dates (daily for the short crises: 1998, 2008, Q4 2018, COVID, March 2023 and the 2025 tariff shock; monthly for the dot-com crash, 2011, 2015–16 and 2022), drawdowns, a narrative timeline, every asset through the crash with recovery times, correlations in calm years vs the crisis, a stress lab for your portfolio, the optimized portfolios, 130/30, 60/40, the S&P 500 and Treasuries, leverage from 1× to 3× with margin calls, and lessons computed from the data plus one specific to each crisis. In US dollars or your base currency |
| Stress tests | 1998 LTCM/Russia crisis, dot-com crash (2000–02), 2008 financial crisis, 2011 euro debt crisis, 2015–16 China/oil rout, Q4 2018, COVID crash, 2022 bear market, March 2023 bank stress, 2025 tariff shock, worst rolling 12 months |
| Backtests | In-sample, and walk-forward out-of-sample from October 2001 (quarterly re-estimation on a trailing 5-year window) with turnover |
| Monte Carlo | Block bootstrap of real months (re-centred on forward expected returns) or log-normal; percentile fan, distribution of annual returns, 1-year VaR/CVaR, drawdowns; compares your weights with max Sharpe |

Every figure recomputes as you move the weight sliders.

## Project structure

```
index.html                    the built app (open this)
src/app.template.html         page markup, UI logic and charts
src/style.css                 styles (dark and light themes)
src/engine.js                 all the maths: estimation, Black-Litterman, Ledoit-Wolf, optimizers, risk stats, Monte Carlo, walk-forward
data/monthly_returns_bp.txt   monthly USD total returns in basis points
scripts/fetch_data.py         download the full data set from Yahoo Finance and FRED
scripts/update_data.py        weekly update: refresh only the latest months, with sanity checks
scripts/build.py              rebuild index.html from src/ and data/
```

## Refreshing the data

```bash
pip install yfinance pandas
python scripts/fetch_data.py
python scripts/build.py
```

## Data notes

- Window: October 1996 – 9 October 2026, 361 monthly returns, all in USD with dividends reinvested. The estimation window can be cut to 20, 15, 10 or 5 years in the app.
- US listings: Yahoo Finance adjusted closes.
- Non-US listings (Xiaomi in HKD, Samsung and SK Hynix in KRW, Inditex, Ferrovial and Iberdrola in EUR): from October 2011, Yahoo adjusted closes converted at Yahoo month-end FX (a handful of corrupted KRW quotes removed). Before 2011, total return is rebuilt from Yahoo closes plus cash dividends, because Yahoo's adjusted close for some of these contains bad dividend factors, and converted at FRED month-end FX (DEXUSEU, DEXKOUS).
- Ferrovial: an unadjusted 5:1 split on 27 Oct 2004 is neutralised. SK Hynix starts in February 2004, after its 2003 restructuring. Vertiv starts in February 2020 (earlier prices are the pre-merger SPAC). GE's history is the former General Electric conglomerate until it became GE Aerospace in April 2024; the GE HealthCare (January 2023) and GE Vernova (April 2024) spin-offs are counted as if the shares received were reinvested in GE.
- Stand-in series: US Treasuries use IEF from August 2002 and Vanguard's Intermediate-Term Treasury fund (VFITX) before. Gold is the front-month future (GC=F) until November 2004 and the GLD ETF after: Yahoo's futures history misses about 27 month-ends after 2011, which earlier versions filled by interpolation. Global energy is the Xtrackers MSCI World Energy UCITS ETF (XDW0) from May 2016, iShares Global Energy (IXC) from December 2001 and Vanguard's energy fund (VGENX) before. Copper miners use the UCITS ETF (4COP, EUR→USD) from November 2021 and the US-listed COPX before. Futures roll yield is not captured in the gold series before December 2004.
- Daily crisis charts: `data/daily/<crisis>/<ID>.txt` holds Yahoo Finance daily adjusted closes; `scripts/build_daily.py <crisis> <start> <end>` merges them on the NYSE calendar into `data/daily/<crisis>.txt` and checks each month against the monthly data (euro listings converted with the EUR/USD series), leaving empty any month whose daily path disagrees by more than 4% (Inditex, Sep 2008). 2008 has 35 series (most stocks); the other daily crises have the S&P 500 ETF, Treasuries (IEF, or VFITX in 1998) and gold (GLD, none in 1998). In the app each month of a daily path is adjusted to end exactly on the monthly return in the chosen currency. An asset without its own daily prices follows the S&P 500's daily moves scaled by its beta (estimated on the five years before), so portfolios move day by day while every month-end stays exact; the page lists which holdings are estimated this way.
- Listing dates: assets enter when they start trading (Amazon 1997, TSMC ADR 1997, Nvidia 1999, Goldman Sachs 1999, Blackstone 2007, Ferrovial/Iberdrola/Repsol/Samsung 2000 on Yahoo, Inditex 2001, Airbus/EADS 2001 on Yahoo, Google 2004, Broadcom 2009, Meta 2012, Bitcoin 2014, Vistra 2016, Xiaomi 2018, CrowdStrike 2019, Vertiv 2020; American Water Works listed in April 2008, so its first return is May 2008).
- Unequal histories: for the risk model, months before an asset listed are filled with alpha + beta × S&P 500 + one of the asset's own residuals drawn at random, so volatilities and correlations of young assets include the dot-com crash and 2008. Historical means of young assets are adjusted for how the market did while they traded (Stambaugh, 1997). Backtests and stress tests never use filled months; weights are re-scaled over the assets that were trading.
- Base currency: the app can show everything in USD, or in EUR unhedged, fully hedged, or with only Treasuries hedged (default). Unhedged converts at month-end EUR/USD (FRED; Deutsche Mark at the fixed conversion rate before 1999). Hedged subtracts the gap between the US T-bill and the euro 3-month rate each month, which is what a rolling FX forward costs or earns. The euro risk-free rate is the ECB deposit rate (2.50% on 9 Oct 2026).
- Risk-free rate: 13-week US T-bill. Forward-looking figures use today's 4.06%; realized alpha uses each month's actual T-bill rate.

## Caveats

- **Selection bias.** The 44 assets were chosen in 2026, partly because they did well. Every backtest, including walk-forward, benefits from that hindsight.
- **Estimation error.** Expected returns are the noisiest input. The walk-forward results show the rolling max-Sharpe optimizer losing to equal weight out of sample (DeMiguel, Garlappi & Uppal, 2009).
- **Short selling and leverage are simplified.** Positions are rebalanced monthly to constant exposure; interest and short fees are charged monthly at fixed spreads; short proceeds earn no rebate; margin calls are not simulated (the level is shown), so a month that loses more than the equity ends the backtest path. Max Sortino, min downside, risk parity, resampled and the walk-forward strategies stay long-only.
- **Currency hedging is simplified.** Hedged views assume a monthly rolling forward at the short-rate gap, with no transaction costs; real hedged share classes cost a little more.
- This is an educational and analytical tool, not investment advice.

## References

- Markowitz, H. (1952). Portfolio Selection. *Journal of Finance*.
- Sharpe, W. (1964). Capital Asset Prices. *Journal of Finance*.
- Black, F. & Litterman, R. (1992). Global Portfolio Optimization. *Financial Analysts Journal*.
- Idzorek, T. (2005). A Step-by-Step Guide to the Black-Litterman Model.
- Ledoit, O. & Wolf, M. (2004). Honey, I Shrunk the Sample Covariance Matrix. *Journal of Portfolio Management*.
- Michaud, R. (1998). *Efficient Asset Management*.
- Estrada, J. (2008). Mean-Semivariance Optimization: A Heuristic Approach. *Journal of Applied Finance*.
- Maillard, S., Roncalli, T. & Teïletche, J. (2010). The Properties of Equally Weighted Risk Contribution Portfolios. *Journal of Portfolio Management*.
- Stambaugh, R. (1997). Analyzing Investments Whose Histories Differ in Length. *Journal of Financial Economics*.
- DeMiguel, V., Garlappi, L. & Uppal, R. (2009). Optimal Versus Naive Diversification. *Review of Financial Studies*.

## Weekly data update

`.github/workflows/update-data.yml` runs every Saturday at 06:00 UTC (and on demand from the Actions tab, "Weekly data update" → "Run workflow"). It downloads the latest prices, replaces the current month-to-date and any new month in `data/monthly_returns_bp.txt`, rebuilds `index.html`, commits and republishes the site. The older history, which was checked by hand, is never overwritten. If the download looks wrong (a missing series, no recent prices, a monthly move beyond 75%, or recent history that disagrees with the checked data), nothing is committed and the run shows as failed. Adding a ticker to `scripts/fetch_data.py` and pushing runs the job straight away and adds that asset with its full history. The crisis daily data and the market caps used by the cap-weighted portfolio are not part of the weekly update.

