# Awesome Trading Stock

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

[日本語版はこちら / Japanese](README.ja.md)

A curated list of useful **stock / markets / trading** resources — market-data APIs, charting, backtesting, broker docs, filings, quant tooling, and Japan (JPX / EDINET / J-Quants). Prefer durable official / project URLs. Badges show GitHub stats — ⭐ stars, latest release date (YYYY/MM/DD) and last commit — refreshed daily by [shvyac/b](https://github.com/shvyac/b).

**Discovery list only** — not investment advice, not a recommendation to trade, and not a ranking of brokers or strategies.

## Contents

- [Market data & APIs](#market-data--apis)
- [Charting & terminals](#charting--terminals)
- [Backtesting & research](#backtesting--research)
- [Broker & execution APIs](#broker--execution-apis)
- [Technical analysis](#technical-analysis)
- [Quant / ML platforms](#quant--ml-platforms)
- [Filings & fundamentals](#filings--fundamentals)
- [Japan markets](#japan-markets)
- [Education & papers](#education--papers)
- [Related lists](#related-lists)
- [Contributing](#contributing)
- [shvyac's awesome lists](#shvyacs-awesome-lists)

---

## Market data & APIs

Historical and streaming market data for research and apps.

- [OpenBB](https://openbb.co/) ![](https://shvyac.github.io/b/openbq-org/OpenBB.svg) - Open data platform for analysts, quants, and AI agents. The company wound down in Aug 2026 and open-sourced its full stack; the non-profit [OpenBQ](https://openbq.org/) now stewards the project ([announcement](https://openbb.co/blog/openbb-belongs-to-everyone)); the GitHub repo moved to the openbq-org organization. ([GitHub](https://github.com/openbq-org/OpenBB))
- [yfinance](https://ranaroussi.github.io/yfinance/) ![](https://shvyac.github.io/b/ranaroussi/yfinance.svg) - Pythonic access to Yahoo Finance market data (community-maintained). ([GitHub](https://github.com/ranaroussi/yfinance))
- [PhotonData](https://github.com/photon-research/photondata) ![](https://shvyac.github.io/b/photon-research/photondata.svg) - Collect historical stock, ETF, and futures bars in local Parquet files and query them with DuckDB. Some providers require credentials.
- [Massive (formerly Polygon.io)](https://massive.com/) - Stocks, options, indices, forex, and futures REST + WebSocket market data (rebranded from Polygon.io; old domain redirects). ([MCP server](https://github.com/massive-com/mcp_massive) ![](https://shvyac.github.io/b/massive-com/mcp_massive.svg))
- [GEX Levels API](https://gex-levels.com/api/docs) - Paid, private-use REST API for options positioning, including projected NQ and ES levels. Examples use synthetic data.
- [Databento](https://databento.com/) ![](https://shvyac.github.io/b/databento/databento-python.svg) - Pay-as-you-go historical and real-time market data (US equities, options, futures) direct from exchange feeds, with tick/order-book granularity. ([Python client](https://github.com/databento/databento-python))
- [tickstream](https://tick-stream.xyz/docs) - REST and WebSocket API for CME, CBOT, NYMEX and COMEX futures ticks and order book depth, plus US options chains; API key required, with a free plan that is delayed by 15 minutes. ([Python client](https://github.com/Alx90s/tickstream-python), [MCP server](https://github.com/Alx90s/tickstream-mcp))
- [Tiingo](https://www.tiingo.com/) - End-of-day and IEX-backed equities data API.
- [Alpha Vantage](https://www.alphavantage.co/) - Stock, forex, and crypto APIs with a free developer tier.
- [Nasdaq Data Link (Quandl)](https://data.nasdaq.com/) - Economic and alternative datasets marketplace.
- [AKShare](https://akshare.akfamily.xyz/) ![](https://shvyac.github.io/b/akfamily/akshare.svg) - Python financial-data interfaces with strong China-market coverage. ([GitHub](https://github.com/akfamily/akshare))
- [ccxt](https://github.com/ccxt/ccxt) ![](https://shvyac.github.io/b/ccxt/ccxt.svg) - Unified trading / market-data API across 100+ crypto exchanges and prediction markets (JS / TS, Python, C#, PHP, Go, Java, Rust).
- [SiftingIO](https://sifting.io/docs) - Real-time REST/WebSocket data and historical REST data for US stocks and ETFs, forex, commodities, and crypto; account/API key required, with a capped free plan for evaluation and internal non-commercial use.
- [CryptoRill](https://cryptorill.com) - Crypto market data API with REST and WebSocket price/history endpoints, plus framework-agnostic UI components. Free tier without an API key for individuals, non-profits, and companies under $1M annual revenue.

- [AI K-Stock Data](https://aikstockdata.com/) - Free remote MCP server for Korean equities (KOSPI/KOSDAQ/KONEX confirmed closes, DART disclosures, earnings); no API key. ([GitHub](https://github.com/na77tech-creator/aikstockdata))

---

## Charting & terminals

Visualization and interactive analysis.

- [TradingView](https://www.tradingview.com/) - Charts, screeners, and social ideas; Pine Script for custom indicators.
- [Pine Script v6 reference](https://www.tradingview.com/pine-script-reference/v6/) - Official Pine language reference.
- [Lightweight Charts](https://www.tradingview.com/lightweight-charts/) ![](https://shvyac.github.io/b/tradingview/lightweight-charts.svg) - TradingView’s open-source HTML5 financial charts. ([GitHub](https://github.com/tradingview/lightweight-charts))
- [Fincept Terminal](https://github.com/Fincept-Corporation/FinceptTerminal) ![](https://shvyac.github.io/b/Fincept-Corporation/FinceptTerminal.svg) - Open-source finance terminal (C++ / Qt) for market analytics, investment research, and economic data.
- [Pairlens](https://pairlens.finance/) ![](https://shvyac.github.io/b/Pairlens/trading-terminal.svg) - Free, source-available terminal with configurable charts, Python indicators and paper trading. ([GitHub](https://github.com/Pairlens/trading-terminal))
- [mplfinance](https://github.com/matplotlib/mplfinance) ![](https://shvyac.github.io/b/matplotlib/mplfinance.svg) - Matplotlib candlestick and OHLC plotting for pandas (no commits since Aug 2024).
- [TraderSight](https://www.tradersight.com/) - End-of-day US stock and ETF screener for reviewing ranked swing-trading setups and daily charts.
- [Sidechair Trading](https://sidechair.trading/) ![](https://shvyac.github.io/b/new.svg) - Browser charts for 149 markets that run most Pine Script v5 and v6 scripts, with backtests, bar replay and footprint. Freemium.

---

## Backtesting & research

Event-driven and vectorized engines for strategy research (paper / sim first).

- [QuantConnect Lean](https://www.lean.io/) ![](https://shvyac.github.io/b/QuantConnect/Lean.svg) - Open-source algorithmic trading engine (Python / C#) with cloud and local workflows. ([GitHub](https://github.com/QuantConnect/Lean))
- [NautilusTrader](https://nautilustrader.io/) ![](https://shvyac.github.io/b/nautechsystems/nautilus_trader.svg) - High-performance event-driven trading platform (Rust core, Python). ([GitHub](https://github.com/nautechsystems/nautilus_trader))
- [backtrader](https://www.backtrader.com/) ![](https://shvyac.github.io/b/mementum/backtrader.svg) - Classic Python backtesting library (mature; little recent development). ([GitHub](https://github.com/mementum/backtrader))
- [vectorbt](https://vectorbt.dev/) ![](https://shvyac.github.io/b/polakowo/vectorbt.svg) - Fast vectorized backtesting and portfolio analysis. ([GitHub](https://github.com/polakowo/vectorbt))
- [backtesting.py](https://kernc.github.io/backtesting.py/) ![](https://shvyac.github.io/b/kernc/backtesting.py.svg) - Lightweight Python backtester. ([GitHub](https://github.com/kernc/backtesting.py))
- [OpenBacktesting](https://docs.openbacktesting.com/) ![](https://shvyac.github.io/b/lucidcog/openbacktesting.svg) - Python single-asset historical backtesting with pandas statistics and parameter optimization. ([GitHub](https://github.com/lucidcog/openbacktesting))
- [Zipline Reloaded](https://github.com/stefan-jansen/zipline-reloaded) ![](https://shvyac.github.io/b/stefan-jansen/zipline-reloaded.svg) - Maintained fork of Quantopian’s Zipline pipeline.
- [hftbacktest](https://github.com/nkaz001/hftbacktest) ![](https://shvyac.github.io/b/nkaz001/hftbacktest.svg) - High-frequency / market-making backtester (Rust, Python) modeling queue position, latency, and L2/L3 order books.
- [StockSharp](https://stocksharp.com/) ![](https://shvyac.github.io/b/StockSharp/StockSharp.svg) - Full trading platform (C#) for equities, FX, crypto, and options. ([GitHub](https://github.com/StockSharp/StockSharp))
- [Jesse](https://jesse.trade/) ![](https://shvyac.github.io/b/jesse-ai/jesse.svg) - Crypto-focused Python trading / backtesting framework. ([GitHub](https://github.com/jesse-ai/jesse))
- [freqtrade](https://www.freqtrade.io/) ![](https://shvyac.github.io/b/freqtrade/freqtrade.svg) - Open-source crypto trading bot with backtesting and hyperopt. ([GitHub](https://github.com/freqtrade/freqtrade))
- [Hummingbot](https://hummingbot.org/) ![](https://shvyac.github.io/b/hummingbot/hummingbot.svg) - Open-source framework for building and running crypto market-making and arbitrage bots across CEX / DEX connectors. ([GitHub](https://github.com/hummingbot/hummingbot))
- [Lumibot](https://github.com/Lumiwealth/lumibot) ![](https://shvyac.github.io/b/Lumiwealth/lumibot.svg) - Python trading framework for backtesting, paper, and live trading across multiple brokers (stocks, options, futures, forex, crypto), with LLM-agent integrations.
- [bt](https://pmorissette.github.io/bt/) ![](https://shvyac.github.io/b/pmorissette/bt.svg) - Flexible Python backtesting framework that composes strategies from reusable algos in a tree structure. ([GitHub](https://github.com/pmorissette/bt))
- [PyBroker](https://www.pybroker.com/) ![](https://shvyac.github.io/b/edtechre/pybroker.svg) - Python algorithmic-trading framework focused on machine-learning strategies, with a fast NumPy/Numba backtest engine and walk-forward analysis. ([GitHub](https://github.com/edtechre/pybroker))
- [PhotonTest](https://github.com/photon-research/photontest) ![](https://shvyac.github.io/b/photon-research/photontest.svg) - Run several strategies in one account with shared cash, costs, and position limits. Supports Python and RealTest-style scripts.

---

## Broker & execution APIs

Official or widely used broker / gateway documentation (check local regs and account eligibility).

- [Alpaca Docs](https://docs.alpaca.markets/) - Commission-free equities / options / crypto API with paper trading; docs are split by region (US, EU, UK, JP, etc.). ([alpaca-py](https://github.com/alpacahq/alpaca-py) ![](https://shvyac.github.io/b/alpacahq/alpaca-py.svg), [official MCP server](https://github.com/alpacahq/alpaca-mcp-server) ![](https://shvyac.github.io/b/alpacahq/alpaca-mcp-server.svg))
- [Interactive Brokers — TWS API](https://www.interactivebrokers.com/campus/ibkr-api-page/twsapi-doc/) - Multi-asset broker API via TWS / IB Gateway (recent versions use Protobuf messaging; Python 3.11+).
- [ib_async](https://github.com/ib-api-reloaded/ib_async) ![](https://shvyac.github.io/b/ib-api-reloaded/ib_async.svg) - Community-maintained successor to ib_insync: friendly Python (asyncio) wrapper around the IB TWS API. (The original [ib_insync](https://github.com/erdewit/ib_insync) ![](https://shvyac.github.io/b/erdewit/ib_insync.svg) repo is archived.)
- [Tradier API](https://docs.tradier.com/) - Brokerage REST + streaming API for US equities and options (docs moved from documentation.tradier.com).
- [schwab-py](https://schwab-py.readthedocs.io/) ![](https://shvyac.github.io/b/alexgolec/schwab-py.svg) - Unofficial Python wrapper for the Charles Schwab Trader API (successor path for former TD Ameritrade API users): OAuth, quotes, streaming, and order placement. ([GitHub](https://github.com/alexgolec/schwab-py))
- [kabuステーション API](https://kabucom.github.io/kabusapi/ptal/) ![](https://shvyac.github.io/b/kabucom/kabusapi.svg) - Japanese equities / derivatives API (三菱UFJ eスマート証券). ([GitHub](https://github.com/kabucom/kabusapi))

---

## Technical analysis

Indicators and signal helpers.

- [TA-Lib](https://ta-lib.org/) - Widely used technical-analysis C library with Python bindings. ([Python wrapper](https://github.com/TA-Lib/ta-lib-python) ![](https://shvyac.github.io/b/TA-Lib/ta-lib-python.svg))
- [pandas-ta](https://pypi.org/project/pandas-ta/) - Technical indicators as a pandas DataFrame extension (original GitHub repo and pandas-ta.dev site no longer available; latest PyPI release is 0.4.71b0 beta from Sep 2025, Python 3.12+).
- [ta](https://github.com/bukosabino/ta) ![](https://shvyac.github.io/b/bukosabino/ta.svg) - Technical analysis indicators in pandas / NumPy.
- [Kand](https://github.com/kand-ta/kand) ![](https://shvyac.github.io/b/kand-ta/kand.svg) - Fast technical analysis (Rust / Python / WASM).
- [talipp](https://github.com/nardew/talipp) ![](https://shvyac.github.io/b/nardew/talipp.svg) - Incremental technical-analysis library for Python: indicators update in O(1) as new bars arrive, suited to streaming / live trading.

---

## Quant / ML platforms

Research stacks for factor models, ML workflows, and portfolio analytics.

- [Microsoft Qlib](https://qlib.readthedocs.io/) ![](https://shvyac.github.io/b/microsoft/qlib.svg) - AI-oriented quantitative investment platform. ([GitHub](https://github.com/microsoft/qlib))
- [gs-quant](https://developer.gs.com/docs/gsquant/) ![](https://shvyac.github.io/b/goldmansachs/gs-quant.svg) - Goldman Sachs quantitative toolkit (Python). ([GitHub](https://github.com/goldmansachs/gs-quant))
- [QuantStats](https://github.com/ranaroussi/quantstats) ![](https://shvyac.github.io/b/ranaroussi/quantstats.svg) - Portfolio performance analytics and tear sheets.
- [skfolio](https://skfolio.org/) ![](https://shvyac.github.io/b/skfolio/skfolio.svg) - Portfolio optimization and risk management built on scikit-learn. ([GitHub](https://github.com/skfolio/skfolio))
- [Riskfolio-Lib](https://riskfolio-lib.readthedocs.io/) ![](https://shvyac.github.io/b/dcajasn/Riskfolio-Lib.svg) - Portfolio optimization library (mean-risk, risk parity, CVaR, drawdown models). ([GitHub](https://github.com/dcajasn/Riskfolio-Lib))
- [QuantLib](https://www.quantlib.org/) ![](https://shvyac.github.io/b/lballabio/QuantLib.svg) - Free / open-source C++ library for derivatives pricing, fixed income, and risk modeling (Python bindings available). ([GitHub](https://github.com/lballabio/QuantLib))
- [FinGPT](https://github.com/AI4Finance-Foundation/FinGPT) ![](https://shvyac.github.io/b/AI4Finance-Foundation/FinGPT.svg) - Open-source financial LLM resources (AI4Finance).
- [FinRobot](https://github.com/AI4Finance-Foundation/FinRobot) ![](https://shvyac.github.io/b/AI4Finance-Foundation/FinRobot.svg) - Open-source AI agent platform for financial applications.
- [FinRL](https://github.com/AI4Finance-Foundation/FinRL) ![](https://shvyac.github.io/b/AI4Finance-Foundation/FinRL.svg) - Deep reinforcement learning framework for quantitative finance (train / test / trade pipeline, market environments) by AI4Finance.
- [TradingAgents](https://github.com/TauricResearch/TradingAgents) ![](https://shvyac.github.io/b/TauricResearch/TradingAgents.svg) - Multi-agent LLM trading research framework.
- [Kronos](https://github.com/shiyu-coder/Kronos) ![](https://shvyac.github.io/b/shiyu-coder/Kronos.svg) - Open-source foundation model pre-trained on financial K-line (candlestick) sequences, for price / volatility forecasting and synthetic data generation.
- [RD-Agent](https://rdagent.readthedocs.io/) ![](https://shvyac.github.io/b/microsoft/RD-Agent.svg) - Microsoft's LLM-agent framework for automating data-driven R&D, including quant factor and model mining on top of Qlib (RD-Agent(Q)). ([GitHub](https://github.com/microsoft/RD-Agent))
- [AI Hedge Fund](https://github.com/virattt/ai-hedge-fund) ![](https://shvyac.github.io/b/virattt/ai-hedge-fund.svg) - Educational multi-agent LLM hedge-fund simulation: investor-persona, valuation, sentiment, and risk agents produce trading signals with a backtester (no real trading).
- [Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) ![](https://shvyac.github.io/b/HKUDS/Vibe-Trading.svg) - Open-source personal LLM trading agent (HKU Data Intelligence Lab): natural-language strategy research, backtesting, and MCP integration.
- [claude-trading-skills](https://github.com/tradermonty/claude-trading-skills) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/tradermonty/claude-trading-skills.svg) - Claude Code skills for equity investors and traders: market analysis, technical charting, economic calendars, screeners, and strategy development (MIT; educational, not financial advice).
- [daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis) ![](https://shvyac.github.io/b/ZhuLinsen/daily_stock_analysis.svg) - LLM-powered multi-market stock analysis system (strong China A-share focus): multi-source quotes, real-time news, decision dashboard, and automated notifications with free scheduled runs.
- [TradeMaster](https://github.com/TradeMaster-NTU/TradeMaster) ![](https://shvyac.github.io/b/TradeMaster-NTU/TradeMaster.svg) - RL-oriented quantitative trading platform (NTU).
- [QuantDinger](https://github.com/OpenByteInc/QuantDinger) ![](https://shvyac.github.io/b/OpenByteInc/QuantDinger.svg) - Self-hosted workspace for AI-assisted research, Python strategy backtesting and paper trading. ([GitHub](https://github.com/OpenByteInc/QuantDinger))
- [ArcticDB](https://github.com/man-group/ArcticDB) ![](https://shvyac.github.io/b/man-group/ArcticDB.svg) - Serverless DataFrame database from Man Group for versioned time-series data on S3 or LMDB. Source-available (BSL 1.1): production / business use needs a paid license.
- [csp](https://github.com/Point72/csp) ![](https://shvyac.github.io/b/Point72/csp.svg) - Reactive stream-processing library from Point72 (C++ engine, Python API): the same event-driven code runs in simulation and in real time.

---

## Filings & fundamentals

Regulatory disclosure portals and structured fundamentals.

- [SEC EDGAR — Search Filings](https://www.sec.gov/search-filings) - US company filings search ([Full-Text Search](https://www.sec.gov/edgar/search/)).
- [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces) - Official submissions and XBRL JSON APIs (`data.sec.gov`).
- [FinanceToolkit](https://github.com/JerBouma/FinanceToolkit) ![](https://shvyac.github.io/b/JerBouma/FinanceToolkit.svg) - Transparent Python toolkit for financial-statement analysis, ratios, valuation, and risk / performance metrics (includes an MCP server).
- [EdgarTools](https://github.com/dgunning/edgartools) ![](https://shvyac.github.io/b/dgunning/edgartools.svg) - Python library for reading and analyzing SEC EDGAR filings (10-K / 10-Q / 8-K, XBRL financials, Form 4, 13F) (MIT).
- [Earnings Call Transcript Scraper (Apify)](https://apify.com/johnvc/earnings-call-transcript-api) ![](https://shvyac.github.io/b/new.svg) - Speaker-tagged earnings call transcripts and parsed SEC 8-K filings as JSON, over an API or MCP (paid per record).
- [Chief Index](https://chiefindex.com) ![](https://shvyac.github.io/b/amosWeiskopf/chiefindex-ceo-benchmarks.svg) - Open SEC EDGAR database of 9,097 public companies, Form 8-K CEO transitions, Form 4 insider activity, 13F superinvestor holdings, and [CC BY 4.0 CEO benchmark CSVs](https://github.com/amosWeiskopf/chiefindex-ceo-benchmarks).
- [DisconfirmAI](https://disconfirmai.com/en) - AI investment research and reading platform that seeks counter-evidence in filings and primary sources before forming a thesis; Reading, Research, Radar and valuation tools.
- [EDINET](https://disclosure2.edinet-fsa.go.jp/) - Japan FSA electronic disclosure system (有価証券報告書など).
- [EDINET API guides](https://disclosure2dl.edinet-fsa.go.jp/guide/static/disclosure/WEEK0060.html) - Official API / taxonomy documentation (Japanese).
- [FRED](https://fred.stlouisfed.org/) - Federal Reserve Economic Data (macro time series + API).

---

## Japan markets

Exchanges, official data products, and JP-oriented tooling.

- [Japan Exchange Group (JPX)](https://www.jpx.co.jp/english/) - Tokyo Stock Exchange / Osaka Exchange group home ([日本語](https://www.jpx.co.jp/)).
- [JPX Data & Statistics](https://www.jpx.co.jp/english/markets/index.html) - Official market summaries and published statistics.
- [J-Quants API](https://jpx-jquants.com/) - JPX historical prices, financials, and related datasets for individuals. V2 API (Dec 2025) uses API keys (V1 token login removed; accounts registered since 22 Dec 2025 are V2-only) and offers an official MCP server; bulk CSV and equity minute-bar / tick data added Jan 2026 (Light plan+). ([JPX overview](https://www.jpx.co.jp/markets/other-data-services/j-quants-api/index.html), [V1 → V2 migration](https://jpx-jquants.com/ja/spec/migration-v1-v2), [Python client](https://github.com/J-Quants/jquants-api-client-python) ![](https://shvyac.github.io/b/J-Quants/jquants-api-client-python.svg))
- [TDnet](https://www.release.tdnet.info/) - Timely Disclosure Network for TSE-listed company announcements.
- [金融庁 (FSA)](https://www.fsa.go.jp/) - Japan Financial Services Agency policy and disclosure information.
- [kabuステーション API](https://kabucom.github.io/kabusapi/ptal/) - Local PC-based trading API for Japanese markets.
- [python-kabusapi](https://github.com/shirasublue/python-kabusapi) ![](https://shvyac.github.io/b/shirasublue/python-kabusapi.svg) - Community Python bindings for kabu STATION API (not updated since 2021).

---

## Education & papers

Learning material and paper collections (still not advice).

- [Machine Learning for Trading](https://github.com/stefan-jansen/machine-learning-for-trading) ![](https://shvyac.github.io/b/stefan-jansen/machine-learning-for-trading.svg) - Code / notebooks companion to Jansen’s ML-for-trading book (3rd edition: from data sourcing to live execution). ([ml4trading.io](https://ml4trading.io))
- [Quantopian Lectures (archived)](https://github.com/quantopian/research_public) ![](https://shvyac.github.io/b/quantopian/research_public.svg) - Classic lecture notebooks on factors and pipelines.
- [J.P. Morgan Python Training](https://github.com/jpmorganchase/python-training) ![](https://shvyac.github.io/b/jpmorganchase/python-training.svg) - Introductory notebooks on numerical computing and data visualization in Python, written for J.P. Morgan business analysts and traders.
- [Awesome LLM Quantitative Trading Papers](https://github.com/Tom-roujiang/Awesome-LLM-Quantitative-Trading-Papers) ![](https://shvyac.github.io/b/Tom-roujiang/Awesome-LLM-Quantitative-Trading-Papers.svg) - Papers on LLM-based quantitative trading.
- [SSRN](https://papers.ssrn.com/) - Working papers across finance and economics.

---

## Related lists

- [wilsonfreitas/awesome-quant](https://github.com/wilsonfreitas/awesome-quant) ![](https://shvyac.github.io/b/wilsonfreitas/awesome-quant.svg) - Broad quant libraries and resources.
- [paperswithbacktest/awesome-systematic-trading](https://github.com/paperswithbacktest/awesome-systematic-trading) ![](https://shvyac.github.io/b/paperswithbacktest/awesome-systematic-trading.svg) - Systematic trading awesome list.
- [wangzhe3224/awesome-systematic-trading](https://github.com/wangzhe3224/awesome-systematic-trading) ![](https://shvyac.github.io/b/wangzhe3224/awesome-systematic-trading.svg) - Large curated systematic trading list.
- [georgezouq/awesome-ai-in-finance](https://github.com/georgezouq/awesome-ai-in-finance) ![](https://shvyac.github.io/b/georgezouq/awesome-ai-in-finance.svg) - AI / deep learning in finance.
- [AI4Finance-Foundation/Awesome_AI4Finance](https://github.com/AI4Finance-Foundation/Awesome_AI4Finance) ![](https://shvyac.github.io/b/AI4Finance-Foundation/Awesome_AI4Finance.svg) - AI4Finance curated resources.
- [merovinh/best-of-algorithmic-trading](https://github.com/merovinh/best-of-algorithmic-trading) ![](https://shvyac.github.io/b/merovinh/best-of-algorithmic-trading.svg) - Ranked algorithmic-trading projects.
- [tradingview/awesome-tradingview](https://github.com/tradingview/awesome-tradingview) ![](https://shvyac.github.io/b/tradingview/awesome-tradingview.svg) - TradingView ecosystem resources.
- [sindresorhus/awesome](https://github.com/sindresorhus/awesome) ![](https://shvyac.github.io/b/sindresorhus/awesome.svg) - The Awesome meta-list.

---

## Contributing

Contributions welcome — open a pull request to add a resource, fix a broken link, or suggest a category.

Prefer **durable official / docs URLs**, short blurbs, and actively maintained projects. Keep product and organization names; mark language or region when helpful. This list is for **discovery only** (no financial advice framing). Update both `README.md` and `README.ja.md` when you can.

---

## shvyac's awesome lists

All curated lists maintained by [shvyac](https://github.com/shvyac):

- [awesome-ai-dev-tools](https://github.com/shvyac/awesome-ai-dev-tools) ![](https://shvyac.github.io/b/_/awesome-ai-dev-tools.svg)
- [awesome-ai-image-video-music](https://github.com/shvyac/awesome-ai-image-video-music) ![](https://shvyac.github.io/b/_/awesome-ai-image-video-music.svg)
- [awesome-AI-Powered-Executive-Dashboards](https://github.com/shvyac/awesome-AI-Powered-Executive-Dashboards) ![](https://shvyac.github.io/b/_/awesome-AI-Powered-Executive-Dashboards.svg)
- [awesome-ai-tool-for-mechanical-engineering](https://github.com/shvyac/awesome-ai-tool-for-mechanical-engineering) ![](https://shvyac.github.io/b/_/awesome-ai-tool-for-mechanical-engineering.svg)
- [awesome-audio-softwares](https://github.com/shvyac/awesome-audio-softwares) ![](https://shvyac.github.io/b/_/awesome-audio-softwares.svg)
- [awesome-automotive-cae](https://github.com/shvyac/awesome-automotive-cae) ![](https://shvyac.github.io/b/_/awesome-automotive-cae.svg)
- [awesome-automotive-todo-mcp](https://github.com/shvyac/awesome-automotive-todo-mcp) ![](https://shvyac.github.io/b/_/awesome-automotive-todo-mcp.svg)
- [awesome-azure-ai-dynamics365-security](https://github.com/shvyac/awesome-azure-ai-dynamics365-security) ![](https://shvyac.github.io/b/_/awesome-azure-ai-dynamics365-security.svg)
- [awesome-ballroom-dance](https://github.com/shvyac/awesome-ballroom-dance) ![](https://shvyac.github.io/b/_/awesome-ballroom-dance.svg)
- [awesome-cad-cam-cae](https://github.com/shvyac/awesome-cad-cam-cae) ![](https://shvyac.github.io/b/_/awesome-cad-cam-cae.svg)
- [awesome-cms-ai](https://github.com/shvyac/awesome-cms-ai) ![](https://shvyac.github.io/b/_/awesome-cms-ai.svg)
- [awesome-compute-cluster-ai](https://github.com/shvyac/awesome-compute-cluster-ai) ![](https://shvyac.github.io/b/_/awesome-compute-cluster-ai.svg)
- [awesome-dashboards-visualization](https://github.com/shvyac/awesome-dashboards-visualization) ![](https://shvyac.github.io/b/_/awesome-dashboards-visualization.svg)
- [awesome-ghost-artists](https://github.com/shvyac/awesome-ghost-artists) ![](https://shvyac.github.io/b/_/awesome-ghost-artists.svg)
- [awesome-hamradio](https://github.com/shvyac/awesome-hamradio) ![](https://shvyac.github.io/b/_/awesome-hamradio.svg)
- [awesome-hpc](https://github.com/shvyac/awesome-hpc) ![](https://shvyac.github.io/b/_/awesome-hpc.svg)
- [awesome-iso27001-isms-tools](https://github.com/shvyac/awesome-iso27001-isms-tools) ![](https://shvyac.github.io/b/_/awesome-iso27001-isms-tools.svg)
- [awesome-local-llm](https://github.com/shvyac/awesome-local-llm) ![](https://shvyac.github.io/b/_/awesome-local-llm.svg)
- [awesome-m5stack-arduino](https://github.com/shvyac/awesome-m5stack-arduino) ![](https://shvyac.github.io/b/_/awesome-m5stack-arduino.svg)
- [awesome-map-gis](https://github.com/shvyac/awesome-map-gis) ![](https://shvyac.github.io/b/_/awesome-map-gis.svg)
- [awesome-mcp-ai](https://github.com/shvyac/awesome-mcp-ai) ![](https://shvyac.github.io/b/_/awesome-mcp-ai.svg)
- [awesome-meshless-cae](https://github.com/shvyac/awesome-meshless-cae) ![](https://shvyac.github.io/b/_/awesome-meshless-cae.svg)
- [awesome-online-services](https://github.com/shvyac/awesome-online-services) ![](https://shvyac.github.io/b/_/awesome-online-services.svg)
- [awesome-open-source-solvers](https://github.com/shvyac/awesome-open-source-solvers) ![](https://shvyac.github.io/b/_/awesome-open-source-solvers.svg)
- [awesome-osint-ai](https://github.com/shvyac/awesome-osint-ai) ![](https://shvyac.github.io/b/_/awesome-osint-ai.svg)
- [awesome-physical-ai-kaizen](https://github.com/shvyac/awesome-physical-ai-kaizen) ![](https://shvyac.github.io/b/_/awesome-physical-ai-kaizen.svg)
- [awesome-quantum](https://github.com/shvyac/awesome-quantum) ![](https://shvyac.github.io/b/_/awesome-quantum.svg)
- [awesome-redmine-ai](https://github.com/shvyac/awesome-redmine-ai) ![](https://shvyac.github.io/b/_/awesome-redmine-ai.svg)
- [awesome-requirements-system-ai](https://github.com/shvyac/awesome-requirements-system-ai) ![](https://shvyac.github.io/b/_/awesome-requirements-system-ai.svg)
- [awesome-reverse-engineering-ai](https://github.com/shvyac/awesome-reverse-engineering-ai) ![](https://shvyac.github.io/b/_/awesome-reverse-engineering-ai.svg)
- [awesome-trading-stock](https://github.com/shvyac/awesome-trading-stock) ![](https://shvyac.github.io/b/_/awesome-trading-stock.svg)
- [awesome-vpn-router-security](https://github.com/shvyac/awesome-vpn-router-security) ![](https://shvyac.github.io/b/_/awesome-vpn-router-security.svg)
- [awesome-web-app-design](https://github.com/shvyac/awesome-web-app-design) ![](https://shvyac.github.io/b/_/awesome-web-app-design.svg)
